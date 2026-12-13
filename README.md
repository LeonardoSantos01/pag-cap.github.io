# Página de captura — Workshop

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white) ![Status](https://img.shields.io/badge/Status-Laborat%C3%B3rio-334155?style=flat-square)

## Visão geral

Protótipo estático de uma landing page de inscrição em workshop de programação, com foco na composição visual de formulários e chamadas para ação.

## Funcionalidades implementadas

- Cabeçalho com logotipo, título e chamada promocional.
- Campos visuais para nome e e-mail.
- Checkbox de consentimento e botão de inscrição.
- Estilização com CSS e Google Fonts.

## Arquitetura

```mermaid
flowchart LR
    A[Navegador] --> B[index.html]
    B --> C[CSS]
    C --> D[Interface]
```

Aplicação estática executada no navegador, sem servidor de aplicação próprio ou banco de dados.

## Estrutura

```text
index.html
css/style.css
css/img/ (referenciado pelo CSS/HTML)
```

## Como executar

Pré-requisitos: Git e navegador moderno.

```bash
git clone https://github.com/LeonardoSantos01/pag-cap.github.io.git
cd pag-cap.github.io
```

Abra o arquivo `index.html` no navegador. Não há etapa de instalação ou build. Recursos externos, quando utilizados, exigem conexão à internet.

## Limitações conhecidas

- Não existe backend ou integração de cadastro; nenhum lead é persistido pela aplicação.
- O campo de e-mail utiliza um tipo HTML inválido (`e-mail`), e o formulário não possui validação completa.
- Dimensões fixas exigem revisão para dispositivos móveis.

## Validação manual

Abra a página, confira o carregamento dos estilos, redimensione a janela e teste os elementos interativos. Não há suíte automatizada identificada; a execução visual não foi validada nesta revisão.

## Roadmap

- [ ] Corrigir tipos, nomes e rótulos dos campos.
- [ ] Adaptar layout para dispositivos móveis.
- [ ] Integrar envio seguro e tratamento de consentimento, caso o protótipo evolua.

## Responsável pelo repositório

[Leonardo Santos](https://github.com/LeonardoSantos01) · Projeto de estudo.

Nenhuma licença explícita foi identificada na raiz; consulte os direitos dos materiais antes de reutilizá-los.
