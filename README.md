# Currículo Web — Rafael Lisboa

**Status:** Publicado · **Deploy:** GitHub Pages (`master`) · **Idiomas:** PT-BR | EN · **Licença:** MIT

## Objetivo

Publicar a versão web bilíngue (português e inglês) do currículo profissional de Rafael Lisboa, mantendo alinhamento direto com a fonte mestre em YAML (`raflisboa/raflisboa.github.io`) e com os perfis públicos.

## Arquitetura e tecnologias

- **Base visual:** fork adaptado do template *DevPortfolio* (Ryan Fitzgerald).
- **Tecnologias:** HTML5, CSS3/Sass, JavaScript, Bootstrap, Font Awesome e Gulp para compilação de ativos.
- **Tipografia:** família tipográfica `Lato`.
- **Hospedagem:** GitHub Pages servido a partir da branch `master`.
- **Compartilhamento:** metadados Open Graph configurados com pré-visualização em `images/og-preview.png`.

## Estrutura do repositório

```text
.
├── css/                 # Folhas de estilo compiladas
├── images/              # Imagens e pré-visualização Open Graph (og-preview.png)
├── js/                  # Scripts de interação e alternância de idioma
├── libs/font-awesome/   # Ícones Font Awesome
├── scss/                # Arquivos fonte Sass
├── favicon.ico          # Ícone do navegador
├── gulpfile.js          # Tarefas de build (Gulp)
├── index.html           # Página principal do currículo web
├── LICENSE.md           # Licença MIT
├── package.json         # Dependências de desenvolvimento
├── package-lock.json    # Trava de versões npm
└── README.md            # Documentação do repositório
```

## Como executar e publicar

Para visualização local sem recompilação de estilos, basta iniciar um servidor HTTP local na raiz do projeto:

```bash
python3 -m http.server 8000
```

Caso altere arquivos em `scss/` ou `js/`, execute o build via Node.js e Gulp:

```bash
npm install
npx gulp
```

A publicação ocorre automaticamente via GitHub Pages a cada push na branch `master`.

## Links úteis

- **Currículo web publicado:** [raflisboa.github.io/cv](https://raflisboa.github.io/cv/)
- **Currículo em PDF (PT-BR):** [raflisboa.github.io/cv_pt.pdf](https://raflisboa.github.io/cv_pt.pdf)
- **Currículo em PDF (EN):** [raflisboa.github.io/cv_en.pdf](https://raflisboa.github.io/cv_en.pdf)
- **Portfólio:** [raflisboa.github.io/site](https://raflisboa.github.io/site/)

## Licença e contato

Distribuído sob a licença **MIT** (baseado no projeto original *RyanFitzgerald/devportfolio*). Consulte o arquivo `LICENSE.md` para detalhes.

- **E-mail:** rafael.lisboa0@gmail.com
- **LinkedIn:** [linkedin.com/in/raflisboa](https://www.linkedin.com/in/raflisboa/)
