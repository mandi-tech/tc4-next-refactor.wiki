O ecossistema de fluxo de dados é estruturado em três níveis de responsabilidade:

- **Operações Assíncronas (GraphQL):** Consultas estruturadas (Queries de listagem e mutations de escrita) processadas pelo **Apollo Client** mapeadas em diretórios limpos (`graphql/mutations` e `graphql/queries`).
- **Estado de Interface Síncrono:** Contextos React nativos (`sidebar-context.tsx`) para gerenciar seções colapsáveis sem causar re-renderizações desnecessárias na árvore principal.
- **Estado Persistente na URL:** Os inputs de busca utilizam os utilitários de rota do Next.js, tornando as buscas compartilháveis por links.