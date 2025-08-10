# Aula 4 — Dashboard Interativo (Imersão Dados com Python)

Este repositório contém o exercício desenvolvido na "Aula 4 da Imersão Dados com Python". O objetivo é construir um dashboard interativo com Streamlit para explorar salários na área de dados.

## Destaques do Projeto
- Filtros na barra lateral: ano, senioridade, tipo de contrato e tamanho da empresa
- KPIs: salário médio, salário máximo, total de registros e cargo mais frequente
- Gráficos interativos (Plotly):
  - Top 10 cargos por salário médio (barras horizontais)
  - Distribuição de salários (histograma)
  - Proporção dos tipos de trabalho (remoto/híbrido/presencial) — pizza
  - Mapa coroplético do salário médio de Cientistas de Dados por país
- Mensagens de validação quando algum filtro fica vazio

## Dados Usados no Projeto
- Se encontram na pasta dados

## Pré-requisitos
- Python 3.9+ (recomendado 3.10 ou 3.11)

## Instalação (Windows, PowerShell)
1. Crie e ative um ambiente virtual (opcional, mas recomendado):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Instale as dependências:
   ```powershell
   pip install -r requirements.txt
   ```

## Como executar
No diretório do projeto, rode:
```powershell
streamlit run "app.py"
```
Após iniciar, o Streamlit abrirá automaticamente no navegador. Caso não abra, acesse manualmente a URL mostrada no terminal (ex.: http://localhost:8501).

## Estrutura principal
- `app.py`: aplicação Streamlit com filtros, KPIs e gráficos
- `requirements.txt`: dependências do projeto
- `README.md`: este arquivo

## Observações
- Caso limpe todas as opções de algum filtro, o app exibirá uma mensagem orientando a selecionar valores válidos e interromperá a execução até que o filtro seja ajustado.

## Créditos
- Exercício baseado na "Aula 4 - Construa um Dashboard interativo" da Imersão Dados com Python (ALURA)
