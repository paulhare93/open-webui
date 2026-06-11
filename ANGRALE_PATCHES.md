# Angrale patches — paulhare93/open-webui fork

Canonical branch: **`angrale-patches`** (stabilny accumulator, NIE version-churn `vN`).
Base upstream: **v0.9.6** (rebase 2026-06-02 z v0.9.5).

Ten fork to nasza utrzymywana wersja Open WebUI dla **chat.angrale.org**. Zbiera wszystkie poprawki potrzebne nam, których upstream nie ma (lub odrzucił). Każdy patch ma: co robi, dlaczego, upstream ref, warunek sunset (kiedy można usunąć bo upstream naprawił).

## Zasada prowadzenia

- **Każda poprawka dobra dla nas idzie do tego brancha**, nie jako runtime bind-mount/override na VPS (kruche, niewidoczne, drift-prone).
- Branch `angrale-patches` rebase'owany na upstream `dev` przy okazji bumpów. Po rebase: dla każdego patcha sprawdź warunek sunset — jeśli upstream naprawił, usuń patch (nie przenoś przy rebase) i przenieś do sekcji „Sunset log" poniżej.
- Build: GHA `docker.yaml` triggeruje na `angrale-patches` → GHCR image. `IMAGE_NAME=${GITHUB_REPOSITORY,,}` → publikuje `ghcr.io/paulhare93/open-webui`. Multi-arch manifest merge faja (403 GHCR fork org perm) — pinujemy **amd64 digest** (wariant `main`, bez suffixu) w `angrale-knowledge-base/vps/docker-compose.yml` (VPS x86).
- Deploy: digest pin w compose, manual rsync + `docker compose up -d open-webui` (patrz angrale-knowledge-base).

## Patch stack (3)

