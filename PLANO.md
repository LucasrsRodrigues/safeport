# Safeport — plano

> **Nome fechado em 12 dez 2026: Safeport** (família Shellport, Keyport, Pocketport, Wireport, Meetport, Clipport, Shotport, Toolport, Mailport). Bundle id `app.safeport.mac`, dados em `~/Library/Application Support/Safeport`.

É um gerenciador de backup **criptografado, incremental e multi-nuvem**, nativo para macOS. A inspiração é o **Duplicati** (backup com deduplicação e criptografia no cliente para dezenas de destinos), mas sem servidor web, sem runtime .NET e com a cara dos Ports. O app manda o Mac (ou só as pastas escolhidas) para disco externo, NAS, S3, B2, Google Drive, OneDrive, Dropbox, SFTP e outros, com agendamento, versões, retenção e restore de um arquivo só.

O stack é o mesmo da família: Swift 6, SwiftUI + AppKit, SwiftPM + XcodeGen e certificado local estável. O design é feito no Figma antes de qualquer código.

## A regra mais importante: não inventar formato de backup

Backup é o software em que um bug não quebra uma tela, ele **perde os dados de alguém**, e isso só aparece no dia do restore. Por isso o Safeport **não tem motor próprio**:

- **restic** (BSD-2, v0.20.0) é o motor: blocos com hash, deduplicação, AES-256 + Poly1305, snapshots, retenção, verificação e restore.
- **rclone** (MIT, v1.76.1) é a ponte para as nuvens: o restic fala com ele nativamente e ele cobre mais de 70 destinos.
- Os dois são binários Go únicos, sem runtime. Vão dentro do app, como o `kalam` no Pocketport e o Lima no app de containers.

Consequência que vira argumento de venda: **se o Safeport sumir, o backup continua recuperável** com o `restic` na linha de comando. O formato é aberto e documentado. O app entrega um **kit de recuperação** que explica isso.

O que é nosso, e é onde o app se diferencia: interface, agendamento, snapshot APFS, Keychain, assistente de destinos, navegador de versões, barra de menu, notificações e **teste de restore automático**.

## Referências: o que cada um traz

| Referência | O que aproveitamos | O que evitamos |
|---|---|---|
| Duplicati | Multi-destino, criptografia no cliente, retenção inteligente ("7 diárias, 4 semanais, 12 mensais"), verificação por amostra após cada backup | UI web em localhost, runtime .NET, banco SQLite local que corrompe e demora a reconstruir |
| Arq | Planos com origem + destino + agenda; navegador de versões; app nativo | Visual datado, licença paga |
| Time Machine | Restore "voltar no tempo" por pasta; snapshots locais APFS; zero configuração | Só disco local/NAS, sem nuvem |
| restic / Kopia | Formato aberto, `check`, `copy` entre repositórios | Só CLI (restic) ou Electron (Kopia) |
| Backblaze Personal | "Instala e esquece", exclusões padrão sensatas | Preso a um destino, assinatura |

Só a ideia é aproveitada. Textos, ícones e visual são nossos.

## Conceitos do app

- **Plano**: o que copiar (pastas + exclusões), para onde (destino), quando (agenda) e quanto guardar (retenção). Um plano = um repositório restic.
- **Destino**: onde o repositório mora (pasta local, disco externo, SFTP, S3-compatível, Google Drive…).
- **Cópia extra**: um segundo destino que recebe os mesmos snapshots via `restic copy` (regra 3-2-1: duas mídias, uma fora de casa) sem ler o disco de novo.
- **Versão**: um snapshot do restic, mostrado como data/hora com tamanho e o que mudou.
- **Saúde**: resultado do último `check` e do último teste de restore.

## Escopo

### MVP

**Planos e destinos**
- Criar plano em assistente: origem → destino → senha → agenda e retenção → resumo.
- Destinos: **pasta local / disco externo**, **SFTP** (lê os hosts do Shellport depois, na v1), **S3-compatível** (AWS S3, Cloudflare R2, Wasabi, IDrive e2, MinIO), **Backblaze B2**, **Google Drive**, **OneDrive**, **Dropbox**.
- Login OAuth das nuvens pelo navegador (fluxo `rclone authorize`), tokens no Keychain.
- Testar conexão antes de salvar; mostrar espaço livre quando o destino informa.
- Exclusões padrão para Mac (caches, `~/Library/Caches`, `DerivedData`, `node_modules`, `.Trash`, máquinas virtuais, `*.photoslibrary` opcional) com edição por plano.

**Criptografia e senhas**
- Senha do repositório gerada ou escolhida, guardada no Keychain (`app.safeport.mac`).
- **Kit de recuperação** obrigatório ao criar o plano: PDF/arquivo com senha, endereço do destino e os comandos `restic` para restaurar sem o app. O usuário confirma que guardou.
- Nenhuma credencial em arquivo: o rclone recebe o destino por *connection string* e variáveis de ambiente na hora de rodar; nada de `rclone.conf` em disco.

