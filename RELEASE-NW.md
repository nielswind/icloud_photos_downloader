# Egen release (release-nw)

Sådan laver du et Docker-image fra din egen fork (`nvwin`) til din egen maskine. Filen, branchen `release-nw` og workflowet hører kun til i forken og skal ikke med i en PR til det officielle projekt.

## Kort fortalt

- Det, der skal med i næste version, merges ind i `release-nw`.
- Et git tag, der starter med `nw-`, starter bygningen. Et push til branchen uden tag bygger ikke noget image.
- Imaget får git-tagget som Docker-tag, og `latest` flyttes til det:
  - `ghcr.io/nielswind/icloud_photos_downloader:nw-1.36.2-1`
  - `ghcr.io/nielswind/icloud_photos_downloader:latest`
- Imaget er kun til amd64.

## Navngivning af tags

`nw-<projektets version>-<løbenummer>`, fx `nw-1.36.2-1`, `nw-1.36.2-2`, `nw-1.37.0-1`.

- **Brug ikke tags, der starter med `v`.** De starter projektets eget release-workflow i forken.
- Brug kun bogstaver, tal, `.`, `_` og `-`. Med `/` starter workflowet ikke, og `+` er ikke tilladt i et Docker-tag.
- Genbrug ikke et tag. Lav et nyt løbenummer.

## Lav en ny version

1. Hent det nyeste, og merge det ind, der skal med:

   ```
   git switch release-nw
   git pull nvwin release-nw
   git fetch origin --tags
   git merge v1.37.0            # ny release af projektet
   git merge <din-branch>       # nye egne rettelser, hvis der er nogen
   ```

   Rettelser, der allerede er merget ind, bliver liggende og skal ikke merges igen. Er en branch blevet rebaset, efter at den blev merget, så hent kun de nye commits med `git cherry-pick <commit>`; ellers kommer de gamle med to gange.

   Er en af dine rettelser kommet med i projektet, og giver den konflikter, så vælg projektets version.

2. Kør kontrollerne:

   ```
   scripts/lint && scripts/type_check && scripts/test
   ```

3. Push branchen først og derefter tagget. Workflowet afviser et tag, der ikke ligger på `release-nw` i forken.

   ```
   git push nvwin release-nw
   git tag nw-1.36.2-1
   git push nvwin nw-1.36.2-1
   ```

   **Brug aldrig `git push nvwin --tags`.** Det sender også projektets `v*`-tags til forken og kan starte projektets release-workflow der.

4. Følg bygningen under [Actions](https://github.com/nielswind/icloud_photos_downloader/actions) ("Release NW Image"). Den tager et par minutter.

## Opdater maskinen

```
docker pull ghcr.io/nielswind/icloud_photos_downloader:latest
```

Genskab derefter containeren; en kørende container skifter ikke selv til det nye image. Med Docker Compose: `docker compose pull && docker compose up -d`.

`icloudpd --version` viser `0.0.1` i disse images. Se i stedet på Docker-tagget, hvilken version der kører.

## Gå tilbage til en ældre version

Brug det faste tag i stedet for `latest`, fx `ghcr.io/nielswind/icloud_photos_downloader:nw-1.36.2-1`.

`latest` peger på det tag, der sidst blev bygget, ikke det højeste versionsnummer. Genkører du et gammelt tags workflow, flytter `latest` altså tilbage til det.

## Hvis det fejler

| Problem | Løsning |
|---|---|
| Workflowet starter ikke | Tagget skal starte med `nw-`, være pushet til `nvwin` og pege på et commit, der indeholder `.github/workflows/test-image.yml`. |
| `... is not on release-nw` | Push `release-nw` til `nvwin`, og vælg "Re-run failed jobs". |
| `permission_denied: write_package` | Giv repoet rollen **Write** under "Manage Actions access" i [pakkens indstillinger](https://github.com/users/nielswind/packages/container/icloud_photos_downloader/settings), og genkør. |

En genkørsel vises som et nyt forsøg (attempt) under den samme kørsel, ikke som en ny linje i listen.

Slet et forkert tag med `git tag -d <tag>` og `git push nvwin --delete <tag>`. Det image, der eventuelt er bygget, slettes særskilt under pakken på GitHub.
