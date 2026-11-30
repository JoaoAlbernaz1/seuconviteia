# Como contribuir com o SeuConviteIA

Obrigado pelo interesse em contribuir! Este projeto desenvolve uma plataforma de convites digitais e sites de eventos. Contribuições de documentação, acessibilidade, testes, correções de bugs e implementação de funcionalidades são bem-vindas para avaliação.

> **Licenciamento:** o repositório ainda não tem uma licença open source explícita na raiz. Código publicamente visível não implica permissão automática para reutilização ou redistribuição. Antes de reutilizar o código fora deste repositório, aguarde a definição de uma licença pelo mantenedor.

## Antes de começar

1. Leia o [README](README.md) para entender a arquitetura e os requisitos.
2. Confira as issues e os pull requests existentes para evitar trabalho duplicado.
3. Para mudanças grandes, abra primeiro uma issue descrevendo o problema, a solução proposta e o impacto.
4. Nunca publique tokens, credenciais, dados de clientes, arquivos `.env*` ou informações pessoais.

## Ambiente local

Requisitos: Node.js e pnpm compatíveis com o projeto; PostgreSQL para fluxos que exigem banco de dados.

```bash
git clone https://github.com/JoaoAlbernaz1/seuconviteia.git
cd seuconviteia
pnpm install
cp .env.example .env.local
pnpm dev
```

Configure as variáveis de `.env.local` com credenciais de desenvolvimento. Não use credenciais de produção nem faça commit desse arquivo.

O projeto usa Next.js, TypeScript, Prisma e PostgreSQL. Algumas funcionalidades externas, como pagamentos e armazenamento, exigem configuração adicional. Não presuma que integrações documentadas estejam habilitadas em produção.

## Fluxo de contribuição

1. Crie uma branch descritiva a partir da branch de destino atual: `feat/...`, `fix/...`, `test/...` ou `docs/...`.
2. Faça uma alteração coesa, com commits que descrevam mudanças reais.
3. Inclua testes quando alterar comportamento e atualize a documentação quando necessário.
4. Execute as verificações aplicáveis antes de abrir o PR:

```bash
pnpm exec tsc --noEmit
pnpm lint
pnpm test
pnpm build
```

Para mudanças em fluxos ponta a ponta, execute também `pnpm test:e2e` em um ambiente configurado. Caso algum comando falhe por serviços ou variáveis ausentes, explique isso no PR.

5. Abra um pull request com **problema**, **solução**, **como testar**, **capturas de tela** (se houver interface) e **riscos**.

## Critérios de revisão

- **Segurança:** proteger dados de convidados, verificar autenticação e autorização e preservar isolamento entre tenants.
- **Escopo:** evitar refatorações não relacionadas ao problema tratado.
- **Qualidade:** código legível, validação de entradas e testes proporcionais ao risco.
- **Acessibilidade:** navegação por teclado, estados de foco, contraste e suporte a movimento reduzido quando pertinente.
- **Compatibilidade:** considerar versões desktop e mobile, migrações de banco e APIs existentes.

Nenhuma contribuição será mesclada automaticamente. A aprovação depende de revisão do mantenedor, testes e adequação às prioridades atuais do MVP.

## Como reportar problemas

Ao abrir uma issue, inclua: comportamento observado, comportamento esperado, etapas para reproduzir, ambiente, logs sem informações sensíveis e, se possível, uma proposta de correção. Para vulnerabilidades, **não publique provas de exploração nem credenciais em issues públicas**; entre em contato privadamente com o mantenedor pelo canal divulgado no perfil do repositório.

## Idioma

Issues e pull requests podem ser escritos em português ou inglês. Prefira nomes de commits específicos e descritivos.

Obrigado por ajudar a tornar o projeto mais confiável, acessível e fácil de manter!
