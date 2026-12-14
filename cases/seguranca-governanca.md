---
title: "Segurança e governança: a parte que ninguém te conta depois de construir"
description: Case de uma auditoria de segurança completa em 13 aplicações e 7 sites construídos com agentes de IA, feita e corrigida em um dia, e da rotina de governança que nasceu dela. Os 8 ataques mais comuns em sistemas feitos com IA, uma falha crítica corrigida no mesmo dia, um servidor esquecido com um site invadido, os erros cometidos no caminho, o inventário, o padrão mínimo e os ritmos, e o que a rotina entregou na semana seguinte. Verificação em duas etapas obrigatória para administradores, proxy do Cloudflare, alerta de erros sem dado pessoal, retenção LGPD automática, catálogo de rotinas com verificador e ensaio de desastre.
---

# Segurança e governança: a parte que ninguém te conta depois de construir

**Período:** novembro e dezembro de 2026 · **Papel:** auditoria, correção, publicação e desenho da rotina, com Claude Code e subagentes · **Estado:** correções em produção desde 29/11/2026; rotina semanal, mensal e trimestral ativa; a rotina fechou mais 21 pendências até 05/12/2026 (seção 8) · **Atualizado em:** 13/12/2026

> Resumo em uma frase: depois de colocar no ar mais de uma dezena de sistemas em poucas semanas com agentes de IA, parei para auditar todos de uma vez contra os ataques mais comuns em código gerado por IA, achei e corrigi uma falha crítica no mesmo dia, publiquei as correções em todos os sistemas, desliguei um servidor que ninguém lembrava que existia e transformei o que aprendi numa rotina que roda sozinha.

## 1. Contexto e problema

Em dois meses, o grupo passou a ter em produção um ERP, dois SaaS (contabilidade e clínicas), o [Citacerta](citacerta.md), produto de IA jurídica em piloto, uma central de atendimento por WhatsApp com IA, um robô de vendas, um motor de prospecção com dois derivados, uma contabilidade gerencial, sites e um monitor de legislação tributária. Tudo construído com agentes de IA, rápido, com testes e publicação cuidadosa.

Velocidade de construção cria um tipo específico de risco: cada sistema nasce bem, mas ninguém olha todos ao mesmo tempo. Um post sobre "os 8 ataques que derrubam sistemas feitos com IA" virou a pergunta concreta: **em que pé estamos, em todos eles, hoje?**

## 2. Resultado

| Indicador | Valor |
|---|---|
| Aplicações auditadas | 13 (12 em Next.js e 1 em Node), mais 7 sites estáticos e o servidor |
| Do início da auditoria às correções publicadas | um dia (29/11/2026) |
| Falha crítica explorável encontrada | 1, confirmada em produção e corrigida no mesmo dia |
| Aplicações atualizadas para a versão do Next.js sem as falhas críticas conhecidas | 12 de 12 |
| Sites do proxy com cabeçalhos de segurança | 25 de 25 |
| Aplicações que deixaram de rodar como root | 12 |
| Servidor esquecido desligado | 1 hospedagem antiga, com 24 domínios e um site invadido |
| Backup da hospedagem antiga | 27,7 GB, cifrado, imutável por 30 dias, restauração testada, 0 diferenças |
| Pendências abertas no fim do dia | só de baixa severidade |
| Rotina criada | verificação semanal e auditoria mensal automáticas, revisão trimestral |
| Pendências fechadas pela rotina na semana seguinte | 21, entre elas 2FA obrigatório para administradores, proxy do Cloudflare, alerta de erros e ensaio de desastre |

## 3. Método

```mermaid
flowchart LR
  A[Post: 8 ataques<br/>em sistemas com IA] --> B[Roteiro único<br/>8 ataques + governança]
  B --> C1[Agente 1<br/>ERP]
  B --> C2[Agente 2<br/>SaaS contábil]
  B --> C3[Agente 3<br/>SaaS clínicas]
  B --> C4[Agente 4<br/>Citacerta]
  B --> C5[Agente 5<br/>WhatsApp]
  B --> C6[Agente 6<br/>prospecção e outros]
  B --> S[Servidor<br/>portas, ssh, firewall]
  C1 & C2 & C3 & C4 & C5 & C6 & S --> R[Relatório<br/>severidade e evidência]
  R --> V{Confirmar<br/>na produção}
  V --> P0[Crítica:<br/>corrige já]
  V --> P1[Alta e média:<br/>um agente por sistema]
  P0 & P1 --> D[Publicação<br/>backup, md5, teste do ataque]
  D --> G[Rotina<br/>inventário e ritmos]
```

