# TruckPag BackOffice — V33 (Correção Sync Planilha & Régua Estrita)

## Correções desta versão (V33)
1. **Sincronização com Google Sheets (`js/core.js`):**
   - Timeout aumentado de 10s para **25s** (evita cair em Offline durante cold start do Apps Script).
   - Adicionado `redirect: 'follow'` nas chamadas `GET` e `POST` (obrigatório para o redirecionamento `302` do Google Apps Script).
   - Removido `cache: "no-store"` que podia disparar erro de CORS preflight no navegador.
2. **Régua de Classificação Estrita (`js/ui.js` e `js/core.js`):**
   - `getDisplaySolicitation()` agora utiliza diretamente `normalizeSolicitacaoV32()`, impedindo que nomes antigos (`Chamado T.I`, `Logistica`, `E-mail em supressão`, `Liberação de tela`, `Integração API`) voltem a aparecer na Fila, Registros, Drawer ou Visão.
   - `Erro de integração` em **Pedágio** permite escolher entre **MoveMais** e **T.I** sem sobrescrever.
   - **Título do E-mail (Obrigatório)** e **Observação obrigatória** aplicados na criação e edição.
   - Fluxo de **Manutenção DAF**: pergunta se o produto é DAF; se SIM, pergunta se é Estabelecimento; se SIM, exige Casa DAF e Município.
3. **Isenção (Financeiro):** excluída do cálculo de média geral de SLA operacional para não distorcer o tempo real.
