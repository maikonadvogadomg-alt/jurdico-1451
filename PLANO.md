# PLANO DO PROJETO: HTML/CSS/JS

> Gerado automaticamente pelo SK Code Editor em 30/11/2026, 18:23:06
> **335 arquivo(s)** | **~69.584 linhas de codigo**

---

## RESUMO EXECUTIVO

- **Tipo de aplicacao:** Site/Pagina Web (HTML/CSS/JS)
- **Frontend / Stack principal:** Python
- **Versao:** 1.0.0
- **Descricao:** SK Jurídico HTML para PC — leve, sem servidor, com o motor do SK Jurídico

**Para rodar o projeto:**
```bash
pip install -r requirements.txt && python main.py
```

---

## ESTRUTURA DE ARQUIVOS

```
HTML/CSS/JS/
├── .github/
│   └── workflows/
│       ├── apk.yml
│       └── programa-exe.yml
├── .sk/
│   └── hub.json
├── android/
│   ├── app/
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── assets/
│   │   │       │   └── __ponte.js
│   │   │       ├── java/
│   │   │       │   └── app/
│   │   │       │       └── minisk/
│   │   │       │           └── shell/
│   │   │       │               └── MainActivity.java
│   │   │       ├── res/
│   │   │       │   └── xml/
│   │   │       │       └── rede.xml
│   │   │       └── AndroidManifest.xml
│   │   └── build.gradle
│   ├── build.gradle
│   ├── gradle.properties
│   └── settings.gradle
├── app/
│   ├── css/
│   │   └── app.css
│   ├── ferramentas/
│   │   ├── ai-studio/
│   │   │   ├── ferramentas/
│   │   │   │   ├── navegador-sk/
│   │   │   │   │   ├── css/
│   │   │   │   │   │   └── estilo.css
│   │   │   │   │   ├── icones/
│   │   │   │   │   │   └── icone.svg
│   │   │   │   │   ├── js/
│   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   ├── 10-busca.js
│   │   │   │   │   │   ├── 20-traducao.js
│   │   │   │   │   │   ├── 30-leitura.js
│   │   │   │   │   │   ├── 40-pagina.js
│   │   │   │   │   │   ├── 50-guardar.js
│   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   ├── index.html
│   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   ├── manifest.json
│   │   │   │   │   └── sw.js
│   │   │   │   ├── banco-neon.html
│   │   │   │   ├── chat-rapido.html
│   │   │   │   ├── desmontador-backup.html
│   │   │   │   ├── dividir-juntar.html
│   │   │   │   ├── gerenciador-chaves.html
│   │   │   │   ├── imagem.html
│   │   │   │   ├── leitor-backup.html
│   │   │   │   └── markdown.html
│   │   │   ├── js/
│   │   │   │   └── pc-extras.js
│   │   │   ├── lib/
│   │   │   │   ├── jszip.min.js
│   │   │   │   └── segredos.js
│   │   │   └── index.html
│   │   ├── cacabug/
│   │   │   ├── css/
│   │   │   │   └── app.css
│   │   │   ├── ferramentas/
│   │   │   │   ├── ai-code-studio.js
│   │   │   │   ├── analisador-universal.js
│   │   │   │   ├── cirurgiao.js
│   │   │   │   ├── desembrulhar.js
│   │   │   │   ├── gerador-eas.js
│   │   │   │   ├── montar.py
│   │   │   │   ├── ordem.txt
│   │   │   │   ├── projeto-lab.js
│   │   │   │   ├── raiox.js
│   │   │   │   └── triagem.js
│   │   │   ├── js/
│   │   │   │   ├── lib/
│   │   │   │   │   ├── expo-core.js
│   │   │   │   │   ├── organizar-core.js
│   │   │   │   │   └── plano-core.js
│   │   │   │   ├── 00-core.js
│   │   │   │   ├── 20-zip.js
│   │   │   │   ├── 30-projeto.js
│   │   │   │   ├── 40-ferramentas.js
│   │   │   │   ├── 45-organizar.js
│   │   │   │   ├── 46-limpo.js
│   │   │   │   ├── 50-relatorios.js
│   │   │   │   ├── 60-comparar.js
│   │   │   │   ├── 70-ia.js
│   │   │   │   ├── 80-terminal.js
│   │   │   │   ├── 99-app.js
│   │   │   │   ├── janela-pc.js
│   │   │   │   └── tema.js
│   │   │   ├── lib/
│   │   │   │   ├── acorn.min.js
│   │   │   │   ├── diff-LICENSE.txt
│   │   │   │   ├── diff.min.js
│   │   │   │   ├── jszip-LICENSE.md
│   │   │   │   └── jszip.min.js
│   │   │   ├── index.html
│   │   │   ├── LEIA-ME.md
│   │   │   ├── manifest.json
│   │   │   ├── README.md
│   │   │   └── sw.js
│   │   ├── estudio-historias/
│   │   │   ├── css/
│   │   │   │   └── estilo.css
│   │   │   ├── icones/
│   │   │   │   └── icone.svg
│   │   │   ├── js/
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-ia.js
│   │   │   │   ├── 20-caso.js
│   │   │   │   ├── 30-roteiro.js
│   │   │   │   ├── 40-voz.js
│   │   │   │   ├── 42-som.js
│   │   │   │   ├── 44-voz-ia.js
│   │   │   │   ├── 46-musica.js
│   │   │   │   ├── 47-voz-clonada.js
│   │   │   │   ├── 50-imagens.js
│   │   │   │   ├── 52-imagens-ia.js
│   │   │   │   ├── 60-video.js
│   │   │   │   ├── 70-config.js
│   │   │   │   ├── 75-arrumar.js
│   │   │   │   └── 90-inicio.js
│   │   │   ├── kits/
│   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   ├── faxina-pc.bat
│   │   │   │   └── faxina-termux.sh
│   │   │   ├── index.html
│   │   │   ├── instalar-voz-clonada.bat
│   │   │   ├── LEIA-ME.md
│   │   │   ├── manifest.json
│   │   │   ├── sw.js
│   │   │   ├── voz-clonada.py
│   │   │   └── voz-francisco.py
│   │   ├── laboratorio-projetos/
│   │   │   ├── css/
│   │   │   │   ├── app.css
│   │   │   │   └── extra.css
│   │   │   ├── ferramentas/
│   │   │   │   ├── ai-code-studio.html
│   │   │   │   ├── arrumador.html
│   │   │   │   ├── colador.html
│   │   │   │   ├── dissecador.html
│   │   │   │   ├── dividir-juntar.html
│   │   │   │   ├── faxina.html
│   │   │   │   ├── iara-suite.html
│   │   │   │   ├── juntador.html
│   │   │   │   ├── mapeador.html
│   │   │   │   ├── meu-projeto.html
│   │   │   │   ├── montador.html
│   │   │   │   ├── numerador.html
│   │   │   │   ├── picotador.html
│   │   │   │   ├── preparador.html
│   │   │   │   ├── projeto-lab.html
│   │   │   │   └── replicador.html
│   │   │   ├── js/
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-banco.js
│   │   │   │   ├── 20-importar.js
│   │   │   │   ├── 30-analise.js
│   │   │   │   ├── 40-plano.js
│   │   │   │   ├── 50-comparar.js
│   │   │   │   ├── 60-ferramentas.js
│   │   │   │   ├── 70-ia.js
│   │   │   │   ├── 75-memoria.js
│   │   │   │   ├── 80-terminal.js
│   │   │   │   └── 99-app.js
│   │   │   ├── kits/
│   │   │   │   ├── juntar.py
│   │   │   │   ├── kit-replit.cjs
│   │   │   │   ├── organizar.py
│   │   │   │   └── servir.py
│   │   │   ├── lib/
│   │   │   │   ├── acorn.min.js
│   │   │   │   └── jszip.min.js
│   │   │   ├── index.html
│   │   │   └── LEIA-ME.txt
│   │   ├── meu-chat/
│   │   │   ├── css/
│   │   │   │   └── app.css
│   │   │   ├── docs/
│   │   │   │   ├── cacabug.md
│   │   │   │   ├── laboratorio.md
│   │   │   │   ├── meuchat.md
│   │   │   │   ├── minisk.md
│   │   │   │   └── sk-juridico-html.md
│   │   │   ├── ferramentas/
│   │   │   │   ├── navegador-sk/
│   │   │   │   │   ├── css/
│   │   │   │   │   │   └── estilo.css
│   │   │   │   │   ├── icones/
│   │   │   │   │   │   └── icone.svg
│   │   │   │   │   ├── js/
│   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   ├── 10-busca.js
│   │   │   │   │   │   ├── 20-traducao.js
│   │   │   │   │   │   ├── 30-leitura.js
│   │   │   │   │   │   ├── 40-pagina.js
│   │   │   │   │   │   ├── 50-guardar.js
│   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   ├── index.html
│   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   ├── manifest.json
│   │   │   │   │   └── sw.js
│   │   │   │   ├── analisador-v2.html
│   │   │   │   ├── analisador.html
│   │   │   │   ├── banco-neon.html
│   │   │   │   ├── caca-sql.html
│   │   │   │   ├── cofre-config.html
│   │   │   │   ├── colecionador-codigo.html
│   │   │   │   ├── comandos-termux.html
│   │   │   │   ├── conversor-imagem.html
│   │   │   │   ├── desmontador-backup.html
│   │   │   │   ├── detector-api.html
│   │   │   │   ├── divisor-html.html
│   │   │   │   ├── gerenciador-chaves.html
│   │   │   │   ├── juntador.html
│   │   │   │   ├── leitor-universal.html
│   │   │   │   ├── monica-guia.html
│   │   │   │   ├── monica-passo.html
│   │   │   │   ├── montador-modulos.html
│   │   │   │   └── procurar-substituir.html
│   │   │   ├── js/
│   │   │   │   ├── lib/
│   │   │   │   │   ├── cofre-arquivo.js
│   │   │   │   │   ├── ferramentas-lista.js
│   │   │   │   │   ├── guia-maikon.js
│   │   │   │   │   ├── guia-versoes.js
│   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   ├── nuvem-neon.js
│   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   ├── reconhecer.js
│   │   │   │   │   └── segredos.js
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-banco.js
│   │   │   │   ├── 11-online.js
│   │   │   │   ├── 12-nuvem.js
│   │   │   │   ├── 13-aovivo.js
│   │   │   │   ├── 14-entrada.js
│   │   │   │   ├── 16-ver-nuvem.js
│   │   │   │   ├── 20-provedores.js
│   │   │   │   ├── 30-memoria.js
│   │   │   │   ├── 33-contextos.js
│   │   │   │   ├── 34-guia.js
│   │   │   │   ├── 35-jeito.js
│   │   │   │   ├── 36-gasto.js
│   │   │   │   ├── 37-arquivos.js
│   │   │   │   ├── 38-codigos.js
│   │   │   │   ├── 39-qr.js
│   │   │   │   ├── 40-voz.js
│   │   │   │   ├── 41-pronto.js
│   │   │   │   ├── 42-testar.js
│   │   │   │   ├── 43-links.js
│   │   │   │   ├── 44-docs.js
│   │   │   │   ├── 45-mesa.js
│   │   │   │   ├── 50-internet.js
│   │   │   │   ├── 60-previa.js
│   │   │   │   ├── 70-texto.js
│   │   │   │   ├── 80-chat.js
│   │   │   │   ├── 85-config.js
│   │   │   │   ├── 87-cofre.js
│   │   │   │   ├── 90-backup.js
│   │   │   │   ├── 91-restaurar.js
│   │   │   │   ├── 95-ponte-lab.js
│   │   │   │   ├── 99-app.js
│   │   │   │   ├── janela-pc.js
│   │   │   │   └── nuvem-embutida.js
│   │   │   ├── index.html
│   │   │   ├── LEIA-ME.txt
│   │   │   ├── manifest.json
│   │   │   ├── README.md
│   │   │   ├── sw.js
│   │   │   └── voz-francisco.py
│   │   ├── navegador-sk/
│   │   │   ├── css/
│   │   │   │   └── estilo.css
│   │   │   ├── icones/
│   │   │   │   └── icone.svg
│   │   │   ├── js/
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-busca.js
│   │   │   │   ├── 20-traducao.js
│   │   │   │   ├── 30-leitura.js
│   │   │   │   ├── 40-pagina.js
│   │   │   │   ├── 50-guardar.js
│   │   │   │   └── 90-inicio.js
│   │   │   ├── index.html
│   │   │   ├── LEIA-ME.md
│   │   │   ├── manifest.json
│   │   │   └── sw.js
│   │   ├── banco-neon.html
│   │   ├── calculadora-sentenca.html
│   │   ├── colador.html
│   │   ├── colecionador.html
│   │   ├── comparador.html
│   │   ├── comunicacoes.html
│   │   ├── conversor-indices.html
│   │   ├── datajud.html
│   │   ├── desmontador-backup.html
│   │   ├── desmontador-codigo.html
│   │   ├── extrator-regras.html
│   │   ├── extrator.html
│   │   ├── gerenciador-chaves.html
│   │   ├── juntador.html
│   │   ├── laboratorio.html
│   │   ├── limpador.html
│   │   ├── montador-simples.html
│   │   ├── montador.html
│   │   ├── organizador-codigos.html
│   │   ├── organizador.html
│   │   ├── perito.html
│   │   ├── raio-x-zip.html
│   │   ├── testar-ia.html
│   │   ├── transcrever.html
│   │   ├── verificador-citacoes.html
│   │   └── versao-netlify.html
│   ├── icons/
│   │   ├── icon.svg
│   │   └── maskable.svg
│   ├── js/
│   │   ├── lib/
│   │   │   ├── conta-neon.js
│   │   │   ├── nuvem-neon.js
│   │   │   ├── playground-replit.js
│   │   │   ├── reconhecer.js
│   │   │   └── segredos.js
│   │   ├── 00-core.js
│   │   ├── 10-ia.js
│   │   ├── 12-online.js
│   │   ├── 12-voz.js
│   │   ├── 13-nuvem.js
│   │   ├── 14-entrada.js
│   │   ├── 15-importar.js
│   │   ├── 16-internet.js
│   │   ├── 17-banco.js
│   │   ├── 18-texto.js
│   │   ├── 20-processar.js
│   │   ├── 21-motor.js
│   │   ├── 22-drive.js
│   │   ├── 25-regras.js
│   │   ├── 30-editor.js
│   │   ├── 35-docx.js
│   │   ├── 40-conversa.js
│   │   ├── 50-documentos.js
│   │   ├── 55-biblioteca.js
│   │   ├── 56-restaurar.js
│   │   ├── 60-codigos.js
│   │   ├── 70-ferramentas.js
│   │   ├── 80-config.js
│   │   ├── 99-app.js
│   │   ├── conta-neon-embutida.js
│   │   ├── janela-pc.js
│   │   ├── nuvem-embutida.js
│   │   └── tema.js
│   ├── kits/
│   │   └── voz-francisco.py
│   ├── lib/
│   │   ├── jszip-LICENSE.md
│   │   └── jszip.min.js
│   ├── netlify/
│   │   └── functions/
│   │       └── datajud.js
│   ├── ollama/
│   │   ├── arrumar-tudo-pc.bat
│   │   ├── arrumar-tudo-termux.sh
│   │   ├── consertar-ollama-pc.bat
│   │   ├── consertar-ollama-termux.sh
│   │   ├── faxina-pc.bat
│   │   └── faxina-termux.sh
│   ├── index.html
│   ├── LEIA-ME.md
│   ├── manifest.json
│   ├── netlify.toml
│   ├── README.md
│   ├── service-worker.js
│   └── sw.js
├── electron/
│   ├── faxina.cjs
│   ├── instalar.nsh
│   ├── main.cjs
│   ├── navegador.html
│   ├── ponte.cjs
│   ├── preload-nav.cjs
│   ├── preload.cjs
│   ├── saude.cjs
│   ├── terminal.cjs
│   └── voz.cjs
├── icons/
│   ├── icon.svg
│   └── maskable.svg
├── .gitignore
├── apk.config.json
├── index.html
├── LEIA-ME.md
├── manifest.json
├── package.json
└── service-worker.js
```

