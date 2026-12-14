---
title: "Clinalta: do mercado ao produto em um dia"
description: Case do Clinalta, sistema de gestão para consultórios e clínicas de até 20 profissionais. Pesquisa com fontes datadas, definição de produto e uma fase de fundação testada, construídas em um único dia com agentes de IA sob direção humana, e o que o produto virou até dezembro de 2026, com prontuário, financeiro fiscal do médico, convênios TISS, teleconsulta, IA e apps nas lojas.
---

# Clinalta: do mercado ao produto em um dia

**Período:** novembro de 2026 até hoje · **Papel:** idealização, direção da pesquisa, arquitetura, código e verificação · **Estado:** no ar desde 05/11/2026; prontuário, financeiro, convênios TISS, teleconsulta e IA em produção; apps na App Store e no Google Play

> Resumo em uma frase: em um único dia de trabalho, saí de uma pergunta ("dá para construir um sistema de gestão para clínicas melhor que os do mercado?") para um produto com nome, domínios registrados, pesquisa de mercado com fontes datadas, definição de produto e a primeira fase do sistema funcionando, testada e versionada.

## 1. Contexto e problema

Depois de reconstruir com IA o ERP do grupo industrial que dirijo, em seis semanas e após um ransomware, quis testar se o mesmo método serviria para um produto comercial, fora do grupo, num mercado regulado e com concorrentes estabelecidos.

O alvo escolhido foi a gestão de consultórios e clínicas de até 20 profissionais, particular e convênio. Três motivos: o mercado é grande (635 mil médicos no Brasil), a dor é conhecida (um médico da minha rede topou validar o produto) e há um conjunto de obrigações legais recentes que os sistemas atuais ainda absorvem mal: recibo Receita Saúde desde 2025, NFS-e nacional em 2026, numeração de receitas controladas pelo SNCR e a resolução do CFM sobre uso de IA na consulta.

A condição que eu coloquei: não fazer "mais um". Primeiro entender como funcionam os líderes de hoje, no Brasil e no mundo, e só então decidir o que construir.

## 2. Método em quatro etapas

Quatro etapas encadeadas, cada uma com um critério de saída, todas no mesmo dia. A verificação devolve o trabalho à construção quando algo falha; nada segue sem passar por ela.

```mermaid
flowchart LR
  P[1. Pesquisa<br/>5 frentes em paralelo<br/>fonte e data em tudo] --> S[2. Síntese<br/>relatório de mercado<br/>definição de produto]
  S --> C[3. Construção<br/>Fase 0: fundação<br/>reaproveita o ERP do grupo]
  C --> V{4. Verificação<br/>build, 105 asserções,<br/>fluxo no navegador}
  V -- falhou --> C
  V -- passou --> OK[Commit inicial<br/>nome e domínios]
```

1. **Pesquisa em cinco frentes paralelas** (cerca de dez minutos de parede). Cinco agentes de pesquisa, cada um com um recorte e perguntas fechadas: líderes no Brasil, líderes no mundo, exigências legais e fiscais, mapa de módulos e dores dos usuários, integrações e tecnologia. Regra: toda afirmação com fonte e data, e lacuna declarada em vez de inventada.
2. **Síntese em dois documentos.** Um relatório de mercado e uma definição de produto, escritos por agentes separados a partir das mesmas notas, com restrições fixas que eu dei: stack do grupo, público inicial, princípios inegociáveis e estrutura das seções.
3. **Construção da Fase 0.** Reaproveitei do ERP do grupo o que já estava provado em produção (login, verificação em duas etapas, sessões, auditoria, multiempresa) e escrevi o resto: esquema de dados, agenda, pacientes, cadastros, administração, ajuda, dados de demonstração e testes.
4. **Verificação.** Build limpo, 105 asserções em quatro suítes e teste manual no navegador do fluxo completo: agendar em três cliques, confirmar, registrar a chegada, login de recepção barrado na administração, exportação baixada.

O que ficou comigo em todas as etapas: a pergunta certa, as restrições, a leitura crítica dos resultados e as decisões de produto. O que ficou com a IA: volume, paralelismo e consistência.

