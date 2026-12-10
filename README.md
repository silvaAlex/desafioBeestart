# BeeStart

Aplicativo mobile em React Native criado para o desafio BeeStart. O app possui fluxo simples de cadastro, login local e tela de conclusão.

<p>
  <img alt="Linguagens" src="https://img.shields.io/github/languages/count/silvaAlex/desafioBeestart">
  <img alt="Tamanho do repositório" src="https://img.shields.io/github/repo-size/silvaAlex/desafioBeestart">
  <a href="https://github.com/silvaAlex/desafioBeestart/commits/master">
    <img alt="Último commit" src="https://img.shields.io/github/last-commit/silvaAlex/desafioBeestart">
  </a>
  <a href="https://github.com/silvaAlex/desafioBeestart/issues">
    <img alt="Issues" src="https://img.shields.io/github/issues/silvaAlex/desafioBeestart">
  </a>
  <img alt="Licença" src="https://img.shields.io/badge/license-MIT-%2304D361">
</p>

## Funcionalidades

- Tela inicial com navegação para cadastro e login.
- Cadastro local com nome, e-mail e senha.
- Validação básica de campos obrigatórios e formato de e-mail.
- Login validando credenciais salvas no dispositivo (`AsyncStorage`).
- Tela de dashboard com opção de sair e limpar os dados salvos.

## Stack

- React Native `0.54.2`
- React `16.3.0-alpha.1`
- React Navigation `^1.5.8`
- Jest para testes

## Estrutura do projeto

```text
.
├── index.js                 # Registro do app
├── src/
│   ├── App.js               # Rotas (StackNavigator)
│   ├── components/
│   │   ├── Home/            # Tela inicial
│   │   ├── Form/
│   │   │   ├── Login/       # Tela de login
│   │   │   └── Register/    # Tela de cadastro
│   │   ├── Dashboard/       # Tela pós-login
│   │   ├── Buttons/         # Botão reutilizável
│   │   └── Logo/            # Logo do app
│   └── styles/              # Cores, fontes e métricas
└── __tests__/               # Teste base
```

## Pré-requisitos

Ambiente React Native compatível com a versão do projeto (RN 0.54, projeto de 2018):

- Node.js e npm/yarn
- Android SDK / emulador Android ou Xcode (macOS) para iOS
- Ferramentas nativas do React Native CLI

> Observação: este projeto usa dependências antigas. Para executar hoje, prefira um ambiente compatível com React Native 0.54.

## Como executar

Instale as dependências:

```bash
yarn install
# ou
npm install
```

Inicie o bundler:

```bash
yarn start
# ou
npm start
```

Em outro terminal, execute no dispositivo/emulador:

```bash
react-native run-android
# ou
react-native run-ios
```

## Scripts

- `yarn start` — inicia o Metro/Bundler do React Native.
- `yarn test` — executa os testes com Jest.

## Fluxo do app

1. **Home**: acesso às telas de login ou cadastro.
2. **Cadastro**: salva nome, e-mail e senha localmente.
3. **Login**: compara e-mail/senha com os dados salvos.
4. **Dashboard**: confirma conclusão e permite sair limpando os dados.
