---
title: "Escrituro: do mercado ao produto no ar em dois dias"
description: Case do Escrituro, sistema para escritórios de contabilidade construído para igualar e superar o Contmatic Phoenix. Pesquisa com fontes datadas, definição revisada por agente independente, fundação publicada em produção, tudo em dois dias com agentes de IA sob direção humana, e a versão 0.65.0, com SPED, folha, eSocial e IA, dez dias depois. Em dezembro de 2026, a versão 0.87.0, com IA que responde pelos números do escritório e conferência com as tabelas oficiais da reforma.
---

# Escrituro: do mercado ao produto no ar em dois dias

**Período:** novembro de 2026 até hoje · **Papel:** idealização, direção da pesquisa, arquitetura, código, verificação e publicação · **Estado:** versão 0.87.0 no ar (13/12/2026), Fases 0 a 4 entregues e Fase 5 em andamento; pilotos no próprio grupo do autor e, desde 17/11/2026, num escritório de contabilidade externo

> Resumo em uma frase: em dois dias de trabalho, saí de uma pergunta ("dá para construir um sistema para escritórios de contabilidade igual ou melhor que o Contmatic Phoenix?") para um produto com nome, domínio registrado, pesquisa de mercado com 659 fontes datadas, definição de produto revisada por um agente independente e a primeira fase do sistema funcionando em produção, com domínio, certificado e backup. No mesmo dia, o módulo Contábil da Fase 1 entrou no ar, construído sobre um inventário de 233 funções dos sistemas líderes. Dez dias depois, o sistema chegou à versão 0.65.0, com SPED, Lucro Presumido e Real, folha e eSocial, departamento legal, IA e reforma de 2027. Um mês depois, na 0.87.0 (13/12/2026), ganhou uma IA que responde perguntas sobre os números do escritório citando a origem, IBS e CBS conferidos com a calculadora oficial e um painel mensal do que o sistema fez pelo escritório.

## 1. Contexto e problema

No dia anterior eu tinha construído o [Clinalta](clinalta.md), um sistema para clínicas, em um dia, para testar se o método que usei no ERP do meu grupo industrial servia a um produto comercial. Serviu. A pergunta seguinte foi se ele aguentava um mercado maior, mais regulado e com um produto de sete módulos que conversam entre si: o escritório de contabilidade.

A régua escolhida foi o Contmatic Phoenix, o sistema de escritório mais conhecido do Brasil. Três motivos para o alvo: o meu grupo paga um escritório externo, e seus sete CNPJs servem de primeiro cliente real; fiscal, contábil, folha, patrimônio, legal, honorários e portal exigem arquitetura, não só telas; e a reforma tributária (CBS e IBS informativos em 2026, CBS plena e Simples híbrido em 2027) obriga todos os fornecedores a reescrever o motor fiscal, o que abre uma janela para quem nasce sem legado.

Duas condições que eu coloquei: não fazer "mais um", entendendo antes como os sete líderes funcionam; e apostar no visual cinza, denso e governado por teclado do Phoenix, contra a maré do flat branco, porque é o que o analista de escritório conhece e porque densidade é produtividade.

## 2. Método em cinco etapas

As quatro etapas do Clinalta ganharam uma quinta, a revisão independente da definição antes de qualquer código, e a verificação passou a incluir a publicação. Cada etapa tem critério de saída; nada segue sem passar por ele.

```mermaid
flowchart LR
  P[1. Pesquisa<br/>6 frentes em paralelo<br/>fonte e data em tudo] --> S[2. Síntese<br/>relatório de mercado<br/>definição de produto]
  S --> R{3. Revisão<br/>agente independente<br/>31 pontos}
  R -- corrige --> S
  R -- aprovada --> C[4. Construção<br/>Fase 0: fundação<br/>reaproveita Clinalta e ERP]
  C --> V{5. Verificação<br/>148 asserções, navegador,<br/>produção na VPS}
  V -- falhou --> C
  V -- passou --> OK[No ar<br/>domínio e backup]
```

