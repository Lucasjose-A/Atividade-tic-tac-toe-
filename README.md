# Jogo da Velha (Tic-Tac-Toe) com React

Aplicação de Jogo da Velha para dois jogadores, desenvolvida com React como atividade avaliativa da disciplina **Frontend Frameworks**.

O componente `Board` controla o estado e as regras da partida. O componente `Square` representa uma casa e recebe por props o valor a exibir e a função de clique.

## Funcionalidades

- Tabuleiro 3x3 com todas as casas vazias no início
- X inicia e os jogadores se alternam a cada jogada válida
- Informa quem joga em seguida
- Impede sobrescrever casas ocupadas e novas jogadas após o fim da partida
- Atualização imutável do estado (`slice()`)
- Detecta vitória nas 8 combinações (3 linhas, 3 colunas, 2 diagonais)
- Exibe `Empate` quando as 9 casas são preenchidas sem vencedor
- Botão **Novo Jogo** que reinicia a partida com X

## Tecnologias utilizadas

- React 18
- JavaScript (ES6+) e JSX
- CSS
- Vite

## Pré-requisitos

- [Node.js](https://nodejs.org/) 18 ou superior
- npm (instalado junto com o Node.js)
- Git

## Como executar

```bash
# clonar o repositório
git clone https://github.com/SEU-USUARIO/tic-tac-toe-react.git
cd tic-tac-toe-react

# instalar as dependências
npm install

# iniciar a aplicação em modo de desenvolvimento
npm run dev
```

Abra no navegador o endereço informado pelo Vite (normalmente `http://localhost:5173`).

## Estrutura do projeto

```
tic-tac-toe-react/
├── public/
├── src/
│   ├── components/
│   │   ├── Board/
│   │   │   ├── Board.jsx
│   │   │   └── Board.css
│   │   └── Square/
│   │       ├── Square.jsx
│   │       └── Square.css
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Autor

**Lucas José Alves da Silva**
