# Decisões técnicas do Agendarium

As decisões registradas no projeto, cada uma no formato problema → decisão → por quê → trade-off, seguida de como ela funciona na prática. As 6 primeiras estão resumidas no [README](../README.md). Os blocos de código são pseudocódigo, e não o código do produto.

## 1. Agendamento duplo impedido pelo banco

- **Problema:** duas pessoas reservam o mesmo horário do mesmo profissional ao mesmo tempo. Conferir antes de gravar não resolve, porque entre a conferência e a gravação a outra requisição passa.
- **Decisão:** uma constraint de exclusão no PostgreSQL (`EXCLUDE USING gist`) proíbe dois atendimentos ativos do mesmo profissional com intervalos sobrepostos.
- **Por quê:** a integridade não pode depender de o código lembrar de checar. Quem arbitra a concorrência é o banco. A aplicação confere antes só para dar uma mensagem amigável.
- **Trade-off:** a constraint é SQL escrito à mão na migration, fora do schema do Prisma. Os testes de integração aplicam as migrations reais e provam que ela está ativa.

```sql
-- nenhum par de atendimentos pode ter o mesmo profissional
-- e intervalos que se sobreponham, enquanto ocuparem a cadeira
EXCLUDE (profissional WITH =, intervalo(inicio, fim) WITH &&)
  WHERE status ocupa a cadeira AND não é encaixe
```

**Como funciona**

- Ocupam a cadeira os estados solicitado, confirmado e concluído. Recusado, expirado, cancelado e falta liberam o horário.
- A constraint acompanha o produto. Ela cobre o atendimento retroativo registrado pelo balcão, que já nasce concluído, e deixa de fora os encaixes, que sobrepõem de propósito.
- A violação é reconhecida pelo nome da constraint dentro do erro do banco e traduzida em "horário indisponível".
- Ao cancelar um item no meio de uma visita, os serviços seguintes sobem para fechar o intervalo, na mesma transação. A ordem é cancelar primeiro e mover depois, porque mover antes estouraria a constraint contra o próprio item cancelado.
- 7 testes de integração cobrem a trava, incluindo uma corrida real de duas transações concorrentes disputando o mesmo horário e a sobreposição parcial de intervalos.
- O mesmo recurso do PostgreSQL protege outras 3 constraints do banco, em ciclos de plano e vigências de tarifa, contra períodos sobrepostos.

## 2. Disponibilidade calculada sob demanda

- **Problema:** o horário livre depende de janelas semanais, exceções, duração dos serviços pedidos, intervalo da grade, folga entre atendimentos, antecedência mínima e máxima, e do que já está marcado.
- **Decisão:** nenhum horário livre é gravado. Uma função pura monta a grade na hora, a partir das janelas, e descarta o que conflita.
- **Por quê:** a regra é a única fonte de verdade. Não existe espelho de horários para manter em dia, e a função pura é testada sem banco.
- **Trade-off:** o cálculo roda a cada consulta. A agenda de todos os profissionais é lida em lote, em três consultas, e a busca para no primeiro dia com vaga.

**Como funciona**

