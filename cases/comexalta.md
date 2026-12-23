---
title: "Comexalta: provável não é certeza"
description: Case da Comexalta, sistema de inteligência de comércio exterior e operação para agentes de carga e despachantes. Como apontar quem provavelmente importa cada produto num país que não publica essa lista, com nota de confiança e motivo, uma IA que lê e-mails e documentos e deixa o trabalho pronto para uma pessoa aprovar, e o caminho da primeira versão às lojas de aplicativo em uma semana.
---

# Comexalta: provável não é certeza

**Período:** dezembro de 2026 até hoje · **Papel:** idealização, pesquisa, arquitetura, código e operação · **Estado:** no ar em app.comexalta.com.br, com aplicativo na App Store e no Google Play; em avaliação por um agente de carga · **Atualizado em:** 23/12/2026

> Resumo em uma frase: o Brasil não publica quem importa cada produto, então a Comexalta cruza registros públicos, aponta os prováveis importadores e exportadores e mostra o motivo e o grau de confiança de cada um, no mesmo sistema em que o agente de carga cuida dos embarques.

**Sobre este case.** Ele mostra o problema, as decisões, a engenharia e os números. Ficam de fora o código, a lista de fontes, os pesos da nota de confiança e qualquer dado de cliente.

## 1. Contexto e problema

O agente de carga vive de duas coisas: encontrar empresas que importam ou exportam e não deixar a carga parar. As duas esbarram em informação espalhada.

- **Quem importa o quê não é público.** As estatísticas oficiais mostram produto, país, porto e município, mas não o nome da empresa. Quem prospecta trabalha com indicação, lista antiga ou plataforma paga.
- **O mercado e a operação não se falam.** O relatório de mercado fica num lugar, a carteira numa planilha e as cargas em outra. Ninguém avisa que o imposto do produto de um cliente mudou.
- **O atraso custa caro e a prova se perde.** Cada dia de armazenagem ou de contêiner parado é cobrado. Contestar exige saber o que aconteceu em cada dia, e isso está em e-mails.
- **O trabalho chega por e-mail.** Fatura comercial, romaneio e conhecimento de embarque vêm em PDF, em inglês, e alguém confere um contra o outro a olho.

A pergunta de produto foi: **dá para ajudar esse agente só com dado público e com os documentos dele, sem fingir uma certeza que o dado não dá?**

## 2. Princípios

| Princípio | O que significa na prática |
|---|---|
| **Provável não é certeza** | Toda empresa indicada vem com confiança alta, média ou baixa e com os motivos. A tela diz "estimativa" e avisa que a indicação não prova uma importação |
| **O número é do sistema, não da IA** | Prazo, imposto, armazenagem e conferência de peso e valor são calculados por código. A IA lê, resume e redige |
| **Nada sai sozinho** | Resposta de e-mail, aviso ao cliente e classificação do produto são rascunhos. Uma pessoa confere e envia |
| **Mercado ligado à carteira** | Uma mudança de regra só vira aviso quando atinge um produto ou uma origem de um cliente |
| **Se falhar, volta** | Nenhuma versão vai ao ar sem que um robô abra as telas antes e depois da troca |

## 3. Como o sistema chega a um "provável"

O ponto de partida é o que existe: estatística por produto e município, cadastro de empresas e registros públicos de quem tem autorização para operar com certos produtos.

```mermaid
flowchart LR
  P[Produto pesquisado] --> M[Onde ele entra<br/>municípios e países]
  P --> R[Quem tem registro público<br/>ligado ao produto]
  M --> C[Cruzamento por empresa<br/>atividade, porte, habilitação]
  R --> C
  C --> N[Nota de confiança<br/>alta, média ou baixa]
  N --> L[Lista com o motivo<br/>de cada empresa]
  L --> H[Pessoa decide<br/>quem procurar]
```

O resultado é uma lista que pode passar de trezentas empresas para um único produto. Cada linha abre o "por que está na lista". O caminho inverso também existe: a ficha de uma empresa mostra o que ela provavelmente importa e exporta, com a mesma nota. Empresas do mesmo grupo podem ser juntadas, e quem já é cliente pode ser escondido.