## 3. O que a pesquisa revelou

A briga no consultório brasileiro não é por função. Todos os líderes têm agenda, prontuário, prescrição assinada, WhatsApp, financeiro, faturamento de convênio e teleconsulta, e a IA de transcrição virou piso em 18 meses. A diferença está em confiabilidade, relação comercial e nas obrigações legais novas que ninguém cobre bem.

| Achado | Evidência (04/11/2026) | O que muda no produto |
|---|---|---|
| Três grupos dominam o consultório | Cada um usa o software como porta de entrada para outro negócio (educação médica, marketplace de agendamento, marketing) | Competir pela relação com o cliente, não pelo subsídio |
| Preço de R$ 89 a R$ 299 por profissional ao mês | Planos escalonados; WhatsApp, assinatura digital e IA cobrados à parte como complementos | Plano único, tudo incluso |
| Reclamações são sobre confiança | Nos canais públicos de reclamação: prontuário bloqueado por pendência de centavos, impossibilidade de exportar prontuários ao sair, resposta em mais de duas semanas | Nunca bloquear dados; exportação total a um clique; suporte com prazo |
| Instabilidade é a dor número um | 51% dos médicos sofrem lentidão ou queda todo mês (Black Book 2025) | App instalável tolerante a queda de rede, página em menos de 1 s |
| Falta e glosa pesam no caixa | 48% das clínicas citam a falta do paciente como maior desafio; glosa inicial de 7,3% (ANS) | Confirmação pela API oficial do WhatsApp e checagem anti-glosa na recepção |
| Obrigações novas sem resposta no mercado | Receita Saúde obrigatório desde 2025 e sem API; NFS-e nacional em 2026; SNCR para controlados até março de 2027; Res. CFM 2.454/2026 sobre IA | Conformidade nativa como barreira de entrada |
| No mundo, o padrão subiu | Portal do paciente em mais da metade dos pacientes dos EUA; IA ambiente dentro do prontuário em todos os líderes | Portal do paciente e IA com consentimento desde o desenho |

Uma lição de processo: a pesquisa com fontes datadas evitou duas decisões erradas. Sem ela, eu teria tratado a certificação SBIS como obrigatória (é voluntária) e o recibo Receita Saúde como automatizável por API (não existe API).

## 4. Decisões de produto

Oito princípios inegociáveis, cada um ligado a uma dor comprovada e com uma meta medível. Entraram na definição antes da primeira linha de código.

- **Nunca bloquear o prontuário por cobrança.** Inadimplência reduz a conta a modo leitura com exportação. A guarda legal é de 20 anos; o dado é do médico, não do sistema.
- **Exportação total a um clique.** Pacientes, agenda, consentimentos, auditoria e acessos em CSV, sem pedir ao suporte. A evolução assinada sai em PDF desde 20/11/2026; FHIR segue no roteiro.
- **Preço simples, sem módulos avulsos**, cobrado só por profissional de saúde (a tabela vai na proposta); recepção e contador sem custo. Custos de terceiros repassados a custo e visíveis na fatura.
- **Poucos cliques, com meta.** Agendar em 3, finalizar consulta com receita assinada em 5, receber e emitir recibo em 2.
- **Tolerante a queda de rede.** Agenda do dia e prontuários dos agendados em cache; o que for escrito sem rede entra numa fila e sobe depois, sem sobrescrever.
- **Conformidade nativa.** Assinatura ICP-Brasil, CPF nos documentos, consentimento para CID, termos de teleconsulta e de IA fazem parte do fluxo, não de módulo pago.
- **IA sempre revisada.** Transcrição e rascunho da evolução só com consentimento registrado, nunca sugestão de diagnóstico ao paciente, para o produto não virar software como dispositivo médico (RDC 657/2022).
- **Suporte humano com prazo.** Resposta no mesmo dia útil e ajuda em toda tela.

