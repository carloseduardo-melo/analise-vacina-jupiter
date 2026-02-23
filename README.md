# 💉 Caminhos da Imunização: Análise de Big Data sobre Mobilidade Vacinal no Ceará

Um pipeline de ETL (Extração, Transformação e Carga) em Python desenvolvido para processar microdados massivos do Programa Nacional de Imunizações (PNI). O objetivo principal é extrair, limpar e consolidar dados de vacinação do estado do Ceará para identificar padrões de **deslocamento vacinal** (quando o cidadão se vacina em um município diferente do qual reside).

## 🚀 O Desafio Técnico e a Solução

Os dados brutos do PNI são distribuídos em múltiplos arquivos `.zip` pesados, contendo dezenas de arquivos `.json`. Carregar tudo isso na memória RAM de uma vez é inviável para a maioria das máquinas (limitação de memória).

**A Arquitetura adotada:**
* **Leitura em Streaming:** O script utiliza as bibliotecas `zipfile` e `pd.read_json()` para abrir e processar cada `.json` diretamente de dentro do `.zip`, sem precisar descompactar os arquivos no disco.
* **Otimização de Memória:** Implementação de processamento por lotes (chunks informais). A cada arquivo processado, os dataframes temporários são deletados da memória e o `gc.collect()` (Garbage Collector) é acionado para evitar vazamento de memória (*memory leak*).
* **Append Dinâmico:** Os dados filtrados (apenas registros do `CE`) são gravados incrementalmente no arquivo final `vacinacao_ce_consolidado.csv`.

## 🛠️ Tecnologias Utilizadas

* **Python 3.x**
* **Pandas** (Manipulação e estruturação dos dados)
* **Zipfile / Glob / OS** (Manipulação de arquivos e diretórios)
* **GC (Garbage Collector)** (Gerenciamento de memória RAM)

## 📦 Como reproduzir o projeto localmente

### 1. Pré-requisitos
Certifique-se de ter o Python instalado. Clone este repositório e instale a dependência do Pandas:

```bash
git clone [https://github.com/carloseduardo-melo/analise-vacina-jupiter.git](https://github.com/carloseduardo-melo/analise-vacina-jupiter.git)
cd analise-vacina-jupiter
pip install pandas