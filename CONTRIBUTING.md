# Como contribuir com o SeuConviteIA

Obrigado pelo interesse em contribuir! O SeuConviteIA é uma plataforma de convites digitais e sites de eventos em desenvolvimento.

> **Licenciamento:** o repositório ainda não possui uma licença open source na raiz. Até que o mantenedor escolha e publique uma licença, não presuma que o código pode ser redistribuído ou reutilizado livremente. Você pode abrir issues para discutir melhorias e consultar o mantenedor antes de enviar contribuições de código.

## Antes de começar

1. Consulte o [README](README.md) para conhecer o produto e sua arquitetura.
2. Pesquise issues e Pull Requests existentes para evitar trabalho duplicado.
3. Para mudanças grandes ou que afetem dados, autenticação, pagamentos ou UX, abra uma issue primeiro para alinhar o escopo.
4. Nunca publique credenciais, dados pessoais, tokens ou arquivos `.env*` com segredos.

## Ambiente de desenvolvimento

O projeto utiliza Node.js, pnpm, Next.js, TypeScript, Prisma e PostgreSQL. Consulte as instruções e variáveis de ambiente do README.

```bash
git clone https://github.com/JoaoAlbernaz1/seuconviteia.git
cd seuconviteia
pnpm install
pnpm dev
```

Algumas rotas e testes exigem um PostgreSQL de desenvolvimento e integrações configuradas; não utilize credenciais de produção.

## Como organizar uma contribuição

1. Crie uma branch com um nome descritivo, por exemplo `fix/rsvp-validation` ou `docs/setup-guide`.
2. Mantenha cada PR focado em uma única mudança coerente. Não divida alterações artificiais para aumentar contagens.
3. Adicione ou atualize testes e documentação conforme necessário.
4. Use mensagens de commit semânticas como `fix:`, `feat:`, `test:` e `docs:`.
5. Abra o Pull Request descrevendo problema, solução, forma de verificar e riscos.

## Verificações antes de enviar um PR

```bash
pnpm exec tsc --noEmit
pnpm lint
pnpm test
pnpm build
```

Para alterações em fluxos de usuário, avalie também `pnpm test:e2e` em um ambiente com as dependências necessárias.

Se alguma verificação não puder ser executada, informe o motivo no PR. Não marque testes como concluídos sem executá-los.

## Segurança e privacidade

- Valide entradas externas e autorização no servidor.
- Toda consulta de dados deve respeitar o isolamento de cada tenant.
- Não inclua dados pessoais reais em exemplos ou fixtures.
- Não abra issues públicas com vulnerabilidades exploráveis, tokens ou dados sensíveis; contate o mantenedor por um canal privado antes de divulgar detalhes.

## Revisão

O mantenedor pode solicitar alterações ou recusar propostas que não se alinhem ao roadmap. Ter um PR aberto não significa que ele será integrado. Priorizamos contribuições pequenas, úteis, verificáveis e bem documentadas.