1. **Pesquisa em seis frentes paralelas.** Seis agentes, cada um com um recorte e perguntas fechadas: líderes de mercado; fiscal e reforma tributária; contábil, patrimônio e legal; folha e eSocial; dores, preços e integrações; e o padrão visual do Phoenix, com cores medidas pixel a pixel nas capturas. Regra: toda afirmação com fonte e data, lacuna declarada em vez de inventada.
2. **Síntese em dois documentos.** Um relatório de mercado com uma tabela obrigação x leiaute x prazo x fonte e doze lacunas ordenadas, e uma definição de produto em onze seções: visão, personas, módulos por fase, normas como requisitos, integrações, arquitetura, padrão visual, modelo comercial, roteiro, riscos e nomes.
3. **Revisão independente.** Um agente que não escreveu a definição a conferiu contra as notas e o relatório. Apontou 31 problemas, todos corrigidos: fases desalinhadas, critérios de pronto amarrados a datas de 2027, LALUR citado no Lucro Presumido, cota de IA por empresa que custaria mais que a mensalidade, política "nunca bloquear" sem definição exata.
4. **Construção da Fase 0.** Reaproveitei do Clinalta e do ERP o que já estava provado (login, 2FA, sessões, auditoria, unidade de isolamento) e escrevi o resto: carteira de empresas, motor de obrigações, catálogo com fonte, tarefas, protocolos, fila, biblioteca de componentes Phoenix.
5. **Verificação e publicação.** Tipos e lint limpos, 148 asserções em quatro suítes, fluxo completo no navegador e, no dia seguinte, publicação na VPS com domínio, certificado, backup diário e banco incluído na rotina de dumps.

O que ficou comigo: a pergunta, as restrições, a leitura crítica, as decisões de produto e a aceitação. O que ficou com a IA: volume, paralelismo, consistência e a revisão cruzada.

## 3. O que a pesquisa revelou

A disputa no escritório de contabilidade não é por função. Os sete líderes (Contmatic, Domínio, Alterdata com Prosoft, Fortes, Questor, SCI, Makro) cobrem o tripé fiscal, contábil e folha há décadas. A diferença está em desempenho, relação comercial, previsibilidade das atualizações e na reforma tributária que ninguém absorveu de forma nativa.

| Achado | Evidência (04/11/2026) | O que muda no produto |
|---|---|---|
| "Nuvem" é virtualização de aplicativo Windows | Phoenix Cloud e Domínio Web entregam programas Delphi por virtualização; relatos de "lerdo demais", "cai muito", ECF de quatro horas num servidor de 64 GB | Web nativa com a densidade e o teclado do desktop, SPED gerado em segundo plano com fila visível |
| Contratos prendem e preço é sob consulta | Fidelidade de 12 meses com multa de 100%, IGP-M com piso de 4%, dados removidos na rescisão; só a Makro publica tabela | Plano por faixa de empresas, sem fidelidade, exportação completa inclusive após o cancelamento |
| Atualização quebra o que funcionava | Regressões no SPED da Contmatic (07/2026) e na NF da Fortes (06/2026); eSocial trocou de esquema quatro vezes em quatro meses; nenhum fornecedor publica quais leiautes suporta | Página pública de conformidade por obrigação, versão, nota técnica e vigência; regras parametrizadas por período de apuração, não por versão do software |
| A reforma é módulo colado | EFD ICMS/IPI e EFD-Contribuições não apuram CBS e IBS; Simples híbrido em 2027; CNPJ alfanumérico em todos os leiautes | IBS e CBS modelados no documento, na apuração e no plano de contas desde o início; CNPJ como texto em todo o banco |
| A automação federal tem preço conhecido | Integra Contador custa de R$ 3 a R$ 5 por empresa ao mês; procurações e-CAC expiram em cinco anos | Carteira de certificados e procurações com alerta de vencimento desde a Fase 0; custo do Serpro repassado sem margem oculta |
| Gestão do escritório é "ferramenta paralela" | Usuários do Domínio precisam de outra ferramenta; Acessórias, Nibo e Gestta vivem dessa lacuna | Agenda de obrigações gerada por regra, protocolo, tarefas, honorários e portal no núcleo do produto |
| O Phoenix é cinza, denso e governado por teclado | Fundo #F0F0F0, cabeçalho de grade #808080, seleção #0078D7, Segoe UI 12 px, 18 px por linha, raio zero, Ctrl+Enter abre consulta | Biblioteca de componentes com esses tokens medidos, não "inspirada" neles |

Uma lição de processo: a revisão independente pegou erros que eu mesmo teria deixado passar. Dois exemplos: o LALUR só existe no Lucro Real, e o MIT da DCTFWeb é um JSON que o sistema gera, não um arquivo que ele lê.

## 4. Decisões de produto

Oito princípios inegociáveis, cada um ligado a uma dor comprovada. Entraram na definição antes da primeira linha de código.

