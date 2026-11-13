# Regras do produto

As regras de negócio que estão por trás das telas, e como cada uma foi modelada. Os blocos de código são pseudocódigo, e não o código do produto.

Duas palavras têm sentido fixo no produto: **assinatura** é a relação entre a loja e o Agendarium, e **plano** é o clube que a loja vende ao próprio cliente.

## Pessoas e papéis

Cada pessoa tem uma conta única no Agendarium, com um e-mail ou telefone e uma senha, e um vínculo com cada loja que frequenta. **Todo vínculo é, antes de tudo, cliente:** quem tem vínculo com a loja reserva para si, vê as próprias reservas e pode ter plano de cliente. Isso vale também para quem trabalha lá.

O gestor distribui os papéis de trabalho. São três, e somam-se livremente na mesma pessoa:

| Papel | O que faz |
| --- | --- |
| **Gestor** | Administra a loja inteira: catálogo, vitrine, equipe, configurações, relatórios e assinatura. Opera o balcão e é quem estorna recebimentos. Uma loja pode ter vários gestores. |
| **Atendente** | É o balcão: abre e movimenta comandas, recebe, encerra, confere o caixa, vê a agenda de todos e cadastra clientes. |
| **Profissional** | Tem agenda própria. Aprova, recusa, conclui e cancela os próprios atendimentos, registra nota e mídia, e acompanha a própria produção e comissão. |

O dono que trabalha sozinho é gestor e profissional ao mesmo tempo. Uma equipe maior combina os papéis como quiser: profissional puro, atendente puro, profissional e atendente, gestor que também atende. A entrada na equipe é por convite: o gestor cadastra nome, contato e papéis, e a pessoa recebe um link e define a própria senha. A mesma pessoa pode ser gestora numa loja e cliente em outra.

| Ação | Gestor | Atendente | Profissional |
| --- | --- | --- | --- |
| Reservar como cliente na própria loja | sim | sim | sim |
| Ver a agenda | de todos | de todos | a própria |
| Aprovar, concluir e cancelar atendimento | sim | sim | os próprios |
| Abrir, editar e encerrar comanda | sim | sim | |
| Registrar recebimento e conferir o caixa | sim | sim | |
| Estornar recebimento | sim | | |
| Registrar nota e mídia do atendimento | sim | | os próprios |
| Cadastrar cliente | sim | sim | |
| Montar a equipe e dar papéis | sim | | |
| Catálogo, vitrine, configurações e assinatura | sim | | |
| Relatórios e comissões da equipe | sim | | |
| Ver a própria produção e comissão | se também atende | | sim |

**Como é feito**

- O usuário é global. O vínculo é uma linha por pessoa e loja, única no banco.
- Os papéis são três campos booleanos no vínculo. O cliente é o vínculo sem nenhum papel de trabalho, e por isso todo integrante da equipe já é cliente da loja.
- Um único módulo de autorização, feito de funções puras, define todo o vocabulário de permissões. Nenhuma tela lê papel do banco por conta própria.

```text
vínculo(pessoa, loja) = { gestor?, profissional?, atendente?, ativo? }

cliente           = vínculo sem papel de trabalho
entra no painel   = gestor OU profissional OU atendente
opera o balcão    = gestor OU atendente
administra a loja = gestor
vê só o próprio   = profissional E NÃO gestor E NÃO atendente
```

- Os papéis vêm do vínculo autenticado, no servidor, a cada requisição. O contexto carrega o conjunto de papéis, e não um papel único.
- Toda permissão vale em duas camadas: o item sai do menu, e a rota e a mutação recusam no servidor.
- O recorte "só o próprio" do profissional é conferido no servidor a cada consulta e a cada transição de atendimento. Na tela de produção própria, o recorte sai do perfil da sessão, e o identificador vindo da URL é ignorado.
- O convite de equipe usa um token opaco, guardado só como hash, de uso único e com validade de 7 dias.
- Promover um cliente a integrante da equipe é uma atualização do mesmo vínculo, com o histórico preservado. Desativar alguém preserva papéis e histórico.
- Retirar o papel de profissional remove a disponibilidade e os vínculos de serviço da pessoa na mesma transação, sem tocar nos atendimentos já registrados.
- O operador da plataforma tem tabela, login e sessão separados dos usuários das lojas.

## Como o cliente agenda

A loja combina duas escolhas independentes: quem pode agendar, e se a reserva passa por aprovação.

| Modo | Quem agenda | A reserva nasce |
| --- | --- | --- |
| Aberto | qualquer pessoa, com dados básicos | confirmada |
| Aberto com aprovação | qualquer pessoa, com dados básicos | solicitada, à espera da equipe |
| Com cadastro | cliente com conta, liberado pelo gestor | confirmada |
| Com cadastro e aprovação | cliente com conta, liberado pelo gestor | solicitada, à espera da equipe |