**Execução**
- Agendamento: a cada hora, diário, semanal, ou "quando o disco X for conectado".
- Roda com o app fechado: agente de login (`SMAppService`) que dispara os planos.
- Pausa na bateria abaixo de N %, em rede limitada (Wi-Fi marcado como caro / hotspot) e em Modo de Pouca Energia; retoma depois.
- Limite de banda opcional por plano.
- Snapshot APFS local antes do backup, para os arquivos ficarem consistentes (se a Fase 0 provar que dá sem root; senão, backup direto com aviso de arquivo em uso).
- Progresso ao vivo (arquivos, bytes, velocidade, ETA) a partir do `restic backup --json`.
- Retenção com `restic forget --prune` após o backup (ou em janela própria para não pesar).
- Verificação: `restic check --read-data-subset` em amostra semanal.

**Restore**
- Navegador de versões: escolher plano → data → navegar pastas como no Finder → restaurar arquivo/pasta para o local original ou outra pasta.
- Busca por nome em todas as versões (`restic find`).
- Quick Look de um arquivo de uma versão antiga (baixa para temporário).
- Restore completo do plano para uma pasta.

**App**
- Janela principal: lista de planos com status (ok, rodando, atrasado, erro), último e próximo backup, tamanho no destino.
- Barra de menu com status, "fazer backup agora", pausar tudo, e progresso.
- Notificações: falha, backup atrasado há N dias, destino cheio, kit de recuperação pendente.
- Onboarding guiando o **Acesso Total ao Disco** (Full Disk Access), com detecção se foi dado.
- Histórico de execuções com log legível e log bruto do restic.

### v1
- **Teste de restore automático**: periodicamente restaura uma amostra aleatória de arquivos para um temporário e compara o hash com o original. É o que realmente prova que o backup serve.
- **Cópia extra** (segundo destino via `restic copy`) e painel "3-2-1".
- Mais destinos expostos na UI (WebDAV, FTP, Box, pCloud, MEGA, Azure Blob, Google Cloud Storage, Storj, Proton Drive se o rclone estável suportar).
- Integração com a família:
  - **Shellport**: destinos SFTP a partir dos hosts e chaves já cadastrados.
  - **Keyport**: o kit de recuperação pode ser guardado como item seguro.
  - Backup dos dados dos outros Ports como plano pronto ("Ports": Keyport, Wireport, Clipport, Mailport, Shellport).
- App Intents (Atalhos, Spotlight): "fazer backup agora", "status do backup".
- Comparar duas versões (o que mudou entre elas).
- Estimativa de custo mensal por destino (tamanho × preço por GB informado pelo usuário).

### v2
- Backup de bibliotecas especiais com cuidado (Fotos, Mensagens) e restauração guiada.
- Montar uma versão como volume (exige FUSE/FSKit; avaliar FSKit do macOS 26).
- Restore "bare metal" guiado (Mac novo: instalar Safeport → apontar destino → restaurar tudo).
- Servidor MCP local só leitura (status e listagem de versões para agentes).

## Arquitetura

```
Janela / barra de menu / App Intents
        │
        ▼
  AppModel ──► Store (GRDB: planos, destinos, execuções, logs, saúde)
        │
        ├─► Scheduler (agente de login via SMAppService; gatilhos: horário, disco montado, retomada após pausa)
        │        │
        │        ▼
        │   Runner (fila, um plano por vez por destino, pausa/retoma, energia e rede)
        │        │
        ▼        ▼
  Engine: ResticClient ── Process(restic, --json) ── parse de mensagens (status, summary, error)
        │                         │
        │                         └─ backend rclone: -o rclone.program=<bin embutido>
        │                                            destino via connection string + env
        ▼
  Secrets (Keychain: senha do repositório, tokens OAuth, chaves S3/B2)
  Snapshots (APFS local snapshot antes do backup, se viável)
```

Pacotes SwiftPM:
- `DesignSystem`: tokens do Figma e componentes.
- `Engine`: `ResticClient` (backup, snapshots, ls, find, restore, dump, forget, prune, check, copy, unlock), decodificação do JSON, cancelamento limpo (SIGINT para o restic soltar o lock).
- `Remotes`: modelo de destinos, montagem da connection string do rclone, OAuth via `rclone authorize`, teste de conexão, espaço livre (`rclone about`).
- `Scheduler`: agenda, regras de energia/rede (NWPathMonitor `isExpensive`/`isConstrained`, IOPowerSources), gatilho de disco montado.
- `Store`: GRDB com migrações.
- `Secrets`: Keychain.
- `AppUI`: janelas, barra de menu, assistente, navegador de versões, ajustes, onboarding.
- Ferramentas: `Brand`, `Snapshots` (capturas para o Figma/README), como nos irmãos.

Binários embutidos em `Contents/Resources/bin/` (restic e rclone, arm64 + x86_64 unidos com `lipo`), assinados junto com o app. Avisos de licença (BSD-2 e MIT) em `Vendor/`. Atualização dos binários é manual e versionada no repositório, com checksums conferidos contra os releases oficiais.

## Fase 0: provas técnicas

