# Código completo — Portfólio Ana Gabriela

Este documento acompanha o ZIP com o acabamento premium completo e o enquadramento mobile corrigido.

## Arquivos incluídos

- `portfolio-ana-gabriela/ASSETS.md`
- `portfolio-ana-gabriela/README.md`
- `portfolio-ana-gabriela/TODO.md`
- `portfolio-ana-gabriela/app.config.ts`
- `portfolio-ana-gabriela/eslint.config.js`
- `portfolio-ana-gabriela/index.html`
- `portfolio-ana-gabriela/package-lock.json`
- `portfolio-ana-gabriela/package.json`
- `portfolio-ana-gabriela/public/manus-routes.json`
- `portfolio-ana-gabriela/src/App.jsx`
- `portfolio-ana-gabriela/src/aesthetic-overrides.css`
- `portfolio-ana-gabriela/src/components/About.jsx`
- `portfolio-ana-gabriela/src/components/Contact.jsx`
- `portfolio-ana-gabriela/src/components/CurrentlyLearning.jsx`
- `portfolio-ana-gabriela/src/components/Experience.jsx`
- `portfolio-ana-gabriela/src/components/Footer.jsx`
- `portfolio-ana-gabriela/src/components/Header.jsx`
- `portfolio-ana-gabriela/src/components/Hero.jsx`
- `portfolio-ana-gabriela/src/components/ProjectCard.jsx`
- `portfolio-ana-gabriela/src/components/Projects.jsx`
- `portfolio-ana-gabriela/src/components/SkillCard.jsx`
- `portfolio-ana-gabriela/src/components/Skills.jsx`
- `portfolio-ana-gabriela/src/components/SocialLinks.jsx`
- `portfolio-ana-gabriela/src/components/SpotlightQuote.jsx`
- `portfolio-ana-gabriela/src/data/portfolio.js`
- `portfolio-ana-gabriela/src/index.css`
- `portfolio-ana-gabriela/src/main.jsx`
- `portfolio-ana-gabriela/src/pages/ContactPage.jsx`
- `portfolio-ana-gabriela/src/pages/Home.jsx`
- `portfolio-ana-gabriela/src/pages/ProjectsPage.jsx`
- `portfolio-ana-gabriela/src/test/portfolio.test.jsx`
- `portfolio-ana-gabriela/src/test/setup.js`
- `portfolio-ana-gabriela/vite.config.js`

## Conteúdo dos arquivos

## `portfolio-ana-gabriela/ASSETS.md`

```markdown
# Recursos visuais

Os títulos usam Space Grotesk e os textos usam Manrope. Os arquivos são mantidos em `src/assets/fonts` e as licenças SIL Open Font License acompanham as fontes.

Space Grotesk: https://fonts.floriankarsten.com/space-grotesk

Manrope: https://fontsource.org/fonts/manrope/about

Arquivos de fonte fornecidos pelo Google Fonts: https://fonts.google.com/specimen/Space+Grotesk e https://fonts.google.com/specimen/Manrope.

Os ícones são componentes vetoriais da biblioteca Lucide React. O favicon `ag.` é um recurso vetorial criado para este projeto.

A direção visual alternativa usa `src/aesthetic-overrides.css` para manter a base de componentes e aplicar a atmosfera dark + purple + glass + minimal + futuristic + elegant. As novas seções `CurrentlyLearning.jsx` e `SpotlightQuote.jsx` são componentes React reutilizáveis; não dependem de imagens externas.

O painel de apresentação utiliza uma arte abstrata azul/violeta como decoração de fundo. A foto de perfil enviada pela autora ocupa o primeiro plano; se o arquivo de foto não existir ou falhar, o placeholder reaparece.

A foto de perfil fornecida pela autora foi adicionada em `src/assets/profile.jpg` sem alterar os pixels do arquivo original.

Os canais de contato configurados pela autora são `agti.gabi@gmail.com`, WhatsApp `(17) 99220-6125` (`https://w.app/gabti`) e Instagram (`https://www.instagram.com/gaabyy023?fqnt=aGF3ZHFjeHZsNTl6`). GitHub e LinkedIn permanecem sem links até que sejam fornecidos.

```

## `portfolio-ana-gabriela/README.md`

```markdown
# Portfólio — Ana Gabriela Lança Adamis

Portfólio pessoal acadêmico de uma estudante de Análise e Desenvolvimento de Sistemas, desenvolvido com **React + Vite, JavaScript e CSS3**. O objetivo é aplicar os conceitos de componentes, JSX, props, arrays, eventos e estado em uma aplicação funcional, organizada e responsiva.

A interface utiliza fundo escuro, azul e violeta, tipografia local Space Grotesk e Manrope, animações discretas e cards com bordas suaves. Não existe backend. O formulário é demonstrativo e avisa explicitamente que nenhuma mensagem foi enviada.

## Instalação e execução

Instale uma versão atual do **Node.js 22 LTS ou superior**. O projeto usa npm e inclui o arquivo `package-lock.json` para reproduzir as versões instaladas.

Extraia a pasta `portfolio-ana-gabriela` do ZIP e abra um terminal nela. Execute:

```bash
npm install
npm run dev
```

Abra a URL local exibida pelo Vite, normalmente `http://localhost:3000`. O comando usa a porta 3000 para ser compatível com o Preview gerenciado. Se a porta estiver ocupada, pare o processo que a utiliza ou execute localmente `npm run dev -- --port 5173`.

Para verificar a aplicação:

```bash
npm run lint
npm test
npm run build
```

Para visualizar o resultado de produção localmente, após o build:

```bash
npm run preview
```

A pasta `dist/` será criada pelo build. Ela não acompanha o ZIP porque pode ser regenerada. Também não são incluídos `node_modules`, credenciais nem arquivos Git. Para instalações reproduzíveis com o lockfile, pode ser utilizado `npm ci` no lugar de `npm install`.

### Como iniciar um projeto semelhante do zero

Este projeto já contém todos os arquivos e as dependências. Não é necessário criar outro projeto Vite para executá-lo. Se quiser reproduzir a criação de um projeto novo para estudo:

```bash
npm create vite@latest portfolio -- --template react
cd portfolio
npm install
npm install react-router-dom lucide-react
npm run dev
```

## Estrutura de pastas

```text
portfolio-ana-gabriela/
├── public/
│   ├── favicon.svg
│   └── manus-routes.json
├── src/
│   ├── assets/
│   │   ├── fonts/                 # Fontes locais e licenças OFL
│   │   ├── abstract-hero.webp      # Arte decorativa local, não é uma foto pessoal
│   │   └── profile.jpg            # Foto de perfil fornecida pela autora
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Skills.jsx
│   │   ├── SkillCard.jsx
│   │   ├── Projects.jsx
│   │   ├── ProjectCard.jsx
│   │   ├── Experience.jsx
│   │   ├── Contact.jsx
│   │   ├── SocialLinks.jsx
│   │   └── Footer.jsx
│   ├── data/
│   │   └── portfolio.js           # Habilidades, projetos, experiências e links
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── ProjectsPage.jsx
│   │   └── ContactPage.jsx
│   ├── test/
│   │   ├── setup.js
│   │   └── portfolio.test.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── .gitignore
├── ASSETS.md
├── README.md
├── TODO.md
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

`src/assets/profile.jpg` contém a foto de perfil fornecida pela autora nesta conversa. A presença da imagem é verificada com `import.meta.glob`, recurso do Vite. A arte abstrata permanece como alternativa de fundo decorativa e não substitui a foto. A configuração `app.config.ts`, quando presente no ambiente Manus, é apenas metadado da plataforma e não participa da aplicação React.

## Funcionalidades

O cabeçalho fica fixo e utiliza React Router para navegação sem recarregar a página. No celular, o menu abre e fecha por estado, fecha com Escape e se recolhe depois que um link é selecionado.

A página inicial apresenta o hero aesthetic com foto circular e composição de vidro, as informações acadêmicas, 14 habilidades em construção, a seção “Aprendendo agora” com barras animadas, três projetos de exemplo, uma timeline configurável, uma frase de destaque e o formulário de contato. Os níveis de habilidades são sugestões acadêmicas; revise-os antes de publicar para representar seus conhecimentos reais.

Os projetos podem ser filtrados por **Todos, React, JavaScript, Backend e Banco de Dados**. Cada card tem seu próprio estado para expandir e ocultar detalhes. Links de repositório só aparecem quando existe uma URL preenchida. Os cards de habilidades também podem ser clicados para expandir uma nota de estudo; apenas uma habilidade fica expandida por vez.

As experiências começam com um array vazio para não inventar empresas, cargos ou períodos. Os canais sociais não configurados aparecem como “a configurar”, sem links fictícios. A foto de perfil enviada aparece na apresentação; o placeholder só será mostrado se o arquivo não puder ser carregado.

O formulário controla Nome, E-mail e Mensagem com `useState`, utiliza validação nativa de campos obrigatórios e e-mail e rejeita nome/mensagem compostos apenas por espaços. Ao concluir a demonstração, limpa os campos e informa que nada foi enviado. Não grava dados, não envia e-mail e não faz requisições de envio.

O CSS adapta o site a desktop, notebook, tablet e celular. Em telas pequenas os cards ficam em uma coluna. Há foco visível para teclado, rótulos nos campos, atributos acessíveis nas interações e respeito à preferência `prefers-reduced-motion`.

## Onde os conceitos React foram aplicados

**Componentes e JSX:** cada seção possui um componente próprio. `Home.jsx` compõe essas seções. `App.jsx` reúne cabeçalho, páginas e rodapé. Os arquivos `.jsx` combinam a estrutura de marcação com expressões JavaScript, como renderização condicional e `.map()`.

**Props:** `SkillCard.jsx` recebe `name`, `description`, `level`, `category` e `iconKey`. A seção `Skills.jsx` distribui os dados de cada objeto do array com `<SkillCard {...skill} />`. Exemplo isolado:

```jsx
<SkillCard
  name="React"
  description="Biblioteca para desenvolvimento de interfaces."
  level="Em desenvolvimento"
  category="Frontend"
  iconKey="Atom"
/>
```

`ProjectCard.jsx` recebe o objeto `project` por props. `Projects` e `Contact` recebem `dedicated` para adaptar o título entre `h2` da página inicial e `h1` de uma página dedicada. `SocialLinks` recebe opções para exibir rótulos e placeholders.

**useState:** `Header.jsx` controla o menu mobile com `isMenuOpen`. `Projects.jsx` controla o filtro com `activeCategory`. `ProjectCard.jsx` usa `showDetails`, alternando “Ver detalhes” e “Ocultar detalhes”. `Contact.jsx` mantém os campos em `form` e o retorno demonstrativo em `feedback`. `Hero.jsx` utiliza estado somente para tratar falhas no carregamento de uma foto adicionada.

`Skills.jsx` utiliza `expandedSkill` para controlar a habilidade selecionada, e `CurrentlyLearning.jsx` usa estado combinado com `IntersectionObserver` para iniciar as barras quando a seção entra na viewport.

**Eventos:** `onClick` abre o menu, escolhe filtros e alterna detalhes. `onChange` atualiza campos controlados. `onSubmit` impede o recarregamento com `event.preventDefault()` e apresenta o retorno demonstrativo. O menu também trata a tecla Escape.

**Arrays e .map():** os dados ficam em `src/data/portfolio.js`. Habilidades, projetos, filtros e experiências são renderizados por `.map()`. A galeria usa `.filter()` antes de `.map()` para escolher os projetos da categoria ativa.

**React Router:** `main.jsx` envolve a aplicação com `BrowserRouter`. `App.jsx` declara `Routes` e `Route`. Os links internos usam `Link`. As páginas são `/`, `/projetos` e `/contato`. Sobre, Habilidades e Experiências são âncoras da página inicial, como `/#sobre`. Uma rota não encontrada tem mensagem amigável e link de retorno.

**CSS:** `src/index.css` concentra os estilos, variáveis de cor, fontes, Flexbox, Grid, media queries, transições, hover e animações. Não há framework de layout ou estilização que esconda os fundamentos.

## Adicionar a foto de perfil

O projeto já contém a foto de perfil enviada em **`src/assets/profile.jpg`**. Para substituí-la, use uma imagem sua autorizada, mantenha o nome `profile.jpg` e salve-a na mesma pasta. O Hero detecta automaticamente a imagem usando o Vite. Se o servidor não perceber uma substituição, reinicie `npm run dev`.

O recorte é controlado por `.profile-photo` no CSS. Ajuste `object-position` se precisar mudar a área de foco. Se o arquivo for removido ou não puder ser carregado, a interface mostra novamente o placeholder sem import quebrado.

## Adicionar e editar projetos

Abra **`src/data/portfolio.js`**, procure `projects` e acrescente um objeto. Cada `id` deve ser único e sem espaços. Use apenas categorias que existem em `projectCategories`; caso adicione uma categoria nova, inclua-a também nesse array.

```js
{
  id: 'meu-projeto',
  name: 'Nome do projeto real',
  description: 'Descreva o objetivo e as funcionalidades reais.',
  technologies: ['React', 'JavaScript', 'CSS'],
  categories: ['React', 'JavaScript'],
  type: 'Projeto acadêmico',
  details: 'Explique o que foi desenvolvido, os desafios e o aprendizado.',
  github: '', // Preencha somente com a URL real do repositório.
  visual: 'portfolio', // Opções atuais: web, database ou portfolio.
}
```

As opções de `visual` selecionam previews ilustrativos construídos com JSX e CSS. Eles não são capturas de sistemas reais. Você pode adicionar outros previews em `ProjectCard.jsx`. Os três registros iniciais são exemplos substituíveis, não comprovação de projetos já realizados.

## Alterar GitHub, LinkedIn, e-mail, WhatsApp e Instagram

Edite apenas **`socialLinks`** em **`src/data/portfolio.js`**:

```js
export const socialLinks = {
  github: '',   // URL completa e real do seu perfil GitHub
  linkedin: '', // URL completa e real do seu perfil LinkedIn
  email: 'agti.gabi@gmail.com',
  whatsapp: 'https://w.app/gabti',
  instagram: 'https://www.instagram.com/gaabyy023?fqnt=aGF3ZHFjeHZsNTl6',
};
```

O componente `SocialLinks` utiliza esses valores no hero, no contato e no rodapé. Valores vazios não criam links. O e-mail recebe `mailto:` automaticamente; WhatsApp e Instagram usam diretamente as URLs configuradas. Na página de contato, o e-mail e o número do WhatsApp também aparecem escritos para facilitar a cópia. Para um repositório específico, edite o campo `github` do respectivo projeto.

## Adicionar experiências

Em `src/data/portfolio.js`, substitua `experiences = []` por registros reais. Não preencha empresas, cargos, atividades ou datas que não tenham sido confirmados. Estrutura de referência para preenchimento, sem informação pessoal fictícia:

```js
export const experiences = [
  {
    id: 'identificador-unico',
    activity: '',    // Cargo ou atividade real
    context: '',     // Empresa, instituição ou contexto real
    period: '',      // Período confirmado
    description: '',
    activities: [],
  },
];
```

O componente aceita `company` no lugar de `context` e `title` no lugar de `activity`. Quando o array está vazio, apresenta o estado “Experiências não cadastradas”.

## Publicação

Para hospedar a pasta `dist` em um serviço estático, configure um fallback de SPA para `index.html`. Isso permite abrir diretamente `/projetos` ou `/contato` sem erro 404. No ambiente Manus, Preview, checkpoint e publicação são etapas distintas; a aplicação não foi publicada automaticamente.

A arte abstrata do hero é um recurso decorativo. No ZIP de entrega ela é incluída localmente quando disponível; o funcionamento das rotas, projetos e formulário não depende dela. Fontes e licenças são incluídas no projeto.

No Preview gerenciado, a arte usa a URL do armazenamento Manus. Fora desse ambiente, um fallback automático usa `src/assets/abstract-hero.webp`, incluído no ZIP. Não é necessária nenhuma chave de API para executar o projeto localmente.

## Testes

A suíte automatizada verifica props do `SkillCard`, todas as categorias do filtro, expansão independente de detalhes, ausência de links fictícios, campos controlados, retorno de envio demonstrativo, validação de espaços, navegação entre rotas, menu mobile e placeholder de foto/experiências. Execute `npm test` sempre que alterar as funcionalidades.

```

## `portfolio-ana-gabriela/TODO.md`

```markdown
# TODO — Portfólio Ana Gabriela

## 1. Projeto React + Vite e organização acadêmica
- [x] Desenvolver um projeto completo de portfólio pessoal utilizando React + Vite, JavaScript e CSS3, aplicando componentes, JSX, estilização, props e gerenciamento de estado com `useState`.
- [x] Usar React Hooks, principalmente `useState`; implementar React Router como diferencial; ícones podem usar Lucide React ou biblioteca equivalente.
- [x] Não utilizar frameworks complexos que escondam os conceitos fundamentais de React.
- [x] Organizar o projeto utilizando componentes separados e reutilizáveis; manter código simples, legível, com nomes claros, indentação correta, comentários somente úteis, evitar repetição desnecessária e separar componentes, páginas e estilos.
- [x] Manter, sempre que possível, os dados em arrays e utilizar `.map()` para gerar componentes, demonstrando componentes, props, arrays, `.map()`, estado e eventos.
- [x] O projeto deve iniciar com `npm run dev`, não ter imports ou componentes quebrados, ter rotas funcionais, `useState` e props funcionando, layout responsivo, não apresentar erros básicos no console e estar organizado para apresentação ao professor.

## 2. Identidade visual, acessibilidade e responsividade
- [x] Criar identidade visual própria voltada a Tecnologia da Informação / Desenvolvimento de Sistemas, que transmita tecnologia, organização e profissionalismo.
- [x] Usar visual moderno profissional em tons escuros, com destaques azul e violeta e tons neutros, cards glassmorphism discretos, bordas arredondadas, sombras suaves, tipografia moderna, layout limpo e sem excesso visual.
- [x] Adicionar animações pequenas e elegantes: hover em cards e botões, entrada suave de seções, transições nos filtros e animação do menu mobile, sem exagero.
- [x] Garantir funcionamento em desktop, notebook, tablet e celular com CSS Media Queries. No celular, adaptar o menu, dispor cards em uma coluna, reduzir textos proporcionalmente, ajustar a foto e manter botões fáceis de clicar.

## 3. Navegação e rotas
- [x] Criar um menu fixo no topo com o logo/nome “Ana Gabriela” e links Início, Sobre, Habilidades, Projetos, Experiências e Contato.
- [x] No celular, transformar o menu em navegação responsiva.
- [x] Implementar React Router com `BrowserRouter`, `Routes`, `Route` e `Link` e as rotas `/` (página inicial), `/projetos` (página com todos os projetos) e `/contato` (página de contato).
- [x] A navegação do menu deve ocorrer sem recarregar o navegador.

## 4. Apresentação e seção Sobre
- [x] Apresentar o nome “Ana Gabriela Lança Adamis”.
- [x] Exibir a frase: “Estudante de Análise e Desenvolvimento de Sistemas apaixonada por tecnologia e desenvolvimento.”
- [x] Exibir a descrição: “Atualmente desenvolvo meus conhecimentos em programação, banco de dados, desenvolvimento web e infraestrutura de TI, buscando transformar conhecimentos em soluções práticas.”
- [x] Incluir botão “Conheça meu trabalho” e botão “Entre em contato”.
- [x] Incluir ícones de redes profissionais apenas caso sejam adicionados posteriormente.
- [x] Carregar a foto de perfil fornecida em `src/assets/profile.jpg`; o placeholder permanece como alternativa se a imagem não existir ou falhar no carregamento.
- [x] Criar componente `About.jsx` com: estudante de Análise e Desenvolvimento de Sistemas; interesse por tecnologia, desenvolvimento de sistemas, banco de dados, infraestrutura de TI e suporte técnico; busca constante por aprendizado e desenvolvimento profissional.
- [x] Incluir área acadêmica com “Formação — Tecnólogo em Análise e Desenvolvimento de Sistemas”, “Área de interesse — Tecnologia da Informação” e “Foco atual — Desenvolvimento Web, Banco de Dados e Infraestrutura”.

## 5. Habilidades, cards reutilizáveis e props
- [x] Criar componente reutilizável `Skills.jsx` com cards de HTML, CSS, JavaScript, React, Node.js, Express.js, SQL, Banco de Dados, Git, GitHub, Windows, Redes, Suporte Técnico e Microsoft Office.
- [x] Não afirmar que todas as tecnologias são dominadas; usar classificações como “Conhecimento”, “Em desenvolvimento” e “Estudando”.
- [x] Cada habilidade deve exibir ícone, nome, pequena descrição e categoria.
- [x] Demonstrar explicitamente o uso de props com componente reutilizável `SkillCard` recebendo `name`, `description` e `level` (e demais dados necessários) por props e renderizando as informações. Exemplo de referência: `<SkillCard name="React" description="Biblioteca para desenvolvimento de interfaces." level="Em desenvolvimento" />`.
- [x] Sempre que possível, reutilizar props também nos cards de projetos.

## 6. Projetos, detalhes interativos e filtro
- [x] Criar componente `Projects.jsx` com cards modernos de projetos; os exemplos podem ser fictícios/acadêmicos, mas devem estar identificados no código como substituíveis por projetos reais.
- [x] Projeto “Sistema Web”: descrição “Aplicação web desenvolvida durante os estudos de desenvolvimento web, utilizando conceitos de frontend e backend.”; tecnologias HTML, CSS, JavaScript, Node.js e Express.
- [x] Projeto “Banco de Dados”: descrição “Projeto acadêmico envolvendo modelagem, consultas e manipulação de banco de dados utilizando SQL.”; tecnologias SQL e Banco de Dados.
- [x] Projeto “Portfólio React”: descrição “Portfólio pessoal desenvolvido com React e Vite para aplicação prática de componentes, props e gerenciamento de estado.”; tecnologias React, Vite, JavaScript e CSS.
- [x] Cada projeto deve exibir nome, descrição, tecnologias e botão “Ver detalhes”; incluir botão de GitHub somente se houver link configurado.
- [x] Implementar em cada projeto botão “Ver detalhes” que usa `useState` para expandir/esconder informação adicional, alternando o rótulo para “Ocultar detalhes” quando aberto.
- [x] Implementar filtro com `useState` e categorias “Todos”, “React”, “JavaScript”, “Backend” e “Banco de Dados”; ao selecionar categoria, exibir somente projetos correspondentes.

## 7. Experiências
- [x] Criar componente `Experience.jsx` e apresentar experiências profissionais ou acadêmicas em formato de timeline.
- [x] Organizar os dados em array, para serem facilmente alterados posteriormente.
- [x] Cada card/timeline deve prever cargo/atividade, empresa ou contexto, período, descrição e principais atividades.
- [x] Não inventar empresas, cargos, períodos, atividades ou experiências que não estejam cadastradas; quando não houver informação fornecida, deixar indicação clara de que os dados devem ser preenchidos.

## 8. Contato, links e formulário demonstrativo
- [x] Criar seção de contato com o título “Vamos criar algo juntos?” e o texto “Estou sempre buscando novas oportunidades para aprender, desenvolver projetos e crescer profissionalmente.”
- [x] Incluir campos Nome, E-mail e Mensagem, além do botão “Enviar mensagem”.
- [x] O formulário pode demonstrar apenas a interface; usar `useState` para controlar os campos e não criar backend nem alegar envio real.
- [x] Adicionar links para GitHub, LinkedIn, E-mail, WhatsApp e Instagram; e-mail `agti.gabi@gmail.com`, WhatsApp `(17) 99220-6125` com URL `https://w.app/gabti` e Instagram fornecido foram configurados em um único local. GitHub e LinkedIn permanecem sem links até serem fornecidos e aparecem como placeholders.

## 9. Rodapé e README
- [x] Criar Footer com “© 2026 Ana Gabriela Lança Adamis” e “Desenvolvido com React + Vite”, além de links para redes profissionais configurados.
- [x] Criar `README.md` explicando nome do projeto, objetivo, tecnologias, como instalar, como executar, estrutura de pastas, funcionalidades e onde os conceitos de React foram aplicados.
- [x] Incluir no README os comandos `npm install` e `npm run dev`.
- [x] Explicar no README como adicionar a foto de perfil, como adicionar novos projetos e como alterar os links do GitHub e LinkedIn.
- [x] Na entrega, apresentar a estrutura de pastas, instruções de instalação e execução e explicar onde foram utilizados componentes, props, `useState`, eventos, React Router e CSS.

## Evidências da entrega

O projeto usa componentes React separados, dados em arrays e CSS com media queries. A nova camada `src/aesthetic-overrides.css` aplica a direção visual dark/purple, sofisticada, minimalista, com glassmorphism discreto, grid tecnológico, glow e microanimações. As seções `CurrentlyLearning` e `SpotlightQuote` foram integradas à Home, e habilidades continuam expansíveis com `useState`. As três rotas estão declaradas em `App.jsx` e no manifesto público. `npm run dev` está ativo na porta 3000 pelo runtime gerenciado, e as rotas retornaram HTTP 200. `npm run lint`, `npm test`, `npm run build` e `npm audit` passaram; os 11 testes verificam props, expansão de habilidades, filtros, detalhes, menu, navegação, formulário e placeholders. O fallback de `IntersectionObserver` mantém o comportamento no navegador e permite a execução em jsdom. A foto enviada foi adicionada em `src/assets/profile.jpg`; experiências e links não fornecidos continuam explicitamente pendentes de preenchimento. Não existe backend de envio e o site não foi publicado automaticamente.

```

## `portfolio-ana-gabriela/app.config.ts`

```typescript
export default {
  logoUrl: "https://files.manuscdn.com/user_upload_by_module/session_file/310519664100936496/putgctzMLtoZHsmn.svg",
};

```

## `portfolio-ana-gabriela/eslint.config.js`

```javascript
import js from '@eslint/js';
import globals from 'globals';
import reactHooks from 'eslint-plugin-react-hooks';
import reactRefresh from 'eslint-plugin-react-refresh';

export default [
  { ignores: ['dist', 'node_modules'] },
  js.configs.recommended,
  {
    files: ['**/*.{js,jsx}'],
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: { ...globals.browser, ...globals.node },
      parserOptions: { ecmaFeatures: { jsx: true } },
    },
    plugins: { 'react-hooks': reactHooks, 'react-refresh': reactRefresh },
    rules: {
      ...reactHooks.configs.recommended.rules,
      'react-refresh/only-export-components': ['warn', { allowConstantExport: true }],
      'no-unused-vars': ['error', { varsIgnorePattern: '^[A-Z_]', argsIgnorePattern: '^[A-Z_]' }],
    },
  },
];

```

## `portfolio-ana-gabriela/index.html`

```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content="#080b14" />
    <meta name="description" content="Portfólio de Ana Gabriela Lança Adamis, estudante de Análise e Desenvolvimento de Sistemas. Conheça seus interesses em desenvolvimento web, banco de dados e infraestrutura de TI." />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <title>Ana Gabriela — Desenvolvimento & Tecnologia</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>

