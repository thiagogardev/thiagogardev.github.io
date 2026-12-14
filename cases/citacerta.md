---
title: "Citacerta: a IA jurídica que cita ou se abstém"
description: Case completo do Citacerta, produto de IA para a advocacia brasileira em que nenhuma citação passa sem ser conferida na fonte oficial. Como o motor de verificação funciona, a peça que não inventa precedente, o conector para Claude e ChatGPT, a mesa de intimações, os cálculos previdenciários, o benchmark contra a IA sozinha e as fases, da primeira linha à versão 0.59.
---

# Citacerta: a IA jurídica que cita ou se abstém

**Período:** novembro de 2026 até hoje · **Papel:** idealização, pesquisa, arquitetura, código e operação · **Estado:** no ar em app.citacerta.com.br desde 09/11/2026, versão 0.59.2, aberto a escritórios piloto por convite

> Resumo em uma frase: um produto de IA para advogados construído em torno de uma regra: nenhuma citação passa sem ser conferida numa fonte oficial, e quando a fonte não confirma, o sistema diz "não localizado" em vez de dar um palpite. No benchmark próprio, acertou 97,6% dos casos e não deixou passar nenhuma citação errada; um modelo de ponta sozinho, sem acesso às bases, acertou 36%.

**Sobre este case.** Durante o primeiro mês o Citacerta ficou sob confidencialidade, e aqui havia só um [resumo sem o nome](ia-juridica.md). Decidi abrir: o diferencial do produto é mostrar o que confere e quanto erra, e isso não combina com silêncio. Este case mostra o problema, o método, como o motor funciona e os números. Continuam fora daqui o código, os prompts, o conjunto de teste, os custos e os nomes de escritórios do piloto.

## 1. Contexto e problema

Depois de construir o [Clinalta](clinalta.md) para clínicas e o [Escrituro](escrituro.md) para escritórios de contabilidade, perguntei se dava para fazer um "ERP jurídico com IA". Uma pesquisa em cinco frentes, com 139 fontes datadas, respondeu que sim, mas não como ERP amplo. Gestão de processos é commodity, e a IA de redação já vem incluída em planos baratos.

O buraco estava em outro lugar: **confiança**. Quase nove em cada dez advogados já usam IA generativa, e mais da metade aponta a alucinação como o maior risco. Os modelos redigem bem, mas citam precedentes que não existem, ou que existem e não dizem o que a peça afirma, com número, relator e data plausíveis. Tribunais brasileiros já multaram advogados por jurisprudência inexistente e oficiaram a OAB.

A literatura confirma que ligar um buscador ao modelo reduz o problema, mas não resolve. Estudos de Stanford mediram alucinação em perguntas jurídicas tanto em modelos de uso geral (Dahl et al., 2024) quanto em ferramentas jurídicas com recuperação de documentos (Magesh et al., 2024).

A pergunta de produto passou a ser: **como fazer uma IA jurídica em que o advogado possa confiar sem reler tudo?**

## 2. Princípios

Seis regras entraram na definição antes da primeira linha de código e valem para todas as telas.

| Princípio | O que significa na prática |
|---|---|
| **Citar ou se abster** | Toda afirmação apoiada num precedente precisa de uma fonte oficial recuperada. Sem fonte, o sistema não completa a lacuna: marca o item para revisão |
| **Conferir por entidades, não por semelhança** | Dois acórdãos podem ter texto parecido e ser de outro tribunal, outro relator ou outro ano. A semelhança serve para achar candidatos; a confirmação é feita pelos dados que identificam a decisão. No código, a regra está escrita assim: "parecido é erro" |
| **"Não localizado" é uma resposta válida** | Um falso "confere" custa uma multa; um "não localizado" custa uma conferência manual. O sistema erra para o lado da dúvida |
| **Dado pessoal não sai sem máscara** | Nomes, CPFs e outros identificadores viram marcadores antes de qualquer envio a um modelo de IA e voltam ao nome real só na resposta, dentro do sistema |
| **Medir antes de prometer** | Um conjunto de teste próprio mede o verificador a cada mudança, comparado com a IA sozinha |
| **O advogado decide, a ferramenta confere** | Cada resultado vem com o link da fonte oficial, e o que a IA fez e quem revisou fica numa trilha exportável |

## 3. Fases: o plano e o que aconteceu