---

## STACK TECNOLOGICO DETECTADO

- **Frontend:** Python
- **Todos os pacotes (4):** ws, msedge-tts, electron, electron-builder

---

## SCRIPTS DISPONIVEIS (package.json)

```bash
npm run programa      # electron .
npm run exe           # electron-builder --win nsis portable --x64 --publish never
```

---

## VARIAVEIS DE AMBIENTE NECESSARIAS

Crie um arquivo `.env` na raiz com estas variaveis:

```env
PORT=seu_valor_aqui
BASE_PATH=seu_valor_aqui
GITHUB_STEP_SUMMARY=seu_valor_aqui
DATAJUD_KEY=seu_valor_aqui
```

---

## ARQUIVOS PRINCIPAIS

- `app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html` — Arquivo principal
- `app/ferramentas/ai-studio/index.html` — Arquivo principal
- `app/ferramentas/cacabug/index.html` — Arquivo principal
- `app/ferramentas/estudio-historias/index.html` — Arquivo principal
- `app/ferramentas/laboratorio-projetos/index.html` — Arquivo principal
- `app/ferramentas/meu-chat/ferramentas/navegador-sk/index.html` — Arquivo principal
- `app/ferramentas/meu-chat/index.html` — Arquivo principal
- `app/ferramentas/navegador-sk/index.html` — Arquivo principal
- `app/index.html` — Arquivo principal
- `index.html` — Pagina HTML principal