- **Os dados são do escritório e do cliente dele.** Exportação total a um clique: arquivos SPED, eventos eSocial com recibos, leiautes TXT dos concorrentes, CSV de tudo.
- **Nunca bloquear por cobrança.** Inadimplência nunca para o que tem prazo legal; o que para, depois de 60 dias, é abrir empresa, usuário e competência novos.
- **Preço previsível.** Duas ofertas, sem módulo avulso: a completa, com todos os módulos em faixas por número de empresas, e uma de gestão do escritório como porta de entrada; usuários ilimitados, sem fidelidade. A tabela vai na proposta comercial e não é publicada no site.
- **Rápido e denso.** Página em menos de um segundo, grade de 18 px por linha, Enter avança, Esc cancela, Alt+letra aciona o botão.
- **Nada se perde.** Lançamento, documento e evento nunca sofrem alteração de conteúdo; correção gera estorno ou nova versão com motivo; auditoria em toda tabela.
- **Conformidade por leiaute versionado e pública.** Cada obrigação tem versão com vigência e o sistema escolhe pela competência; uma página pública lista o que é suportado.
- **Relacionamento dentro do sistema.** Portal, WhatsApp, protocolo, tarefas e honorários fazem parte do produto.
- **Suporte humano com prazo.** Chamado com número, resposta no mesmo dia útil, notas de versão antes de cada atualização, janela fora do fechamento.

Três decisões de escopo: começar pelo contábil e pelo fiscal do Simples, com as empresas do meu grupo como primeiro cliente; deixar as declarações estaduais legadas para a carteira real, não para o catálogo; e manter o visual Phoenix contra a maré, testando as cinco telas principais com contadores ao lado das capturas originais.

## 5. O que foi construído na Fase 0

A fundação: o que todas as fases vão usar e o que um escritório já consegue operar para controlar prazos. O escritório é a unidade de isolamento; toda tabela carrega o seu id, e a empresa cliente e a competência ativas vivem na sessão, como no Phoenix.

| Módulo | O que faz | Origem |
|---|---|---|
| Acesso | Login com senha, verificação em duas etapas, sessões por aparelho, desconexão remota | Reaproveitado do Clinalta |
| Escritório e perfis | Um login, um perfil por escritório (administrador, gerente, fiscal, contábil, folha, legal, financeiro, consulta), restrito a todas as empresas ou às marcadas; compromisso de acesso do suporte escrito na ajuda | Adaptado: a clínica virou escritório, e a empresa cliente é um segundo nível |
| Carteira | Empresas com apelido, CNPJ numérico ou alfanumérico validado, regime por vigência (mudar abre nova linha, nunca sobrescreve), indicadores que ligam obrigações (funcionários, ICMS, ST, IPI, ISS, retenções), analistas responsáveis, certificado A1 cifrado, procurações com alerta de vencimento | Novo |
| Agenda de obrigações | Catálogo de 20 obrigações federais com norma, leiaute e versão; regras de prazo como funções puras (dia fixo, último dia útil, enésimo dia útil, data anual, 13º) com feriados nacionais e bancários e Páscoa calculada; posterga ou antecipa; geração por competência idempotente; situações com recibo e dispensa; avanço em lote; fechamento por módulo | Novo |
| Tarefas e protocolos | Pendências com responsável, prioridade e prazo; protocolos de entrega e recebimento com numeração sequencial e via para assinatura | Novo |
| Fila de trabalho | Rotinas longas enfileiradas com situação visível, preparadas para a geração de SPED em segundo plano | Novo |
| Painel e relatórios | Obrigações da competência por situação, próximos sete dias, carga por analista, vencimentos | Novo |
| Auditoria e exportação | Toda alteração campo a campo; acessos por empresa; nove tabelas em CSV, na hora | Reaproveitado |
| Padrão visual Phoenix | Tokens medidos, cerca de 40 ícones coloridos, menus de texto em cascata, toolbar com rótulos, janela com barra de status, faixa "Base ativa, Empresa ativa, Competência", teclado primeiro | Novo |
| Infra | Docker com Postgres e backup diário, rota de saúde, ajuda por capítulo, página de conformidade, escritório de demonstração | Reaproveitado |

### Telas do escritório de demonstração

As telas desta seção e da seção 6 são da versão 0.87.0, capturadas em dezembro de 2026. Os dados são fictícios, do ambiente local de demonstração, e os nomes das empresas (Alfa, Gama, Zeta) também.

![Painel da carteira da competência 11/2026: obrigações atrasadas, obrigações por situação, próximos sete dias e carga por analista](../assets/escrituro/painel.png)

*Painel da carteira, competência 11/2026, na interface no estilo dos sistemas contábeis de mesa: menu de texto, barra de ícones (Ativar, Empresas, Obrigações, Tarefas, Protocolos, Fiscal, Contábil, Fila, Painel, Administração, Ajuda) e a empresa ativa e a competência sempre visíveis. Abaixo, o alerta de obrigações atrasadas, as obrigações da competência por situação, os próximos sete dias e a carga por analista.*

![Painel fiscal de uma empresa do Lucro Real: documentos da competência, captura por NSU, receita e manifestação](../assets/escrituro/fiscal.png)

*Painel fiscal de uma empresa do Lucro Real: documentos da competência, captura por NSU, receita e manifestação, situação da competência no fiscal e os atalhos Captura, Documentos, Importar XML, Grade tributária, Apuração do Simples, Histórico de receitas e Relatórios.*

