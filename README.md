# Análise Exploratória do Desempenho em Língua Portuguesa

Trabalho prático da disciplina **Análise Exploratória de Dados** — Bacharelado em Estatística, UFAM.

**Autor:** Pedro Henrique Duarte Franca de Castro

Análise descritiva do banco *Student Performance* (UCI Machine Learning Repository), arquivo `student-por.csv`: 649 estudantes de duas escolas secundárias portuguesas, com as notas na disciplina de Língua Portuguesa (G1, G2 e G3).

O relatório publicado está disponível pelo GitHub Pages, no endereço deste repositório (`https://<usuário>.github.io/<repositório>/`).

## Estrutura do repositório

| Arquivo / pasta | Conteúdo |
|---|---|
| `index.qmd` | Arquivo-fonte do relatório (Quarto + R) |
| `_quarto.yml` | Configuração do Quarto (formato HTML, saída em `docs/`) |
| `dados/student-por.csv` | Banco de dados usado (separador `;`) |
| `dados/student.txt` | Documentação original das variáveis |
| `docs/` | Relatório renderizado em HTML, publicado pelo GitHub Pages |

## Como reproduzir

Requisitos: [R](https://www.r-project.org/) (≥ 4.1), [Quarto](https://quarto.org/) (≥ 1.4) e os pacotes R abaixo.

```r
install.packages(c("ggplot2", "dplyr", "tidyr", "knitr", "rmarkdown"))
```

No terminal, dentro da pasta do repositório:

```bash
quarto render
```

O HTML é gerado em `docs/index.html`. Todos os números, tabelas e gráficos do relatório são produzidos pelo código do `index.qmd`.

## Fonte dos dados

Cortez, P. & Silva, A. (2008). *Using Data Mining to Predict Secondary School Student Performance*. UCI Machine Learning Repository: <https://archive.ics.uci.edu/dataset/320/student+performance> (licença CC BY 4.0).