O projeto técnico previa 24 semanas: fundação, verificador como produto isolado, mesa de intimações e, nos meses seguintes, redação com benchmark público e API. Com agentes de IA escrevendo código sob a minha direção, o que estava planejado para seis meses ficou pronto em cerca de três semanas. Cada versão tem um documento com o problema, a regra, os testes e o registro da publicação.

| Fase | Versões | O que entregou |
|---|---|---|
| **Fundação** | Fase 0 e 0.1.0 (08/11) | Esqueleto, testes ao vivo das fontes oficiais, login com verificação em duas etapas obrigatória desde o primeiro acesso, primeira carga do acervo |
| **Verificador** | 0.2.0 (09/11) | Conferência de citações com fonte oficial e relatório em PDF com código de integridade. Publicado em produção no segundo dia |
| **Mesa de entrada** | 0.3.0 a 0.25.4 (09 a 18/11) | Intimações coletadas duas vezes por dia, triagem, prazo sugerido com feriados locais, tarefas, alertas, casos com autos e CNIS lidos, OCR, pesquisa no acervo por significado, viabilidade descritiva, nomes mascarados antes da IA, exportação completa, cadastro por convite, planos e cobrança |
| **Dinheiro do escritório** | 0.20.0 a 0.23.0 (14 e 15/11) | Honorários e RPV montados a partir das próprias intimações, com alerta para pedir o destaque dos honorários a tempo, repasse ao cliente e caixa |
| **Peça que não inventa** | 0.26.1 a 0.41.0 (24 a 26/11) | Benchmark público v1 e rascunho de nove tipos de peça em que a IA não escreve citação, com papel timbrado em .docx e qualificação das partes tirada dos autos |
| **Conector** | 0.31.0 a 0.32.1 (25/11) | API e servidor MCP: buscar precedente, conferir citações e consultar a verificação de dentro do Claude ou do ChatGPT |
| **Bases vivas** | 0.33.0 a 0.38.1 (25/11) | Bases oficiais atualizadas toda madrugada, aviso quando um precedente citado muda, seguir um tema ou súmula, temas pendentes ligados ao caso |
| **Previdenciário** | 0.42.0 a 0.58.0 (26 e 27/11) | Explicar decisão, laudo, cálculo e carta do INSS ao cliente, prazo do recurso ao INSS, confronto do indeferimento com o CNIS, aposentadorias, tempo especial, qualidade de segurado, pensão por morte e planejamento |
| **Segurança** | 0.59.0 a 0.59.2 (29/11 a 09/12) | Auditoria de segurança completa, teto mensal de IA por escritório, limites por IP e por uso, contêiner sem root |

## 4. Como o motor de verificação funciona

O advogado cola a peça, venha ela de qualquer ferramenta de IA ou escrita à mão. O sistema extrai cada citação, procura nas bases oficiais e confere em cinco camadas. Cada citação recebe um resultado próprio, com o motivo e o link da fonte.

```mermaid
flowchart TB
  DOC[Peça do escritório] --> PSE[Pseudonimização por regras] --> EXT[Extração das citações] --> LOC[Localização exata: tribunal, classe, número, data]
  LOC --> CAM
  subgraph CAM[Conferência]
    direction LR
    C1[1 · Existência] --> C2[2 · Entidades] --> C3[3 · Vigência] --> C4[4 · Trecho literal] --> C5[5 · Sustentação]
  end
  CAM --> REL[Relatório por citação, com link oficial e código de integridade]
  REL --> ADV[Revisão do advogado, registrada na trilha]
```

| Camada | Pergunta | O que o advogado vê |
|---|---|---|
| **1. Existência** | O acórdão, tema ou súmula citado existe na fonte oficial? | "Confirmada" ou "Não localizada". Se a data citada cai fora do período coberto, "Fora da cobertura": o sistema não conclui que não existe |
| **2. Entidades** | Relator, órgão, data, classe, número e recurso interno batem? | "Divergente", dizendo qual campo não bate. Quando há mais de um acórdão possível, o relatório diz isso em vez de escolher um |
| **3. Vigência** | O tema ou a súmula continua valendo? | "Vigência comprometida" para tema cancelado ou revisado citado como vigente. No STJ, perto de um quarto dos temas já foi cancelado ou revisado |
| **4. Trecho** | O trecho entre aspas existe na ementa ou no inteiro teor? | "Divergente" se o trecho não está no original. Se o inteiro teor não foi publicado, vira aviso, não acusação |
| **5. Sustentação** | O original sustenta o que a peça afirma? | "Sustenta", "Sustenta em parte", "Não sustenta" ou "Não dá para concluir com o texto oficial disponível" |