- O "próximo horário livre" de cada profissional sai da mesma função que monta a grade. O cliente nunca escolhe um profissional por um horário que depois não existe.
- O cálculo oferece o horário. Quem garante que ele não seja vendido duas vezes é a constraint da [decisão 1](#1-agendamento-duplo-impedido-pelo-banco).
- O passo da grade é de 10, 15 ou 30 minutos, escolhido pela loja, sempre ancorado no início da janela.
- Não existe tabela de horários entre os 59 modelos do banco.

## 3. Comanda como unidade da reserva

- **Problema:** o cliente quer corte e barba na mesma visita, leva um produto e tem um plano que cobre parte. Com o agendamento como unidade, cobrança, cancelamento e aviso teriam de ser repetidos para cada serviço.
- **Decisão:** toda reserva nasce como uma comanda, mesmo a de um serviço só. A comanda agrega os agendamentos, os produtos e a cobrança. O agendamento continua atômico: um serviço, um profissional, um horário.
- **Por quê:** a comanda é o lugar do que pertence à visita inteira: o sinal sobre o total, o cancelamento, o link que o cliente recebe, o limite de reservas e a comissão.
- **Trade-off:** cada comanda tem um profissional só. Um pedido com serviços de profissionais diferentes é dividido pelo sistema em solicitações, e o cliente é conduzido por cada uma.

```text
Comanda (aberta → encerrada | cancelada)
 ├─ Agendamentos   0..N   um serviço, um profissional, um horário
 ├─ Produtos       0..N   preço congelado na hora da inclusão
 └─ Lançamentos    1..2   sinal e saldo
      └─ Recebimentos 0..N   cada entrada de dinheiro
```

**Como funciona**

- Um profissional por comanda mantém a visita inteira numa agenda só, e simplifica comissão, lembrete e realocação de horário.
- Concluir o atendimento e encerrar a comanda são transições independentes. Concluir é do atendimento. Encerrar é do balcão, e lança o saldo.
- O preço é congelado no item quando ele entra na comanda. Mudar o catálogo depois não altera o que já foi lançado.
- 16 testes de integração cobrem o ciclo de vida da comanda.

## 4. Notificações por outbox, fora do caminho da reserva

- **Problema:** enviar e-mail dentro da requisição amarra a reserva ao provedor. Se o envio está lento ou fora do ar, a reserva atrasa ou falha.
- **Decisão:** a ação de negócio grava um evento numa tabela de saída (outbox) e uma entrega para cada canal. Um processo separado despacha, com posse exclusiva por lease, novas tentativas com espera crescente, chave de deduplicação e prazo de validade.
- **Por quê:** a fila mora no próprio PostgreSQL, sem broker a mais. Falha de canal nunca desfaz a reserva. O texto é congelado no enfileiramento, e editar o modelo depois não altera o que já estava na fila.
- **Trade-off:** o evento da reserva é gravado logo depois do commit, e não dentro da mesma transação. Se o processo cair entre um e outro, perde-se o aviso, nunca a reserva, e a reserva nunca espera nem falha por causa de um aviso.

**Como funciona**

- O convite de equipe é diferente: o evento é gravado na mesma transação do convite.
- A posse exclusiva vem de um update condicional que só um processo vence. Ele marca a entrega com um token e um prazo de 2 minutos. Se o processo morrer, o prazo vence e outro assume.
- O e-mail tem até 5 tentativas, com espera crescente. Depois disso a entrega é encerrada com o erro registrado.
- Mensagem vencida é descartada. O lembrete vence no início do atendimento, e reconectar um canal não dispara envio em massa do que ficou para trás.
- A preferência do cliente é conferida no despacho. Desligar um canal impede até o que já estava na fila.

## 5. Ciclo de vida da conta como máquina de estados

- **Problema:** teste grátis, ativação, atraso e suspensão decidem o que cada loja pode usar. Com essa regra espalhada em comparações de data, cada tela responde uma coisa.
- **Decisão:** a conta tem 6 estados explícitos e só muda de estado por evento: webhook do gateway, job do worker ou ação de operador. O que cada estado libera é calculado por uma única função pura, usada pelas rotas públicas e pelo painel.
- **Por quê:** existe uma regra só, testável sem banco, e o estado gravado conta a história da conta.
- **Trade-off:** as transições acontecem por eventos e jobs. A regra de leitura aplica o corte da suspensão como segunda camada, independente do job.

```text
em teste ──(teste vence)──▶ teste expirado ──(pagou)──▶ ativa
aguardando ativação ──(pagou)──▶ ativa
ativa ──(cobrança venceu)──▶ inadimplente ──(pagou)──▶ ativa
inadimplente ──(60 dias)──▶ suspensa      (a volta é só pelo suporte)
ativa ──(estorno ou assinatura cancelada)──▶ suspensa

estado → efeito:  liberado | restrito | bloqueado
```

**Como funciona**

- No efeito "restrito", a página pública da loja sai do ar e o painel fica reduzido à tela de assinatura e ao suporte. A loja nunca perde o caminho para pagar nem para pedir ajuda.
- A inadimplência tem dois degraus: 5 dias com tudo no ar e um aviso com contagem regressiva, depois restrito até o dia 60, e então suspensão.
- Suspender não apaga a conta. O estado bloqueia por si, e a conta continua visível no console de suporte, que é o caminho de reativação.

## 6. Cobrança sem tocar em dado de cartão

- **Problema:** cobrar uma assinatura recorrente sem guardar nem trafegar dado de cartão.
- **Decisão:** o cadastro não pede cartão. Na ativação, o pagamento por cartão acontece no checkout hospedado pelo gateway, e o PIX numa fatura hospedada. Quem ativa a conta é o webhook de pagamento confirmado, validado por token e idempotente.
- **Por quê:** o produto fica sem nenhuma superfície de cartão. O cadastro fica mais curto, e ninguém é cobrado automaticamente no fim do teste sem ter decidido ativar.
- **Trade-off:** o pagamento acontece na página do gateway, e a conta é ativada pelo webhook. Cartão e PIX têm caminhos próprios de ativação.

**Como funciona**

- O identificador de cada evento do webhook é gravado na mesma transação do efeito, antes de aplicar. Numa reentrega, a gravação falha por unicidade e o efeito não roda de novo.
- O token do webhook é comparado em tempo constante.
- O retorno do checkout não ativa a conta. Ele só encerra a tentativa. A ativação é exclusiva do evento de pagamento confirmado.
- Subir de assinatura cobra o ciclo novo inteiro e reinicia o ciclo, sem cálculo proporcional. A vaga nova de equipe é liberada quando o pagamento confirma. Descer vale na hora, desde que a equipe caiba no limite menor.

## 7. Isolamento entre lojas no mesmo banco

- **Problema:** todas as lojas dividem o mesmo banco. Um filtro esquecido não quebra tela nenhuma: ele entrega a agenda de um salão para outro, e ninguém percebe.
- **Decisão:** banco e schema únicos, com a loja como coluna discriminadora. A loja é resolvida pelo endereço, o contexto de sessão e papéis sai de uma função central, e toda consulta ou gravação recebe a loja explicitamente.
- **Por quê:** um banco, um schema e um conjunto único de migrations atendem todas as lojas, num servidor só.
- **Trade-off:** o isolamento é responsabilidade da aplicação. Por isso existe uma suíte de segurança dedicada, com duas lojas povoadas no mesmo banco, que tenta ler e gravar cruzado.

**Como funciona**

- A suíte de isolamento tem 11 testes: abrir comanda com cliente, serviço ou profissional de outra loja; listar comandas, agenda, clientes e profissionais; e mudar o estado de um registro de outra loja usando um id vindo de fora.
- A pessoa é global: um e-mail, uma senha. O que existe por loja é o vínculo, com os papéis. A mesma pessoa pode ser gestora numa loja e cliente em outra.
- 41 dos 59 modelos têm a coluna da loja direta. Os demais são alcançados só pelo registro pai, que tem.

## 8. Sem Redis: fila e crons no PostgreSQL

- **Problema:** o produto precisa de jobs agendados e de envio assíncrono, e cada serviço a mais é algo para operar, monitorar e incluir no backup, num servidor só.
- **Decisão:** fila e crons com pg-boss sobre o próprio PostgreSQL, e cache pelo mecanismo nativo do Next.js. É um princípio de arquitetura registrado no projeto.
- **Por quê:** fila, crons e dados ficam no mesmo banco e no mesmo backup. Não há outro serviço para operar.
- **Trade-off:** a fila usa a capacidade do próprio banco.

## 9. Dinheiro derivado, nunca marcado à mão

- **Problema:** "pago" como um campo que alguém marca não representa pagamento parcial nem pagamento dividido em duas formas, que são os casos mais comuns do balcão.
- **Decisão:** o lançamento diz quanto a comanda deve. Cada entrada de dinheiro é um recebimento próprio. A situação do lançamento é derivada da soma dos recebimentos, e o estorno é uma exclusão lógica. A cota usada de um plano também é contada na hora, sem tabela de saldo.
- **Por quê:** valor derivado não sai de sincronia com cancelamento, estorno ou expiração.
- **Trade-off:** a regra "a soma dos recebimentos não passa do valor devido" é garantida na transação, travando a linha do lançamento durante o registro.

## 10. Cada loja no próprio subdomínio

- **Problema:** o link que o dono divulga no Instagram precisa parecer o site dele, e não uma pasta dentro de um sistema alugado.
- **Decisão:** cada loja mora em `nome.agendarium.net`. Um middleware lê o endereço e reescreve para a rota interna. O certificado é curinga, emitido por desafio de DNS.
- **Por quê:** uma loja nova entra no ar com HTTPS sem ninguém tocar em DNS nem em servidor.
- **Trade-off:** o nome curto é o endereço permanente da loja. O login com Google usa um retorno único no domínio principal e devolve a pessoa autenticada à loja, e a sessão vale para o domínio inteiro.

## 11. Testes separados pelo custo de rodar

- **Problema:** as garantias mais importantes do produto vivem no banco, e o ciclo de desenvolvimento precisa de testes que rodem em segundos.
- **Decisão:** duas suítes. A unitária roda sem infraestrutura. A de integração roda contra um PostgreSQL real, com as mesmas migrations do deploy.
- **Por quê:** o ciclo rápido continua rápido, e a constraint, o isolamento e as transições de estado são provados onde existem de fato.
- **Trade-off:** a bancada de integração limpa o banco a cada caso, e por isso só roda em banco cujo nome termine em `_test` ou `_testing`.

| Tema dos testes de integração | Testes |
| --- | --- |
| Relatório de comissão | 27 |
| Ciclo de vida da comanda | 16 |
| Solicitações de reserva | 16 |
| Dono da comanda e quantidade | 13 |
| Edição de comanda e encaixe | 12 |
| Isolamento entre lojas | 11 |
| Comanda de balcão sem cliente | 8 |
| Trava de agendamento duplo | 7 |
| Criação de conta pelo console | 6 |
| Chamados de suporte | 5 |
| Identidade global por e-mail ou telefone | 4 |
| Acesso assistido | 3 |
| Relatório com encaixe | 1 |
| **Total** | **129** |

## 12. Worker empacotado com as mesmas regras da aplicação

- **Problema:** o worker roda os crons que mexem em dinheiro, como sinal, vencimento e expiração, e precisa aplicar exatamente a mesma regra que o painel aplica.
- **Decisão:** o worker é um bundle que importa os mesmos módulos de regra da aplicação.
- **Por quê:** regra de dinheiro tem uma versão só.
- **Trade-off:** as dependências externas do bundle são declaradas explicitamente no build.

## 13. Cor da loja em paleta fechada

- **Problema:** a loja quer a cor da própria marca, e essa cor aparece em botões, textos e fundos, no tema claro e no escuro, ao lado das cores de status da agenda. Um seletor livre deixaria gravar uma cor que não se lê.
- **Decisão:** a loja escolhe entre 20 cores fixas. Cada uma tem valores próprios para o tema claro e para o escuro, e o servidor recusa qualquer cor fora da lista.
- **Por quê:** o contraste de cada opção é conhecido antes de a loja escolher. O texto dos botões tem no mínimo 5,2:1 nas 20 cores e nos dois temas, acima dos 4,5:1 recomendados pela WCAG.
- **Trade-off:** a loja fica com a cor mais próxima da marca, e não com o tom exato. E há uma exceção mantida de propósito: o Dourado, usado como texto sobre fundo branco, fica em 1,9:1, abaixo do recomendado.

**Como funciona**

- A cor de texto e a cor de preenchimento são valores separados. O texto precisa contrastar com o fundo da página, e o botão, com o texto que vai por cima dele.
- A mesma escolha vale para a vitrine, a área do cliente, o painel e os e-mails. Os e-mails levam uma cópia literal dos valores, porque não dá para contar com variáveis de CSS em programas de e-mail.
- O contraste é calculado por script, fora da CI. Mudar um tom exige refazer a conferência.
- A passagem de 8 para 20 cores retirou três opções, com lojas já gravadas no banco. O PostgreSQL não remove valor de enum, então a migration cria o tipo novo, converte a coluna e descarta o antigo. Antes disso, ela move para a cor padrão as lojas que usavam uma cor retirada, porque a conversão falharia nessas linhas.
