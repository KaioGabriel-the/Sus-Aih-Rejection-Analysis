# Artigos AIH-SUS

Análise reprodutível das rejeições de internações hospitalares e de sua recuperação no Sistema Único de Saúde, com bases do SIH/SUS, CNES e IBGE.

## Conteúdo

- `01_etl_sih_cnes_ibge.ipynb`: prepara a base municipal, UF-mensal e de residência.
- `01b_etl_complementar.ipynb`: acrescenta recuperação mensal, motivos de rejeição e resultados por hospital.
- `02_analise_artigo1.ipynb`: desigualdades regionais, temporais e municipais da rejeição e da perda definitiva.
- `03_analise_artigo2.ipynb`: associação entre características institucionais dos hospitais e os desfechos.

Execute os notebooks nesta ordem:

1. `01_etl_sih_cnes_ibge.ipynb`
2. `01b_etl_complementar.ipynb`
3. `02_analise_artigo1.ipynb`
4. `03_analise_artigo2.ipynb`

Os dois primeiros baixam os dados brutos do Kaggle. Os notebooks não incluem esses arquivos, que ultrapassam 10 GB.

## Estrutura

```text
data/
  processed/     Bases processadas usadas pelos notebooks
  externos/      IPCA e malha municipal
notebooks/       Versões finais dos notebooks
resultados/
  artigo1/       Tabelas e figuras do Artigo 1
  artigo2/       Tabelas e figuras do Artigo 2
docs/            Contexto metodológico do projeto
```

## Instalação

Com Python 3.10 ou superior:

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter lab
```

No Google Colab, os notebooks podem montar o Google Drive em `MyDrive/artigos_aih`. Fora do Colab, os diretórios locais descritos acima são usados automaticamente.

## Dados

O repositório inclui apenas bases processadas e dados externos necessários às análises. Os dados brutos não são versionados.

A tabela `tabela_artigo2_hospital_ano.parquet` contém o código CNES para reproduzir a unidade hospitalar. O código é público; nenhuma tabela ou figura publicada contém nome de hospital. Antes da submissão pública, o código CNES pode ser substituído por identificador anônimo.

## Citação

Os dados brutos consolidados foram obtidos da versão 12 do DataHub Brasil:

TRINDADE, Rafael. **Brazilian Kaggle DataHub: dados públicos brasileiros de saúde e demografia**. Kaggle, 2026. Disponível em: https://www.kaggle.com/datasets/rafatrindade/brazilian-kaggle-datahub. Acesso em: 27 dez. 2026.

Ao utilizar os dados de origem, cite também as instituições produtoras:

- BRASIL. Ministério da Saúde. DATASUS. **Sistema de Informações Hospitalares do SUS (SIH/SUS)**. Brasília, DF: Ministério da Saúde. Disponível em: https://datasus.saude.gov.br/acesso-a-informacao/producao-hospitalar-sih-sus.
- BRASIL. Ministério da Saúde. DATASUS. **Cadastro Nacional de Estabelecimentos de Saúde (CNES)**. Brasília, DF: Ministério da Saúde. Disponível em: https://cnes.datasus.gov.br/.
- INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). **Sistema IBGE de Recuperação Automática (SIDRA)**. Rio de Janeiro: IBGE. Disponível em: https://sidra.ibge.gov.br/.

## Desfechos

- **Rejeição por apresentação:** rejeições divididas pelas apresentações aprovadas e rejeitadas.
- **Recuperação:** AIHs rejeitadas que são aprovadas em até seis meses após a primeira rejeição.
- **Perda definitiva:** AIHs únicas rejeitadas e não aprovadas em até seis meses.

O código registra tanto a perda principal quanto uma sensibilidade que desconta internações pagas posteriormente sob outro número de AIH.

## Licença

Este projeto é distribuído sob a licença MIT. Consulte [LICENSE](LICENSE).
