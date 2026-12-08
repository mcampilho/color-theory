# Color Theory — guia e pósteres de teoria da cor

Pasta de documentos sobre teoria da cor, publicada em https://github.com/mcampilho/color-theory
(público, licença MIT, ramo `master`), com GitHub Pages a servir o ramo: a página das rodas
fica em https://mcampilho.github.io/color-theory/web/ (`?lang=pt` escolhe o idioma), por isso
`web/discs/` tem de ser regenerado e enviado quando os discos mudam. O `README.md` está em inglês e o `README.pt.md` em
português europeu: mudar os dois em conjunto. As imagens dos READMEs estão em `docs/images/`; os
PDFs atuais (`colour_theory_*.pdf`, `colour_wheels_*.pdf`) e `web/discs/` vão para o
repositório, para se poderem usar sem Python. Contém:

Antes de alterar um módulo, ler a sua secção em `docs/architecture.pt.md`.

- `i18n.py`: 15 línguas e fontes; os programas passam sempre o texto lógico (o árabe é tratado no `i18n`).
- `document.py`: póster de 10 páginas (script principal). `poster.py`: versão antiga, de referência.
- `wheel.py`: rodas para recortar, janela Tk e página web (`web/discs` vai para o repositório).
- `tilings.py`, `patterns.py`: pavimentações e mosaicos. `wallpapers.py`: wallpapers.
- `illusions.py`, `illusion_page.py`: documento e página das ilusões (`docs/illusions/`).
- `docs/reference/`: guia de referência; o `.docx` e o `.pdf` são exportações do `.md`.
- PDFs publicados em `output/`.

## Comandos

```bash
pip install reportlab pillow
python3 -m colortheory.illusion_page -o docs/illusions/colour_illusions.html
python3 -m colortheory.document                      # -> colour_theory_en.pdf (10 páginas)
python3 -m colortheory.document --lang pt            # -> colour_theory_pt.pdf
python3 -m colortheory.document --lang es -o es.pdf
python3 -m colortheory.document --pages 3 4          # só as páginas 3 e 4
python3 -m colortheory.illusions [--lang pt]         # -> colour_illusions_<lang>.pdf e .md
python3 -m colortheory.poster [saida.pdf]            # -> colour_theory.pdf
python3 -m colortheory.wheel [--lang pt]                    # -> colour_wheels_<lang>.pdf (A4, 6 páginas)
python3 -m colortheory.wheel --app [--lang pt]              # rodas numa janela (Tkinter)
python3 -m colortheory.wheel --web                          # -> web/discs/ para web/index.html
python3 -m colortheory.wheel --webview [--lang pt]          # a página web numa janela (pywebview)
python3 -m colortheory.wheel --app --theme dark             # --theme auto|light|dark (--app, --webview)
python3 -m colortheory.tilings [--lang pt]                        # -> tilings_<lang>.pdf (catálogo, 22 páginas)
python3 -m colortheory.tilings --list                             # pavimentações, colorações, esquemas
python3 -m colortheory.tilings hexagonal -c 7 --scheme rainbow -o hex.svg
python3 -m colortheory.tilings cairo --show                       # janela de pré-visualização
python3 -m colortheory.tilings cairo --vary scheme --cols 4 -o folha.png   # folha de variações
python3 -m colortheory.patterns [--lang pt]                       # -> patterns_<lang>.pdf (mosaicos decorados)
python3 -m colortheory.patterns tripods --show                    # qualquer opção do tilings.py serve
python3 -m colortheory.wallpapers ribbons --size 4k -o r.png      # wallpapers (pip install numpy scipy)
python3 -m colortheory.wallpapers --show [--lang pt]              # janela de pré-visualização
python3 -m colortheory.wallpapers --gallery --size iphone         # todos os estilos numa folha
```

Para ver uma página como imagem:
`inkscape --pages=3 --export-type=png --export-dpi=130 --export-filename=p3.png colour_theory_en.pdf`.

## Desenvolvimento

- `pyproject.toml` declara dependências (extras `wallpapers`, `rtl`, `app`, `dev`), o `ruff`
  (linha de 110, sem `I`, `UP031` ignorado porque as traduções usam `%d`/`%s`) e o `pytest`.
- Testes em `tests/`: paridade das traduções com o inglês (chaves, tamanhos de listas,
  marcadores `%`; o `page` das línguas CJK pode ter um `%d` a mais), cores RYB, `i18n` e testes
  de fumo (`subprocess`; saltam se faltar a fonte). Texto novo em `en` obriga a acrescentá-lo
  nas outras 14 línguas, senão `pytest` falha.
- CI em `.github/workflows/ci.yml`: `ruff check .` e `pytest` em Linux e Windows (Python 3.10 e 3.13).
- Ambiente local: `.venv` na pasta (ignorada pelo Git). Usar `.venv\Scripts\python.exe`
  (o `python3` do PATH é o do Scoop, sem as dependências do projeto).
- Estrutura: pacote `colortheory` em `src/` (`i18n`, `colour`, `document`, `poster`, `wheel`,
  `tilings`, `patterns`, `wallpapers`, `locales/`); comandos `colortheory-<programa>` ou
  `python3 -m colortheory.<programa>` (com `PYTHONPATH=src` numa cópia sem instalar). O `pytest` já
  encontra o pacote (`pythonpath = ["src"]`). A língua ativa é só uma: `i18n.current()` (`use_lang`).
  As cores (RYB, CMY, HSB, CIE) estão em `colour.py`, sem desenho.
- Os PDFs publicados (ligados no README) ficam em `output/`; os programas escrevem na pasta atual, por omissão. Os PDFs são reprodutíveis byte a byte (`invariant=1` no ReportLab, testado em `test_generate.py`): regenerar só altera o ficheiro se o desenho ou os textos mudarem.

## Regras

- Desenho 100% vetorial em ReportLab (página carta em paisagem, 792×612 pt). A página 1 usa a
  grelha 750×570 (`X()`/`Y()`); as outras páginas usam pontos com origem em baixo à esquerda.
- Texto novo vai para `STRINGS` (en, pt, es) e para `src/colortheory/locales/<programa>.py` nas outras 12
  línguas, nunca diretamente no código de desenho. Os nomes das cores CSS (`CSS_COLOURS`) são
  palavras-chave e não se traduzem.
- Cada página nova é uma função `build_page_N(c)` registada em `PAGES`.
- O script principal é `document.py`; o `poster.py` fica como referência.
- Depois de mudar o desenho, verificar as páginas visualmente nas várias línguas: as mais
  compridas (pl, ru, pt), o chinês/japonês/coreano e o árabe (direita para a esquerda).
