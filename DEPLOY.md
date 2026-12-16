# Despliegue

Esta app se despliega con **vps-infra** (repo `Feli87/vps-infra`), app `core`:
el manifiesto es `apps/core.json` y la guía completa, `docs/CI-CD-local.md`.

```bash
# desde el clon de vps-infra en la PC (Linux/WSL)
cli/vps-deploy core                # despliega la punta de `main` (tiene que estar pusheada)
cli/vps-deploy core --out /tmp/core   # solo compila y muestra lo que subiría
```

- **Solo pnpm** (nada de npm/npx/yarn): `pnpm install --frozen-lockfile`. La política de
  scripts de instalación está en cada `pnpm-workspace.yaml`. Bun es el runtime.
- El VPS no guarda el código fuente: corre `/srv/core/current` con el usuario `core`.
  Los secretos y datos viven en `/srv/core/shared` (`.env`, `data/core.db`).
- Volver atrás: `ssh -p 5705 -i ~/.ssh/vps_deploy_ed25519 deploy@138.36.236.61 rollback core`.
- El backend viaja como bundle de `bun build` (`backend/server.js` y `backend/migrate.js`); las dependencias de producción las instala `activate` con pnpm.
- Migraciones drizzle (`backend/drizzle`): `activate` corre `migrate.js` antes de cambiar de release.
- SQLite en WAL: para copiar la base usar `VACUUM INTO`, nunca el `.db` solo.
