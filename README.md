# 🗺️ TileForge — Editor de mapas em tiles para pixel art

![HTML](https://img.shields.io/badge/HTML-5-orange) ![CSS](https://img.shields.io/badge/CSS-3-blue) ![JS](https://img.shields.io/badge/JS-puro-yellow) ![zero dependências](https://img.shields.io/badge/dependências-zero-brightgreen) ![pt-BR](https://img.shields.io/badge/idioma-pt--BR-green)

Monte mapas em tiles para jogos pixel art — no clima de Elarien, direto no navegador. Pinte o chão, espalhe árvores, casas e lanternas, marque a colisão e exporte o mapa em JSON ou PNG.

![Demonstração](assets/demo.gif)

## ✨ O que ele faz

- **19 tiles desenhados proceduralmente** em pixel art, nas cores da Lia/Elarien — grama, grama florida, terra, areia, água (animada), pedra, ponte e tábua no chão; árvore, arbusto, flor, flor branca, cerca, lanterna, tronco, parede, telhado, rocha e cogumelo nos objetos
- **2 camadas** — chão e objetos, com alternância e visibilidade independentes
- **Ferramentas** — pincel, borracha, balde (fill) e conta-gotas, com atalhos de teclado
- **Colisão** — água e objetos sólidos já bloqueiam sozinhos ao pintar; modo manual para ligar/desligar o bloqueio tile a tile, com overlay visual
- **Presets de Elarien** — Vila do Pôr do Sol (praça, casas, jardim e lago), Campos de Elarien (rio, ponte e flores) e Floresta (clareira no meio da mata)
- **Tamanho ajustável** — de 10×10 a 40×30 tiles de 32px, com zoom de 75% a 200%
- **Exportar** — JSON (grade + camadas + colisão, com metadados) e PNG do mapa inteiro; importar JSON de volta
- **Undo/redo** (`Ctrl+Z` / `Ctrl+Y`) e **autosave** no navegador
- **Lia de mascote** — o sprite 16×16 dela no cabeçalho

## 🚀 Como usar

1. Abra o site (ou o `index.html` direto no navegador — não precisa de servidor)
2. Escolha um tile na paleta e pinte no mapa — a camada muda junto com o tile
3. Use o balde para preencher áreas e o conta-gotas para copiar um tile do mapa
4. Ligue "Mostrar colisão" para ver o que bloqueia passagem
5. Exporte em JSON (para usar no seu jogo) ou em PNG (para mostrar o mapa)

![Editor](assets/print-editor.png)
![Preset Floresta](assets/print-preset.png)

## 🛠️ Como funciona

- **Arquivo único** (`index.html`), HTML + CSS + JS puro, **zero dependências**
- Cada tile é desenhado por código num canvas 32×32 e pré-renderizado — nada de imagens externas
- O JSON exportado tem o formato próprio do TileForge: `{app, version, name, width, height, tileSize, ground, objects, collision}`
- O autosave guarda o mapa em `localStorage` e restaura ao reabrir a página
- Nada é enviado para servidor nenhum — tudo acontece no seu navegador

## ⚠️ Limites honestos

- O formato JSON é próprio do TileForge — não é Tiled (.tmx) nem Godot; para usar em outro motor, converta as grades
- Não há camada de eventos, NPCs ou gatilhos — só chão, objetos e colisão
- Não há copiar/colar de seleção — para repetir um trecho, pinte de novo ou edite o JSON
- O mapa vive no navegador (localStorage): limpar os dados do site apaga o autosave — exporte o JSON para guardar
- A água anima no editor, mas o PNG exportado é uma imagem estática

## 💜 Feito com

TileForge é parte da família Forge — feito para o fluxo de pixel art do Lia Adventure, junto com o [PixelForge](https://allyxzs.github.io/pixelforge/) (editor de pixel art), o [PaletteForge](https://allyxzs.github.io/paletteforge/) (extrator de paletas), o [PianoMagic](https://allyxzs.github.io/pianomagic/) e o [BeatForge](https://allyxzs.github.io/beatforge/).

Feito com ♥ — seus mapas nunca saem do seu navegador.
