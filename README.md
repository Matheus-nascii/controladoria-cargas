# Controladoria de Cargas

Planilha em Excel para acompanhar as cargas, os pagamentos a motoristas terceiros e o resultado mensal de uma operação de intermediação de fretes.

O modelo segue a rotina da Oliveira's Log e da Sangão Transportes, no Sul de Santa Catarina. Clientes, motoristas, valores e números de CT-e são fictícios.

![Painel](prints/painel.png)

## Como a operação funciona

- A empresa fecha o frete com o cliente e contrata um motorista terceiro para a viagem.
- O motorista recebe 80% do valor combinado como antecipação, no carregamento.
- Os 20% restantes (saldo) são pagos depois da entrega. Enquanto não tem data definida, o saldo fica como "Aguardar".
- Parte dos motoristas chega por indicação, e a planilha guarda quem indicou cada um.
- A margem da empresa é a diferença entre o frete cobrado do cliente e o valor pago ao motorista.

## Abas

| Aba | Conteúdo |
|---|---|
| Painel | Indicadores do mês, conferências automáticas e gráficos. O mês e a empresa são escolhidos nas células amarelas. |
| Instruções | Rotina de uso, legenda de cores e explicação dos cálculos. |
| Cargas | Uma linha por carga, com as colunas separadas por etapa: carregamento, valores, antecipação, saldo, recebimento do cliente e controle. |
| Pagamentos | Antecipações e saldos em aberto: atrasados, aguardando data e os programados para os próximos 10 dias. |
| Despesas | Despesas da operação que não são o custo do motorista, separadas por empresa. |
| Orçamento | Meta mensal de receita, custo e resultado. |
| DRE Gerencial | Resultado mês a mês e comparação entre orçado e realizado. |
| Clientes | Receita, margem e valores a receber por cliente, com ranking de margem. |
| Motoristas | Cargas e pagamentos pendentes por motorista. |
| Cadastros | Listas usadas nas validações e parâmetros (percentual de antecipação, impostos e data de hoje). |

## O que a planilha calcula

- Antecipação: valor do motorista x 80%. O percentual fica na aba Cadastros.
- Saldo: valor do motorista menos a antecipação, mais ou menos um ajuste (desconto de avaria, descarga paga pelo motorista). Assim os dois sempre somam o valor combinado.
- Situação do saldo: Pago, Aguardar (sem data), Programado ou Atrasado, comparando a data programada com o dia de hoje.
- Vencimento do cliente: data do carregamento mais o prazo cadastrado para aquele cliente.
- Conferência de cada carga, que aponta:
  - CT-e repetido dentro da mesma empresa;
  - saldo pago sem a antecipação ter sido paga;
  - saldo pago com a carga ainda em trânsito;
  - ajuste sem motivo;
  - valor do motorista maior que o frete.
- O Painel e a DRE somam tudo por mês e por empresa. Com a opção "Todas", o critério de empresa vira "*" e a mesma fórmula soma as duas.

## Fórmulas e recursos usados

- SOMASES e CONT.SES para os totais por mês, empresa, cliente e motorista
- ÍNDICE e CORRESP para buscar o indicador do motorista e o prazo do cliente no cadastro
- SE, E e SEERRO nas regras de situação e de conferência
- ARRED, DATA, ANO, MÊS e HOJE nos valores e nas datas
- Validação de dados com listas, formatação condicional, filtros e painéis congelados
- Gráficos de colunas e de linhas

Não tem macro nem VBA.

## Como usar

1. Baixe o arquivo `Controladoria_Cargas_OliveirasLog.xlsx`.
2. No Painel, escolha o mês e a empresa.
3. Para lançar uma carga, vá até a primeira linha vazia da aba Cargas e preencha só as colunas com texto azul. As colunas em preto e verde são calculadas.
4. Motorista ou cliente novo deve ser cadastrado antes na aba Cadastros.

Cores das células: azul é valor digitado, preto é fórmula e verde é valor que vem de outra aba.

## Prints

![Cargas](prints/cargas.png)

![Pagamentos](prints/pagamentos.png)

![DRE Gerencial](prints/dre.png)
