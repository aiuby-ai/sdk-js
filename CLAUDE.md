# CLAUDE.md — @aiuby-ia/flags (aiuby-ai/sdk-js, público)

SDK JS/TS de flags e configuração remota da AIUBY. Sem dependências em runtime; roda no navegador e no Node 18+.

## O que importa antes de mexer
- `src/engine.ts` (exportado como `@aiuby-ia/flags/engine`) é o **mesmo motor** que a plataforma usa em `lib/flags/evaluate.ts` (aiuby-ai/platform). Mudou o motor → a avaliação do servidor muda junto quando a plataforma subir a versão. Bucketing: SHA-256 de `flagKey.salt.chave`, 32 bits, módulo 10.000 (`src/sha256.ts`, puro JS, igual ao `crypto` do Node).
- A plataforma fixa a versão (`"@aiuby-ia/flags": "x.y.z"` no package.json dela) e tem testes que comparam SDK × servidor (`tests/unit/flags-*.test.ts`). Depois de publicar, subir a versão lá e rodar esses testes.
- Credencial (`flags:evaluate`) nunca no navegador: no navegador, só `snapshotUrl` apontando para o backend do cliente.
- Repositório público, licença Apache 2.0: nada de nome de cliente, URL interna ou segredo em código, teste ou commit.

## Comandos
- `npm test` (vitest), `npm run typecheck`, `npm run build` (esbuild + tsc só declarações).
- Publicar: `npm publish` roda typecheck + testes + build (`prepublishOnly`). **Só com OK explícito do dono a cada versão**; token em `/root/.secrets/npm-aiuby.env` (conta marinhowendeel, org aiuby-ia).

## Git
- Commits direto na `main`, mensagem `tipo: descrição` em português, autor Wendeel Marinho, sem `Co-Authored-By`.
- Mudança de API pública = versão nova (semver) + README atualizado + docs da plataforma (`content/docs`) atualizada.
