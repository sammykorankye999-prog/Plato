# Automatic encrypted database backups

The workflow `.github/workflows/plato-daily-backup.yml` runs every day at 02:17 UTC and can also be started manually from GitHub Actions. It dumps the PostgreSQL `public` schema, encrypts the dump with GPG/AES-256, uploads the encrypted file as a GitHub Actions artifact, and records successful runs in the Flask admin dashboard.

## One-time setup

In the GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret name | Value |
| --- | --- |
| `SUPABASE_DATABASE_URL` | The PostgreSQL connection URI from Supabase **Connect**. Use a session-pooler URI and keep the database password private. |
| `BACKUP_ENCRYPTION_KEY` | The existing backup encryption key, copied from your private local secrets file. It must be the same key stored in Render. |

Never paste either value into chat, source files, or workflow logs. GitHub Free includes 500 MB of artifact storage. Each backup artifact expires after 7 days, so confirm the backups fit within your account’s storage allowance.

After the Flask app deploys and creates the `automated_backup_run` table, open **GitHub → Plato → Actions → Plato daily database backup → Run workflow** once. A successful run uploads an encrypted `.dump.gpg` artifact and appears in the **Automatic database backups** section of the Flask admin dashboard. Scheduled runs then continue daily.

## Restore notes

This is an encrypted logical backup of the PostgreSQL `public` schema. It does not include Supabase-managed Auth data, Supabase Storage objects, or Render/Vercel environment settings. Download the artifact from the matching GitHub Actions run, verify its checksum, decrypt it with GPG using the same `BACKUP_ENCRYPTION_KEY`, and rehearse restoration into a separate staging database before using it for recovery. Do not restore over production as a routine rollback.

The password pepper and encryption keys are not inside the dump. Keep the existing Render secrets safe and retain an independent copy of the encryption key; losing it makes the encrypted artifacts unusable.
