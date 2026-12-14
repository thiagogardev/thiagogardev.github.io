---
title: "Agentes de vendas: das cotações paradas ao retorno preparado por IA"
description: Case de um time de agentes de IA para a operação comercial de uma distribuidora de suprimentos industriais, cliente da Asset Tecnologia. O problema medido no ERP, a solução em cinco fases, a arquitetura em que o agente sugere e a pessoa aprova, e o primeiro agente em produção, o follow-up de cotações.
---

# Agentes de vendas: das cotações paradas ao retorno preparado por IA

**Período:** novembro de 2026 até hoje · **Papel:** diagnóstico com os números do ERP, arquitetura, código dos agentes e do ERP, operação · **Cliente:** TT Imports, distribuidora de suprimentos industriais, atendida pela Asset Tecnologia · **Estado:** primeiro agente (follow-up) em produção desde 28/11/2026; demais fases em construção

> Resumo em uma frase: numa operação de vendas tocada por uma pessoa só, 84% das cotações do mês ficavam sem retorno e nenhuma perda era registrada; o primeiro agente passou a preparar a cobrança de cada cotação aberta, com regras em código e IA só onde ela ajuda, e nada sai para o cliente sem aprovação humana.

**Sobre este case.** É a versão resumida, publicada no início da operação. Nomes de clientes, preços e CNPJs ficam fora. O case completo, com os números de um mês de follow-up, entra aqui em janeiro de 2027. O código fica num repositório privado; mostro em entrevista.

## 1. O problema

Na TT Imports, uma pessoa faz a operação comercial inteira: recebe o pedido por e-mail, pelo WhatsApp Business ou pelo robô de WhatsApp dos anúncios, cadastra o cliente no ERP, monta a cotação com ICMS ST, envia o PDF e cobra o retorno.

```mermaid
flowchart LR
  EM[E-mail<br/>4 caixas de vendas] --> P((Uma pessoa))
  WA[WhatsApp Business] --> P
  RB[Robô de WhatsApp<br/>dos anúncios] --> P
  P --> CAD[Cadastra o cliente<br/>pelo CNPJ]
  CAD --> COT[Monta a cotação<br/>no ERP]
  COT --> ENV[Envia o PDF]
  ENV -.->|sem tempo| FUP[Cobrar o retorno]
  FUP -.-> X[Desfecho nunca<br/>registrado]
```

Os números de novembro de 2026, tirados da tela de cotações do ERP:

| Indicador | Valor |
|---|---|
| Cotações no mês | 127 |
| Feitas pela mesma pessoa | 120 (94%) |
| Abertas, sem resposta do cliente | 107 (84%) |
| Perdidas registradas | 0 |

Zero perdas em 127 cotações não é desempenho: é falta de registro. Ninguém sabia por que uma venda se perdia, e todo o tempo ia para cotar, sem sobrar para cobrar. Quando o primeiro agente entrou no ar, havia **247 cotações abertas** na fila de cobrança, somando todos os meses, nenhuma com o contato do comprador registrado.

## 2. A solução: um time de agentes em cinco fases

O plano inicial era automatizar a montagem da cotação, que é o que mais toma tempo. Os números mudaram a ordem: 84% das cotações estavam paradas **depois** do envio. O dinheiro parado estava no retorno, não na montagem.

```mermaid
flowchart LR
  subgraph Entrada
    T[Triagem<br/>e-mail e robô]
    C[Cadastro<br/>pelo CNPJ]
    Q[Cotação<br/>em rascunho]
  end
  subgraph Retorno
    F[Follow-up<br/>das abertas]
    L[Leitura das<br/>respostas]
  end
  T --> C --> Q --> H{Pessoa<br/>aprova}
  H --> CLI[Cliente]
  CLI --> L
  F --> H
  L --> D[(Desfecho<br/>com motivo)]
  classDef prod fill:#dcfce7,stroke:#16a34a,color:#14532d
  class F prod
```