Três decisões de engenharia sustentam a tabela:

- **A IA nunca é a fonte de verdade.** Existência, entidades, vigência e trecho são conferidos por código contra a base oficial. O modelo de linguagem entra só onde a linguagem ajuda: ler a peça e julgar se um texto oficial, já recuperado e conferido, sustenta uma afirmação. E mesmo aí ele precisa apontar o trecho literal em que se apoia.
- **Busca e verificação são coisas diferentes.** Para pesquisar precedentes, a busca é híbrida: primeiro a localização exata pelo número do tema, da súmula ou do acórdão (o que é achado assim nunca sai do topo), depois a busca por significado com embeddings e reordenação. Para verificar, nada de semelhança. Medi as duas formas de buscar num conjunto de 50 perguntas: a busca por palavras sozinha achava a resposta certa entre os dez primeiros em 10% dos casos; a híbrida, em 100%.
- **O que a base não cobre é dito, não escondido.** Um tribunal ainda não coberto vira "Fora da base", e não "Não localizado". Ausência de prova não é prova de ausência.

### A peça que não inventa

O rascunho de peça (inicial, réplica, recurso, quesitos, apelação, contrarrazões, manifestação sobre laudo, embargos e agravo interno) segue a mesma regra por construção, não por instrução:

1. O sistema recupera as fontes da base oficial e as entrega numeradas ao modelo.
2. **O modelo não escreve citação.** Ele só aponta para a fonte numerada e para o trecho em que se apoia.
3. O código confere se o trecho está literalmente no texto oficial. Se está, o próprio sistema escreve a citação com os dados oficiais. Se não está, ela sai do texto com a marca "[citação retirada: não conferida na fonte]".
4. Qualquer citação que o modelo tente escrever de memória, fora das fontes, recebe "[CITAÇÃO NÃO CONFERIDA]".
5. O advogado revisa e marca "revisada por mim", e isso fica registrado.

### O conector para Claude e ChatGPT

Muitos advogados já escrevem com um assistente de uso geral. Em vez de pedir que troquem de ferramenta, o Citacerta virou uma peça dentro dela: um servidor MCP e uma API com três ferramentas só de leitura (buscar precedente, conferir citações e consultar uma verificação). As instruções do servidor mandam buscar antes de citar e nunca trocar uma citação não localizada por outra de memória. Precedente não vigente volta marcado "não use como fundamento".

No primeiro uso real, dentro do Claude, uma súmula inexistente voltou como não localizada, e o assistente não a substituiu por uma inventada.

### Bases vivas e vigilância de precedentes

Uma verificação feita hoje pode ficar errada amanhã: um tema é revisado, uma súmula é cancelada. Toda madrugada o sistema atualiza as bases oficiais, detecta mudanças de situação e de tese e cruza com o que cada escritório citou nos últimos 12 meses. Quem citou recebe aviso e, nos casos graves, uma tarefa. O advogado também pode seguir um tema ou uma súmula sem ter citado. Na primeira rodada, a atualização encontrou 53 mudanças de situação que a base ainda não tinha, entre elas temas cancelados.

### Pseudonimização

Antes de qualquer envio a um modelo externo, CPF, CNPJ, NIT, número de benefício, CEP, e-mail, telefone e nomes de pessoas viram marcadores. O mesmo nome recebe sempre o mesmo marcador, para o texto continuar coerente. A detecção é feita por regras dentro do servidor, sem mandar nada para fora para descobrir o que mascarar. Órgãos públicos e empresas ficam como estão. Na dúvida, mascara.

## 5. Além da verificação: o dia a dia do escritório

A verificação é a porta de entrada, mas o advogado precisa de um motivo para abrir o sistema todo dia. Escolhi o previdenciário como primeira área: muito volume, regras de cálculo objetivas e um documento central, o extrato do CNIS, que dá para ler e conferir por código.