| Etapa | Como foi feito |
|---|---|
| Roteiro único | O mesmo checklist para todos: XSS, rotas expostas e acesso a dado de outro cliente, chaves expostas, banco aberto, SQL injection, limite de tentativas, prompt injection e pacotes; mais sessão, 2FA, auditoria, uploads, webhooks, retenção de dados e containers |
| Auditoria em paralelo | Seis subagentes do Claude Code, um por sistema, **somente leitura**: leitura do código, `gitleaks` no histórico do git e `npm audit`. Cada achado com arquivo e linha, separando o que foi confirmado do que é suspeita |
| Confirmação | Achado crítico só vira crítico depois de reproduzido na produção, com um dado que não existe, sem ler nada real |
| Correção | Um subagente por repositório, cada um só no seu, com os testes do próprio sistema rodando antes do commit |
| Publicação | Eu publiquei um sistema por vez: produção comparada ao commit anterior por md5, backup do código e do banco conferidos, publicação, migration, e o próprio ataque repetido contra a produção para provar que fechou |

## 4. O que a auditoria encontrou

| Ataque | Antes | Depois |
|---|---|---|
| 1. XSS | Nenhum confirmado; um caminho suspeito em mídia recebida por WhatsApp | Mídia de terceiros servida como anexo, com política que impede execução |
| 2. Rotas expostas e dados de outro cliente | **Crítica**: uma ação do servidor respondia sem login, tratando o visitante como administrador. **Alta**: num SaaS multicliente, uma checagem confiava na lista de empresas do usuário sem conferir no banco a qual cliente a empresa pertencia | Sem login a ação devolve vazio; a checagem passou a conferir o dono no banco, com teste provando que um cliente não lê nem grava dado de outro |
| 3. Chaves expostas | Nenhuma chave no GitHub; chaves antigas guardadas em texto num arquivo local de configuração | Revogadas, conferidas como mortas e removidas do arquivo |
| 4. Banco aberto | Nenhum banco de produção exposto | Mantido |
| 5. SQL injection | Nenhum caso | Mantido |
| 6. Limite de tentativas | O ponto mais fraco: login e 2FA só com um pequeno atraso, sem bloqueio | Bloqueio por conta e por IP em todos os sistemas; 2FA invalida o desafio após 5 códigos errados; teto de gasto de IA em dólar onde faltava |
| 7. Prompt injection | Bom: nenhuma IA com ferramentas que executem ações, saídas validadas, dados mascarados | Delimitadores do texto de terceiros neutralizados onde ainda era possível forjar |
| 8. Pacotes | **Crítica** em todos: versão do framework com execução remota de código e contorno de proxy conhecidos | Todos atualizados e com `npm audit` zerado em produção |

Também entraram no mesmo dia: cabeçalhos de segurança em todos os domínios (HSTS, nosniff, proteção contra iframe nos painéis), remoção na borda dos cabeçalhos internos de identidade, containers sem root, proteção contra SSRF no robô que lê páginas da web, inclusive no navegador automático, retenção de 24 meses para conversas de WhatsApp e reinício do servidor para aplicar atualizações do sistema operacional.

## 5. O que ninguém estava olhando

Os achados mais sérios não estavam nos sistemas em que eu trabalhava todo dia:

- **Uma hospedagem antiga esquecida**, ainda ativa e paga, com 24 domínios, 96 caixas de e-mail de antes da migração e o WordPress antigo de um dos sites do grupo **invadido**. O domínio já apontava para o site novo, então ninguém via, mas o servidor continuava lá, comprometido e ligado ao nome da empresa. Fiz o backup completo, guardei cifrado como prova, conferi domínio por domínio o que ainda dependia dele, mudei o que precisava, apaguei os sites e os bancos e encerrei o plano.
- **Dois sites públicos fora do radar**, numa versão do framework com falha crítica, rodando como root. Não estavam na lista da auditoria porque não estavam em lista nenhuma.
- **O arquivo de senhas copiado para dentro das imagens Docker** de três sistemas, por falta de um `.dockerignore`.

