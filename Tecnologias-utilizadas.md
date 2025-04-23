# 003: Decisão sobre Tecnologias implementadas no Projeto

## Status: Aceito

## Contexto:
Nosso projeto envolve o desenvolvimento de uma API para registro de Sensores Geográficos requerendo confiabilidade nos registros. Foram realizadas discussões sobre a implementação de tecnologias e linguagem de programação robusta o suficiente para permitir a sua idealização. Foram consideradas as seguintes opções:

#### Runtime
* **Node.js:** Runtime JavaScript assíncrono e orientado a eventos, executado fora do navegador, que permite construir aplicações escaláveis, especialmente serviços backend e APIs, com alta performance e baixo consumo de recursos.

#### Linguagem
* **TypeScript:** Superset do JavaScript que adiciona tipagem estática, compilando para JavaScript puro e facilitando a manutenção e a redução de erros em aplicações de médio e grande porte.

#### Framework
* **Express:** Framework web minimalista para Node.js que simplifica a criação de APIs e aplicações web, oferecendo uma estrutura leve e flexível para lidar com rotas, requisições HTTP, middlewares e integrações com outras bibliotecas.

#### Banco de Dados
* **MongoDB:** Banco de dados NoSQL orientado a documentos, que armazena dados em formato BSON e oferece flexibilidade na modelagem, alta escalabilidade e suporte nativo a consultas geoespaciais, sendo ideal para aplicações com dados de geolocalização.

#### Containerização
* **Docker:** Plataforma de containerização que permite empacotar aplicações e suas dependências em containers leves, portáteis e isolados, facilitando a consistência entre ambientes de desenvolvimento, teste e produção.

#### CI/CD
* **GitHub Actions:** Plataforma de hospedagem de código-fonte que utiliza o Git para controle de versão, permitindo colaboração, versionamento e integração contínua. GitHub Actions é uma ferramenta integrada para automação de fluxos de trabalho, como CI/CD, permitindo a criação de pipelines para testar, compilar e implantar código de maneira automatizada.

#### Observabilidade
* **OpenTelemetry e Jaeger Collector:** **OpenTelemetry** é conjunto de ferramentas e APIs padronizadas que permitem coletar, processar e exportar dados de rastreamento, métricas e logs de aplicações distribuídas, proporcionando uma forma eficiente de monitorar o desempenho e a saúde dos sistemas. **Jaeger** é uma ferramenta de rastreamento distribuído de código aberto, usada para monitorar e depurar aplicações, coletando e visualizando dados de rastreamento gerados pelo OpenTelemetry, ajudando a identificar gargalos de desempenho e otimizar a latência em sistemas complexos.

A decisão foi baseada na viabilidade da implementação, no tempo necessário e nos requisitos de segurança.

## Decisão:

### Racional:
<u>Viabilidade</u>


## Consequências:

