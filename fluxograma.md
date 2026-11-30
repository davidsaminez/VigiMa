# Fluxograma do projeto

O GitHub desenha os diagramas abaixo automaticamente (Mermaid).

## Parte 1 – Da abertura à base de dados

```mermaid
flowchart TD
  A["Pessoa abre o VigiMA"] --> B["Carrega o mapa<br/>217 municípios (IBGE)"]
  B --> C["Junta os dados<br/>demo + aparelho + turma"]
  C --> D{"Escolhe uma aba"}
  D --> P["Painel"]
  D --> N["Notificar"]
  D --> G["Guia"]
  D --> AN["Análise"]
  N --> N1["Preenche o formulário<br/>município, bairro, faixa etária, sintomas"]
  N1 --> N2["Vê a triagem na hora<br/>afinidade com cada doença"]
  N2 --> N3["Define a gravidade<br/>leve, moderada ou grave"]
  N3 --> N4{"Tem sintoma e gravidade?"}
  N4 -- não --> N1
  N4 -- sim --> N5{"Base da turma disponível?"}
  N5 -- sim --> S1[("Base da turma")]
  N5 -- não --> S2[("Este aparelho")]
  S1 --> R["Painel recalcula na hora"]
  S2 --> R
  R --> P
```

## Parte 2 – Do dado ao alerta

```mermaid
flowchart TD
  A["Notificações do período<br/>filtro: doença e 7, 14 ou 30 dias"] --> B["Calcula o risco<br/>gravidade 1, 2 ou 3 + peso recente"]
  B --> C["Define o nível<br/>limites em 3, 7, 12 e 20"]
  C --> D["Pinta o mapa de calor<br/>azul (baixo) a vermelho (alerta)"]
  D --> E["Atualiza cartões, tendência,<br/>ranking e ocorrências"]
  E --> F{"Chegou ao nível Alerta?"}
  F -- sim --> G["Aviso na tela"]
  F -- não --> H["Segue vigiando"]
  G --> I["Toque no município<br/>bairros, doenças, casos"]
  H --> I
  I --> J["Orienta a ação<br/>mosquito, vacina, atendimento"]
  J --> K["Análise e exportação<br/>CSV para o eda_turma.py"]
```