Duas decisões de escopo: começar por consultórios e clínicas de até 20 profissionais, e deixar odontologia fora, porque é um mercado à parte com seus próprios líderes. A segunda foi revista: uma pesquisa própria do mercado odontológico mostrou que as dores eram as mesmas (cobrança, bloqueio e exportação), e em 15/11/2026 a odontologia entrou como módulo ativado por clínica, dentro do mesmo sistema.

## 5. O que foi construído na Fase 0

A fundação: tudo o que as outras fases vão usar e que uma clínica já consegue operar no dia a dia da recepção. A camada do proxy decide quem entra e em qual clínica; as de baixo confiam nela e filtram tudo pela clínica ativa.

| Módulo | O que faz | Origem |
|---|---|---|
| Acesso | Login com senha, verificação em duas etapas (TOTP), sessões por aparelho, dispositivos conectados com desconexão remota | Reaproveitado do ERP do grupo |
| Perfis por clínica | Um login, um perfil em cada clínica: administrador, profissional de saúde, recepção, financeiro, contador só leitura | Adaptado: o modelo era por módulo, virou por perfil e por clínica |
| Clínica | CNPJ, CNES, regime tributário, encarregado LGPD; unidades, salas, tipos de atendimento com duração e preço | Adaptado do multiempresa |
| Profissionais | Conselho, número, UF, RQE, CBO, cor na agenda, grade semanal de atendimento por unidade | Novo |
| Pacientes | CPF validado e único por clínica, nome social, responsável legal, convênio; consentimentos versionados por tipo, canal e signatário | Novo |
| Agenda | Grade do dia por profissional em blocos de 15 min; agendar em 3 cliques; conflito de horário e de sala; bloqueios; encaixe; fluxo do dia com carimbos de hora; sala de espera | Novo |
| Painel | Marcados, confirmados, na recepção, atendidos, faltas e no-show de hoje; próximos atendimentos; próximos 7 dias | Novo |
| Auditoria | Toda alteração campo a campo; registro de quem abriu cada ficha com finalidade (LGPD art. 37); exportação em CSV | Auditoria reaproveitada; acesso ao prontuário e exportação novos |
| Infra | PWA instalável, rota de saúde, Docker com Postgres e backup diário, ajuda por capítulo, clínica de demonstração | Reaproveitado |

As telas do sistema como ele está hoje ficam na seção 7.

### Conformidade embutida

A pesquisa levantou 22 normas e as transformou em requisitos de software, classificados em obrigatório, diferencial e incerto. Exemplos que já moldaram a Fase 0:

| Norma | O que exige | Como está no sistema |
|---|---|---|
| LGPD art. 11 §4 | Dados de saúde não se compartilham entre controladores para fins comerciais | Pacientes são da clínica, não do grupo: toda tabela carrega o id da clínica e toda consulta filtra por ele |
| LGPD art. 37 | Registro das operações de tratamento | Log de acesso ao prontuário por usuário, paciente, finalidade e tela |
| LGPD art. 14 §1 | Consentimento específico do responsável para menores | Responsável legal no cadastro; consentimento registrado como dado pelo responsável; aviso na ficha de menor sem responsável |
| Res. CFM 2.381/2024 | CPF do paciente e RQE do médico nos documentos; CID só por pedido do paciente | CPF validado por dígito; RQE e CBO no cadastro do profissional; consentimento "CID em documento" como tipo próprio |
| Res. CFM 1.821/2007 e Lei 13.787/2018 | Guarda do prontuário por 20 anos | Nada se apaga: pacientes e agendamentos são inativados ou cancelados, nunca excluídos |
| Res. CFM 2.454/2026 | Paciente informado e podendo recusar IA; uso registrado | Consentimento "gravação e IA" no catálogo desde a Fase 0 e exigido pelo rascunho da evolução com IA desde 20/11/2026 |

## 6. Depois do primeiro dia: no ar e as fases seguintes

A Fase 0 entrou em produção no dia seguinte, e a Fase 1 começou pelo que mais pesa para o médico: o prontuário. Cada entrega saiu com teste, nota datada na ajuda e backup antes da troca. A tabela abaixo cobre os primeiros dez dias; o que veio depois está na seção 7.

