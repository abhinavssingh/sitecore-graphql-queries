# Mutation Queries

Unlike queries, which are used to read data, mutations are used to create, update, or delete data on the server. They follow a similar structure to queries but are prefixed with the mutation keyword.

---

## Requirements to execute mutation query

- [Enabling the GraphQL IDE](#enabling-the-graphql-ide)

---

## Enabling the GraphQL IDE

1. Ensure your user is in the `sitecore\Sitecore Client Users` role.
2. In XM Cloud Deploy, create or update the environment variable:
   - `Sitecore_GraphQL_ExposePlayground=true`
3. **Important:** Only enable the GraphQL IDE in nonproduction environments.
4. Redeploy your environment for the change to take effect.

---
