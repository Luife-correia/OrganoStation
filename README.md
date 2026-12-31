Vou conferir o README atual e os componentes principais antes de montar a versão Markdown completa.

# OrganoStation

<div align="center">

<img src="public/favicon.ico" width="180" alt="Logo do OrganoStation">

**Um catálogo interativo de jogos clássicos do PlayStation 2.**

[![Angular](https://img.shields.io/badge/Angular-21-DD0031.svg)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6.svg)](https://www.typescriptlang.org/)

[Aplicação](https://organostation.vercel.app) • [Repositório](https://github.com/Luife-correia/OrganoStation)

</div>

---

## Sobre o projeto

**OrganoStation** é uma aplicação web desenvolvida em Angular para catalogação e exploração de jogos clássicos do PlayStation 2.

Inspirado no projeto **Organo** da Alura, o projeto evoluiu para uma experiência mais autoral, com identidade visual baseada no universo PlayStation.

Os usuários podem pesquisar títulos, navegar por gêneros, marcar jogos como favoritos e explorar o catálogo completo em uma interface moderna e responsiva.

## Funcionalidades

- Catálogo de jogos clássicos do PlayStation 2
- Organização dos jogos por gênero
- Pesquisa de títulos pelo nome
- Sistema de favoritos
- Navegação lateral por categorias
- Destaque da categoria ativa durante a rolagem
- Exibição de todos os jogos cadastrados
- Botão para retornar ao topo da página
- Identidade visual inspirada no PlayStation
- Layout responsivo

## Tecnologias utilizadas

- Angular 21
- Angular CLI
- TypeScript
- HTML5
- CSS3
- RxJS
- Vitest
- Prettier

## Gêneros catalogados

- Action-adventure
- Hack and Slash
- Fighting
- Racing
- RPG
- Sports
- Survival Horror
- First Person Shooter

## Estrutura do projeto

```text
src/
├── app/
│   ├── componentes/
│   │   ├── barra-pesquisa/
│   │   ├── cabecalho/
│   │   ├── genero-jogo/
│   │   ├── jogo/
│   │   ├── lista-jogos/
│   │   ├── rodape/
│   │   ├── sidebar/
│   │   └── todos-jogos/
│   ├── app.config.ts
│   ├── app.routes.ts
│   ├── app.ts
│   └── mock-jogos.ts
├── main.ts
└── styles.css
```

## Componentes principais

- **Cabecalho**: apresenta o banner inicial da aplicação
- **Sidebar**: controla a navegação e destaca a categoria ativa
- **ListaJogos**: organiza os jogos por gênero
- **GeneroJogo**: renderiza os jogos pertencentes a uma categoria
- **Jogo**: exibe as informações e permite marcar um título como favorito
- **BarraPesquisa**: permite localizar jogos pelo nome
- **TodosJogos**: exibe o catálogo completo
- **Rodape**: apresenta a área final da aplicação

## Rotas

| Rota | Descrição |
|---|---|
| `/` | Redireciona para a página inicial |
| `/home` | Exibe os jogos organizados por gênero |
| `/todos-jogos` | Exibe todo o catálogo |
| Rota desconhecida | Redireciona automaticamente para `/home` |

## Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

- Node.js
- npm
- Angular CLI

## Executando o projeto localmente

### 1. Clone o repositório

```bash
git clone https://github.com/Luife-correia/OrganoStation.git
cd OrganoStation
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Inicie o servidor de desenvolvimento

```bash
npm start
```

Acesse a aplicação em:

```text
http://localhost:4200
```

O servidor será atualizado automaticamente ao modificar os arquivos do projeto.

## Build de produção

Para gerar uma versão otimizada:

```bash
npm run build
```

Os arquivos gerados estarão disponíveis no diretório `dist/`.

## Executando os testes

```bash
npm test
```

## Dados da aplicação

Atualmente, os jogos estão armazenados localmente no arquivo:

```text
src/app/mock-jogos.ts
```

Cada registro contém:

- Nome do jogo
- Desenvolvedor
- Gênero
- URL da imagem
- Estado de favorito

Os favoritos são gerenciados em memória durante a execução da aplicação.

## Origem e evolução

OrganoStation nasceu como uma extensão dos estudos realizados no projeto **Organo** da Alura. A partir da base de aprendizado em Angular, a proposta foi reinterpretada para um catálogo temático de jogos do PlayStation 2.

O projeto adicionou uma identidade visual própria, novas categorias, navegação por sidebar, pesquisa, favoritos e organização do catálogo em componentes reutilizáveis.
## Autor

Desenvolvido por [Luife-correia](https://github.com/Luife-correia).