A conclusão virou a primeira regra da rotina: **o que não está no inventário não é auditado**.

## 6. Os erros no caminho

Três erros meus durante o dia, todos pegos pela conferência depois de cada ação:

1. **Um arquivo enviado vazio para o servidor.** A compilação falhou e o sistema antigo continuou no ar, porque o script de publicação só troca o container se o build passar. Reenviei por outro caminho e conferi o md5 antes de publicar.
2. **Uma coleta manual que gravou uma página de redirecionamento** como se fosse o texto de uma lei, gerando uma versão e um alerta falsos no monitor de legislação. Apaguei o registro antes do aviso sair e refiz seguindo o redirecionamento.
3. **A chave de API errada revogada.** Ao limpar chaves expostas, a chave revogada foi a de produção, e a exposta continuou ativa. O teste de cada chave depois da revogação mostrou a troca na hora: a transcrição de áudio foi restabelecida com uma chave nova gravada por um atalho que não passa o segredo pela conversa, e a chave exposta foi revogada em seguida.

Nenhum dos três chegou ao usuário final. O padrão que funcionou foi o mesmo nos três: **toda ação tem uma verificação logo depois, e a verificação mede o resultado, não a intenção**.

## 7. A rotina que ficou

| Peça | O que é |
|---|---|
| Inventário | Servidores, sistemas, domínios (onde está o registro e onde está o DNS), assinaturas pagas, chaves e backups, cada item com dono e data da última revisão |
| Padrão mínimo de todo app | Dez regras que valem desde o primeiro deploy: limite de login e 2FA, dono do registro conferido em toda rota, cabeçalhos pelo proxy, container sem root, segredos fora da imagem, dependências críticas atualizadas em até 7 dias, IA sem ação sem revisão humana e com teto de gasto, backup antes de publicar, webhooks assinados, retenção definida |
| Toda semana | Tarefa agendada que confere dependências, versões, cabeçalhos, certificados, idade dos backups e servidor, e só chama alguém se achar algo |
| Todo mês | Auditoria completa automática, somente leitura, com relatório e pendências; nada é corrigido sem aprovação |
| A cada 3 meses | Chaves e acessos, teste de restauração, domínios e assinaturas, LGPD e revisão da própria rotina |
| Severidade e prazo | Crítica no mesmo dia, alta em 7 dias, média em 30, baixa na próxima versão |

## 8. A semana seguinte: o que a rotina entregou

A auditoria terminou com uma lista de pendências de severidade média e baixa, cada uma com dono e prazo. Na semana de 30/11 a 05/12/2026 a lista andou, e um post sobre "o que todo backend precisa ter" virou mais quatro itens, comparados um a um com o que já existia.

| Frente | O que mudou |
|---|---|
| Verificação em duas etapas | **Obrigatória** nos sistemas internos de prospecção e de contabilidade gerencial (o login simples de usuário único foi trocado por login próprio, com códigos de reserva e sem opção de desligar), para quem abre prontuário no sistema de clínicas e para administradores no SaaS contábil. Administrador não desliga a própria verificação; para trocar de celular, outro administrador zera, e isso encerra na hora todas as sessões da pessoa. Ninguém zera a própria |
| Sessão | Expira por inatividade no navegador (no app do celular, não), com registro de sessões e opção de desconectar os outros aparelhos |
| Redirecionamento depois do login | O endereço de volta aceitava barra invertida e caracteres de controle, que alguns navegadores interpretam como outro site. Agora só aceita caminho interno limpo, com teste dos casos de ataque |
| Proxy do Cloudflare | Ligado na frente de 44 endereços, com SSL estrito até a origem. O servidor só aceita o IP real do visitante quando o pedido vem das faixas publicadas do Cloudflare; um IP forjado por fora é trocado, testado nos dois sentidos. Sem isso, o limite de tentativas de login, que conta por IP, passaria a contar o IP do proxy |
| Erros e lentidão com alerta | Log de acesso **sem dado pessoal**: sem IP, sem cabeçalhos, sem parâmetros e com trechos longos do endereço mascarados, guardado 7 dias. Um vigia lê os últimos 15 minutos a cada 5 e alerta por e-mail se um app tiver 3 ou mais erros internos, 10 ou mais respostas de indisponível ou 3 ou mais pedidos acima de 30 segundos. O alerta foi testado com uma falha simulada |
| Retenção LGPD automática | Um job diário em quatro sistemas apaga ou anonimiza o que passou do prazo (sessões, registros de acesso, conversas), com prazos aprovados e teste próprio |
| Teto de gasto de IA | Limite em dólar por dia em cada sistema com IA, com aviso no celular quando o limite é atingido |
| Formulários públicos | Limite de envios por IP e por dia nos formulários de cotação dos sites |
| Qualidade | Zero erros de lint e de tipos em quatro sistemas antigos |
| Ensaio de desastre | O SaaS contábil subiu inteiro no servidor reserva a partir do último dump, em cerca de 4,5 minutos de máquina, com dados iguais à produção e os certificados digitais dos clientes abrindo com a chave da cópia. Detalhes no [case de infraestrutura](infraestrutura.html) |

