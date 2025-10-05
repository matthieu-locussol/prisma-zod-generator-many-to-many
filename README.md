# Bug reproduction

At the root of this repository, run the following commands:

1. Run `pnpm install`
2. Run `pnpm generate`
3. Inspect the `generated/prisma/schemas/models/User.schema.ts` file -> **it should contain an error**
4. Comment the `naming { ... }` block in the `zod-generator.config.json` file
5. Run `pnpm generate`
6. Inspect the `generated/prisma/schemas/models/User.schema.ts` file -> **it should not contain an error anymore**
