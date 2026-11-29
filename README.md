# Vitrine Crateús

> Um catálogo responsivo para descobrir empresas e serviços de Crateús, CE.

Explore os serviços por categoria, consulte as informações de cada negócio e acesse seus canais de contato. A interface funciona em celulares e desktops e oferece tema claro e noturno.

## ✨ O que o projeto oferece

- **Categorias dinâmicas:** carrega as categorias da API e mostra apenas aquelas relacionadas a serviços cadastrados.
- **Busca e filtros:** encontre categorias digitando seu nome ou selecionando-as nos filtros.
- **Navegação por categorias:** use toque, arraste com o mouse ou os botões de navegação do carrossel.
- **Resultados progressivos:** a página mostra 24 empresas por vez e permite carregar mais resultados.
- **Detalhes da loja:** os cards abrem as informações do serviço selecionado, com categoria, logo, endereço e links de contato.
- **Classificação:** os cards e a página do serviço exibem média e quantidade de notas; usuários autenticados podem registrar ou atualizar uma nota de 1 a 5.
- **Conta de usuário:** cadastro e login permitem acessar o fluxo de classificação; o token da sessão fica no `sessionStorage`.
- **Tema claro e noturno:** alterne pelo botão no cabeçalho; a preferência fica salva no navegador.
- **Painel administrativo:** a rota `/admin` separa o cadastro de categorias do cadastro de serviços.
- **Upload de logos:** aceita imagens PNG, JPG e SVG de até 5 MB.
- **Layout responsivo:** catálogo, detalhes e painel se adaptam a celulares e telas maiores.
- **Acessibilidade básica:** controles possuem rótulos acessíveis e estados de foco visíveis.

## 🖼️ Capturas de tela

### Página inicial

| Celular | Desktop |
| --- | --- |
| ![Página inicial em celular](docs/screenshots/mobile-home.png) | ![Página inicial em desktop](docs/screenshots/desktop-home.png) |

### Informações do serviço

| Celular | Desktop |
| --- | --- |
| ![Informações do serviço em celular](docs/screenshots/mobile-informacoes-servico.png) | ![Informações do serviço em desktop](docs/screenshots/desktop-informacoes-servico.png) |

### Login

| Celular | Desktop |
| --- | --- |
| ![Login em celular](docs/screenshots/mobile-login.png) | ![Login em desktop](docs/screenshots/desktop-login.png) |

### Cadastro

| Celular | Desktop |
| --- | --- |
| ![Cadastro em celular](docs/screenshots/mobile-cadastro.png) | ![Cadastro em desktop](docs/screenshots/desktop-cadastro.png) |

### Classificação do serviço

| Celular | Desktop |
| --- | --- |
| ![Classificação do serviço em celular](docs/screenshots/mobile-classificacao.png) | ![Classificação do serviço em desktop](docs/screenshots/desktop-classificacao-servico.png) |

### Avaliar serviço

| Celular | Desktop |
| --- | --- |
| ![Avaliar serviço em celular](docs/screenshots/mobile-classificar.png) | ![Avaliar serviço em desktop](docs/screenshots/desktop-classificar.png) |

## 🧰 Tecnologias

| Tecnologia | Uso |
| --- | --- |
| React 18 | Componentes e estado da interface |
| Vite 6 | Desenvolvimento local e build |
| Axios | Comunicação com a API REST |
| styled-components | Estilos isolados por componente e tokens globais |
| JavaScript (ES modules) | Dados e lógica da aplicação |