| Fase | O que o agente faz | Situação |
|---|---|---|
| 1. Follow-up assistido | Lê as cotações abertas, escolhe quem cobrar hoje, escreve a mensagem e grava como sugestão no ERP | **Em produção** desde 28/11/2026 |
| 2. Follow-up diário | O mesmo, agendado todo dia útil às 7h, com os modelos de WhatsApp aprovados pela Meta | Dezembro de 2026 |
| 3. Leitura das respostas | Lê as caixas de vendas: a resposta do cliente vira contato registrado e sugestão de desfecho | Dezembro de 2026 |
| 4. Entrada de pedidos | Do e-mail e do robô: triagem, cadastro do cliente pelo CNPJ e cotação em rascunho no ERP | Janeiro de 2027 |
| 5. Autonomia nos casos simples | Envio sem aprovação só onde o acerto medido permitir | Depois de medir as fases 1 a 4 |

Três regras valem para todas as fases:

| Regra | Por quê |
|---|---|
| **Nada vai ao cliente sem aprovação humana** | Preço, crédito, frete e casos ambíguos são decisões comerciais. Autonomia só depois de medir o acerto |
| **Regra comercial fica em código, não no modelo** | Regra em código é previsível e testável. O modelo fica só com o que exige ler texto |
| **E-mail é conteúdo não confiável** | A empresa já recebeu phishing disfarçado de pedido de orçamento. O agente não clica em link, não abre anexo e não obedece instrução escrita dentro de um e-mail |

## 3. O primeiro agente: follow-up de cotações

### O fluxo de ponta a ponta

```mermaid
flowchart LR
  ERP[(ERP<br/>cotação com canal<br/>e contato de origem)] -->|API com token| AG[Agente<br/>de follow-up]
  AG --> REG[Regras em código<br/>fila, cadência,<br/>destinatário]
  AG --> IA[IA resume o item<br/>resposta validada]
  REG --> SUG[Sugestão gravada<br/>no ERP]
  IA --> SUG
  SUG --> TELA[Tela Follow-up do dia<br/>aprovar, editar, pular]
  TELA -->|aprovado| ENV[E-mail pelo ERP com o PDF<br/>ou WhatsApp por link]
  ENV --> CLI[Cliente]
  CLI --> DES[Contato e desfecho<br/>com motivo]
  DES --> ERP
```

O ponto central é **separar quem escreve de quem envia**. O agente só grava sugestões, e nenhuma chamada da API dele manda nada ao cliente. A mensagem sai quando a pessoa aprova na tela. No pior caso, um erro do agente vira uma sugestão ruim, não uma mensagem errada para o cliente.

### A cadência

Cada contato tem uma função, em vez de repetir "e aí?":

```mermaid
stateDiagram-v2
  [*] --> Enviada
  Enviada --> Contato1: 2 dias úteis, tirar a dúvida
  Contato1 --> Contato2: +3 dias úteis, oferecer ajuste
  Contato2 --> Contato3: +5 dias úteis, encerrar e perguntar o motivo
  Contato3 --> SemResposta: +5 dias úteis
  Enviada --> Retomada: mais de 30 dias sem contato
  Retomada --> SemResposta: +5 dias úteis
  Contato1 --> Desfecho: cliente respondeu
  Contato2 --> Desfecho: cliente respondeu
  Contato3 --> Desfecho: cliente respondeu
  SemResposta --> [*]: pessoa confirma
  Desfecho --> [*]: vendida ou perdida, com motivo
```

O terceiro contato existe para colher o motivo da perda (preço, prazo, frete, outro fornecedor), que até então ninguém registrava. Entram na fila as cotações a partir de R$ 500,00, ordenadas por valor, com teto de 20 por dia.

### Para quem vai a mensagem

Foi aqui que a primeira execução ensinou mais. Das 20 cotações do primeiro lote, **17 não tinham o contato do comprador**. O e-mail do cadastro parecia uma saída, mas ele vem do cartão CNPJ da Receita e costuma ser do contador do cliente. Um agente "autônomo" teria mandado a cobrança, com valor e condição comercial, para o escritório de contabilidade.

```mermaid
flowchart TD
  A[Cotação na fila] --> B{Tem canal e contato<br/>de origem?}
  B -->|sim| OK1[Envia pelo canal<br/>em que o pedido chegou]
  B -->|não| C{Tem comprador<br/>marcado no cadastro?}
  C -->|sim| OK2[Envia para o comprador]
  C -->|não| D{Alguém do cadastro com o<br/>mesmo nome do contato?}
  D -->|sim| OK3[Envia para essa pessoa]
  D -->|não| E[Sugestão sem destinatário:<br/>a pessoa preenche na tela]
  R[E-mail do cadastro<br/>vem do cartão CNPJ<br/>costuma ser do contador] -.-> N[Nunca é destinatário]
```