| Prova | Critério |
|---|---|
| restic + rclone embutidos e assinados (ad-hoc + certificado local) rodando de dentro do `.app` | `restic version` e `rclone version` executam a partir do bundle; Gatekeeper não bloqueia |
| Backup de 50 GB (fotos + código) para pasta local | conclui; segundo backup sem mudanças < 1 min; progresso JSON parseado sem perder mensagens |
| Mesmo backup para B2 ou R2 via rclone com connection string e credenciais só por env | funciona sem `rclone.conf` em disco |
| OAuth do Google Drive pelo `rclone authorize` aberto pelo app | token capturado e guardado no Keychain; renovação automática funciona |
| Snapshot APFS antes do backup | dá para criar e ler o snapshot sem root? Se não, documentar e seguir sem |
| Acesso Total ao Disco | detectar se foi concedido; confirmar que a permissão **sobrevive a um rebuild** com o certificado local reaproveitado (como a Acessibilidade no Clipport) e que vale para o restic filho |
| Agente de login rodando plano com o app fechado | dispara no horário; mostra notificação; app aberto depois vê o histórico |
| Cancelar no meio e retomar | o restic solta o lock; próximo backup não exige `unlock` manual |
| Restore de 1 arquivo de um repositório com 100 mil arquivos | navegador lista a pasta em < 2 s (cache do `restic ls` no Store) |

## Telas para o Figma (06 — Website Design)

1. Boas-vindas + Acesso Total ao Disco
2. Janela principal (planos e status) — vazia e com planos
3. Novo plano: origem (pastas, exclusões, tamanho estimado)
4. Novo plano: destino (lista de provedores + formulário/OAuth + teste)
5. Novo plano: senha + kit de recuperação
6. Novo plano: agenda, retenção, energia e rede
7. Detalhe do plano (histórico de execuções, saúde, tamanho no destino)
8. Backup em andamento / erro / atrasado
9. Navegador de versões e restore
10. Barra de menu
11. Ajustes (geral, notificações, energia, avançado/logs)
12. Saúde e teste de restore (v1, mas desenhado já)

Cada tela em Light + Dark com painel "Spec — Interações & Animações", como nos irmãos.

## Ondas (depois da Fase 0 e do design aprovado)

1. **Fundação**: pacotes, DesignSystem, Store, Secrets, Engine com testes contra repositório local real, janela principal com dados de demonstração (`SAFEPORT_DEMO=1`).
2. **Planos e destinos**: assistente completo, destinos locais/SFTP/S3/B2, kit de recuperação, backup manual com progresso.
3. **Nuvens OAuth + agendamento**: Google Drive, OneDrive, Dropbox; agente de login, regras de energia/rede, retenção e verificação, notificações.
4. **Restore**: navegador de versões, busca, Quick Look, restore parcial e completo.
5. **Acabamento**: barra de menu, onboarding, estados vazios e de erro, ajustes, logs, README, `scripts/release.sh`, v1.0.0.

A v1 entra nas ondas 6 em diante: teste de restore, cópia extra, mais destinos, integração com os Ports, App Intents.

## Cuidados

- **Testes contra restic real**: a camada `Engine` é testada criando repositórios temporários de verdade, não só com mocks. Destinos de nuvem testados com MinIO local (S3) e um servidor SFTP local.
- Nenhum dado sai do Mac além do que vai, já criptografado, para o destino escolhido. Sem telemetria.
- Nunca apagar nada no destino sem a política de retenção explícita do usuário; `prune` mostra prévia na primeira vez.
- Senha perdida = backup perdido. O app diz isso com todas as letras no passo da senha e não deixa pular o kit de recuperação.
- Assinatura ad-hoc: usar o mesmo certificado local estável dos irmãos para a permissão de disco não cair a cada build.

## Decisões fechadas (12 dez 2026)

- **Nome:** Safeport.
- **Motor:** restic + rclone embutidos; sem formato próprio.
- **Marca:** escotilha esmeralda com escudo e camadas; tagline "Backup que volta." (aprovada 12 dez 2026).
- **Repositório:** público, GPL-3.0 — https://github.com/LucasrsRodrigues/safeport
- **Figma:** "Safeport — Design" — https://www.figma.com/design/5xhmL6kDtfdEy70ZiUXf1R (10 páginas preenchidas; marca e direção visual aprovadas em 12 dez 2026; 13 telas Light/Dark com specs e design system aprovados em 12 dez 2026).

## Decisões em aberto

1. **macOS mínimo**: sugestão **26+**, como Mailport e Meetport (Liquid Glass, FSKit para montar versões no futuro). A alternativa é 15+.
2. **Destinos do MVP**: a lista acima (local, SFTP, S3-compatível, B2, Google Drive, OneDrive, Dropbox) está boa ou corta/adiciona algum?
3. **iCloud Drive como destino**: tecnicamente é uma pasta, mas o iCloud pode tirar arquivos do disco ("otimizar armazenamento") e o restic escreve milhares de arquivos. Sugestão: permitir como "experimental" na v1, não no MVP.
4. **Cliente OAuth próprio** (Google/Microsoft/Dropbox) ou usar os client IDs padrão do rclone no MVP? Sugestão: padrão do rclone no MVP, próprio na v1 (os padrões são compartilhados e têm limite de uso).
