---
title: "Trip Sound: trocar o motor sem trocar o volante"
description: Case do sistema de gestão sob medida da Trip Sound Auto Care, loja automotiva premium em São Paulo. Um ERP de prateleira na nuvem guardava os dados, mas não respondia às perguntas do balcão. Em três dias, um sistema próprio com a mesma organização de telas que a equipe já conhecia, notas fiscais, estoque, financeiro, PDV e a consulta pela placa com a garantia de cada serviço.
---

# Trip Sound: trocar o motor sem trocar o volante

**Período:** dezembro de 2026 até hoje · **Papel:** idealização, levantamento com a loja, arquitetura, código, migração dos dados e operação · **Estado:** no ar em ambiente de teste com os dados reais migrados; virada para produção em preparação · **Atualizado em:** 13/12/2026

> Resumo em uma frase: a loja tinha um ERP que guardava tudo e não respondia a nada; em três dias saiu um sistema próprio, com a mesma organização de telas que a equipe já usava, para ninguém reaprender, e com a pergunta que o balcão mais faz respondida em um campo: "o que já foi feito neste carro e o que ainda está na garantia?".

## 1. Contexto e problema

A Trip Sound Auto Care é uma loja de serviços automotivos premium na zona leste de São Paulo, da qual sou sócio: películas, PPF, som, centrais multimídia, estética. A loja vende garantia: película e PPF têm prazos longos, e o cliente volta para cobrar.

O sistema da loja era um ERP de prateleira na nuvem, acessado por área de trabalho remota. Ele emitia nota, baixava estoque e guardava os pedidos desde 2020. O problema não era falta de função, era outro:

- **Não respondia às perguntas do balcão.** O cliente chega e pergunta se a película ainda está na garantia. O sistema não tinha cadastro de veículo: a placa ficava escrita na observação do pedido, em 79% dos 6.904 pedidos. Responder exigia abrir o pedido de venda, voltar dois anos na data e caçar pedido por pedido.
- **Era lento.** Cada tela passava pela área de trabalho remota. O sócio que toca a operação reclamava da lentidão.
- **Não dava para mudar.** Produto fechado, sem customização e sem API. Sem ordem de serviço própria; cartão e PIX só como texto na observação.
- **Os dados estavam presos.** O contrato proíbe robôs e raspagem de tela. Sair dele exigia um caminho oficial para os dados.

E havia uma restrição que valia mais que todas as outras: **quem usa o sistema não gosta de tecnologia**. Trocar de ERP costuma custar semanas de treinamento e uma queda de produtividade no balcão. Dar à equipe um sistema novo com outra cara seria trocar um problema por outro.

## 2. A decisão: trocar o motor sem trocar o volante

A promessa ao sócio foi simples: *"você me mostra as telas e as funções que usa e o que quer melhorar, e eu faço igual e melhor, na mesma organização"*.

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
| Produto fechado | Pedido do sócio por áudio de WhatsApp vira tela nova no mesmo dia |
| Dados presos no fornecedor | 6.904 pedidos, 1.713 produtos e 2.230 clientes desde 2020 migrados pelo backup oficial |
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

O que ainda não tenho, e o case vai mostrar quando tiver: a medição de tempo das mesmas operações no sistema antigo e no novo, feita na virada para produção.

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
- **Migração só por caminho oficial.** Os dados saíram do backup oficial do banco que o próprio sistema gera, restaurado num servidor descartável. O script de migração pode rodar quantas vezes for preciso; na virada, roda uma última vez com o backup do dia.
- **Manual dentro do sistema.** Para quem não gosta de tecnologia, a ajuda precisa estar onde a dúvida aparece: F1 em qualquer tela abre o tópico daquela tela, com o passo a passo, os campos, as regras e o que a tela não faz.

  ![Manual do sistema com busca e os tópicos por módulo](../assets/trip-sound/ajuda.png)

  *O manual inteiro, com busca. Escrever a ajuda tela por tela também achou defeitos antes de a equipe achar.*

- **Segurança sem atrito.** Entrada com senha e código de 6 dígitos de aplicativo autenticador, auditoria de cada gravação e de cada login. Para o atrito não virar reclamação, a opção "manter conectado neste computador por 30 dias" veio no mesmo dia em que o pedido chegou.
- **Sem "virar" pela metade.** Como a venda baixa o estoque, os dois sistemas não podem rodar em paralelo. A virada é de uma vez: último backup no fim do expediente, migração, conferência por amostragem e a loja abre no dia seguinte no sistema novo.

## 6. Lições

- **A dor que vende não é a lista de funções.** O sistema antigo tinha quase tudo. Faltava responder à pergunta do balcão. Um campo de placa bem resolvido vale mais que dez módulos.
- **Interface conhecida é requisito, não detalhe.** Para quem não gosta de tecnologia, o custo de reaprender é maior que o ganho de qualquer tela nova. Manter a organização das telas tirou o treinamento da conta.
- **O dado ruim do passado tem valor.** A placa escrita à mão na observação parecia lixo. Lida com cuidado, virou o histórico de cada carro desde 2020.
- **Documentar acha defeito.** Ao escrever a documentação técnica, apareceram duas coisas que o código não fazia como o texto dizia. Saíram do texto e entraram na lista de correções.

## 7. Atualizações de 08/12/2026

- **Ficha dos carros antigos:** 5.230 fichas de veículo preenchidas com o modelo (a maioria também com marca e cor) a partir das observações dos pedidos antigos, sem sobrescrever o que já estava preenchido.
- **App de computador:** o sistema também abre num aplicativo próprio para Windows, com download no site da loja.
- **PIX do PDV:** a venda paga por PIX no balcão entra já baixada na conta do banco cadastrada no sistema.
- **Sem venda sem estoque:** produto sem saldo não entra no pedido de venda nem no PDV.
- **Estoque igual ao antigo:** cadastro de produtos nas mesmas 9 abas, locais de estoque, ajuste de produto e os relatórios de estoque.

## 8. Próximos passos

- Virada para produção, com a medição do tempo das mesmas operações antes e depois.
- NFS-e (serviço) e NFC-e em produção.
- Cadastro dos prazos de garantia por grupo de produto, com a loja.
- Migração do segundo banco do sistema antigo, com o cadastro completo de clientes e o financeiro. *Feito em parte em 08/12/2026:* os clientes e os campos de cadastro do sistema antigo foram importados; falta o banco do financeiro.