| Data | Entrega |
|---|---|
| 04/11/2026 | CID-10 embutida: a tabela oficial do DATASUS, com 14.233 códigos, busca por nome ou por código, com ou sem ponto |
| 05/11/2026 | No ar em app.clinalta.com.br, com domínio, certificado, backup diário e restauração testada (dump restaurado num banco novo, com as mesmas tabelas e os 14.233 códigos da CID-10). No mesmo dia: fila de espera da recepção, tarefas com prazo e responsável e atalhos de teclado |
| 09/11/2026 | Marca depositada no INPI, classe 42 |
| 12/11/2026 | Servidor no Brasil: o sistema passou a rodar numa VM na Oracle Cloud em São Paulo. Ajuda por tela (F1 abre a explicação da tela atual, com busca no manual) |
| 12/11/2026 | Prescrição pela Memed integrada ao atendimento, em homologação; chaves de produção desde 20/11/2026 (detalhes abaixo) |
| 13/11/2026 | Prontuário com linha do tempo única do paciente: evoluções, receitas, anexos e atendimentos, com filtro por tipo |
| 13/11/2026 | Evolução por modelo: 7 modelos (SOAP, texto livre e cinco especialidades), com CID-10; o rascunho se salva sozinho e fica guardado no aparelho se a internet cair |
| 13/11/2026 | Anexos no prontuário (PDF e imagem, até 10 MB), incluídos no backup diário; enviado por engano fica marcado, nunca apagado |
| 13/11/2026 | Senha provisória: o administrador não digita mais a senha de ninguém; o sistema sorteia uma senha válida por 7 dias e exige a troca no primeiro acesso |
| 13/11/2026 | Ajuda revista tela por tela contra o sistema, com a seção "Quando der problema" em cada tópico, para o suporte |

### Evolução imutável em três camadas

O prontuário tem guarda legal de 20 anos e não pode ser reescrito em silêncio. A evolução finalizada não se edita: correção é uma versão nova com motivo, e a anterior continua visível. A proteção tem três camadas independentes:

1. **Aplicação.** Não existe tela nem ação para alterar ou apagar uma versão.
2. **Hash SHA-256 encadeado.** Cada versão grava o hash do seu conteúdo canônico e o hash da versão anterior. Ao abrir a evolução, o sistema recalcula a cadeia e aponta a primeira versão que não confere.
3. **Banco de dados.** Um gatilho no PostgreSQL recusa qualquer UPDATE ou DELETE na tabela de versões, mesmo para quem acessa o banco direto.

A exportação leva todas as versões com o hash, para que a clínica possa conferir fora do sistema.

### Prescrição pela Memed, dita com honestidade

O médico clica em Prescrever no atendimento, a Memed abre com o paciente preenchido (inclusive o endereço que a Anvisa exige junto com o CPF), e a receita emitida fica gravada no atendimento e na linha do tempo; receita excluída na Memed fica marcada, nunca some. A integração começou no ambiente de homologação da Memed, em que **as receitas não têm valor legal**, e o case, a ajuda e o site disseram isso com as mesmas palavras até a troca: desde 20/11/2026 ela roda com as chaves de produção. Integrar em vez de construir resolveu a receita de controlados, que a Memed cobre. A prescrição própria, com numeração SNCR, estava prevista para a Fase 3 e saiu do roteiro em 19/11/2026, na lista do que não fazer.

## 7. Onde o Clinalta está hoje

Entre 14/11 e 13/12/2026, o Clinalta deixou de ser um prontuário com receita em homologação e virou o que a pesquisa de lacunas de 19/11 apontou como tese: o sistema que fecha o mês do médico. Dez frentes resumem o estado em 13/12/2026.

