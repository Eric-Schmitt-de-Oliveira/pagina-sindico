Schmitt Síndicos Profissionais — página de tema livre

- Estudante: Eric Schmitt de Oliveira — Turma DSEM25M1/M3
- Unidade curricular: Programação de Aplicativos — Curso Técnico em Desenvolvimento de Sistemas
- Tema: gestão condominial (empresa de síndicos profissionais)

Descrição:
Página única, responsiva, que apresenta os serviços de uma empresa de gestão condominial e traz um **simulador de taxa condominial**: o usuário informa despesas mensais, número de unidades e percentual de fundo de reserva, e a página calcula a taxa mensal por unidade. Telefone, e-mail e endereço são fictícios.

Como abrir:
Baixe ou clone o repositório e abra `index.html` no navegador.

Estrutura:
- index.html — conteúdo (HTML semântico)
- style.css — aparência e responsividade (comentado)
- script.js` — validação, tratamento de erros e cálculo (comentado)
- img/ — imagens

 Regras de validação
| Campo               | Regra |
| Despesas mensais | obrigatório; número maior que 0 e até 10.000.000 (aceita vírgula) |
| Número de unidades | obrigatório; inteiro de 1 a 1000 |
| Fundo de reserva (%) | obrigatório; de 0 a 30 |

Fórmula: taxa = despesas × (1 + reserva/100) ÷ unidades. Erros são lançados com `throw` e tratados em `try/catch`; a mensagem aparece junto do campo.

Fontes consultadas
- MDN Web Docs — https://developer.mozilla.org/pt-BR/
- W3Schools — https://www.w3schools.com/
- HTML Standard (WHATWG) — https://html.spec.whatwg.org/

Uso de inteligência artificial
Usei a IA claude, para me ajudar no javascript principalmente na parte de erros no caso para não enviar se estiver com a caixa vazia.

Acessibilidade
Idioma pt-BR, link para:Pular para o conteúdo, label em cada campo, alt nas imagens (vazio nas decorativas), erros com role="alert" e foco visível no teclado.