### 1. PR #24106 — MCP tool calls in non-streaming native mode
- **Commit**: `7ea997cf9`
- **Plik**: `backend/open_webui/utils/middleware.py`
- **Co**: re-derive upstream PR #24106 (closed bez merge) jako czysty addytywny patch (161+/0−). Dodaje `_execute_tool_calls_non_streaming()` + hook w `non_streaming_chat_response_handler` — wykonuje `tool_calls` z native function calling w odpowiedziach non-streaming i robi drugie wywołanie LLM z wynikami.
- **Dlaczego**: v0.9.6 wykonuje tool_calls TYLKO w `streaming_chat_response_handler`; non-streaming handler je parsował, ale nie wykonywał (issues #15939, #24906, #21760). Funkcja mirroruje 1:1 wzorzec egzekucji ze streaming handlera (`tool['callable']` → `get_updated_tool_function` → `await`; direct tool servers przez `event_caller`).
- **Sunset**: upstream zmerguje #24106 (lub doda równoważne wykonywanie tool_calls w non-streaming). Weryfikacja: `grep -c _execute_tool_calls_non_streaming` w `middleware.py` po rebase + czy 0.9.x `non_streaming_chat_response_handler` zawiera egzekucję tool_calls.

### 2. toolIds auto-resolve from model.info.meta.toolIds
- **Commit**: `a68cfe969`
- **Plik**: `backend/open_webui/utils/middleware.py` (`process_chat_payload`)
- **Co**: custom fix (nie upstream PR). Gdy `metadata.tool_ids` puste, czytaj `model.info.meta.toolIds` (narzędzia przypięte per-model w admin Models > Edit > Tools picker) i persistuj do metadata. Mirroruje istniejący wzorzec `model_skill_ids` (upstream dodał go dla skillIds przy feature skills #25037, ale NIE dla toolIds).
- **Dlaczego**: bez tego per-model przypięte MCP narzędzia nigdy nie docierały do tool resolution loop (`tool_ids=None`) — picker w adminie był martwy.
- **Sunset**: upstream doda per-model toolIds resolution (brak known issue/PR — kandydat na nasz upstream PR; wzorzec `skillIds` już tam jest, więc PR byłby naturalny). Weryfikacja: `grep "get('toolIds'" middleware.py`.

### 3. PR #24104 — verify endpoint 500 on MCPClient.disconnect
- **Commit**: `93222ac5c`
- **Plik**: `backend/open_webui/utils/mcp/client.py`
- **Co**: re-apply jako minimalna delta semantyczna (nie cały cherry-pick, który refaktorował też importy). Dwie zmiany: (1) `connect()` error path — `asyncio.shield(self.disconnect())` → `await self.disconnect()` (shield tworzy nowy Task → narusza anyio cancel-scope task-ownership dla streamable_http); (2) `disconnect()` handler — konsolidacja `except TimeoutError/RuntimeError/Exception` → `except BaseException` (anyio cancel-scope violations rzucają BaseException, omijały 3 handlery → 500 na `/verify`). Usunięty osierocony `import asyncio`; importy OAuth zachowane (upstream używa ich więcej po #24690).
- **Sunset**: upstream merge #24104 lub gdy 0.9.x `client.py` `connect()` nie używa już `asyncio.shield(self.disconnect())`. Weryfikacja: `grep 'asyncio.shield(self.disconnect' client.py`.

## Sunset log (patche wchłonięte przez upstream — NIE przenosić)

### [SUNSET 2026-06-02] PR #25011 — configurable MCP_INITIALIZE_TIMEOUT
- **Było**: cherry-pick PR #25011 — `MCP_INITIALIZE_TIMEOUT` env configurable (default 60s vs hardcoded 10s).
- **Wchłonięte w**: v0.9.6 (#25011 zmergowany). `MCP_INITIALIZE_TIMEOUT` w `env.py`, importowany w `mcp/client.py`. Changelog 0.9.6: „Configurable MCP connection timeout".
- **Akcja**: drop — nie przenosić przy rebase.

### [SUNSET 2026-06-02] allow_redirects dedup — SafeWebBaseLoader._fetch
- **Było**: usunięty duplikat `allow_redirects` kwarg w `session.get()`; `TypeError` łapane przez langchain `continue_on_failure=True` → wszystkie web search results ciche puste (UI „Searched N pages" + zero Sources).
- **Wchłonięte w**: v0.9.6 — upstream **przepisał** `_fetch` na async (`aiohttp`) z pojedynczym mergem `**(self.requests_kwargs | kwargs)`, więc duplikat kwarg zniknął strukturalnie. Dodatkowo dodano env `USER_AGENT` (anty-bot Cloudflare/Wikipedia) + ochronę SSRF (`_SSRFSafeResolver`/DNS rebinding). Fix #24683 (changelog: „Web search reliability"). **KOREKTA**: poprzedni opis tego patcha twierdził „upstream zamyka 5× bez realnego fixa" — to było prawdą do 0.9.5, ale 0.9.6 realnie naprawił przez async rewrite.
- **Akcja**: drop — wygrywa wersja upstream (lepsza niż nasza minimalna).

## Build & deploy quickref

```bash
# Po zmianach na angrale-patches:
git push origin angrale-patches            # → GHA docker.yaml → GHCR (amd64 digest, wariant main)
# Pobierz digest amd64 z GHA run / GHCR, zaktualizuj:
#   angrale-knowledge-base/vps/docker-compose.yml: image: ghcr.io/paulhare93/open-webui@sha256:<digest>
# Deploy: rsync vps/ → ubuntu-prod:/home/zajac/open-webui/ + docker compose up -d open-webui
```

## Rebase na nowszy upstream (procedura)

Zalecane: **reset + reapply** zamiast `git rebase` odtwarzającego commity (czyściej przy przepisanych plikach — np. `middleware.py`).

1. `git fetch upstream --tags`
2. Backup: `git branch angrale-patches-pre-<ver> angrale-patches`.
3. Nowy branch z tagu: `git checkout -b angrale-patches-<ver> v<ver>`.
4. Dla każdego z 3 patchy: sprawdź warunek sunset. Jeśli upstream naprawił — przenieś do „Sunset log" i NIE re-aplikuj.
5. Re-apply pozostałe patche jako świeże minimalne commity (kotwice w pliku, weryfikacja deps w nowym drzewie). Kolejność rosnącego ryzyka: toolIds → #24104 → #24106. Przenieś też fork-local commity dokumentacyjne: `ANGRALE_PATCHES.md` i `CLAUDE.md` (nie są patchami, ale żyją tylko na tym branchu; `CLAUDE.md` wymaga `git add -f`, bo upstreamowy `.gitignore` go ignoruje).
6. `py_compile` zmienionych plików; sprawdź okablowanie (def/call counts).
7. CI: upewnij się że workflow budujący GHCR (`docker.yaml`) triggeruje na `angrale-patches`.
8. Build → E2E verify: MCP tool dispatch (tool faktycznie się wykonuje, nie tylko parsuje) + web search scrape (Wikipedia query → Sources cited).
9. Po zielonym E2E: przepnij `angrale-patches` na `angrale-patches-<ver>`, `push --force-with-lease`, bump digestu w compose.