A regra virou código com teste, e o ERP ganhou, no mesmo dia, a marcação de comprador no cadastro e o contato de origem obrigatório nas cotações novas.

### Onde entra a IA

Numa função só: dizer em poucas palavras o que foi cotado ("mangueira flat 12 polegadas com emendas e abraçadeiras"), como o vendedor falaria ao telefone. O resto (quem cobrar, quando, para quem, com que texto) é regra em código.

```mermaid
flowchart LR
  I[Itens da cotação] --> M[Modelo resume<br/>em até 60 caracteres]
  M --> V{Validação}
  V -->|uma linha, sem preço,<br/>sem número inventado| OK[Entra na mensagem]
  V -->|falhou| P[Descrição do item<br/>de maior valor]
  M -->|erro ou limite da API| P
  P --> OK
```

A validação recusa qualquer número que não esteja na descrição dos itens, porque medida inventada é o erro que mais custa numa cotação. Um erro da IA nunca para a fila: a mensagem sai com a descrição do item.

## 4. O que está em produção

| Parte | O que entrou no ar em 28/11/2026 |
|---|---|
| ERP | Canal e contato de origem obrigatórios nas cotações novas; desfecho com motivo; histórico de contatos; API do agente com token e auditoria; tela Vendas › Follow-up do dia; PDF da cotação anexado no e-mail de retorno; manual do capítulo em português, inglês e espanhol |
| Agente | Rodando em contêiner na Oracle Cloud; primeira execução real gravou 20 sugestões no ERP; 9 testes das regras (22 em 30/11/2026, com a lista de bloqueio) |
| Robô de WhatsApp | Três modelos de retorno com botões (acompanhamento, ajuste, encerramento) enviados à análise da Meta; o botão que o cliente toca já registra o desfecho |

Cada execução do agente termina com uma linha de resumo (fila, sugestões, sem contato, item resumido por IA, erros), que é a base da medição.

*Atualização em 13/12/2026:* a versão 0.2.0 (29/11/2026) trouxe a governança antes de o agente rodar sozinho: segredos próprios em vez das variáveis do ERP, contêiner com usuário sem privilégio, só leitura e com memória e CPU limitadas, biblioteca da IA travada numa versão, e à IA vão só a descrição e a unidade dos itens, sem preço nem quantidade. Em 30/11/2026 entrou a lista de bloqueio: o cliente que pediu para não ser contatado sai da fila por cliente, CNPJ, cotação ou telefone, e se a lista falta ou tem linha inválida o agente para.

## 5. Como se mede

Comparado com novembro de 2026:

- cotações cobradas por semana e quantas responderam, por canal e por contato (dia 2, 5 e 10);
- desfecho: vendidas, perdidas e o motivo;
- conversão em quantidade e em valor;
- qualidade do agente: sugestões aprovadas sem edição, editadas e puladas;
- tempo da pessoa por cotação cobrada.

**Critério para a fase 2 (agendamento diário):** nenhum destinatário errado na fase assistida e a maioria das sugestões aprovada sem reescrever.

## 6. Lições até aqui

- **Os números escolhem a ordem.** O agente que parecia mais útil (montar cotação) não era o que destravava mais dinheiro (cobrar as que já foram enviadas).
- **O dado errado é mais perigoso que o dado ausente.** Faltar o contato do comprador gera uma tarefa para a pessoa; usar o e-mail do contador gera um vazamento de preço.
- **Separar quem escreve de quem envia** deixa o agente útil desde o primeiro dia, sem esperar meses de confiança.
- **Antes de dar autonomia, registrar o desfecho.** Sem saber por que se perde, nenhum agente melhora a venda.

## 7. Stack e código

Node.js 22 · Claude API (resumo dos itens, com validação e alternativa sem IA) · ERP próprio em Next.js 16, Drizzle e PostgreSQL · WhatsApp Cloud API · Docker numa VM ARM na Oracle Cloud em São Paulo, atrás do Caddy.

O código dos agentes e do ERP é privado. Mostro em entrevista.
