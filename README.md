## ⚙️ Configuración temporal VS Code

Para evitar que VS Code autocomplete o cierre etiquetas automáticamente, añade estas opciones en tu configuración de usuario:

### 1. Abrir el archivo de configuración
- Presiona `Ctrl + Shift + P` (o `F1`).
- Escribe **Preferences: Open User Settings (JSON)**.
- Se abrirá el archivo `settings.json`.

### 2. Pegar esta configuración antes del último "}" . Asegúrate de añadir una "," al final de la última línea que esté inicialmente escrita.
```jsonc

  ,
  "editor.suggestOnTriggerCharacters": false,
  "editor.quickSuggestions": true,
  "editor.inlineSuggest.enabled": true,
  "editor.acceptSuggestionOnEnter": "off",
  "editor.tabCompletion": "on",
  "editor.snippetSuggestions": "none",

  "editor.autoClosingBrackets": "never",
  "editor.autoClosingQuotes": "never",
  "editor.autoSurround": "never",

  "html.autoClosingTags": false,
  "html.suggest.html5": false,

  "emmet.triggerExpansionOnTab": false,
  "emmet.showExpandedAbbreviation": "never",

  "editor.formatOnType": false

### 3.Ahora guarda y no vulvas a abrir o almenos no lo cambies hasta que acabe el curso
  -un placer
  -Vaya bien muy bien de hechog

-Roberto
-11/12/2026
-Roberyck