1. **Teleconsulta por vídeo (20/11).** Servidor de vídeo LiveKit próprio, sem plataforma de terceiros no meio; testada com celular e computador, inclusive trocando de rede no meio da chamada.
2. **IA na consulta, conforme a Res. CFM 2.454/2026.** Rascunho da evolução a partir da transcrição, só com o consentimento do paciente e com revisão obrigatória do médico antes de finalizar, também na sala da teleconsulta (20/11); relatório médico com IA (22/11); teto diário de gasto com IA, que suspende as chamadas quando é atingido (03/12).
3. **Documentos com assinatura ICP-Brasil em nuvem.** Atestado, comparecimento, pedido de exames, relatório e encaminhamento em PDF, com motor de assinatura próprio (20/11) e QR com código para validação pública do documento (22/11). A assinatura em produção espera as credenciais dos prestadores de assinatura em nuvem; até lá, o documento sai para imprimir.
4. **Fechamento do mês do médico.** Pix com QR, recibo e lote do Receita Saúde, livro-caixa e prévia do carnê-leão (19/11); contas a pagar, fluxo de caixa e conciliação com o extrato OFX (22/11); pacote do mês para o contador.
5. **NFS-e no Emissor Nacional (19 a 21/11).** Nota por pagamento, com o grupo IBS/CBS da reforma, e ponte com o [Escrituro](escrituro.md): o escritório de contabilidade busca o financeiro do mês sem nenhum dado clínico.
6. **Convênios TISS 4.03.00 (21/11).** Guias e lotes validados contra o XSD oficial, glosas, repasse aos profissionais e guia odontológica.
7. **WhatsApp oficial (15 a 24/11).** Lembrete na véspera e dois dias antes, lista de espera que oferece sozinha o horário vago, agendamento online com sinal por Pix, aviso de receita a renovar e mensagens de retorno, aniversário e pesquisa, cada uma com o seu termo de consentimento.
8. **Odontologia (15 a 22/11).** Odontograma, orçamento com aprovação parcial e pelo celular, periograma, ordens do laboratório de prótese, radiografias com visualizador e biossegurança pela RDC 1.002/2025.
9. **Apps nativos.** iOS e Android a partir do mesmo código em Expo; na App Store desde 24/11/2026 (versão 1.0 em 25/11) e no Google Play desde 21/11/2026.
10. **Qualidade e segurança.** Teste de ponta a ponta e teste de produção a cada publicação (20/11); verificação em duas etapas obrigatória para administradores e profissionais, e gravação no prontuário só por quem tem vínculo de atendimento com o paciente (29/11 a 03/12); painel de valor "O que o Clinalta fez pela clínica", com faltas evitadas pelo lembrete, vagas recuperadas e recibos emitidos (13/12).

Em 13/12/2026 entraram no site duas ferramentas gratuitas e públicas, em clinalta.com.br/ferramentas: a calculadora do carnê-leão do mês e do ano e o gerador do arquivo de lote do Receita Saúde. Rodam no navegador, sem enviar dados, com o mesmo código de cálculo do sistema.

### Telas da clínica de demonstração

Os dados das telas abaixo são fictícios, do ambiente local de demonstração, capturados em dezembro de 2026.

![Financeiro, aba Recebimentos de 2026: recebido no período, a receber, parcelas vencidas e recibos do Receita Saúde a emitir](../assets/clinalta/financeiro.png)

*Financeiro, aba Recebimentos (2026). Os cartões mostram o recebido no período (R$ 8.816,68), o que falta receber, as parcelas vencidas e quatro recibos do Receita Saúde a emitir, com aviso no topo e o link Gerar o lote. Cada pagamento traz a forma (Pix, cartão, dinheiro), a situação e a coluna Receita Saúde (recibo a emitir ou sem recibo). As abas seguem por Contas a pagar, Fluxo de caixa, Conciliação, Pacotes, Receita Saúde, Livro-caixa, Carnê-leão, Nota fiscal, DMED e Contador.*

![Receita Saúde: emissão em lote, alerta de prazo e lista de recibos a emitir de um profissional em 2026](../assets/clinalta/receita-saude.png)

*Receita Saúde. A tela explica a emissão em lote (até 1.000 recibos por arquivo, importado no Carnê-Leão Web do e-CAC) e alerta que os recibos retroativos vão até o fim de fevereiro, sob multa. A lista "a emitir" filtra por profissional e ano (aqui, um médico de ocupação 225 em 2026), tem o botão Gerar lote, marca a situação "Pronto, atrasado" e aponta a linha em que falta o CPF antes de gerar o arquivo.*

