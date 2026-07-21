# 🚚 Fretes Gondo — Site Institucional

Site institucional para a Fretes Gondo, empresa de fretes e pequenas mudanças em Curitiba, com foco em conversão direta via WhatsApp.

**[Ver site no ar](#)** *(link do GitHub Pages depois de publicado — veja abaixo)*

## Funcionalidades

- Botão de orçamento com link direto para o WhatsApp, já com mensagem pré-preenchida
- Seção hero com identidade visual da marca
- Grade de serviços oferecidos
- Áreas de cobertura em Curitiba e região
- Scroll suave para navegação interna
- Nav com sombra dinâmica ao rolar a página
- Totalmente responsivo (mobile-first)
- SEO otimizado com Schema Markup e Open Graph tags

## Tecnologias

- **HTML5 / CSS3** — sem frameworks
- **JavaScript puro (Vanilla JS)**
- Fontes: Barlow Bold (Google Fonts)

## Estrutura do projeto

```
fretes-gondo-site/
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── logo-nav.jpg
│   └── logo-hero.jpg
└── README.md
```

## Como rodar localmente

Como é um projeto 100% front-end, basta abrir o `index.html` no navegador:

```bash
git clone https://github.com/maheribas/fretes-gondo-site.git
cd fretes-gondo-site
```

Depois é só dar duplo clique no `index.html`.

## Publicando com GitHub Pages

1. No repositório do GitHub, vá em **Settings > Pages**
2. Em "Branch", selecione `main` e a pasta `/ (root)`
3. Salve — em poucos minutos o site estará em:
   `https://maheribas.github.io/fretes-gondo-site/`

## Notas de manutenção

- As imagens de logo foram extraídas para arquivos separados na pasta `assets/` (antes estavam embutidas em base64 direto no HTML, o que deixava o arquivo pesado e difícil de manter)
- Para trocar o logo, basta substituir os arquivos em `assets/logo-nav.jpg` e `assets/logo-hero.jpg`

---
Site desenvolvido por Maria Eduarda Ribas para o negócio Fretes Gondo.