---

## GUIA COMPLETO — O QUE CADA PARTE DO PROJETO FAZ

> Esta secao explica, em linguagem simples, o que e para que serve cada pasta e cada arquivo.

### 📁 Raiz do Projeto (pasta principal)
> Arquivos de configuracao e pontos de entrada ficam aqui.

**`.gitignore`** _(3 linhas)_
Lista de arquivos/pastas que o Git deve IGNORAR (nao versionar). Ex: node_modules, .env

**`LEIA-ME.md`** _(12 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`apk.config.json`** _(11 linhas)_
Arquivo de dados ou configuracao no formato JSON (chave: valor).

**`index.html`** _(81 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`manifest.json`** _(101 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`package.json`** _(54 linhas)_
Registro de dependencias e scripts do projeto. Aqui ficam os comandos (npm run dev, npm start) e os pacotes instalados.

**`service-worker.js`** _(378 linhas)_
Arquivo de SERVICO/API — funcoes para comunicar com o servidor ou API externa.

---

### 📁 `.sk/`
> Pasta '.sk' — agrupamento de arquivos relacionados.

**`hub.json`** _(556 linhas)_
Arquivo de dados ou configuracao no formato JSON (chave: valor).

---

### 📁 `android/`
> Pasta 'android' — agrupamento de arquivos relacionados.

**`build.gradle`** _(4 linhas)_
Arquivo GRADLE — parte do projeto.

**`gradle.properties`** _(4 linhas)_
Arquivo PROPERTIES — parte do projeto.

**`settings.gradle`** _(10 linhas)_
Arquivo GRADLE — parte do projeto.

---

### 📁 `app/`
> Pasta 'app' — agrupamento de arquivos relacionados.

**`LEIA-ME.md`** _(30 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`README.md`** _(105 linhas)_
Documentacao principal do projeto. Explica o que o projeto faz e como rodar.

**`index.html`** _(101 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`manifest.json`** _(95 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`netlify.toml`** _(5 linhas)_
Arquivo TOML — parte do projeto.

**`service-worker.js`** _(362 linhas)_
Arquivo de SERVICO/API — funcoes para comunicar com o servidor ou API externa.

**`sw.js`** _(16 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `electron/`
> Pasta 'electron' — agrupamento de arquivos relacionados.

**`faxina.cjs`** _(153 linhas)_
Arquivo CJS — parte do projeto.

**`instalar.nsh`** _(8 linhas)_
Arquivo NSH — parte do projeto.

**`main.cjs`** _(329 linhas)_
Arquivo CJS — parte do projeto.

**`navegador.html`** _(69 linhas)_
Arquivo HTML — parte do projeto.

**`ponte.cjs`** _(81 linhas)_
Arquivo CJS — parte do projeto.

**`preload-nav.cjs`** _(4 linhas)_
Arquivo CJS — parte do projeto.

**`preload.cjs`** _(6 linhas)_
Arquivo CJS — parte do projeto.

**`saude.cjs`** _(159 linhas)_
Arquivo CJS — parte do projeto.

**`terminal.cjs`** _(98 linhas)_
Arquivo CJS — parte do projeto.

**`voz.cjs`** _(85 linhas)_
Arquivo CJS — parte do projeto.

---

### 📁 `icons/`
> Icones do projeto.

**`icon.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

**`maskable.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

---

### 📁 `.github/workflows/`
> Pasta 'workflows' — agrupamento de arquivos relacionados.

**`apk.yml`** _(83 linhas)_
Arquivo YML — parte do projeto.

**`programa-exe.yml`** _(45 linhas)_
Arquivo YML — parte do projeto.

---

### 📁 `android/app/`
> Pasta 'app' — agrupamento de arquivos relacionados.

**`build.gradle`** _(47 linhas)_
Arquivo GRADLE — parte do projeto.

---

### 📁 `app/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`app.css`** _(155 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/`
> Pasta 'ferramentas' — agrupamento de arquivos relacionados.

**`banco-neon.html`** _(578 linhas)_
Arquivo HTML — parte do projeto.

**`calculadora-sentenca.html`** _(1408 linhas)_
Arquivo HTML — parte do projeto.

**`colador.html`** _(797 linhas)_
Arquivo HTML — parte do projeto.

**`colecionador.html`** _(1672 linhas)_
Arquivo HTML — parte do projeto.

**`comparador.html`** _(389 linhas)_
Arquivo HTML — parte do projeto.

**`comunicacoes.html`** _(362 linhas)_
Arquivo HTML — parte do projeto.

**`conversor-indices.html`** _(293 linhas)_
Arquivo HTML — parte do projeto.

**`datajud.html`** _(165 linhas)_
Arquivo HTML — parte do projeto.

**`desmontador-backup.html`** _(634 linhas)_
Arquivo HTML — parte do projeto.

**`desmontador-codigo.html`** _(356 linhas)_
Arquivo HTML — parte do projeto.

**`extrator-regras.html`** _(205 linhas)_
Arquivo HTML — parte do projeto.

**`extrator.html`** _(265 linhas)_
Arquivo HTML — parte do projeto.

**`gerenciador-chaves.html`** _(198 linhas)_
Arquivo HTML — parte do projeto.

**`juntador.html`** _(437 linhas)_
Arquivo HTML — parte do projeto.

**`laboratorio.html`** _(823 linhas)_
Arquivo HTML — parte do projeto.

**`limpador.html`** _(778 linhas)_
Arquivo HTML — parte do projeto.

**`montador-simples.html`** _(385 linhas)_
Arquivo HTML — parte do projeto.

**`montador.html`** _(1011 linhas)_
Arquivo HTML — parte do projeto.

**`organizador-codigos.html`** _(255 linhas)_
Arquivo HTML — parte do projeto.

**`organizador.html`** _(558 linhas)_
Arquivo HTML — parte do projeto.

**`perito.html`** _(1142 linhas)_
Arquivo HTML — parte do projeto.

**`raio-x-zip.html`** _(201 linhas)_
Arquivo HTML — parte do projeto.

**`testar-ia.html`** _(118 linhas)_
Arquivo HTML — parte do projeto.

**`transcrever.html`** _(195 linhas)_
Arquivo HTML — parte do projeto.

**`verificador-citacoes.html`** _(256 linhas)_
Arquivo HTML — parte do projeto.

**`versao-netlify.html`** _(54 linhas)_
Arquivo HTML — parte do projeto.

---

### 📁 `app/icons/`
> Icones do projeto.

**`icon.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

**`maskable.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

---

### 📁 `app/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-core.js`** _(126 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`10-ia.js`** _(250 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`12-online.js`** _(123 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`12-voz.js`** _(167 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`13-nuvem.js`** _(393 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`14-entrada.js`** _(143 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`15-importar.js`** _(60 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`16-internet.js`** _(51 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`17-banco.js`** _(127 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`18-texto.js`** _(77 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-processar.js`** _(139 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`21-motor.js`** _(67 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`22-drive.js`** _(87 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`25-regras.js`** _(126 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-editor.js`** _(133 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`35-docx.js`** _(196 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-conversa.js`** _(128 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-documentos.js`** _(81 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`55-biblioteca.js`** _(87 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`56-restaurar.js`** _(55 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`60-codigos.js`** _(135 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`70-ferramentas.js`** _(150 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`80-config.js`** _(315 linhas)_
Arquivo de CONSTANTES/CONFIGURACAO — valores fixos usados em varios lugares do projeto.

**`99-app.js`** _(31 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`conta-neon-embutida.js`** _(16 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`janela-pc.js`** _(20 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`nuvem-embutida.js`** _(11 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`tema.js`** _(44 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/kits/`
> Pasta 'kits' — agrupamento de arquivos relacionados.

**`voz-francisco.py`** _(134 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

---

### 📁 `app/lib/`
> Funcoes auxiliares reutilizaveis em varios lugares do projeto.

**`jszip-LICENSE.md`** _(652 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`jszip.min.js`** _(13 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ollama/`
> Pasta 'ollama' — agrupamento de arquivos relacionados.

**`arrumar-tudo-pc.bat`** _(212 linhas)_
Arquivo BAT — parte do projeto.

**`arrumar-tudo-termux.sh`** _(207 linhas)_
Arquivo SH — parte do projeto.

**`consertar-ollama-pc.bat`** _(37 linhas)_
Arquivo BAT — parte do projeto.

**`consertar-ollama-termux.sh`** _(31 linhas)_
Arquivo SH — parte do projeto.

**`faxina-pc.bat`** _(55 linhas)_
Arquivo BAT — parte do projeto.

**`faxina-termux.sh`** _(52 linhas)_
Arquivo SH — parte do projeto.

---

### 📁 `app/ferramentas/ai-studio/`
> Pasta 'ai-studio' — agrupamento de arquivos relacionados.

**`index.html`** _(1925 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

---

### 📁 `app/ferramentas/cacabug/`
> Pasta 'cacabug' — agrupamento de arquivos relacionados.

**`LEIA-ME.md`** _(95 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`README.md`** _(66 linhas)_
Documentacao principal do projeto. Explica o que o projeto faz e como rodar.

**`index.html`** _(85 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`manifest.json`** _(26 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`sw.js`** _(24 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/estudio-historias/`
> Pasta 'estudio-historias' — agrupamento de arquivos relacionados.

**`LEIA-ME.md`** _(45 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`index.html`** _(222 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`instalar-voz-clonada.bat`** _(19 linhas)_
Arquivo BAT — parte do projeto.

**`manifest.json`** _(2 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`sw.js`** _(10 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`voz-clonada.py`** _(140 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

**`voz-francisco.py`** _(134 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

---

### 📁 `app/ferramentas/laboratorio-projetos/`
> Pasta 'laboratorio-projetos' — agrupamento de arquivos relacionados.

**`LEIA-ME.txt`** _(20 linhas)_
Arquivo TXT — parte do projeto.

**`index.html`** _(86 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

---

### 📁 `app/ferramentas/meu-chat/`
> Pasta 'meu-chat' — agrupamento de arquivos relacionados.

**`LEIA-ME.txt`** _(53 linhas)_
Arquivo TXT — parte do projeto.

**`README.md`** _(119 linhas)_
Documentacao principal do projeto. Explica o que o projeto faz e como rodar.

**`index.html`** _(162 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`manifest.json`** _(16 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`sw.js`** _(18 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`voz-francisco.py`** _(134 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

---

### 📁 `app/ferramentas/navegador-sk/`
> Pasta 'navegador-sk' — agrupamento de arquivos relacionados.

**`LEIA-ME.md`** _(28 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`index.html`** _(70 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`manifest.json`** _(2 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`sw.js`** _(9 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/js/lib/`
> Funcoes auxiliares reutilizaveis em varios lugares do projeto.

**`conta-neon.js`** _(246 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`nuvem-neon.js`** _(75 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`playground-replit.js`** _(198 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`reconhecer.js`** _(126 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`segredos.js`** _(47 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/netlify/functions/`
> Pasta 'functions' — agrupamento de arquivos relacionados.

**`datajud.js`** _(14 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `android/app/src/main/`
> Pasta 'main' — agrupamento de arquivos relacionados.

**`AndroidManifest.xml`** _(91 linhas)_
Arquivo XML — parte do projeto.

---

### 📁 `app/ferramentas/ai-studio/ferramentas/`
> Pasta 'ferramentas' — agrupamento de arquivos relacionados.

**`banco-neon.html`** _(555 linhas)_
Arquivo HTML — parte do projeto.

**`chat-rapido.html`** _(1104 linhas)_
Arquivo HTML — parte do projeto.

**`desmontador-backup.html`** _(634 linhas)_
Arquivo HTML — parte do projeto.

**`dividir-juntar.html`** _(1 linha)_
Arquivo HTML — parte do projeto.

**`gerenciador-chaves.html`** _(198 linhas)_
Arquivo HTML — parte do projeto.

**`imagem.html`** _(1 linha)_
Arquivo HTML — parte do projeto.

**`leitor-backup.html`** _(1262 linhas)_
Arquivo HTML — parte do projeto.

**`markdown.html`** _(778 linhas)_
Arquivo HTML — parte do projeto.

---

### 📁 `app/ferramentas/ai-studio/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`pc-extras.js`** _(313 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/ai-studio/lib/`
> Funcoes auxiliares reutilizaveis em varios lugares do projeto.

**`jszip.min.js`** _(14 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`segredos.js`** _(47 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/cacabug/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`app.css`** _(138 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/cacabug/ferramentas/`
> Pasta 'ferramentas' — agrupamento de arquivos relacionados.

**`ai-code-studio.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`analisador-universal.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`cirurgiao.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`desembrulhar.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`gerador-eas.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`montar.py`** _(81 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

**`ordem.txt`** _(9 linhas)_
Arquivo TXT — parte do projeto.

**`projeto-lab.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`raiox.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`triagem.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/cacabug/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-core.js`** _(151 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-zip.js`** _(120 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-projeto.js`** _(215 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-ferramentas.js`** _(136 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`45-organizar.js`** _(54 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`46-limpo.js`** _(92 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-relatorios.js`** _(50 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`60-comparar.js`** _(244 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`70-ia.js`** _(80 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`80-terminal.js`** _(471 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`99-app.js`** _(206 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`janela-pc.js`** _(20 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`tema.js`** _(44 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/cacabug/lib/`
> Funcoes auxiliares reutilizaveis em varios lugares do projeto.

**`acorn.min.js`** _(11 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`diff-LICENSE.txt`** _(30 linhas)_
Arquivo TXT — parte do projeto.

**`diff.min.js`** _(1 linha)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`jszip-LICENSE.md`** _(652 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`jszip.min.js`** _(13 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/estudio-historias/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`estilo.css`** _(70 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/estudio-historias/icones/`
> Pasta 'icones' — agrupamento de arquivos relacionados.

**`icone.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

---

### 📁 `app/ferramentas/estudio-historias/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-base.js`** _(95 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`10-ia.js`** _(73 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-caso.js`** _(181 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-roteiro.js`** _(57 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-voz.js`** _(386 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`42-som.js`** _(146 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`44-voz-ia.js`** _(203 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`46-musica.js`** _(96 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`47-voz-clonada.js`** _(102 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-imagens.js`** _(104 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`52-imagens-ia.js`** _(64 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`60-video.js`** _(255 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`70-config.js`** _(92 linhas)_
Arquivo de CONSTANTES/CONFIGURACAO — valores fixos usados em varios lugares do projeto.

**`75-arrumar.js`** _(45 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`90-inicio.js`** _(37 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/estudio-historias/kits/`
> Pasta 'kits' — agrupamento de arquivos relacionados.

**`arrumar-tudo-pc.bat`** _(212 linhas)_
Arquivo BAT — parte do projeto.

**`arrumar-tudo-termux.sh`** _(207 linhas)_
Arquivo SH — parte do projeto.

**`faxina-pc.bat`** _(55 linhas)_
Arquivo BAT — parte do projeto.

**`faxina-termux.sh`** _(52 linhas)_
Arquivo SH — parte do projeto.

---

### 📁 `app/ferramentas/laboratorio-projetos/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`app.css`** _(49 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

**`extra.css`** _(47 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/laboratorio-projetos/ferramentas/`
> Pasta 'ferramentas' — agrupamento de arquivos relacionados.

**`ai-code-studio.html`** _(1721 linhas)_
Arquivo HTML — parte do projeto.

**`arrumador.html`** _(404 linhas)_
Arquivo HTML — parte do projeto.

**`colador.html`** _(776 linhas)_
Arquivo HTML — parte do projeto.

**`dissecador.html`** _(293 linhas)_
Arquivo HTML — parte do projeto.

**`dividir-juntar.html`** _(199 linhas)_
Arquivo HTML — parte do projeto.

**`faxina.html`** _(470 linhas)_
Arquivo HTML — parte do projeto.

**`iara-suite.html`** _(1536 linhas)_
Arquivo HTML — parte do projeto.

**`juntador.html`** _(437 linhas)_
Arquivo HTML — parte do projeto.

**`mapeador.html`** _(398 linhas)_
Arquivo HTML — parte do projeto.

**`meu-projeto.html`** _(249 linhas)_
Arquivo HTML — parte do projeto.

**`montador.html`** _(952 linhas)_
Arquivo HTML — parte do projeto.

**`numerador.html`** _(241 linhas)_
Arquivo HTML — parte do projeto.

**`picotador.html`** _(458 linhas)_
Arquivo HTML — parte do projeto.

**`preparador.html`** _(833 linhas)_
Arquivo HTML — parte do projeto.

**`projeto-lab.html`** _(2006 linhas)_
Arquivo HTML — parte do projeto.

**`replicador.html`** _(805 linhas)_
Arquivo HTML — parte do projeto.

---

### 📁 `app/ferramentas/laboratorio-projetos/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-base.js`** _(28 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`10-banco.js`** _(25 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-importar.js`** _(65 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-analise.js`** _(178 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-plano.js`** _(93 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-comparar.js`** _(119 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`60-ferramentas.js`** _(125 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`70-ia.js`** _(63 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`75-memoria.js`** _(56 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`80-terminal.js`** _(221 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`99-app.js`** _(70 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/laboratorio-projetos/kits/`
> Pasta 'kits' — agrupamento de arquivos relacionados.

**`juntar.py`** _(67 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

**`kit-replit.cjs`** _(168 linhas)_
Arquivo CJS — parte do projeto.

**`organizar.py`** _(466 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

**`servir.py`** _(119 linhas)_
Arquivo Python — codigo de logica ou script de automacao.

---

### 📁 `app/ferramentas/laboratorio-projetos/lib/`
> Funcoes auxiliares reutilizaveis em varios lugares do projeto.

**`acorn.min.js`** _(11 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`jszip.min.js`** _(14 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/meu-chat/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`app.css`** _(200 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/meu-chat/docs/`
> Pasta 'docs' — agrupamento de arquivos relacionados.

**`cacabug.md`** _(65 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`laboratorio.md`** _(84 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`meuchat.md`** _(94 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`minisk.md`** _(106 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`sk-juridico-html.md`** _(95 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

---

### 📁 `app/ferramentas/meu-chat/ferramentas/`
> Pasta 'ferramentas' — agrupamento de arquivos relacionados.

**`analisador-v2.html`** _(1480 linhas)_
Arquivo HTML — parte do projeto.

**`analisador.html`** _(1019 linhas)_
Arquivo HTML — parte do projeto.

**`banco-neon.html`** _(555 linhas)_
Arquivo HTML — parte do projeto.

**`caca-sql.html`** _(335 linhas)_
Arquivo HTML — parte do projeto.

**`cofre-config.html`** _(634 linhas)_
Arquivo HTML — parte do projeto.

**`colecionador-codigo.html`** _(586 linhas)_
Arquivo HTML — parte do projeto.

**`comandos-termux.html`** _(305 linhas)_
Arquivo HTML — parte do projeto.

**`conversor-imagem.html`** _(474 linhas)_
Arquivo HTML — parte do projeto.

**`desmontador-backup.html`** _(634 linhas)_
Arquivo HTML — parte do projeto.

**`detector-api.html`** _(657 linhas)_
Arquivo HTML — parte do projeto.

**`divisor-html.html`** _(716 linhas)_
Arquivo HTML — parte do projeto.

**`gerenciador-chaves.html`** _(198 linhas)_
Arquivo HTML — parte do projeto.

**`juntador.html`** _(455 linhas)_
Arquivo HTML — parte do projeto.

**`leitor-universal.html`** _(1262 linhas)_
Arquivo HTML — parte do projeto.

**`monica-guia.html`** _(343 linhas)_
Arquivo HTML — parte do projeto.

**`monica-passo.html`** _(691 linhas)_
Arquivo HTML — parte do projeto.

**`montador-modulos.html`** _(635 linhas)_
Arquivo HTML — parte do projeto.

**`procurar-substituir.html`** _(708 linhas)_
Arquivo HTML — parte do projeto.

---

### 📁 `app/ferramentas/meu-chat/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-base.js`** _(43 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`10-banco.js`** _(26 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`11-online.js`** _(156 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`12-nuvem.js`** _(440 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`13-aovivo.js`** _(50 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`14-entrada.js`** _(108 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`16-ver-nuvem.js`** _(76 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-provedores.js`** _(288 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-memoria.js`** _(77 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`33-contextos.js`** _(178 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`34-guia.js`** _(39 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`35-jeito.js`** _(56 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`36-gasto.js`** _(105 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`37-arquivos.js`** _(100 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`38-codigos.js`** _(71 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`39-qr.js`** _(69 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-voz.js`** _(227 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`41-pronto.js`** _(57 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`42-testar.js`** _(75 linhas)_
Arquivo de TESTES — verifica automaticamente se o codigo funciona corretamente.

**`43-links.js`** _(75 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`44-docs.js`** _(35 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`45-mesa.js`** _(123 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-internet.js`** _(58 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`60-previa.js`** _(88 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`70-texto.js`** _(48 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`80-chat.js`** _(330 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`85-config.js`** _(117 linhas)_
Arquivo de CONSTANTES/CONFIGURACAO — valores fixos usados em varios lugares do projeto.

**`87-cofre.js`** _(115 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`90-backup.js`** _(44 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`91-restaurar.js`** _(53 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`95-ponte-lab.js`** _(20 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`99-app.js`** _(13 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`janela-pc.js`** _(20 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`nuvem-embutida.js`** _(11 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/navegador-sk/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`estilo.css`** _(45 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/navegador-sk/icones/`
> Pasta 'icones' — agrupamento de arquivos relacionados.

**`icone.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

---

### 📁 `app/ferramentas/navegador-sk/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-base.js`** _(39 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`10-busca.js`** _(69 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-traducao.js`** _(47 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-leitura.js`** _(35 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-pagina.js`** _(120 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-guardar.js`** _(78 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`90-inicio.js`** _(22 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `android/app/src/main/assets/`
> Arquivos estaticos: imagens, icones, fontes, arquivos publicos.

**`__ponte.js`** _(158 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/ai-studio/ferramentas/navegador-sk/`
> Pasta 'navegador-sk' — agrupamento de arquivos relacionados.

**`LEIA-ME.md`** _(28 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`index.html`** _(70 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`manifest.json`** _(2 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`sw.js`** _(9 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/cacabug/js/lib/`
> Funcoes auxiliares reutilizaveis em varios lugares do projeto.

**`expo-core.js`** _(192 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`organizar-core.js`** _(347 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`plano-core.js`** _(171 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/meu-chat/ferramentas/navegador-sk/`
> Pasta 'navegador-sk' — agrupamento de arquivos relacionados.

**`LEIA-ME.md`** _(28 linhas)_
Arquivo de documentacao em Markdown (texto formatado com #titulos, **negrito**, listas).

**`index.html`** _(70 linhas)_
Pagina HTML raiz do projeto. E o ponto de entrada que o browser carrega primeiro.

**`manifest.json`** _(2 linhas)_
Manifesto do PWA — define nome, icone e configuracoes para instalar o app no celular.

**`sw.js`** _(9 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/meu-chat/js/lib/`
> Funcoes auxiliares reutilizaveis em varios lugares do projeto.

**`cofre-arquivo.js`** _(61 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`ferramentas-lista.js`** _(3 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`guia-maikon.js`** _(118 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`guia-versoes.js`** _(179 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`jszip.min.js`** _(14 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`nuvem-neon.js`** _(75 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`playground-replit.js`** _(198 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`reconhecer.js`** _(126 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`segredos.js`** _(47 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `android/app/src/main/res/xml/`
> Pasta 'xml' — agrupamento de arquivos relacionados.

**`rede.xml`** _(8 linhas)_
Arquivo XML — parte do projeto.

---

### 📁 `app/ferramentas/ai-studio/ferramentas/navegador-sk/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`estilo.css`** _(45 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/ai-studio/ferramentas/navegador-sk/icones/`
> Pasta 'icones' — agrupamento de arquivos relacionados.

**`icone.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

---

### 📁 `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-base.js`** _(39 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`10-busca.js`** _(69 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-traducao.js`** _(47 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-leitura.js`** _(35 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-pagina.js`** _(120 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-guardar.js`** _(78 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`90-inicio.js`** _(22 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `app/ferramentas/meu-chat/ferramentas/navegador-sk/css/`
> Arquivos de estilo visual — cores, fontes, layout.

**`estilo.css`** _(45 linhas)_
Arquivo de estilos visuais — cores, tamanhos, fontes, espacamentos da interface.

---

### 📁 `app/ferramentas/meu-chat/ferramentas/navegador-sk/icones/`
> Pasta 'icones' — agrupamento de arquivos relacionados.

**`icone.svg`** _(2 linhas)_
Imagem vetorial (icone ou ilustracao que nao perde qualidade ao ampliar).

---

### 📁 `app/ferramentas/meu-chat/ferramentas/navegador-sk/js/`
> Pasta 'js' — agrupamento de arquivos relacionados.

**`00-base.js`** _(39 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`10-busca.js`** _(69 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`20-traducao.js`** _(47 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`30-leitura.js`** _(35 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`40-pagina.js`** _(120 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`50-guardar.js`** _(78 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

**`90-inicio.js`** _(22 linhas)_
Arquivo TypeScript/JavaScript — logica, funcoes ou modulo do projeto.

---

### 📁 `android/app/src/main/java/app/minisk/shell/`
> Pasta 'shell' — agrupamento de arquivos relacionados.

**`MainActivity.java`** _(700 linhas)_
Arquivo JAVA — parte do projeto.

---

## CONTEXTO PARA IA (copie e cole para continuar o projeto)

> Use este bloco para explicar o projeto para qualquer IA ou desenvolvedor:

```
Projeto: HTML/CSS/JS
Tipo: Site/Pagina Web (HTML/CSS/JS)
Stack: Python
Arquivos: 335 | Linhas: ~69.584
Variaveis de ambiente necessarias: PORT, BASE_PATH, GITHUB_STEP_SUMMARY, DATAJUD_KEY

Estrutura principal:
  .github/workflows/apk.yml
  .github/workflows/programa-exe.yml
  .gitignore
  .sk/hub.json
  LEIA-ME.md
  android/app/build.gradle
  android/app/src/main/AndroidManifest.xml
  android/app/src/main/assets/__ponte.js
  android/app/src/main/java/app/minisk/shell/MainActivity.java
  android/app/src/main/res/xml/rede.xml
  android/build.gradle
  android/gradle.properties
  android/settings.gradle
  apk.config.json
  app/LEIA-ME.md
  app/README.md
  app/css/app.css
  app/ferramentas/ai-studio/ferramentas/banco-neon.html
  app/ferramentas/ai-studio/ferramentas/chat-rapido.html
  app/ferramentas/ai-studio/ferramentas/desmontador-backup.html
  app/ferramentas/ai-studio/ferramentas/dividir-juntar.html
  app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html
  app/ferramentas/ai-studio/ferramentas/imagem.html
  app/ferramentas/ai-studio/ferramentas/leitor-backup.html
  app/ferramentas/ai-studio/ferramentas/markdown.html
  app/ferramentas/ai-studio/ferramentas/navegador-sk/LEIA-ME.md
  app/ferramentas/ai-studio/ferramentas/navegador-sk/css/estilo.css
  app/ferramentas/ai-studio/ferramentas/navegador-sk/icones/icone.svg
  app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html
  app/ferramentas/ai-studio/ferramentas/navegador-sk/js/00-base.js
  app/ferramentas/ai-studio/ferramentas/navegador-sk/js/10-busca.js
  app/ferramentas/ai-studio/ferramentas/navegador-sk/js/20-traducao.js
  app/ferramentas/ai-studio/ferramentas/navegador-sk/js/30-leitura.js
  app/ferramentas/ai-studio/ferramentas/navegador-sk/js/40-pagina.js
  app/ferramentas/ai-studio/ferramentas/navegador-sk/js/50-guardar.js
  app/ferramentas/ai-studio/ferramentas/navegador-sk/js/90-inicio.js
  app/ferramentas/ai-studio/ferramentas/navegador-sk/manifest.json
  app/ferramentas/ai-studio/ferramentas/navegador-sk/sw.js
  app/ferramentas/ai-studio/index.html
  app/ferramentas/ai-studio/js/pc-extras.js
  app/ferramentas/ai-studio/lib/jszip.min.js
  app/ferramentas/ai-studio/lib/segredos.js
  app/ferramentas/banco-neon.html
  app/ferramentas/cacabug/LEIA-ME.md
  app/ferramentas/cacabug/README.md
  app/ferramentas/cacabug/css/app.css
  app/ferramentas/cacabug/ferramentas/ai-code-studio.js
  app/ferramentas/cacabug/ferramentas/analisador-universal.js
  app/ferramentas/cacabug/ferramentas/cirurgiao.js
  app/ferramentas/cacabug/ferramentas/desembrulhar.js
  app/ferramentas/cacabug/ferramentas/gerador-eas.js
  app/ferramentas/cacabug/ferramentas/montar.py
  app/ferramentas/cacabug/ferramentas/ordem.txt
  app/ferramentas/cacabug/ferramentas/projeto-lab.js
  app/ferramentas/cacabug/ferramentas/raiox.js
  app/ferramentas/cacabug/ferramentas/triagem.js
  app/ferramentas/cacabug/index.html
  app/ferramentas/cacabug/js/00-core.js
  app/ferramentas/cacabug/js/20-zip.js
  app/ferramentas/cacabug/js/30-projeto.js
  app/ferramentas/cacabug/js/40-ferramentas.js
  app/ferramentas/cacabug/js/45-organizar.js
  app/ferramentas/cacabug/js/46-limpo.js
  app/ferramentas/cacabug/js/50-relatorios.js
  app/ferramentas/cacabug/js/60-comparar.js
  app/ferramentas/cacabug/js/70-ia.js
  app/ferramentas/cacabug/js/80-terminal.js
  app/ferramentas/cacabug/js/99-app.js
  app/ferramentas/cacabug/js/janela-pc.js
  app/ferramentas/cacabug/js/lib/expo-core.js
  app/ferramentas/cacabug/js/lib/organizar-core.js
  app/ferramentas/cacabug/js/lib/plano-core.js
  app/ferramentas/cacabug/js/tema.js
  app/ferramentas/cacabug/lib/acorn.min.js
  app/ferramentas/cacabug/lib/diff-LICENSE.txt
  app/ferramentas/cacabug/lib/diff.min.js
  app/ferramentas/cacabug/lib/jszip-LICENSE.md
  app/ferramentas/cacabug/lib/jszip.min.js
  app/ferramentas/cacabug/manifest.json
  app/ferramentas/cacabug/sw.js
  app/ferramentas/calculadora-sentenca.html
  app/ferramentas/colador.html
  app/ferramentas/colecionador.html
  app/ferramentas/comparador.html
  app/ferramentas/comunicacoes.html
  app/ferramentas/conversor-indices.html
  app/ferramentas/datajud.html
  app/ferramentas/desmontador-backup.html
  app/ferramentas/desmontador-codigo.html
  app/ferramentas/estudio-historias/LEIA-ME.md
  app/ferramentas/estudio-historias/css/estilo.css
  app/ferramentas/estudio-historias/icones/icone.svg
  app/ferramentas/estudio-historias/index.html
  app/ferramentas/estudio-historias/instalar-voz-clonada.bat
  app/ferramentas/estudio-historias/js/00-base.js
  app/ferramentas/estudio-historias/js/10-ia.js
  app/ferramentas/estudio-historias/js/20-caso.js
  app/ferramentas/estudio-historias/js/30-roteiro.js
  app/ferramentas/estudio-historias/js/40-voz.js
  app/ferramentas/estudio-historias/js/42-som.js
  app/ferramentas/estudio-historias/js/44-voz-ia.js
  app/ferramentas/estudio-historias/js/46-musica.js
  app/ferramentas/estudio-historias/js/47-voz-clonada.js
  app/ferramentas/estudio-historias/js/50-imagens.js
  app/ferramentas/estudio-historias/js/52-imagens-ia.js
  app/ferramentas/estudio-historias/js/60-video.js
  app/ferramentas/estudio-historias/js/70-config.js
  app/ferramentas/estudio-historias/js/75-arrumar.js
  app/ferramentas/estudio-historias/js/90-inicio.js
  app/ferramentas/estudio-historias/kits/arrumar-tudo-pc.bat
  app/ferramentas/estudio-historias/kits/arrumar-tudo-termux.sh
  app/ferramentas/estudio-historias/kits/faxina-pc.bat
  app/ferramentas/estudio-historias/kits/faxina-termux.sh
  app/ferramentas/estudio-historias/manifest.json
  app/ferramentas/estudio-historias/sw.js
  app/ferramentas/estudio-historias/voz-clonada.py
  app/ferramentas/estudio-historias/voz-francisco.py
  app/ferramentas/extrator-regras.html
  app/ferramentas/extrator.html
  app/ferramentas/gerenciador-chaves.html
  app/ferramentas/juntador.html
  app/ferramentas/laboratorio-projetos/LEIA-ME.txt
  app/ferramentas/laboratorio-projetos/css/app.css
  app/ferramentas/laboratorio-projetos/css/extra.css
  app/ferramentas/laboratorio-projetos/ferramentas/ai-code-studio.html
  app/ferramentas/laboratorio-projetos/ferramentas/arrumador.html
  app/ferramentas/laboratorio-projetos/ferramentas/colador.html
  app/ferramentas/laboratorio-projetos/ferramentas/dissecador.html
  app/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html
  app/ferramentas/laboratorio-projetos/ferramentas/faxina.html
  app/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html
  app/ferramentas/laboratorio-projetos/ferramentas/juntador.html
  app/ferramentas/laboratorio-projetos/ferramentas/mapeador.html
  app/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html
  app/ferramentas/laboratorio-projetos/ferramentas/montador.html
  app/ferramentas/laboratorio-projetos/ferramentas/numerador.html
  app/ferramentas/laboratorio-projetos/ferramentas/picotador.html
  app/ferramentas/laboratorio-projetos/ferramentas/preparador.html
  app/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html
  app/ferramentas/laboratorio-projetos/ferramentas/replicador.html
  app/ferramentas/laboratorio-projetos/index.html
  app/ferramentas/laboratorio-projetos/js/00-base.js
  app/ferramentas/laboratorio-projetos/js/10-banco.js
  app/ferramentas/laboratorio-projetos/js/20-importar.js
  app/ferramentas/laboratorio-projetos/js/30-analise.js
  app/ferramentas/laboratorio-projetos/js/40-plano.js
  app/ferramentas/laboratorio-projetos/js/50-comparar.js
  app/ferramentas/laboratorio-projetos/js/60-ferramentas.js
  app/ferramentas/laboratorio-projetos/js/70-ia.js
  app/ferramentas/laboratorio-projetos/js/75-memoria.js
  app/ferramentas/laboratorio-projetos/js/80-terminal.js
  app/ferramentas/laboratorio-projetos/js/99-app.js
  app/ferramentas/laboratorio-projetos/kits/juntar.py
  app/ferramentas/laboratorio-projetos/kits/kit-replit.cjs
  app/ferramentas/laboratorio-projetos/kits/organizar.py
  app/ferramentas/laboratorio-projetos/kits/servir.py
  app/ferramentas/laboratorio-projetos/lib/acorn.min.js
  app/ferramentas/laboratorio-projetos/lib/jszip.min.js
  app/ferramentas/laboratorio.html
  app/ferramentas/limpador.html
  app/ferramentas/meu-chat/LEIA-ME.txt
  app/ferramentas/meu-chat/README.md
  app/ferramentas/meu-chat/css/app.css
  app/ferramentas/meu-chat/docs/cacabug.md
  app/ferramentas/meu-chat/docs/laboratorio.md
  app/ferramentas/meu-chat/docs/meuchat.md
  app/ferramentas/meu-chat/docs/minisk.md
  app/ferramentas/meu-chat/docs/sk-juridico-html.md
  app/ferramentas/meu-chat/ferramentas/analisador-v2.html
  app/ferramentas/meu-chat/ferramentas/analisador.html
  app/ferramentas/meu-chat/ferramentas/banco-neon.html
  app/ferramentas/meu-chat/ferramentas/caca-sql.html
  app/ferramentas/meu-chat/ferramentas/cofre-config.html
  app/ferramentas/meu-chat/ferramentas/colecionador-codigo.html
  app/ferramentas/meu-chat/ferramentas/comandos-termux.html
  app/ferramentas/meu-chat/ferramentas/conversor-imagem.html
  app/ferramentas/meu-chat/ferramentas/desmontador-backup.html
  app/ferramentas/meu-chat/ferramentas/detector-api.html
  app/ferramentas/meu-chat/ferramentas/divisor-html.html
  app/ferramentas/meu-chat/ferramentas/gerenciador-chaves.html
  app/ferramentas/meu-chat/ferramentas/juntador.html
  app/ferramentas/meu-chat/ferramentas/leitor-universal.html
  app/ferramentas/meu-chat/ferramentas/monica-guia.html
  app/ferramentas/meu-chat/ferramentas/monica-passo.html
  app/ferramentas/meu-chat/ferramentas/montador-modulos.html
  app/ferramentas/meu-chat/ferramentas/navegador-sk/LEIA-ME.md
  app/ferramentas/meu-chat/ferramentas/navegador-sk/css/estilo.css
  app/ferramentas/meu-chat/ferramentas/navegador-sk/icones/icone.svg
  app/ferramentas/meu-chat/ferramentas/navegador-sk/index.html
  app/ferramentas/meu-chat/ferramentas/navegador-sk/js/00-base.js
  app/ferramentas/meu-chat/ferramentas/navegador-sk/js/10-busca.js
  app/ferramentas/meu-chat/ferramentas/navegador-sk/js/20-traducao.js
  app/ferramentas/meu-chat/ferramentas/navegador-sk/js/30-leitura.js
  app/ferramentas/meu-chat/ferramentas/navegador-sk/js/40-pagina.js
  app/ferramentas/meu-chat/ferramentas/navegador-sk/js/50-guardar.js
  app/ferramentas/meu-chat/ferramentas/navegador-sk/js/90-inicio.js
  app/ferramentas/meu-chat/ferramentas/navegador-sk/manifest.json
  app/ferramentas/meu-chat/ferramentas/navegador-sk/sw.js
  app/ferramentas/meu-chat/ferramentas/procurar-substituir.html
  app/ferramentas/meu-chat/index.html
  app/ferramentas/meu-chat/js/00-base.js
  app/ferramentas/meu-chat/js/10-banco.js
  app/ferramentas/meu-chat/js/11-online.js
  app/ferramentas/meu-chat/js/12-nuvem.js
  app/ferramentas/meu-chat/js/13-aovivo.js
  app/ferramentas/meu-chat/js/14-entrada.js
  app/ferramentas/meu-chat/js/16-ver-nuvem.js
  app/ferramentas/meu-chat/js/20-provedores.js
  app/ferramentas/meu-chat/js/30-memoria.js
  app/ferramentas/meu-chat/js/33-contextos.js
  app/ferramentas/meu-chat/js/34-guia.js
  app/ferramentas/meu-chat/js/35-jeito.js
  app/ferramentas/meu-chat/js/36-gasto.js
  app/ferramentas/meu-chat/js/37-arquivos.js
  app/ferramentas/meu-chat/js/38-codigos.js
  app/ferramentas/meu-chat/js/39-qr.js
  app/ferramentas/meu-chat/js/40-voz.js
  app/ferramentas/meu-chat/js/41-pronto.js
  app/ferramentas/meu-chat/js/42-testar.js
  app/ferramentas/meu-chat/js/43-links.js
  app/ferramentas/meu-chat/js/44-docs.js
  app/ferramentas/meu-chat/js/45-mesa.js
  app/ferramentas/meu-chat/js/50-internet.js
  app/ferramentas/meu-chat/js/60-previa.js
  app/ferramentas/meu-chat/js/70-texto.js
  app/ferramentas/meu-chat/js/80-chat.js
  app/ferramentas/meu-chat/js/85-config.js
  app/ferramentas/meu-chat/js/87-cofre.js
  app/ferramentas/meu-chat/js/90-backup.js
  app/ferramentas/meu-chat/js/91-restaurar.js
  app/ferramentas/meu-chat/js/95-ponte-lab.js
  app/ferramentas/meu-chat/js/99-app.js
  app/ferramentas/meu-chat/js/janela-pc.js
  app/ferramentas/meu-chat/js/lib/cofre-arquivo.js
  app/ferramentas/meu-chat/js/lib/ferramentas-lista.js
  app/ferramentas/meu-chat/js/lib/guia-maikon.js
  app/ferramentas/meu-chat/js/lib/guia-versoes.js
  app/ferramentas/meu-chat/js/lib/jszip.min.js
  app/ferramentas/meu-chat/js/lib/nuvem-neon.js
  app/ferramentas/meu-chat/js/lib/playground-replit.js
  app/ferramentas/meu-chat/js/lib/reconhecer.js
  app/ferramentas/meu-chat/js/lib/segredos.js
  app/ferramentas/meu-chat/js/nuvem-embutida.js
  app/ferramentas/meu-chat/manifest.json
  app/ferramentas/meu-chat/sw.js
  app/ferramentas/meu-chat/voz-francisco.py
  app/ferramentas/montador-simples.html
  app/ferramentas/montador.html
  app/ferramentas/navegador-sk/LEIA-ME.md
  app/ferramentas/navegador-sk/css/estilo.css
  app/ferramentas/navegador-sk/icones/icone.svg
  app/ferramentas/navegador-sk/index.html
  app/ferramentas/navegador-sk/js/00-base.js
  app/ferramentas/navegador-sk/js/10-busca.js
  app/ferramentas/navegador-sk/js/20-traducao.js
  app/ferramentas/navegador-sk/js/30-leitura.js
  app/ferramentas/navegador-sk/js/40-pagina.js
  app/ferramentas/navegador-sk/js/50-guardar.js
  app/ferramentas/navegador-sk/js/90-inicio.js
  app/ferramentas/navegador-sk/manifest.json
  app/ferramentas/navegador-sk/sw.js
  app/ferramentas/organizador-codigos.html
  app/ferramentas/organizador.html
  app/ferramentas/perito.html
  app/ferramentas/raio-x-zip.html
  app/ferramentas/testar-ia.html
  app/ferramentas/transcrever.html
  app/ferramentas/verificador-citacoes.html
  app/ferramentas/versao-netlify.html
  app/icons/icon.svg
  app/icons/maskable.svg
  app/index.html
  app/js/00-core.js
  app/js/10-ia.js
  app/js/12-online.js
  app/js/12-voz.js
  app/js/13-nuvem.js
  app/js/14-entrada.js
  app/js/15-importar.js
  app/js/16-internet.js
  app/js/17-banco.js
  app/js/18-texto.js
  app/js/20-processar.js
  app/js/21-motor.js
  app/js/22-drive.js
  app/js/25-regras.js
  app/js/30-editor.js
  app/js/35-docx.js
  app/js/40-conversa.js
  app/js/50-documentos.js
  app/js/55-biblioteca.js
  app/js/56-restaurar.js
  app/js/60-codigos.js
  app/js/70-ferramentas.js
  app/js/80-config.js
  app/js/99-app.js
  app/js/conta-neon-embutida.js
  app/js/janela-pc.js
  app/js/lib/conta-neon.js
  app/js/lib/nuvem-neon.js
  app/js/lib/playground-replit.js
  app/js/lib/reconhecer.js
  app/js/lib/segredos.js
  app/js/nuvem-embutida.js
  app/js/tema.js
  app/kits/voz-francisco.py
  app/lib/jszip-LICENSE.md
  app/lib/jszip.min.js
  app/manifest.json
  app/netlify.toml
  app/netlify/functions/datajud.js
  app/ollama/arrumar-tudo-pc.bat
  app/ollama/arrumar-tudo-termux.sh
  app/ollama/consertar-ollama-pc.bat
  app/ollama/consertar-ollama-termux.sh
  app/ollama/faxina-pc.bat
  app/ollama/faxina-termux.sh
  app/service-worker.js
  app/sw.js
  electron/faxina.cjs
  electron/instalar.nsh
  electron/main.cjs
  electron/navegador.html
  electron/ponte.cjs
  electron/preload-nav.cjs
  electron/preload.cjs
  electron/saude.cjs
  electron/terminal.cjs
  electron/voz.cjs
  icons/icon.svg
  icons/maskable.svg
  index.html
  manifest.json
  package.json
  service-worker.js
```

---

*Plano gerado pelo SK Code Editor — 30/11/2026, 18:23:06*