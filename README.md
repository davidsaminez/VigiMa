# VigiMA – Vigilância no Maranhão

Painel de vigilância epidemiológica colaborativa, desenvolvido como trabalho de Biotecnologia Preta. Qualquer pessoa notifica sintomas e o mapa do Maranhão mostra, quase em tempo real, onde os casos se concentram.

**Autores:** David Saminez Ferreira, Isabelle Christine Alves da Silva, Nicolly Carvalho Cutrim e Ryckson Leonardo Barris Garcez· **Disciplina:** Fundamentos de Química Orgânica e Biotecnologia · **Data:** 01/12/2026

## O que o projeto faz

- **Painel:** mapa de calor dos 217 municípios (e das 5 mesorregiões), números-chave, tendência, ranking e ocorrências recentes. Filtros por doença e por período (7, 14 ou 30 dias).
- **Notificar:** formulário de cerca de 1 minuto. Pede nome, data de nascimento e se a pessoa procurou atendimento médico (posto de saúde, UPA ou hospital), além dos sintomas, e exige autorização de uso dos dados. Mostra uma triagem educativa com a afinidade a cada doença e pede a gravidade (leve, moderada ou grave).
- **Guia:** sintomas e cuidados de gripe, COVID-19, dengue, zika e chikungunya.
- **Tema claro ou escuro:** botão no topo da página alterna entre Automático (segue o aparelho), Claro e Escuro. A escolha fica salva.
- **Relatório (restrito):** com login da equipe, carrega todas as notificações com nome, data de nascimento, idade, sintomas, atendimento e demais respostas. Tem resumos, filtros, busca, planilha CSV e impressão/PDF.
- **Análise:** prevalência de sintomas por grupo clínico e perfil por doença, calculados com as fichas enviadas pela aba Notificar (sem nome nem data de nascimento).

## Como o risco é calculado

Cada caso vale 1 ponto (leve), 2 (moderado) ou 3 (grave), com mais peso para os dias recentes. A soma vira um de seis níveis, com limites em 3, 7, 12 e 20 pontos:

**Sem casos → Baixo → Moderado → Atenção → Alto → Alerta**

Quando um município chega ao nível Alerta, o painel mostra um aviso na tela. Ao tocar no município, é possível ver os bairros, as doenças e as últimas notificações.

O fluxo completo está em [`docs/fluxograma.md`](docs/fluxograma.md).

## Como executar

O app é uma página estática (`index.html`) que carrega `ma-municipios.json`. Por isso, ele precisa ser aberto por um servidor, e não com duplo clique no arquivo.

**GitHub Pages:** em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)`. O endereço será `https://davidsaminez.github.io/VigiMa/`.

**Localmente:**

```bash
python -m http.server 8000
# abra http://localhost:8000
```

## Sobre os dados

- O painel mostra **apenas as notificações feitas pelos usuários**. Não há casos fictícios.
- As notificações vão para uma base compartilhada no Firebase (Firestore, projeto `vigima-75194`, banco `default`), e todos os visitantes veem os mesmos dados. O painel se atualiza a cada 15 segundos. As regras de segurança estão em `firestore.rules`: qualquer pessoa pode ler e adicionar notificações, mas ninguém pode alterar nem apagar.
- A triagem é educativa e **não é diagnóstico**. Na dúvida, procure uma unidade de saúde.
- Só São Luís tem bairros reais, em posição aproximada. Nos demais municípios, os territórios são zonas ilustrativas (Centro, Norte, Sul, Leste e Oeste).

## Estrutura do repositório

```
├── index.html               # aplicativo (HTML, CSS e JavaScript em um arquivo)
├── ma-municipios.json       # contornos dos municípios do Maranhão
├── icones/                  # ícone do site (silhueta do Maranhão)
├── README.md
└── docs/
    ├── fluxograma.md        # fluxograma do projeto (Mermaid)
    ├── roteiro-apresentacao.md
    └── slides.md            # conteúdo dos 14 slides
```

Coloque na pasta `docs/` o arquivo dos slides (PDF ou PowerPoint), se for entregá-lo junto.

## Créditos

Malha de municípios e mesorregiões: IBGE.

## Privacidade (LGPD)

Nome e data de nascimento ficam na coleção `pessoais`, separada das notificações públicas. As regras em `firestore.rules` só deixam a conta da equipe ler ou apagar dados; qualquer outro login recebe "Acesso não autorizado". O e-mail da equipe não fica no repositório: troque `EMAIL_DA_EQUIPE` ao publicar as regras no console. Se o banco estiver fora do ar, o formulário não envia e nada fica salvo no navegador. A planilha baixada neutraliza fórmulas (células que começam com `=`, `+`, `-` ou `@`). O painel público mostra apenas dados anônimos. O login do relatório usa o Firebase Authentication (e-mail e senha); a chave da Web fica em `FB_API_KEY`, no `index.html`.
