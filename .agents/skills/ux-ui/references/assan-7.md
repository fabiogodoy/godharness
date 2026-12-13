# Assan 7.0.0

Biblioteca de referências para selecionar composições e componentes. Os caminhos abaixo começam depois de `assan_multipurpose_template_v7.0.0/`, a raiz interna do pacote.

## Acesso e estrutura

- Use o ZIP da versão 7.0.0 indicado pelo usuário ou documentado no projeto. Verifique a versão antes de aplicar este catálogo.
- Use `unzip -Z1` para listar entradas e `unzip -p` para ler um arquivo pelo caminho exato, incluindo a raiz. Para prévia visual, use uma cópia temporária e a saída HTML indicada a seguir. Consulte a fonte para achar partials, estilos e scripts responsáveis por cada bloco.
- Use o [guia de padrões](padroes-por-jornada.md) quando o pacote estiver indisponível.

| Família | Fonte | Prévia ou documentação |
| --- | --- | --- |
| Vite HTML e Tailwind 4 | `vite-html/code/src/` | Páginas em `vite-html/code/dist/`. `vite-html/docs.html` aponta à documentação do fornecedor. |
| Bootstrap 5 público | `bootstrap5/main/src/html/` | `bootstrap5/main/public/`. `bootstrap5/docs/index.html`, `bootstrap5/docs/structure.html` e `bootstrap5/docs/theming.html` explicam o pacote. |
| Bootstrap 5 admin | `bootstrap5/admin-dashboard/html/` | `bootstrap5/admin-dashboard/app/`. |
| Bootstrap 5 blog e marketplace | `bootstrap5/blog-magazine/src/html/`, `bootstrap5/nft-marketplace/src/html/` | `bootstrap5/blog-magazine/public/`, `bootstrap5/nft-marketplace/public/`. |
| Tailwind 4 público | `tailwindcss4/main-tailwindcss/src/html/` | `tailwindcss4/main-tailwindcss/public/`. |
| Tailwind 4 admin | `tailwindcss4/admin-dashboard-tailwindcss/src/html/` | `tailwindcss4/admin-dashboard-tailwindcss/dist/`. |
| Next.js 16 | `next.js16/app/` e `next.js16/components/` | Código React com Tailwind e algumas interações Bootstrap. Consulte `next.js16/package.json` antes de reutilizar um componente. |

## Onde buscar por tarefa