![Apuração do Simples Nacional de uma empresa do Anexo I, com receitas por atividade e memória da apuração](../assets/escrituro/simples.png)

*Apuração do Simples Nacional de uma empresa do Anexo I, com o Integra Contador em modo de demonstração (trial): empresa e parâmetros, receitas da competência por atividade com as marcas de ST, monofásico, exportação e ISS retido, memória da apuração e as apurações da competência.*

### Conformidade embutida

A definição mapeou 31 normas e leiautes como requisitos de software, com versão e vigência. As que já moldaram a Fase 0:

| Norma ou leiaute | O que exige | Como está no sistema |
|---|---|---|
| IN RFB 2.237/2024 alterada pela IN 2.248/2025 | DCTFWeb até o último dia útil do mês seguinte | Regra "último dia útil" no catálogo, com fonte |
| Res. CGSN 140/2018 e 183/2025 | PGDAS-D até o dia 20, com multa por atraso desde 01/01/2026 | Regra "dia 20 postergado" e aviso de atraso no painel |
| FAQ do FGTS Digital (Lei 8.036, art. 18) | Vencimento no dia 20, antecipado em feriado nacional ou bancário | Regra "dia 20 antecipado", com feriados bancários no calendário |
| EFD ICMS/IPI leiaute 020 e 021 | Leiaute 021 a partir de 01/01/2027 | Catálogo com vigência por versão; a competência escolhe o leiaute |
| CNPJ alfanumérico (IN RFB 2.229/2024) | Novos CNPJs com letras a partir de julho de 2026 | CNPJ como texto em todo o banco, validação com peso ASCII, formatação única |
| IN RFB 1.751/2017 (procuração e-CAC) | Procuração com prazo, exigida para transmitir pelo escritório | Procurações por empresa com data de fim e alerta 30 dias antes |
| LGPD arts. 37 e 46 | Registro das operações e segurança | Auditoria campo a campo, acessos por empresa, certificado e segredo de 2FA cifrados |

## 6. Fase 1, módulo Contábil: o piso do mercado e as lacunas que ninguém entrega

Com a Fase 0 no ar, a pergunta seguinte foi o que um módulo precisa ter para um contador considerá-lo completo. Em vez de adivinhar, uma segunda pesquisa, em seis frentes paralelas, inventariou função a função o que Contmatic, Domínio, Alterdata, Fortes, Questor, SCI, Makro e IOB documentam em público: 233 funções, classificadas em piso (quatro ou mais fornecedores), diferencial (um a três) e lacuna (ninguém). A Folhamatic, citada como referência, não existe mais: virou IOB Online Sistemas em 2020. O módulo Contábil foi construído a partir dessa lista, com o piso inteiro e as lacunas que cabem na fase.

O método mudou de escala: o núcleo (esquema de dez tabelas, funções puras de plano, partida dobrada, balancete, DRE, balanço e encerramento, leitor de OFX, regras de conciliação e 64 verificações novas) ficou comigo e com um agente; as 23 telas foram divididas entre quatro agentes em paralelo, cada um dono de uma pasta, sem tocar nos arquivos dos outros. A integração, os menus, a ajuda e a verificação ponta a ponta no navegador, com Playwright digitando o lançamento e importando o extrato, fecharam o ciclo.

| Piso do mercado | Como está no Escrituro |
|---|---|
| Plano de contas modelo com referencial da RFB, plano por empresa, código reduzido, natureza por conta | Modelo ITG 1000 com 182 contas em quatro níveis, copiado para cada empresa na primeira abertura; referencial da RFB preenchido na Fase 2 com a tabela oficial, nunca inventado |
| Lançamento com várias partidas, históricos padrão com variáveis, centros de custo, lotes, saldos iniciais | Partidas ilimitadas, Ctrl+M acrescenta linha, Ctrl+Enter ou F5 abre a consulta de conta, débitos e créditos precisam fechar na tela |
| Importação de OFX e conciliação por data, valor e histórico | Leitor OFX sem dependências; sugestão por lançamento existente de mesmo valor em até três dias ou por regra; o analista aprova, o sistema não grava sozinho |
| Balancete, razão, diário, DRE, balanço, apuração e zeramento | Todos em vídeo e impressão; encerramento mostra a simulação antes de gravar |
| Fechamento por competência com bloqueio | Competência fechada bloqueia gravar, excluir e restaurar |