**Como é feito**

- São duas colunas independentes na loja: o modo de acesso e a exigência de aprovação.
- A liberação para agendar é do vínculo, e vale por loja. Ela nasce desligada no auto-cadastro público e ligada para quem a própria loja cadastra.
- No modo aberto, a pessoa é encontrada ou criada pelo contato informado, e recebe um link assinado para ver e cancelar a reserva sem login.
- A tela de solicitações só existe nas lojas que usam aprovação.

## Assinaturas do Agendarium

| Assinatura | Mensal | Anual | Equipe | Teste grátis |
| --- | --- | --- | --- | --- |
| **Solo** | R$ 24,90 | R$ 249,00 | 1 pessoa | 30 dias |
| **Time** | R$ 39,90 | R$ 399,00 | até 5 pessoas | 30 dias |
| **Empresa** | R$ 69,90 | R$ 699,00 | ilimitada | assina direto |

- Todas as assinaturas têm todas as funcionalidades do sistema. A única diferença entre elas é quantas pessoas trabalham na loja.
- O anual custa 10 vezes o mensal, com dois meses grátis. O teste grátis de 30 dias dispensa cartão.
- Cada pessoa com ao menos um papel de trabalho ativo ocupa uma vaga. Quem acumula papéis ocupa uma só, e cliente não ocupa vaga. Desativar alguém devolve a vaga na hora.
- O gestor troca de assinatura e de ciclo sozinho, na tela de assinatura do painel.

Alguns limites são iguais em todas as assinaturas:

| Limite | Valor |
| --- | --- |
| Imagens e vídeos por atendimento | 3 |
| Reservas ativas por cliente em cada loja | 5 |
| Unidades do mesmo serviço num pedido online | 5 |
| Unidades do mesmo produto na oferta ao fim da reserva | 10 |

**Como é feito**

- Preços, limites e regras de assinatura moram num único módulo puro, consumido pelo site, pelo cadastro, pelo painel, pela cobrança, pelos e-mails e pelo worker. Preço por mês no anual, desconto e meses grátis são calculados a partir dele.
- O nível da assinatura é um enum de 3 valores gravado na conta. Conta (posse e cobrança) e estabelecimento (operação) são entidades separadas, em relação de um para um.
- As vagas ocupadas são uma contagem, feita na hora:

```text
vagas ocupadas = vínculos ativos da loja com ao menos um papel de trabalho
limite         = Solo 1 | Time 5 | Empresa sem limite
```

- A verificação do limite é centralizada numa função só, executada ao convidar alguém, ao reativar um desativado e ao dar papel de trabalho a quem era só cliente.
- A troca de assinatura é julgada por uma função pura, que avalia as 6 combinações de assinatura e ciclo e devolve um de 4 desfechos: escolha sem cobrança, subida, descida ou troca agendada.
- Subir cobra o ciclo novo, e a vaga nova entra quando o pagamento confirma, pelo webhook. Descer vale na hora, com a equipe dentro do limite novo. De anual para mensal, a troca entra na virada do ciclo.
- Com uma troca agendada, o limite que vale é o menor entre o atual e o agendado.
- A ativação depois do teste exige nível igual ou maior que o testado.
- O ciclo de vida da conta (teste, ativa, inadimplente, suspensa) é a [decisão técnica 5](decisoes-tecnicas.md#5-ciclo-de-vida-da-conta-como-máquina-de-estados).

## Planos de cliente

São os clubes que a loja vende aos próprios clientes. Cada plano tem mensalidade e cobre serviços com cota: tantas vezes por dia, por semana ou por mês.

- O cliente demonstra interesse pela vitrine, no botão "Quero assinar". O gestor abre a adesão e registra a mensalidade recebida.
- O atendimento coberto entra na comanda sem custo. Acima da cota, o serviço entra pelo preço cheio.
- A mensalidade entra no caixa e nos relatórios junto com o dinheiro das comandas. A comissão sobre atendimento coberto tem três formas, à escolha da loja.

**Como é feito**

- A cota usada é uma contagem dos atendimentos cobertos daquele serviço na janela de calendário, sem tabela de saldo. Atendimento cancelado, recusado ou expirado devolve a cota sozinho.
- A cobertura é resolvida item a item, quando o serviço entra na comanda, e fica gravada no atendimento.
- Cada ciclo mensal da adesão congela o preço e a forma de comissão que valiam na abertura. Uma constraint de exclusão no banco impede ciclos sobrepostos da mesma adesão.
- A mensalidade é um recebimento próprio, ligado ao ciclo. Um índice único parcial garante um recebimento ativo por ciclo.