```

## `portfolio-ana-gabriela/package-lock.json`

```json
{
  "name": "portfolio-ana-gabriela",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "portfolio-ana-gabriela",
      "version": "1.0.0",
      "dependencies": {
        "lucide-react": "^0.468.0",
        "react": "^19.0.0",
        "react-dom": "^19.0.0",
        "react-router-dom": "^7.1.1"
      },
      "devDependencies": {
        "@eslint/js": "^9.17.0",
        "@testing-library/jest-dom": "^6.6.3",
        "@testing-library/react": "^16.1.0",
        "@testing-library/user-event": "^14.5.2",
        "@vitejs/plugin-react": "^6.3.0",
        "eslint": "^9.17.0",
        "eslint-plugin-react-hooks": "^5.1.0",
        "eslint-plugin-react-refresh": "^0.4.16",
        "globals": "^15.14.0",
        "jsdom": "^26.0.0",
        "vite": "^8.3.8",
        "vitest": "^5.1.1"
      },
      "engines": {
        "node": ">=20.19.0"
      }
    },
    "node_modules/@adobe/css-tools": {
      "version": "4.5.0",
      "resolved": "https://registry.npmjs.org/@adobe/css-tools/-/css-tools-4.5.0.tgz",
      "integrity": "sha512-6OzddxPio9UiWTCemp4N8cYLV2ZN1ncRnV1cVGtve7dhPOtRkleRyx32GQCYSwDYgaHU3USMm84tNsvKzRCa1Q==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@asamuzakjp/css-color": {
      "version": "3.2.0",
      "resolved": "https://registry.npmjs.org/@asamuzakjp/css-color/-/css-color-3.2.0.tgz",
      "integrity": "sha512-K1A6z8tS3XsmCMM86xoWdn7Fkdn9m6RSVtocUrJYIwZnFVkng/PvkEoWtOWmP+Scc6saYWHWZYbndEEXxl24jw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@csstools/css-calc": "^2.1.3",
        "@csstools/css-color-parser": "^3.0.9",
        "@csstools/css-parser-algorithms": "^3.0.4",
        "@csstools/css-tokenizer": "^3.0.3",
        "lru-cache": "^10.4.3"
      }
    },
    "node_modules/@asamuzakjp/css-color/node_modules/lru-cache": {
      "version": "10.4.3",
      "resolved": "https://registry.npmjs.org/lru-cache/-/lru-cache-10.4.3.tgz",
      "integrity": "sha512-JNAzZcXrCt42VGLuYz0zfAzDfAvJWW6AfYlDBQyDV5DClI2m5sAmK+OIO7s59XfsRsWHp02jAJrRadPRGTt6SQ==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/@babel/code-frame": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/code-frame/-/code-frame-7.29.7.tgz",
      "integrity": "sha512-Aup7aUOfpbAUg2ROOJN6Iw5f9DMBlzu0mIkm/malLQFN/YQgO48wCj0Kxa3sEHJvPVFg7siR+qRInwXd2qhQKw==",
      "dev": true,
      "license": "MIT",
      "peer": true,
      "dependencies": {
        "@babel/helper-validator-identifier": "^7.29.7",
        "js-tokens": "^4.0.0",
        "picocolors": "^1.1.1"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-validator-identifier": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-validator-identifier/-/helper-validator-identifier-7.29.7.tgz",
      "integrity": "sha512-qehxGkRj55h/ff8EMaJ+cYhyaKlHIxqYDn682wQD7RNp9UujOQsHog2uS0r2vzr4pW+sXf90NeeayjcNaX3fFg==",
      "dev": true,
      "license": "MIT",
      "peer": true,
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/runtime": {
      "version": "7.29.15",
      "resolved": "https://registry.npmjs.org/@babel/runtime/-/runtime-7.29.15.tgz",
      "integrity": "sha512-304gsbbGVmQc+cNGHzwHBlqepYdWLKj3VXCQBGt/EGcV7PUPfKI7kAUNW1FZEOCwlQiLvQjg1JEaAlRQ616h+Q==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@csstools/color-helpers": {
      "version": "5.1.0",
      "resolved": "https://registry.npmjs.org/@csstools/color-helpers/-/color-helpers-5.1.0.tgz",
      "integrity": "sha512-S11EXWJyy0Mz5SYvRmY8nJYTFFd1LCNV+7cXyAgQtOOuzb4EsgfqDufL+9esx72/eLhsRdGZwaldu/h+E4t4BA==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/csstools"
        },
        {
          "type": "opencollective",
          "url": "https://opencollective.com/csstools"
        }
      ],
      "license": "MIT-0",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@csstools/css-calc": {
      "version": "2.1.4",
      "resolved": "https://registry.npmjs.org/@csstools/css-calc/-/css-calc-2.1.4.tgz",
      "integrity": "sha512-3N8oaj+0juUw/1H3YwmDDJXCgTB1gKU6Hc/bB502u9zR0q2vd786XJH9QfrKIEgFlZmhZiq6epXl4rHqhzsIgQ==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/csstools"
        },
        {
          "type": "opencollective",
          "url": "https://opencollective.com/csstools"
        }
      ],
      "license": "MIT",
      "engines": {
        "node": ">=18"
      },
      "peerDependencies": {
        "@csstools/css-parser-algorithms": "^3.0.5",
        "@csstools/css-tokenizer": "^3.0.4"
      }
    },
    "node_modules/@csstools/css-color-parser": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/@csstools/css-color-parser/-/css-color-parser-3.1.0.tgz",
      "integrity": "sha512-nbtKwh3a6xNVIp/VRuXV64yTKnb1IjTAEEh3irzS+HkKjAOYLTGNb9pmVNntZ8iVBHcWDA2Dof0QtPgFI1BaTA==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/csstools"
        },
        {
          "type": "opencollective",
          "url": "https://opencollective.com/csstools"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "@csstools/color-helpers": "^5.1.0",
        "@csstools/css-calc": "^2.1.4"
      },
      "engines": {
        "node": ">=18"
      },
      "peerDependencies": {
        "@csstools/css-parser-algorithms": "^3.0.5",
        "@csstools/css-tokenizer": "^3.0.4"
      }
    },
    "node_modules/@csstools/css-parser-algorithms": {
      "version": "3.0.5",
      "resolved": "https://registry.npmjs.org/@csstools/css-parser-algorithms/-/css-parser-algorithms-3.0.5.tgz",
      "integrity": "sha512-DaDeUkXZKjdGhgYaHNJTV9pV7Y9B3b644jCLs9Upc3VeNGg6LWARAT6O+Q+/COo+2gg/bM5rhpMAtf70WqfBdQ==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/csstools"
        },
        {
          "type": "opencollective",
          "url": "https://opencollective.com/csstools"
        }
      ],
      "license": "MIT",
      "engines": {
        "node": ">=18"
      },
      "peerDependencies": {
        "@csstools/css-tokenizer": "^3.0.4"
      }
    },
    "node_modules/@csstools/css-tokenizer": {
      "version": "3.0.4",
      "resolved": "https://registry.npmjs.org/@csstools/css-tokenizer/-/css-tokenizer-3.0.4.tgz",
      "integrity": "sha512-Vd/9EVDiu6PPJt9yAh6roZP6El1xHrdvIVGjyBsHR0RYwNHgL7FJPyIIW4fANJNG6FtyZfvlRPpFI4ZM/lubvw==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/csstools"
        },
        {
          "type": "opencollective",
          "url": "https://opencollective.com/csstools"
        }
      ],
      "license": "MIT",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@emnapi/core": {
      "version": "2.0.0-beta.2",
      "resolved": "https://registry.npmjs.org/@emnapi/core/-/core-2.0.0-beta.2.tgz",
      "integrity": "sha512-MzCVoWtcg4Pm2B3je5mMvYMvj3MmBKw+fU7vbsJc9/iT8ip6/eYIHo/Dsm/mr+wsHB6SEyJDuxB09Yy6r/8+4A==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "@emnapi/wasi-threads": "2.2.0",
        "tslib": "^2.4.0"
      }
    },
    "node_modules/@emnapi/runtime": {
      "version": "2.0.0-beta.2",
      "resolved": "https://registry.npmjs.org/@emnapi/runtime/-/runtime-2.0.0-beta.2.tgz",
      "integrity": "sha512-JcrSPzPvZuNZvJqPTF9Fw25LbOJ8avzFVlaf2grmH4Cku0oGP47tRgqPZadcfj3YoZMHkFVnCYFbQM8I+i5QEw==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "tslib": "^2.4.0"
      }
    },
    "node_modules/@emnapi/wasi-threads": {
      "version": "2.2.0",
      "resolved": "https://registry.npmjs.org/@emnapi/wasi-threads/-/wasi-threads-2.2.0.tgz",
      "integrity": "sha512-JP7OYH38Q7+pyTAe14raZHLQIK7BDKbdwji+Xi3pcd/6QkJYQH3SX4wu6EplGrGJWRepoNzedfm0G3B9Z4e9Rw==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "tslib": "^2.4.0"
      }
    },
    "node_modules/@eslint-community/eslint-utils": {
      "version": "4.10.1",
      "resolved": "https://registry.npmjs.org/@eslint-community/eslint-utils/-/eslint-utils-4.10.1.tgz",
      "integrity": "sha512-cuadcxVFE8sDK6iWJbs8Sn0av2Nrh2QSGQhVlBW9AaAHqHwjWsZHT8LJ4hFGPh7ASBV2deFdM7H/DPjulmh8rg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "eslint-visitor-keys": "^3.4.3"
      },
      "engines": {
        "node": "^12.22.0 || ^14.17.0 || >=16.0.0"
      },
      "funding": {
        "url": "https://opencollective.com/eslint"
      },
      "peerDependencies": {
        "eslint": "^6.0.0 || ^7.0.0 || >=8.0.0"
      }
    },
    "node_modules/@eslint-community/eslint-utils/node_modules/eslint-visitor-keys": {
      "version": "3.4.3",
      "resolved": "https://registry.npmjs.org/eslint-visitor-keys/-/eslint-visitor-keys-3.4.3.tgz",
      "integrity": "sha512-wpc+LXeiyiisxPlEkUzU6svyS1frIO3Mgxj1fdy7Pm8Ygzguax2N3Fa/D/ag1WqbOprdI+uY6wMUl8/a2G+iag==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": "^12.22.0 || ^14.17.0 || >=16.0.0"
      },
      "funding": {
        "url": "https://opencollective.com/eslint"
      }
    },
    "node_modules/@eslint-community/regexpp": {
      "version": "4.12.3",
      "resolved": "https://registry.npmjs.org/@eslint-community/regexpp/-/regexpp-4.12.3.tgz",
      "integrity": "sha512-R76UKbvsqI68DJJVTVyqFKqU98CN4+B+acxNfEA2IFarSzP0SjtKf/3+fFiXzTyv5Fj3PxLkGHe2wnVWWMxobQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "^12.0.0 || ^14.0.0 || >=16.0.0"
      }
    },
    "node_modules/@eslint/config-array": {
      "version": "0.21.2",
      "resolved": "https://registry.npmjs.org/@eslint/config-array/-/config-array-0.21.2.tgz",
      "integrity": "sha512-nJl2KGTlrf9GjLimgIru+V/mzgSK0ABCDQRvxw5BjURL7WfH5uoWmizbH7QB6MmnMBd8cIC9uceWnezL1VZWWw==",
      "dev": true,
      "license": "Apache-2.0",
      "dependencies": {
        "@eslint/object-schema": "^2.1.7",
        "debug": "^4.3.1",
        "minimatch": "^3.1.5"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      }
    },
    "node_modules/@eslint/config-helpers": {
      "version": "0.4.2",
      "resolved": "https://registry.npmjs.org/@eslint/config-helpers/-/config-helpers-0.4.2.tgz",
      "integrity": "sha512-gBrxN88gOIf3R7ja5K9slwNayVcZgK6SOUORm2uBzTeIEfeVaIhOpCtTox3P6R7o2jLFwLFTLnC7kU/RGcYEgw==",
      "dev": true,
      "license": "Apache-2.0",
      "dependencies": {
        "@eslint/core": "^0.17.0"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      }
    },
    "node_modules/@eslint/core": {
      "version": "0.17.0",
      "resolved": "https://registry.npmjs.org/@eslint/core/-/core-0.17.0.tgz",
      "integrity": "sha512-yL/sLrpmtDaFEiUj1osRP4TI2MDz1AddJL+jZ7KSqvBuliN4xqYY54IfdN8qD8Toa6g1iloph1fxQNkjOxrrpQ==",
      "dev": true,
      "license": "Apache-2.0",
      "dependencies": {
        "@types/json-schema": "^7.0.15"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      }
    },
    "node_modules/@eslint/eslintrc": {
      "version": "3.3.7",
      "resolved": "https://registry.npmjs.org/@eslint/eslintrc/-/eslintrc-3.3.7.tgz",
      "integrity": "sha512-F42g89Qd5oAWtp0k0nnSrjziAKza7w8SVT4mStc18LZMaRb4J1HQAHLCalEtDCxrTuksx7NU9qsmeLwpOfPqWw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ajv": "^6.14.0",
        "debug": "^4.3.2",
        "espree": "^10.0.1",
        "globals": "^14.0.0",
        "ignore": "^5.2.0",
        "import-fresh": "^3.2.1",
        "js-yaml": "^4.3.2",
        "minimatch": "^3.1.5",
        "strip-json-comments": "^3.1.1"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      },
      "funding": {
        "url": "https://opencollective.com/eslint"
      }
    },
    "node_modules/@eslint/eslintrc/node_modules/globals": {
      "version": "14.0.0",
      "resolved": "https://registry.npmjs.org/globals/-/globals-14.0.0.tgz",
      "integrity": "sha512-oahGvuMGQlPw/ivIYBjVSrWAfWLBeku5tpPE2fOPLi+WHffIWbuh2tCjhyQhTBPMf5E9jDEH4FOmTYgYwbKwtQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=18"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/@eslint/js": {
      "version": "9.39.5",
      "resolved": "https://registry.npmjs.org/@eslint/js/-/js-9.39.5.tgz",
      "integrity": "sha512-QywQuszQh77pIXCsq998c8hbhSTI/azTty1Z6N53dmAudKHhy573j3yvRLsX2BSp8YpLtoCEG8E9DJe+8zUh4A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      },
      "funding": {
        "url": "https://eslint.org/donate"
      }
    },
    "node_modules/@eslint/object-schema": {
      "version": "2.1.7",
      "resolved": "https://registry.npmjs.org/@eslint/object-schema/-/object-schema-2.1.7.tgz",
      "integrity": "sha512-VtAOaymWVfZcmZbp6E2mympDIHvyjXs/12LqWYjVw6qjrfF+VK+fyG33kChz3nnK+SU5/NeHOqrTEHS8sXO3OA==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      }
    },
    "node_modules/@eslint/plugin-kit": {
      "version": "0.4.1",
      "resolved": "https://registry.npmjs.org/@eslint/plugin-kit/-/plugin-kit-0.4.1.tgz",
      "integrity": "sha512-43/qtrDUokr7LJqoF2c3+RInu/t4zfrpYdoSDfYyhg52rwLV6TnOvdG4fXm7IkSB3wErkcmJS9iEhjVtOSEjjA==",
      "dev": true,
      "license": "Apache-2.0",
      "dependencies": {
        "@eslint/core": "^0.17.0",
        "levn": "^0.4.1"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      }
    },
    "node_modules/@humanfs/core": {
      "version": "0.19.2",
      "resolved": "https://registry.npmjs.org/@humanfs/core/-/core-0.19.2.tgz",
      "integrity": "sha512-UhXNm+CFMWcbChXywFwkmhqjs3PRCmcSa/hfBgLIb7oQ5HNb1wS0icWsGtSAUNgefHeI+eBrA8I1fxmbHsGdvA==",
      "dev": true,
      "license": "Apache-2.0",
      "dependencies": {
        "@humanfs/types": "^0.15.0"
      },
      "engines": {
        "node": ">=18.18.0"
      }
    },
    "node_modules/@humanfs/node": {
      "version": "0.16.8",
      "resolved": "https://registry.npmjs.org/@humanfs/node/-/node-0.16.8.tgz",
      "integrity": "sha512-gE1eQNZ3R++kTzFUpdGlpmy8kDZD/MLyHqDwqjkVQI0JMdI1D51sy1H958PNXYkM2rAac7e5/CnIKZrHtPh3BQ==",
      "dev": true,
      "license": "Apache-2.0",
      "dependencies": {
        "@humanfs/core": "^0.19.2",
        "@humanfs/types": "^0.15.0",
        "@humanwhocodes/retry": "^0.4.0"
      },
      "engines": {
        "node": ">=18.18.0"
      }
    },
    "node_modules/@humanfs/types": {
      "version": "0.15.0",
      "resolved": "https://registry.npmjs.org/@humanfs/types/-/types-0.15.0.tgz",
      "integrity": "sha512-ZZ1w0aoQkwuUuC7Yf+7sdeaNfqQiiLcSRbfI08oAxqLtpXQr9AIVX7Ay7HLDuiLYAaFPu8oBYNq/QIi9URHJ3Q==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=18.18.0"
      }
    },
    "node_modules/@humanwhocodes/module-importer": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/@humanwhocodes/module-importer/-/module-importer-1.0.1.tgz",
      "integrity": "sha512-bxveV4V8v5Yb4ncFTT3rPSgZBOpCkjfK0y4oVVVJwIuDVBRMDXrPyXRL988i5ap9m9bnyEEjWfm5WkBmtffLfA==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=12.22"
      },
      "funding": {
        "type": "github",
        "url": "https://github.com/sponsors/nzakas"
      }
    },
    "node_modules/@humanwhocodes/retry": {
      "version": "0.4.3",
      "resolved": "https://registry.npmjs.org/@humanwhocodes/retry/-/retry-0.4.3.tgz",
      "integrity": "sha512-bV0Tgo9K4hfPCek+aMAn81RppFKv2ySDQeMoSZuvTASywNTnVJCArCZE2FWqpvIatKu7VMRLWlR1EazvVhDyhQ==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=18.18"
      },
      "funding": {
        "type": "github",
        "url": "https://github.com/sponsors/nzakas"
      }
    },
    "node_modules/@jridgewell/resolve-uri": {
      "version": "3.1.3",
      "resolved": "https://registry.npmjs.org/@jridgewell/resolve-uri/-/resolve-uri-3.1.3.tgz",
      "integrity": "sha512-lhTtjtoEArWBjismtfS761S9Hlyn+nIZqOZVYoZ1Xn82PMNMVnk+jj/NhC4fAXGTs7ydONcJiR5vyQBTMDu27g==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/@jridgewell/sourcemap-codec": {
      "version": "1.6.0",
      "resolved": "https://registry.npmjs.org/@jridgewell/sourcemap-codec/-/sourcemap-codec-1.6.0.tgz",
      "integrity": "sha512-T7jf+5zgsZHwNJ4lvQ7/aezbyk0nNX+zJVWpmHA7VYsEx7a7qr5Rg5IbtJFqkgze5Y2sruq1RUY8Q837Od7iFw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@jridgewell/trace-mapping": {
      "version": "0.3.31",
      "resolved": "https://registry.npmjs.org/@jridgewell/trace-mapping/-/trace-mapping-0.3.31.tgz",
      "integrity": "sha512-zzNR+SdQSDJzc8joaeP8QQoCQr8NuYx2dIIytl1QeBEZHJ9uW6hebsrYgbz8hJwUQao3TWCMtmfV8Nu1twOLAw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/resolve-uri": "^3.1.0",
        "@jridgewell/sourcemap-codec": "^1.4.14"
      }
    },
    "node_modules/@napi-rs/wasm-runtime": {
      "version": "1.2.6",
      "resolved": "https://registry.npmjs.org/@napi-rs/wasm-runtime/-/wasm-runtime-1.2.6.tgz",
      "integrity": "sha512-mRyDmEw9/fCDXCGfL1sbgIw/GUK0PVxRW4YwgPN61F3LQ+fSyoBFarJVzgGyhF6kRzEQZ0FejDqm4WLXSeqQmw==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "@tybys/wasm-util": "^0.10.3"
      },
      "engines": {
        "node": "^20.19.0 || ^22.13.0 || >=23.5.0"
      },
      "funding": {
        "type": "github",
        "url": "https://github.com/sponsors/Brooooooklyn"
      },
      "peerDependencies": {
        "@emnapi/core": "^1.7.1 || 2.0.0-beta.2",
        "@emnapi/runtime": "^1.7.1 || 2.0.0-beta.2"
      }
    },
    "node_modules/@oxc-project/types": {
      "version": "0.156.0",
      "resolved": "https://registry.npmjs.org/@oxc-project/types/-/types-0.156.0.tgz",
      "integrity": "sha512-1Duyg48TdJNdyhEB8Xn1L36bT9Pv6GUtlKjHxOys8xkaF/rQq3XJE+bAurSK/AgIz5mGFsb77cn9Pb20+WCScw==",
      "dev": true,
      "license": "MIT",
      "funding": {
        "url": "https://github.com/sponsors/oxc-project"
      }
    },
    "node_modules/@rolldown/binding-android-arm-eabi": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-android-arm-eabi/-/binding-android-arm-eabi-1.2.19.tgz",
      "integrity": "sha512-e+Ebe0WT+9tbXmNKPIiC8YrWAHYwug3m6i4p3rZGGulfZri1jtI4HslT+OZnFf/OIHowWF71DTlHwXBP2SiA7A==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-android-arm64": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-android-arm64/-/binding-android-arm64-1.2.19.tgz",
      "integrity": "sha512-hOombrTJ+szt2ciEzS7oCA78lMPBgF5UMQWCJIyNfnrI7GLl8HYoFqCnpL2gcPOaXMqryGCU5ExdQKyDDcC+yA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-darwin-arm64": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-darwin-arm64/-/binding-darwin-arm64-1.2.19.tgz",
      "integrity": "sha512-XoMA2pwCKGTQzUjPgtRwkedH4WmXhdIPKT6l6oOxd1PUbNodGI6DcBekgN7EC//+x3pfBYX/qL1gNmZAqivw5g==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-darwin-x64": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-darwin-x64/-/binding-darwin-x64-1.2.19.tgz",
      "integrity": "sha512-zo8EsSSwMZCY/e+fRnGaX02YGgvJD0yvhNi/9hpGPA2MJ9ZF8dPCw75UGfpI6OpQ/myR/dIYmogRvqiZD0TrXg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-freebsd-x64": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-freebsd-x64/-/binding-freebsd-x64-1.2.19.tgz",
      "integrity": "sha512-O8ISAOfI1nj7AuBPd30FSF47z7f7lzlk5poQVGgiikvQuGEBFYvW8ki+UEnT+YJPnNGjQzn304klt4O9FUE7mA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-linux-arm-gnueabihf": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-linux-arm-gnueabihf/-/binding-linux-arm-gnueabihf-1.2.19.tgz",
      "integrity": "sha512-/lYCba5NO0yq4S0jGMH8QTBtkvQxoXjoQWzF5BcWp9MjB9jxVRD1GQDNofkVjcOj30DWyhLIN/4Oe60JKzaONw==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-linux-arm64-gnu": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-linux-arm64-gnu/-/binding-linux-arm64-gnu-1.2.19.tgz",
      "integrity": "sha512-pm/apFMBnSbFb3O6nG5pHO1iqHhZrjGDFEjSm+ot9J17XXPvH9L90y5h+jgfHCE+Qdlsvy8qKEcU4VKxgjD+vA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-linux-arm64-musl": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-linux-arm64-musl/-/binding-linux-arm64-musl-1.2.19.tgz",
      "integrity": "sha512-K1SmQp3FFichn8oqrNIwvFoZ5wcvjC7goBzpaMNvLf9FZc+QB/QvLmnpJZgAAGHiD980tP8FZZnXk2K94rvlxg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-linux-ppc64-gnu": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-linux-ppc64-gnu/-/binding-linux-ppc64-gnu-1.2.19.tgz",
      "integrity": "sha512-I0xwD57jP/3A7+5UPZin2w8Y7XHEmEM5zqpYZOcQ45MlNW6tUJUziymV3yRr7rL4vwyfEcRsRksC4a7Kc08p5Q==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-linux-s390x-gnu": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-linux-s390x-gnu/-/binding-linux-s390x-gnu-1.2.19.tgz",
      "integrity": "sha512-BrtEHT24SNXj9HiXqy+s/kXiSiQGt6EKCPUlRirAoIioVxKGnbXBUEkbZASAei7iZJB0/Ynm+0JP00Ipx7AnSw==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-linux-x64-gnu": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-linux-x64-gnu/-/binding-linux-x64-gnu-1.2.19.tgz",
      "integrity": "sha512-rm75/9DkHKeU2WnA8w4X94WGYgLlDCFCfkQC+4bguVJmC/jvDRv2B+2wLOYhyE0fVuv7//Ckk39OoOufyCu76Q==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-linux-x64-musl": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-linux-x64-musl/-/binding-linux-x64-musl-1.2.19.tgz",
      "integrity": "sha512-irh/4+iYFM4GAzpluDErgjz89bj6NDtqqMAG/6O1LG38Ed3NpyebzCpcVNkFW8uhy+/3/BocUvnXDR33CXWe9A==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-openharmony-arm64": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-openharmony-arm64/-/binding-openharmony-arm64-1.2.19.tgz",
      "integrity": "sha512-+KWTWNoPt+CfSq94CiceWu3yPE+QzkaG+phPyz9G60tmZLwfQkcA4AeksafzvJAw4pvg1mcd5a1TkUqVv0s4JA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openharmony"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-wasm32-wasi": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-wasm32-wasi/-/binding-wasm32-wasi-1.2.19.tgz",
      "integrity": "sha512-7EH+skOsl5qpWnK0vzamgJFhOv1cwxQpsxm8tI883K9fur5c27p8q87fzEO6BbBPabA2/+s/zR63/pLc137iOg==",
      "cpu": [
        "wasm32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "@emnapi/core": "2.0.0-beta.2",
        "@emnapi/runtime": "2.0.0-beta.2",
        "@napi-rs/wasm-runtime": "1.2.6"
      },
      "engines": {
        "node": "^20.19.0 || ^22.13.0 || >=23.5.0"
      }
    },
    "node_modules/@rolldown/binding-win32-arm64-msvc": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-win32-arm64-msvc/-/binding-win32-arm64-msvc-1.2.19.tgz",
      "integrity": "sha512-3Q1Yg1Q7tEvBWoZf5rFvG/GKZQPgwfru+p4wBajDfJFBs0SHCpL++dfTjW9gyAKd1T7ZpIYvdaUax7Pa/IhFVQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/binding-win32-x64-msvc": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/@rolldown/binding-win32-x64-msvc/-/binding-win32-x64-msvc-1.2.19.tgz",
      "integrity": "sha512-y/sqRRc6d7hECzOFc5n3LSeqctmIp9mMjY1Kq4s14uLPd/LZ4z7i1zrW6fMtp2mPeuQIC4e6ULMcwQzMomqQag==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      }
    },
    "node_modules/@rolldown/pluginutils": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/@rolldown/pluginutils/-/pluginutils-1.1.1.tgz",
      "integrity": "sha512-glFIJDvLNDtJhT9qrMFWLPbvS+skxgt4L0K8Ei2YtnhPysAJnsI7nyxSJxKj4ADeKX0OLjC4ntRkwpLOoS3rwA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@testing-library/dom": {
      "version": "10.4.2",
      "resolved": "https://registry.npmjs.org/@testing-library/dom/-/dom-10.4.2.tgz",
      "integrity": "sha512-yzr2S9HyAIdhz2/6qHgbs665Q7PKVcDF05vsOlHPxG1mo36gKVesdYVeDLnXgfjJ03CrKRk08knc6+E/9m8v2Q==",
      "dev": true,
      "license": "MIT",
      "peer": true,
      "dependencies": {
        "@babel/code-frame": "^7.10.4",
        "@babel/runtime": "^7.12.5",
        "@types/aria-query": "^5.0.1",
        "aria-query": "5.3.0",
        "dom-accessibility-api": "^0.5.9",
        "lz-string": "^1.5.0",
        "picocolors": "1.1.1",
        "pretty-format": "^27.0.2"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@testing-library/jest-dom": {
      "version": "6.9.1",
      "resolved": "https://registry.npmjs.org/@testing-library/jest-dom/-/jest-dom-6.9.1.tgz",
      "integrity": "sha512-zIcONa+hVtVSSep9UT3jZ5rizo2BsxgyDYU7WFD5eICBE7no3881HGeb/QkGfsJs6JTkY1aQhT7rIPC7e+0nnA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@adobe/css-tools": "^4.4.0",
        "aria-query": "^5.0.0",
        "css.escape": "^1.5.1",
        "dom-accessibility-api": "^0.6.3",
        "picocolors": "^1.1.1",
        "redent": "^3.0.0"
      },
      "engines": {
        "node": ">=14",
        "npm": ">=6",
        "yarn": ">=1"
      }
    },
    "node_modules/@testing-library/jest-dom/node_modules/dom-accessibility-api": {
      "version": "0.6.3",
      "resolved": "https://registry.npmjs.org/dom-accessibility-api/-/dom-accessibility-api-0.6.3.tgz",
      "integrity": "sha512-7ZgogeTnjuHbo+ct10G9Ffp0mif17idi0IyWNVA/wcwcm7NPOD/WEHVP3n7n3MhXqxoIYm8d6MuZohYWIZ4T3w==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@testing-library/react": {
      "version": "16.3.3",
      "resolved": "https://registry.npmjs.org/@testing-library/react/-/react-16.3.3.tgz",
      "integrity": "sha512-Uo193NgQbPMz6lrrhtRQQFcMC6Re/ELLFbbuVL30WDlZxlpZf9/lMHTAVxPRLw1q1iu9OJmR1c2BLiENRstdBg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/runtime": "^7.12.5"
      },
      "engines": {
        "node": ">=18"
      },
      "peerDependencies": {
        "@testing-library/dom": "^10.0.0",
        "@types/react": "^18.0.0 || ^19.0.0",
        "@types/react-dom": "^18.0.0 || ^19.0.0",
        "react": "^18.0.0 || ^19.0.0",
        "react-dom": "^18.0.0 || ^19.0.0"
      },
      "peerDependenciesMeta": {
        "@types/react": {
          "optional": true
        },
        "@types/react-dom": {
          "optional": true
        }
      }
    },
    "node_modules/@testing-library/user-event": {
      "version": "14.6.13",
      "resolved": "https://registry.npmjs.org/@testing-library/user-event/-/user-event-14.6.13.tgz",
      "integrity": "sha512-2LVZGptuB5un1Cu/u31o9adkCwbsUTMp4B4p04xupI7uobvTIpgKidSdShqZiReo/mQmvR9xjgdgTgge4oAbYA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12",
        "npm": ">=6"
      },
      "peerDependencies": {
        "@testing-library/dom": ">=7.21.4"
      }
    },
    "node_modules/@tybys/wasm-util": {
      "version": "0.10.5",
      "resolved": "https://registry.npmjs.org/@tybys/wasm-util/-/wasm-util-0.10.5.tgz",
      "integrity": "sha512-dOGOPxlaNV+G046mZzN+9C0dAcQZeSKcXiVaM0TYy/LM4ttTmgSBDxYfovcYI8Em3+eAbiAYpvWLOv8+ZVRJKA==",
      "dev": true,
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "tslib": "^2.4.0"
      }
    },
    "node_modules/@types/aria-query": {
      "version": "5.0.4",
      "resolved": "https://registry.npmjs.org/@types/aria-query/-/aria-query-5.0.4.tgz",
      "integrity": "sha512-rfT93uj5s0PRL7EzccGMs3brplhcrghnDoV26NqKhCAS1hVo+WdNsPvE/yb6ilfr5hi2MEk6d5EWJTKdxg8jVw==",
      "dev": true,
      "license": "MIT",
      "peer": true
    },
    "node_modules/@types/chai": {
      "version": "5.2.3",
      "resolved": "https://registry.npmjs.org/@types/chai/-/chai-5.2.3.tgz",
      "integrity": "sha512-Mw558oeA9fFbv65/y4mHtXDs9bPnFMZAL/jxdPFUpOHHIXX91mcgEHbS5Lahr+pwZFR8A7GQleRWeI6cGFC2UA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/deep-eql": "*",
        "assertion-error": "^2.0.1"
      }
    },
    "node_modules/@types/deep-eql": {
      "version": "4.0.2",
      "resolved": "https://registry.npmjs.org/@types/deep-eql/-/deep-eql-4.0.2.tgz",
      "integrity": "sha512-c9h9dVVMigMPc4bwTvC5dxqtqJZwQPePsWjPlpSOnojbor6pGqdk541lfA7AqFQr5pB1BRdq0juY9db81BwyFw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@types/estree": {
      "version": "1.0.10",
      "resolved": "https://registry.npmjs.org/@types/estree/-/estree-1.0.10.tgz",
      "integrity": "sha512-lTyOMnOcmRBzdCv6/4zUZCrEhV0xrqQiUZBZtVcbmLHBXKLnN8q89v/wKRF/Q0HbwVsqbIG3o5HDoFl9sduM+g==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@types/json-schema": {
      "version": "7.0.15",
      "resolved": "https://registry.npmjs.org/@types/json-schema/-/json-schema-7.0.15.tgz",
      "integrity": "sha512-5+fP8P8MFNC+AyZCDxrB2pkZFPGzqQWUzpSeuuVLvm8VMcorNYavBqoFcxK8bQz4Qsbn4oUEEem4wDLfcysGHA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@vitejs/plugin-react": {
      "version": "6.3.0",
      "resolved": "https://registry.npmjs.org/@vitejs/plugin-react/-/plugin-react-6.3.0.tgz",
      "integrity": "sha512-H9E955aVvD2F4zNHCw4eIZbIfF6xKldlh7MNu+hSU7xwQzh65lI/N+CJWqmfhi0PEjDXIt/H7T7J/4wU63KJiw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@rolldown/pluginutils": "^1.0.1"
      },
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      },
      "peerDependencies": {
        "@rolldown/plugin-babel": "^0.1.7 || ^0.2.0 || ^0.3.0",
        "babel-plugin-react-compiler": "^1.0.0",
        "oxc-transform-react": ">=0.152.0 <0.157.0",
        "vite": "^8.0.0"
      },
      "peerDependenciesMeta": {
        "@rolldown/plugin-babel": {
          "optional": true
        },
        "babel-plugin-react-compiler": {
          "optional": true
        },
        "oxc-transform-react": {
          "optional": true
        }
      }
    },
    "node_modules/@vitest/mocker": {
      "version": "5.1.1",
      "resolved": "https://registry.npmjs.org/@vitest/mocker/-/mocker-5.1.1.tgz",
      "integrity": "sha512-b2OgTB4+3ImWIVafXKazJXwLKwQxUNnix6b3xUvUTMh7RyXlrtzoxfZr8aEz9zkHOMAS4K5lu3TvFWoiVeVTQg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/trace-mapping": "0.3.31",
        "@vitest/spy": "5.1.1",
        "estree-walker": "^3.0.3",
        "magic-string": "^1.4.5"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      },
      "peerDependencies": {
        "msw": "^2.4.9 || ^3.0.0",
        "vite": "^6.0.0 || ^7.0.0 || ^8.0.0"
      },
      "peerDependenciesMeta": {
        "msw": {
          "optional": true
        },
        "vite": {
          "optional": true
        }
      }
    },
    "node_modules/@vitest/spy": {
      "version": "5.1.1",
      "resolved": "https://registry.npmjs.org/@vitest/spy/-/spy-5.1.1.tgz",
      "integrity": "sha512-6K8C6alQG1/Yc8/ZI22iJS7JEsxPdVzqtqDq+/xM4Z0mGVykemMVjLhqMy/q6/IHYG3kKD8hKSwRen/ZdyI9vQ==",
      "dev": true,
      "license": "MIT",
      "funding": {
        "url": "https://opencollective.com/vitest"
      }
    },
    "node_modules/acorn": {
      "version": "8.19.0",
      "resolved": "https://registry.npmjs.org/acorn/-/acorn-8.19.0.tgz",
      "integrity": "sha512-oJlA3XiRm7Cyk6qFD2Jn8ak9B7jSy0qy00ADO3+8dpT0LSjFihQYv4C02LFCSYJV3Q37xYwwRy5m+IpIiUzqWw==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "acorn": "bin/acorn"
      },
      "engines": {
        "node": ">=0.4.0"
      }
    },
    "node_modules/acorn-jsx": {
      "version": "5.3.2",
      "resolved": "https://registry.npmjs.org/acorn-jsx/-/acorn-jsx-5.3.2.tgz",
      "integrity": "sha512-rq9s+JNhf0IChjtDXxllJ7g41oZk5SlXtp0LHwyA5cejwn7vKmKp4pPri6YEePv2PU65sAsegbXtIinmDFDXgQ==",
      "dev": true,
      "license": "MIT",
      "peerDependencies": {
        "acorn": "^6.0.0 || ^7.0.0 || ^8.0.0"
      }
    },
    "node_modules/agent-base": {
      "version": "7.1.4",
      "resolved": "https://registry.npmjs.org/agent-base/-/agent-base-7.1.4.tgz",
      "integrity": "sha512-MnA+YT8fwfJPgBx3m60MNqakm30XOkyIoH1y6huTQvC0PwZG7ki8NacLBcrPbNoo8vEZy7Jpuk7+jMO+CUovTQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 14"
      }
    },
    "node_modules/ajv": {
      "version": "6.15.0",
      "resolved": "https://registry.npmjs.org/ajv/-/ajv-6.15.0.tgz",
      "integrity": "sha512-fgFx7Hfoq60ytK2c7DhnF8jIvzYgOMxfugjLOSMHjLIPgenqa7S7oaagATUq99mV6IYvN2tRmC0wnTYX6iPbMw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "fast-deep-equal": "^3.1.1",
        "fast-json-stable-stringify": "^2.0.0",
        "json-schema-traverse": "^0.4.1",
        "uri-js": "^4.2.2"
      },
      "funding": {
        "type": "github",
        "url": "https://github.com/sponsors/epoberezkin"
      }
    },
    "node_modules/ansi-regex": {
      "version": "5.0.1",
      "resolved": "https://registry.npmjs.org/ansi-regex/-/ansi-regex-5.0.1.tgz",
      "integrity": "sha512-quJQXlTSUGL2LH9SUXo8VwsY4soanhgo6LNSm84E1LBcE8s3O0wpdiRzyR9z/ZZJMlMWv37qOOb9pdJlMUEKFQ==",
      "dev": true,
      "license": "MIT",
      "peer": true,
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/ansi-styles": {
      "version": "4.3.0",
      "resolved": "https://registry.npmjs.org/ansi-styles/-/ansi-styles-4.3.0.tgz",
      "integrity": "sha512-zbB9rCJAT1rbjiVDb2hqKFHNYLxgtk8NURxZ3IZwD3F6NtxbXZQCnnSi1Lkx+IDohdPlFp222wVALIheZJQSEg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "color-convert": "^2.0.1"
      },
      "engines": {
        "node": ">=8"
      },
      "funding": {
        "url": "https://github.com/chalk/ansi-styles?sponsor=1"
      }
    },
    "node_modules/argparse": {
      "version": "2.0.1",
      "resolved": "https://registry.npmjs.org/argparse/-/argparse-2.0.1.tgz",
      "integrity": "sha512-8+9WqebbFzpX9OR+Wa6O29asIogeRMzcGtAINdpMHHyAg10f05aSFVBbcEqGf/PXw1EjAZ+q2/bEBg3DvurK3Q==",
      "dev": true,
      "license": "Python-2.0"
    },
    "node_modules/aria-query": {
      "version": "5.3.0",
      "resolved": "https://registry.npmjs.org/aria-query/-/aria-query-5.3.0.tgz",
      "integrity": "sha512-b0P0sZPKtyu8HkeRAfCq0IfURZK+SuwMjY1UXGBU27wpAiTwQAIlq56IbIO+ytk/JjS1fMR14ee5WBBfKi5J6A==",
      "dev": true,
      "license": "Apache-2.0",
      "dependencies": {
        "dequal": "^2.0.3"
      }
    },
    "node_modules/assertion-error": {
      "version": "2.0.1",
      "resolved": "https://registry.npmjs.org/assertion-error/-/assertion-error-2.0.1.tgz",
      "integrity": "sha512-Izi8RQcffqCeNVgFigKli1ssklIbpHnCYc6AknXGYoB6grJqyeby7jv12JUQgmTAnIDnbck1uxksT4dzN3PWBA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/balanced-match": {
      "version": "1.0.2",
      "resolved": "https://registry.npmjs.org/balanced-match/-/balanced-match-1.0.2.tgz",
      "integrity": "sha512-3oSeUO0TMV67hN1AmbXsK4yaqU7tjiHlbxRDZOpH0KW9+CeX4bRAaX0Anxt0tx2MrpRpWwQaPwIlISEJhYU5Pw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/brace-expansion": {
      "version": "1.1.22",
      "resolved": "https://registry.npmjs.org/brace-expansion/-/brace-expansion-1.1.22.tgz",
      "integrity": "sha512-CKLDTuSsN0+r1ThM0WkzzBI7dnPI6xEGfa/JnVYIK9JNBA1N1NyPwXVHor//NKD/y3sDxp764sZdLhFK7pH8XQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "balanced-match": "^1.0.0",
        "concat-map": "0.0.1"
      }
    },
    "node_modules/callsites": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/callsites/-/callsites-3.1.0.tgz",
      "integrity": "sha512-P8BjAsXvZS+VIDUI11hHCQEv74YT67YUi5JJFNWIqL235sBmjX4+qx9Muvls5ivyNENctx46xQLQ3aTuE7ssaQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/chai": {
      "version": "6.3.0",
      "resolved": "https://registry.npmjs.org/chai/-/chai-6.3.0.tgz",
      "integrity": "sha512-XWAtwJ6OHO+tj0EKCs0Y2UamnyOxseZWltU4x2U2wh8g4AigdjwvtUjvLP2tqkA/avxHEtzxNaqGq/YGNwckKg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/chalk": {
      "version": "4.1.2",
      "resolved": "https://registry.npmjs.org/chalk/-/chalk-4.1.2.tgz",
      "integrity": "sha512-oKnbhFyRIXpUuez8iBMmyEa4nbj4IOQyuhc/wy9kY7/WVPcwIO9VA668Pu8RkO7+0G76SLROeyw9CpQ061i4mA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ansi-styles": "^4.1.0",
        "supports-color": "^7.1.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/chalk/chalk?sponsor=1"
      }
    },
    "node_modules/color-convert": {
      "version": "2.0.1",
      "resolved": "https://registry.npmjs.org/color-convert/-/color-convert-2.0.1.tgz",
      "integrity": "sha512-RRECPsj7iu/xb5oKYcsFHSppFNnsj/52OVTRKb4zP5onXwVF3zVmmToNcOfGC+CRDpfK/U584fMg38ZHCaElKQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "color-name": "~1.1.4"
      },
      "engines": {
        "node": ">=7.0.0"
      }
    },
    "node_modules/color-name": {
      "version": "1.1.4",
      "resolved": "https://registry.npmjs.org/color-name/-/color-name-1.1.4.tgz",
      "integrity": "sha512-dOy+3AuW3a2wNbZHIuMZpTcgjGuLU/uBL/ubcZF9OXbDo8ff4O8yVp5Bf0efS8uEoYo5q4Fx7dY9OgQGXgAsQA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/concat-map": {
      "version": "0.0.1",
      "resolved": "https://registry.npmjs.org/concat-map/-/concat-map-0.0.1.tgz",
      "integrity": "sha512-/Srv4dswyQNBfohGpz9o6Yb3Gz3SrUDqBH5rTuhGR7ahtlbYKnVxw2bCFMRljaA7EXHaXZ8wsHdodFvbkhKmqg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/cookie": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/cookie/-/cookie-1.1.1.tgz",
      "integrity": "sha512-ei8Aos7ja0weRpFzJnEA9UHJ/7XQmqglbRwnf2ATjcB9Wq874VKH9kfjjirM6UhU2/E5fFYadylyhFldcqSidQ==",
      "license": "MIT",
      "engines": {
        "node": ">=18"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/express"
      }
    },
    "node_modules/cross-spawn": {
      "version": "7.0.6",
      "resolved": "https://registry.npmjs.org/cross-spawn/-/cross-spawn-7.0.6.tgz",
      "integrity": "sha512-uV2QOWP2nWzsy2aMp8aRibhi9dlzF5Hgh5SHaB9OiTGEyDTiJJyx0uy51QXdyWbtAHNua4XJzUKca3OzKUd3vA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "path-key": "^3.1.0",
        "shebang-command": "^2.0.0",
        "which": "^2.0.1"
      },
      "engines": {
        "node": ">= 8"
      }
    },
    "node_modules/css.escape": {
      "version": "1.5.1",
      "resolved": "https://registry.npmjs.org/css.escape/-/css.escape-1.5.1.tgz",
      "integrity": "sha512-YUifsXXuknHlUsmlgyY0PKzgPOr7/FjCePfHNt0jxm83wHZi44VDMQ7/fGNkjY3/jV1MC+1CmZbaHzugyeRtpg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/cssstyle": {
      "version": "4.6.0",
      "resolved": "https://registry.npmjs.org/cssstyle/-/cssstyle-4.6.0.tgz",
      "integrity": "sha512-2z+rWdzbbSZv6/rhtvzvqeZQHrBaqgogqt85sqFNbabZOuFbCVFb8kPeEtZjiKkbrm395irpNKiYeFeLiQnFPg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@asamuzakjp/css-color": "^3.2.0",
        "rrweb-cssom": "^0.8.0"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/data-urls": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/data-urls/-/data-urls-5.0.0.tgz",
      "integrity": "sha512-ZYP5VBHshaDAiVZxjbRVcFJpc+4xGgT0bK3vzy1HLN8jTO975HEbuYzZJcHoQEY5K1a0z8YayJkyVETa08eNTg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "whatwg-mimetype": "^4.0.0",
        "whatwg-url": "^14.0.0"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/debug": {
      "version": "4.4.3",
      "resolved": "https://registry.npmjs.org/debug/-/debug-4.4.3.tgz",
      "integrity": "sha512-RGwwWnwQvkVfavKVt22FGLw+xYSdzARwm0ru6DhTVA3umU5hZc28V3kO4stgYryrTlLpuvgI9GiijltAjNbcqA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ms": "^2.1.3"
      },
      "engines": {
        "node": ">=6.0"
      },
      "peerDependenciesMeta": {
        "supports-color": {
          "optional": true
        }
      }
    },
    "node_modules/decimal.js": {
      "version": "10.6.0",
      "resolved": "https://registry.npmjs.org/decimal.js/-/decimal.js-10.6.0.tgz",
      "integrity": "sha512-YpgQiITW3JXGntzdUmyUR1V812Hn8T1YVXhCu+wO3OpS4eU9l4YdD3qjyiKdV6mvV29zapkMeD390UVEf2lkUg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/deep-is": {
      "version": "0.1.4",
      "resolved": "https://registry.npmjs.org/deep-is/-/deep-is-0.1.4.tgz",
      "integrity": "sha512-oIPzksmTg4/MriiaYGO+okXDT7ztn/w3Eptv/+gSIdMdKsJo0u4CfYNFJPy+4SKMuCqGw2wxnA+URMg3t8a/bQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/dequal": {
      "version": "2.0.3",
      "resolved": "https://registry.npmjs.org/dequal/-/dequal-2.0.3.tgz",
      "integrity": "sha512-0je+qPKHEMohvfRTCEo3CrPG6cAzAYgmzKyxRiYSSDkS6eGJdyVJm7WaYA5ECaAD9wLB2T4EEeymA5aFVcYXCA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/detect-libc": {
      "version": "2.1.2",
      "resolved": "https://registry.npmjs.org/detect-libc/-/detect-libc-2.1.2.tgz",
      "integrity": "sha512-Btj2BOOO83o3WyH59e8MgXsxEQVcarkUOpEYrubB0urwnN10yQ364rsiByU11nZlqWYZm05i/of7io4mzihBtQ==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/dom-accessibility-api": {
      "version": "0.5.16",
      "resolved": "https://registry.npmjs.org/dom-accessibility-api/-/dom-accessibility-api-0.5.16.tgz",
      "integrity": "sha512-X7BJ2yElsnOJ30pZF4uIIDfBEVgF4XEBxL9Bxhy6dnrm5hkzqmsWHGTiHqRiITNhMyFLyAiWndIJP7Z1NTteDg==",
      "dev": true,
      "license": "MIT",
      "peer": true
    },
    "node_modules/entities": {
      "version": "6.0.1",
      "resolved": "https://registry.npmjs.org/entities/-/entities-6.0.1.tgz",
      "integrity": "sha512-aN97NXWF6AWBTahfVOIrB/NShkzi5H7F9r1s9mD3cDj4Ko5f2qhhVoYMibXF7GlLveb/D2ioWay8lxI97Ven3g==",
      "dev": true,
      "license": "BSD-2-Clause",
      "engines": {
        "node": ">=0.12"
      },
      "funding": {
        "url": "https://github.com/fb55/entities?sponsor=1"
      }
    },
    "node_modules/es-module-lexer": {
      "version": "2.3.2",
      "resolved": "https://registry.npmjs.org/es-module-lexer/-/es-module-lexer-2.3.2.tgz",
      "integrity": "sha512-poHGpORABojJJucnV9KbOavETW8lBVnphkW77ER5/BQ5Fz7oXSoCNek7IH3vR5nRjdsEz926ibFYX8KtLQmdyw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/escape-string-regexp": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/escape-string-regexp/-/escape-string-regexp-4.0.0.tgz",
      "integrity": "sha512-TtpcNJ3XAzx3Gq8sWRzJaVajRs0uVxA2YAkdb1jm2YkPz4G6egUFAyA3n5vtEIZefPk5Wa4UXbKuS5fKkJWdgA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/eslint": {
      "version": "9.39.5",
      "resolved": "https://registry.npmjs.org/eslint/-/eslint-9.39.5.tgz",
      "integrity": "sha512-DgZS62aPLXKlnxILS/AYCoRvHaZeXceIzlXPkkGGzJWSow1aEk0lbTlxUSlyjC8jcaKxAdOnTDz+o1JFSBsyjw==",
      "deprecated": "This version is no longer supported. Please see https://eslint.org/version-support for other options.",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@eslint-community/eslint-utils": "^4.8.0",
        "@eslint-community/regexpp": "^4.12.1",
        "@eslint/config-array": "^0.21.2",
        "@eslint/config-helpers": "^0.4.2",
        "@eslint/core": "^0.17.0",
        "@eslint/eslintrc": "^3.3.6",
        "@eslint/js": "9.39.5",
        "@eslint/plugin-kit": "^0.4.1",
        "@humanfs/node": "^0.16.6",
        "@humanwhocodes/module-importer": "^1.0.1",
        "@humanwhocodes/retry": "^0.4.2",
        "@types/estree": "^1.0.6",
        "ajv": "^6.14.0",
        "chalk": "^4.0.0",
        "cross-spawn": "^7.0.6",
        "debug": "^4.3.2",
        "escape-string-regexp": "^4.0.0",
        "eslint-scope": "^8.4.0",
        "eslint-visitor-keys": "^4.2.1",
        "espree": "^10.4.0",
        "esquery": "^1.5.0",
        "esutils": "^2.0.2",
        "fast-deep-equal": "^3.1.3",
        "file-entry-cache": "^8.0.0",
        "find-up": "^5.0.0",
        "glob-parent": "^6.0.2",
        "ignore": "^5.2.0",
        "imurmurhash": "^0.1.4",
        "is-glob": "^4.0.0",
        "json-stable-stringify-without-jsonify": "^1.0.1",
        "lodash.merge": "^4.6.2",
        "minimatch": "^3.1.5",
        "natural-compare": "^1.4.0",
        "optionator": "^0.9.3"
      },
      "bin": {
        "eslint": "bin/eslint.js"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      },
      "funding": {
        "url": "https://eslint.org/donate"
      },
      "peerDependencies": {
        "jiti": "*"
      },
      "peerDependenciesMeta": {
        "jiti": {
          "optional": true
        }
      }
    },
    "node_modules/eslint-plugin-react-hooks": {
      "version": "5.2.0",
      "resolved": "https://registry.npmjs.org/eslint-plugin-react-hooks/-/eslint-plugin-react-hooks-5.2.0.tgz",
      "integrity": "sha512-+f15FfK64YQwZdJNELETdn5ibXEUQmW1DZL6KXhNnc2heoy/sg9VJJeT7n8TlMWouzWqSWavFkIhHyIbIAEapg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "peerDependencies": {
        "eslint": "^3.0.0 || ^4.0.0 || ^5.0.0 || ^6.0.0 || ^7.0.0 || ^8.0.0-0 || ^9.0.0"
      }
    },
    "node_modules/eslint-plugin-react-refresh": {
      "version": "0.4.26",
      "resolved": "https://registry.npmjs.org/eslint-plugin-react-refresh/-/eslint-plugin-react-refresh-0.4.26.tgz",
      "integrity": "sha512-1RETEylht2O6FM/MvgnyvT+8K21wLqDNg4qD51Zj3guhjt433XbnnkVttHMyaVyAFD03QSV4LPS5iE3VQmO7XQ==",
      "dev": true,
      "license": "MIT",
      "peerDependencies": {
        "eslint": ">=8.40"
      }
    },
    "node_modules/eslint-scope": {
      "version": "8.4.0",
      "resolved": "https://registry.npmjs.org/eslint-scope/-/eslint-scope-8.4.0.tgz",
      "integrity": "sha512-sNXOfKCn74rt8RICKMvJS7XKV/Xk9kA7DyJr8mJik3S7Cwgy3qlkkmyS2uQB3jiJg6VNdZd/pDBJu0nvG2NlTg==",
      "dev": true,
      "license": "BSD-2-Clause",
      "dependencies": {
        "esrecurse": "^4.3.0",
        "estraverse": "^5.2.0"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      },
      "funding": {
        "url": "https://opencollective.com/eslint"
      }
    },
    "node_modules/eslint-visitor-keys": {
      "version": "4.2.1",
      "resolved": "https://registry.npmjs.org/eslint-visitor-keys/-/eslint-visitor-keys-4.2.1.tgz",
      "integrity": "sha512-Uhdk5sfqcee/9H/rCOJikYz67o0a2Tw2hGRPOG2Y1R2dg7brRe1uG0yaNQDHu+TO/uQPF/5eCapvYSmHUjt7JQ==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      },
      "funding": {
        "url": "https://opencollective.com/eslint"
      }
    },
    "node_modules/espree": {
      "version": "10.4.0",
      "resolved": "https://registry.npmjs.org/espree/-/espree-10.4.0.tgz",
      "integrity": "sha512-j6PAQ2uUr79PZhBjP5C5fhl8e39FmRnOjsD5lGnWrFU8i2G776tBK7+nP8KuQUTTyAZUwfQqXAgrVH5MbH9CYQ==",
      "dev": true,
      "license": "BSD-2-Clause",
      "dependencies": {
        "acorn": "^8.15.0",
        "acorn-jsx": "^5.3.2",
        "eslint-visitor-keys": "^4.2.1"
      },
      "engines": {
        "node": "^18.18.0 || ^20.9.0 || >=21.1.0"
      },
      "funding": {
        "url": "https://opencollective.com/eslint"
      }
    },
    "node_modules/esquery": {
      "version": "1.7.0",
      "resolved": "https://registry.npmjs.org/esquery/-/esquery-1.7.0.tgz",
      "integrity": "sha512-Ap6G0WQwcU/LHsvLwON1fAQX9Zp0A2Y6Y/cJBl9r/JbW90Zyg4/zbG6zzKa2OTALELarYHmKu0GhpM5EO+7T0g==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "estraverse": "^5.1.0"
      },
      "engines": {
        "node": ">=0.10"
      }
    },
    "node_modules/esrecurse": {
      "version": "4.3.0",
      "resolved": "https://registry.npmjs.org/esrecurse/-/esrecurse-4.3.0.tgz",
      "integrity": "sha512-KmfKL3b6G+RXvP8N1vr3Tq1kL/oCFgn2NYXEtqP8/L3pKapUA4G8cFVaoF3SU323CD4XypR/ffioHmkti6/Tag==",
      "dev": true,
      "license": "BSD-2-Clause",
      "dependencies": {
        "estraverse": "^5.2.0"
      },
      "engines": {
        "node": ">=4.0"
      }
    },
    "node_modules/estraverse": {
      "version": "5.3.0",
      "resolved": "https://registry.npmjs.org/estraverse/-/estraverse-5.3.0.tgz",
      "integrity": "sha512-MMdARuVEQziNTeJD8DgMqmhwR11BRQ/cBP+pLtYdSTnf3MIO8fFeiINEbX36ZdNlfU/7A9f3gUw49B3oQsvwBA==",
      "dev": true,
      "license": "BSD-2-Clause",
      "engines": {
        "node": ">=4.0"
      }
    },
    "node_modules/estree-walker": {
      "version": "3.0.3",
      "resolved": "https://registry.npmjs.org/estree-walker/-/estree-walker-3.0.3.tgz",
      "integrity": "sha512-7RUKfXgSMMkzt6ZuXmqapOurLGPPfgj6l9uRZ7lRGolvk0y2yocc35LdcxKC5PQZdn2DMqioAQ2NoWcrTKmm6g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/estree": "^1.0.0"
      }
    },
    "node_modules/esutils": {
      "version": "2.0.3",
      "resolved": "https://registry.npmjs.org/esutils/-/esutils-2.0.3.tgz",
      "integrity": "sha512-kVscqXk4OCp68SZ0dkgEKVi6/8ij300KBWTJq32P/dYeWTSwK41WyTxalN1eRmA5Z9UU/LX9D7FWSmV9SAYx6g==",
      "dev": true,
      "license": "BSD-2-Clause",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/expect-type": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/expect-type/-/expect-type-1.4.0.tgz",
      "integrity": "sha512-KfYbmpRm0VbLjEvVa9yGwCi9GI34xvi7A/HXYWQO65CSD2u3MczUJSuwXKFIxlGsgBQizV9q5J9NHj4VG0n+pA==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=12.0.0"
      }
    },
    "node_modules/fast-deep-equal": {
      "version": "3.1.3",
      "resolved": "https://registry.npmjs.org/fast-deep-equal/-/fast-deep-equal-3.1.3.tgz",
      "integrity": "sha512-f3qQ9oQy9j2AhBe/H9VC91wLmKBCCU/gDOnKNAYG5hswO7BLKj09Hc5HYNz9cGI++xlpDCIgDaitVs03ATR84Q==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/fast-json-stable-stringify": {
      "version": "2.1.0",
      "resolved": "https://registry.npmjs.org/fast-json-stable-stringify/-/fast-json-stable-stringify-2.1.0.tgz",
      "integrity": "sha512-lhd/wF+Lk98HZoTCtlVraHtfh5XYijIjalXck7saUtuanSDyLMxnHhSXEDJqHxD7msR8D0uCmqlkwjCV8xvwHw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/fast-levenshtein": {
      "version": "2.0.6",
      "resolved": "https://registry.npmjs.org/fast-levenshtein/-/fast-levenshtein-2.0.6.tgz",
      "integrity": "sha512-DCXu6Ifhqcks7TZKY3Hxp3y6qphY5SJZmrWMDrKcERSOXWQdMhU9Ig/PYrzyw/ul9jOIyh0N4M0tbC5hodg8dw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/fdir": {
      "version": "6.5.0",
      "resolved": "https://registry.npmjs.org/fdir/-/fdir-6.5.0.tgz",
      "integrity": "sha512-tIbYtZbucOs0BRGqPJkshJUYdL+SDH7dVM8gjy+ERp3WAUjLEFJE+02kanyHtwjWOnwrKYBiwAmM0p4kLJAnXg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12.0.0"
      },
      "peerDependencies": {
        "picomatch": "^3 || ^4"
      },
      "peerDependenciesMeta": {
        "picomatch": {
          "optional": true
        }
      }
    },
    "node_modules/file-entry-cache": {
      "version": "8.0.0",
      "resolved": "https://registry.npmjs.org/file-entry-cache/-/file-entry-cache-8.0.0.tgz",
      "integrity": "sha512-XXTUwCvisa5oacNGRP9SfNtYBNAMi+RPwBFmblZEF7N7swHYQS6/Zfk7SRwx4D5j3CH211YNRco1DEMNVfZCnQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "flat-cache": "^4.0.0"
      },
      "engines": {
        "node": ">=16.0.0"
      }
    },
    "node_modules/find-up": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/find-up/-/find-up-5.0.0.tgz",
      "integrity": "sha512-78/PXT1wlLLDgTzDs7sjq9hzz0vXD+zn+7wypEe4fXQxCmdmqfGsEPQxmiCSQI3ajFV91bVSsvNtrJRiW6nGng==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "locate-path": "^6.0.0",
        "path-exists": "^4.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/flat-cache": {
      "version": "4.0.1",
      "resolved": "https://registry.npmjs.org/flat-cache/-/flat-cache-4.0.1.tgz",
      "integrity": "sha512-f7ccFPK3SXFHpx15UIGyRJ/FJQctuKZ0zVuN3frBo4HnK3cay9VEW0R6yPYFHC0AgqhukPzKjq22t5DmAyqGyw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "flatted": "^3.2.9",
        "keyv": "^4.5.4"
      },
      "engines": {
        "node": ">=16"
      }
    },
    "node_modules/flatted": {
      "version": "3.4.4",
      "resolved": "https://registry.npmjs.org/flatted/-/flatted-3.4.4.tgz",
      "integrity": "sha512-5+ybhBZANEJxaH3X5evAFatUxLfEHSr7n6kYJ+1Qd0mUqr4eu9gIf6GDbWHf8RJijHrjjO8G+la14SlL2SeS1Q==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/fsevents": {
      "version": "2.3.3",
      "resolved": "https://registry.npmjs.org/fsevents/-/fsevents-2.3.3.tgz",
      "integrity": "sha512-5xoDfX+fL7faATnagmWPpbFtwh/R77WmMMqqHGS65C3vvB0YHrgF+B1YmZ3441tMj5n63k0212XNoJwzlhffQw==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": "^8.16.0 || ^10.6.0 || >=11.0.0"
      }
    },
    "node_modules/glob-parent": {
      "version": "6.0.2",
      "resolved": "https://registry.npmjs.org/glob-parent/-/glob-parent-6.0.2.tgz",
      "integrity": "sha512-XxwI8EOhVQgWp6iDL+3b0r86f4d6AX6zSU55HfB4ydCEuXLXc5FcYeOu+nnGftS4TEju/11rt4KJPTMgbfmv4A==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "is-glob": "^4.0.3"
      },
      "engines": {
        "node": ">=10.13.0"
      }
    },
    "node_modules/globals": {
      "version": "15.15.0",
      "resolved": "https://registry.npmjs.org/globals/-/globals-15.15.0.tgz",
      "integrity": "sha512-7ACyT3wmyp3I61S4fG682L0VA2RGD9otkqGJIwNUMF1SWUombIIk+af1unuDYgMm082aHYwD+mzJvv9Iu8dsgg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=18"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/has-flag": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/has-flag/-/has-flag-4.0.0.tgz",
      "integrity": "sha512-EykJT/Q1KjTWctppgIAgfSO0tKVuZUjhgMr17kqTumMl6Afv3EISleU7qZUzoXDFTAHTDC4NOoG/ZxU3EvlMPQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/html-encoding-sniffer": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/html-encoding-sniffer/-/html-encoding-sniffer-4.0.0.tgz",
      "integrity": "sha512-Y22oTqIU4uuPgEemfz7NDJz6OeKf12Lsu+QC+s3BVpda64lTiMYCyGwg5ki4vFxkMwQdeZDl2adZoqUgdFuTgQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "whatwg-encoding": "^3.1.1"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/http-proxy-agent": {
      "version": "7.0.2",
      "resolved": "https://registry.npmjs.org/http-proxy-agent/-/http-proxy-agent-7.0.2.tgz",
      "integrity": "sha512-T1gkAiYYDWYx3V5Bmyu7HcfcvL7mUrTWiM6yOfa3PIphViJ/gFPbvidQ+veqSOHci/PxBcDabeUNCzpOODJZig==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "agent-base": "^7.1.0",
        "debug": "^4.3.4"
      },
      "engines": {
        "node": ">= 14"
      }
    },
    "node_modules/https-proxy-agent": {
      "version": "7.0.6",
      "resolved": "https://registry.npmjs.org/https-proxy-agent/-/https-proxy-agent-7.0.6.tgz",
      "integrity": "sha512-vK9P5/iUfdl95AI+JVyUuIcVtd4ofvtrOr3HNtM2yxC9bnMbEdp3x01OhQNnjb8IJYi38VlTE3mBXwcfvywuSw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "agent-base": "^7.1.2",
        "debug": "4"
      },
      "engines": {
        "node": ">= 14"
      }
    },
    "node_modules/iconv-lite": {
      "version": "0.6.3",
      "resolved": "https://registry.npmjs.org/iconv-lite/-/iconv-lite-0.6.3.tgz",
      "integrity": "sha512-4fCk79wshMdzMp2rH06qWrJE4iolqLhCUH+OiuIgU++RB0+94NlDL81atO7GX55uUKueo0txHNtvEyI6D7WdMw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "safer-buffer": ">= 2.1.2 < 3.0.0"
      },
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/ignore": {
      "version": "5.3.2",
      "resolved": "https://registry.npmjs.org/ignore/-/ignore-5.3.2.tgz",
      "integrity": "sha512-hsBTNUqQTDwkWtcdYI2i06Y/nUBEsNEDJKjWdigLvegy8kDuJAS8uRlpkkcQpyEXL0Z/pjDy5HBmMjRCJ2gq+g==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 4"
      }
    },
    "node_modules/import-fresh": {
      "version": "3.3.1",
      "resolved": "https://registry.npmjs.org/import-fresh/-/import-fresh-3.3.1.tgz",
      "integrity": "sha512-TR3KfrTZTYLPB6jUjfx6MF9WcWrHL9su5TObK4ZkYgBdWKPOFoSoQIdEuTuR82pmtxH2spWG9h6etwfr1pLBqQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "parent-module": "^1.0.0",
        "resolve-from": "^4.0.0"
      },
      "engines": {
        "node": ">=6"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/imurmurhash": {
      "version": "0.1.4",
      "resolved": "https://registry.npmjs.org/imurmurhash/-/imurmurhash-0.1.4.tgz",
      "integrity": "sha512-JmXMZ6wuvDmLiHEml9ykzqO6lwFbof0GG4IkcGaENdCRDDmMVnny7s5HsIgHCbaq0w2MyPhDqkhTUgS2LU2PHA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.8.19"
      }
    },
    "node_modules/indent-string": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/indent-string/-/indent-string-4.0.0.tgz",
      "integrity": "sha512-EdDDZu4A2OyIK7Lr/2zG+w5jmbuk1DVBnEwREQvBzspBJkCEbRa8GxU1lghYcaGJCnRWibjDXlq779X1/y5xwg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/is-extglob": {
      "version": "2.1.1",
      "resolved": "https://registry.npmjs.org/is-extglob/-/is-extglob-2.1.1.tgz",
      "integrity": "sha512-SbKbANkN603Vi4jEZv49LeVJMn4yGwsbzZworEoyEiutsN3nJYdbO36zfhGJ6QEDpOZIFkDtnq5JRxmvl3jsoQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/is-glob": {
      "version": "4.0.3",
      "resolved": "https://registry.npmjs.org/is-glob/-/is-glob-4.0.3.tgz",
      "integrity": "sha512-xelSayHH36ZgE7ZWhli7pW34hNbNl8Ojv5KVmkJD4hBdD3th8Tfk9vYasLM+mXWOZhFkgZfxhLSnrwRr4elSSg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "is-extglob": "^2.1.1"
      },
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/is-potential-custom-element-name": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/is-potential-custom-element-name/-/is-potential-custom-element-name-1.0.1.tgz",
      "integrity": "sha512-bCYeRA2rVibKZd+s2625gGnGF/t7DSqDs4dP7CrLA1m7jKWz6pps0LpYLJN8Q64HtmPKJ1hrN3nzPNKFEKOUiQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/isexe": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/isexe/-/isexe-2.0.0.tgz",
      "integrity": "sha512-RHxMLp9lnKHGHRng9QFhRCMbYAcVpn69smSGcq3f36xjgVVWThj4qqLbTLlq7Ssj8B+fIQ1EuCEGI2lKsyQeIw==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/js-tokens": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/js-tokens/-/js-tokens-4.0.0.tgz",
      "integrity": "sha512-RdJUflcE3cUzKiMqQgsCu06FPu9UdIJO0beYbPhHN4k6apgJtifcoCtT9bcxOpYBtpD2kCM6Sbzg4CausW/PKQ==",
      "dev": true,
      "license": "MIT",
      "peer": true
    },
    "node_modules/js-yaml": {
      "version": "4.3.2",
      "resolved": "https://registry.npmjs.org/js-yaml/-/js-yaml-4.3.2.tgz",
      "integrity": "sha512-SFNOvSJ+Dgf/9An904Yx+CgSlIPCkIpao4qo51lpee25TIRejdH3rhR4EZMGoNx3/TP3O+wzWuiTFl4sqbltzA==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/puzrin"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/nodeca"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "argparse": "^2.0.1"
      },
      "bin": {
        "js-yaml": "bin/js-yaml.js"
      }
    },
    "node_modules/jsdom": {
      "version": "26.1.0",
      "resolved": "https://registry.npmjs.org/jsdom/-/jsdom-26.1.0.tgz",
      "integrity": "sha512-Cvc9WUhxSMEo4McES3P7oK3QaXldCfNWp7pl2NNeiIFlCoLr3kfq9kb1fxftiwk1FLV7CvpvDfonxtzUDeSOPg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "cssstyle": "^4.2.1",
        "data-urls": "^5.0.0",
        "decimal.js": "^10.5.0",
        "html-encoding-sniffer": "^4.0.0",
        "http-proxy-agent": "^7.0.2",
        "https-proxy-agent": "^7.0.6",
        "is-potential-custom-element-name": "^1.0.1",
        "nwsapi": "^2.2.16",
        "parse5": "^7.2.1",
        "rrweb-cssom": "^0.8.0",
        "saxes": "^6.0.0",
        "symbol-tree": "^3.2.4",
        "tough-cookie": "^5.1.1",
        "w3c-xmlserializer": "^5.0.0",
        "webidl-conversions": "^7.0.0",
        "whatwg-encoding": "^3.1.1",
        "whatwg-mimetype": "^4.0.0",
        "whatwg-url": "^14.1.1",
        "ws": "^8.18.0",
        "xml-name-validator": "^5.0.0"
      },
      "engines": {
        "node": ">=18"
      },
      "peerDependencies": {
        "canvas": "^3.0.0"
      },
      "peerDependenciesMeta": {
        "canvas": {
          "optional": true
        }
      }
    },
    "node_modules/json-buffer": {
      "version": "3.0.1",
      "resolved": "https://registry.npmjs.org/json-buffer/-/json-buffer-3.0.1.tgz",
      "integrity": "sha512-4bV5BfR2mqfQTJm+V5tPPdf+ZpuhiIvTuAB5g8kcrXOZpTT/QwwVRWBywX1ozr6lEuPdbHxwaJlm9G6mI2sfSQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/json-schema-traverse": {
      "version": "0.4.1",
      "resolved": "https://registry.npmjs.org/json-schema-traverse/-/json-schema-traverse-0.4.1.tgz",
      "integrity": "sha512-xbbCH5dCYU5T8LcEhhuh7HJ88HXuW3qsI3Y0zOZFKfZEHcpWiHU/Jxzk629Brsab/mMiHQti9wMP+845RPe3Vg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/json-stable-stringify-without-jsonify": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/json-stable-stringify-without-jsonify/-/json-stable-stringify-without-jsonify-1.0.1.tgz",
      "integrity": "sha512-Bdboy+l7tA3OGW6FjyFHWkP5LuByj1Tk33Ljyq0axyzdk9//JSi2u3fP1QSmd1KNwq6VOKYGlAu87CisVir6Pw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/keyv": {
      "version": "4.5.4",
      "resolved": "https://registry.npmjs.org/keyv/-/keyv-4.5.4.tgz",
      "integrity": "sha512-oxVHkHR/EJf2CNXnWxRLW6mg7JyCCUcG0DtEGmL2ctUo1PNTin1PUil+r/+4r5MpVgC/fn1kjsx7mjSujKqIpw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "json-buffer": "3.0.1"
      }
    },
    "node_modules/levn": {
      "version": "0.4.1",
      "resolved": "https://registry.npmjs.org/levn/-/levn-0.4.1.tgz",
      "integrity": "sha512-+bT2uH4E5LGE7h/n3evcS/sQlJXCpIp6ym8OWJ5eV6+67Dsql/LaaT7qJBAt2rzfoa/5QBGBhxDix1dMt2kQKQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "prelude-ls": "^1.2.1",
        "type-check": "~0.4.0"
      },
      "engines": {
        "node": ">= 0.8.0"
      }
    },
    "node_modules/lightningcss": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss/-/lightningcss-1.33.0.tgz",
      "integrity": "sha512-WkUDrojuJs0xkgGf2udWxa3yGBRxPtxUkB79i6aCZLRgc7PM8fZe9TosfPDcvEpQZbuFASnHYmRLBLUbmLOIIA==",
      "dev": true,
      "license": "MPL-2.0",
      "dependencies": {
        "detect-libc": "^2.0.3"
      },
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      },
      "optionalDependencies": {
        "lightningcss-android-arm64": "1.33.0",
        "lightningcss-darwin-arm64": "1.33.0",
        "lightningcss-darwin-x64": "1.33.0",
        "lightningcss-freebsd-x64": "1.33.0",
        "lightningcss-linux-arm-gnueabihf": "1.33.0",
        "lightningcss-linux-arm64-gnu": "1.33.0",
        "lightningcss-linux-arm64-musl": "1.33.0",
        "lightningcss-linux-x64-gnu": "1.33.0",
        "lightningcss-linux-x64-musl": "1.33.0",
        "lightningcss-win32-arm64-msvc": "1.33.0",
        "lightningcss-win32-x64-msvc": "1.33.0"
      }
    },
    "node_modules/lightningcss-android-arm64": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-android-arm64/-/lightningcss-android-arm64-1.33.0.tgz",
      "integrity": "sha512-gEpRTalKdosp4Bb8qWtc2iOgE5SeIHlpS1up9bFq2wAyYhl1UdTObYiHe98zEM9SQvSoqQZ1IQD0JNpg3Ml5pg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-darwin-arm64": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-darwin-arm64/-/lightningcss-darwin-arm64-1.33.0.tgz",
      "integrity": "sha512-Sciaz8eenNTKn9b3t7+xr0ipTp9YxKQY4npwQ3mrRuL0BAVHBLyZxofhaKBAVtzmtRZ/zTyo0/to4B1uWG/Djg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-darwin-x64": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-darwin-x64/-/lightningcss-darwin-x64-1.33.0.tgz",
      "integrity": "sha512-Z5UPAxzrjlWNNyGy6i65cJzzvgJ5D3T6wMvs+gWpY9d7qRhANrxqAp6LhxIgZhWEw18RfJTGcRxjuLIBr+m8XQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-freebsd-x64": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-freebsd-x64/-/lightningcss-freebsd-x64-1.33.0.tgz",
      "integrity": "sha512-QQM/Ti/hQajJwCY+RiWuCZ9sdtI/XQk7nDK5vC8kkdwixezOlDgvDx7+RT+QjK6FcFT4MpsuoBnHIo/O3StRRg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-arm-gnueabihf": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-arm-gnueabihf/-/lightningcss-linux-arm-gnueabihf-1.33.0.tgz",
      "integrity": "sha512-N7FVBe6iS24MlM6R/4RBTxGhQheZGs7tiQ9U32UtF75NzP5Q7xWPRqLBCKxlRQRk3rY1jCIPLzx7WzOhuUIRLQ==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-arm64-gnu": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-arm64-gnu/-/lightningcss-linux-arm64-gnu-1.33.0.tgz",
      "integrity": "sha512-j2v/itmy4HlNxlc6voKXYgBqNi0Ng2LShg4z7GufpEgs05P+2suBVyi9I6YHq5uoVFx9ETin3eCEhLVyXGQnKg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-arm64-musl": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-arm64-musl/-/lightningcss-linux-arm64-musl-1.33.0.tgz",
      "integrity": "sha512-yiO5ROMuYQgXbC60yjZU5CYSFZGKXL0HFATXt9mHJn1+zW55oCtMI9NfcVhYLMFDL7gV7oBPon/EmMMGg2OvtQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-x64-gnu": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-x64-gnu/-/lightningcss-linux-x64-gnu-1.33.0.tgz",
      "integrity": "sha512-ar+Ju7LmcN0Jo4FpL4hpFybwNG9/3A/Br5KW2n2jyODg3MEZXaDYADdemoNS+BDNfMgKvylJLj4S5tyRActuAg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-x64-musl": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-x64-musl/-/lightningcss-linux-x64-musl-1.33.0.tgz",
      "integrity": "sha512-RYiYbkokw0trfKqqzfF55lginwEPrD3OJDfTuJzFs1MK6iFnDenaz1fqLLtX4ITG3OktJQXOeTaw1awrBAlZPw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-win32-arm64-msvc": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-win32-arm64-msvc/-/lightningcss-win32-arm64-msvc-1.33.0.tgz",
      "integrity": "sha512-1K+MPfLSFVpphzpdbfkhlWk6wBrTObBzS2T6db10PNOZgR9GoVsAWzwNyuhUYYbTp23j+4RrncfujZ4uAzXvwA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-win32-x64-msvc": {
      "version": "1.33.0",
      "resolved": "https://registry.npmjs.org/lightningcss-win32-x64-msvc/-/lightningcss-win32-x64-msvc-1.33.0.tgz",
      "integrity": "sha512-OlEICDx/Xl0FqSp4bry8zFnCvGpig3Gl4gCquvYwHuqJKEC1+n9NgDniFvqHGmMv1ZkqDJrDqKKSykTDX+ehuA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/locate-path": {
      "version": "6.0.0",
      "resolved": "https://registry.npmjs.org/locate-path/-/locate-path-6.0.0.tgz",
      "integrity": "sha512-iPZK6eYjbxRu3uB4/WZ3EsEIMJFMqAoopl3R+zuq0UjcAm/MO6KCweDgPfP3elTztoKP3KtnVHxTn2NHBSDVUw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "p-locate": "^5.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/lodash.merge": {
      "version": "4.6.2",
      "resolved": "https://registry.npmjs.org/lodash.merge/-/lodash.merge-4.6.2.tgz",
      "integrity": "sha512-0KpjqXRVvrYyCsX1swR/XTK0va6VQkQM6MNo7PqW77ByjAhoARA8EfrP1N4+KlKj8YS0ZUCtRT/YUuhyYDujIQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/lucide-react": {
      "version": "0.468.0",
      "resolved": "https://registry.npmjs.org/lucide-react/-/lucide-react-0.468.0.tgz",
      "integrity": "sha512-6koYRhnM2N0GGZIdXzSeiNwguv1gt/FAjZOiPl76roBi3xKEXa4WmfpxgQwTTL4KipXjefrnf3oV4IsYhi4JFA==",
      "license": "ISC",
      "peerDependencies": {
        "react": "^16.5.1 || ^17.0.0 || ^18.0.0 || ^19.0.0-rc"
      }
    },
    "node_modules/lz-string": {
      "version": "1.5.0",
      "resolved": "https://registry.npmjs.org/lz-string/-/lz-string-1.5.0.tgz",
      "integrity": "sha512-h5bgJWpxJNswbU7qCrV0tIKQCaS3blPDrqKWx+QxzuzL1zGUzij9XCWLrSLsJPu5t+eWA/ycetzYAO5IOMcWAQ==",
      "dev": true,
      "license": "MIT",
      "peer": true,
      "bin": {
        "lz-string": "bin/bin.js"
      }
    },
    "node_modules/magic-string": {
      "version": "1.4.5",
      "resolved": "https://registry.npmjs.org/magic-string/-/magic-string-1.4.5.tgz",
      "integrity": "sha512-oLLC2+YvQUfAa+vxoufE/yc1icb87M9iXIRqAoR/2EhE/8cb3SF/+Gi0c2By1B+5Vz2e2vQtUvHiu1+63Znh+w==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/sourcemap-codec": "^1.6.0"
      }
    },
    "node_modules/min-indent": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/min-indent/-/min-indent-1.0.1.tgz",
      "integrity": "sha512-I9jwMn07Sy/IwOj3zVkVik2JTvgpaykDZEigL6Rx6N9LbMywwUSMtxET+7lVoDLLd3O3IXwJwvuuns8UB/HeAg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=4"
      }
    },
    "node_modules/minimatch": {
      "version": "3.1.5",
      "resolved": "https://registry.npmjs.org/minimatch/-/minimatch-3.1.5.tgz",
      "integrity": "sha512-VgjWUsnnT6n+NUk6eZq77zeFdpW2LWDzP6zFGrCbHXiYNul5Dzqk2HHQ5uFH2DNW5Xbp8+jVzaeNt94ssEEl4w==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "brace-expansion": "^1.1.7"
      },
      "engines": {
        "node": "*"
      }
    },
    "node_modules/ms": {
      "version": "2.1.3",
      "resolved": "https://registry.npmjs.org/ms/-/ms-2.1.3.tgz",
      "integrity": "sha512-6FlzubTLZG3J2a/NVCAleEhjzq5oxgHyaCU9yYXvcLsvoVaHJq/s5xXI6/XXP6tz7R9xAOtHnSO/tXtF3WRTlA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/nanoid": {
      "version": "3.3.20",
      "resolved": "https://registry.npmjs.org/nanoid/-/nanoid-3.3.20.tgz",
      "integrity": "sha512-uKdg2G3GNCKQn9byYOpxbGqrT2fGO5KRt5J/8b3pok8rT6qxGWF6hxMyJiEYtAf+FVyYuD9hRaDqX5uPFYJ4ZQ==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "bin": {
        "nanoid": "bin/nanoid.cjs"
      },
      "engines": {
        "node": "^10 || ^12 || ^13.7 || ^14 || >=15.0.1"
      }
    },
    "node_modules/natural-compare": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/natural-compare/-/natural-compare-1.4.0.tgz",
      "integrity": "sha512-OWND8ei3VtNC9h7V60qff3SVobHr996CTwgxubgyQYEpg290h9J0buyECNNJexkFm5sOajh5G116RYA1c8ZMSw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/nwsapi": {
      "version": "2.2.28",
      "resolved": "https://registry.npmjs.org/nwsapi/-/nwsapi-2.2.28.tgz",
      "integrity": "sha512-IlVB7OS7qrOsVYlpnFIkETjMwT9jwvmocJmmM+GZU/PAB3uGi9Ezd7vcWhWBUnSc0ya4ppmQITOyP1ez9gg8cg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/obug": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/obug/-/obug-3.0.0.tgz",
      "integrity": "sha512-5vvB5+W7ePv+p3uqxi+RcW1XAzLW0/hxt3/4X4Lc4qHudzOhmBiBwOY6DRob4WnanAEGvNcLjF+KNOufrUoEQw==",
      "dev": true,
      "funding": [
        "https://github.com/sponsors/sxzz",
        "https://opencollective.com/debug"
      ],
      "license": "MIT",
      "engines": {
        "node": ">=12.20.0"
      }
    },
    "node_modules/optionator": {
      "version": "0.9.4",
      "resolved": "https://registry.npmjs.org/optionator/-/optionator-0.9.4.tgz",
      "integrity": "sha512-6IpQ7mKUxRcZNLIObR0hz7lxsapSSIYNZJwXPGeF0mTVqGKFIXj1DQcMoT22S3ROcLyY/rz0PWaWZ9ayWmad9g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "deep-is": "^0.1.3",
        "fast-levenshtein": "^2.0.6",
        "levn": "^0.4.1",
        "prelude-ls": "^1.2.1",
        "type-check": "^0.4.0",
        "word-wrap": "^1.2.5"
      },
      "engines": {
        "node": ">= 0.8.0"
      }
    },
    "node_modules/p-limit": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/p-limit/-/p-limit-3.1.0.tgz",
      "integrity": "sha512-TYOanM3wGwNGsZN2cVTYPArw454xnXj5qmWF1bEoAc4+cU/ol7GVh7odevjp1FNHduHc3KZMcFduxU5Xc6uJRQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "yocto-queue": "^0.1.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/p-locate": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/p-locate/-/p-locate-5.0.0.tgz",
      "integrity": "sha512-LaNjtRWUBY++zB5nE/NwcaoMylSPk+S+ZHNB1TzdbMJMny6dynpAGt7X/tl/QYq3TIeE6nxHppbo2LGymrG5Pw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "p-limit": "^3.0.2"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/parent-module": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/parent-module/-/parent-module-1.0.1.tgz",
      "integrity": "sha512-GQ2EWRpQV8/o+Aw8YqtfZZPfNRWZYkbidE9k5rpl/hC3vtHHBfGm2Ifi6qWV+coDGkrUKZAxE3Lot5kcsRlh+g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "callsites": "^3.0.0"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/parse5": {
      "version": "7.3.0",
      "resolved": "https://registry.npmjs.org/parse5/-/parse5-7.3.0.tgz",
      "integrity": "sha512-IInvU7fabl34qmi9gY8XOVxhYyMyuH2xUNpb2q8/Y+7552KlejkRvqvD19nMoUW/uQGGbqNpA6Tufu5FL5BZgw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "entities": "^6.0.0"
      },
      "funding": {
        "url": "https://github.com/inikulin/parse5?sponsor=1"
      }
    },
    "node_modules/path-exists": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/path-exists/-/path-exists-4.0.0.tgz",
      "integrity": "sha512-ak9Qy5Q7jYb2Wwcey5Fpvg2KoAc/ZIhLSLOSBmRmygPsGwkVVt0fZa0qrtMz+m6tJTAHfZQ8FnmB4MG4LWy7/w==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/path-key": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/path-key/-/path-key-3.1.1.tgz",
      "integrity": "sha512-ojmeN0qd+y0jszEtoY48r0Peq5dwMEkIlCOu6Q5f41lfkswXuKtYrhgoTpLnyIcHm24Uhqx+5Tqm2InSwLhE6Q==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/picocolors": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/picocolors/-/picocolors-1.1.1.tgz",
      "integrity": "sha512-xceH2snhtb5M9liqDsmEw56le376mTZkEX/jEb/RxNFyegNul7eNslCXP9FDj/Lcu0X8KEyMceP2ntpaHrDEVA==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/picomatch": {
      "version": "4.0.7",
      "resolved": "https://registry.npmjs.org/picomatch/-/picomatch-4.0.7.tgz",
      "integrity": "sha512-qcJu88Q2IWqJsDD529JKMdwGm/dvInW4HvQnRwiH9JtihJvzGOscDtHE3x1pBKeUOTysQ8kVmLnJ2kJu7yhcGA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/jonschlinkert"
      }
    },
    "node_modules/postcss": {
      "version": "8.5.33",
      "resolved": "https://registry.npmjs.org/postcss/-/postcss-8.5.33.tgz",
      "integrity": "sha512-RVHEU9/Pp1Fnjr/MpAJsZoADukCKhfIi15OunEYiGktIkYLkPVvC1sioWolGDS7XByMTx9m/IGbro0Js13zhnQ==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/postcss/"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/postcss"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "nanoid": "^3.3.20",
        "picocolors": "^1.1.1",
        "source-map-js": "^1.2.2"
      },
      "engines": {
        "node": "^10 || ^12 || >=14"
      }
    },
    "node_modules/prelude-ls": {
      "version": "1.2.1",
      "resolved": "https://registry.npmjs.org/prelude-ls/-/prelude-ls-1.2.1.tgz",
      "integrity": "sha512-vkcDPrRZo1QZLbn5RLGPpg/WmIQ65qoWWhcGKf/b5eplkkarX0m9z8ppCat4mlOqUsWpyNuYgO3VRyrYHSzX5g==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 0.8.0"
      }
    },
    "node_modules/pretty-format": {
      "version": "27.5.1",
      "resolved": "https://registry.npmjs.org/pretty-format/-/pretty-format-27.5.1.tgz",
      "integrity": "sha512-Qb1gy5OrP5+zDf2Bvnzdl3jsTf1qXVMazbvCoKhtKqVs4/YK4ozX4gKQJJVyNe+cajNPn0KoC0MC3FUmaHWEmQ==",
      "dev": true,
      "license": "MIT",
      "peer": true,
      "dependencies": {
        "ansi-regex": "^5.0.1",
        "ansi-styles": "^5.0.0",
        "react-is": "^17.0.1"
      },
      "engines": {
        "node": "^10.13.0 || ^12.13.0 || ^14.15.0 || >=15.0.0"
      }
    },
    "node_modules/pretty-format/node_modules/ansi-styles": {
      "version": "5.2.0",
      "resolved": "https://registry.npmjs.org/ansi-styles/-/ansi-styles-5.2.0.tgz",
      "integrity": "sha512-Cxwpt2SfTzTtXcfOlzGEee8O+c+MmUgGrNiBcXnuWxuFJHe6a5Hz7qwhwe5OgaSYI0IJvkLqWX1ASG+cJOkEiA==",
      "dev": true,
      "license": "MIT",
      "peer": true,
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/chalk/ansi-styles?sponsor=1"
      }
    },
    "node_modules/punycode": {
      "version": "2.3.1",
      "resolved": "https://registry.npmjs.org/punycode/-/punycode-2.3.1.tgz",
      "integrity": "sha512-vYt7UD1U9Wg6138shLtLOvdAu+8DsC/ilFtEVHcH+wydcSpNE20AfSOduf6MkRFahL5FY7X1oU7nKVZFtfq8Fg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/react": {
      "version": "19.3.1",
      "resolved": "https://registry.npmjs.org/react/-/react-19.3.1.tgz",
      "integrity": "sha512-QNhWdt7nrgVWWQG58QuGsAR3jv3Hbe4mb4vz7w2csnHavciZJgda1CPNaldF6eVxv90ud3jUXpKlHL69gO38yw==",
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/react-dom": {
      "version": "19.3.1",
      "resolved": "https://registry.npmjs.org/react-dom/-/react-dom-19.3.1.tgz",
      "integrity": "sha512-Y0bARz53lhEC1NMCASs0/j+faB/zqt3R8hpvg1e8+61ZVJ4UL0UdC4cBbXfZMcIuhrfgeILTLe+ZeBCavQPtKQ==",
      "license": "MIT",
      "dependencies": {
        "scheduler": "^0.28.0"
      },
      "peerDependencies": {
        "react": "^19.3.1"
      }
    },
    "node_modules/react-is": {
      "version": "17.0.2",
      "resolved": "https://registry.npmjs.org/react-is/-/react-is-17.0.2.tgz",
      "integrity": "sha512-w2GsyukL62IJnlaff/nRegPQR94C/XXamvMWmSHRJ4y7Ts/4ocGRmTHvOs8PSE6pB3dWOrD/nueuU5sduBsQ4w==",
      "dev": true,
      "license": "MIT",
      "peer": true
    },
    "node_modules/react-router": {
      "version": "7.18.7",
      "resolved": "https://registry.npmjs.org/react-router/-/react-router-7.18.7.tgz",
      "integrity": "sha512-nXl672FFobymVY/Ywbo0DnlXV/+VXOB5pOslCeuVqoegwwL7sau2yASdyGoWHvPRxAoqUBrAiFZRdli4nT7Wow==",
      "license": "MIT",
      "dependencies": {
        "cookie": "^1.0.1",
        "set-cookie-parser": "^2.6.0"
      },
      "engines": {
        "node": ">=20.0.0"
      },
      "peerDependencies": {
        "@types/react": ">=18",
        "react": ">=18",
        "react-dom": ">=18"
      },
      "peerDependenciesMeta": {
        "@types/react": {
          "optional": true
        },
        "react-dom": {
          "optional": true
        }
      }
    },
    "node_modules/react-router-dom": {
      "version": "7.18.7",
      "resolved": "https://registry.npmjs.org/react-router-dom/-/react-router-dom-7.18.7.tgz",
      "integrity": "sha512-EBWBKV1TjvScebAIvidowN0Bfh9Bg7p54IDBRVJkFXz0wBKTBblDNLxUvCewx/GdzTiC7VWV/MOjWqsLWEMygA==",
      "license": "MIT",
      "dependencies": {
        "react-router": "7.18.7"
      },
      "engines": {
        "node": ">=20.0.0"
      },
      "peerDependencies": {
        "react": ">=18",
        "react-dom": ">=18"
      }
    },
    "node_modules/redent": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/redent/-/redent-3.0.0.tgz",
      "integrity": "sha512-6tDA8g98We0zd0GvVeMT9arEOnTw9qM03L9cJXaCjrip1OO764RDBLBfrB4cwzNGDj5OA5ioymC9GkizgWJDUg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "indent-string": "^4.0.0",
        "strip-indent": "^3.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/resolve-from": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/resolve-from/-/resolve-from-4.0.0.tgz",
      "integrity": "sha512-pb/MYmXstAkysRFx8piNI1tGFNQIFA3vkE3Gq4EuA1dF6gHp/+vgZqsCGJapvy8N3Q+4o7FwvquPJcnZ7RYy4g==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=4"
      }
    },
    "node_modules/rolldown": {
      "version": "1.2.19",
      "resolved": "https://registry.npmjs.org/rolldown/-/rolldown-1.2.19.tgz",
      "integrity": "sha512-QIiV1J9d0pzN4jeeTH4sjPy0AZ6cAy2cG0ExeoE1+U8Rvj+hR3gYkokx0YbeUNGlZqiQJJ2utcETe0oKXwzsuA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@oxc-project/types": "=0.156.0",
        "@rolldown/pluginutils": "^1.0.0"
      },
      "bin": {
        "rolldown": "bin/cli.mjs"
      },
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      },
      "optionalDependencies": {
        "@rolldown/binding-android-arm-eabi": "1.2.19",
        "@rolldown/binding-android-arm64": "1.2.19",
        "@rolldown/binding-darwin-arm64": "1.2.19",
        "@rolldown/binding-darwin-x64": "1.2.19",
        "@rolldown/binding-freebsd-x64": "1.2.19",
        "@rolldown/binding-linux-arm-gnueabihf": "1.2.19",
        "@rolldown/binding-linux-arm64-gnu": "1.2.19",
        "@rolldown/binding-linux-arm64-musl": "1.2.19",
        "@rolldown/binding-linux-ppc64-gnu": "1.2.19",
        "@rolldown/binding-linux-s390x-gnu": "1.2.19",
        "@rolldown/binding-linux-x64-gnu": "1.2.19",
        "@rolldown/binding-linux-x64-musl": "1.2.19",
        "@rolldown/binding-openharmony-arm64": "1.2.19",
        "@rolldown/binding-wasm32-wasi": "1.2.19",
        "@rolldown/binding-win32-arm64-msvc": "1.2.19",
        "@rolldown/binding-win32-x64-msvc": "1.2.19"
      }
    },
    "node_modules/rrweb-cssom": {
      "version": "0.8.0",
      "resolved": "https://registry.npmjs.org/rrweb-cssom/-/rrweb-cssom-0.8.0.tgz",
      "integrity": "sha512-guoltQEx+9aMf2gDZ0s62EcV8lsXR+0w8915TC3ITdn2YueuNjdAYh/levpU9nFaoChh9RUS5ZdQMrKfVEN9tw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/safer-buffer": {
      "version": "2.1.2",
      "resolved": "https://registry.npmjs.org/safer-buffer/-/safer-buffer-2.1.2.tgz",
      "integrity": "sha512-YZo3K82SD7Riyi0E1EQPojLz7kpepnSQI9IyPbHHg1XXXevb5dJI7tpyN2ADxGcQbHG7vcyRHk0cbwqcQriUtg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/saxes": {
      "version": "6.0.0",
      "resolved": "https://registry.npmjs.org/saxes/-/saxes-6.0.0.tgz",
      "integrity": "sha512-xAg7SOnEhrm5zI3puOOKyy1OMcMlIJZYNJY7xLBwSze0UjhPLnWfj2GF2EpT0jmzaJKIWKHLsaSSajf35bcYnA==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "xmlchars": "^2.2.0"
      },
      "engines": {
        "node": ">=v12.22.7"
      }
    },
    "node_modules/scheduler": {
      "version": "0.28.0",
      "resolved": "https://registry.npmjs.org/scheduler/-/scheduler-0.28.0.tgz",
      "integrity": "sha512-juorfCmIkIw8tT+p5BXSm6PJjQF/ycEYmKyzURCIt/RaZIhL+PulbQ9Yu2z1HdOJDdqDTlxA1+xKBmHXJsczAw==",
      "license": "MIT"
    },
    "node_modules/set-cookie-parser": {
      "version": "2.7.3",
      "resolved": "https://registry.npmjs.org/set-cookie-parser/-/set-cookie-parser-2.7.3.tgz",
      "integrity": "sha512-irZHtTqurLna57KQG/s+fzOwv/J6XSH4cs8M/vsrY3uCaQ3S6+QJguAH0WdN47SXlk82voMZ4naWMQf8fdEoIg==",
      "license": "MIT"
    },
    "node_modules/shebang-command": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/shebang-command/-/shebang-command-2.0.0.tgz",
      "integrity": "sha512-kHxr2zZpYtdmrN1qDjrrX/Z1rR1kG8Dx+gkpK1G4eXmvXswmcE1hTWBWYUzlraYw1/yZp6YuDY77YtvbN0dmDA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "shebang-regex": "^3.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/shebang-regex": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/shebang-regex/-/shebang-regex-3.0.0.tgz",
      "integrity": "sha512-7++dFhtcx3353uBaq8DDR4NuxBetBzC7ZQOhmTQInHEd6bSrXdiEyzCvG07Z44UYdLShWUyXt5M/yhz8ekcb1A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/source-map-js": {
      "version": "1.2.4",
      "resolved": "https://registry.npmjs.org/source-map-js/-/source-map-js-1.2.4.tgz",
      "integrity": "sha512-J7ZjMvHd9O1fcT/5V09QWaaSl2BbWx3F6O08spde82Namf9UB0GxRVIPiNbVsdKkoizHiSpTodo3vp2bAy91MA==",
      "dev": true,
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/std-env": {
      "version": "4.3.0",
      "resolved": "https://registry.npmjs.org/std-env/-/std-env-4.3.0.tgz",
      "integrity": "sha512-OtU/EgQ1kIm5KwqQpBC6ZEMXrZRui11w8zgfTWp8cdO9B8OaPsbA8bTHO2P+HNo1VlUTGMVBwPhydu6poeXiag==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/strip-indent": {
      "version": "3.0.0",
      "resolved": "https://registry.npmjs.org/strip-indent/-/strip-indent-3.0.0.tgz",
      "integrity": "sha512-laJTa3Jb+VQpaC6DseHhF7dXVqHTfJPCRDaEbid/drOhgitgYku/letMUqOXFoWV0zIIUbjpdH2t+tYj4bQMRQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "min-indent": "^1.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/strip-json-comments": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/strip-json-comments/-/strip-json-comments-3.1.1.tgz",
      "integrity": "sha512-6fPc+R4ihwqP6N/aIv2f1gMH8lOVtWQHoqC4yK6oSDVVocumAsfCqjkXnqiYMhmMwS/mEHLp7Vehlt3ql6lEig==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/supports-color": {
      "version": "7.2.0",
      "resolved": "https://registry.npmjs.org/supports-color/-/supports-color-7.2.0.tgz",
      "integrity": "sha512-qpCAvRl9stuOHveKsn7HncJRvv501qIacKzQlO/+Lwxc9+0q2wLyv4Dfvt80/DPn2pqOBsJdDiogXGR9+OvwRw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "has-flag": "^4.0.0"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/symbol-tree": {
      "version": "3.2.4",
      "resolved": "https://registry.npmjs.org/symbol-tree/-/symbol-tree-3.2.4.tgz",
      "integrity": "sha512-9QNk5KwDF+Bvz+PyObkmSYjI5ksVUYtjW7AU22r2NKcfLJcXp96hkDWU3+XndOsUb+AQ9QhfzfCT2O+CNWT5Tw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/tinybench": {
      "version": "6.2.5",
      "resolved": "https://registry.npmjs.org/tinybench/-/tinybench-6.2.5.tgz",
      "integrity": "sha512-b/8GRMdnY4cqkfCLyaFpTGIv1qwfi3oT0mWaepwT++6Z/ZrYehNfZZ2JDKVLKGhNoEkS3IIB1ELtCT0XS5DtOA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/tinyexec": {
      "version": "1.4.0",
      "resolved": "https://registry.npmjs.org/tinyexec/-/tinyexec-1.4.0.tgz",
      "integrity": "sha512-PV6lIcJQh57aFeJDwx16JNHmgFRh5xguzallrDW1qe8nAghYgr5MKz2K5k7wEyV/ygZhdnIAP8+HZSarHPBCsg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/tinyglobby": {
      "version": "0.2.17",
      "resolved": "https://registry.npmjs.org/tinyglobby/-/tinyglobby-0.2.17.tgz",
      "integrity": "sha512-wXR/dYpcqKmfWpEdZjiKJOwCNFndD0DMnrW/cYjVGttEkBfVgcLFHoNrlj47mjOVic9yyNu65alsgF4NQyTa2g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "fdir": "^6.5.0",
        "picomatch": "^4.0.4"
      },
      "engines": {
        "node": ">=12.0.0"
      },
      "funding": {
        "url": "https://github.com/sponsors/SuperchupuDev"
      }
    },
    "node_modules/tldts": {
      "version": "6.1.86",
      "resolved": "https://registry.npmjs.org/tldts/-/tldts-6.1.86.tgz",
      "integrity": "sha512-WMi/OQ2axVTf/ykqCQgXiIct+mSQDFdH2fkwhPwgEwvJ1kSzZRiinb0zF2Xb8u4+OqPChmyI6MEu4EezNJz+FQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "tldts-core": "^6.1.86"
      },
      "bin": {
        "tldts": "bin/cli.js"
      }
    },
    "node_modules/tldts-core": {
      "version": "6.1.86",
      "resolved": "https://registry.npmjs.org/tldts-core/-/tldts-core-6.1.86.tgz",
      "integrity": "sha512-Je6p7pkk+KMzMv2XXKmAE3McmolOQFdxkKw0R8EYNr7sELW46JqnNeTX8ybPiQgvg1ymCoF8LXs5fzFaZvJPTA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/tough-cookie": {
      "version": "5.1.2",
      "resolved": "https://registry.npmjs.org/tough-cookie/-/tough-cookie-5.1.2.tgz",
      "integrity": "sha512-FVDYdxtnj0G6Qm/DhNPSb8Ju59ULcup3tuJxkFb5K8Bv2pUXILbf0xZWU8PX8Ov19OXljbUyveOFwRMwkXzO+A==",
      "dev": true,
      "license": "BSD-3-Clause",
      "dependencies": {
        "tldts": "^6.1.32"
      },
      "engines": {
        "node": ">=16"
      }
    },
    "node_modules/tr46": {
      "version": "5.1.1",
      "resolved": "https://registry.npmjs.org/tr46/-/tr46-5.1.1.tgz",
      "integrity": "sha512-hdF5ZgjTqgAntKkklYw0R03MG2x/bSzTtkxmIRw/sTNV8YXsCJ1tfLAX23lhxhHJlEf3CRCOCGGWw3vI3GaSPw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "punycode": "^2.3.1"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/tslib": {
      "version": "2.9.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-2.9.1.tgz",
      "integrity": "sha512-a4Ux9VKuIMHsOS7ENbEq6hK2ZGYIT27Rtl0E4eD9KqwxhKiQeMZE/9xb3IdYwWaSOyIBQLExhQgXDTYoiCxnWA==",
      "dev": true,
      "license": "0BSD",
      "optional": true
    },
    "node_modules/type-check": {
      "version": "0.4.0",
      "resolved": "https://registry.npmjs.org/type-check/-/type-check-0.4.0.tgz",
      "integrity": "sha512-XleUoc9uwGXqjWwXaUTZAmzMcFZ5858QA2vvx1Ur5xIcixXIP+8LnFDgRplU30us6teqdlskFfu+ae4K79Ooew==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "prelude-ls": "^1.2.1"
      },
      "engines": {
        "node": ">= 0.8.0"
      }
    },
    "node_modules/uri-js": {
      "version": "4.4.1",
      "resolved": "https://registry.npmjs.org/uri-js/-/uri-js-4.4.1.tgz",
      "integrity": "sha512-7rKUyy33Q1yc98pQ1DAmLtwX109F7TIfWlW1Ydo8Wl1ii1SeHieeh0HHfPeL2fMXK6z0s8ecKs9frCuLJvndBg==",
      "dev": true,
      "license": "BSD-2-Clause",
      "dependencies": {
        "punycode": "^2.1.0"
      }
    },
    "node_modules/vite": {
      "version": "8.3.8",
      "resolved": "https://registry.npmjs.org/vite/-/vite-8.3.8.tgz",
      "integrity": "sha512-LzOn3h9rG/0vhLdXrV4yJ4QFA9eEoqCl+Yx+kGJd7aB9w6nfNgVHKSYwLPZUHrz4ZGa+t+kXjV9itvcHDLQouA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "lightningcss": "^1.33.0",
        "picomatch": "^4.0.7",
        "postcss": "^8.5.32",
        "rolldown": "~1.2.18",
        "tinyglobby": "^0.2.17"
      },
      "bin": {
        "vite": "bin/vite.js"
      },
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      },
      "funding": {
        "url": "https://github.com/vitejs/vite?sponsor=1"
      },
      "optionalDependencies": {
        "fsevents": "~2.3.3"
      },
      "peerDependencies": {
        "@types/node": "^20.19.0 || >=22.12.0",
        "@vitejs/devtools": "^0.7.1 || ^0.8.0",
        "esbuild": "^0.27.0 || ^0.28.0",
        "jiti": ">=1.21.0",
        "less": "^4.0.0",
        "sass": "^1.70.0",
        "sass-embedded": "^1.70.0",
        "stylus": ">=0.54.8",
        "sugarss": "^5.0.0",
        "terser": "^5.16.0",
        "tsx": "^4.8.1",
        "yaml": "^2.4.2"
      },
      "peerDependenciesMeta": {
        "@types/node": {
          "optional": true
        },
        "@vitejs/devtools": {
          "optional": true
        },
        "esbuild": {
          "optional": true
        },
        "jiti": {
          "optional": true
        },
        "less": {
          "optional": true
        },
        "sass": {
          "optional": true
        },
        "sass-embedded": {
          "optional": true
        },
        "stylus": {
          "optional": true
        },
        "sugarss": {
          "optional": true
        },
        "terser": {
          "optional": true
        },
        "tsx": {
          "optional": true
        },
        "yaml": {
          "optional": true
        }
      }
    },
    "node_modules/vitest": {
      "version": "5.1.1",
      "resolved": "https://registry.npmjs.org/vitest/-/vitest-5.1.1.tgz",
      "integrity": "sha512-trVmzUFOSraCZcI3uZIMD5FqBh4atFkC/XuJP/IU7qtyQay0FCs3Ia+0QiQ2JJwGyWG/xrcBoJNel2+O7kEZ0g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/chai": "^5.2.2",
        "@vitest/mocker": "5.1.1",
        "chai": "^6.3.0",
        "es-module-lexer": "^2.3.2",
        "expect-type": "^1.4.0",
        "magic-string": "^1.4.5",
        "obug": "^3.0.0",
        "picomatch": "^4.0.7",
        "std-env": "^4.3.0",
        "tinybench": "^6.2.3",
        "tinyexec": "^1.3.1",
        "tinyglobby": "^0.2.17",
        "why-is-node-running": "3.2.1"
      },
      "bin": {
        "vitest": "vitest.mjs"
      },
      "engines": {
        "node": "^22.12.0 || ^24.0.0 || >=26.0.0"
      },
      "funding": {
        "url": "https://opencollective.com/vitest"
      },
      "peerDependencies": {
        "@edge-runtime/vm": "*",
        "@opentelemetry/api": "^1.9.0",
        "@types/node": "^22.0.0 || >=24.0.0",
        "@vitest/browser-playwright": "5.1.1",
        "@vitest/browser-preview": "5.1.1",
        "@vitest/browser-webdriverio": "^5.0.0-beta.5 || >=5.0.0",
        "@vitest/coverage-istanbul": "5.1.1",
        "@vitest/coverage-v8": "5.1.1",
        "@vitest/ui": "5.1.1",
        "happy-dom": "*",
        "jsdom": "*",
        "vite": "^6.4.0 || ^7.0.0 || ^8.0.0"
      },
      "peerDependenciesMeta": {
        "@edge-runtime/vm": {
          "optional": true
        },
        "@opentelemetry/api": {
          "optional": true
        },
        "@types/node": {
          "optional": true
        },
        "@vitest/browser-playwright": {
          "optional": true
        },
        "@vitest/browser-preview": {
          "optional": true
        },
        "@vitest/browser-webdriverio": {
          "optional": true
        },
        "@vitest/coverage-istanbul": {
          "optional": true
        },
        "@vitest/coverage-v8": {
          "optional": true
        },
        "@vitest/ui": {
          "optional": true
        },
        "happy-dom": {
          "optional": true
        },
        "jsdom": {
          "optional": true
        },
        "vite": {
          "optional": false
        }
      }
    },
    "node_modules/w3c-xmlserializer": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/w3c-xmlserializer/-/w3c-xmlserializer-5.0.0.tgz",
      "integrity": "sha512-o8qghlI8NZHU1lLPrpi2+Uq7abh4GGPpYANlalzWxyWteJOCsr/P+oPBA49TOLu5FTZO4d3F9MnWJfiMo4BkmA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "xml-name-validator": "^5.0.0"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/webidl-conversions": {
      "version": "7.0.0",
      "resolved": "https://registry.npmjs.org/webidl-conversions/-/webidl-conversions-7.0.0.tgz",
      "integrity": "sha512-VwddBukDzu71offAQR975unBIGqfKZpM+8ZX6ySk8nYhVoo5CYaZyzt3YBvYtRtO+aoGlqxPg/B87NGVZ/fu6g==",
      "dev": true,
      "license": "BSD-2-Clause",
      "engines": {
        "node": ">=12"
      }
    },
    "node_modules/whatwg-encoding": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/whatwg-encoding/-/whatwg-encoding-3.1.1.tgz",
      "integrity": "sha512-6qN4hJdMwfYBtE3YBTTHhoeuUrDBPZmbQaxWAqSALV/MeEnR5z1xd8UKud2RAkFoPkmB+hli1TZSnyi84xz1vQ==",
      "deprecated": "Use @exodus/bytes instead for a more spec-conformant and faster implementation",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "iconv-lite": "0.6.3"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/whatwg-mimetype": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/whatwg-mimetype/-/whatwg-mimetype-4.0.0.tgz",
      "integrity": "sha512-QaKxh0eNIi2mE9p2vEdzfagOKHCcj1pJ56EEHGQOVxp8r9/iszLUUV7v89x9O1p/T+NlTM5W7jW6+cz4Fq1YVg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/whatwg-url": {
      "version": "14.2.0",
      "resolved": "https://registry.npmjs.org/whatwg-url/-/whatwg-url-14.2.0.tgz",
      "integrity": "sha512-De72GdQZzNTUBBChsXueQUnPKDkg/5A5zp7pFDuQAj5UFoENpiACU0wlCvzpAGnTkj++ihpKwKyYewn/XNUbKw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "tr46": "^5.1.0",
        "webidl-conversions": "^7.0.0"
      },
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/which": {
      "version": "2.0.2",
      "resolved": "https://registry.npmjs.org/which/-/which-2.0.2.tgz",
      "integrity": "sha512-BLI3Tl1TW3Pvl70l3yq3Y64i+awpwXqsGBYWkkqMtnbXgrMD+yj7rhW0kuEDxzJaYXGjEW5ogapKNMEKNMjibA==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "isexe": "^2.0.0"
      },
      "bin": {
        "node-which": "bin/node-which"
      },
      "engines": {
        "node": ">= 8"
      }
    },
    "node_modules/why-is-node-running": {
      "version": "3.2.1",
      "resolved": "https://registry.npmjs.org/why-is-node-running/-/why-is-node-running-3.2.1.tgz",
      "integrity": "sha512-Tb2FUhB4vUsGQlfSquQLYkApkuPAFQXGFzxWKHHumVz2dK+X1RUm/HnID4+TfIGYJ1kTcwOaCk/buYCEJr6YjQ==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "why-is-node-running": "cli.js"
      },
      "engines": {
        "node": ">=20.11"
      }
    },
    "node_modules/word-wrap": {
      "version": "1.2.5",
      "resolved": "https://registry.npmjs.org/word-wrap/-/word-wrap-1.2.5.tgz",
      "integrity": "sha512-BN22B5eaMMI9UMtjrGd5g5eCYPpCPDUy0FJXbYsaT5zYxjFOckS53SQDE3pWkVoWpHXVb3BrYcEN4Twa55B5cA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/ws": {
      "version": "8.23.0",
      "resolved": "https://registry.npmjs.org/ws/-/ws-8.23.0.tgz",
      "integrity": "sha512-wCkmX8QMOrKjgO8HW2WyDbTSGeqkocxgDzS9iR79rEAexty6/2qzilx3Ag8Tqf9ykop3irLKle0MtVn5qjVnoQ==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10.0.0"
      },
      "peerDependencies": {
        "bufferutil": "^4.0.1",
        "utf-8-validate": ">=5.0.2"
      },
      "peerDependenciesMeta": {
        "bufferutil": {
          "optional": true
        },
        "utf-8-validate": {
          "optional": true
        }
      }
    },
    "node_modules/xml-name-validator": {
      "version": "5.0.0",
      "resolved": "https://registry.npmjs.org/xml-name-validator/-/xml-name-validator-5.0.0.tgz",
      "integrity": "sha512-EvGK8EJ3DhaHfbRlETOWAS5pO9MZITeauHKJyb8wyajUfQUenkIg2MvLDTZ4T/TgIcm3HU0TFBgWWboAZ30UHg==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/xmlchars": {
      "version": "2.2.0",
      "resolved": "https://registry.npmjs.org/xmlchars/-/xmlchars-2.2.0.tgz",
      "integrity": "sha512-JZnDKK8B0RCDw84FNdDAIpZK+JuJw+s7Lz8nksI7SIuU3UXJJslUthsi+uWBUYOwPFwW7W7PRLRfUKpxjtjFCw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/yocto-queue": {
      "version": "0.1.0",
      "resolved": "https://registry.npmjs.org/yocto-queue/-/yocto-queue-0.1.0.tgz",
      "integrity": "sha512-rVksvsnNCdJ/ohGc6xgPwyN8eheCxsiLM8mxuE/t/mOVqJewPuO1miLpTHQiRgTKCLexL4MeAFVagts7HmNZ2Q==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    }
  }
}

```

## `portfolio-ana-gabriela/package.json`

```json
{
  "name": "portfolio-ana-gabriela",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "packageManager": "npm@10.9.9",
  "scripts": {
    "dev": "vite --host 0.0.0.0 --port 3000",
    "build": "vite build",
    "preview": "vite preview --host 0.0.0.0 --port 3000",
    "lint": "eslint .",
    "test": "vitest run"
  },
  "dependencies": {
    "lucide-react": "^0.468.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-router-dom": "^7.1.1"
  },
  "devDependencies": {
    "@eslint/js": "^9.17.0",
    "@testing-library/jest-dom": "^6.6.3",
    "@testing-library/react": "^16.1.0",
    "@testing-library/user-event": "^14.5.2",
    "@vitejs/plugin-react": "^6.3.0",
    "eslint": "^9.17.0",
    "eslint-plugin-react-hooks": "^5.1.0",
    "eslint-plugin-react-refresh": "^0.4.16",
    "globals": "^15.14.0",
    "jsdom": "^26.0.0",
    "vite": "^8.3.8",
    "vitest": "^5.1.1"
  },
  "engines": {
    "node": ">=20.19.0"
  }
}

```

## `portfolio-ana-gabriela/public/manus-routes.json`

```json
{
  "routes": [
    { "path": "/", "title": "Início — Ana Gabriela" },
    { "path": "/projetos", "title": "Projetos — Ana Gabriela" },
    { "path": "/contato", "title": "Contato — Ana Gabriela" }
  ]
}

```

## `portfolio-ana-gabriela/src/App.jsx`

```jsx
import { useEffect } from 'react';
import { Link, Route, Routes, useLocation } from 'react-router-dom';
import Header from './components/Header';
import Footer from './components/Footer';
import Home from './pages/Home';
import ProjectsPage from './pages/ProjectsPage';
import ContactPage from './pages/ContactPage';

function ScrollManager() {
  const { pathname, hash } = useLocation();

  useEffect(() => {
    const titles = {
      '/': 'Ana Gabriela — Desenvolvimento & Tecnologia',
      '/projetos': 'Projetos — Ana Gabriela',
      '/contato': 'Contato — Ana Gabriela',
    };
    document.title = titles[pathname] || 'Página não encontrada — Ana Gabriela';
    const frame = requestAnimationFrame(() => {
      if (hash) {
        document.getElementById(hash.slice(1))?.scrollIntoView({ behavior: 'smooth' });
      } else {
        window.scrollTo({ top: 0, behavior: 'instant' });
      }
    });
    return () => cancelAnimationFrame(frame);
  }, [pathname, hash]);

  return null;
}

export default function App() {
  return (
    <>
      <a className="skip-link" href="#conteudo">Pular para o conteúdo</a>
      <ScrollManager />
      <Header />
      <main id="conteudo" tabIndex={-1}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/projetos" element={<ProjectsPage />} />
          <Route path="/contato" element={<ContactPage />} />
          <Route path="*" element={
            <section className="container not-found">
              <span className="eyebrow">404 / PÁGINA NÃO ENCONTRADA</span>
              <h1>Esse caminho ainda<br />não foi desenvolvido.</h1>
              <Link to="/" className="button button-primary">Voltar ao início</Link>
            </section>
          } />
        </Routes>
      </main>
      <Footer />
    </>
  );
}

```

## `portfolio-ana-gabriela/src/aesthetic-overrides.css`

```css
/* Direção de arte alternativa: dark + purple + glass + editorial */
:root { --bg: #0b0b0f; --surface: #111118; --surface-raised: #181820; --border: #ffffff12; --text: #f5f3f7; --muted: #9995a6; --blue: #8b7cf6; --violet: #c5b7ff; }
body { background: #0b0b0f; }
body::before { content: ''; position: fixed; inset: 0; z-index: -2; pointer-events: none; background: radial-gradient(circle at 75% 8%, #896fff0b, transparent 28%), radial-gradient(circle at 5% 45%, #8b5cf608, transparent 32%), linear-gradient(#0b0b0f, #0d0c12); }
body::after { content: ''; position: fixed; inset: 0; z-index: -1; pointer-events: none; opacity: .2; background-image: linear-gradient(#ffffff04 1px, transparent 1px), linear-gradient(90deg, #ffffff04 1px, transparent 1px); background-size: 72px 72px; mask-image: linear-gradient(to bottom, black, transparent 78%); }
.site-header { background: #0b0b0fd9; border-bottom-color: #ffffff0f; }
.brand-mark { color: #f5f3f7; }.brand-mark > span { color: #a78bfa; }
.nav-link:hover, .nav-link.active { color: #f5f3f7; }.nav-link.active::after { background: #a78bfa; }
.hero { border-bottom-color: #ffffff0f; background: radial-gradient(circle at 74% 48%, #9c83ff0c, transparent 25%); }
.hero-glow { width: 720px; height: 720px; top: -130px; right: -60px; background: radial-gradient(circle, #9e83ff12, #715cf505 45%, transparent 69%); filter: blur(4px); }
.hero-layout { min-height: 610px; }.hero-greeting { color: #a7a1b4; letter-spacing: .02em; }.hero h1 { text-transform: uppercase; letter-spacing: -3.6px; font-weight: 600; }.hero-surname { text-transform: none; color: #c1b5ff; background: linear-gradient(100deg, #f1edf8, #a99af4); background-clip: text; -webkit-text-fill-color: transparent; }.hero-role { color: #d2cedb; }.hero-mantra { margin-top: 11px; color: #a896e8; font-size: 13px; font-style: italic; letter-spacing: .01em; }.hero-description { color: #8e899a; }
.hero-visual { width: 390px; }.profile-panel { border-radius: 50%; transform: rotate(4deg); padding: 0; aspect-ratio: 1; border: 1px solid #d3c5ff55; background: #17131f; box-shadow: 0 0 0 14px #b19bff06, 0 0 55px #a180ff1c, 0 22px 80px #00000085; overflow: hidden; }.profile-panel::after { content: ''; position: absolute; inset: 0; pointer-events: none; border-radius: inherit; box-shadow: inset 0 0 0 1px #ffffff25, inset 0 0 30px #ffffff08; }.panel-top { position: absolute; z-index: 2; inset: 17px 26px auto; padding: 0; border: 0; color: #e9e2ff; font-size: 7px; }.panel-bottom { position: absolute; z-index: 2; inset: auto 18px 17px; border: 0; border-radius: 30px; padding: 12px 16px; background: #0d0b14b8; backdrop-filter: blur(12px); }.profile-placeholder, .profile-photo { height: 100%; aspect-ratio: 1; }.profile-photo { object-position: center 28%; }.profile-placeholder { background: #18141f; }.abstract-art { opacity: .2; mix-blend-mode: screen; }.placeholder-caption { display: none; }.abstract-fallback { opacity: .25; }.floating-label { border-color: #c3b4ff30; background: #17131fe6; box-shadow: 0 10px 35px #00000055; }.label-code { top: 80px; left: -19px; }.label-learning { right: -30px; bottom: 55px; }.visual-corner, .visual-coordinate { display: none; }
.hero-bottom-line { background: #9685db; }.hero-scroll { border-top-color: #ffffff0f; }
.about-section, .experience-section { background: #0b0b0f; }.about-layout { align-items: stretch; }.about-copy { padding-top: 8px; }.education-card { background: #111118aa; border-color: #ffffff17; backdrop-filter: blur(14px); box-shadow: 0 20px 65px #00000022; }.interest-tag { border-color: #ffffff17; background: #ffffff04; }
.skills-section { background: #111118aa; border-block-color: #ffffff0f; }.skill-card { background: #15151db8; border-color: #ffffff12; backdrop-filter: blur(12px); min-height: 236px; }.skill-card:hover, .skill-card.is-expanded { border-color: #b4a4ff5a; background: #1a1824; box-shadow: 0 14px 32px #00000025; }.skill-icon { color: #bcaeff; border-color: #bcaeff26; background: #a78bfa0b; }.skill-toggle { display: flex; align-items: center; gap: 6px; margin-top: 11px; padding: 0; border: 0; background: transparent; color: #afa1eb; font-size: 9px; }.skill-toggle svg { transition: transform .2s; }.skill-card.is-expanded .skill-toggle svg { transform: rotate(180deg); }.skill-expanded { padding-top: 12px; margin-top: 12px; border-top: 1px solid #ffffff10; font-size: 9px; line-height: 1.7; color: #b7b0c2; animation: fade-up .22s ease both; }
.currently-section { padding: 112px 0; background: #0e0e14; border-bottom: 1px solid #ffffff0f; }.currently-layout { display: flex; align-items: center; justify-content: space-between; gap: 85px; }.currently-intro { max-width: 400px; }.currently-intro h2 { margin-top: 22px; font-size: clamp(34px, 4vw, 54px); line-height: 1.04; letter-spacing: -2.4px; }.currently-intro h2 span { color: #a999ed; }.currently-intro > p { margin-top: 23px; max-width: 320px; font-size: 12px; line-height: 1.9; color: #8d8998; }.currently-sign { display: flex; gap: 10px; align-items: center; margin-top: 33px; color: #9a8bdd; font-size: 9px; line-height: 1.6; }.currently-sign strong { color: #d5caff; font-weight: 500; }.learning-board { width: 515px; padding: 27px 30px 21px; background: #15151dba; border: 1px solid #ffffff17; border-radius: 13px; backdrop-filter: blur(14px); box-shadow: 0 25px 60px #00000025; }.learning-board-top { display: flex; align-items: center; justify-content: space-between; padding-bottom: 19px; color: #7f788e; font-size: 8px; letter-spacing: 1.7px; border-bottom: 1px solid #ffffff10; }.learning-board-top svg { color: #a797e9; }.learning-row { padding: 21px 0 17px; border-bottom: 1px solid #ffffff0b; opacity: 0; transform: translateY(8px); transition: opacity .45s var(--delay), transform .45s var(--delay); }.currently-section.is-visible .learning-row { opacity: 1; transform: translateY(0); }.learning-row:last-child { border-bottom: 0; padding-bottom: 3px; }.learning-label { display: grid; grid-template-columns: 30px 1fr auto; align-items: center; gap: 10px; }.learning-index { color: #8375c4; font-family: var(--display); font-size: 9px; }.learning-label strong { font-family: var(--display); color: #e4dfec; font-weight: 500; font-size: 16px; }.learning-label small { grid-column: 2; color: #777286; font-size: 8px; margin-top: 3px; }.learning-label em { color: #a999e8; font-size: 10px; font-style: normal; }.learning-track { grid-column: 2 / 4; height: 4px; margin-top: 12px; overflow: hidden; background: #ffffff0c; border-radius: 5px; }.learning-track span { display: block; width: var(--progress); height: 100%; border-radius: inherit; background: linear-gradient(90deg, #7763d3, #b7a5ff); transform: scaleX(0); transform-origin: left; transition: transform .9s calc(var(--delay) + 120ms) cubic-bezier(.2,.8,.2,1); }.currently-section.is-visible .learning-track span { transform: scaleX(1); }
.projects-section { background: #0b0b0f; }.projects-notice { color: #777180; }.filter-button.selected { background: #a78bfa16; border-color: #b9a8ff30; color: #e1d9ff; }.project-card { background: #15151db8; border-color: #ffffff13; backdrop-filter: blur(12px); }.project-card:hover { border-color: #b5a4ff60; box-shadow: 0 18px 40px #00000030; }.project-preview { filter: saturate(.8); transition: transform .4s, filter .4s; }.project-card:hover .project-preview { transform: scale(1.035); filter: saturate(1.15); }
.spotlight-quote { position: relative; overflow: hidden; padding: 150px 0; background: #111118; border-block: 1px solid #ffffff0f; }.quote-inner { position: relative; z-index: 1; display: flex; flex-direction: column; align-items: center; text-align: center; }.quote-inner > svg { color: #a998f6; margin-bottom: 22px; }.quote-inner blockquote { margin: 0; font-family: var(--display); color: #eae5f0; font-size: clamp(34px, 5vw, 68px); font-weight: 400; letter-spacing: -3px; line-height: 1.08; }.quote-inner blockquote span { color: #9e8edd; }.quote-line { width: 55px; height: 1px; margin-top: 31px; background: #8c7bd7; }.quote-orbit { position: absolute; border: 1px solid #a78bfa12; border-radius: 50%; filter: blur(.3px); }.quote-orbit-one { width: 550px; height: 250px; left: calc(50% - 275px); top: calc(50% - 125px); transform: rotate(-8deg); }.quote-orbit-two { width: 760px; height: 310px; left: calc(50% - 380px); top: calc(50% - 155px); transform: rotate(12deg); border-color: #a78bfa08; }
.contact-section { background: #0e0e14; border-block-color: #ffffff0f; }.contact-form-card { background: #15151db8; border-color: #ffffff17; backdrop-filter: blur(15px); }.contact-invitation-icon { color: #afa0ef; border-color: #b7a6ff22; background: #a78bfa08; }.contact-heading-accent { color: #b5a7f2; }.contact-details { color: #9d94b2; }.site-footer { border-top: 1px solid #ffffff0f; background: #0b0b0f; }.footer-motto { color: #9585d8 !important; font-style: italic; }
@media (max-width: 860px) { .hero-visual { width: 310px; }.profile-panel { border-radius: 50%; }.currently-layout { gap: 42px; }.learning-board { width: 420px; } }
@media (max-width: 640px) { body::after { background-size: 52px 52px; }.hero-layout { min-height: auto; }.hero h1 { letter-spacing: -2.2px; }.hero-mantra { font-size: 12px; }.hero-visual { width: 285px; }.currently-section { padding: 75px 0; }.currently-layout { display: block; }.currently-intro { max-width: none; }.currently-intro h2 { font-size: 38px; }.learning-board { width: 100%; margin-top: 37px; padding: 23px 21px 17px; }.learning-label strong { font-size: 15px; }.spotlight-quote { padding: 110px 0; }.quote-inner blockquote { font-size: 39px; letter-spacing: -1.9px; }.quote-orbit-one { width: 390px; left: calc(50% - 195px); }.quote-orbit-two { width: 520px; left: calc(50% - 260px); } }


/* Hero — composição viva e cinematográfica */
.hero { background: radial-gradient(circle at 74% 45%, #a98cff16, transparent 24%), radial-gradient(circle at 52% 88%, #e78bff08, transparent 28%); }
.hero-visual { width: 430px; min-height: 430px; display: grid; place-items: center; margin-right: 0; padding: 28px; }
.hero-visual::before, .hero-visual::after { content: ''; position: absolute; border: 1px solid #b8a5ff25; border-radius: 50%; pointer-events: none; }
.hero-visual::before { width: 405px; height: 405px; transform: rotate(22deg) scaleY(.42); box-shadow: 0 0 34px #ae8dff18; }
.hero-visual::after { width: 365px; height: 365px; transform: rotate(-32deg) scaleY(.18); border-color: #f0a9ff22; }
.profile-panel { width: 350px; height: 350px; aspect-ratio: 1; transform: rotate(-2deg); border-radius: 50%; border-color: #d9caff80; background: #161321; box-shadow: 0 0 0 9px #b49cff0b, 0 0 0 20px #b49cff05, 0 0 70px #a180ff30, 0 28px 80px #00000090; z-index: 1; }
.profile-panel::before { content: ''; position: absolute; inset: 9px; z-index: 1; border: 1px solid #ffffff22; border-radius: inherit; pointer-events: none; }
.profile-panel::after { z-index: 3; box-shadow: inset 0 0 0 1px #ffffff3b, inset 0 -40px 60px #120d2180; }
.profile-photo { position: relative; z-index: 0; width: 100%; height: 100%; object-position: center 34%; filter: saturate(1.12) contrast(1.04); }
.panel-top { display: none; }
.panel-bottom { inset: auto 29px 27px; z-index: 4; padding: 10px 13px; border: 1px solid #ffffff22; border-radius: 16px; background: #0c0a16c7; box-shadow: 0 8px 25px #00000040; transform: rotate(2deg); }
.panel-bottom > span { font-size: 6px; letter-spacing: 1.35px; }.panel-bottom strong { margin-top: 4px; font-size: 10px; }.panel-bottom svg { width: 18px; color: #d2c3ff; }
.floating-label { z-index: 5; border-color: #d1c2ff55; background: linear-gradient(135deg, #201a35f2, #11101cf2); box-shadow: 0 13px 35px #00000070, 0 0 20px #9d7cff18; animation: hero-float 4.5s ease-in-out infinite; }
.floating-label svg { color: #d0c1ff; }.label-code { top: 66px; left: -14px; transform: rotate(-5deg); }.label-learning { right: -13px; bottom: 53px; transform: rotate(4deg); animation-delay: -2.2s; }
.visual-corner { display: block; z-index: 6; border-color: #c5b5ff70; }.corner-top { top: 19px; left: 25px; }.corner-bottom { bottom: 18px; right: 24px; }.visual-coordinate { display: block; bottom: -4px; right: 2px; color: #9e91c8; }
@keyframes hero-float { 0%, 100% { margin-top: 0; } 50% { margin-top: -8px; } }
@media (max-width: 860px) { .hero-visual { width: 350px; min-height: 370px; padding: 20px; }.profile-panel { width: 300px; height: 300px; }.hero-visual::before { width: 340px; height: 340px; }.hero-visual::after { width: 310px; height: 310px; }.label-code { left: -4px; }.label-learning { right: -5px; } }
@media (max-width: 640px) { .hero-visual { width: 100%; min-height: 340px; margin-top: 10px; padding: 22px 12px; }.profile-panel { width: min(285px, 78vw); height: min(285px, 78vw); }.hero-visual::before { width: min(320px, 88vw); height: min(320px, 88vw); }.hero-visual::after { width: min(292px, 82vw); height: min(292px, 82vw); }.floating-label { padding: 10px 12px; font-size: 8px; }.label-code { top: 47px; left: 0; }.label-learning { right: -2px; bottom: 38px; }.panel-bottom { inset-inline: 23px; bottom: 21px; }.visual-coordinate { display: none; }.corner-top { top: 12px; left: 8px; }.corner-bottom { bottom: 10px; right: 7px; } }


/* Acabamento premium — direção editorial, realista e performática */
:root { --accent-soft: #b9a8ff; --accent-strong: #8f7cf4; --ink-soft: #bcb6c8; }
html { scroll-behavior: smooth; }
body { background: #09090d; }
.site-header { background: #0b0b10e8; box-shadow: 0 1px 0 #ffffff08, 0 12px 35px #0000001c; }
.header-inner, .hero-layout, .hero-scroll, .section > .container { position: relative; }
.nav-link { letter-spacing: .02em; }.header-contact { border-radius: 999px; padding-inline: 18px; }
.hero { isolation: isolate; background: radial-gradient(circle at 70% 35%, #8d76e814, transparent 25%), linear-gradient(110deg, #09090d 0%, #0d0c13 58%, #11101a 100%); }
.hero::before { content: ''; position: absolute; inset: 0; pointer-events: none; opacity: .4; background: linear-gradient(90deg, transparent 0 70%, #a58fff06 70% 70.1%, transparent 70.1%), linear-gradient(0deg, transparent 0 78%, #ffffff05 78% 78.1%, transparent 78.1%); }
.hero-copy { max-width: 590px; }.hero-kicker { border-radius: 999px; background: #ffffff05; color: #c5bfd3; }.hero h1 { max-width: 650px; font-size: clamp(45px, 5vw, 72px); line-height: .98; letter-spacing: -4px; }.hero-surname { margin-top: 9px; }.hero-role { max-width: 470px; color: #ddd8e3; font-weight: 500; }.hero-description { max-width: 440px; color: #96909f; }.hero-actions { margin-top: 34px; }.button { border-radius: 999px; padding-inline: 22px; }.button-primary { background: linear-gradient(110deg, #8572ec, #a18df7); box-shadow: 0 10px 30px #816be633; }.button-primary:hover { background: linear-gradient(110deg, #9988fb, #b29fff); box-shadow: 0 13px 35px #816be655; }.button-secondary { border-color: #ffffff1c; background: #ffffff04; }.button-secondary:hover { border-color: #b3a4fa66; background: #b3a4fa0d; }
.hero-visual { filter: drop-shadow(0 24px 45px #00000025); }.profile-panel { box-shadow: 0 0 0 9px #b49cff0a, 0 0 0 20px #b49cff03, 0 0 55px #a180ff24, 0 28px 70px #0000009a; }.profile-photo { image-rendering: auto; }.floating-label { border-radius: 999px; padding: 12px 17px; }.label-code { left: -21px; }.label-learning { right: -19px; }
.hero-bottom { color: #9b94a6; }.hero-bottom .social-links { gap: 7px; }.hero-bottom .social-link { color: #aaa1ba; opacity: .8; transition: color .2s, opacity .2s, transform .2s; }.hero-bottom .social-link:hover { color: #e7ddff; opacity: 1; transform: translateY(-2px); }
.section-heading { margin-bottom: 52px; }.section-heading h2, .dedicated-section h1 { font-weight: 500; }.about-copy p { max-width: 610px; }.interest-tag { border-radius: 999px; padding-inline: 13px; }.education-card, .learning-board, .contact-form-card { border-radius: 18px; }
.skills-section { background: linear-gradient(180deg, #111117 0%, #0d0d12 100%); }.skills-grid { gap: 16px; }.skill-card { min-height: 245px; border-radius: 15px; padding: 25px; background: linear-gradient(145deg, #181820d9, #121219d9); box-shadow: inset 0 1px 0 #ffffff08; }.skill-card:hover, .skill-card.is-expanded { transform: translateY(-5px); border-color: #b9a8ff66; box-shadow: 0 18px 40px #00000030, inset 0 1px 0 #ffffff0d; }.skill-icon { border-radius: 12px; }.skill-toggle { min-height: 28px; cursor: pointer; }.skill-toggle:hover { color: #e3d9ff; }
.projects-grid { gap: 18px; }.project-card { border-radius: 16px; box-shadow: inset 0 1px 0 #ffffff07; }.project-card:hover { box-shadow: 0 18px 40px #00000035, inset 0 1px 0 #ffffff0c; }.project-body { padding: 26px; }.technology-tags span { border-radius: 999px; }
.currently-section, .contact-section { background: linear-gradient(180deg, #0e0e14, #0b0b0f); }.learning-board { box-shadow: 0 24px 60px #00000035, inset 0 1px 0 #ffffff09; }.learning-track { height: 5px; }.learning-track span { background: linear-gradient(90deg, #8070ea, #d0bbff); }
.spotlight-quote { background: radial-gradient(circle at 50% 50%, #6f55c20d, transparent 42%), #101016; }.quote-inner blockquote { max-width: 870px; font-weight: 400; }
.contact-form-card { box-shadow: 0 24px 60px #00000030, inset 0 1px 0 #ffffff09; }.contact-social .social-link { border-radius: 999px; }.site-footer { background: #09090d; }
section { content-visibility: auto; contain-intrinsic-size: 700px; }.hero, .site-header { content-visibility: visible; }
@media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; } }
@media (max-width: 860px) { .hero h1 { letter-spacing: -3px; }.hero-layout { gap: 45px; }.label-code { left: -8px; }.label-learning { right: -7px; } }
@media (max-width: 640px) { .container { width: calc(100% - 36px); }.hero-layout { padding-block: 65px 48px; }.hero-copy { width: 100%; }.hero h1 { font-size: clamp(42px, 13vw, 58px); letter-spacing: -2.7px; }.hero-role { font-size: 13px; }.hero-actions { margin-top: 25px; }.hero-bottom { flex-wrap: wrap; }.hero-visual { filter: none; }.profile-panel { box-shadow: 0 0 0 7px #b49cff0a, 0 0 45px #a180ff25, 0 20px 55px #00000085; }.floating-label { font-size: 8px; padding: 10px 13px; }.label-code { left: 1px; }.label-learning { right: 1px; }.section-heading { margin-bottom: 36px; }.skills-grid, .projects-grid { gap: 13px; }.skill-card { min-height: 225px; padding: 21px; }.project-body { padding: 21px; } }
/* Correção final do enquadramento mobile do hero */
@media (max-width: 640px) {
  .hero-visual { overflow: visible; }
  .profile-panel { overflow: hidden; }
  .panel-bottom { left: 22px; right: 22px; bottom: 22px; max-width: calc(100% - 44px); padding: 8px 11px; }
  .panel-bottom > span { min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .panel-bottom strong { max-width: 150px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-size: 8px; }
  .panel-bottom svg { width: 15px; height: 15px; }
  .label-learning { top: 58%; right: 4px; bottom: auto; max-width: 132px; overflow: hidden; white-space: nowrap; padding: 8px 10px; transform: rotate(0); }
}
@media (max-width: 360px) {
  .hero-visual { width: 100%; padding-inline: 8px; }
  .profile-panel { width: min(270px, 82vw); height: min(270px, 82vw); }
  .panel-bottom { left: 18px; right: 18px; bottom: 18px; max-width: calc(100% - 36px); }
  .label-code { left: 2px; top: 42px; }
  .label-learning { right: 2px; top: 60%; max-width: 122px; }
}

```

## `portfolio-ana-gabriela/src/components/About.jsx`

```jsx
import { GraduationCap } from 'lucide-react';

export default function About() {
  return (
    <section id="sobre" className="section about-section">
      <div className="container">
        <div className="section-heading">
          <div>
            <span className="eyebrow">
              <span className="section-number">01</span> SOBRE MIM
            </span>
            <h2>
              Curiosidade que vira
              <br />
              <span className="muted-heading">conhecimento.</span>
            </h2>
          </div>
          <p>Uma estudante de tecnologia em constante aprendizado, construindo conhecimentos passo a passo.</p>
        </div>

        <div className="about-layout">
          <div className="about-copy">
            <p>
              Sou estudante de Análise e Desenvolvimento de Sistemas e venho construindo minha base em tecnologia por meio de estudos e prática. Tenho interesse em desenvolvimento de sistemas e em compreender como aplicações são planejadas e construídas.
            </p>
            <p>
              Também me interesso por banco de dados, infraestrutura e suporte técnico. Quero seguir aprendendo continuamente, explorando diferentes áreas da TI e fortalecendo meus conhecimentos passo a passo.
            </p>
            <div className="interest-tags">
              <span className="interest-tag">Desenvolvimento Web</span>
              <span className="interest-tag">Banco de Dados</span>
              <span className="interest-tag">Infraestrutura e Suporte</span>
            </div>
          </div>

          <article className="education-card">
            <div className="card-icon">
              <GraduationCap aria-hidden="true" />
            </div>
            <span className="eyebrow">Formação</span>
            <h3>Tecnólogo em Análise e Desenvolvimento de Sistemas</h3>
            <span className="status-pill">Em formação</span>
            <div className="education-details">
              <div className="education-row">
                <span>Área de interesse</span>
                <span>Tecnologia da Informação</span>
              </div>
              <div className="education-row">
                <span>Foco atual</span>
                <span>Desenvolvimento Web, Banco de Dados e Infraestrutura</span>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/components/Contact.jsx`

```jsx
import { useState } from 'react';
import { ArrowUpRight, CheckCircle2, CircleHelp, MessageSquare, Send } from 'lucide-react';
import SocialLinks from './SocialLinks';
import { socialLinks } from '../data/portfolio';

export default function Contact({ dedicated = false }) {
  const [form, setForm] = useState({ name: '', email: '', message: '' });
  const [feedback, setFeedback] = useState(null);
  const Heading = dedicated ? 'h1' : 'h2';

  function handleChange(event) {
    const { name, value } = event.target;
    setForm({ ...form, [name]: value });
    if (feedback) setFeedback(null);
  }

  function handleSubmit(event) {
    event.preventDefault();
    if (!form.name.trim() || !form.message.trim()) {
      setFeedback({ type: 'error', text: 'Preencha seu nome e sua mensagem com pelo menos um caractere.' });
      return;
    }
    // Demonstração acadêmica: não há requisição HTTP, backend ou envio de e-mail.
    setFeedback({ type: 'success', text: 'Demonstração concluída! Nenhuma mensagem foi enviada. O formulário está pronto para receber uma integração de envio real.' });
    setForm({ name: '', email: '', message: '' });
  }

  return (
    <section id="contato" className={`section contact-section ${dedicated ? 'dedicated-section' : ''}`}>
      <div className="container contact-layout">
        <div className="contact-copy">
          <span className="eyebrow"><span className="section-number">06</span> CONTATO</span>
          <Heading>Vamos criar<br /><span className="contact-heading-accent">algo juntos<ArrowUpRight aria-hidden="true" /></span>?</Heading>
          <p>Estou sempre aberta a aprender, desenvolver novos projetos e encontrar novas oportunidades na tecnologia.</p>
          <div className="contact-invitation"><span className="contact-invitation-icon"><MessageSquare size={22} /></span><span>Uma boa conversa pode ser<br /><strong>o início de uma nova ideia.</strong></span></div>
          <div className="contact-social-area"><span className="eyebrow">ME ENCONTRE TAMBÉM EM</span><SocialLinks showLabels showPlaceholders className="contact-social" /><div className="contact-details"><span>E-mail: {socialLinks.email}</span><span>WhatsApp: (17) 99220-6125</span></div>{Object.values(socialLinks).some((value) => !value) && <small>Canais não preenchidos aparecem como “a configurar”.<br />Adicione seus dados em src/data/portfolio.js.</small>}</div>
        </div>
        <div className="contact-form-card">
          <div className="form-heading"><span>Deixe sua mensagem</span><Send size={18} /></div>
          <form onSubmit={handleSubmit}>
            <label htmlFor="contact-name">Nome <span>*</span></label>
            <input id="contact-name" name="name" value={form.name} onChange={handleChange} required autoComplete="name" placeholder="Como posso te chamar?" maxLength={100} />
            <label htmlFor="contact-email">E-mail <span>*</span></label>
            <input id="contact-email" name="email" type="email" value={form.email} onChange={handleChange} required autoComplete="email" placeholder="seu@email.com" maxLength={254} />
            <label htmlFor="contact-message">Mensagem <span>*</span></label>
            <textarea id="contact-message" name="message" value={form.message} onChange={handleChange} required rows={4} placeholder="Me conte um pouco sobre sua ideia..." maxLength={2000} />
            <button type="submit" className="button button-primary submit-button">Enviar mensagem <ArrowUpRight size={18} /></button>
            {feedback && <div role="status" className={`form-feedback feedback-${feedback.type}`}><CheckCircle2 size={18} /><span>{feedback.text}</span></div>}
          </form>
          <p className="form-demo-note"><CircleHelp size={14} /><span>Formulário demonstrativo. As mensagens não são enviadas.</span></p>
        </div>
      </div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/components/CurrentlyLearning.jsx`

```jsx
import { useEffect, useState } from 'react';
import { ArrowUpRight, BookOpen } from 'lucide-react';

const learningItems = [
  { name: 'React', value: 80, note: 'componentes & interfaces' },
  { name: 'JavaScript', value: 70, note: 'lógica & interatividade' },
  { name: 'SQL', value: 78, note: 'dados & consultas' },
  { name: 'Node.js', value: 58, note: 'backend em construção' },
];

export default function CurrentlyLearning() {
  const [isVisible, setIsVisible] = useState(false);

  useEffect(() => {
    if (typeof IntersectionObserver === 'undefined') {
      setIsVisible(true);
      return undefined;
    }
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) {
        setIsVisible(true);
        observer.disconnect();
      }
    }, { threshold: 0.2 });
    const element = document.getElementById('currently');
    if (element) observer.observe(element);
    return () => observer.disconnect();
  }, []);

  return (
    <section id="currently" className={`currently-section ${isVisible ? 'is-visible' : ''}`}>
      <div className="container currently-layout">
        <div className="currently-intro">
          <span className="eyebrow"><span className="section-number">03</span> APRENDENDO AGORA</span>
          <h2>Curiosidade em<br /><span>movimento.</span></h2>
          <p>O que estou estudando agora. Pequenas evoluções que, juntas, constroem o próximo capítulo.</p>
          <div className="currently-sign"><BookOpen size={16} /><span>aprendizado contínuo<br /><strong>sem atalhos.</strong></span></div>
        </div>
        <div className="learning-board">
          <div className="learning-board-top"><span>FOCO DE ESTUDO / 2026</span><ArrowUpRight size={16} /></div>
          {learningItems.map((item, index) => (
            <div className="learning-row" key={item.name} style={{ '--delay': `${index * 100}ms`, '--progress': `${item.value}%` }}>
              <div className="learning-label"><span className="learning-index">0{index + 1}</span><strong>{item.name}</strong><small>{item.note}</small><em>{item.value}%</em></div>
              <div className="learning-track"><span /></div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/components/Experience.jsx`

```jsx
import { BookOpen } from 'lucide-react';
import { experiences } from '../data/portfolio.js';

export default function Experience() {
  return (
    <section id="experiencias" className="section experience-section">
      <div className="container">
        <div className="section-heading">
          <div>
            <span className="eyebrow">
              <span className="section-number">05</span> EXPERIÊNCIAS
            </span>
            <h2>
              Uma trajetória
              <br />
              <span className="muted-heading">em construção.</span>
            </h2>
          </div>
          <p>Um espaço para registrar experiências acadêmicas e profissionais ao longo do caminho.</p>
        </div>

        {experiences.length === 0 ? (
          <div className="experience-empty">
            <div className="timeline-line" aria-hidden="true" />
            <div className="timeline-dot" aria-hidden="true" />
            <div className="empty-icon">
              <BookOpen aria-hidden="true" />
            </div>
            <h3>Uma trajetória em construção</h3>
            <p>Este espaço receberá minhas experiências acadêmicas e profissionais.</p>
            <span className="empty-note">
              Experiências não cadastradas. Os dados podem ser adicionados em src/data/portfolio.js.
            </span>
          </div>
        ) : (
          <div className="timeline">
            {experiences.map((experience, index) => {
              const title = experience.activity || experience.title;
              const context = experience.company || experience.context;

              return (
                <article className="timeline-item" key={experience.id || `${title || 'experiencia'}-${index}`}>
                  <div className="timeline-dot" aria-hidden="true" />
                  <div className="timeline-content">
                    {experience.period && <span className="experience-period">{experience.period}</span>}
                    {title && <h3>{title}</h3>}
                    {context && <p className="experience-context">{context}</p>}
                    {experience.description && <p>{experience.description}</p>}
                    {Array.isArray(experience.activities) && experience.activities.length > 0 && (
                      <ul>
                        {experience.activities.map((activity, activityIndex) => (
                          <li key={`${activity}-${activityIndex}`}>{activity}</li>
                        ))}
                      </ul>
                    )}
                  </div>
                </article>
              );
            })}
          </div>
        )}
      </div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/components/Footer.jsx`

```jsx
import SocialLinks from './SocialLinks.jsx';

export default function Footer() {
  return (
    <footer className="site-footer">
      <div className="container">
        <div className="footer-main">
          <div className="footer-brand">
            <span className="brand-mark">ag.</span>
            <span>Ana Gabriela</span>
          </div>
          <div className="footer-copy">
            <p>© 2026 Ana Gabriela Lança Adamis</p>
            <p>Desenvolvido com React + Vite</p>
            <p className="footer-motto">Made with code & creativity.</p>
          </div>
          <SocialLinks className="footer-social" showPlaceholders />
        </div>
      </div>
    </footer>
  );
}

```

## `portfolio-ana-gabriela/src/components/Header.jsx`

```jsx
import { useEffect, useState } from 'react';
import { ArrowUpRight, Menu, X } from 'lucide-react';
import { Link, useLocation } from 'react-router-dom';

const navigation = [
  { label: 'Início', to: '/' },
  { label: 'Sobre', to: '/#sobre' },
  { label: 'Habilidades', to: '/#habilidades' },
  { label: 'Projetos', to: '/projetos' },
  { label: 'Experiências', to: '/#experiencias' },
];

export default function Header() {
  const [isMenuOpen, setIsMenuOpen] = useState(false);
  const location = useLocation();

  useEffect(() => {
    if (!isMenuOpen) return;
    function closeOnEscape(event) {
      if (event.key === 'Escape') setIsMenuOpen(false);
    }
    document.addEventListener('keydown', closeOnEscape);
    return () => document.removeEventListener('keydown', closeOnEscape);
  }, [isMenuOpen]);

  function isActive(to) {
    return `${location.pathname}${location.hash}` === to;
  }

  return (
    <header className="site-header">
      <div className="container header-inner">
        <Link to="/" className="brand" onClick={() => setIsMenuOpen(false)} aria-label="Ana Gabriela, início">
          <span className="brand-mark">ag<span>.</span></span>
          <span className="brand-name">Ana Gabriela</span>
        </Link>
        <nav id="navegacao" className={`navigation ${isMenuOpen ? 'is-open' : ''}`} aria-label="Navegação principal">
          {navigation.map(({ label, to }) => (
            <Link key={label} to={to} className={isActive(to) ? 'nav-link active' : 'nav-link'}
              aria-current={isActive(to) ? 'page' : undefined} onClick={() => setIsMenuOpen(false)}>
              {label}
            </Link>
          ))}
          <Link to="/contato" className={`header-contact ${isActive('/contato') ? 'active' : ''}`} onClick={() => setIsMenuOpen(false)}>
            Contato <ArrowUpRight size={15} />
          </Link>
        </nav>
        <button type="button" className="menu-toggle" aria-controls="navegacao" aria-expanded={isMenuOpen}
          aria-label={isMenuOpen ? 'Fechar menu' : 'Abrir menu'} onClick={() => setIsMenuOpen(!isMenuOpen)}>
          {isMenuOpen ? <X size={23} /> : <Menu size={23} />}
        </button>
      </div>
    </header>
  );
}

```

## `portfolio-ana-gabriela/src/components/Hero.jsx`

```jsx
import { useState } from 'react';
import { ArrowDown, ArrowUpRight, Braces, Code2, ImagePlus, Sparkles } from 'lucide-react';
import { Link } from 'react-router-dom';
import SocialLinks from './SocialLinks';
import localAbstractImage from '../assets/abstract-hero.webp';

// O glob não quebra o build quando a foto ainda não existe.
// Ao adicionar src/assets/profile.jpg, o Vite passa a utilizá-la automaticamente.
const profileImages = import.meta.glob('../assets/profile.jpg', { eager: true, query: '?url', import: 'default' });
const profileImage = profileImages['../assets/profile.jpg'];
const abstractImage = '/manus-storage/async-images/vPIsIKrFxAir9q8VSnMOb5/image-1.webp';

export default function Hero() {
  const [photoFailed, setPhotoFailed] = useState(false);
  const [artFailed, setArtFailed] = useState(false);
  const hasPhoto = profileImage && !photoFailed;

  return (
    <section id="inicio" className="hero">
      <div className="hero-glow" aria-hidden="true" />
      <div className="container hero-layout">
        <div className="hero-copy">
          <div className="hero-kicker"><span className="status-dot" /> APRENDENDO. CRIANDO. EVOLUINDO.</div>
          <p className="hero-greeting">Olá, eu sou</p>
          <h1>ANA GABRIELA<span className="hero-surname">Lança Adamis<span className="name-dot">.</span></span></h1>
          <p className="hero-role">Estudante de Análise e Desenvolvimento de Sistemas</p>
          <p className="hero-mantra">Transformando ideias em experiências digitais.</p>
          <p className="hero-description">Atualmente desenvolvo meus conhecimentos em programação, banco de dados, desenvolvimento web e infraestrutura de TI, buscando transformar conhecimentos em soluções práticas.</p>
          <div className="hero-actions">
            <Link to="/projetos" className="button button-primary">Conheça meu trabalho <ArrowUpRight size={18} /></Link>
            <Link to="/contato" className="button button-secondary">Entre em contato <ArrowUpRight size={18} /></Link>
          </div>
          <div className="hero-bottom"><span className="hero-bottom-line" /><span>Construindo meu caminho na tecnologia</span><SocialLinks /></div>
        </div>
        <div className="hero-visual">
          <div className="visual-corner corner-top" aria-hidden="true" /><div className="visual-corner corner-bottom" aria-hidden="true" />
          <div className="floating-label label-code"><Code2 size={18} /><span>ideias em <strong>código</strong></span></div>
          <div className={`profile-panel ${hasPhoto ? 'has-photo' : ''}`}>
            <div className="panel-top"><span className="panel-dot" /> PORTFÓLIO PESSOAL <span className="panel-index">/ 01</span></div>
            {hasPhoto ? (
              <img className="profile-photo" src={profileImage} alt="Foto de perfil de Ana Gabriela Lança Adamis" loading="eager" decoding="async" fetchPriority="high" onError={() => setPhotoFailed(true)} />
            ) : (
              <div className="profile-placeholder">
                <img className="abstract-art" src={artFailed ? localAbstractImage : abstractImage} onError={() => setArtFailed(true)} alt="" aria-hidden="true" />
                <div className="abstract-fallback" aria-hidden="true"><Braces size={72} strokeWidth={0.8} /></div>
                <div className="placeholder-caption"><ImagePlus size={19} /><span>Sua foto entra aqui<small>Adicionar em src/assets/profile.jpg</small></span></div>
              </div>
            )}
            <div className="panel-bottom"><span>ANA GABRIELA<strong>Desenvolvimento & tecnologia</strong></span><ArrowUpRight size={22} /></div>
          </div>
          <div className="floating-label label-learning"><Sparkles size={16} /><span>Sempre em <strong>desenvolvimento</strong></span></div>
          <span className="visual-coordinate" aria-hidden="true">&lt; construindo o próximo capítulo /&gt;</span>
        </div>
      </div>
      <div className="container hero-scroll"><Link to="/#sobre"><span>EXPLORE O PORTFÓLIO</span><ArrowDown size={15} /></Link><span className="hero-edition">REACT + VITE <span>/</span> 2026</span></div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/components/ProjectCard.jsx`

```jsx
import { useState } from 'react';
import { ArrowUpRight, ChevronDown, Database, Github, LayoutGrid, Terminal } from 'lucide-react';

function ProjectPreview({ visual }) {
  return (
    <div className={`project-preview preview-${visual}`} aria-hidden="true">
      {visual === 'web' && <div className="mini-browser">
        <div className="mini-browser-bar"><span /><span /><span /><i>localhost / sistema-web</i></div>
        <div className="mini-dashboard"><div className="mini-sidebar"><LayoutGrid size={16} /><b /><b /><b /></div>
          <div className="mini-dashboard-content"><span className="mini-label">VISÃO GERAL</span><div className="mini-stat-row"><i /><i /><i /></div><div className="mini-chart"><b /><b /><b /><b /><b /><b /><b /></div></div>
        </div>
      </div>}
      {visual === 'database' && <div className="mini-database"><div className="database-orb"><Database size={38} strokeWidth={1.2} /></div>
        <div className="mini-query"><span><Terminal size={12} /> consulta.sql</span><code><em>SELECT</em> conhecimento<br /><em>FROM</em> aprendizado<br /><em>WHERE</em> curiosidade = <strong>true</strong>;</code></div>
      </div>}
      {visual === 'portfolio' && <div className="mini-portfolio"><div className="mini-portfolio-nav"><b>ag.</b><span /><span /><span /></div><div className="mini-portfolio-main"><div><small>OLÁ, EU SOU A</small><strong>Ana<br />Gabriela<span>.</span></strong><i /><button tabIndex={-1} disabled>meu portfólio ↗</button></div><div className="mini-portfolio-art">&lt;/&gt;</div></div></div>}
    </div>
  );
}

// O componente recebe o projeto por props; cada card mantém seu próprio estado.
export default function ProjectCard({ project, number = 1 }) {
  const [showDetails, setShowDetails] = useState(false);
  const detailsId = `details-${project.id}`;

  return (
    <article className={`project-card ${showDetails ? 'details-open' : ''}`}>
      <ProjectPreview visual={project.visual} />
      <div className="project-body">
        <div className="project-meta"><span>{project.type}</span><span className="project-number">{String(number).padStart(2, '0')}</span></div>
        <h3>{project.name}</h3>
        <p className="project-description">{project.description}</p>
        <div className="technology-tags">{project.technologies.map((tech) => <span key={tech}>{tech}</span>)}</div>
        <div className="project-card-actions">
          <button type="button" className="details-button" aria-expanded={showDetails} aria-controls={detailsId}
            onClick={() => setShowDetails(!showDetails)}>{showDetails ? 'Ocultar detalhes' : 'Ver detalhes'}<ChevronDown size={16} /></button>
          {project.github && <a className="project-github" href={project.github} target="_blank" rel="noreferrer" aria-label={`Ver ${project.name} no GitHub`}><Github size={17} /><ArrowUpRight size={14} /></a>}
        </div>
        <div id={detailsId} className="project-details" hidden={!showDetails}><span className="eyebrow">SOBRE O PROJETO</span><p>{project.details}</p></div>
      </div>
    </article>
  );
}

```

## `portfolio-ana-gabriela/src/components/Projects.jsx`

```jsx
import { useState } from 'react';
import { ArrowUpRight, FolderCode } from 'lucide-react';
import { Link } from 'react-router-dom';
import { projects, projectCategories } from '../data/portfolio';
import ProjectCard from './ProjectCard';

export default function Projects({ dedicated = false }) {
  const [activeCategory, setActiveCategory] = useState('Todos');
  const visibleProjects = projects.filter((project) =>
    activeCategory === 'Todos' || project.categories.includes(activeCategory),
  );
  const Heading = dedicated ? 'h1' : 'h2';

  return (
    <section id="projetos" className={`section projects-section ${dedicated ? 'dedicated-section' : ''}`}>
      <div className="container">
        <div className="section-heading">
          <div>
            <span className="eyebrow"><span className="section-number">04</span> PROJETOS</span>
            <Heading>Ideias em prática.<br /><span className="muted-heading">Aprendizado em código.</span></Heading>
          </div>
          <div className="heading-aside"><p>Pequenos projetos, novos desafios.<br />Cada linha de código é uma oportunidade de aprender.</p>
            {!dedicated && <Link to="/projetos" className="text-link">Todos os projetos <ArrowUpRight size={16} /></Link>}
          </div>
        </div>
        <div className="project-toolbar">
          <div className="project-filters" role="group" aria-label="Filtrar projetos por tecnologia">
            {projectCategories.map((category) => (
              <button type="button" key={category} className={`filter-button ${activeCategory === category ? 'selected' : ''}`}
                aria-pressed={activeCategory === category} onClick={() => setActiveCategory(category)}>{category}</button>
            ))}
          </div>
          <span className="project-count" aria-live="polite">{visibleProjects.length} {visibleProjects.length === 1 ? 'projeto' : 'projetos'}</span>
        </div>
        <div className="projects-grid">
          {visibleProjects.map((project) => <ProjectCard key={project.id} project={project} number={projects.indexOf(project) + 1} />)}
          {visibleProjects.length === 0 && <p className="no-results">Nenhum projeto nesta categoria.</p>}
        </div>
        <p className="projects-notice"><FolderCode size={15} /> Projetos de exemplo para fins acadêmicos. Substitua pelos seus projetos reais.</p>
      </div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/components/SkillCard.jsx`

```jsx
import {
  Atom,
  Braces,
  Code2,
  Database,
  FileText,
  GitBranch,
  Github,
  Headphones,
  Monitor,
  Network,
  Server,
  ChevronDown,
} from 'lucide-react';

const iconMap = {
  Code2,
  Braces,
  Atom,
  Server,
  Database,
  GitBranch,
  Github,
  Monitor,
  Network,
  Headphones,
  FileText,
};

export default function SkillCard({ name, description, level, category, iconKey, isExpanded = false, onToggle }) {
  const Icon = iconMap[iconKey] || Code2;

  return (
    <article className={`skill-card ${isExpanded ? 'is-expanded' : ''}`}>
      <div className="skill-icon">
        <Icon aria-hidden="true" />
      </div>
      <span className="skill-category">{category}</span>
      <h3>{name}</h3>
      <p>{description}</p>
      <span className="skill-level" data-level={level}>
        {level}
      </span>
      {onToggle && <button type="button" className="skill-toggle" onClick={onToggle} aria-expanded={isExpanded}>
        {isExpanded ? 'Ocultar' : 'Saiba mais'} <ChevronDown size={13} />
      </button>}
      {isExpanded && <div className="skill-expanded">Prática constante com exercícios, pequenos projetos e revisão dos fundamentos.</div>}
    </article>
  );
}

```

## `portfolio-ana-gabriela/src/components/Skills.jsx`

```jsx
import { useState } from 'react';
import { skills } from '../data/portfolio.js';
import SkillCard from './SkillCard.jsx';

export default function Skills() {
  const [expandedSkill, setExpandedSkill] = useState(null);

  return (
    <section id="habilidades" className="section skills-section">
      <div className="container">
        <div className="section-heading">
          <div>
            <span className="eyebrow">
              <span className="section-number">02</span> HABILIDADES
            </span>
            <h2>
              Minhas habilidades
              <br />
              <span className="muted-heading">em movimento.</span>
            </h2>
          </div>
          <p>Tecnologias que estudo, utilizo e continuo aprimorando.</p>
        </div>

        <div className="skills-grid">
          {skills.map((skill) => (
            <SkillCard {...skill} key={skill.name} isExpanded={expandedSkill === skill.name} onToggle={() => setExpandedSkill(expandedSkill === skill.name ? null : skill.name)} />
          ))}
        </div>
      </div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/components/SocialLinks.jsx`

```jsx
import { Github, Instagram, Linkedin, Mail, MessageCircle } from 'lucide-react';
import { socialLinks } from '../data/portfolio.js';

const items = [
  { key: 'github', label: 'GitHub', Icon: Github },
  { key: 'linkedin', label: 'LinkedIn', Icon: Linkedin },
  { key: 'email', label: 'E-mail', Icon: Mail },
  { key: 'whatsapp', label: 'WhatsApp', Icon: MessageCircle },
  { key: 'instagram', label: 'Instagram', Icon: Instagram },
];

export default function SocialLinks({ className = '', showLabels = false, showPlaceholders = false }) {
  const rootClassName = ['social-links', className].filter(Boolean).join(' ');

  return (
    <div className={rootClassName}>
      {items.map(({ key, label, Icon }) => {
        const value = socialLinks[key];
        const href = value
          ? key === 'email'
            ? `mailto:${value}`
            : value
          : '';

        if (href) {
          const isExternal = key !== 'email';

          return (
            <a
              className="social-link"
              href={href}
              key={key}
              aria-label={label}
              title={label}
              {...(isExternal ? { target: '_blank', rel: 'noreferrer' } : {})}
            >
              <Icon aria-hidden="true" />
              {showLabels && <span>{label}</span>}
            </a>
          );
        }

        if (!showPlaceholders) return null;

        return (
          <span className="social-link social-link-placeholder" key={key} aria-disabled="true">
            <Icon aria-hidden="true" />
            <span>{label} · a configurar</span>
          </span>
        );
      })}
    </div>
  );
}

```

## `portfolio-ana-gabriela/src/components/SpotlightQuote.jsx`

```jsx
import { Sparkles } from 'lucide-react';

export default function SpotlightQuote() {
  return (
    <section className="spotlight-quote" aria-label="Frase de destaque">
      <div className="quote-orbit quote-orbit-one" aria-hidden="true" />
      <div className="quote-orbit quote-orbit-two" aria-hidden="true" />
      <div className="container quote-inner">
        <Sparkles size={17} aria-hidden="true" />
        <blockquote>“Sempre aprendendo.<br /><span>Sempre construindo.</span>”</blockquote>
        <span className="quote-line" />
      </div>
    </section>
  );
}

```

## `portfolio-ana-gabriela/src/data/portfolio.js`

```javascript
export const socialLinks = {
  github: '',
  linkedin: '',
  email: 'agti.gabi@gmail.com',
  whatsapp: 'https://w.app/gabti',
  instagram: 'https://www.instagram.com/gaabyy023?fqnt=aGF3ZHFjeHZsNTl6',
};

export const profile = {
  name: 'Ana Gabriela Lança Adamis',
  shortName: 'Ana Gabriela',
  role: 'Estudante de Análise e Desenvolvimento de Sistemas',
};

export const skills = [
  {
    name: 'HTML',
    description: 'Conhecimentos em construção sobre a estruturação de páginas para a web.',
    level: 'Conhecimento',
    category: 'Frontend',
    iconKey: 'Code2',
  },
  {
    name: 'CSS',
    description: 'Estudos de estilos, organização visual e apresentação de páginas web.',
    level: 'Conhecimento',
    category: 'Frontend',
    iconKey: 'Braces',
  },
  {
    name: 'JavaScript',
    description: 'Aprendizado de lógica e interatividade para aplicações web.',
    level: 'Em desenvolvimento',
    category: 'Frontend',
    iconKey: 'Atom',
  },
  {
    name: 'React',
    description: 'Prática com componentes e construção de interfaces utilizando React.',
    level: 'Em desenvolvimento',
    category: 'Frontend',
    iconKey: 'Atom',
  },
  {
    name: 'Node.js',
    description: 'Estudos sobre execução de JavaScript no ambiente de servidor.',
    level: 'Estudando',
    category: 'Backend',
    iconKey: 'Server',
  },
  {
    name: 'Express.js',
    description: 'Exploração de rotas e recursos para aplicações web no backend.',
    level: 'Estudando',
    category: 'Backend',
    iconKey: 'Server',
  },
  {
    name: 'SQL',
    description: 'Aprendizado de consultas e manipulação de dados com SQL.',
    level: 'Estudando',
    category: 'Dados',
    iconKey: 'Database',
  },
  {
    name: 'Banco de Dados',
    description: 'Estudos de organização, modelagem e consulta de dados.',
    level: 'Estudando',
    category: 'Dados',
    iconKey: 'Database',
  },
  {
    name: 'Git',
    description: 'Conhecimentos em construção sobre controle de versão de projetos.',
    level: 'Conhecimento',
    category: 'Ferramentas',
    iconKey: 'GitBranch',
  },
  {
    name: 'GitHub',
    description: 'Familiarização com repositórios e colaboração em projetos de código.',
    level: 'Conhecimento',
    category: 'Ferramentas',
    iconKey: 'Github',
  },
  {
    name: 'Windows',
    description: 'Conhecimentos em construção sobre o uso do sistema operacional Windows.',
    level: 'Conhecimento',
    category: 'Infraestrutura',
    iconKey: 'Monitor',
  },
  {
    name: 'Redes',
    description: 'Estudos dos fundamentos de redes e conectividade.',
    level: 'Estudando',
    category: 'Infraestrutura',
    iconKey: 'Network',
  },
  {
    name: 'Suporte Técnico',
    description: 'Aprendizado contínuo sobre suporte e resolução de questões técnicas.',
    level: 'Em desenvolvimento',
    category: 'Infraestrutura',
    iconKey: 'Headphones',
  },
  {
    name: 'Microsoft Office',
    description: 'Familiarização com ferramentas de produtividade do Microsoft Office.',
    level: 'Conhecimento',
    category: 'Ferramentas',
    iconKey: 'FileText',
  },
];

export const experiences = [];

export const projects = [
  {
    id: 'sistema-web',
    name: 'Sistema Web',
    description: 'Aplicação web desenvolvida durante os estudos de desenvolvimento web, utilizando conceitos de frontend e backend.',
    technologies: ['HTML', 'CSS', 'JavaScript', 'Node.js', 'Express'],
    categories: ['JavaScript', 'Backend'],
    type: 'Exemplo acadêmico',
    details: 'Exemplo de aplicação para praticar interfaces, rotas e integração entre frontend e backend. Substitua esta descrição pelo objetivo e pelas funcionalidades do seu projeto real.',
    github: '',
    visual: 'web',
  },
  {
    id: 'banco-de-dados',
    name: 'Banco de Dados',
    description: 'Projeto acadêmico envolvendo modelagem, consultas e manipulação de banco de dados utilizando SQL.',
    technologies: ['SQL', 'Banco de Dados'],
    categories: ['Banco de Dados'],
    type: 'Exemplo acadêmico',
    details: 'Exemplo de estudo com foco em modelagem relacional e consultas. Substitua esta descrição pelos objetivos, funcionalidades e detalhes do seu projeto real.',
    github: '',
    visual: 'database',
  },
  {
    id: 'portfolio-react',
    name: 'Portfólio React',
    description: 'Portfólio pessoal desenvolvido com React e Vite para aplicação prática de componentes, props e gerenciamento de estado.',
    technologies: ['React', 'Vite', 'JavaScript', 'CSS'],
    categories: ['React', 'JavaScript'],
    type: 'Exemplo acadêmico',
    details: 'Exemplo de projeto para praticar construção de interfaces, useState, props e React Router. Substitua esta descrição pelas funcionalidades efetivamente implementadas no seu projeto real.',
    github: '',
    visual: 'portfolio',
  },
];

export const projectCategories = [
  'Todos',
  'React',
  'JavaScript',
  'Backend',
  'Banco de Dados',
];

```

## `portfolio-ana-gabriela/src/index.css`

```css
@font-face { font-family: 'Space Grotesk'; src: url('./assets/fonts/space-grotesk-400.woff2'); font-weight: 400; font-display: swap; }
@font-face { font-family: 'Space Grotesk'; src: url('./assets/fonts/space-grotesk-500.woff2'); font-weight: 500; font-display: swap; }
@font-face { font-family: 'Space Grotesk'; src: url('./assets/fonts/space-grotesk-600.woff2'); font-weight: 600; font-display: swap; }
@font-face { font-family: 'Space Grotesk'; src: url('./assets/fonts/space-grotesk-700.woff2'); font-weight: 700; font-display: swap; }
@font-face { font-family: 'Manrope'; src: url('./assets/fonts/manrope-400.woff2'); font-weight: 400; font-display: swap; }
@font-face { font-family: 'Manrope'; src: url('./assets/fonts/manrope-500.woff2'); font-weight: 500; font-display: swap; }
@font-face { font-family: 'Manrope'; src: url('./assets/fonts/manrope-600.woff2'); font-weight: 600; font-display: swap; }
@font-face { font-family: 'Manrope'; src: url('./assets/fonts/manrope-700.woff2'); font-weight: 700; font-display: swap; }

:root {
  font-family: 'Manrope', sans-serif;
  color: #f2f3f8;
  background: #080b14;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  --bg: #080b14;
  --surface: #0e1320;
  --surface-raised: #121827;
  --border: #ffffff12;
  --text: #f2f3f8;
  --muted: #939bab;
  --blue: #6577f8;
  --violet: #b2a4f4;
  --display: 'Space Grotesk', sans-serif;
}
* { box-sizing: border-box; }
body { margin: 0; min-width: 320px; }
button, input, textarea { font: inherit; }
button, a, input, textarea { -webkit-tap-highlight-color: transparent; }
button { cursor: pointer; }
a { color: inherit; text-decoration: none; }
button { color: inherit; }
img { max-width: 100%; }
svg { flex-shrink: 0; vertical-align: middle; }
::selection { background: #6676f864; color: white; }
:focus-visible { outline: 2px solid #a4afff; outline-offset: 5px; }
[hidden] { display: none !important; }
.container { width: calc(100% - 112px); max-width: 1184px; margin-inline: auto; }
.section { padding: 104px 0; scroll-margin-top: 86px; }
.section-heading { display: flex; align-items: flex-end; justify-content: space-between; gap: 48px; margin-bottom: 46px; }
.eyebrow { display: inline-flex; align-items: center; gap: 11px; font-size: 10px; font-weight: 700; letter-spacing: 2px; color: #b8c0cf; text-transform: uppercase; }
.section-number { font-family: var(--display); font-size: 11px; letter-spacing: 0; color: var(--violet); padding-right: 11px; border-right: 1px solid #ffffff20; }
h1, h2, h3, p { margin: 0; }
h1, h2, h3 { font-family: var(--display); font-weight: 500; }
h2, .dedicated-section h1 { margin-top: 18px; font-size: clamp(32px, 3.2vw, 43px); letter-spacing: -1.6px; line-height: 1.21; }
.muted-heading { color: #888fa0; }
.section-heading > p, .heading-aside p { max-width: 320px; color: var(--muted); font-size: 13px; line-height: 1.9; }
.button { display: inline-flex; justify-content: center; align-items: center; gap: 16px; border: 1px solid transparent; border-radius: 7px; padding: 16px 22px; min-height: 49px; font-size: 12px; font-weight: 600; transition: background .2s, transform .2s, border-color .2s, box-shadow .2s; }
.button:hover { transform: translateY(-2px); }
.button-primary { background: #6676ed; color: white; box-shadow: 0 6px 26px #4354e51a; }
.button-primary:hover { background: #7888ff; box-shadow: 0 6px 26px #4354e53a; }
.button-secondary { border-color: #ffffff24; background: #ffffff02; }
.button-secondary:hover { background: #ffffff08; border-color: #6977bd; }
.text-link { display: inline-flex; gap: 8px; align-items: center; font-size: 12px; color: #c4caff; transition: color .2s; }
.text-link:hover { color: white; }
.skip-link { position: fixed; top: -100px; left: 20px; z-index: 99; padding: 12px 20px; color: #fff; background: #4759d5; border-radius: 6px; }
.skip-link:focus { top: 12px; }

/* Navegação fixa */
.site-header { height: 82px; position: fixed; inset: 0 0 auto; z-index: 20; background: #080b14ee; backdrop-filter: blur(18px); border-bottom: 1px solid var(--border); }
.header-inner { height: 100%; display: flex; align-items: center; justify-content: space-between; gap: 28px; }
.brand, .footer-brand { display: inline-flex; align-items: center; gap: 13px; }
.brand-mark { font-family: var(--display); font-size: 31px; font-weight: 700; letter-spacing: -2.5px; color: #f2f3f9; }
.brand-mark > span { color: var(--violet); }
.brand-name { border-left: 1px solid #ffffff20; padding-left: 13px; font-size: 12px; font-weight: 600; letter-spacing: -.2px; }
.navigation { display: flex; gap: 28px; align-items: center; }
.nav-link { position: relative; font-size: 11px; color: #a4acbc; padding: 8px 0; transition: color .2s; }
.nav-link:hover, .nav-link.active { color: #f4f5fb; }
.nav-link.active::after { content: ''; position: absolute; bottom: -5px; left: calc(50% - 2px); width: 4px; height: 4px; border-radius: 50%; background: var(--violet); }
.header-contact { font-size: 11px; display: inline-flex; gap: 14px; align-items: center; padding: 11px 17px; margin-left: 6px; border: 1px solid #ffffff23; border-radius: 6px; transition: border-color .2s, background .2s; }
.header-contact:hover, .header-contact.active { border-color: #7583f37a; background: #6577f812; }
.menu-toggle { display: none; background: transparent; border: 1px solid var(--border); border-radius: 6px; width: 42px; height: 42px; align-items: center; justify-content: center; }

/* Apresentação e placeholder de perfil */
.hero { position: relative; overflow: hidden; padding-top: 82px; border-bottom: 1px solid var(--border); }
.hero-glow { position: absolute; top: -120px; right: -210px; width: 900px; height: 900px; background: radial-gradient(ellipse, #4258bc12 0, #15163107 45%, transparent 69%); pointer-events: none; }
.hero-layout { position: relative; display: flex; justify-content: space-between; align-items: center; gap: 82px; padding-block: 91px 76px; }
.hero-copy { width: 58%; max-width: 615px; animation: fade-up .65s ease both; }
.hero-kicker { font-size: 9px; font-weight: 700; letter-spacing: 2.1px; display: inline-flex; align-items: center; gap: 9px; color: #b6bdcc; padding: 9px 12px; border: 1px solid #ffffff13; border-radius: 4px; background: #ffffff02; margin-bottom: 27px; }
.status-dot { width: 5px; height: 5px; border-radius: 50%; background: #8fcbb4; box-shadow: 0 0 9px #6fdebd55; }
.hero-greeting { font-size: 16px; color: #a3aabb; margin-bottom: 11px; }
.hero h1 { font-size: clamp(42px, 4.6vw, 65px); line-height: 1.12; font-weight: 500; letter-spacing: -2.9px; }
.hero-surname { display: block; background: linear-gradient(100deg, #b9b1ff, #8a99f6 70%); background-clip: text; -webkit-text-fill-color: transparent; }
.name-dot { color: var(--blue); -webkit-text-fill-color: var(--blue); }
.hero-role { font-size: 15px; line-height: 1.8; color: #c3cad8; margin-top: 24px; max-width: 500px; }
.hero-description { font-size: 12px; line-height: 1.95; color: #8e97a9; margin-top: 15px; max-width: 485px; }
.hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 29px; }
.hero-bottom { margin-top: 30px; font-size: 10px; color: #8e97a9; display: flex; gap: 10px; align-items: center; }
.hero-bottom-line { width: 24px; height: 1px; background: #5b6381; }
.hero-bottom .social-links { margin-left: 8px; }
.hero-bottom .social-link { padding: 3px; }
.hero-visual { position: relative; width: 355px; flex-shrink: 0; padding: 15px; margin-right: 23px; animation: fade-up .8s .12s ease both; }
.profile-panel { position: relative; border: 1px solid #7885ba30; background: #0b1020; border-radius: 12px; overflow: hidden; transform: rotate(3deg); box-shadow: 0 20px 90px #00000050; }
.panel-top { display: flex; align-items: center; gap: 7px; font-size: 7px; font-weight: 600; letter-spacing: 1.4px; padding: 16px 19px; color: #a8b3cf; border-bottom: 1px solid #ffffff0b; }
.panel-dot { height: 4px; width: 4px; background: #7a8cba; border-radius: 50%; }
.panel-index { margin-left: auto; color: #7b839a; }
.profile-placeholder { position: relative; height: 325px; overflow: hidden; background: radial-gradient(ellipse at 60% 35%, #1e2a6140, #0b1020 80%); }
.abstract-art { width: 100%; height: 100%; object-fit: cover; display: block; }
.abstract-fallback { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; color: #9fafff; pointer-events: none; opacity: .12; }
.placeholder-caption { position: absolute; bottom: 17px; inset-inline: 19px; display: flex; gap: 10px; padding: 12px; background: #0d132bce; backdrop-filter: blur(10px); border: 1px solid #ffffff17; border-radius: 7px; align-items: center; color: #a8b7dc; }
.placeholder-caption > span { font-size: 10px; color: #e2e7f6; }
.placeholder-caption small { display: block; font-size: 7px; margin-top: 5px; color: #929dbb; }
.panel-bottom { display: flex; justify-content: space-between; align-items: center; padding: 18px 19px; border-top: 1px solid #ffffff0e; background: #0d1322; }
.panel-bottom > span { color: #8491ae; font-size: 7px; font-weight: 600; letter-spacing: 1.6px; }
.panel-bottom strong { display: block; color: #dbe1f0; font-size: 11px; margin-top: 6px; font-weight: 500; letter-spacing: 0; }
.panel-bottom svg { color: #9ba8d4; }
.profile-photo { display: block; width: 100%; height: 325px; object-fit: cover; object-position: center 30%; }
.floating-label { position: absolute; z-index: 2; display: flex; align-items: center; gap: 11px; font-size: 9px; padding: 13px 17px; border: 1px solid #899cc333; background: #111827ed; backdrop-filter: blur(10px); border-radius: 8px; box-shadow: 0 8px 25px #00000038; }
.floating-label svg { color: #9caaff; }
.floating-label strong { color: #dde3f4; font-weight: 600; }
.label-code { top: 83px; left: -41px; transform: rotate(-4deg); color: #9eaac2; }
.label-learning { bottom: 36px; right: -48px; transform: rotate(-3deg); color: #9eaac2; }
.label-learning svg { color: var(--violet); }
.visual-corner { position: absolute; width: 32px; height: 32px; border-color: #6474a65c; border-style: solid; z-index: 1; }
.corner-top { top: 3px; left: 1px; border-width: 1px 0 0 1px; }
.corner-bottom { bottom: 0; right: -3px; border-width: 0 1px 1px 0; }
.visual-coordinate { display: block; font-family: monospace; position: absolute; bottom: -23px; right: 15px; color: #6d7793; font-size: 8px; letter-spacing: 1px; }
.hero-scroll { position: relative; display: flex; align-items: center; justify-content: space-between; height: 71px; border-top: 1px solid var(--border); }
.hero-scroll > a { display: flex; gap: 13px; align-items: center; font-size: 8px; letter-spacing: 1.8px; color: #a3acbf; }
.hero-scroll > a:hover svg { transform: translateY(3px); }
.hero-scroll svg { transition: transform .2s; }
.hero-edition { color: #6d778e; font-size: 8px; letter-spacing: 1.5px; }
.hero-edition > span { margin-inline: 12px; color: #4c5771; }

/* Sobre e formação */
.about-layout { display: flex; gap: 76px; align-items: center; }
.about-copy { flex: 1; }
.about-copy p { font-size: 14px; color: #a7b0c1; line-height: 2; }
.about-copy p + p { margin-top: 17px; }
.interest-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 25px; }
.interest-tag { color: #9faac5; font-size: 9px; padding: 8px 11px; border: 1px solid #ffffff13; border-radius: 5px; background: #ffffff02; }
.education-card { width: 430px; padding: 30px; border: 1px solid #7882b22b; border-radius: 11px; background: linear-gradient(135deg, #171e30a0, #0d122180); position: relative; overflow: hidden; }
.card-icon { float: right; border: 1px solid #ffffff15; background: #7583ff0b; color: #adb3e5; padding: 10px; border-radius: 8px; }
.card-icon svg { width: 22px; height: 22px; }
.education-card .eyebrow { color: #969fbb; font-size: 8px; }
.education-card h3 { font-size: 21px; line-height: 1.4; max-width: 290px; letter-spacing: -.4px; margin-top: 13px; }
.status-pill { display: inline-flex; align-items: center; gap: 6px; font-size: 8px; background: #837be616; border: 1px solid #938af229; color: #b7b0f5; padding: 5px 8px; border-radius: 4px; margin-top: 14px; }
.status-pill::before { content: ''; width: 4px; height: 4px; border-radius: 50%; background: #b7b0f5; }
.education-details { border-top: 1px solid var(--border); padding-top: 18px; margin-top: 23px; }
.education-row { display: flex; justify-content: space-between; gap: 25px; font-size: 9px; line-height: 1.8; }
.education-row + .education-row { margin-top: 12px; }
.education-row span:first-child { color: #8993aa; white-space: nowrap; }
.education-row span:last-child { color: #c1c9dc; text-align: right; max-width: 230px; }

/* Habilidades */
.skills-section { background: #0b0f19; border-block: 1px solid var(--border); }
.skills-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; }
.skill-card { display: flex; flex-direction: column; position: relative; background: linear-gradient(125deg, #1319279e, #0f1420); border: 1px solid #ffffff10; border-radius: 9px; padding: 24px; transition: transform .2s, border-color .2s, background .2s; }
.skill-card:hover { transform: translateY(-4px); border-color: #8090ed50; background: #151c2c; }
.skill-icon { width: 38px; height: 38px; display: flex; align-items: center; justify-content: center; border: 1px solid #798dc526; border-radius: 8px; background: #7688bc0a; color: #a3b2ed; margin-bottom: 20px; }
.skill-icon svg { width: 20px; height: 20px; stroke-width: 1.6; }
.skill-category { position: absolute; top: 28px; right: 21px; font-size: 7px; letter-spacing: .8px; text-transform: uppercase; color: #78849e; }
.skill-card h3 { font-size: 16px; font-weight: 500; letter-spacing: -.2px; }
.skill-card p { font-size: 10px; line-height: 1.8; color: #8e99af; margin-top: 9px; margin-bottom: 20px; }
.skill-level { display: inline-flex; align-self: flex-start; align-items: center; gap: 6px; color: #a0adc8; font-size: 8px; margin-top: auto; }
.skill-level::before { content: ''; width: 4px; height: 4px; border-radius: 50%; background: #7e91bc; }
.skill-level[data-level='Conhecimento'] { color: #98bdae; }
.skill-level[data-level='Conhecimento']::before { background: #7aaa95; }
.skill-level[data-level='Em desenvolvimento'] { color: #b1a9d6; }
.skill-level[data-level='Em desenvolvimento']::before { background: #a297cf; }

/* Projetos e filtros */
.heading-aside { display: flex; flex-direction: column; gap: 13px; }
.project-toolbar { display: flex; align-items: center; justify-content: space-between; gap: 24px; margin-bottom: 28px; }
.project-filters { display: flex; gap: 6px; flex-wrap: wrap; }
.filter-button { border: 1px solid transparent; background: transparent; color: #949db2; padding: 9px 15px; border-radius: 5px; font-size: 10px; transition: background .2s, border-color .2s, color .2s; }
.filter-button:hover { background: #ffffff05; color: #e1e6f2; }
.filter-button.selected { color: #d7ddff; background: #6577f818; border-color: #8493ed34; }
.project-count { color: #69758e; font-size: 9px; white-space: nowrap; }
.projects-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 22px; align-items: start; }
.project-card { background: #0e1320; border: 1px solid #ffffff13; border-radius: 10px; overflow: hidden; transition: border-color .2s, transform .2s; animation: fade-up .35s ease both; }
.project-card:hover { border-color: #7586d456; transform: translateY(-3px); }
.project-preview { height: 205px; position: relative; overflow: hidden; display: flex; align-items: center; justify-content: center; border-bottom: 1px solid #ffffff10; }
.preview-web { background: radial-gradient(ellipse at 50% 65%, #244d4559, #0f2325); }
.preview-database { background: radial-gradient(ellipse at 60% 60%, #49417644, #17152b); }
.preview-portfolio { background: radial-gradient(ellipse at 50% 60%, #3843755c, #121b33); }
.mini-browser { width: 78%; background: #121c24; border: 1px solid #5b8b783e; border-radius: 7px; transform: rotate(-5deg); box-shadow: 0 12px 25px #00000040; }
.mini-browser-bar { display: flex; align-items: center; gap: 4px; padding: 8px; border-bottom: 1px solid #ffffff0d; }
.mini-browser-bar > span { width: 3px; height: 3px; border-radius: 50%; background: #597372; }
.mini-browser-bar > i { font-family: monospace; font-size: 5px; color: #758a90; margin-left: 12px; font-style: normal; }
.mini-dashboard { display: flex; height: 119px; }
.mini-sidebar { border-right: 1px solid #ffffff08; padding: 11px 9px; color: #83b5a4; display: flex; flex-direction: column; gap: 14px; }
.mini-sidebar b { width: 14px; height: 3px; border-radius: 1px; background: #405755; }
.mini-dashboard-content { flex: 1; padding: 12px; }
.mini-label { color: #8eaaa4; font-size: 5px; letter-spacing: 1px; }
.mini-stat-row { display: flex; gap: 6px; margin-top: 9px; }
.mini-stat-row i { flex: 1; height: 23px; border-radius: 3px; background: linear-gradient(135deg, #6b988921, #6b988904); border: 1px solid #ffffff0b; }
.mini-chart { margin-top: 9px; border: 1px solid #ffffff09; height: 42px; border-radius: 3px; display: flex; gap: 9px; justify-content: space-around; align-items: flex-end; padding: 8px 9px; }
.mini-chart b { width: 9px; height: 80%; background: #6ca39166; border-radius: 1px; }
.mini-chart b:nth-child(2n) { height: 45%; }.mini-chart b:nth-child(3n) { height: 65%; }
.mini-database { position: relative; width: 83%; height: 155px; }
.database-orb { position: absolute; top: 10px; right: 26px; width: 81px; height: 81px; display: flex; align-items: center; justify-content: center; color: #b7a4ed; border-radius: 18px; border: 1px solid #c1ace53a; background: linear-gradient(140deg, #9e79d940, #211b3b); transform: rotate(10deg); box-shadow: 0 15px 40px #09061d90; }
.mini-query { position: absolute; bottom: 6px; left: 14px; background: #161524e8; border: 1px solid #b7a2ed35; padding: 0 14px 13px; border-radius: 6px; transform: rotate(-4deg); width: 184px; box-shadow: 0 10px 30px #00000040; }
.mini-query > span { display: flex; align-items: center; gap: 5px; color: #9084b0; border-bottom: 1px solid #ffffff10; font-size: 6px; padding-block: 9px; }
.mini-query code { display: block; margin-top: 10px; font-size: 7px; line-height: 1.8; color: #b0a7cc; }
.mini-query em { color: #b797eb; font-style: normal; }.mini-query strong { color: #87bcae; font-weight: 400; }
.mini-portfolio { width: 78%; border: 1px solid #9bace330; background: #0a1020; border-radius: 6px; padding: 13px; transform: rotate(-5deg); box-shadow: 0 15px 35px #00000050; }
.mini-portfolio-nav { display: flex; align-items: center; gap: 9px; }
.mini-portfolio-nav b { font-size: 12px; font-family: var(--display); letter-spacing: -1px; color: #c7cced; margin-right: auto; }
.mini-portfolio-nav > span { width: 14px; height: 2px; background: #5b678a; }
.mini-portfolio-main { display: flex; align-items: center; justify-content: space-between; margin-top: 14px; }
.mini-portfolio-main small { display: block; font-size: 4px; letter-spacing: .6px; color: #8f9bbe; margin-bottom: 5px; }
.mini-portfolio-main strong { display: block; font-family: var(--display); font-size: 24px; line-height: 1; letter-spacing: -1px; color: #c6cdf4; }
.mini-portfolio-main strong span { color: #b1a7ff; }
.mini-portfolio-main i { display: block; width: 65px; height: 2px; margin-top: 7px; background: #6a73983d; }
.mini-portfolio-main button { padding: 4px 6px; margin-top: 9px; border: none; border-radius: 2px; background: #6c7ad4; font-size: 4px; color: #f5f6ff; cursor: default; }
.mini-portfolio-art { width: 70px; height: 84px; border-radius: 8px; border: 1px solid #a2aae840; display: flex; align-items: center; justify-content: center; font-family: monospace; font-size: 20px; color: #a2b1eb; background: radial-gradient(ellipse, #6a78cf30, #22294520); transform: rotate(8deg); }
.project-body { padding: 24px; }
.project-meta { display: flex; justify-content: space-between; align-items: center; color: #7d89a2; font-size: 7px; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 11px; }
.project-number { color: #68748f; font-family: var(--display); font-size: 10px; }
.project-card h3 { font-size: 22px; letter-spacing: -.5px; }
.project-description { font-size: 11px; line-height: 1.85; margin-top: 12px; color: #939eb3; min-height: 81px; }
.technology-tags { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 19px; min-height: 46px; align-content: flex-start; }
.technology-tags span { font-size: 7px; color: #aebbd6; padding: 5px 8px; background: #7f93c710; border: 1px solid #8396c817; border-radius: 4px; }
.project-card-actions { display: flex; justify-content: space-between; align-items: center; border-top: 1px solid var(--border); margin-top: 19px; padding-top: 17px; }
.details-button { font-size: 10px; color: #c4cbec; border: none; padding: 3px 0; background: transparent; display: flex; align-items: center; justify-content: space-between; flex: 1; min-height: 27px; }
.details-button svg { color: #8b98c1; transition: transform .25s; }
.details-open .details-button svg { transform: rotate(180deg); }
.project-github { display: flex; gap: 5px; align-items: center; margin-left: 20px; color: #a1afd4; }
.project-details { border-top: 1px solid var(--border); padding-top: 20px; margin-top: 17px; animation: fade-up .25s ease both; }
.project-details .eyebrow { font-size: 7px; letter-spacing: 1px; color: #a7afd4; }
.project-details p { color: #9ca8c1; font-size: 10px; line-height: 1.9; margin-top: 10px; }
.projects-notice { color: #77839b; font-size: 9px; display: flex; align-items: center; gap: 8px; margin-top: 24px; }
.no-results { color: var(--muted); padding: 20px; }

/* Experiências e timeline configurável */
.experience-section { border-top: 1px solid var(--border); }
.experience-empty { position: relative; margin-left: 16px; padding: 35px 42px; border: 1px dashed #8895c02c; border-radius: 9px; background: #0d12207a; }
.timeline-line { position: absolute; top: 24px; bottom: 24px; left: -17px; width: 1px; background: #7582ae3a; }
.timeline-dot { position: absolute; left: -21px; top: 43px; width: 9px; height: 9px; border-radius: 50%; background: #989cd5; border: 3px solid #222740; box-shadow: 0 0 0 4px var(--bg); }
.empty-icon { float: right; width: 50px; height: 50px; color: #6c7b9e; border: 1px solid #7b8db822; border-radius: 10px; display: flex; align-items: center; justify-content: center; }
.experience-empty h3 { font-size: 21px; letter-spacing: -.4px; color: #c0c8dc; }
.experience-empty > p { font-size: 12px; line-height: 1.8; color: #8e9ab2; margin-top: 10px; }
.empty-note { display: block; color: #6f7b94; font-size: 9px; line-height: 1.8; margin-top: 22px; }
.timeline { margin-left: 17px; border-left: 1px solid #7582ae3a; padding-left: 25px; }
.timeline-item { position: relative; padding-bottom: 26px; }
.timeline-item .timeline-dot { left: -30px; top: 25px; }
.timeline-content { border: 1px solid var(--border); border-radius: 9px; padding: 28px; background: var(--surface); }
.experience-period { color: var(--violet); font-size: 10px; }.timeline-content h3 { font-size: 20px; margin-top: 9px; }
.timeline-content p, .timeline-content li { color: var(--muted); font-size: 12px; line-height: 1.9; margin-top: 10px; }.experience-context { color: #c0c9dd !important; }

/* Contato e formulário */
.contact-section { background: linear-gradient(120deg, #101526, #0c101c 72%); border-block: 1px solid var(--border); position: relative; overflow: hidden; }
.contact-layout { display: flex; justify-content: space-between; align-items: flex-start; gap: 112px; }
.contact-copy { flex: 1; max-width: 475px; padding-top: 10px; }
.contact-copy h2, .contact-copy h1 { font-size: 65px; line-height: 1.07; letter-spacing: -3.2px; margin-top: 22px; margin-bottom: 23px; }
.contact-heading-accent { color: #b5b5f8; }
.contact-heading-accent > svg { width: 42px; height: 42px; stroke-width: 1.2; margin-left: 12px; }
.contact-copy > p { color: #939eb7; font-size: 13px; line-height: 1.95; max-width: 370px; }
.contact-invitation { display: flex; align-items: center; gap: 14px; margin-top: 29px; }
.contact-invitation-icon { display: flex; align-items: center; justify-content: center; color: #8f9ac1; width: 42px; height: 42px; border: 1px solid #ffffff14; border-radius: 9px; background: #ffffff03; }
.contact-invitation > span:last-child { font-size: 10px; line-height: 1.9; color: #8995af; }
.contact-invitation strong { font-weight: 500; color: #b8c2da; }
.contact-social-area { border-top: 1px solid #ffffff10; padding-top: 26px; margin-top: 31px; }
.contact-social-area > .eyebrow { font-size: 7px; letter-spacing: 1.5px; }
.social-links { display: flex; align-items: center; flex-wrap: wrap; gap: 13px; }
.social-link { display: inline-flex; align-items: center; gap: 7px; color: #a3afcb; padding: 7px 0; font-size: 9px; transition: color .2s; }
.social-link:hover { color: #d5ddff; }.social-link svg { width: 16px; height: 16px; stroke-width: 1.6; }
.social-link-placeholder { color: #8792ab; cursor: default; }.social-link-placeholder:hover { color: #8792ab; }
.contact-social { margin-top: 12px; column-gap: 18px; }
.contact-social-area > small { display: block; color: #626f89; font-size: 8px; line-height: 1.9; margin-top: 10px; }
.contact-details { display: flex; flex-direction: column; gap: 5px; color: #8f9bb4; font-size: 9px; line-height: 1.6; margin-top: 7px; }
.contact-form-card { width: 445px; flex-shrink: 0; border-radius: 12px; background: #151b2a80; border: 1px solid #9dabe127; padding: 31px; box-shadow: 0 20px 70px #00000015; }
.form-heading { display: flex; align-items: center; justify-content: space-between; padding-bottom: 24px; margin-bottom: 24px; border-bottom: 1px solid var(--border); color: #d4ddef; font-family: var(--display); font-size: 17px; letter-spacing: -.2px; }
.form-heading svg { color: #8998c1; stroke-width: 1.5; }
.contact-form-card form { display: flex; flex-direction: column; }
.contact-form-card label { color: #b5bfd4; font-size: 10px; margin-bottom: 8px; }
.contact-form-card label > span { color: #747fac; margin-left: 2px; }
.contact-form-card input, .contact-form-card textarea { width: 100%; border: 1px solid #9aaad11b; background: #090f1b70; color: #e0e7f9; padding: 13px 14px; border-radius: 6px; font-size: 11px; margin-bottom: 21px; transition: border-color .2s, background .2s; }
.contact-form-card input { height: 43px; }.contact-form-card textarea { resize: vertical; min-height: 116px; line-height: 1.9; }
.contact-form-card input::placeholder, .contact-form-card textarea::placeholder { color: #66728a; }
.contact-form-card input:focus, .contact-form-card textarea:focus { outline: none; border-color: #8d98f88a; background: #111a2be0; box-shadow: 0 0 0 3px #5e6bf410; }
.submit-button { width: 100%; justify-content: space-between; min-height: 45px; padding: 13px 17px; }
.form-demo-note { display: flex; align-items: flex-start; justify-content: center; gap: 6px; margin-top: 17px; color: #74829d; font-size: 8px; line-height: 1.7; }.form-demo-note svg { margin-top: 1px; }
.form-feedback { display: flex; gap: 9px; align-items: flex-start; background: #547b6630; border: 1px solid #9fceaa28; color: #b5d7c1; border-radius: 6px; padding: 12px; font-size: 10px; line-height: 1.8; margin-top: 16px; animation: fade-up .25s; }
.feedback-error { background: #8d55552e; color: #f0b9b9; border-color: #e393932a; }

/* Páginas e rodapé */
.inner-page { padding-top: 118px; min-height: calc(100vh - 155px); }
.page-breadcrumb { display: flex; align-items: center; justify-content: space-between; gap: 20px; padding-bottom: 22px; border-bottom: 1px solid var(--border); }
.page-breadcrumb > a { color: #a2adc7; font-size: 11px; display: flex; align-items: center; gap: 8px; }.page-breadcrumb > a:hover { color: white; }
.page-breadcrumb > span { font-size: 8px; letter-spacing: 1.5px; color: #66718a; }
.dedicated-section { padding-top: 54px; }.inner-page .contact-section { margin-top: 30px; border-top: none; background: radial-gradient(ellipse at left, #1c234a22, #080b14 70%); }
.not-found { padding-top: 190px; padding-bottom: 110px; }.not-found h1 { font-size: 43px; margin-top: 20px; margin-bottom: 36px; }
.site-footer { background: #080b14; padding-block: 34px; }
.footer-main { display: flex; justify-content: space-between; align-items: center; gap: 24px; }
.footer-brand > span:last-child { font-size: 10px; color: #9aa5bd; }
.footer-copy p { font-size: 9px; line-height: 2; color: #8591aa; text-align: center; }.footer-copy p + p { font-size: 8px; color: #5b6983; }
.footer-social { max-width: 270px; justify-content: flex-end; gap: 3px 13px; }.footer-social .social-link { font-size: 7px; padding: 4px 0; }.footer-social svg { width: 12px; height: 12px; }
@keyframes fade-up { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: translateY(0); } }

/* Tablet e notebook */
@media (max-width: 1100px) {
  .container { width: calc(100% - 72px); }
  .navigation { gap: 21px; }.brand-name { font-size: 11px; }
  .hero-layout { gap: 45px; padding-block: 75px; }.hero h1 { font-size: 52px; }
  .hero-visual { width: 307px; margin-right: 15px; }.profile-placeholder, .profile-photo { height: 285px; }
  .label-code { left: -25px; }.label-learning { right: -29px; font-size: 8px; }
  .hero-kicker { font-size: 8px; letter-spacing: 1.6px; }.hero-role { font-size: 13px; }.hero-description { font-size: 11px; }
  .hero-actions .button { padding: 14px 17px; font-size: 10px; gap: 10px; }
  .about-layout { gap: 42px; }.education-card { width: 390px; }
  .skill-card { padding: 20px; }.skill-category { right: 16px; top: 26px; font-size: 6px; }
  .projects-grid { gap: 16px; }.project-body { padding: 20px; }.project-description { min-height: 103px; }
  .contact-layout { gap: 55px; }.contact-form-card { width: 405px; }.contact-copy h2, .contact-copy h1 { font-size: 58px; }
  .contact-heading-accent > svg { width: 34px; height: 34px; }
}
@media (max-width: 860px) {
  .container { width: calc(100% - 48px); }.site-header { height: 72px; }.hero { padding-top: 72px; }
  .navigation { gap: 15px; }.brand-name { display: none; }.nav-link { font-size: 10px; }.header-contact { font-size: 10px; padding: 10px 13px; margin-left: 0; }
  .hero-layout { gap: 32px; }.hero-copy { width: 57%; }.hero h1 { font-size: 45px; letter-spacing: -2.2px; }.hero-visual { width: 260px; padding: 10px; margin-right: 8px; }
  .profile-placeholder, .profile-photo { height: 255px; }.floating-label { padding: 11px; font-size: 7px; gap: 7px; }.floating-label svg { width: 14px; height: 14px; }
  .panel-top { padding: 14px; font-size: 6px; }.panel-bottom { padding: 15px; }.panel-bottom strong { font-size: 9px; }
  .placeholder-caption { inset-inline: 12px; padding: 10px; }.placeholder-caption small { font-size: 6px; }.placeholder-caption > span { font-size: 8px; }
  .hero-actions { flex-direction: column; align-items: flex-start; }.hero-actions .button { min-width: 190px; }.hero-kicker { font-size: 7px; letter-spacing: 1px; padding: 8px; }.hero-bottom { font-size: 8px; }
  .section { padding-block: 76px; }.section-heading { gap: 28px; }.section-heading > p, .heading-aside p { font-size: 11px; max-width: 230px; }
  .about-layout { gap: 28px; }.education-card { width: 340px; padding: 24px; }.about-copy p { font-size: 12px; }.education-card h3 { font-size: 19px; }.card-icon { padding: 8px; }.education-row { font-size: 8px; }
  .skills-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .projects-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }.project-description { min-height: 82px; }.project-card h3 { font-size: 21px; }
  .contact-layout { gap: 32px; }.contact-form-card { width: 355px; padding: 25px; }.contact-copy h2, .contact-copy h1 { font-size: 50px; letter-spacing: -2.5px; }
  .contact-heading-accent > svg { width: 27px; height: 27px; margin-left: 3px; }.contact-copy > p { font-size: 11px; }.contact-social { column-gap: 10px; }
  .footer-main { flex-wrap: wrap; }.footer-social { max-width: none; justify-content: center; width: 100%; }
}

/* Celular */
@media (max-width: 640px) {
  .container { width: calc(100% - 40px); }.section { padding-block: 65px; scroll-margin-top: 76px; }
  .site-header { height: 68px; }.header-inner { gap: 12px; }.brand-name { display: block; font-size: 11px; }.brand-mark { font-size: 29px; }
  .menu-toggle { display: inline-flex; }.navigation { display: none; position: absolute; top: 67px; inset-inline: 0; background: #0d1321fa; border-bottom: 1px solid #8c9bb329; padding: 15px 20px 24px; box-shadow: 0 15px 30px #00000040; }
  .navigation.is-open { display: flex; flex-direction: column; align-items: stretch; gap: 3px; animation: fade-up .2s ease; }
  .nav-link { padding: 13px 10px; font-size: 12px; border-radius: 5px; }.nav-link.active { background: #7c89f00c; }.nav-link.active::after { left: auto; right: 12px; bottom: 20px; }
  .header-contact { justify-content: space-between; margin-top: 10px; padding: 13px 10px; font-size: 12px; }
  .hero { padding-top: 68px; }.hero-layout { flex-direction: column; align-items: stretch; gap: 47px; padding-top: 54px; padding-bottom: 62px; }
  .hero-copy { width: 100%; max-width: 100%; }.hero-kicker { font-size: 7px; letter-spacing: 1.25px; padding: 8px 10px; margin-bottom: 24px; }
  .hero-greeting { font-size: 14px; }.hero h1 { font-size: clamp(38px, 9.8vw, 57px); letter-spacing: -2px; line-height: 1.12; }
  .hero-role { font-size: 13px; line-height: 1.85; max-width: 400px; margin-top: 21px; }.hero-description { font-size: 11px; line-height: 1.95; max-width: 430px; margin-top: 13px; }
  .hero-actions { flex-direction: row; align-items: stretch; gap: 9px; margin-top: 25px; }.hero-actions .button { min-width: 0; padding: 13px 14px; min-height: 46px; font-size: 9px; gap: 8px; }.hero-actions .button svg { width: 14px; height: 14px; }
  .hero-bottom { margin-top: 25px; font-size: 8px; gap: 8px; }
  .hero-visual { align-self: center; width: 290px; margin: 0; padding: 14px; }.profile-placeholder, .profile-photo { height: 285px; }
  .label-code { top: 62px; left: -19px; }.label-learning { bottom: 32px; right: -18px; padding: 13px 14px; }
  .panel-top { font-size: 6px; padding: 15px; }.panel-bottom { padding: 17px 15px; }.panel-bottom strong { font-size: 10px; }
  .placeholder-caption small { font-size: 7px; }.placeholder-caption > span { font-size: 9px; }
  .visual-coordinate { font-size: 7px; bottom: -19px; right: 13px; }.hero-scroll { height: 58px; }.hero-scroll > a { font-size: 7px; letter-spacing: 1px; }.hero-edition { font-size: 7px; letter-spacing: .4px; }.hero-edition > span { margin-inline: 5px; }
  .section-heading { display: block; margin-bottom: 33px; }.eyebrow { font-size: 8px; letter-spacing: 1.6px; }.section-number { font-size: 10px; }
  h2, .dedicated-section h1 { font-size: 32px; letter-spacing: -1.2px; margin-top: 15px; }.section-heading > p, .heading-aside { margin-top: 20px; }.section-heading > p, .heading-aside p { max-width: 340px; font-size: 11px; line-height: 1.9; }
  .heading-aside { gap: 11px; }.about-layout { flex-direction: column; gap: 30px; }.about-copy p { font-size: 12px; line-height: 1.95; }.interest-tags { gap: 6px; margin-top: 23px; }.interest-tag { font-size: 8px; padding: 7px 9px; }
  .education-card { width: 100%; padding: 25px; }.education-card h3 { font-size: 21px; max-width: 270px; }.education-row { font-size: 9px; }
  .skills-grid { grid-template-columns: minmax(0, 1fr); gap: 11px; }.skill-card { padding: 22px; }.skill-icon { margin-bottom: 14px; }.skill-category { font-size: 7px; top: 27px; right: 22px; }
  .skill-card h3 { font-size: 18px; }.skill-card p { font-size: 11px; margin-bottom: 17px; }.skill-level { font-size: 9px; }
  .project-toolbar { gap: 10px; align-items: flex-start; }.project-filters { gap: 4px; }.filter-button { font-size: 9px; padding: 9px 10px; }.project-count { font-size: 8px; padding-top: 11px; }
  .projects-grid { grid-template-columns: minmax(0, 1fr); gap: 23px; }.project-preview { height: 220px; }.mini-browser { max-width: 300px; }.mini-portfolio { max-width: 290px; }.mini-database { max-width: 300px; }
  .project-body { padding: 25px; }.project-card h3 { font-size: 24px; }.project-description { min-height: 0; font-size: 11px; }.technology-tags { min-height: 0; margin-top: 18px; }.technology-tags span { font-size: 8px; }
  .project-card-actions { margin-top: 23px; }.details-button { font-size: 11px; min-height: 32px; }.project-meta { font-size: 8px; }.projects-notice { font-size: 8px; line-height: 1.9; align-items: flex-start; }.projects-notice svg { margin-top: 2px; }
  .experience-empty { padding: 26px; margin-left: 14px; }.experience-empty h3 { font-size: 19px; max-width: 230px; }.empty-icon { float: none; margin-bottom: 19px; width: 42px; height: 42px; }.experience-empty > p { font-size: 11px; }.empty-note { font-size: 8px; overflow-wrap: anywhere; }
  .contact-layout { flex-direction: column; gap: 36px; }.contact-copy { max-width: 100%; padding-top: 0; }.contact-copy h2, .contact-copy h1 { font-size: 54px; letter-spacing: -2.6px; }.contact-heading-accent > svg { width: 35px; height: 35px; margin-left: 8px; }
  .contact-copy > p { font-size: 12px; }.contact-form-card { width: 100%; padding: 26px 23px; }.contact-social { gap: 4px 16px; }.contact-social-area > small { font-size: 8px; }.contact-form-card input, .contact-form-card textarea { font-size: 12px; }.contact-form-card label { font-size: 11px; }
  .contact-social .social-link { font-size: 9px; }.form-demo-note { font-size: 8px; text-align: center; }
  .footer-main { justify-content: center; flex-direction: column; gap: 19px; }.footer-social { gap: 5px 13px; }.footer-copy p { font-size: 9px; }.site-footer { padding-block: 31px; }
  .inner-page { padding-top: 98px; }.page-breadcrumb > span { font-size: 6px; letter-spacing: .6px; }.page-breadcrumb > a { font-size: 10px; }.dedicated-section { padding-top: 35px; }
  .not-found { padding-top: 150px; }.not-found h1 { font-size: 33px; }
}
@media (max-width: 360px) {
  .container { width: calc(100% - 32px); }.hero-actions { flex-direction: column; }.hero-actions .button { font-size: 11px; }.hero-visual { width: 260px; }.label-code { left: -11px; }.label-learning { right: -11px; }
  .profile-placeholder, .profile-photo { height: 255px; }.contact-copy h2, .contact-copy h1 { font-size: 47px; }.contact-heading-accent > svg { width: 26px; height: 26px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .01ms !important; animation-delay: 0s !important; transition-duration: .01ms !important; scroll-behavior: auto !important; }
}

```

## `portfolio-ana-gabriela/src/main.jsx`

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';
import './index.css';
import './aesthetic-overrides.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>,
);

```

## `portfolio-ana-gabriela/src/pages/ContactPage.jsx`

```jsx
import { Link } from 'react-router-dom';
import { ArrowLeft } from 'lucide-react';
import Contact from '../components/Contact';

export default function ContactPage() {
  return (
    <div className="inner-page">
      <div className="container page-breadcrumb"><Link to="/"><ArrowLeft size={15} /> Voltar ao início</Link><span>PORTFÓLIO / CONTATO</span></div>
      <Contact dedicated />
    </div>
  );
}

```

## `portfolio-ana-gabriela/src/pages/Home.jsx`

```jsx
import Hero from '../components/Hero';
import About from '../components/About';
import Skills from '../components/Skills';
import CurrentlyLearning from '../components/CurrentlyLearning';
import Projects from '../components/Projects';
import Experience from '../components/Experience';
import SpotlightQuote from '../components/SpotlightQuote';
import Contact from '../components/Contact';

export default function Home() {
  return (
    <>
      <Hero />
      <About />
      <Skills />
      <CurrentlyLearning />
      <Projects />
      <Experience />
      <SpotlightQuote />
      <Contact />
    </>
  );
}

```

## `portfolio-ana-gabriela/src/pages/ProjectsPage.jsx`

```jsx
import { Link } from 'react-router-dom';
import { ArrowLeft } from 'lucide-react';
import Projects from '../components/Projects';

export default function ProjectsPage() {
  return (
    <div className="inner-page">
      <div className="container page-breadcrumb"><Link to="/"><ArrowLeft size={15} /> Voltar ao início</Link><span>PORTFÓLIO / PROJETOS</span></div>
      <Projects dedicated />
    </div>
  );
}

```

## `portfolio-ana-gabriela/src/test/portfolio.test.jsx`

```jsx
import { describe, expect, it } from 'vitest';
import { render, screen, within } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MemoryRouter } from 'react-router-dom';
import App from '../App';
import Projects from '../components/Projects';
import Contact from '../components/Contact';
import SkillCard from '../components/SkillCard';
import SocialLinks from '../components/SocialLinks';
import { projects } from '../data/portfolio';

function renderWithRouter(component, path = '/') {
  return render(<MemoryRouter initialEntries={[path]}>{component}</MemoryRouter>);
}

describe('Conceitos React e interações', () => {
  it('renderiza dados recebidos por props no SkillCard', () => {
    render(<SkillCard name="React" description="Biblioteca de interfaces." level="Em desenvolvimento" category="Frontend" iconKey="Atom" />);
    expect(screen.getByRole('heading', { name: 'React' })).toBeInTheDocument();
    expect(screen.getByText('Biblioteca de interfaces.')).toBeInTheDocument();
    expect(screen.getByText('Em desenvolvimento')).toBeInTheDocument();
  });

  it('expande e oculta uma habilidade com useState', async () => {
    const user = userEvent.setup();
    renderWithRouter(<App />);
    const reactCard = screen.getByRole('heading', { name: 'React' }).closest('article');
    await user.click(within(reactCard).getByRole('button', { name: 'Saiba mais' }));
    expect(within(reactCard).getByText(/Prática constante/)).toBeVisible();
    await user.click(within(reactCard).getByRole('button', { name: 'Ocultar' }));
    expect(within(reactCard).queryByText(/Prática constante/)).not.toBeInTheDocument();
  });

  it('filtra projetos nas cinco categorias', async () => {
    const user = userEvent.setup();
    renderWithRouter(<Projects dedicated />);
    expect(screen.getAllByRole('article')).toHaveLength(3);
    for (const [category, count] of [['React', 1], ['JavaScript', 2], ['Backend', 1], ['Banco de Dados', 1], ['Todos', 3]]) {
      const filter = screen.getByRole('button', { name: category, exact: true });
      await user.click(filter);
      expect(filter).toHaveAttribute('aria-pressed', 'true');
      expect(screen.getAllByRole('article')).toHaveLength(count);
    }
  });

  it('alterna os detalhes com estado independente em cada card', async () => {
    const user = userEvent.setup();
    renderWithRouter(<Projects />);
    const cards = screen.getAllByRole('article');
    await user.click(within(cards[0]).getByRole('button', { name: 'Ver detalhes' }));
    expect(within(cards[0]).getByText(projects[0].details)).toBeVisible();
    expect(within(cards[0]).getByRole('button', { name: 'Ocultar detalhes' })).toHaveAttribute('aria-expanded', 'true');
    expect(within(cards[1]).getByRole('button', { name: 'Ver detalhes' })).toHaveAttribute('aria-expanded', 'false');
    await user.click(within(cards[0]).getByRole('button', { name: 'Ocultar detalhes' }));
    expect(within(cards[0]).getByText(projects[0].details)).not.toBeVisible();
  });

  it('exibe e-mail, WhatsApp e Instagram configurados sem criar perfis fictícios', () => {
    render(<SocialLinks showPlaceholders />);
    expect(screen.getByRole('link', { name: 'E-mail' })).toHaveAttribute('href', 'mailto:agti.gabi@gmail.com');
    expect(screen.getByRole('link', { name: 'WhatsApp' })).toHaveAttribute('href', 'https://w.app/gabti');
    expect(screen.getByRole('link', { name: 'Instagram' })).toHaveAttribute('href', 'https://www.instagram.com/gaabyy023?fqnt=aGF3ZHFjeHZsNTl6');
    expect(screen.getByText('GitHub · a configurar')).toBeInTheDocument();
    expect(screen.getByText('LinkedIn · a configurar')).toBeInTheDocument();
  });

  it('exibe os dados de contato na página de contato', () => {
    render(<Contact />);
    expect(screen.getByText('E-mail: agti.gabi@gmail.com')).toBeInTheDocument();
    expect(screen.getByText('WhatsApp: (17) 99220-6125')).toBeInTheDocument();
  });

  it('controla os campos e confirma somente o envio demonstrativo', async () => {
    const user = userEvent.setup();
    render(<Contact />);
    await user.type(screen.getByLabelText(/Nome/), 'Visitante');
    await user.type(screen.getByRole('textbox', { name: /^E-mail/ }), 'visitante@example.com');
    await user.type(screen.getByLabelText(/Mensagem/), 'Gostaria de conhecer o portfólio.');
    expect(screen.getByLabelText(/Nome/)).toHaveValue('Visitante');
    await user.click(screen.getByRole('button', { name: /Enviar mensagem/ }));
    expect(screen.getByRole('status')).toHaveTextContent('Nenhuma mensagem foi enviada');
    expect(screen.getByLabelText(/Nome/)).toHaveValue('');
  });

  it('rejeita nome e mensagem preenchidos apenas com espaços', async () => {
    const user = userEvent.setup();
    render(<Contact />);
    await user.type(screen.getByLabelText(/Nome/), '   ');
    await user.type(screen.getByRole('textbox', { name: /^E-mail/ }), 'visitante@example.com');
    await user.type(screen.getByLabelText(/Mensagem/), '   ');
    await user.click(screen.getByRole('button', { name: /Enviar mensagem/ }));
    expect(screen.getByRole('status')).toHaveTextContent('Preencha seu nome');
  });

  it('navega entre projetos e contato via React Router', async () => {
    const user = userEvent.setup();
    renderWithRouter(<App />);
    await user.click(screen.getByRole('link', { name: 'Projetos', exact: true }));
    expect(screen.getByRole('heading', { level: 1 })).toHaveTextContent('Ideias em prática.');
    await user.click(screen.getByRole('link', { name: 'Contato', exact: true }));
    expect(screen.getByRole('heading', { level: 1 })).toHaveTextContent('algo juntos');
    expect(screen.getByLabelText(/Mensagem/)).toBeInTheDocument();
  });

  it('abre, fecha e recolhe o menu após clicar em um link', async () => {
    const user = userEvent.setup();
    renderWithRouter(<App />, '/projetos');
    await user.click(screen.getByRole('button', { name: 'Abrir menu' }));
    expect(screen.getByRole('button', { name: 'Fechar menu' })).toHaveAttribute('aria-expanded', 'true');
    await user.keyboard('{Escape}');
    expect(screen.getByRole('button', { name: 'Abrir menu' })).toHaveAttribute('aria-expanded', 'false');
    await user.click(screen.getByRole('button', { name: 'Abrir menu' }));
    await user.click(screen.getByRole('link', { name: 'Contato', exact: true }));
    expect(screen.getByRole('button', { name: 'Abrir menu' })).toHaveAttribute('aria-expanded', 'false');
  });

  it('carrega a foto de perfil e mantém as experiências vazias', () => {
    renderWithRouter(<App />);
    expect(screen.getByRole('img', { name: 'Foto de perfil de Ana Gabriela Lança Adamis' })).toBeInTheDocument();
    expect(screen.queryByText('Sua foto entra aqui')).not.toBeInTheDocument();
    expect(screen.getByText(/Experiências não cadastradas/)).toBeInTheDocument();
  });
});

```

## `portfolio-ana-gabriela/src/test/setup.js`

```javascript
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach, vi } from 'vitest';

afterEach(() => cleanup());
window.scrollTo = vi.fn();
Element.prototype.scrollIntoView = vi.fn();

```

## `portfolio-ana-gabriela/vite.config.js`

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: { host: '0.0.0.0', port: 3000, strictPort: true, allowedHosts: true },
  test: { environment: 'jsdom', setupFiles: './src/test/setup.js' },
});

```

