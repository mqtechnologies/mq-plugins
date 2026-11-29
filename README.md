# MQ Creator · plugins oficiais

Site público (GitHub Pages) com os plugins oficiais do MQ Creator: MQ Paint, MQ 3D Blocks, MQ Forms e Task Generator.

- `index.json` — catálogo que o MQ Creator lê em «Plugins…» (id, versão, ficheiro, tamanho, sha256).
- `plugins/<Pasta>-<versão>.zip` — cada versão; `plugins/<Pasta>.zip` — a mais recente.

O MQ Creator só instala um pacote se o sha256 bater com o do catálogo. Gerado por `tools/plugins_site.py`
no repositório do MQ Creator (não editar à mão).

## MQ STEM OS

- `updates/stemos/` — atualizações do MQ STEM OS, no mesmo formato e com as mesmas assinaturas que as do MQ Creator
  (`pending.json` → «Assinar testes» → `test.json`; «Publicar estável» com a edição `stemos` → `stable.json`).
  Cada parte (`p/<sha512>.bin`) é um .zip cifrado (o núcleo do sistema ou uma app). Gerado por `tools/build-system.js`
  no repositório MQ-STEM-OS (não editar à mão).
- `os/index.json` — catálogo de apps extra do MQ STEM OS (mesmo formato que `index.json`, com «apps»).

© 2026 Musiquence Technologies.
