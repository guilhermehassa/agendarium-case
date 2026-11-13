# Agendarium

SaaS multi-tenant de agendamento e gestão para pequenos estabelecimentos de serviços, como barbearias e salões. Construí sozinho, entre junho e outubro de 2026, com Next.js, TypeScript e PostgreSQL: 139 mil linhas de TypeScript, 59 modelos de banco, 117 rotas e 697 testes automatizados.

- **Produto:** [agendarium.net](https://agendarium.net), no ar com algumas lojas de teste, apto a receber clientes.
- **Loja de demonstração:** [barbearia.agendarium.net](https://barbearia.agendarium.net), com dados fictícios

O código é privado, porque o Agendarium vai ser operado como serviço. Este repositório mostra o produto, a arquitetura e as decisões técnicas, sem código-fonte.

![Vitrine da loja de demonstração: capa, logo, botões de contato, abas Agendar, Produtos e Planos e a lista de serviços com preço e duração](prints/vitrine.png)

## Telas

A loja de demonstração, com o gestor logado. Os dados são fictícios e vêm do seed do projeto.

**Agenda da semana de um profissional**

![Agenda semanal de um profissional, com os atendimentos de quarta a sábado e o menu do painel dividido em Operação, Catálogo e Loja, Financeiro, Relatórios e Definições](prints/agenda-semanal.png)

**Comanda encerrada: dois serviços, um produto e o financeiro**

![Comanda 721 encerrada: cliente, profissional, dois serviços concluídos, um produto e o bloco financeiro com total, recebido e saldo pago](prints/comanda.png)

**No celular: a vitrine, os planos que a loja vende e a lista de comandas do painel**

  <img src="prints/celular-vitrine.png" width="240" alt="Vitrine da loja no celular, com o botão fixo Agendar horário">
  &nbsp;
  <img src="prints/celular-planos.png" width="240" alt="Aba Planos da vitrine no celular: os clubes da loja, com preço mensal, serviços cobertos e o botão Quero assinar">
  &nbsp;
  <img src="prints/celular-comandas.png" width="240" alt="Lista de comandas no painel, no celular, com os botões Nova comanda e Venda de produtos, busca e filtros">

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

- **Vitrine** em subdomínio próprio, com serviços, produtos e planos, e com a identidade da loja: 8 temas de cor, 3 tipografias e 4 formatos.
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
    U["Cliente e equipe<br/>(navegador)"] --> C

    subgraph VPS["VPS com Docker Compose"]
        C["Caddy<br/>TLS com certificado curinga<br/>e arquivos públicos"]
        W["Aplicação Next.js<br/>resolve a loja pelo endereço"]
        K["Worker pg-boss<br/>8 filas e crons"]
        Z["Serviço de WhatsApp<br/>(Baileys)"]
        DB[("PostgreSQL 16<br/>dados, fila e outbox")]
        C --> W
        W --> DB
        K --> DB
        Z --> DB
    end

    W <-- "checkout hospedado<br/>e webhook" --> A["Gateway de pagamento<br/>(assinatura da plataforma)"]
    K --> M["E-mail transacional<br/>(SMTP)"]
    Z --> WA["WhatsApp"]

    subgraph CI["GitHub Actions"]
        V["7 etapas de validação:<br/>tipos, lint, testes e build"] --> I["3 imagens Docker"]
    end
    I --> R["GitHub Container Registry"]
    R -- "deploy por SSH:<br/>migrations e subida" --> VPS
```

## Decisões técnicas

Seis das 12 decisões registradas no projeto. Todas, com mais detalhe, estão em [docs/decisoes-tecnicas.md](docs/decisoes-tecnicas.md).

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

As outras seis: cobrança sem tocar em dado de cartão, fila e crons no PostgreSQL em vez de Redis, dinheiro derivado em vez de marcado à mão, cada loja no próprio subdomínio, testes separados pelo custo de rodar e o worker com as mesmas regras da aplicação.

## Qualidade e entrega

- **697 testes automatizados:** 568 unitários, sobre funções puras e sem infraestrutura, e 129 de integração contra um PostgreSQL real, com as mesmas migrations do deploy, que testam também o que só existe em SQL.
- **TypeScript em modo estrito** em toda a aplicação e **lint com zero avisos tolerados**.
- **CI em 7 etapas** a cada push em `master`: typecheck da aplicação e do worker, lint, testes unitários, testes de integração, validação do schema, conferência das migrations e build.
- **Entrega pela mesma esteira:** 3 imagens Docker (aplicação, migrador e proxy) publicadas no GitHub Container Registry e deploy por SSH, que aplica as 48 migrations versionadas e sobe os serviços. Nada é compilado no servidor.

## IA no desenvolvimento

Desenvolvi o Agendarium com agentes de código: Claude Code até setembro de 2026 e Codex desde então. Arquivos de instruções desde a raiz trazem a stack, as regras que não podem ser quebradas e o mapa da documentação. São 5 subagents especializados (backend e banco, frontend e design system, DevOps, texto de interface e QA), 16 skills por domínio, como migrations e guarda de multi-tenant, e um hook que impede edição fora de uma branch de trabalho. Antes de mexer numa área, o agente lê a página da funcionalidade e o registro datado de decisões. Ele não faz commit, push nem merge: eu reviso o código gerado, e a promoção para `master` passa por uma rotina que só eu disparo, com a bateria completa de validação.

## Status

No ar em [agendarium.net](https://agendarium.net), em fase de validação. A loja de demonstração roda com dados fictícios, recriados a partir do seed do projeto.

## Contato

Guilherme Hassã · [hassa.dev.br](https://hassa.dev.br) · [LinkedIn](https://www.linkedin.com/in/guilhermehassa/) · [contato@hassa.dev.br](mailto:contato@hassa.dev.br)
