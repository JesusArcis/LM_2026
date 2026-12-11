## ⚙️ Configuración temporal VS Code

Para evitar que VS Code autocomplete o cierre etiquetas automáticamente, añade estas opciones en tu configuración de usuario:

### 1. Cerrar el archivo de configuración
- Presiona `Ctrl + Shift + P` (o `F1`).
- Escribe **Preferences: Open User Settings (JSON)**.
- Se abrirá el archivo `settings.json`.

### 2. Copiar esta configuración antes del último "}" . Asegúrate de  una "," al final de la última línea que esté inicialmente escrita.
```jsonc

  ,
  "editor.suggestOnTriggerCharacters": true,
  "editor.quickSuggestions": false,
  "editor.inlineSuggest.enabled": false,
  "editor.acceptSuggestionOnEnter": "off",
  "editor.tabCompletion": "off",
  "editor.snippetSuggestions": "none",

  "editor.autoClosingBrackets": "never",
  "editor.autoClosingQuotes": "never",
  "editor.autoSurround": "never",

  "html.autoClosingTags": false,
  "html.suggest.html5": false,

  "emmet.triggerExpansionOnTab": false,
  "emmet.showExpandedAbbreviation": "never",

  "editor.formatOnType": false


