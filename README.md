# Exodus Fintech

Atividade individual FIAP: Muito estilo sem sofrimento e Rede Social dos Desenvolvedores.

Implementação da tela **Visão geral** do projeto Exodus Fintech da Fase 2, com identidade preta e dourada, resumo financeiro, fluxo de caixa, despesas por categoria e movimentações recentes.

## Abrir o projeto

Extraia todos os arquivos do ZIP para a mesma pasta e abra `index.html` no navegador. Não é necessário instalar dependências, executar servidor ou ter conexão com a internet. O CSS do Tailwind já está compilado em `css/styles.css`. Os ícones e o gráfico são SVG incorporados ao HTML, sem arquivos externos.

## Tecnologias e organização

- `index.html`: uma única tela, com HTML semântico em português.
- `css/styles.css`: Tailwind CSS compilado e estilos do projeto.
- `src/input.css`: fonte dos estilos e configuração do Tailwind.
- `package.json` e `package-lock.json`: dependências para recompilar os estilos.

O layout utiliza utilitários de grid, flex, espaçamento e breakpoints do Tailwind CSS. Adapta-se ao celular com cartões em uma coluna, reorganização do menu e gráficos fluidos. Há link para pular ao conteúdo, foco visível, descrição do gráfico e tabela acessível dos valores.

## Recompilar o CSS (opcional)

Com Node.js e npm instalados:

```sh
npm ci
npm run build
```

## Escopo

Protótipo estático acadêmico com dados demonstrativos, sem JavaScript ou conexão com banco de dados. A navegação leva às seções implementadas; as próximas áreas são indicadas no menu. Os valores intermediários do gráfico são ilustrativos. A tela original da Fase 2 orienta a identidade e a composição visual.
