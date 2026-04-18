# Ontwikkeling

## Repositories

| Repository | Doel |
|------------|------|
| [ha_City-Visitor-Parking](https://github.com/sir-Unknown/ha_City-Visitor-Parking) | Home Assistant custom integratie |
| [pyCityVisitorParking](https://github.com/sir-Unknown/pyCityVisitorParking) | Asynchrone Python-bibliotheek voor Nederlandse gemeentelijke parkeerproviders |
| [dev_CityVisitorParking](https://github.com/sir-Unknown/dev_CityVisitorParking) | Dev-werkruimte — VS Code workspace-bestand en hulpscripts |

## Dev-container

Open `CityVisitorParking.code-workspace` in VS Code om alle drie de repositories in één werkruimte te krijgen met gedeelde editorinstellingen.

De dev-container voert automatisch `uv sync --group dev` uit voor `pyCityVisitorParking` bij het opstarten. Als de omgeving niet synchroon loopt, voer het dan handmatig uit:

```bash
cd /workspaces/pyCityVisitorParking
uv sync --group dev
```

Als `gh` niet geauthenticeerd is (bijv. na een nieuwe container), voer dan de taak **"GitHub: Login"** uit (Ctrl+Shift+P → "Taak uitvoeren") om via de browser te authenticeren.

## Demoproviders

De integratie wordt geleverd met drie demogemeenten (Den Haag Demo, Eindhoven Demo, Groningen Demo) die vaste gegevens teruggeven en geen echte inloggegevens vereisen. Schakel ze in door het volgende toe te voegen aan `configuration.yaml` voordat Home Assistant wordt gestart:

```yaml
city_visitor_parking:
  demo: true
```

Zie [Configuratie — Demomodus](Configuratie#demomodus) voor volledige details.

## Home Assistant lokaal uitvoeren

Er zijn twee modi beschikbaar, elk als een **VS Code-taak** (Ctrl+Shift+P → "Taak uitvoeren") en een **startconfiguratie** (Ctrl+Shift+D, dan F5 om de debugger te koppelen).

| Modus | Bibliotheekbron | Wanneer te gebruiken |
|-------|----------------|----------------------|
| **PyPI latest** | Gepubliceerde versie van PyPI (automatisch bijgewerkt bij start) | Testen tegen de uitgebrachte bibliotheek |
| **local dev** | `/workspaces/pyCityVisitorParking/src` via `PYTHONPATH` | Ongepubliceerde bibliotheekwijzigingen testen samen met HA |

Beide taken sluiten elk actief HA-exemplaar af (SIGTERM, dan SIGKILL na 2 s), wissen het vergrendelingsbestand en het logboek, en streamen uitvoer naar een speciaal terminalpaneel.

**Taken** zijn de snelste manier om HA (opnieuw) te starten zonder debugger. **Startconfiguraties** starten HA onder debugpy zodat breekpunten werken in zowel de integratie als de bibliotheek.

## Tests lokaal uitvoeren

Synchroniseer vanuit de root van de `ha_City-Visitor-Parking`-repository de testomgeving en voer de integratietestsuite uit met:

```bash
uv sync --python 3.14.2 --group test --no-install-project
PYTHONPATH=. uv run pytest tests/components/city_visitor_parking
```

Het voorvoegsel `PYTHONPATH=.` is vereist zodat `custom_components` direct vanuit de repository-checkout geïmporteerd kan worden.

## ha_City-Visitor-Parking uitbrengen

### 1) Wijziging voorbereiden

1. Werk de versie bij in `custom_components/city_visitor_parking/manifest.json`.
2. Commit de wijziging (bijv.: `Bump version to 1.2.3`).
3. Open een pull request en stel het volgende in:
   - een duidelijke titel die overeenkomt met de wijziging
   - een korte beschrijving (samenvatting + testen)
   - relevante labels (bijv.: `backend`, `python`, `tests`, `documentation`, `translations`, `config-flow`, `diagnostics`, `chore`)
4. Merge het pull request nadat de vereiste checks zijn geslaagd.

### 2) GitHub-release publiceren

1. Ga naar **Releases** op GitHub.
2. Klik op **Draft a new release**.
3. Gebruik een tag die exact overeenkomt met de versie (bijv. `1.2.3`).
4. Vul de titel en release-notities in.
5. Klik op **Publish release**.

### 2a) Automatische release-notities (Release Drafter)

Deze repository gebruikt Release Drafter om automatisch release-notities te verzamelen in een conceptrelease.

1. Zorg ervoor dat pull requests labels hebben zoals `bug`, `feature` of `documentation`.
2. Ga naar **Releases** op GitHub en open de conceptrelease aangemaakt door Release Drafter.
3. Beoordeel en verfijn de release-notities.
4. Publiceer de release met een tag die exact overeenkomt met de versie.

### 2b) GitHub-release publiceren via CLI

Vereiste: je bent ingelogd met GitHub CLI (`gh auth login`).

1. Maak een tag aan die exact overeenkomt met de versie:
   ```bash
   git tag 1.2.3
   git push origin 1.2.3
   ```
2. Publiceer de release met automatisch gegenereerde notities:
   ```bash
   gh release create 1.2.3 --title "1.2.3" --generate-notes
   ```

### 3) Release-asset verifiëren

Na het publiceren start de workflow `.github/workflows/release.yaml` automatisch en uploadt `city_visitor_parking.zip` als release-asset.
Controleer op de releasepagina of het bestand aanwezig is.

## pyCityVisitorParking — bibliotheekontwikkeling

### Controles

Voer deze uit vanuit de root van de `pyCityVisitorParking`-repository voordat je een PR opent of een release maakt:

```bash
uv run --group lint ruff check .
uv run --group lint ruff format --check .
uv run --group typecheck pyright
uv run --group test pytest
uv run --group schema python -m pytest -o addopts=-q tests/test_manifest_schema.py
uv build
uvx twine check dist/*
```

### Provider-structuur

Providers leven onder `src/pycityvisitorparking/provider/<provider_id>/`:

```text
src/pycityvisitorparking/provider/<provider_id>/
  manifest.json
  __init__.py
  api.py
  const.py
  README.md
  CHANGELOG.md
```

Elke `manifest.json` moet `id`, `name`, `capabilities.favorite_update_fields` en `capabilities.reservation_update_fields` bevatten. Providers worden ontdekt door manifests te lezen zonder providermodules te importeren.

Gerelateerde documentatie (in de pyCityVisitorParking-repository):
- Provider-framework: `src/pycityvisitorparking/provider/README.md`
- Provider-sjabloon: `docs/provider-template/`
- Provider-ontwikkelgids: `docs/provider-development/README.md`

### Live controles uitvoeren

`scripts/provider_live_check.py` voert end-to-end controles uit tegen een live provider (login, vergunning, reserveringen, favorieten).

```bash
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.rijswijk.nl \
USERNAME=... PASSWORD=... \
python scripts/provider_live_check.py

# Volledige aanmaak/bijwerk/beëindig-flows met een kenteken
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.rijswijk.nl \
USERNAME=... PASSWORD=... LICENSE_PLATE=AB12CD \
python scripts/provider_live_check.py --run-all --post-create-wait 5

# Gesaniteerde HTTP-traces dumpen voor gebruik in issues
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.rijswijk.nl \
USERNAME=... PASSWORD=... LICENSE_PLATE=AB12CD \
python scripts/provider_live_check.py --run-all --dump-json --dump-dir .tmp/http-trace --sanitize-output
```

Nuttige vlaggen:

| Vlag | Doel |
|------|------|
| `--run-all` | Inclusief reserverings- en favorietenflows |
| `--debug-http` | Print samenvattingen van verzoek/antwoord (methode, URL, status) |
| `--dump-json` | Print gesaniteerde verzoek/antwoord-JSON naar de terminal |
| `--dump-dir <pad>` | Schrijf gesaniteerde JSON naar een run-bestand voor delen |
| `--sanitize-output` | Redigeer ID's, namen, kentekens en geheimen uit stdout |
| `--traceback` | Print volledige Python-tracebacks bij fout |

Een bestaand dump-bestand saniteren voordat je het deelt:

```bash
python scripts/sanitize.py .tmp/http-trace/<run-bestand>.json \
  --output .tmp/http-trace/<run-bestand>.sanitized.json
```

**Veiligheidswaarschuwingen:**
- Deel nooit ruwe inloggegevens of volledige kentekens.
- Controleer altijd de gesaniteerde uitvoer voordat je die plaatst in een issue of chat.

### pyCityVisitorParking uitbrengen

De pakketversie komt van de git-tag via `hatch-vcs`. Bewerk een versiestring nooit handmatig.

1. Werk `CHANGELOG.md` bij (root en getroffen provider) met de release-entries.
2. Voer alle lokale controles uit (zie hierboven).
3. Commit de releasewijzigingen.
4. Maak een geannoteerde tag aan en push:
   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push
   git push origin vX.Y.Z
   ```
5. Bevestig dat de `CI`-workflow slaagt voor de tag.
6. Publiceer de GitHub-release voor tag `vX.Y.Z`.
7. De `Release`-workflow bouwt en publiceert automatisch naar PyPI via OIDC.

Versieregels:
- Verhoog **MINOR** voor toevoeging van providers.
- Verhoog **PATCH** voor bugfixes.

Voor volledige details zie `docs/RELEASING.md` in de pyCityVisitorParking-repository.
