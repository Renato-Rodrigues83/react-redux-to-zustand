# React Redux Zustand

Um projeto de exemplo demonstrando a integração de gerenciamento de estado com **Redux** e **Zustand** em uma aplicação React.

## 📁 Estrutura do Projeto

```
src/
├── components/          # Componentes React reutilizáveis
├── pages/              # Páginas da aplicação
├── store/              # Store Redux
├── zustand-store/      # Store Zustand
├── lib/                # Utilitários e configurações
├── styles/             # Estilos globais
├── App.tsx             # Componente principal
└── main.tsx            # Ponto de entrada
```

## 📦 Dependências Principais

- **React** - Biblioteca de UI
- **Redux** - Gerenciamento de estado
- **Zustand** - Alternativa leve para gerenciamento de estado
- **Axios** - Cliente HTTP
- **TypeScript** - Tipagem estática
- **Tailwind** - Framework CSS
- **Json_Server** - Servidor da applicação

## 🗂️ Descrição dos Diretórios

### `/components`

Componentes React reutilizáveis:

- **Header.tsx** - Cabeçalho da aplicação
- **Lesson.tsx** - Componente de lição
- **Module.tsx** - Componente de módulo
- **Video.tsx** - Player de vídeo

### `/pages`

- **Player.tsx** - Página principal do player de vídeo

### `/store`

Configuração Redux:

- **index.ts** - Configuração da store Redux
- **slices/**
  - **player.ts** - Slice Redux para gerenciar estado do player
  - **player.spec.ts** - Testes unitários do slice player

### `/zustand-store`

Configuração Zustand:

- **index.ts** - Store Zustand
- **store.spec.ts** - Testes da store Zustand

### `/lib`

- **axios.ts** - Instância configurada do Axios para requisições HTTP

### `/styles`

- **global.css** - Estilos globais da aplicação

## 🚀 Como Usar

### Instalação

```bash
npm install
```

### Desenvolvimento

```bash
npm run dev
```

### JSON Server

```bash
npm run build
```

### Testes

```bash
npm run test
```

## 📚 Recursos

### Redux vs Zustand

- **Redux** - Maior ecosistema, mais verboso, ideal para aplicações complexas
- **Zustand** - Mais simples e leve, com menos boilerplate

Este projeto permite comparar ambas as abordagens lado a lado.

## 📝 Exemplos de Uso

### Redux

```typescript
import { useSelector, useDispatch } from 'react-redux';
import { playerSlice } from './store/slices/player';

const MyComponent = () => {
  const player = useAppSelector(state => state.player);
  const dispatch = useDispatch();

  return (
    <div>
      {/* seu código */}
    </div>
  );
};
```

### Zustand

```typescript
import { useStore } from './zustand-store';

const MyComponent = () => {
  const { state, actions } = useStore();

  return (
    <div>
      {/* seu código */}
    </div>
  );
};
```

## 🧪 Testes

Os testes estão localizados nos arquivos `.spec.ts`:

- `store/slices/player.spec.ts` - Testes Redux
- `zustand-store/store.spec.ts` - Testes Zustand

## 📄 Licença

MIT
