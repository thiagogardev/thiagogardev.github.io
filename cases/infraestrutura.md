---
title: "Infraestrutura e recuperação de desastre: do ransomware a três nuvens em cinco dias"
description: Case da infraestrutura que sustenta os sistemas do grupo depois de um ataque de ransomware. Backup de hora em hora, cópia imutável com Object Lock em modo Compliance, restauração testada todo mês sem ninguém clicar, alerta externo para cada rotina de backup, cópias cifradas com GPG, duas migrações entre três nuvens em cinco dias e um ensaio de desastre cronometrado, com o sistema no ar fora do servidor principal em cerca de 4,5 minutos.
---

# Infraestrutura e recuperação de desastre: do ransomware a três nuvens em cinco dias

**Período:** setembro de 2026 até hoje · **Papel:** arquitetura, operação, testes de restauração, migrações e ensaio de desastre · **Estado:** em produção numa VM ARM na Oracle Cloud em São Paulo desde 12/11/2026, com servidor reserva ensaiado em 05/12/2026 · **Atualizado em:** 05/12/2026

> Resumo em uma frase: depois que um ransomware criptografou os servidores físicos do grupo, reconstruí a operação em containers numa nuvem, com backup de hora em hora, uma cópia que nem eu consigo apagar, restauração testada de verdade e a capacidade de mudar de provedor em uma manhã, o que foi feito duas vezes em cinco dias.

## 1. Contexto e problema

Em 23/09/2026, um ransomware atingiu a rede do grupo industrial que dirijo. O hospedeiro de virtualização foi comprometido e as máquinas virtuais, inclusive a do banco de dados do ERP comercial, foram criptografadas. O ERP não voltou.

A reconstrução começou pelo que faturava: um sistema de cotação com ICMS ST, em produção em 30/09/2026, numa VPS com Docker. Em seguida vieram a contabilidade gerencial, os sites e os sistemas da Asset Tecnologia. A pergunta de infraestrutura passou a ser uma só: **se acontecer de novo, amanhã, o que se perde e quanto tempo leva para voltar?**

A resposta exigia três coisas: uma cópia que um invasor com acesso total não consegue apagar, restauração provada (não presumida) e independência de um provedor só.

## 2. Resultado

| Indicador | Hoje |
|---|---|
| Perda máxima de dados nos bancos críticos | 1 hora |
| Cópia imutável | Object Lock em modo Compliance, 60 dias |
| Restauração | testada todo mês, sozinha, em container descartável, com contagens comparadas à produção |
| Backup que falha | avisa por e-mail em minutos, por um serviço de fora dos servidores |
| Cópias fora do provedor principal | três destinos, dois deles com cópia cifrada, e um servidor reserva |
| Tempo de virada para outro provedor | cerca de 16 minutos, medidos em 12/11/2026 |
| Sistema no ar no servidor reserva a partir do último dump (ensaio) | cerca de 4,5 minutos de trabalho de máquina, medidos em 05/12/2026 |
| Custo do servidor principal | dentro da franquia gratuita da Oracle Cloud |

## 3. Arquitetura do backup

```mermaid
flowchart LR
  APP[Containers<br/>apps e bancos] --> H[pg_dump<br/>de hora em hora<br/>bancos críticos]
  APP --> D[pg_dump diário<br/>todos os bancos<br/>e configuração]
  H --> B2[(Backblaze B2<br/>Object Lock<br/>Compliance 60 dias)]
  D --> B2
  H --> GPG[Cifra GPG<br/>chave privada<br/>fora da nuvem]
  D --> GPG
  GPG --> GD[(Google Drive)]
  GPG --> OD[(OneDrive)]
  B2 -. chave só leitura,<br/>restrita a um prefixo .-> RES[Servidor reserva]
  APP -. bancos puxados<br/>de hora em hora .-> RES
```

- **De hora em hora.** Desde 05/11/2026, os bancos críticos (cotação, contabilidade gerencial e os dois sistemas da Asset com dados de clientes) são exportados a cada hora. A perda máxima numa queda caiu de 24 horas para 1 hora. Os bancos que podem ser recarregados da fonte pública ficam no diário.
- **Imutável.** Desde 07/10/2026, uma cópia vai para o Backblaze B2 com Object Lock em modo Compliance e retenção de 60 dias. Nesse modo, nem a conta dona consegue encurtar a retenção ou apagar o objeto antes do prazo.
- **Cifrado.** Desde 13/11/2026, tudo o que vai para o Google Drive e o OneDrive sai cifrado com GPG. A chave privada e a senha ficam fora dessas nuvens.
- **Menor privilégio.** A chave do servidor reserva só lê, e só o prefixo dos dumps horários: não enxerga o pacote de configuração, que contém as chaves de escrita. Testado: gravar com ela devolve acesso negado.