| Lacuna que nenhum fornecedor documenta | Resposta no Escrituro |
|---|---|
| Numeração sequencial por livro conforme a ITG 2000 e estorno vinculado | Número por empresa que nunca se repete; estorno gera lançamento novo ligado ao original nos dois sentidos |
| Reabertura de período com motivo e trilha | Reabrir exige motivo e fica na auditoria, campo a campo |
| Lixeira com restauração | Excluir manda para a lixeira com motivo; restaurar devolve com o mesmo número |
| Regras de conciliação aprendidas das conciliações manuais | A regra nasce da conciliação feita pelo analista, por trecho do histórico, e vale para a empresa ou para todas |
| Painel de consistências antes da ECD | Saldos invertidos, lançamentos sem histórico, contas sem referencial, sem movimento, competências abertas e lixeira, num painel só |

### Telas do módulo Contábil

![Painel contábil: lançamentos da competência, conciliação pendente e plano de contas com 183 contas](../assets/escrituro/contabil.png)

*Painel contábil: lançamentos da competência, competência aberta, lixeira, conciliação bancária com linhas pendentes e plano de contas (183 contas, 133 analíticas). Os atalhos levam a Novo lançamento, Plano de contas, Balancete, Conciliação, Consistências, Históricos padrão, Centros de custo e Saldos iniciais.*

![Conciliação bancária com as linhas do extrato OFX e as sugestões de lançamento](../assets/escrituro/conciliacao.png)

*Conciliação bancária. Cada linha do extrato OFX traz a sugestão: um lançamento já digitado de mesmo valor em até três dias, ou a regra aprendida. O analista concilia com o lançamento existente, gera o lançamento conforme a regra, pede "aprender regra para este histórico" ou ignora com motivo.*

## 7. IA que responde pelo manual (RAG)

O Escrituro tem um manual com mais de duzentos tópicos, e a pergunta de uso ("como lanço a provisão de férias?") não deveria virar chamado. A Pergunte à Ajuda responde com RAG (Retrieval-Augmented Generation): primeiro recupera os trechos certos do manual, depois pede ao modelo que responda usando só esses trechos e citando de onde tirou.

| Etapa | Como funciona |
|---|---|
| Recuperação | BM25 local, sem custo e sem chamada externa: palavras sem acento reduzidas ao radical, siglas e códigos inteiros (S-1200, R-4010, CFOP), peso 4 para o título, 3 para o caminho da tela, 2 para o resumo e 1 para o corpo. Os 5 tópicos mais relevantes vão para o contexto, junto com o índice de todos os títulos |
| Geração | Claude responde só com o que está nesses tópicos; se o manual não cobre a dúvida, a resposta diz isso em vez de inventar |
| Conferência | Os tópicos citados na resposta são conferidos contra os enviados e viram links para o manual |
| Privacidade e custo | Vai só a pergunta, com CPF, e-mail e telefone mascarados; pergunta repetida na mesma versão vem do cache; limite de 100 por escritório por dia; cerca de US$ 0,05 por pergunta nova |
| Avaliação | Cada resposta tem "Ajudou? Sim ou Não". Os "Não" mostram onde o manual ou a busca falham |

Por que busca por palavra-chave e não por embeddings: o manual usa o mesmo vocabulário das telas, e quem pergunta usa os nomes que vê na tela. Nesse cenário o BM25 com radicais acerta bem e não tem custo nem dependência. A troca por busca híbrida (palavra-chave mais embeddings, com reranker) fica condicionada a medição: se os "Não" mostrarem perguntas que a busca não achou, monta-se um conjunto de teste com a resposta certa de cada pergunta e compara-se o acerto entre os 5 primeiros antes de mudar.

Além da Pergunte à Ajuda, a IA do Escrituro sugere a classificação de itens de nota e a conta da conciliação bancária usando como exemplos as regras que o próprio escritório já aprovou, e explica em linguagem simples os erros devolvidos pelo eSocial e pela EFD-Reinf. Antes de qualquer chamada, CPF, e-mail, telefone e chave Pix são pseudonimizados, e a resposta é reidratada no servidor. Em todos os casos a IA só sugere: quem grava é o analista, e cada decisão fica registrada.

## 8. Da fundação à 0.65 em cerca de dez dias

Entre 5 e 14 de novembro de 2026, o Escrituro foi da Fase 0 à versão 0.65.0, em 97 commits. O método dos dois primeiros dias virou rotina:

- **Entregas diárias e versionadas.** Cada versão tem número, nota datada nas Novidades da ajuda e commit próprio; a produção recebe a versão inteira, nunca pedaços.
- **Backup antes de cada versão.** Um dump do banco de produção antes de toda troca, além do backup de hora em hora, para que qualquer versão possa ser desfeita.
- **Testes por suíte.** Cada módulo nasce com a sua suíte (folha, eSocial, Reinf, ECD, importação e assim por diante), e todas rodam antes de publicar: de 4 suítes na Fase 0 para 65 na 0.65.0 e 83 na 0.87.0.
- **Validação na fonte oficial.** Arquivos SPED conferidos nos validadores da Receita (EFD ICMS/IPI no PVA; EFD-Contribuições e ECF no PGE) e eventos do eSocial e da EFD-Reinf enviados à produção restrita do governo, com recibo e totalizadores iguais à folha, centavo a centavo.
- **Regra escrita onde a norma deixa dúvida.** O que não está claro vira "regra adotada", documentada na ajuda e levada a um contador, em vez de suposição silenciosa.