![Pesquisa de empresas por produto, com a nota de confiança e os motivos da primeira empresa abertos](../assets/comexalta/pesquisa.png)

*A pesquisa por produto. Os motivos ficam a um clique. Nomes, CNPJs e contatos foram trocados nesta imagem.*

**O limite, dito com clareza.** Ainda não medi a taxa de acerto dessa lista. Isso exige comparar as indicações com uma lista real de importadores, e só um cliente pode autorizar esse uso. Enquanto a medição não existe, o sistema não promete porcentagem.

## 4. A caixa de entrada que trabalha

A equipe traz o e-mail com os anexos. A IA diz do que se trata, dá a urgência, procura a carga, lista o que está pendente e escreve o rascunho da resposta.

![Caixa de entrada com o resumo do e-mail, a pendência de cada parte e o rascunho da resposta](../assets/comexalta/caixa.png)

*Um e-mail de exemplo, com empresas inventadas. A IA achou as divergências nos anexos e escreveu a resposta ao exportador; o envio é da pessoa.*

Nos documentos, a divisão de trabalho é mais rígida. O Claude extrai os campos da fatura, do romaneio e do conhecimento de embarque. Depois disso, **a conferência é feita por código**: contas da fatura, pesos, volumes, partes e até o dígito verificador do contêiner.

![Conferência entre os documentos, com quatro erros, um ponto de atenção e os itens que conferem](../assets/comexalta/documentos.png)

*Documentos fictícios com erros plantados de propósito: o item que não fecha, o peso diferente e o contêiner com um dígito errado.*

A IA também responde perguntas sobre a carteira, como "quais cargas vencem o prazo livre esta semana?". Ela recebe a ficha das cargas com os custos já calculados e aponta quais respondem à pergunta; a tabela na tela vem do banco.

## 5. A operação, da chegada à contestação

- **Relógio do atraso:** cada dia da carga no terminal, com o custo e quem responde por ele, e um PDF de contestação.
- **Navios:** chegadas nos portos de Santos e Paranaguá, com o histórico de cada mudança de data.
- **Liberação:** o que falta para retirar cada carga.
- **Cotação:** a tabela de fretes da própria empresa vira opções com margem, armazenagem e tempo de trânsito.
- **Custo de chegada em 2026 e em 2027:** a mesma carga antes e depois da reforma tributária.
- **Regra nova:** a mudança oficial é lida e cruzada com os produtos da carteira.

![Relógio do atraso de uma carga de exemplo, com o custo e o responsável de cada dia](../assets/comexalta/relogio.png)

*O sistema calcula o custo de cada dia e a equipe marca quem responde por ele. A carga e o cliente são de exemplo.*

## 6. No bolso de quem está no porto

O aplicativo para iPhone, iPad e Android não é o site numa moldura. Ele faz o que só o celular faz: avisa quando o navio muda de data, fotografa os documentos, registra vistoria e entrega com foto, hora e local, e lê o número do contêiner.

![Três telas do aplicativo: início, ficha da carga e navios](../assets/comexalta/app.png)

*Início, ficha da carga e navios, com cargas de exemplo.*

Para quem já trabalha com um assistente de IA, há um **conector MCP** só de leitura: a pessoa consulta cargas, navios e mercado de dentro do Claude, com as mesmas permissões que tem no sistema.

## 7. Uma semana, da primeira versão às lojas

| Data | O que entrou |
|---|---|
| **15/12** | Primeira versão da demonstração no ar |
| **16/12** | Leitura de documentos por IA, pesquisa de prováveis importadores e exportadores, ajuda em cada tela |
| **17/12** | Perfis por área, verificação em duas etapas, robô que confere as telas antes de publicar |
| **18/12** | Nome e marca Comexalta, sistema em inglês, aplicativo para Windows |
| **19/12** | Caixa de entrada, custo de 2027, conector MCP, relógio do atraso |
| **20/12** | Revisão geral, teto diário de gasto com IA, retenção de dados pela LGPD |
| **22/12** | Aplicativo publicado na App Store e no Google Play |