**Catálogo de rotinas.** Tudo o que roda sem alguém clicar (timer, worker, cron, webhook, coleta, limpeza, backup) entrou num catálogo único, com o trecho de código que prova que a rotina existe e a evidência de que ela rodou: hora da última execução numa tabela, linha de log ou sinal num monitor externo. Um verificador roda antes de cada publicação, para acusar rotina que sumiu do código, e depois, para acusar rotina parada na produção. Na primeira semana ele achou três coletas paradas havia dias sem ninguém perceber: um certificado de servidor do governo sem o intermediário, uma API pública que passou a estourar o tempo em consultas de um ano inteiro e erros passageiros de madrugada num portal oficial. As três foram corrigidas com nova tentativa automática e consulta em partes menores.

**Dois erros meus nesta semana**, pegos pela conferência:

1. **Configuração aplicada no servidor, mas não no container.** O arquivo do proxy, montado dentro do container, ficou preso à versão antiga depois de copiado por cima, e o recarregamento "deu certo" com a configuração velha. Durante 8 minutos os apps viram o IP do Cloudflare no lugar do visitante. A conferência feita de fora mostrou a diferença; a regra agora é conferir lendo o arquivo dentro do container.
2. **O ensaio de desastre não subiu de primeira.** A configuração do servidor reserva só podia ser lida pelo administrador, e o app roda sem privilégios desde a auditoria. Uma correção de segurança tinha quebrado, em silêncio, o caminho de recuperação. É exatamente o tipo de coisa que só aparece ensaiando.

*Atualização em 13/12/2026:* desde 12/12/2026 o firewall gratuito do Cloudflare está ligado nas 17 zonas que passam pelo proxy, com regras que barram caminhos de varredura automática e um limite de tentativas no login antes de o pedido chegar ao servidor.

## 9. Lições

- **Construir rápido não é o problema; deixar de olhar é.** Agentes de IA aceleram a construção e, com o roteiro certo, aceleram a auditoria do mesmo jeito: seis sistemas lidos em paralelo em minutos.
- **Inventário primeiro.** O risco maior estava no que não estava na lista.
- **Confirmar antes de classificar.** Um achado lido no código é suspeita; reproduzido na produção, com dado falso, é fato.
- **Toda correção prova que fechou.** O mesmo ataque, repetido contra a produção depois da publicação.
- **Segredo não passa pela conversa.** Chave nova e senha nova entram por atalhos locais que escrevem direto no servidor.
- **Segurança também precisa de ensaio.** Uma correção certa (app sem root) quebrou em silêncio o caminho de recuperação; só o ensaio de desastre mostrou.
- **Log útil não precisa de dado pessoal.** Para saber que um app está errando ou lento basta o endereço, o código de resposta e o tempo; IP, cabeçalhos e parâmetros ficam de fora.
- **Governança é rotina, não projeto.** O dia da auditoria resolveu o passado; a verificação semanal e a mensal cuidam do próximo esquecimento.

## 10. Ferramentas

Claude Code com subagentes em paralelo · gitleaks · npm audit · Caddy (cabeçalhos, remoção de cabeçalhos internos, recusa de Server Action sem Origin) · Docker com usuário sem privilégios · Next.js 16 · PostgreSQL · rclone com cifra e Backblaze B2 com Object Lock · Cloudflare (DNS, proxy e firewall) · Healthchecks.io · tarefas agendadas do Claude.

Os relatórios e o código ficam privados; mostro o método, o roteiro de auditoria e a rotina em entrevista.
