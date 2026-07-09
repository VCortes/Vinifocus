# Vinifocus 🍅

App de Pomodoro (foco e produtividade) em uma única página HTML, sem dependências.
Timer configurável, modos de foco/pausa e sons de alarme/tique.

**Site no ar:** https://vcortes.github.io/Vinifocus/

## Estrutura

```
Vinifocus/
├── index.html        # O app completo (HTML + CSS + JS inline)
├── sounds/           # Áudios de alarme e tique-taque
│   ├── alarm-*.{ogg,wav,mp3}
│   ├── tick-*.{ogg,mp3}
│   └── CREDITS.txt   # Créditos dos sons
└── README.md
```

## Rodar localmente

É um site estático — basta abrir o `index.html` no navegador.
Para servir via HTTP local (recomendado, evita bloqueios de áudio):

```powershell
# Python
python -m http.server 8000

# ou Node
npx serve .
```

Acesse http://localhost:8000

## Como foi publicado (GitHub Pages)

```powershell
# 1. Renomeia pra index.html (a URL raiz abre o app direto)
Rename-Item "pomodoro.html" "index.html"

# 2. Inicializa o git e faz o primeiro commit
git init
git add .
git commit -m "Vinifocus - app pomodoro"

# 3. Cria o repositório no GitHub e envia (público)
gh repo create Vinifocus --public --source=. --push

# 4. Liga o GitHub Pages (branch main, raiz do projeto)
gh api --method POST /repos/VCortes/Vinifocus/pages -f "source[branch]=main" -f "source[path]=/"
```

## Atualizar o site

Depois de qualquer alteração:

```powershell
git add .
git commit -m "descrição da mudança"
git push
```

O GitHub Pages republica sozinho em ~1 minuto.
