# Esperança de vida: como evoluiu Angola?

Análise exploratória da esperança de vida em Angola, comparada com a Namíbia e Portugal.

## Dados
- Fonte: [Our World in Data](https://ourworldindata.org/life-expectancy)
- Ficheiro: `dados/life-expectancy.csv`
- 21 565 linhas e 4 colunas: `Entity`, `Code`, `Year`, `Life expectancy`

## Método
- Inspeção dos dados e dos valores em falta
- Exclusão de linhas sem código ou com código `OWID` (agregados e algumas regiões)
- Comparação entre países de 1950 a 2023

## Principais resultados
- Angola passou de 35,9 para 64,6 anos entre 1950 e 2023 (+28,7).
- A subida acelera a partir de 2002, o que coincide com o fim da guerra civil.
- Em 2023, Angola está 2,8 anos abaixo da Namíbia e 17,8 abaixo de Portugal.

## Limitações
- A análise mostra quando houve mudanças, mas não prova as causas.
- Os valores mais antigos têm provavelmente maior incerteza.

## Como reproduzir
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas matplotlib jupyter
jupyter notebook notebooks/Esperanca_vida.ipynb
```

## Próximos passos
- Comparar com mais países africanos
- Relacionar com a despesa em saúde