![Relatórios do gestor de novembro de 2026: entrou, resultado, atendimentos, faltas e tabela de faturamento e resultado](../assets/clinalta/relatorios.png)

*Relatórios do gestor, novembro de 2026: entrou R$ 8.816,68, resultado de R$ 2.318,18, 24 atendimentos, 2,6% de faltas, valor médio por atendimento e pacientes novos. A tabela de faturamento e resultado separa particular recebido, convênio pago, repasse, despesas do livro-caixa e glosas. Os botões imprimem, baixam a planilha e abrem o painel "O que o Clinalta fez pela clínica".*

![Prontuário de um paciente fictício de 7 anos com alergias, evolução, vacinas em atraso, sinais vitais e exames](../assets/clinalta/prontuario.png)

*Prontuário de um paciente fictício de 7 anos. Abas de fotos clínicas, orçamento, mapa de aplicação, vacinas (com aviso de atraso) e ficha do paciente; alergias no topo; nova evolução, que só o profissional de saúde escreve, e guarda de anexos; vacinas atrasadas; sinais vitais e medidas com classificação pela idade (peso, altura, IMC, eutrofia); resultados de exames.*

![Odontologia: orçamentos em aberto e vencidos, tratamentos em andamento e trabalhos no laboratório](../assets/clinalta/odonto.png)

*Odontologia, orçamentos e tratamentos. Cartões de orçamentos em aberto, vencidos sem resposta, tratamentos em andamento e trabalhos no laboratório; novo orçamento por paciente; orçamentos em aberto com a validade vencida; tratamentos em andamento "Aprovado em parte". Os botões levam à comissão, ao laboratório, à biossegurança e aos relatórios.*

## 8. Números

No primeiro dia, 4 de novembro de 2026, entre a primeira pergunta e o commit inicial:

| Medida | Valor |
|---|---|
| Frentes de pesquisa em paralelo | 5 |
| Palavras de notas de pesquisa | 28.500 |
| Fontes distintas citadas com URL | 501 |
| Definição do produto | 5.400 palavras, 13 módulos, 22 normas, 17 integrações, 5 fases |
| Arquivos versionados no commit inicial | 116 |
| Linhas de TypeScript | 6.444 |
| Tabelas no banco | 18 |
| Telas e rotas | 31 |
| Asserções automatizadas | 105, em 4 suítes |
| Cliques para agendar | 3, verificado no navegador |
| Nomes testados no Registro.br | 150, 33 livres |

Dez dias depois, em 14 de novembro de 2026, recontado no repositório:

| Medida | Valor |
|---|---|
| Commits | 24 |
| Arquivos versionados | 211 |
| Linhas de TypeScript | 16.421 |
| Tabelas no banco | 24 |
| Telas e rotas | 44 |
| Asserções automatizadas | 377, em 10 suítes |
| Modelos de evolução | 7 |
| Códigos da CID-10 embutidos | 14.233 |

Hoje, em 13 de dezembro de 2026, recontado no repositório:

| Medida | Valor |
|---|---|
| Commits | 140 |
| Arquivos versionados | 957 |
| Linhas de TypeScript | 92.538 |
| Tabelas no banco | 89 |
| Migrations | 58 |
| Telas e rotas | 227 (145 telas e 82 rotas de servidor) |
| Asserções automatizadas | 4.166, em 70 suítes |
| Teste de ponta a ponta no navegador | 130 verificações, mais o teste de produção a cada publicação |

O que não está feito, dito com a mesma clareza: a assinatura ICP-Brasil em nuvem está pronta no sistema, mas espera as credenciais de produção dos prestadores de assinatura, e até lá os documentos saem para imprimir; a DMED já soma os valores por responsável e beneficiário e gera a planilha, mas ainda não gera o arquivo oficial de importação, porque o leiaute do ano não foi publicado; e a NFS-e passou no esquema da Sefin em produção restrita, mas ainda não autorizou uma nota com certificado real.

## 9. Lições

