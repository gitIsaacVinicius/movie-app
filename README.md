# App de filmes
![Expo](https://img.shields.io/badge/Expo-58-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-0.88-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

## Sobre
Centraliza a descoberta de filmes e séries em um só lugar, com busca e detalhes.

## Pré-requisitos
- API para realizar login no aplicativo disponível neste [repositório](https://github.com/gitIsaacVinicius/movie-app-backend)
- [Node.js] [versão — ex.: 20+]
- npm
- Expo Go ou emulador Android/iOS
- Chave/token do [TMDB](https://www.themoviedb.org/settings/api)

## Usando o app de filmes

1. Instale as dependências

   ```bash
   npm install
   ```

2. Inicie o app

   ```bash
   npx expo start
   ```

**Sugestão**: depois de iniciar o app, vá até o Android Studio e inicie o emulador. Em seguida, aperte a tecla "a" no terminal para abrir o app no emulador.

## Variáveis de ambiente
Crie um `.env` na raiz do projeto:
```env
EXPO_PUBLIC_TMDB_ACCESS_TOKEN=[seu_token]
EXPO_PUBLIC_TMDB_API_KEY=[sua_chave]
EXPO_PUBLIC_API_URL=[http://<IP-da-máquina>:8080]
```

## Funcionalidades
- Login e cadastro de usuário
- Navegação por abas: Home, Filmes, Séries e Perfil
- Busca de títulos
- Tela de detalhes de filme/série
- Tela de informações do usuário

## Stack
- [Expo](https://expo.dev) SDK 58 + [Expo Router](https://docs.expo.dev/router/introduction/)
- React Native 0.88 / React 19
- TypeScript
- Axios
- EAS (build e distribuição)

## Estrutura
```text
src/
├── app/          # Rotas (Expo Router): (login), (tabs), details, search, sign-up, user-info
├── components/
├── constants/
├── hooks/
└── utils/
```

## Licença
Distribuído sob a licença [MIT](LICENSE).