| Tarefa | Arquivos de referência | O que aproveitar |
| --- | --- | --- |
| SaaS | `vite-html/code/src/index-saas.html`, `vite-html/code/src/html-partials/hero/hero-saas.html`, `bootstrap5/main/src/html/index-landing-saas-webapp.html` | O Vite inicia pela promessa e mostra o produto no primeiro bloco. Depois vem prova, benefícios, preço e perguntas. O Bootstrap oferece uma composição em duas colunas com captura e formulário. |
| Academia | `vite-html/code/src/index-gym.html`, `vite-html/code/src/html-partials/hero/hero-gym.html` | Hero com foto em fundo escurecido e CTA, seguido de blocos de planos, aulas e equipe. Personalize a mídia e use os horários e endereços reais quando a jornada exigir. |
| Serviços, portfólio e evento | `vite-html/code/src/index-business-corporate.html`, `vite-html/code/src/index-event-landing.html`, `vite-html/code/src/portfolio-single.html`, `bootstrap5/main/src/html/portfolio-case-study.html` | Estrutura por serviço, navegação para cases e agenda orientada a participação. |
| Seções de landing | `vite-html/code/src/component-bento-grids.html`, `vite-html/code/src/component-feature-image.html`, `vite-html/code/src/component-section-titles.html`, `bootstrap5/main/src/html/component-testimonials.html` | Grades com um bloco dominante, alternância de mídia e texto, títulos coerentes e prova próxima da decisão. |
| Informações locais ou educação | `tailwindcss4/main-tailwindcss/src/html/index-healthcare.html`, `tailwindcss4/main-tailwindcss/src/html/index-online-school.html`, `tailwindcss4/main-tailwindcss/src/html/index-accountant.html` | Horários e agendamento junto da proposta, cursos ou serviços organizados por destino e CTA útil no contexto. |
| Painel e indicadores | `vite-html/code/src/index-admin-dashboard.html`, `bootstrap5/admin-dashboard/html/index-analytics.html`, `bootstrap5/admin-dashboard/html/index-project-management.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/index-crm.html` | Shell com lista de destinos, período junto dos indicadores, cartões concisos e gráficos com hierarquia. O dashboard Vite é uma amostra única. Para telas operacionais mais completas, use os pacotes admin. |
| Inbox e calendário | `bootstrap5/admin-dashboard/html/app-inbox.html`, `bootstrap5/admin-dashboard/html/app-inbox-detail.html`, `bootstrap5/admin-dashboard/html/app-calendar.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/app-inbox.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/app-chat.html` | Separação entre navegação, lista e detalhe. Compare a organização de mensagens e ações contextuais com as necessidades do produto. |
| Listas e tabelas | `bootstrap5/admin-dashboard/html/datatables.html`, `bootstrap5/admin-dashboard/html/projects-list.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/tables.html` | Filtros, ordenação, paginação, status e densidade. A tabela Bootstrap concentra muitas colunas e exige seleção de prioridades para telas estreitas. |
| Conta, acesso e onboarding | `bootstrap5/admin-dashboard/html/page-auth-signin.html`, `bootstrap5/admin-dashboard/html/ui-form-stepper.html`, `bootstrap5/admin-dashboard/html/ui-form-validation.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/account-permissions.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/account-security.html` | Agrupamento de entrada, avanço por etapas e separação de configurações. Valide labels, mensagens e foco na implementação real. |
| Conteúdo editorial | `bootstrap5/blog-magazine/src/html/index.html`, `bootstrap5/blog-magazine/src/html/post-details.html`, `bootstrap5/blog-magazine/src/html/topics.html`, `vite-html/code/src/blog-list.html` | Destaque editorial, assuntos, estrutura de artigo e versões de listagem. |
| Catálogo, detalhe e compra | `vite-html/code/src/index-shop-category.html`, `vite-html/code/src/index-shop-single.html`, `vite-html/code/src/index-shop-cart.html`, `vite-html/code/src/index-shop-checkout.html`, `vite-html/code/src/index-shop-order-placed.html`, `bootstrap5/nft-marketplace/src/html/nft-details.html` | Transição entre descoberta, detalhe e confirmação. Observe o resumo do pedido e a relação entre mídia, metadados e ação. |
| Componentes React | `next.js16/components/hero/HeroDefault.tsx`, `next.js16/components/ui/FeatureIconUI.tsx`, `next.js16/components/ui/buttons/Button.tsx`, `next.js16/components/ui/Modal.tsx`, `next.js16/components/ui/Offcanvas.tsx`, `next.js16/components/forms/form-layouts/FormContact.tsx` | Composição, variantes e interface entre componentes. Formulários de demo precisam ser ligados ao fluxo real. |
| Navegação e estados | `bootstrap5/main/src/html/header-offcanvas.html`, `bootstrap5/main/src/html/demo-rtl.html`, `bootstrap5/main/src/html/page-misc-success-message.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/ui-component-toast.html`, `tailwindcss4/admin-dashboard-tailwindcss/src/html/ui-component-offcanvas.html` | Cabeçalho recolhível, direção do layout, mensagens de retorno e painéis laterais. Complete os estados de dados e permissões no contexto do produto. |

## O que a adaptação precisa resolver

- **Tokens e densidade.** O Vite usa variáveis semânticas e temas por demo em `vite-html/code/src/css/theme.css`. Compare com `bootstrap5/main/src/scss/custom/variables/_variables.scss`, `bootstrap5/admin-dashboard/scss/custom/variables/_variables.scss`, `tailwindcss4/main-tailwindcss/src/css/style.css`, `tailwindcss4/admin-dashboard-tailwindcss/src/css/style.css` e `next.js16/app/globals.css`. As famílias têm tipografia, acentos, espaçamento e densidade próprios. Aplique os papéis visuais aos tokens do projeto.
- **Dependências.** Os pacotes usam combinações diferentes de Bootstrap, Tailwind, plugins de tabela, gráficos, calendário e animação. Um layout pode depender de partials, fontes, ícones e JS carregados à parte. Reaproveite apenas o componente e suas dependências necessárias se optar pela integração do código. Em projeto com stack diferente, use a composição da demo com o componente anfitrião.
- **Demonstrações.** Métricas, depoimentos, marcas e preços têm conteúdo de exemplo. Contadores animados podem trazer múltiplos dígitos no DOM e alguns ícones dependem de fontes externas. Forneça nome acessível e valores legíveis, e confirme o comportamento em rede limitada. Mantenha formulários, checkout e permissões ligados aos mecanismos do produto.
- **Licença e assets.** O usuário informou ter licença para múltiplos projetos, inclusive áreas privadas. Para incluir mídias de terceiros, confirme a origem e os termos aplicáveis quando houver dúvida. Mantenha o ZIP original como fonte local e leve para o projeto somente o material necessário.
- **Revisão do pacote.** O inventário abrange as famílias e seus arquivos HTML e React, documentação, temas, partials e manifestos. A inspeção em navegador usou uma amostra de 18 páginas estáticas, seis também em largura de celular. A família Next.js foi inspecionada no código. Faça a verificação funcional e de acessibilidade no produto de destino.