- **Fuso horário é requisito, não detalhe.** O servidor de produção roda em UTC; "hoje" e "08:30" mudam de dia se calculados no fuso do processo. Uma biblioteca de datas calcula tudo em São Paulo, com teste que prova que 22:30 em SP ainda é o mesmo dia.
- **Fonte bloqueada vira lacuna declarada.** Sites de vários fornecedores recusaram o acesso automatizado. Os preços deles ficaram marcados como "fonte terciária, com data" e não como oficiais.
- **Nome genérico é dívida.** O primeiro impulso foi um nome de categoria, que mistura idiomas e dificilmente passaria no INPI. A escolha final saiu de critérios (curto, pronunciável, que caiba num ícone, com .com.br livre), 150 candidatos verificados automaticamente no Registro.br e um racional, não um gosto.
- **Pesquisa com data evita decisões caras.** Duas normas que eu daria como certas estavam erradas na minha cabeça; a pesquisa corrigiu antes do código.
- **Integrar antes de construir, e dizer o estado real.** A prescrição pela Memed resolveu os controlados sem esperar a prescrição própria. Enquanto a integração esteve em homologação, sem valor legal, o case, a ajuda e o site disseram isso com as mesmas palavras; as chaves de produção chegaram em 20/11/2026.

## 10. Roteiro: entregue e o que falta

Cinco fases, cada uma com critério de pronto verificável e sem datas prometidas. Os portões continuam os mesmos e só contam com uso real; a primeira clínica piloto está em produção desde 18/11/2026.

1. **Fase 0, fundação (no ar desde 05/11/2026).** Publicada com domínio, backup e restauração testada; marca depositada no INPI. Portão cumprido: a clínica de demonstração agenda, cadastra e vê a auditoria em produção.
2. **Fase 1, MVP para consultório particular (entregue).** Prontuário com linha do tempo, SOAP e modelos por especialidade, CID-10 com busca, versões imutáveis com hash encadeado, anexos, evolução assinada, documentos com validação por QR, prescrição pela Memed com chaves de produção, financeiro com Pix, recibo e lote do Receita Saúde, WhatsApp oficial e agenda que funciona sem internet; a leitura do prontuário sem rede ainda não foi feita. Portão: um consultório real usa por 30 dias sem perder nenhum atendimento.
3. **Fase 2, clínicas e convênios (entregue).** Guias TISS validadas, lotes, glosas, NFS-e nacional, repasse aos profissionais, área do paciente, retorno e pesquisa NPS; a DMED soma e gera a planilha, e o arquivo oficial espera o leiaute do ano. Portão: um mês fechado numa clínica com convênio, lote aceito pela operadora e repasse conferido pelo contador.
4. **Fase 3, IA, teleconsulta, BI e estoque (entregue).** Rascunho da evolução e relatório com IA, com termo e registro; teleconsulta; relatórios do gestor com faltas, glosas e resultado; estoque de insumos com lote e validade. A prescrição própria com numeração SNCR saiu do roteiro em 19/11/2026. Portão: médico piloto aprova o rascunho de IA em 20 consultas com edição mínima.
5. **Fase 4, certificação e ecossistema.** A certificação SBIS também foi para a lista do que não fazer em 19/11/2026 (é voluntária e rara no segmento). Falta: RNDS em FHIR e CID-11.

## 11. Stack

Next.js 16.4 com server actions · React 19 · TypeScript · Tailwind 4 · Drizzle ORM · PGlite em desenvolvimento e PostgreSQL em produção · Docker numa VM ARM na Oracle Cloud em São Paulo, atrás do Cloudflare e do Caddy · LiveKit próprio para o vídeo da teleconsulta · apps nativos para iOS e Android em Expo (React Native). Convenções herdadas do grupo: dinheiro em centavos, datas sempre no fuso de São Paulo, toda tabela com o id da clínica, toda ação grava auditoria, nada se apaga.

## 12. Código

O repositório é privado: o produto é comercial e lida com dados de saúde. Pode ser apresentado em entrevista ou avaliação acadêmica com a clínica de demonstração. Documentos de definição do produto e de arquitetura existem no repositório e seguem este case.
