# TruckPag BackOffice — Atualização V32 (Régua de Classificação, SLA Isenção & Design Projeção)

Esta versão (**V32**) foi construída sobre a base unificada **V31** (que já integra o Design System **UI/UX Pro Max** e todas as regras da **V30**), aplicando as novas regras operacionais e melhorias de experiência solicitadas.

## O que mudou na V32

### 1. Nova Régua de Classificação & Migração Automática
Todas as demandas existentes (em aberto e finalizadas) e novos cadastros seguem automaticamente a nova régua:
- **Pedágio:** Contestação (MoveMais), Erro de integração (MoveMais ou T.I), Exceção VPO (MoveMais), Correção/Liberação de tela (T.I), Rastreamento TAG (Control), E-mail/IP em supressão (T.I), Isenção (Financeiro), Cancelamento (MoveMais), Cobrança fora da TAG (MoveMais), Alterar status da TAG (T.I).
- **Manutenção:** Layout XML (T.I), Correção/Liberação de tela (T.I), E-mail/IP em supressão (T.I).
- **Abastecimento:** Rastreamento cartão (Cadastro), Correção/Liberação de tela (T.I), E-mail/IP em supressão (T.I), Erro de integração (T.I).

**Migrações aplicadas em `core.js` e `config.js`:**
- `E-mail em supressão` → **`E-mail/IP em supressão`**
- `Liberação de tela` / `Liberação/correção de tela` → **`Correção/Liberação de tela`**
- `Integração API` + `Erro de integração` → unificados em **`Erro de integração`** (com seletor de terceiro entre **MoveMais** e **T.I** quando Pedágio).
- `Logistica` / `Rastreamento de cartão` → **`Rastreamento cartão`** (Cadastro).
- `Chamado T.I` removido e remapeado inteligentemente pelo conteúdo/produto (ex.: XML → `Layout XML`, tela/acesso → `Correção/Liberação de tela`, supressão → `E-mail/IP em supressão`, demais → `Erro de integração`).
- Categorias excluídas (`Correção de nota`, `Outros`, etc.) remapeadas para o equivalente mais adequado.

### 2. Formulário: Título do E-mail, Observação Obrigatória & Fluxo Manutenção DAF
- O campo **Link do E-mail** foi substituído por **Título do E-mail (Obrigatório)** (`text`, não exige URL).
- O campo **Observação / Relato IP** agora é **obrigatório** tanto na criação quanto na edição.
- Para **Manutenção**, há a pergunta **Produto é DAF?**:
  - **Não:** Gestão de Manutenção (Casa DAF e Município não obrigatórios).
  - **Sim (Gestão de Manutenção DAF):** pergunta **É Estabelecimento?** → se **Sim**, exige **Casa DAF** e **Município**; se **Não**, não obrigatório.

### 3. Regra Especial de Isenção (Financeiro) no SLA
- Na **Isenção**, a data informada é a **Data de Emissão do Título**.
- O SLA real do Financeiro **não é distorcido** pelo tempo de espera até a emissão do título: em Registros e Visão (B.I.), a Isenção é sinalizada como *Agendado (Título)* e excluída da média geral de SLA operacional dos demais atendimentos.

### 4. Design System Unificado no Estilo da Tela "Projeção"
- Todas as abas (**Fila**, **Registros**, **Visão** e **Projeção**) agora compartilham o mesmo visual minimalista, bordas limpas e cabeçalhos com faixa superior sutil e badge de contagem.
- **Limpar filtro na Fila:** sempre retorna ao **mês vigente** dinâmico (corrigido o bug que fixava mês 11).
- **Cards em aberto:** a faixa de **Prazo Oficial** ou **Retorno Financeiro (Emissão do Título)** agora ocupa toda a largura do card (retângulo contínuo de ponta a ponta abaixo de *Aberto em* / *Em aberto*).
- **Drawer lateral limpo:** removidas informações duplicadas e reorganizada a hierarquia em blocos claros (Ações rápidas, Mensagem padronizada ao cliente, Dados principais, SLA e Acompanhamento).
- **Piloto de Mensagem Padronizada:** disponível para **todos os tipos de solicitação** (com botão de cópia rápida).