## 4. Testes que provam, não presumem

| Teste | Data | Resultado |
|---|---|---|
| Apagar definitivamente um objeto no B2 | 07/10/2026 | Negado pelo provedor. Sobrescrever criou uma versão nova e guardou a original |
| Restaurar o banco do ERP a partir do B2 | 07/10/2026 e 02/11/2026 | Dump baixado e restaurado num container descartável, com as contagens das tabelas iguais às da produção |
| Restaurar o banco de um sistema novo antes de abrir para uso | 05/11/2026 | Banco novo com as mesmas tabelas, migrations e dados de referência |
| Chave do reserva gravar fora do permitido | 06/11/2026 | Acesso negado |
| Restauração mensal automática | todo dia 1º, desde 20/11/2026 | Baixa do B2 o diário mais recente de cada banco, restaura num container descartável e confere: todas as tabelas do índice do dump, nenhuma vazia e nenhuma queda acima de 20% contra o mês anterior. Do lado do computador, 40 arquivos sorteados por origem baixados e comparados byte a byte com a cópia cifrada |
| Ensaio de queda do servidor principal | 05/12/2026 | Um sistema inteiro subiu no servidor reserva, do zero, com dados iguais aos da produção (detalhes na seção 5) |

Toda rotina de backup e de teste avisa um monitor externo (Healthchecks.io) quando começa e quando termina. Se falhar, ou simplesmente não rodar, chega um e-mail. Ficar fora dos servidores é o ponto: o aviso sai mesmo se o servidor principal cair inteiro. O mesmo monitor vigia o disco dos três servidores, a validade dos certificados de todos os domínios e, desde 05/12/2026, os erros e a lentidão dos aplicativos.

## 5. Ensaio de desastre: quanto tempo leva, de verdade

Até dezembro, a resposta para "se o servidor principal sumir agora" era uma estimativa. Em 05/12/2026 virou medida. Escolhi o sistema mais sensível, o SaaS contábil, que guarda certificados digitais A1 cifrados dos clientes, e subi uma cópia completa no servidor reserva sem tocar a produção nem o DNS.

```mermaid
flowchart LR
  C[Código<br/>versão em produção] --> I[Imagem compilada<br/>no reserva]
  DU[(Dump da última hora<br/>já no reserva)] --> R[Banco novo<br/>restaurado]
  I --> A[App no ar<br/>rede isolada<br/>rotinas externas desligadas]
  R --> A
  A --> V{Conferência<br/>contagens e<br/>dados cifrados}
```

| Etapa | Tempo acumulado |
|---|---|
| Código recebido e extraído | 14 s |
| Imagem compilada (ARM, sem cache) | 250 s |
| Banco restaurado a partir do dump | 261 s |
| Aplicativo respondendo, com login | cerca de 265 s |

- **RTO técnico de cerca de 4,5 minutos**, dos quais 4 são a compilação. Somando o tempo de alguém perceber, entrar e decidir, a meta realista é de 30 a 60 minutos.
- **RPO de até 1 hora.** O dump usado tinha 47 minutos. A tabela de auditoria da produção tinha 18 registros a mais que a cópia, exatamente o que aconteceu depois do dump; todas as outras tabelas principais bateram.
- **A chave guardada no reserva abre os dados cifrados.** Os 7 certificados A1 de clientes, arquivo e senha, abriram com a configuração da cópia. Backup que restaura o banco mas não decifra o que está nele não serve para nada, e isso só se descobre testando.
- **Isolado de propósito.** Rede própria, porta só local e todas as rotinas que falam com fora desligadas: captura de notas fiscais na Receita, e-mail, notificações e IA. Duas instalações consultando a Receita ao mesmo tempo bloqueariam o CNPJ dos clientes.

**O que o ensaio achou que a documentação não achava:** o arquivo de configuração do servidor reserva só podia ser lido pelo administrador, e o aplicativo roda sem privilégios (uma das correções da auditoria de segurança). O app subiu, mas sem configuração, respondendo "sem banco". Numa queda real, isso custaria o tempo do diagnóstico no pior momento possível. A correção virou parte do roteiro, que agora também desiste com o log na tela depois de 2 minutos, em vez de esperar para sempre.

## 6. Três nuvens em cinco dias

O desenho em containers, com cada sistema num compose próprio e os dados em dumps, foi posto à prova duas vezes na mesma semana.

