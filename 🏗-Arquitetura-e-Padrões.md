O projeto foi organizado com base em responsabilidades isoladas e no ecossistema nativo do Next.js App Router:

1. **Roteamento Baseado em Grupos (Routing Groups):** Divisão clara usando diretórios entre parênteses — `(auth)` para escopos de entrada e `(dashboard)` para a aplicação principal — evitando impactos cruzados em layouts.
2. **Separação UI vs. Features:** 
   - A pasta `components/ui` agrupa componentes visuais puros e primitivos (`Button`, `Card`, `Table`).
   - A pasta `components/features` centraliza componentes que dependem de estado de negócio ou chamadas de API (`modals`, `filtros`, `auth`).
3. **Desacoplamento de Dados com Custom Hooks:** Toda a lógica de comunicação GraphQL está encapsulada em ganchos reutilizáveis dentro da pasta `hooks/` (`use-transacoes.ts`, `use-dashboard.ts`), mantendo os componentes visuais focados estritamente em renderização.