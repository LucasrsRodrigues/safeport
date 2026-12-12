# Safeport

**Backup criptografado, incremental e multi-nuvem para macOS.** Nativo em Swift e SwiftUI, gratuito e sem assinatura.

> Em planejamento. O código ainda não existe; o plano está em [PLANO.md](PLANO.md).

O Safeport copia as pastas que você escolher para disco externo, NAS, SFTP, S3, Backblaze B2, Cloudflare R2, Google Drive, OneDrive, Dropbox e outros. Tudo é criptografado no seu Mac antes de sair, com versões, retenção, agendamento e restauração de um arquivo só.

## Por que confiar

O Safeport não inventa formato de backup. Por baixo ele usa o [restic](https://restic.net) (motor de backup, BSD-2) e o [rclone](https://rclone.org) (acesso às nuvens, MIT). O formato do backup é aberto e documentado: **se o Safeport deixar de existir, seus backups continuam recuperáveis** com o `restic` na linha de comando. O app entrega um kit de recuperação explicando como.

## Licença

GPL-3.0. Os binários do restic e do rclone mantêm as próprias licenças (BSD-2 e MIT).
