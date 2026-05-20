### 🔐 Autenticação e Segurança
- **Proteção de Rotas:** Utilização de `auth-guard.tsx` para assegurar que apenas usuários validados acessem o ecossistema interno.
- **Interfaces Dedicadas:** Fluxos isolados e modulares para o formulário de Login (`LoginForm`) e registro de novas contas (`RegisterForm`).

### 📊 Dashboard e Visualização de Indicadores
- **Gráficos Avançados:** Exibição analítica de movimentações por meio de gráficos combinados (`ComposedChart`) e gráficos de rosca (`DonutChart`).
- **Sumários em Cards:** Componentes flexíveis de cartões (`Card`) para apresentar receitas, despesas e saldos consolidados.

### 💸 Extrato e Filtros Reativos
- **Sincronização via URL:** Barra de `Filtros` acoplada diretamente à URL da aplicação através de parâmetros de busca (`searchParams`), mantendo o estado permanente a recarregamentos.
- **Tabela Estruturada:** Listagem de transações com componentes dinâmicos de dados (`Table`).

### ➕ Cadastro e Modificação de Registros
- **Modal Multifuncional:** O `ModalTransacao` gerencia de forma inteligente a criação e edição de transações, efetuando o mapeamento reativo de categorias (entradas ou saídas) de acordo com o tipo escolhido.
