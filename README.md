## Schmitt Síndicos Profissionais — página de tema livre

## Estudante: Eric Schmitt de Oliveira — Turma DSEM25M1/M3
## Unidade curricular: Programação de Aplicativos — Curso Técnico em Desenvolvimento de Sistemas
Tema: gestão condominial (empresa de síndicos profissionais)

## Descrição:
Página única, responsiva, que apresenta os serviços de uma empresa de gestão condominial e traz um simulador de taxa condominial: o usuário informa despesas mensais, número de unidades e percentual de fundo de reserva, e a página calcula a taxa mensal por unidade. Telefone, e-mail e endereço são fictícios.

## Como abrir:
Baixe ou clone o repositório e abra `index.html` no navegador.

## Estrutura:
- index.html — conteúdo 
- style.css — aparência e responsividade
- script.js — validação, tratamento de erros e cálculo 
- img — imagens

 ## Regras de validação
| Campo               | Regra |
| Despesas mensais | obrigatório; número maior que 0 e até 10.000.000 (aceita vírgula) |
| Número de unidades | obrigatório; inteiro de 1 a 1000 |
| Fundo de reserva (%) | obrigatório; de 0 a 30 |

## Fórmula: taxa = despesas × (1 + reserva/100) ÷ unidades. Erros são lançados com `throw` e tratados em `try/catch`; a mensagem aparece junto do campo.

##Fontes das imagens
fachada-condominio -https://www.hacasa.com.br/para-comprar/porto-blumen/
icone-custos -https://www.flaticon.com/br/icone-gratis/despesas_2719703
icone-inventario -https://www.flaticon.com/br/icone-gratis/inventario_2897785
icone-manutenção -https://www.flaticon.com/br/icone-gratis/manutencao_840127

## Uso de inteligência artificial
Usei a IA claude, para me ajudar no javascript principalmente na parte de erros no caso para não enviar se estiver com a caixa vazia, é usei IA para remover as logos do condominio.

## Acessibilidade
Idioma pt-BR, link para:Pular para o conteúdo, label em cada campo, alt nas imagens (vazio nas decorativas), erros com role="alert" e foco visível no teclado.