**Mesa de intimações.** As intimações do Diário de Justiça Eletrônico Nacional chegam duas vezes por dia pela OAB do escritório. Saber se a intimação é para o escritório é uma regra determinística. A IA lê o ato e diz a quem cabe a providência e qual o prazo, sempre com o trecho literal que sustenta cada leitura, e o código descarta o que não estiver no texto. A intimação cai numa de três faixas: "Sua providência", "Confira" ou "Só ciência"; na dúvida, "Confira". O prazo é contado por código, sem IA: dias úteis, recesso, feriados nacionais e locais tirados das portarias de cada tribunal, com a regra e os dias descontados à mostra. Na dúvida sobre um feriado, o dia fica fora da contagem, porque um feriado a mais empurra o vencimento.

**Casos com autos e CNIS.** O sistema lê o CNIS (vínculos, indicadores, lacunas) e os autos, e cada fato fica ligado à página de origem. Sobre isso vêm os cálculos, todos com o artigo de lei citado no teste:

- confronto do que o INSS contou com o CNIS do caso, feito por código;
- aposentadoria por idade, as quatro regras de transição da EC 103/2019 e tempo especial com conversão;
- qualidade de segurado e carência na data do fato, com benefício por incapacidade intercalado;
- pensão por morte com cotas e duração, inclusive se o falecido já tinha direito à aposentadoria no óbito;
- prazo do recurso ao INSS contado pela ciência da carta, com tarefa.

**Explicar ao cliente.** Sentença, acórdão, laudo, cálculo ou carta do INSS viram uma mensagem simples para o cliente, sem promessa de resultado, que o advogado revisa antes de mandar.

**Dinheiro do escritório.** O sistema reconstrói, pelas próprias intimações, as fases de honorários e RPV de cada processo e cria tarefa para pedir o destaque dos honorários antes do requisitório. Num teste com intimações reais de um tribunal federal, 13% traziam esse aviso de prazo.

## 6. O benchmark: Citacerta contra a IA sozinha

Uma frase como "confiável" não vale nada sem número. Montei um conjunto de 125 casos reproduzíveis, gerados a partir das bases oficiais com semente fixa, em quatro grupos: acórdãos em três formatos de citação, súmulas, temas e trecho atribuído. Metade certos, metade adulterados (número trocado, relator errado, tema cancelado citado como vigente, trecho que não está no original). Rodei o pipeline do produto e, como referência, um modelo de ponta sozinho, sem acesso às bases.

| Sistema | Acerto geral | Erradas apontadas | Erradas deixadas passar | Certas confirmadas | "Não sei" |
|---|---|---|---|---|---|
| **Citacerta** | **97,6%** | **97,3%** | **0 de 75** | **98,0%** | 2 |
| Modelo de ponta sozinho | 36,0% | 45,3% | 1 de 75 | 22,0% | 78 |

A leitura é mais interessante do que "a IA inventa". O modelo sozinho foi prudente: respondeu "não sei" em 78 de 125 casos. O problema é que prudência não é conferência. Ele confirmou só 22% das citações certas e deixou de apontar mais da metade das erradas. Em temas cancelados, acertou 0%; o Citacerta, 100%.

O benchmark também achou um defeito real no produto: quando a citação trazia o órgão antes da classe, o extrator lia errado e confirmava a citação com o órgão trocado. Corrigi o extrator e criei um teste para o caso. Esse foi o único ajuste no produto; o resto foram defeitos do próprio gerador de casos, filtrados antes do resultado. Antes do benchmark, uma avaliação interna com 1.299 casos sintéticos já tinha dado 100%, mas ela media a lógica com um só formato de citação. Foi o benchmark, mais variado, que encontrou o erro.

## 7. Segurança e conformidade

- **Acesso.** Verificação em duas etapas obrigatória desde o primeiro acesso, bloqueio por tentativas, limite por IP no login, sessões revogáveis e expiração por inatividade.
- **Auditoria de 29/11/2026.** Revisão completa do código. O que mudou:
  - a sessão passou a ser conferida pelo cookie assinado;
  - o uso da API e do MCP ganhou limite atômico, e cada escritório ganhou um teto mensal de gasto com IA;
  - um redirecionamento aberto foi fechado;
  - o conteúdo dos documentos passou a ser neutralizado antes de ir ao modelo, contra injeção de instruções;
  - o contêiner da aplicação passou a rodar sem root;
  - a auditoria das dependências ficou com zero vulnerabilidades.
