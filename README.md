# Agendarium

SaaS multi-tenant de agendamento e gestão para pequenos estabelecimentos de serviços, como barbearias e salões. Construí sozinho, desde junho de 2026, com Next.js, TypeScript e PostgreSQL: 140 mil linhas de TypeScript, 59 modelos de banco, 117 rotas e 697 testes automatizados.

- **Produto:** [agendarium.net](https://agendarium.net), no ar com sete lojas de exemplo, apto a receber clientes.
- **Para ver funcionando:** [barbearia-exemplo.agendarium.net](https://barbearia-exemplo.agendarium.net) ou uma das outras [lojas de exemplo](#lojas-de-exemplo), com dados fictícios

O código é privado, porque o Agendarium vai ser operado como serviço. Este repositório mostra o produto, a arquitetura e as decisões técnicas, sem código-fonte.

![Vitrine da Barbearia Exemplo no tema escuro: capa, logo, botões de contato, abas Agendar, Produtos e Planos e a lista de serviços com preço e duração](prints/vitrine.webp)

## Lojas de exemplo

Sete lojas, uma por nicho, cada uma com identidade, equipe e catálogo próprios. A página de cada loja é pública, e o painel aparece nas telas mais abaixo. Os dados são fictícios: o seed do projeto gera cerca de 7 mil agendamentos, com seis meses de histórico em comandas, caixa e relatórios.

| Loja | O que ela demonstra |
| --- | --- |
| [Barbearia](https://barbearia-exemplo.agendarium.net) | Produtos, planos de cliente e as três formas de comissionar um plano |
| [Salão](https://salao-exemplo.agendarium.net) | Equipe de 7 pessoas, com recepção e uma gestora que só administra |
| [Manicure](https://manicure-exemplo.agendarium.net) | Serviço curto, retorno semanal e plano de cliente |
| [Estética](https://estetica-exemplo.agendarium.net) | Profissional solo que escolhe quem atende, com venda de produtos |
| [Cílios](https://cilios-exemplo.agendarium.net) | Recepção que aprova as solicitações, com plano de cliente |
| [Personal](https://personal-exemplo.agendarium.net) | Profissional solo que vive de mensalidade |
| [Tatuagem](https://tatuagem-exemplo.agendarium.net) | Sessões longas ao lado de serviços curtos, com venda de produtos |

**A mesma página com a identidade de quatro lojas: Personal, Manicure, Estética e Tatuagem**

<p>
  <img src="prints/loja-personal.webp" width="180" alt="Vitrine da Personal Exemplo no celular: cor índigo, cantos arredondados e títulos em fonte condensada">
  &nbsp;
  <img src="prints/loja-manicure.webp" width="180" alt="Vitrine da Manicure Exemplo no celular: cor rosa, botões redondos e títulos em fonte sem serifa">
  &nbsp;
  <img src="prints/loja-estetica.webp" width="180" alt="Vitrine da Estética Exemplo no celular: cor sálvia, cantos suaves e textos em fonte com serifa">
  &nbsp;
  <img src="prints/loja-tatuagem.webp" width="180" alt="Vitrine da Tatuagem Exemplo no celular: cor grafite, cantos retos e títulos em fonte sem serifa">
</p>

## Telas

A Barbearia Exemplo, com o gestor logado, em telas de setembro de 2026. Os dados são fictícios e vêm do seed do projeto.

**Agenda da semana de um profissional**

![Agenda semanal de um profissional, com os atendimentos de quarta a sábado e o menu do painel dividido em Operação, Catálogo e Loja, Financeiro, Relatórios e Definições](prints/agenda-semanal.png)

**Comanda encerrada: dois serviços, um produto e o financeiro**

![Comanda 721 encerrada: cliente, profissional, dois serviços concluídos, um produto e o bloco financeiro com total, recebido e saldo pago](prints/comanda.png)

**No celular: a vitrine, os planos que a loja vende e a lista de comandas do painel**

<p>
  <img src="prints/celular-vitrine.png" width="240" alt="Vitrine da loja no celular, com o botão fixo Agendar horário">
  &nbsp;
  <img src="prints/celular-planos.png" width="240" alt="Aba Planos da vitrine no celular: os clubes da loja, com preço mensal, serviços cobertos e o botão Quero assinar">
  &nbsp;
  <img src="prints/celular-comandas.png" width="240" alt="Lista de comandas no painel, no celular, com os botões Nova comanda e Venda de produtos, busca e filtros">
</p>

<details>
<summary>Mais telas: caixa e relatórios</summary>
<br>

![Caixa de setembro: total recebido, número de recebimentos e a divisão por forma de pagamento](prints/caixa.png)

![Relatórios, aba Atendimentos: as 7 abas, o total do período, a exportação em CSV e PDF e a tabela com link para cada comanda](prints/relatorios.png)

</details>

## O problema e o produto

Barbearias e salões pequenos tocam a rotina entre caderno, mensagens e contas separadas. O Agendarium é o sistema da loja: começa na agenda e continua em comandas, recebimentos, caixa, equipe, comissões e relatórios. Ele fala primeiro com o dono que decide e também atende, e quem trabalha sozinho é um caso completo do produto.

Cada loja tem duas superfícies: a **Vitrine**, página pública no endereço próprio da loja (`nome.agendarium.net`), onde o cliente agenda pelo navegador, e o **Painel**, onde a equipe registra o atendimento, recebe, confere o caixa e lê os números do negócio.

## O que eu construí

**Para o cliente da loja**

- **Vitrine** em subdomínio próprio, com serviços, produtos e planos, e com a identidade da loja: 20 temas de cor, 3 tipografias e 4 formatos. A cor vale também para a área do cliente, o painel e os e-mails.
- **Agendamento online** sem login ou com cadastro, com ou sem aprovação. O profissional aparece pelo próximo horário livre, e um pedido que ninguém atende inteiro é dividido em vez de recusado.
- **Área do cliente** com reservas, planos e avisos, e login por senha, Google ou link mágico.
- **Formulário público protegido** por limite por IP, campo-isca, CAPTCHA e teto de reservas por cliente.

**Para a equipe da loja**

- **Agenda** por profissional, em dia, semana e mês, com exceções de disponibilidade e encaixes.
- **Comandas** com vários serviços e produtos, desconto por item, cancelamento parcial e venda de balcão.
- **Recebimentos e caixa:** sinal e saldo, pagamento parcial ou dividido, estorno e conferência por forma de pagamento.
- **Planos de cliente:** os clubes que a loja vende, com cota por serviço e ciclos mensais.
- **Equipe e papéis:** gestor, atendente e profissional, que se somam na mesma pessoa, com entrada por convite.
- **Comissões**, **relatórios** em 7 abas com exportação em CSV e PDF, e **contas a pagar**.
- **Notificações** por e-mail e WhatsApp, com modelos por loja e lembrete antes do atendimento.

**Para a plataforma**

- **Assinatura do Agendarium:** teste de 30 dias sem cartão, ativação por cartão ou PIX e inadimplência em degraus até a suspensão.
- **Console da plataforma:** estabelecimentos, chamados de suporte, logs de auditoria e acesso assistido à conta de uma loja.

As regras por trás dessas telas (papéis e permissões, modos de agendamento, assinaturas e planos de cliente) estão em [docs/regras-do-produto.md](docs/regras-do-produto.md).

## Stack

| Camada | Tecnologia |
| --- | --- |
| Aplicação | Next.js 15.5 (App Router, Server Components, Server Actions), React 19.2 e TypeScript 5.9 em modo estrito |
| Interface | Tailwind CSS 4.3, com tokens de design próprios |
| Banco de dados | PostgreSQL 16 e Prisma 6.19, com migrations versionadas |
| Autenticação | Auth.js v5: senha, Google OAuth e link mágico |
| Validação | Zod 4.4 nas entradas |
| Jobs | pg-boss 10.4, com fila e crons no próprio PostgreSQL |
| Notificações | E-mail transacional por SMTP e WhatsApp pela biblioteca Baileys 7.0 |
| Testes e qualidade | Vitest 3.2 e ESLint 9.39, com zero avisos tolerados |
| Infraestrutura | Node.js 22, Docker Compose em VPS própria e Caddy 2.11 com TLS automático |
| CI/CD | GitHub Actions, GitHub Container Registry e deploy por SSH |

## Arquitetura

- O Caddy recebe todo o tráfego, com um certificado curinga emitido por desafio de DNS: uma loja nova entra no ar com HTTPS sem passo manual.
- A aplicação Next.js identifica a loja pelo endereço da requisição e reescreve a rota internamente.
- O PostgreSQL guarda os dados, a fila de jobs e a outbox de notificações. Não há Redis nem outro broker.
- O worker usa a mesma imagem da aplicação, com outro comando, e roda 8 filas e crons. O WhatsApp é um terceiro processo, e uma queda dele não afeta a navegação, os e-mails nem os crons.
- O gateway de pagamento participa só da assinatura do Agendarium, por checkout hospedado e webhook.

```mermaid
flowchart TB
    U["Navegador<br/>cliente e equipe"] --> C
    G["GitHub Actions<br/>deploy por SSH"] --> VPS
    A["Gateway de pagamento<br/>checkout e webhook"] <--> W

    subgraph VPS["VPS com Docker Compose"]
        C["Caddy<br/>TLS curinga"] --> W["Next.js<br/>resolve a loja"]
        W --> DB[("PostgreSQL 16<br/>dados e filas")]
        K["Worker pg-boss<br/>crons e e-mail"] --> DB
        Z["WhatsApp<br/>(Baileys)"] --> DB
    end
```

## Decisões técnicas

Seis das 13 decisões registradas no projeto. Todas, com mais detalhe, estão em [docs/decisoes-tecnicas.md](docs/decisoes-tecnicas.md).

### 1. Agendamento duplo impedido pelo banco

- **Problema:** duas pessoas reservam o mesmo horário do mesmo profissional ao mesmo tempo, e conferir antes de gravar não impede a corrida.
- **Decisão:** uma constraint de exclusão no PostgreSQL (`EXCLUDE USING gist`) proíbe atendimentos ativos do mesmo profissional com intervalos sobrepostos.
- **Por quê:** quem arbitra a concorrência é o banco, e não o código lembrar de checar.
- **Trade-off:** é SQL escrito à mão, fora do schema do Prisma. 7 testes de integração provam a trava com as migrations reais, inclusive com duas transações concorrentes.

```sql
-- pseudocódigo da regra
EXCLUDE (profissional WITH =, intervalo(inicio, fim) WITH &&)
  WHERE status ocupa a cadeira AND não é encaixe
```

### 2. Disponibilidade calculada sob demanda

- **Problema:** o horário livre depende de janelas semanais, exceções, duração dos serviços, folgas, antecedência e do que já está marcado.
- **Decisão:** nenhum horário livre é gravado. Uma função pura monta a grade na hora e descarta o que conflita.
- **Por quê:** a regra é a única fonte de verdade, sem espelho de horários para manter em dia, e é testada sem banco.
- **Trade-off:** o cálculo roda a cada consulta, com a agenda de todos os profissionais lida em lote. A venda dupla do horário oferecido é barrada pela constraint da decisão 1.

### 3. A comanda como unidade da reserva

- **Problema:** corte, barba, um produto e um plano que cobre parte, na mesma visita. Com o agendamento como unidade, cobrança, cancelamento e aviso se repetiriam a cada serviço.
- **Decisão:** toda reserva nasce como comanda, que agrega agendamentos, produtos e cobrança. O agendamento continua atômico: um serviço, um profissional, um horário.
- **Por quê:** sinal, cancelamento, link do cliente, limite de reservas e comissão pertencem à visita inteira.
- **Trade-off:** cada comanda tem um profissional só, e um pedido com profissionais diferentes é dividido em solicitações.

### 4. Notificações por outbox, fora do caminho da reserva

- **Problema:** enviar e-mail dentro da requisição amarra a reserva ao provedor, que pode estar lento ou fora do ar.
- **Decisão:** a ação grava um evento numa tabela de saída (outbox), e um processo separado despacha, com posse exclusiva por lease, novas tentativas e deduplicação.
- **Por quê:** a fila mora no próprio PostgreSQL, sem broker a mais, e uma falha de canal nunca desfaz uma reserva.
- **Trade-off:** o evento da reserva é gravado logo depois do commit, e não na mesma transação. Se o processo cair entre um e outro, perde-se o aviso, nunca a reserva.

### 5. Isolamento entre lojas no mesmo banco

- **Problema:** todas as lojas dividem o banco, e um filtro esquecido não quebra tela nenhuma: ele entrega a agenda de um salão para outro.
- **Decisão:** a loja é coluna discriminadora, resolvida pelo endereço, e toda consulta ou gravação a recebe explicitamente, a partir de um contexto central de sessão e papéis.
- **Por quê:** um banco, um schema e um conjunto de migrations atendem todas as lojas.
- **Trade-off:** o isolamento é responsabilidade da aplicação. Por isso, 11 testes povoam duas lojas no mesmo banco e tentam ler e gravar cruzado.

### 6. Ciclo de vida da conta como máquina de estados

- **Problema:** teste grátis, atraso e suspensão decidem o que cada loja pode usar, e com a regra espalhada em comparações de data cada tela responderia uma coisa.
- **Decisão:** 6 estados explícitos, que só mudam por evento (webhook do gateway, job do worker ou ação de operador), e uma única função pura que diz o que cada estado libera.
- **Por quê:** existe uma regra só, testável sem banco, e o estado gravado conta a história da conta.
- **Trade-off:** as transições dependem de jobs, então a leitura aplica o corte da suspensão como segunda camada, sem depender de o job ter rodado.

As outras sete: cobrança sem tocar em dado de cartão, fila e crons no PostgreSQL em vez de Redis, dinheiro derivado em vez de marcado à mão, cada loja no próprio subdomínio, testes separados pelo custo de rodar, o worker com as mesmas regras da aplicação e a cor da loja em paleta fechada.

## Qualidade e entrega

- **697 testes automatizados:** 568 unitários, sobre funções puras e sem infraestrutura, e 129 de integração contra um PostgreSQL real, com as mesmas migrations do deploy, que testam também o que só existe em SQL.
- **TypeScript em modo estrito** em toda a aplicação e **lint com zero avisos tolerados**.
- **CI em 7 etapas** a cada push em `master`: typecheck da aplicação e do worker, lint, testes unitários, testes de integração, validação do schema, conferência das migrations e build.
- **Entrega pela mesma esteira:** 3 imagens Docker (aplicação, migrador e proxy) publicadas no GitHub Container Registry e deploy por SSH, que aplica as 49 migrations versionadas e sobe os serviços. Nada é compilado no servidor.

## IA no desenvolvimento

Desenvolvi o Agendarium com agentes de código: Claude Code e, entre setembro e novembro de 2026, Codex. Um arquivo de instruções na raiz traz a stack, as regras que não podem ser quebradas e o mapa da documentação. São 5 subagents especializados (backend e banco, frontend e design system, DevOps, texto de interface e QA), 15 skills por domínio, como migrations e guarda de multi-tenant, e um hook que impede edição fora de uma branch de trabalho. Antes de mexer numa área, o agente lê a página da funcionalidade e o registro datado de decisões. Ele não faz commit, push nem merge: eu reviso o código gerado, e a promoção para `master` passa por uma rotina que só eu disparo, com a bateria completa de validação.

## Status

No ar em [agendarium.net](https://agendarium.net) e apto a receber clientes. As sete lojas de exemplo rodam com dados fictícios, gerados pelo seed do projeto.

## Contato

Guilherme Hassã · [hassa.dev.br](https://hassa.dev.br) · [LinkedIn](https://www.linkedin.com/in/guilhermehassa/) · [contato@hassa.dev.br](mailto:contato@hassa.dev.br)