**Como foi feito:** com agentes de IA (Claude Code) escrevendo o código, sob a minha direção na pesquisa, nas regras de negócio, nas decisões de arquitetura e no aceite de cada entrega. A velocidade também veio do que já estava pronto nos produtos anteriores: servidor, backup, rotina de publicação e padrão de segurança.

## 8. Arquitetura e segurança

```mermaid
flowchart LR
  U[Navegador e Windows] --> CF[Cloudflare]
  A[iPhone, iPad e Android] --> CF
  K[Claude, por MCP] --> CF
  CF --> CA[Caddy] --> APP[Next.js<br/>telas, API e regras]
  APP --> DB[(PostgreSQL)]
  APP --> IA[Claude API]
  F[Fontes públicas] --> T[Rotinas de coleta] --> DB
  DB --> B[Backup cifrado<br/>fora do servidor]
```

- **Publicação que se desfaz sozinha.** A versão nova sobe numa cópia ao lado, um robô abre as telas e só então ocorre a troca. Se algo quebrar no ar, a imagem anterior volta.
- **Acesso por função.** Convite pessoal, verificação em duas etapas, perfis por área e registro de acessos.
- **IA com limite.** Teto diário de gasto e resposta em formato validado antes de chegar à tela.
- **Rotina com prova.** Cada coleta registra quando rodou, e a parada gera aviso.

A infraestrutura é a mesma dos outros produtos, contada no [case de recuperação de desastre](infraestrutura.md) e no de [segurança e governança](seguranca-governanca.md).

## 9. Números

| Medida | Em 23/12/2026 |
|---|---|
| Telas do sistema | 66 |
| Código do sistema (TypeScript) | cerca de 22,6 mil linhas |
| Código do aplicativo | cerca de 5,3 mil linhas |
| Testes automáticos | 113 |
| Linhas de estatística de importação e exportação | cerca de 12 milhões |
| Empresas na base | cerca de 525 mil |
| Idiomas | português e inglês |

São números de construção, não de resultado de negócio. Tempo poupado e clientes conquistados só entram aqui depois de medidos em uso real.

## 10. Lições

- **Dizer "provável" aumenta a confiança.** Uma lista com motivo pode ser contestada linha a linha. Uma lista sem motivo só pode ser aceita ou ignorada.
- **Dado público não vem pronto.** Um navio chamado "Navios Domino" foi lido como linha de título e parou a coleta de um porto inteiro. Cada fonte precisa de um teste com o caso estranho.
- **Quem confere também precisa ser conferido.** O robô de publicação chegou a testar o site que já estava no ar em vez da cópia nova. Passava sempre. Só percebi ao verificar qual endereço ele abria.
- **A IA rende mais com fronteira clara.** Ler e redigir ficou com o modelo; somar, comparar e calcular prazo ficou com o código. Cada erro passa a ter um dono.

## 11. Próximos passos

1. **Medir o acerto** da lista de prováveis com um conjunto real e autorizado, e publicar o método junto com o número.
2. **Medir o tempo** da conferência de documentos antes e depois, com uma equipe em operação.
3. **Ligar a caixa de entrada ao e-mail da empresa**, para a pessoa não precisar trazer as mensagens.

## 12. Stack e código

Next.js 16 · React 19 · TypeScript · PostgreSQL (PGlite no desenvolvimento) · Claude API · MCP · Expo e React Native · Tauri no Windows · Python nas coletas · Docker numa VM ARM na Oracle Cloud em São Paulo, atrás do Caddy e do Cloudflare.

O código é privado. Em entrevista mostro a arquitetura e o sistema com dados de exemplo. O site do produto é [comexalta.com.br](https://comexalta.com.br), e há um vídeo curto de cada tela no [canal da Comexalta](https://www.youtube.com/@Comexalta).
