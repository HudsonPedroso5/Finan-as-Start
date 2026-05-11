# FINANÇAS START — Versão estática (HTML/CSS/JS)

App de educação financeira gamificada para a Geração Z, em HTML puro.
Sem React, sem build — abra `welcome.html` no navegador e pronto.

## Como usar

1. Descompacte o .zip
2. Abra `welcome.html` no navegador (Chrome/Edge/Firefox)
3. Crie uma conta ou faça login (dados salvos em `localStorage`)

## Estrutura

```
financas-start-static/
├── welcome.html        # Tela inicial
├── login.html          # Login
├── signup.html         # Cadastro
├── index.html          # Dashboard
├── transactions.html   # Lista de transações
├── goals.html          # Metas
├── learn.html          # Trilha de aprendizado
├── profile.html        # Perfil + badges
└── assets/
    ├── styles.css      # Design system completo
    └── script.js       # Auth + navegação
```

## Conectar ao backend Flask

No `assets/script.js`, substitua `handleLogin` / `handleSignup` por chamadas `fetch` para `http://localhost:5000/auth/login` etc.

## Publicar

Funciona em qualquer hospedagem estática: GitHub Pages, Netlify, Vercel, Cloudflare Pages.
