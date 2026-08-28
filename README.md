# raislan.net — Portfólio

Portfólio pessoal desenvolvido para candidaturas a estágio, com destaque também para projetos em Inteligência Artificial, robótica e modelagem 3D.

![status](https://img.shields.io/badge/status-em%20constru%C3%A7%C3%A3o-3DDC84)

## Sobre o projeto

Site estático, single-page, com identidade visual inspirada em painéis de status de rede — indicadores de link, badges de status e uma topologia animada representando o caminho de um pacote (cliente → switch → roteador → internet).

Principais seções:

- **Hero** — apresentação, foto e status de disponibilidade
- **Destaque internacional** — participação na competição de robótica FIRA (Coreia do Sul, 2025)
- **Sobre** — cards animados com formação e áreas de interesse
- **Skills** — conhecimentos organizados por categoria (redes, diagnóstico, tecnologia, modelagem 3D)
- **Projetos** — cards com imagem, ficha técnica (specs) e tags, reutilizáveis para novos projetos
- **Formação** — linha do tempo estilo git log
- **Contato** — e-mail, telefone, GitHub e localização

## Tecnologias

- HTML5 semântico
- CSS3 (variáveis customizadas, grid, animações, `IntersectionObserver` para scroll-reveal)
- JavaScript puro (vanilla), sem frameworks ou build step
- Fontes: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) e [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts

## Estrutura

```
.
├── assets/
│   ├── icons/
│   │   └── favicon.ico
│   └── images/
│       ├── board_image.png
│       ├── car_image.png
│       ├── goat_classifier_image.jpg
│       ├── keyboard_image.png
│       ├── keychain_image.png
│       ├── me_image.jpg
│       ├── team_image.jpg
│       └── wireshark_image.png
├── README.md
├── index.html
└── style.css
```

## Como rodar localmente

Não há dependências nem processo de build — é só abrir o arquivo:

```bash
git clone https://github.com/raislan-italo/Portifolio.git
cd Portifolio.git
```

Depois, abra o `index.html` direto no navegador ou sirva com uma extensão como o **Live Server** (VS Code) para recarregamento automático.

## Contato

**Raislan Ítalo de Sousa da Silva**
📧 raislanitalo62@gmail.com  
📍 Caxias — MA, Brasil  
🔗 [github.com/raislan-italo](https://github.com/raislan-italo)

---

Feito por Raislan Ítalo.