| Área | O que está no ar na 0.65.0 |
|---|---|
| Contábil | Plano de contas, lançamentos, conciliação por OFX, balancete, DRE, balanço, demonstrações (DFC, DMPL/DLPA, notas explicativas), provisões de férias e 13º, patrimônio e CIAP |
| SPED e declarações | ECD, ECF, EFD ICMS/IPI, EFD-Contribuições, EFD-Reinf, DeSTDA e DEFIS |
| Regimes | Simples Nacional, Lucro Presumido e Lucro Real com e-Lalur e e-Lacs; PIS/COFINS só no regime cumulativo |
| Folha | Cálculo mensal, férias, 13º, rescisão, afastamentos, SST, dissídio e processo trabalhista; eSocial validado na produção restrita; DCTFWeb, FGTS Digital e pagamento pelo banco em CNAB 240 |
| Legal e federal | Departamento legal pela Redesim; certidões e caixa postal do e-CAC e do DTE pelo Integra Contador, com monitor diário |
| IA | Classificação de itens de nota e da conciliação a partir das regras já aprovadas, explicação dos erros do eSocial e da Reinf e Pergunte à Ajuda, com CPF, e-mail, telefone e chave Pix pseudonimizados antes de ir ao modelo |
| Relacionamento | Honorários, portal e app do cliente (PWA com a marca do escritório), painel do cliente, BI do escritório com metas por analista e pesquisa NPS |
| Reforma 2027 | CBS e IBS no regime regular com créditos de transição e simulador do Simples híbrido |
| ICMS ST e comércio exterior | Consulta de ICMS ST dos 27 estados; conferência das notas de importação, processo de importação com câmbio e simulador de custo de importação |
| Rotina fiscal | Captura de NF-e por NSU e pela chave de acesso, boletim fiscal semanal e PIS/COFINS monofásico no Simples (0.65.0, 14/11/2026; ver o [case do motor tributário](monofasico.md)) |

O piloto é o próprio grupo do autor, desde a competência 11/2026: roda em paralelo à contabilidade atual, sem transmitir declarações pelo Escrituro até a conferência dos primeiros meses. Desde 17/11/2026, um escritório de contabilidade externo também é piloto.

## 9. Da 0.65 à 0.87

Entre 14/11 e 13/12/2026, o Escrituro foi da 0.65.0 à 0.87.0, em mais 32 versões, com o mesmo rito: número, nota datada, backup antes e todas as suítes antes de publicar. O que mudou:

| Área | O que entrou |
|---|---|
| Pergunte aos números | Agente Claude com 6 ferramentas só de leitura (contas, saldos, DRE, movimento mensal, lançamentos e resposta) responde perguntas sobre os números da empresa; as citações são conferidas contra o que as ferramentas devolveram, e a IA tem teto mensal de gasto por escritório (0.74.0 e 0.74.1, 23/11) |
| Do número à origem | Do balancete, da DRE e do balanço ao razão e dele ao documento que gerou o lançamento, em 18 tipos de origem, cada um com link testado (0.73.0, 23/11) |
| Reforma tributária | IBS e CBS conferidos item a item com as tabelas da calculadora oficial da Receita, 616 de 616 casos iguais (0.72.0, 21/11); grupo IBS/CBS na NFS-e do escritório (0.70.0, 19/11) |
| Simples Nacional | Apuração por CNPJ base, matriz mais filiais (0.67.0, 14/11); Res. CGSN 196/2026, com a regra da 6ª faixa e as janelas do regime híbrido (0.82.0, 05/12) |
| Planejamento | Comparar regimes (Simples, Presumido e Real) com os 12 meses reais da empresa (0.76.0, 02/12) |
| Retenções | Os 200 subitens vigentes da LC 116, com IR, CSLL/PIS/COFINS, INSS e ISS por item, e órgão público pela IN RFB 1.234/2012 (0.78.0 a 0.81.0, 02 e 03/12) |
| Conformidade | A página pública de conformidade mostra o "verificado em" de cada regra, alimentado por uma vigia de fontes oficiais (0.79.0, 03/12) |
| Segurança e LGPD | Acesso do suporte só com liberação do escritório (0.69.0, 17/11); retenção automática com prazos por tipo de dado (0.83.0, 05/12); verificação em duas etapas obrigatória para administradores (0.84.0, 05/12); aparelho confiável, que mantém a sessão por 30 dias só com as duas etapas (0.85.1, 12/12) |
| Operação | Publicação sem parada desde 08/12, com a versão nova subindo ao lado da antiga; rotinas automáticas com registro de execução (30/11) |
| Valor para o escritório | Painel "O que o Escrituro fez pelo escritório": prazos, transmissões, notas que ninguém digitou, lançamentos automáticos, portal e honorários (0.86.0, 13/12); o mesmo resumo por e-mail aos administradores todo mês (0.87.0, 13/12) |
| Relacionamento | Ponte com o [Clinalta](clinalta.md) para o financeiro de médicos e clínicas (0.71.0, 20/11); app do cliente do escritório no iOS e no Android (App Store desde 23/11) |

