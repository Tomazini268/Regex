Validação com Regex

Esta atividade é uma aplicação simples desenvolvida com HTML, CSS e JavaScript, que realiza a validação de um campo de entrada utilizando Expressões Regulares (Regex).

Funcionalidades

Validação de números inteiros e decimais
Feedback visual em tempo real:
✅ Borda verde para valores válidos
❌ Borda vermelha para valores inválidos
Exibição de mensagens dinâmicas para o usuário
Interface simples e centralizada

Tecnologias Utilizadas

HTML
CSS
JavaScript
Regex

Demonstração

A aplicação apresenta:

Um campo de entrada para digitar números
Um botão de validação
Uma mensagem indicando se o valor é válido ou inválido

Lógica da Validação

A validação é feita utilizando a seguinte expressão regular:

/^\d+(\.\d+)?$/

✔️ O que ela aceita:

Números inteiros (ex: 10, 25)
Números decimais (ex: 10.5, 3.14)
❌ O que ela rejeita:

Letras (ex: abc)
Caracteres especiais (ex: @#!)
Formatos inválidos (ex: 10., .5)