| Data | De | Para | Motivo | Como |
|---|---|---|---|---|
| 07/11/2026 | VPS na Hetzner (Europa) | AWS em São Paulo | Latência: a primeira resposta caiu de cerca de 0,75 s para 0,05 s, uma diferença que o usuário percebia | Sistema a sistema, com a contagem de tabelas igual antes da troca de DNS; cerca de 30 containers; certificados emitidos em cerca de 1 minuto |
| 12/11/2026 | AWS em São Paulo | VM ARM na Oracle Cloud em São Paulo | Custo zero na franquia ARM, com mais memória, mantendo os dados no Brasil | Imagens ARM compiladas no servidor novo e testadas paradas; na virada, 9 bancos copiados com contagens idênticas, 36 containers, DNS trocado e certificados reemitidos em cerca de 16 minutos |

Depois da segunda migração, a AWS ficou como reserva parada, com os bancos da virada, e um servidor na Hetzner puxa os bancos da produção de hora em hora. Se a Oracle cair, há para onde voltar sem depender do backup em nuvem.

## 7. Decisões de engenharia

- **Containers e dumps, não imagens de máquina.** O que precisa sobreviver é o banco e a configuração. Todo o resto se reconstrói a partir do código. Por isso a migração é copiar dumps e subir composes, não clonar discos.
- **Imutabilidade no provedor, não na disciplina.** Uma cópia que depende de ninguém apagar não protege contra quem tomou o servidor. O modo Compliance tira essa decisão de qualquer pessoa, inclusive de mim.
- **Nuvem sincronizada não é backup.** Drive e OneDrive replicam o que chega, inclusive arquivo criptografado. Ficaram como cópia extra, cifrada, e não como a cópia principal.
- **Medir antes de migrar.** A primeira migração saiu de uma medição de latência; a segunda, de uma conta de custo e capacidade. Nenhuma das duas por preferência de marca.
- **Virada ensaiada.** Na Oracle, tudo foi compilado e testado com os apps parados horas antes; a virada foi só parar, copiar os bancos, conferir e trocar o DNS.

## 8. Lições

- **Um destino de backup falhou em silêncio.** Em 02/11/2026, uma conferência mostrou que a autorização de um dos destinos tinha sido revogada oito dias antes, depois de uma troca de senha. Os outros dois seguiram funcionando, o buraco foi reposto, e a lição ficou: backup sem alerta de falha é esperança, não backup.
- **Certificado não emite sozinho em todo caso.** Recarregar o proxy não emitiu o certificado de um domínio novo; reiniciar resolveu. Entrou no roteiro de publicação.
- **O servidor oficial também erra.** Um portal do governo entrega a cadeia TLS sem o certificado intermediário. A correção foi incluir o intermediário como autoridade adicional, sem desligar a verificação.
- **Chave em tela é chave vazada.** Colar segredo em terminal ou em captura de tela expôs chaves duas vezes; todas foram revogadas na hora. Desde então, segredo entra por script que não mostra o valor.
- **Um ajuste de segurança pode quebrar a recuperação.** Tirar o root dos containers foi certo, mas o servidor reserva tinha a configuração guardada só para o root. Só o ensaio mostrou isso. Toda mudança de segurança precisa passar também pelo caminho de recuperação, não só pela produção.
- **Recarregar não é aplicar.** Um arquivo de configuração montado dentro do container ficou preso à versão antiga depois de copiado por cima, e o recarregamento "deu certo" com a configuração velha. Desde então, a conferência é feita lendo o arquivo dentro do container, não no servidor.

## 9. Próximos passos

Os três passos que estavam aqui em novembro foram feitos: alerta de falha para cada rotina de backup (20/11/2026), restauração mensal automática (20/11/2026) e o primeiro ensaio de queda do principal (05/12/2026). Os próximos:

1. **Repetir o ensaio nos outros sistemas com dados de clientes** (clínicas, ERP e o [Citacerta](citacerta.md)), um roteiro por sistema.
2. **Ensaiar a ponta final**: proxy, certificado e troca de DNS para o reserva, com um subdomínio de teste.
3. **Refazer a cada semestre** e sempre que a forma de backup mudar.

## 10. Stack

Docker Compose · PostgreSQL 16 · Caddy com certificados automáticos · Cloudflare (DNS e proxy) · nginx nos sites estáticos · Ubuntu 24.04 em ARM (Oracle Cloud, São Paulo) · servidor reserva ARM na Hetzner · rclone · Backblaze B2 com Object Lock · GPG · Healthchecks.io · cron com trava contra execução simultânea.
