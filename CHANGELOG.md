# Changelog — TileForge

Todas as mudanças relevantes deste projeto são registradas aqui, em pt-BR.
O formato segue a ideia do [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o versionamento semântico. Sem datas inventadas: o README não registra a
data de lançamento da versão atual.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar pelo teclado: contorno de 3 px na cor de destaque
  do projeto (`:focus-visible` em botões, links e campos), para deixar claro
  qual controle está focado.

## [1.0.0]

Versão atual publicada (número `1.0.0` no formato JSON exportado pelo app).
Recursos conforme descrito no `README.md`:

- Editor de mapas em tiles para pixel art em arquivo único (`index.html`),
  HTML + CSS + JS puro, zero dependências e pt-BR, com a Lia de mascote.
- 19 tiles desenhados proceduralmente em pixel art nas cores da Lia/Elarien,
  incluindo água animada no editor.
- 2 camadas (chão e objetos) com alternância e visibilidade independentes.
- Ferramentas de pincel, borracha, balde (fill) e conta-gotas, com atalhos
  de teclado.
- Colisão automática para água e objetos sólidos, modo manual tile a tile e
  overlay visual.
- Presets de Elarien: Vila do Pôr do Sol, Campos de Elarien e Floresta.
- Tamanho ajustável de 10×10 a 40×30 tiles de 32 px, com zoom de 75% a 200%.
- Exportar JSON (grade, camadas e colisão, com metadados) e PNG do mapa
  inteiro; importar JSON de volta.
- Desfazer/refazer (`Ctrl+Z` / `Ctrl+Y`) e autosave no navegador
  (`localStorage`).
