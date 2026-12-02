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
