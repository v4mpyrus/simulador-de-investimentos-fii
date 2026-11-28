# 📊 FINORA INVEST — Simulador de Investimentos em Fundos Imobiliários (FIIs)

Projeto desenvolvido como Desafio de Projeto do bootcamp **"Reclame AQUI - Dados e IA na Prática"**, oferecido pela [Digital Innovation One (DIO)](https://web.dio.me/home).

## 🎯 Objetivo

O **FINORA INVEST** é uma ferramenta desenvolvida no Microsoft Excel com o objetivo de auxiliar na simulação e no planejamento de investimentos em Fundos de Investimento Imobiliário (FIIs).

A ferramenta permite que o usuário explore diferentes cenários de investimento, compreendendo como os aportes mensais, o tempo e a rentabilidade podem influenciar a construção de patrimônio e a geração de renda passiva.

Por meio de cálculos automatizados, o simulador oferece:

- Projeção do patrimônio acumulado a partir de aportes mensais recorrentes;
- Estimativa de dividendos mensais com base no patrimônio projetado;
- Comparação de cenários de investimento em diferentes períodos;
- Sugestão de distribuição da carteira entre diferentes categorias de FIIs;
- Alocação de investimentos de acordo com o perfil de risco do investidor.

## ⚙️ Funcionalidades

A planilha está organizada em três blocos principais, concentrados na aba **SIMULADOR**.

### 1. Configurações gerais

Área destinada à definição dos parâmetros iniciais do planejamento financeiro:

- Salário mensal do investidor;
- Taxa média de rendimento mensal da carteira;
- Sugestão automática de aporte mensal, considerando 30% do salário informado.

### 2. Simulação de investimentos

Com base no valor do aporte mensal, no prazo de investimento e na taxa de rendimento mensal, o FINORA INVEST calcula automaticamente:

- **Patrimônio acumulado:** projeção do valor total acumulado ao longo do período, considerando os aportes recorrentes e os juros compostos;
- **Dividendos mensais estimados:** cálculo da renda mensal projetada a partir do patrimônio acumulado e da taxa de rendimento informada;
- **Cenários de longo prazo:** tabela comparativa com projeções para 2, 3, 4, 5, 10, 20 e 30 anos.

Os cálculos permitem visualizar como a constância dos aportes e o fator tempo podem contribuir para a evolução do patrimônio.

### 3. Alocação por perfil de investidor

O simulador conta com uma funcionalidade de distribuição de aportes conforme o perfil de risco selecionado pelo usuário.

Através de uma lista suspensa, é possível escolher entre três perfis:

- **Conservador**
- **Moderado**
- **Agressivo**

A partir da seleção, a planilha consulta automaticamente uma tabela auxiliar localizada na aba **DADOS DO PERFIL**, identificando os percentuais sugeridos para cada categoria de FII:

- Fundos de Papel;
- Fundos de Tijolo;
- Fundos Híbridos;
- Fundos de Fundos (FOFs).

Com esses percentuais, o simulador calcula os valores em reais destinados a cada categoria, considerando o aporte mensal definido pelo usuário.

## 🧮 Conceitos e recursos aplicados

Durante o desenvolvimento do FINORA INVEST, foram utilizados diferentes recursos do Microsoft Excel:

| Recurso | Aplicação |
|---|---|
| **VF (Valor Futuro)** | Projeção do patrimônio com aportes recorrentes e juros compostos. |
| **PROCV** | Busca de percentuais de alocação conforme perfil e categoria de FII. |
| **Chave composta** | Cruzamento das informações de perfil de investidor e tipo de fundo. |
| **Intervalos nomeados** | Organização das referências utilizadas nas fórmulas. |
| **Validação de dados** | Criação de listas suspensas para seleção do perfil. |
| **Tabelas auxiliares** | Organização dos dados de alocação na aba DADOS DO PERFIL. |

## 🖼️ Demonstração do Projeto

Confira abaixo algumas capturas de tela do FINORA INVEST, apresentando suas principais funcionalidades e a interface da planilha.

<img width="675" height="600" alt="01" src="https://github.com/user-attachments/assets/225c1f15-2679-4fcc-932f-d3055ca83e90" />
<img width="678" height="577" alt="02" src="https://github.com/user-attachments/assets/3a35cde8-db26-4358-a9e2-132b5dd21ceb" />

## 🚀 Como utilizar

1. Faça o download do arquivo `FINORA_INVEST.xlsx` neste repositório.
2. Abra a planilha no Microsoft Excel.
3. Informe os parâmetros desejados nos campos editáveis:
   - Salário mensal;
   - Valor do aporte mensal;
   - Prazo de investimento em anos;
   - Taxa de rendimento mensal.
4. Selecione o perfil de investidor desejado.
5. Visualize os resultados e compare os diferentes cenários de investimento.

Os cálculos e as projeções são atualizados automaticamente conforme os parâmetros informados.

## 🛠️ Tecnologias e ferramentas

- Microsoft Excel;
- Funções financeiras;
- Fórmulas de busca e referência;
- Organização e estruturação de dados;
- Validação de dados;
- Intervalos nomeados.

## 📚 Aprendizados

O desenvolvimento do FINORA INVEST proporcionou a aplicação prática de conhecimentos relacionados à organização de dados, construção de fórmulas e automatização de processos no Excel.

Entre os principais aprendizados, destacam-se:

- Utilização de funções financeiras para projeções de investimentos;
- Aplicação de juros compostos em cenários de aportes recorrentes;
- Estruturação de tabelas auxiliares para organização e consulta de dados;
- Utilização de funções de busca para automatizar a recuperação de informações;
- Criação de ferramentas interativas por meio de validação de dados;
- Documentação e organização de projetos utilizando o GitHub.

## 👤 Autor

Desenvolvido por **Sthe**, como parte da trilha **Santander/Reclame AQUI - Dados e IA na Prática**, oferecida pela Digital Innovation One (DIO).

---

**Aviso:** Projeto desenvolvido para fins educacionais. As taxas de rendimento, projeções e percentuais de alocação são parâmetros ilustrativos. Os resultados apresentados não representam garantias de rentabilidade nem recomendações de investimento.
