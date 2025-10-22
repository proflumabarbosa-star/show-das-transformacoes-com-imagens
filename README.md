# Show das Transformações Físicas e Químicas – Versão Adaptada com Imagens

Este é um jogo educacional interativo desenvolvido em HTML, CSS e JavaScript, destinado a alunos do Ensino Fundamental. Ele tem como objetivo ensinar sobre **transformações físicas e químicas** de maneira visual e intuitiva, utilizando imagens representativas das transformações.

## Para jogar:
https://github.com/proflumabarbosa-star/show-das-transformacoes-com-imagens/blob/main/qrcodeshowcomimagens.png

## Funcionalidades

- Perguntas apresentadas com **imagens ilustrativas** das transformações.
- Cada imagem possui uma **legenda** que explica a situação apresentada.
- Respostas simplificadas para **dois tipos**: "Física" ou "Química".
- Contador de acertos e número de questões.
- Recursos de ajuda:
  - **Pular** questão.
  - **Consultar caderno** (revela a resposta correta uma vez).
  - **Desistir** do jogo.
- Tela final com mensagem de desempenho e opção de jogar novamente.

## Como Jogar

1. Clique em **"Iniciar o Show das Transformações!"** na tela inicial.
2. Observe a imagem da transformação e leia a legenda.
3. Escolha se a transformação é **Física** ou **Química**.
4. Receba feedback imediato:
   - Verde: acertou.
   - Vermelho: errou, mostrando a resposta correta.
5. Avance para a próxima questão clicando em **"Próxima Questão"**.
6. Ao final, veja seu aproveitamento e pontuação.

## Estrutura do Projeto
/ (raiz do projeto)
│
├─ index.html # Página principal do jogo
├─ style.css # (Opcional) arquivo separado de estilos
├─ script.js # (Opcional) arquivo separado de JavaScript
└─ imagens/ # Pasta contendo imagens das transformações
├─ congelamento.png
├─ derretimento.png
├─ queima_papel.png
└─ fermentacao.png


## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (ES6)

## Como Rodar

1. Clone este repositório ou faça download do ZIP.
2. Certifique-se de manter a estrutura de pastas `imagens/` com as imagens correspondentes.
3. Abra o arquivo `index.html` em um navegador moderno (Chrome, Firefox, Edge ou Safari).
4. O jogo estará pronto para uso offline.

## Personalização

- **Adicionar novas questões:** basta adicionar novos objetos no array `questoes` no arquivo JavaScript, definindo `imagem`, `legenda` e `resposta`.
- **Alterar cores e estilo:** personalize o CSS no arquivo `<style>` ou em um arquivo separado.
- **Alterar número de alternativas:** atualmente fixo em “Física” ou “Química”, mas pode ser expandido se desejar.

## Objetivo Pedagógico

- Facilitar a compreensão de transformações físicas e químicas por meio de **recursos visuais**.
- Tornar a aprendizagem acessível para **alunos com necessidades específicas**, evitando grandes blocos de texto.
- Estimular o raciocínio lógico e observação científica.

---

Desenvolvido por: Luma Barbosa

