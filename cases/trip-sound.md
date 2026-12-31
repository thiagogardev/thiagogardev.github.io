---
title: "Trip Sound: trocar o motor sem trocar o volante"
description: Case do sistema de gestão sob medida da Trip Sound Auto Care, loja automotiva premium em São Paulo. Um ERP de prateleira na nuvem guardava os dados, mas não respondia às perguntas do balcão. Em três dias, um sistema próprio com a mesma organização de telas que a equipe já conhecia, notas fiscais, estoque, financeiro, PDV e a consulta pela placa com a garantia de cada serviço. Em produção desde 28/12/2026, com aplicativo na App Store e no Google Play.
---

# Trip Sound: trocar o motor sem trocar o volante

**Período:** dezembro de 2026 até hoje · **Papel:** idealização, levantamento com a loja, arquitetura, código, migração dos dados e operação · **Estado:** em produção desde 28/12/2026; aplicativo na [App Store](https://apps.apple.com/br/app/id6851447347) e no [Google Play](https://play.google.com/store/apps/details?id=br.com.tripsound.app) desde 26/12/2026 · **Atualizado em:** 31/12/2026

> Resumo em uma frase: a loja tinha um ERP que guardava tudo e não respondia a nada; em três dias saiu um sistema próprio, com a mesma organização de telas que a equipe já usava, para ninguém reaprender, e com a pergunta que o balcão mais faz respondida em um campo: "o que já foi feito neste carro e o que ainda está na garantia?".

## 1. Contexto e problema

A Trip Sound Auto Care é uma loja de serviços automotivos premium na zona leste de São Paulo: películas, PPF, som, centrais multimídia, estética. A loja vende garantia: película e PPF têm prazos longos, e o cliente volta para cobrar.

O sistema da loja era um ERP de prateleira na nuvem, acessado por área de trabalho remota. Ele emitia nota, baixava estoque e guardava os pedidos desde 2020. O problema não era falta de função, era outro:

- **Não respondia às perguntas do balcão.** O cliente chega e pergunta se a película ainda está na garantia. O sistema não tinha cadastro de veículo: a placa ficava escrita na observação do pedido, em 79% dos 6.904 pedidos. Responder exigia abrir o pedido de venda, voltar dois anos na data e caçar pedido por pedido.
- **Era lento.** Cada tela passava pela área de trabalho remota. Quem toca a operação reclamava da lentidão.
- **Não dava para mudar.** Produto fechado, sem customização e sem API. Sem ordem de serviço própria; cartão e PIX só como texto na observação.
- **Os dados estavam presos.** O contrato proíbe robôs e raspagem de tela. Sair dele exigia um caminho oficial para os dados.

E havia uma restrição que valia mais que todas as outras: **quem usa o sistema não gosta de tecnologia**. Trocar de ERP costuma custar semanas de treinamento e uma queda de produtividade no balcão. Dar à equipe um sistema novo com outra cara seria trocar um problema por outro.

## 2. A decisão: trocar o motor sem trocar o volante

A promessa à loja foi simples: *"você me mostra as telas e as funções que usa e o que quer melhorar, e eu faço igual e melhor, na mesma organização"*.

- **O volante fica.** Os menus por módulo, a ordem dos itens, a janela com as abas de acesso e manutenção, os nomes dos campos, os botões e as teclas de atalho (Insert para incluir item, F4 para a lista de preços, F2 a F9 no caixa) seguem o que a equipe já fazia de olhos fechados. Organização de tela não se copia como código: reproduzi a disposição e os atalhos, nunca nome, logo, ícones ou textos do produto anterior.
- **O motor é novo.** Banco próprio, nossos servidores, cadastro de veículo de verdade, garantia por produto, notas fiscais por API, auditoria de tudo e ajuda em cada tela.

*Todas as telas deste case usam um banco de demonstração: clientes, placas, carros e valores são fictícios.*

![Pedido de venda com as abas Acesso e Manutenção, a ficha do veículo e os itens do serviço](../assets/trip-sound/pedido.png)

*O pedido de venda, que é também a ordem de serviço. A disposição, as abas e as teclas (Insert, Enter, Del, F4) são as que a equipe já usava; a ficha do veículo, embaixo da placa, é nova.*

## 3. Resultado

| Antes | Depois |
|---|---|
| Garantia: abrir o pedido de venda, voltar dois anos e caçar pedido por pedido | Digita a placa e vê tudo o que foi feito no carro, com a data de fim da garantia de cada item e a situação ("na garantia", "vencida") |
| Placa como texto solto na observação | Veículo cadastrado pela placa; desde 08/12/2026 a janela do veículo mostra só placa, marca, modelo e ano. As placas antigas foram lidas das observações na migração |
| Telas por área de trabalho remota | Sistema web direto no navegador, no computador ou no celular; pesquisas em dezenas de milissegundos |
| Produto fechado | Pedido da loja por áudio de WhatsApp vira tela nova no mesmo dia |
| Dados presos no fornecedor | 7.977 pedidos desde 2020, com clientes, produtos e notas de entrada, migrados pelo backup oficial |
| Cópia do banco guardada num computador da loja | Backup de hora em hora fora do servidor, cópia imutável e restauração testada |

**Em números, nos três primeiros dias:**

- do pedido ao sistema no ar em ambiente de teste: **menos de um dia**;
- **43 commits** e cerca de **37 mil linhas** de TypeScript;
- **faturamento, estoque, financeiro, PDV, RH** e **notas fiscais** (NF-e, NFC-e, devolução, carta de correção, cancelamento, inutilização), além de 15 relatórios com impressão e Excel;
- manual dentro do sistema com **147 tópicos**: F1 abre a ajuda da tela aberta;
- a consulta pela placa com garantia: **pedida por áudio e publicada no mesmo dia**.

**Como foi feito:** com agentes de IA (Claude Code) escrevendo o código, e comigo no levantamento com a loja, nas regras de negócio, nas decisões de arquitetura e na verificação de cada entrega no navegador antes de publicar. O mesmo método que reconstruiu o ERP do grupo depois do ransomware.

![Consulta O que foi feito no carro: a placa digitada mostra o carro, o dono e cada serviço com a data de fim da garantia](../assets/trip-sound/carro-placa.png)

*A pergunta do balcão respondida em um campo: a placa traz o carro, o dono e tudo o que foi feito nele desde o primeiro pedido, com a garantia de cada item. Clicar na linha abre o pedido.*

![Painel do Faturamento com os totais do mês, vendas por mês e os produtos mais vendidos](../assets/trip-sound/painel.png)

*Painel do Faturamento, a primeira tela depois do login.*

**Em 31/12/2026**, o sistema tem 108 commits, cerca de 52 mil linhas de TypeScript e 181 tópicos no manual.

O que ainda não tenho, e o case vai mostrar quando tiver: a medição de tempo das mesmas operações antes e depois. Ela depende do dia a dia da loja, que volta a abrir em 04/01/2027 já no sistema novo.

## 4. Arquitetura

```mermaid
flowchart LR
  U[Balcão, caixa e escritório<br/>navegador, computador ou celular] -->|HTTPS| CF[Cloudflare]
  CF --> CA[Caddy<br/>HTTPS, CSP, IP real]
  CA --> APP[App Next.js<br/>telas e regras de negócio]
  APP --> DB[(Postgres<br/>só rede interna)]
  APP --> F[Focus NFe<br/>API de notas] --> S[SEFAZ]
  DB --> B1[Backup diário<br/>30 dias]
  DB --> B2[Cópia de hora em hora<br/>fora da nuvem principal]
  B2 --> B3[B2 imutável<br/>e cópias cifradas]
```

- **Next.js 16, React 19 e TypeScript:** telas leves renderizadas no servidor e ações que validam e gravam numa transação.
- **Drizzle ORM com dois bancos de mesma API:** PGlite embarcado no desenvolvimento (sem instalar nada) e Postgres 16 em produção.
- **Focus NFe** para NF-e e NFC-e, com o XML e o DANFE montados por nós.
- **Docker Compose na Oracle Cloud em São Paulo**, a mesma infraestrutura que sustenta os outros sistemas do grupo, com o mesmo esquema de backup e recuperação ([case de infraestrutura](infraestrutura.md)).

## 5. Decisões de engenharia

- **O pedido de venda é a ordem de serviço e baixa o estoque pela diferença.** A loja abre o pedido quando o carro entra e vai acrescentando o que faz. A cada gravação o sistema compara os itens de antes com os de agora e lança só a diferença; excluir devolve tudo. Isso vale também para os pedidos migrados.
- **Garantia por produto, com o grupo como padrão.** Cada produto ou grupo tem a garantia em meses. A consulta soma os meses à data do serviço. O prazo de uma película é cadastrado uma vez, no grupo, e vale para todas.

  ![Grupos de produtos com a coluna Garantia (meses)](../assets/trip-sound/grupos-garantia.png)

  *A garantia cadastrada uma vez no grupo vale para todos os produtos dele; o produto pode ter a sua.*

- **Placas reconhecidas no texto.** Um reconhecedor de placas no modelo antigo e no Mercosul leu as observações de anos de pedidos e criou os veículos ligados aos clientes. O mesmo reconhecedor serve à busca: o atendente digita a placa do jeito que vier.
- **Nada grava duas vezes.** Clique duplo, tecla repetida ou internet lenta reenviando não duplicam pedido, venda ou baixa de estoque: cada envio tem uma chave única, e a repetição devolve o resultado já gravado.
- **Migração só por caminho oficial.** Os dados saíram do backup oficial do banco que o próprio sistema gera, restaurado num servidor descartável. O script de migração pode rodar quantas vezes for preciso; na virada, rodou uma última vez com o backup do dia.
- **Manual dentro do sistema.** Para quem não gosta de tecnologia, a ajuda precisa estar onde a dúvida aparece: F1 em qualquer tela abre o tópico daquela tela, com o passo a passo, os campos, as regras e o que a tela não faz.

  ![Manual do sistema com busca e os tópicos por módulo](../assets/trip-sound/ajuda.png)

  *O manual inteiro, com busca. Escrever a ajuda tela por tela também achou defeitos antes de a equipe achar.*

- **Segurança sem atrito.** Entrada com senha e código de 6 dígitos de aplicativo autenticador, auditoria de cada gravação e de cada login. Para o atrito não virar reclamação, a opção "manter conectado neste computador por 30 dias" veio no mesmo dia em que o pedido chegou.
- **Sem "virar" pela metade.** Como a venda baixa o estoque, os dois sistemas não podem rodar em paralelo. A virada foi de uma vez, com a loja fechada no recesso: último backup, ensaio, migração e conferência ([seção 7](#7-a-virada-para-produção)).

## 6. Lições

- **A dor que vende não é a lista de funções.** O sistema antigo tinha quase tudo. Faltava responder à pergunta do balcão. Um campo de placa bem resolvido vale mais que dez módulos.
- **Interface conhecida é requisito, não detalhe.** Para quem não gosta de tecnologia, o custo de reaprender é maior que o ganho de qualquer tela nova. Manter a organização das telas tirou o treinamento da conta.
- **O dado ruim do passado tem valor.** A placa escrita à mão na observação parecia lixo. Lida com cuidado, virou o histórico de cada carro desde 2020.
- **Documentar acha defeito.** Ao escrever a documentação técnica, apareceram duas coisas que o código não fazia como o texto dizia. Saíram do texto e entraram na lista de correções.

## 7. A virada para produção

A virada foi em 28/12/2026, com a loja em recesso, na ordem que o risco pedia:

1. **Ensaio antes de gravar.** O backup do dia foi restaurado num servidor descartável e a migração rodou primeiro numa cópia do banco de produção.
2. **Conferência contra a origem.** Pedidos, valor total vendido, notas de entrada e saldo do estoque tinham de bater com o sistema antigo. Bateram: 7.977 pedidos e 2.299 notas de entrada nos dois lados, com o mesmo total.
3. **Cópia do banco, e só então a gravação.** Os dados definitivos entraram às 13h05.
4. **Nota fiscal por último.** Enquanto nenhuma nota valia, dava para voltar atrás. A emissão de verdade foi ligada às 13h14, continuando a numeração do sistema antigo.

O sistema está pronto para emitir, mas a primeira nota de verdade ainda não saiu: ela vem com a primeira venda, na reabertura.

## 8. O aplicativo

A loja também trabalha fora do balcão, e o cliente quer pedir orçamento sem ligar. O aplicativo atende os dois: primeira linha de código em 23/12/2026, lançamento na [App Store](https://apps.apple.com/br/app/id6851447347) e no [Google Play](https://play.google.com/store/apps/details?id=br.com.tripsound.app) em 26/12/2026, para iPhone, iPad e Android.

![Telas do aplicativo Trip Sound: início, serviços, um serviço e o pedido de orçamento](../assets/trip-sound/app.jpg)

*O aplicativo do cliente, nas telas publicadas nas lojas.*

- **Para o cliente:** os serviços, a loja e o pedido de orçamento com fotos do carro, sem criar conta.
- **Para a equipe:** com o mesmo login e o código de 6 dígitos do sistema, os pedidos que chegam, os orçamentos e o pedido de venda, na rua ou na oficina.
- **Um código só.** Expo e React Native para os três aparelhos. O aplicativo conversa com o sistema por uma API própria, e as regras de negócio ficam no servidor, num lugar só.
- **Dados do cadastro protegidos.** Quem revisa o aplicativo nas lojas entra numa demonstração que nunca consulta o banco da loja.

Em teste, para a versão 1.1: avisos no celular, vistoria de entrada com fotos e assinatura, agenda da oficina, aprovação do orçamento pelo cliente e o histórico do carro dele.

## 9. Atualizações de 08/12/2026

- **Ficha dos carros antigos:** 5.230 fichas de veículo preenchidas com o modelo (a maioria também com marca e cor) a partir das observações dos pedidos antigos, sem sobrescrever o que já estava preenchido.
- **App de computador:** o sistema também abre num aplicativo próprio para Windows, com download no site da loja.
- **PIX do PDV:** a venda paga por PIX no balcão entra já baixada na conta do banco cadastrada no sistema.
- **Sem venda sem estoque:** produto sem saldo não entra no pedido de venda nem no PDV.
- **Estoque igual ao antigo:** cadastro de produtos nas mesmas 9 abas, locais de estoque, ajuste de produto e os relatórios de estoque.

## 10. Próximos passos

- Medir o tempo das mesmas operações antes e depois, com a loja aberta.
- Acompanhar as primeiras notas (NF-e e NFC-e) em produção.
- NFS-e, a nota de serviço, que ainda é emitida fora do sistema.
- Versão 1.1 do aplicativo nas lojas.
- Cadastro dos prazos de garantia por grupo de produto, com a loja.
- Financeiro do sistema antigo, que fica num banco separado e ainda não foi migrado.
