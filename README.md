# Arquitetura Medalhão — Plataforma de Dados e IA Preditiva

Este repositório contém o arquivo `Arquitetura_Medalhão.json`, exportado do **Microsoft Fabric**, representando o desenho completo (canvas de arquitetura) da plataforma de dados e machine learning para manutenção preditiva, estruturada segundo o padrão **Medallion Lakehouse (Bronze → Silver → Gold)**.

O arquivo descreve, de forma declarativa, todos os componentes (tarefas/nós) do pipeline e as relações de dependência entre eles (arestas), permitindo reconstruir o diagrama de arquitetura em qualquer ferramenta compatível com o formato de exportação do Fabric.

---

## Sumário

- [Visão geral](#visão-geral)
- [Diagrama da arquitetura](#diagrama-da-arquitetura)
- [Estrutura do arquivo JSON](#estrutura-do-arquivo-json)
- [Detalhamento dos componentes](#detalhamento-dos-componentes)
- [Fluxo de dados ponta a ponta](#fluxo-de-dados-ponta-a-ponta)
- [Como reimportar no Fabric](#como-reimportar-no-fabric)
- [Como versionar este arquivo no Git](#como-versionar-este-arquivo-no-git)

---

## Visão geral

A arquitetura implementa um ciclo completo de dados industriais, cobrindo quatro grandes blocos funcionais:

1. **Ingestão** — captura de dados de alto volume (ex.: sensores IoT) para a plataforma.
2. **Camadas Medalhão (Bronze / Silver / Gold)** — padronização progressiva da qualidade dos dados.
3. **Machine Learning** — treinamento e aplicação de modelos preditivos, com armazenamento dedicado dos resultados.
4. **Consumo** — visualização, agente de IA e monitoramento contínuo dos indicadores.

O arquivo também contém dois nós de apoio administrativo (`Backup` e `Documentação`), que não participam do fluxo de dados, mas ficam registrados no canvas como itens de controle do projeto.

---

## Diagrama da arquitetura

```mermaid
flowchart TD
    A["Ingestão de dados em alto volume<br/>(get data)"] --> B["Armazenamento Import<br/>(store data)"]
    B --> C["Orquestrador<br/>(prepare data)"]

    C --> D["Dados Bronze<br/>(store data)"]
    D --> E["Processo Inicial<br/>(prepare data)"]
    E --> F["Dados Silver<br/>(store data)"]
    F --> G["Transformação Adicional<br/>(prepare data)"]
    G --> H["Dados Ouro<br/>(store data)"]

    C --> F
    C --> H
    D --> F
    F --> H

    H --> I["Visualização de Dados<br/>(visualize)"]
    H --> J["Analisar e Treinar<br/>(analyze and train data)"]
    H --> N["Agente de Dados<br/>(develop)"]

    L["Armazenamento ML<br/>(store data)"] --> J
    J --> K["Aplicar o Melhor Modelo<br/>(analyze and train data)"]
    K --> L
    L --> M["Visualizar Insights<br/>(visualize)"]
    L --> N

    I --> O["Acompanhar_Dash<br/>(track data)"]
    M --> P["Acompanhar_ML<br/>(track data)"]

    Q["Backup (general)"]
    R["Documentação (general)"]
```

> Os nós **Backup** e **Documentação** não possuem arestas no arquivo original — são marcadores administrativos isolados no canvas, sem impacto no fluxo de execução.

---

## Estrutura do arquivo JSON

O arquivo segue o schema de exportação de arquitetura do Fabric, com três chaves principais:

```json
{
  "name": "Arquitetura_Medalhão",
  "description": "...",
  "tasks": [ ... ],
  "edges": [ ... ]
}
```

### `tasks` (nós)

Cada tarefa representa um componente do pipeline, com os campos:

| Campo | Descrição |
|---|---|
| `id` | Identificador único (UUID) do nó |
| `type` | Categoria funcional do componente (ver tabela abaixo) |
| `name` | Nome de exibição do nó |
| `description` | Descrição textual do propósito do componente |

### `edges` (arestas)

Cada aresta define uma dependência direcionada `source → target`, ou seja, indica que a saída do nó de origem alimenta o nó de destino.

### Tipos de tarefa (`type`) utilizados

| Tipo | Significado no pipeline |
|---|---|
| `get data` | Ingestão de dados de fontes externas |
| `store data` | Camada de armazenamento (bronze, silver, gold, import, ML) |
| `prepare data` | Processamento, limpeza, transformação e orquestração |
| `analyze and train data` | Treinamento e aplicação de modelos de ML |
| `visualize` | Geração de relatórios e dashboards |
| `track data` | Monitoramento contínuo / quase em tempo real |
| `develop` | Componentes de desenvolvimento, como agentes de IA |
| `general` | Itens administrativos sem papel no fluxo de dados |

---

## Detalhamento dos componentes

### 1. Ingestão
- **Ingestão de dados em alto volume** (`get data`) — Ingere dados brutos de alto volume, de múltiplas fontes, para a camada de armazenamento bruto.
- **Armazenamento Import** (`store data`) — Organiza e armazena os dados recém-ingeridos em formato recuperável, servindo de buffer antes da orquestração.

### 2. Orquestração e camadas Medalhão
- **Orquestrador** (`prepare data`) — Processa, limpa e transforma os dados brutos, distribuindo-os para as camadas Bronze, Silver e Gold (é o nó com maior número de conexões de saída, evidenciando seu papel central de coordenação).
- **Dados Bronze** (`store data`) — Armazena os dados brutos, no formato original, sem tratamento.
- **Processo Inicial** (`prepare data`) — Primeira etapa de limpeza e padronização, entre Bronze e Silver.
- **Dados Silver** (`store data`) — Armazena dados já validados e organizados.
- **Transformação Adicional** (`prepare data`) — Transformação final, aplicando regras de negócio e enriquecimento, preparando os dados para a camada Gold.
- **Dados Ouro** (`store data`) — Camada final, com dados confiáveis, refinados e prontos para consumo analítico e por modelos de ML.

### 3. Machine Learning
- **Analisar e Treinar** (`analyze and train data`) — Exploração dos dados Gold, formulação de hipóteses e treinamento de modelos.
- **Aplicar o Melhor Modelo** (`analyze and train data`) — Seleciona e aplica o modelo com melhor desempenho para gerar previsões/decisões.
- **Armazenamento ML** (`store data`) — Armazena os resultados/artefatos gerados pelos modelos, retroalimentando o próprio ciclo de treinamento (aresta `Armazenamento ML → Analisar e Treinar`).

### 4. Consumo e monitoramento
- **Visualização de Dados** (`visualize`) — Relatório construído a partir dos dados Gold, para apoio à tomada de decisão.
- **Visualizar Insights** (`visualize`) — Visualizações avançadas geradas a partir dos resultados de ML.
- **Agente de Dados** (`develop`) — Componente de IA conversacional/agente, alimentado tanto pelos dados Gold quanto pelo Armazenamento ML.
- **Acompanhar_Dash** (`track data`) — Monitoramento quase em tempo real dos relatórios de dados.
- **Acompanhar_ML** (`track data`) — Monitoramento quase em tempo real dos insights gerados por ML.

### 5. Itens administrativos
- **Backup** (`general`) — Reserva para itens de backup e/ou exclusão (DEL).
- **Documentação** (`general`) — Nó de apoio para registro documental do projeto.

---

## Fluxo de dados ponta a ponta

```
Fontes externas
      │
      ▼
Ingestão (get data)
      │
      ▼
Armazenamento Import
      │
      ▼
Orquestrador ──────────────┬───────────────┐
      │                    │               │
      ▼                    ▼               ▼
  Dados Bronze  ──────▶ Dados Silver ──▶ Dados Ouro
      │  (via Processo       │ (via Transf.    │
      │   Inicial)           │  Adicional)     │
      └──────────────────────┴─────────────────┤
                                                 ├──▶ Visualização de Dados ──▶ Acompanhar_Dash
                                                 ├──▶ Agente de Dados ◀── Armazenamento ML
                                                 └──▶ Analisar e Treinar ◀── Armazenamento ML
                                                              │
                                                              ▼
                                                     Aplicar o Melhor Modelo
                                                              │
                                                              ▼
                                                     Armazenamento ML
                                                              │
                                                              ▼
                                                    Visualizar Insights ──▶ Acompanhar_ML
```

Resumo do raciocínio:
1. Dados de alto volume são ingeridos e passam por um armazenamento intermediário de importação.
2. O **Orquestrador** distribui e sincroniza os dados entre as três camadas do Lakehouse (Bronze, Silver, Gold), reforçando a governança em cada etapa.
3. A camada **Gold** é o ponto de consumo: alimenta relatórios de BI, o agente de IA e o pipeline de ML.
4. O ciclo de ML é iterativo — o **Armazenamento ML** realimenta a etapa de análise/treinamento, permitindo re-treinos contínuos com base em resultados anteriores.
5. Os dois pontos de saída para o usuário final (relatórios e insights de ML) possuem trilhas de **monitoramento dedicadas** (`Acompanhar_Dash` e `Acompanhar_ML`).

---

## Como reimportar no Fabric

1. Acesse o workspace do Microsoft Fabric.
2. Abra a ferramenta de desenho de arquitetura/canvas correspondente.
3. Utilize a opção de importação de arquitetura e selecione `Arquitetura_Medalhão.json`.
4. O Fabric reconstruirá automaticamente os nós (`tasks`) e as dependências (`edges`) no canvas.

---

## Como versionar este arquivo no Git

Estes são os comandos que você deve executar localmente, no terminal do seu computador (dentro da pasta do repositório):

```bash
# 1. Clonar o repositório (se ainda não tiver feito)
git clone https://github.com/<seu-usuario>/<seu-repositorio>.git
cd <seu-repositorio>

# 2. Copiar os arquivos para a pasta do repositório
#    (Arquitetura_Medalhão.json e README.md)

# 3. Adicionar os arquivos ao stage
git add Arquitetura_Medalhão.json README.md

# 4. Criar o commit
git commit -m "docs: adiciona arquitetura medalhão exportada do Fabric e README explicativo"

# 5. Enviar para o GitHub
git push origin main
```

> Ajuste `main` para o nome da branch do seu repositório, caso seja diferente (ex.: `master` ou uma branch de feature).

---

## Contexto do projeto

Este desenho de arquitetura corresponde à plataforma de dados de confiabilidade de ativos, que integra sensores IoT (Dynamox) a modelos de IA preditiva (Isolation Forest, Random Forest e Regressão Linear para RUL), com consumo via Power BI (DirectLake) e um agente de IA (Copilot Studio), estruturada sobre um Lakehouse Medalhão no Microsoft Fabric.