- **Trilha.** Cada chamada de IA fica registrada junto com a revisão humana, exportável para o cliente ou para a OAB. Registros de acesso guardados por seis meses, como pede o Marco Civil.
- **Res. CNJ 615/2025 e Recomendação 01/2024 da OAB.** Termo de ciência para o cliente, revisão humana registrada e viabilidade só descritiva, sem um número único de "chance de ganhar".
- **LGPD.** O escritório é o controlador. A exportação completa sai em formato aberto, com o resumo criptográfico de cada arquivo. O cancelamento é em um clique, com exclusão em 30 dias. Hospedagem e banco ficam em São Paulo; os fornecedores de IA só recebem texto já pseudonimizado.
- **Cópias.** Backups cifrados antes de sair do servidor, que guarda só a chave pública (sem a chave certa, nada é enviado), mais uma cópia imutável separada.

## 8. Números

| Indicador | Valor |
|---|---|
| Do primeiro commit à produção | 1 dia (08/11 a 09/11/2026) |
| Versões publicadas | da 0.1.0 à 0.59.2 em 31 dias, cada uma com documento e registro de publicação |
| Commits | 200 |
| Código | 41 mil linhas de TypeScript em 360 arquivos |
| Banco | 54 tabelas, 33 migrações |
| Telas e rotas | 37 páginas e 15 rotas de API |
| Verificações automatizadas | 1.408, rodadas antes de cada publicação |
| Documentos de projeto | 62, um por recurso, com regra, testes e registro da publicação |
| Acervo indexado | mais de 3,5 milhões de publicações oficiais, cerca de 90 mil acórdãos com inteiro teor ou ementa, 1.475 súmulas e mais de 4.200 temas de STJ, STF e TNU |
| Busca por significado | 68 mil trechos com embeddings; resposta certa entre as dez primeiras em 100% das 50 perguntas de teste |
| Benchmark v1 | 97,6% de acerto e 0 citação errada deixada passar, contra 36% do modelo sozinho |
| Triagem de intimações | 87,3% de concordância de faixa com um modelo de referência em 150 intimações reais, 0 erro grave |

## 9. Lições

- **Em domínio regulado, "não sei" é um recurso.** O usuário confia mais numa ferramenta que admite não ter achado do que numa que sempre responde.
- **Recuperação não é verificação.** Achar o documento certo é metade do trabalho. Confirmar que ele diz o que a peça afirma é a outra metade, e é ela que evita a multa.
- **Garantia por construção vence garantia por instrução.** Pedir ao modelo "não invente" não basta. Tirar dele a caneta da citação e deixar o código escrevê-la a partir da fonte resolve.
- **O benchmark acha o que a avaliação interna não acha.** 100% num conjunto homogêneo virou 97,6% num conjunto variado, e a diferença revelou um defeito real.
- **Construir rápido não é validar.** Seis meses de plano viraram três semanas de construção. Quem decide o roteiro daqui em diante são os escritórios do piloto.
- **Segredo protege menos do que parece.** Software não se patenteia no Brasil, e a ideia de verificar citações é pública na literatura. O que protege é execução, bases bem cuidadas e resultado medido. Por isso abri o case.

## 10. Próximos passos

1. **Piloto** com escritórios convidados, medindo tempo de conferência poupado e citações barradas.
2. **Benchmark v2** com peças reais anonimizadas e com os tribunais regionais e estaduais que o verificador passar a cobrir, publicado com método e limites.
3. **Fontes que faltam.** Os temas do STF e da TNU dependem de portais que hoje bloqueiam robôs ou estão desatualizados. Os pedidos de dados em formato aberto já foram redigidos.
4. **Trabalhista** como segunda área, depois do previdenciário.

## 11. Stack

Next.js 16 · React 19 · TypeScript · Drizzle ORM · PostgreSQL com pgvector, pg_trgm e unaccent (PGlite no desenvolvimento) · Claude API · embeddings com reordenação · MCP · Docker numa VM ARM na Oracle Cloud em São Paulo, atrás do Caddy e do Cloudflare.

## 12. Código

O código é privado. Em entrevista mostro a arquitetura e o relatório de uma verificação. O site do produto é [citacerta.com.br](https://citacerta.com.br).
