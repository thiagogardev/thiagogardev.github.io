---
title: "Segurança e governança: a parte que ninguém te conta depois de construir"
description: Case de uma auditoria de segurança completa em 13 aplicações e 7 sites construídos com agentes de IA, feita e corrigida em um dia, e da rotina de governança que nasceu dela. Os 8 ataques mais comuns em sistemas feitos com IA, uma falha crítica corrigida no mesmo dia, um servidor esquecido com um site invadido, os erros cometidos no caminho e o inventário, o padrão mínimo e os ritmos que impedem a próxima surpresa.
---

# Segurança e governança: a parte que ninguém te conta depois de construir

**Período:** novembro de 2026 · **Papel:** auditoria, correção, publicação e desenho da rotina, com Claude Code e subagentes · **Estado:** correções em produção desde 29/11/2026; rotina semanal, mensal e trimestral ativa

> Resumo em uma frase: depois de colocar no ar mais de uma dezena de sistemas em poucas semanas com agentes de IA, parei para auditar todos de uma vez contra os ataques mais comuns em código gerado por IA, achei e corrigi uma falha crítica no mesmo dia, publiquei as correções em todos os sistemas, desliguei um servidor que ninguém lembrava que existia e transformei o que aprendi numa rotina que roda sozinha.

## 1. Contexto e problema

Em dois meses, o grupo passou a ter em produção um ERP, dois SaaS (contabilidade e clínicas), um produto de IA jurídica em piloto, uma central de atendimento por WhatsApp com IA, um robô de vendas, um motor de prospecção com dois derivados, uma contabilidade gerencial, sites e um monitor de legislação tributária. Tudo construído com agentes de IA, rápido, com testes e publicação cuidadosa.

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

## 3. Método

```mermaid
flowchart LR
  A[Post: 8 ataques<br/>em sistemas com IA] --> B[Roteiro único<br/>8 ataques + governança]
  B --> C1[Agente 1<br/>ERP]
  B --> C2[Agente 2<br/>SaaS contábil]
  B --> C3[Agente 3<br/>SaaS clínicas]
  B --> C4[Agente 4<br/>IA jurídica]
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

## 8. Lições

- **Construir rápido não é o problema; deixar de olhar é.** Agentes de IA aceleram a construção e, com o roteiro certo, aceleram a auditoria do mesmo jeito: seis sistemas lidos em paralelo em minutos.
- **Inventário primeiro.** O risco maior estava no que não estava na lista.
- **Confirmar antes de classificar.** Um achado lido no código é suspeita; reproduzido na produção, com dado falso, é fato.
- **Toda correção prova que fechou.** O mesmo ataque, repetido contra a produção depois da publicação.
- **Segredo não passa pela conversa.** Chave nova e senha nova entram por atalhos locais que escrevem direto no servidor.
- **Governança é rotina, não projeto.** O dia da auditoria resolveu o passado; a verificação semanal e a mensal cuidam do próximo esquecimento.

## 9. Ferramentas

Claude Code com subagentes em paralelo · gitleaks · npm audit · Caddy (cabeçalhos, remoção de cabeçalhos internos, recusa de Server Action sem Origin) · Docker com usuário sem privilégios · Next.js 16 · PostgreSQL · rclone com cifra e Backblaze B2 com Object Lock · Cloudflare DNS · Healthchecks.io · tarefas agendadas do Claude.

Os relatórios e o código ficam privados; mostro o método, o roteiro de auditoria e a rotina em entrevista.
