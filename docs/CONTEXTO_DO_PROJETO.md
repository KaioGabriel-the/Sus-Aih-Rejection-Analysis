# Contexto do projeto

## Objetivo

Este projeto organiza a preparação e a análise de dados de internações hospitalares do SUS para dois artigos sobre rejeição de AIH, recuperação e perda definitiva.

## Fontes

- SIH/SUS: aprovações e rejeições de AIH.
- CNES: estabelecimento, natureza jurídica, porte, gestão e especialidade.
- IBGE: municípios, unidades da Federação e regiões.
- IPCA: atualização monetária utilizada na análise dos valores.
- Malha municipal: representação espacial utilizada no Artigo 1.

## Fontes e citação

Os dados brutos são consolidados e padronizados por Rafael Trindade na versão 12 do **Brazilian Kaggle DataHub**:

TRINDADE, Rafael. **Brazilian Kaggle DataHub: dados públicos brasileiros de saúde e demografia**. Kaggle, 2026. Disponível em: https://www.kaggle.com/datasets/rafatrindade/brazilian-kaggle-datahub.

As instituições originárias devem ser citadas diretamente:

- BRASIL. Ministério da Saúde. DATASUS. **Sistema de Informações Hospitalares do SUS (SIH/SUS)**.
- BRASIL. Ministério da Saúde. DATASUS. **Cadastro Nacional de Estabelecimentos de Saúde (CNES)**.
- INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). **Sistema IBGE de Recuperação Automática (SIDRA)**.

## Unidade de análise

### Artigo 1

Avalia diferenças por município, UF, região e tempo. Os principais desfechos são:

1. taxa de rejeição por apresentação;
2. recuperação em até seis meses após a primeira rejeição; e
3. taxa de perda definitiva.

A análise regional usa coortes mensais e acompanha a recuperação ao longo do tempo. Quando um estado não tem série completa de rejeições, os períodos sem arquivos são excluídos em vez de serem interpretados como taxa zero.

### Artigo 2

Avalia a associação entre características institucionais do hospital e os desfechos. A unidade principal é o hospital identificado pelo CNES. Os resultados comparam grupos dentro da mesma UF e podem separar hospitais públicos municipais, estaduais e federais, empresas públicas, hospitais privados lucrativos e entidades sem fins lucrativos.

## Definições

- **Apresentação:** registro individual de uma AIH submetida ao faturamento.
- **Rejeição:** registro que não foi aprovado na apresentação.
- **Recuperação:** AIH rejeitada pelo menos uma vez e aprovada em até seis meses após a primeira rejeição.
- **Perda definitiva:** AIH única rejeitada que não foi aprovada dentro da janela de seis meses.
- **Perda estrita:** sensibilidade que também exclui da perda uma internação paga sob outro número de AIH.

Os resultados de hospitais não apresentam nomes ou rankings identificáveis.

## Sequência de execução

1. `01_etl_sih_cnes_ibge.ipynb`
2. `01b_etl_complementar.ipynb`
3. `02_analise_artigo1.ipynb`
4. `03_analise_artigo2.ipynb`

A base deve ser rerodada nessa ordem antes da publicação. O notebook `01b` produz a base hospitalar usada pelo Artigo 2 e não reutiliza o arquivo antigo `tabela_artigo2_hospitais.parquet`.
