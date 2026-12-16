# Desafio 03: O Mistério do Festival Ilha do Som

## Squad
_o nome de cada integrante e a trilha de cada um (Ciência de Dados ou Automação)_
 - Alexandre Ferreira de Oliveira - Ciëncia de Dados
 - Marcos do Amaral Moreira - Ciência de Dados
 - João Marcos Rodrigues Coelho - Ciência de Dados
 - Samuel Boas Araújo da Silva - Automação com IA
 - Lanay Costa de Andrade - Ciência de Dados
 - Amanda Cristina Roxo Felix - Ciência de Dados

## Ferramenta usada: 

* Python (`pandas`, `seaborn`, `matplotlib`) no Jupyter Notebook
* Link da planilha do Squad: [Planilha do Squad](https://docs.google.com/spreadsheets/d/1-W8MmwjMXUz2ZiQ1NLI_McpbJj8sbLp8H7FsRW-vFPc/edit)

## Como fizemos: 
```
1. **Tratamento das vendas:** Removemos as 6 linhas duplicadas da base bruta (restando 128 registros únicos somando R$ 225.993,47), padronizamos os nomes dos setores (`Bar Central`, `Bar Lagoa`, `Bar Palco Principal` e `Praça de Alimentação`) e das faixas horárias (`16h - 18h`, `18h - 20h`, `20h - 22h` e `22h - 00h`) e convertemos os valores monetários em texto (`R$ ...`) para número decimal.
2. **Preparação dos relatos:** Convertemos a coluna `Data_Hora` para o formato de data e hora, criamos a coluna `faixa_horaria` e filtramos os relatos de problema (`Fila`, `Estoque` e `Pagamento`) nos 4 pontos de venda.
3. **Cruzamento das bases e variação:** Agrupamos vendas e relatos por `setor` e `faixa_horaria`, unimos as tabelas e calculamos a variação percentual de faturamento de cada faixa em relação à faixa anterior do mesmo setor.
4. **Mapas de calor:** Geramos dois mapas de calor (`setor` nas linhas e `faixa_horaria` nas colunas), um para o valor vendido em reais e outro para a quantidade de relatos de problema.

```

### Mapa de Calor 1
![Mapa 1](imagens/mapa-calor_Problemas.png)

### Mapa de Calor 2
![Mapa 2](imagens/mapa-calor_setorEHorario.png)


## Perguntas

1. Em qual horário e setor houve mais reclamação?
  - Ao analisar o mapa de calor, foi possível perceber que o horário entre 20h e 22h concentrou a maior quantidade de reclamações, sendo 22 dos 39 registros de problemas. A Praça de Alimentação foi o setor que mais chamou atenção nesse período, com 10 reclamações.
    
2. Qual foi o principal motivo das reclamações em cada local?
  - De acordo com os relatos do público, foi possível perceber que cada setor apresentou dificuldades diferentes. No Bar Central, o principal problema foram as filas. No Bar Lagoa, as filas e as falhas nos pagamentos tiveram a mesma frequência. Já no Bar Palco Principal, os problemas com pagamentos foram os mais recorrentes, enquanto na Praça de Alimentação predominou a falta de estoque.
    
3. Onde e quando as reclamações coincidem com a queda nas vendas, ou seja, que problema mais fez o festival perder dinheiro?
  - Ao comparar os dois mapas de calor, foi possível observar que, enquanto os bares apresentaram um aumento nas vendas entre 20h e 22h em relação ao horário anterior, a Praça de Alimentação apresentou uma queda no faturamento, passando de R$ 33.803,26 para R$ 27.538,66, uma redução de 18,53%.
Essa queda de R$ 6.264,60 aconteceu justamente no horário em que o setor concentrou 10 reclamações. A falta de estoque foi o problema mais recorrente, seguida pelas filas e pelas dificuldades com pagamentos. Esses problemas podem ter contribuído para a desistência de compras e a redução das vendas, tornando a Praça de Alimentação, entre 20h e 22h, o ponto crítico do festival.

## Resumo (Contrato de saída)

| `ponto_critico` | `principal_motivo` | `qtd_relatos_ponto_critico` | `variacao_vendas` | `recomendacoes` |
| :--- | :--- | :---: | :---: | :--- |
| Praça de Alimentação, 20h - 22h | Estoque / Pagamento | 10 | -18,5% | 1) Reforçar o estoque de pratos típicos na Praça de Alimentação antes das 20h para evitar rupturas no horário de jantar; 2) Garantir redundância de rede e contingência para maquininhas, Pix e sistema de fichas entre 20h e 22h na Praça de Alimentação e nos bares; 3) Ampliar os caixas ativos e separar filas de compra e retirada nos horários de pico para reduzir desistências. |

## Recomendações

1. **Reforçar o estoque de pratos típicos na Praça de Alimentação antes das 20h**, onde o setor apresentou queda de **-18,5%** nas vendas e concentrou **10 relatos de problema** na faixa de **20h - 22h**, evitando que pratos como arroz de cuxá, camarão, peixe frito e caranguejo acabem no horário de maior procura[cite: 7, 10, 20].
2. **Garantir redundância de internet/rede e contingência operacional para pagamentos e fichas entre 20h e 22h** na **Praça de Alimentação** e no **Bar Palco Principal**, reduzindo quedas de maquininhas, travamentos de sistema e transações recusadas no pico do festival[cite: 7, 10, 20].
3. **Aumentar o número de caixas abertos e separar as filas de pagamento e retirada** no **Bar Central** e na **Praça de Alimentação** a partir das **18h/20h**, diminuindo o tempo de espera e as desistências de compra antes dos shows[cite: 7, 10, 20].