Em 13/12/2026 entraram no site duas ferramentas gratuitas e públicas, em escrituro.com.br/ferramentas: um simulador do Simples com IBS e CBS dentro ou fora do DAS e uma calculadora de ICMS ST com MVA ajustada. Rodam no navegador, com o mesmo código fiscal do sistema.

O que ainda falta na 0.87.0: a transmissão do PGDAS-D em produção continua bloqueada até a tabela de atividades do Serpro ser conferida com a documentação oficial; o PIS/COFINS não cumulativo do Lucro Real ainda não é gerado na EFD-Contribuições; a alíquota da CBS de 2027 segue provisória até a resolução do Senado; a receita de órgão público no Simples (art. 25-A da Res. CGSN 196) ainda não entrou; e o split payment e a API pública ainda não foram feitos.

## 10. Números

Entre 4 e 5 de novembro de 2026, da primeira pergunta à publicação:

| Medida | Valor |
|---|---|
| Frentes de pesquisa em paralelo | 6 |
| Palavras de notas de pesquisa | 42.300 |
| Fontes distintas citadas com URL | 659 |
| Relatório de mercado | 8.500 palavras, 12 lacunas ordenadas |
| Definição do produto | 11.600 palavras, 11 seções, 31 normas e leiautes, 20 integrações, 6 fases, 13 riscos |
| Pontos da revisão independente aplicados | 31 |
| Arquivos versionados no commit inicial | 122 |
| Linhas de TypeScript | 7.876 |
| Tabelas no banco | 21 |
| Telas e rotas | 36 |
| Obrigações no catálogo padrão, com fonte | 20 |
| Asserções automatizadas | 148, em 4 suítes |
| Nomes candidatos checados no Registro.br | 10 |
| Tempo da decisão de publicar ao sistema respondendo na VPS | cerca de 30 minutos |

Depois do módulo Contábil, no mesmo 5 de novembro:

| Medida | Valor |
|---|---|
| Funções inventariadas nos sistemas líderes | 233 (103 piso, 97 diferenciais, 33 lacunas), 518 citações |
| Contas no plano modelo | 182, 132 analíticas |
| Tabelas no banco | 30 |
| Telas e rotas | 60, das quais 23 do contábil |
| Linhas de TypeScript | 14.460 |
| Asserções automatizadas | 212, em 5 suítes |
| Agentes construindo telas em paralelo | 4 |

Na versão 0.65.0, em 14 de novembro de 2026, recontado no repositório:

| Medida | Valor |
|---|---|
| Commits | 97 |
| Arquivos versionados | 1.030 |
| Linhas de TypeScript | 121.911 |
| Tabelas no banco | 159 |
| Migrations | 59 |
| Telas e rotas | 251 |
| Asserções automatizadas | 3.635, em 65 suítes |
| Tópicos do manual | mais de 200 |

Na 0.65.0, o que não estava feito, dito com a mesma clareza: a transmissão do PGDAS-D em produção estava bloqueada até a confirmação de um parâmetro da tabela de atividades do Serpro (o ambiente de demonstração só aceita o exemplo oficial); o PIS/COFINS não cumulativo do Lucro Real não era apurado, e a EFD-Contribuições saía só no regime cumulativo; eSocial e EFD-Reinf tinham sido validados na produção restrita, mas ainda não tinham movimento real em produção; a remessa CNAB 240 ainda precisava ser homologada com um banco; a alíquota da CBS de 2027 era parâmetro provisório até a resolução do Senado; e o piloto ainda não transmitia nada pelo Escrituro. O que segue em aberto na 0.87.0 está no fim da seção 9.

Na versão 0.87.0, em 13 de dezembro de 2026, recontado no repositório:

| Medida | Valor |
|---|---|
| Commits | 139 |
| Arquivos versionados | 1.153 |
| Linhas de TypeScript | 134.322 |
| Tabelas no banco | 167 |
| Migrations | 68 |
| Telas e rotas | 277 (219 telas e 58 rotas de servidor) |
| Asserções automatizadas | 4.590, em 83 suítes |

