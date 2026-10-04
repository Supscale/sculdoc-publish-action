# Action GitHub `Supscale/sculdoc-publish-template`

Templates as code : publie les templates Sculdoc d'un dépôt depuis sa CI, ou les vérifie à blanc sur une pull request. Action JavaScript (Node 24) qui exécute la CLI `sculdoc` en processus, sans rien installer.

```yaml
- uses: Supscale/sculdoc-publish-template@v1
  with:
      api-url: ${{ vars.SCULDOC_URL }}
      api-key: ${{ secrets.SCULDOC_PUBLISH_KEY }}   # clé d'API `publish`
      dir: templates                                 # un dossier de template, ou un dossier de dossiers
```

| Entrée | Défaut | |
|---|---|---|
| `api-url` | — | origine de l'API (sans `/v1`) |
| `api-key` | — | clé d'API de publication (`access: publish`), masquée dans les journaux |
| `dir` | `.` | dossier d'un template (`sculdoc.json`) ou dossier dont les sous-dossiers sont des templates |
| `publish` | `true` | `false` : vérification à blanc. **Jamais de publication sur un événement `pull_request`** |
| `changelog` | « Publication depuis le commit <sha> » | changelog de la publication |
| `against` | `latest` | version comparée par la vérification à blanc |
| `comment` | `true` | commenter le rapport sur la PR (un seul commentaire, mis à jour) |
| `github-token` | `github.token` | jeton du commentaire (`pull-requests: write`) |

| Sortie | |
|---|---|
| `mode` | `publish` ou `check` |
| `version`, `docs-url`, `published` | un seul template : version publiée ou déjà à jour, URL de sa documentation générée (lue avec une clé d'API), `true` si une version a été publiée |
| `versions`, `docs-urls` | JSON `{ "<slug>": … }` de tous les templates |
| `valid`, `breaking` | vérification à blanc : tout est publiable ; un changement casse le contrat de la version comparée |

**Publication** : `sculdoc template sync --json` par template (validation locale, dépôt des polices et assets, brouillon, publication si le contenu diffère de la dernière version). **Vérification à blanc** : `sculdoc template check --json` (`POST /v1/templates/{t}/check` : contrôles de la publication et diff, rien n'est stocké ; seuls les assets, inertes, sont déposés, pas les polices), rapport Markdown dans le résumé du job et en commentaire de PR ; l'étape échoue si un template serait refusé. Un changement cassant n'échoue pas : il est signalé (les appelants épinglés gardent leur version).

## Développement et publication

```bash
pnpm --filter @sculdoc/github-action build       # dist/index.mjs (esbuild), non commité
pnpm --filter @sculdoc/api test -- github-action # bout en bout : API en processus, GitHub simulé
```

La CI l'exécute sur `examples/consumer-template` (`uses: ./tools/github-action`, job `action`). Le workflow `release` pousse `action.yml`, `README.md` et `dist/` vers le dépôt `Supscale/sculdoc-publish-template` (étiquettes `vX.Y.Z` et `vX`) quand `@sculdoc/github-action` change de version ; il écrit par la clé de déploiement de ce seul dépôt (secret `ACTION_DEPLOY_KEY` de `Supscale/sculdoc`). Hors GitHub, la CLI fait la même chose (`sculdoc template check` / `sync --json`, `tools/cli/README.md`).
