# TruckPag BackOffice — V34 (Correção definitiva AbortError + Tema Natal)

## Correções desta versão (V34)
1. **Erro `AbortError: signal is aborted without reason` corrigido (`js/core.js`):**
   - Removido o `AbortController` que cancelava o `GET` no Google Apps Script.
   - Intervalo de sincronização automática ajustado de `8s` para `30s` para não empilhar requisições.
2. **Erro `toggleChristmasTheme is not defined` corrigido (`index.html` e `js/ui.js`):**
   - Script de inicialização do Tema Natal restaurado no `index.html` com neve, árvore interativa, pisca-pisca e persistência no `localStorage`.
   - Funções `toggleChristmasTheme`, `toggleTheme` e `triggerChristmasTreeMagic` expostas explicitamente em `window`.
3. **Favicon inline adicionado:** elimina o erro `favicon.ico 404` no Console.
4. **Todas as regras da V32/V33 preservadas:** régua de classificação estrita, Título do E-mail (Obrigatório), Observação obrigatória, fluxo Manutenção DAF, SLA especial de Isenção e Mensagem padronizada em todos os cards.