## 11. Lições

- **Medir vale mais que descrever.** O agente do padrão visual leu as cores das capturas do Phoenix pixel a pixel. Os tokens saíram exatos, e a primeira tela já parecia o original em vez de "inspirada" nele.
- **Revisão independente antes do código.** Trinta e um pontos corrigidos numa definição de 11 mil palavras, por um agente que não a escreveu. É barato comparado a descobrir no código que a cota de IA custaria mais que a mensalidade.
- **Datas externas não esperam o roteiro.** A definição amarrava critérios de pronto a janeiro de 2027. A revisão desamarrou: o leiaute 021 e o simulador do Simples híbrido entram na Fase 2, e a competência 01/2027 pode ser refeita depois a partir dos arquivos.
- **Dia útil é regra de negócio.** PGDAS-D posterga, FGTS Digital antecipa, e feriado bancário conta. O motor de prazos é função pura, testada contra o calendário real de 2026.
- **O validador oficial é o teste final.** A primeira rodada da ECF do Lucro Real no PGE devolveu dezenas de erros; a segunda, só os do ambiente. Um dos erros de outra declaração vinha de um traço longo copiado das descrições oficiais, que o próprio validador recusa.
- **O domínio certo é o .com.br.** O escrituro.com estava com um especulador desde abril. Para um produto brasileiro, o .com.br registrado direto no Registro.br resolve.

## 12. Roteiro: entregue e o que falta

As seis fases da definição, com o que já foi entregue e o que falta. Os portões continuam os mesmos: só contam com uso real.

1. **Fase 0, fundação.** No ar desde 05/11/2026; marca depositada no INPI em 09/11/2026, classe 42.
2. **Fase 1, contábil e fiscal do Simples.** Entregue entre 05 e 06/11/2026 (0.2 a 0.7): contábil, captura de NF-e e CT-e, NFS-e nacional, apuração do Simples e DEFIS, honorários e portal. Falta a transmissão do PGDAS-D em produção. Portão: um mês inteiro das empresas do piloto escriturado no sistema.
3. **Fase 2, regime normal e SPED.** Entregue entre 06 e 07/11/2026 (0.8 a 0.17): ICMS, IPI, ST e DIFAL, EFD ICMS/IPI, EFD-Contribuições, ECD, ECF, Reinf, DeSTDA, patrimônio e CIAP; EFD ICMS/IPI, EFD-Contribuições e ECF validadas nos programas oficiais. Falta o PIS/COFINS não cumulativo.
4. **Fase 3, folha e eSocial.** Entregue entre 07 e 09/11/2026 (0.18 a 0.45), com o Lucro Real, o e-Lalur e o e-Lacs: eventos aceitos na produção restrita e totalizadores conferidos com a folha. Portão: a folha de uma empresa do piloto fechada no sistema, com movimento real.
5. **Fase 4, legal, IA e carteira completa.** Entregue em 09 e 10/11/2026 (0.46 a 0.56): departamento legal, caixa postal federal, IA, app do cliente, BI, NPS e o roteiro de implantação do escritório piloto. Portão em andamento: os pilotos (o grupo e, desde 17/11/2026, um escritório externo) operando a carteira inteira.
6. **Fase 5, reforma plena e ecossistema (em andamento).** Começou na 0.58.0 com a reforma de 2027 no regime regular e o simulador do Simples híbrido. Entregue desde então: IBS e CBS na NFS-e (0.70.0), conferência com as tabelas oficiais da calculadora da Receita (0.72.0), comparação de regimes com os 12 meses reais (0.76.0) e a Res. CGSN 196/2026 no Simples (0.82.0). Falta: a alíquota definitiva da CBS, que depende da resolução do Senado, a receita de órgão público no Simples (art. 25-A da Res. CGSN 196), o split payment e a API pública. Portão: competência 01/2027 em diante apurada sem retrabalho.

## 13. Stack

Next.js 16.4 com server actions · React 19 · TypeScript · Tailwind 4 · Drizzle ORM · PGlite em desenvolvimento e PostgreSQL em produção · Docker numa VM ARM na Oracle Cloud em São Paulo, atrás do Cloudflare e do Caddy, com deploy sem parada. Convenções herdadas do grupo: dinheiro em centavos, datas sempre no fuso de São Paulo, toda tabela com o id do escritório, toda ação grava auditoria, nada se apaga.

## 14. Código

O repositório é privado: o produto é comercial e vai operar dados fiscais, contábeis e trabalhistas de terceiros. Pode ser apresentado em entrevista ou avaliação acadêmica com o escritório de demonstração. A definição do produto, o relatório de mercado e as notas de pesquisa existem no repositório e seguem este case.
