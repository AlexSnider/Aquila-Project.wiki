# 003: Decisão sobre Tecnologias implementadas no Projeto

## Status: Aceito

## Contexto:
Nosso projeto envolve o desenvolvimento de uma API para registro de Sensores Geográficos requerendo confiabilidade nos registros. Foram realizadas discussões sobre a implementação de tecnologias e linguagem de programação robusta o suficiente para permitir a sua idealização. Foram consideradas as seguintes opções:

* **Node.js:** Runtime JavaScript assíncrono e orientado a eventos, executado fora do navegador, que permite construir aplicações escaláveis, especialmente serviços backend e APIs, com alta performance e baixo consumo de recursos.

* **TypeScript:** Superset do JavaScript que adiciona tipagem estática, compilando para JavaScript puro e facilitando a manutenção e a redução de erros em aplicações de médio e grande porte.

* **Express:** Framework web minimalista para Node.js que simplifica a criação de APIs e aplicações web, oferecendo uma estrutura leve e flexível para lidar com rotas, requisições HTTP, middlewares e integrações com outras bibliotecas.

* **MongoDB:** Banco de dados NoSQL orientado a documentos, que armazena dados em formato BSON e oferece flexibilidade na modelagem, alta escalabilidade e suporte nativo a consultas geoespaciais, sendo ideal para aplicações com dados de geolocalização.

* **Docker:** Plataforma de containerização que permite empacotar aplicações e suas dependências em containers leves, portáteis e isolados, facilitando a consistência entre ambientes de desenvolvimento, teste e produção.

* **GitHub Actions:** Plataforma de hospedagem de código-fonte que utiliza o Git para controle de versão, permitindo colaboração, versionamento e integração contínua. GitHub Actions é uma ferramenta integrada para automação de fluxos de trabalho, como CI/CD, permitindo a criação de pipelines para testar, compilar e implantar código de maneira automatizada.

* **OpenTelemetry e Jaeger Collector:** **OpenTelemetry** é conjunto de ferramentas e APIs padronizadas que permitem coletar, processar e exportar dados de rastreamento, métricas e logs de aplicações distribuídas, proporcionando uma forma eficiente de monitorar o desempenho e a saúde dos sistemas. **Jaeger** é uma ferramenta de rastreamento distribuído de código aberto, usada para monitorar e depurar aplicações, coletando e visualizando dados de rastreamento gerados pelo OpenTelemetry, ajudando a identificar gargalos de desempenho e otimizar a latência em sistemas complexos.

Após análise das opções, foi definida a adoção desse conjunto de tecnologias por atenderem aos requisitos técnicos do projeto, especialmente em relação à escalabilidade, confiabilidade e suporte a geodados.


## Decisão:

Após extensiva avaliação, a desenvolvimento da API obteve o status de aceito pelo desenvolvedores com as tecnologias propostas.
### Racional:
<u>Viabilidade</u>
* **Implementação:** A stack escolhida é consolidada, bem documentada e conta com amplo suporte da comunidade. TypeScript e Express oferecem estrutura, clareza e modularidade, o que facilita o desenvolvimento e manutenção da API.

* **Tempo viável:** A decisão levou em conta o ganho de experiência prática da equipe com as tecnologias envolvidas, o que contribuiu diretamente para aumentar a produtividade e acelerar a curva de desenvolvimento sem comprometer a entrega.

* **Segurança:** O uso de TypeScript adiciona uma camada importante de segurança ao permitir a detecção precoce de erros, garantindo maior robustez no tratamento de dados e menor propensão a falhas em tempo de execução.

## Consequências:
* **Impactos positivos:** A utilização do TypeScript contribui para um desenvolvimento mais seguro e manutenível, enquanto o Express proporciona agilidade na construção da API. O MongoDB oferece flexibilidade na modelagem de dados e eficiência em consultas geoespaciais. A padronização dos ambientes com Docker garante consistência entre desenvolvimento e produção. Além disso, a instrumentação com OpenTelemetry e Jaeger fortalece a observabilidade da aplicação.

* **Potenciais deixas:** A curva de aprendizado inicial do TypeScript e das ferramentas de monitoramento pode demandar tempo de adaptação. O uso do MongoDB exige atenção à modelagem e definição adequada de índices para evitar impactos negativos na performance em ambientes com grandes volumes de dados.

* **Ajustes:** Será importante manter uma boa organização e atualização dos tipos e interfaces no TypeScript para garantir a consistência do código. O pipeline de CI/CD com GitHub Actions deverá ser continuamente ajustado conforme novas demandas de automação forem surgindo.

* **Melhorias futuras:** Avaliar a implementação de mecanismos de cache para melhorar o desempenho em consultas recorrentes, integrar logs estruturados com suporte à correlação de trace IDs utilizando OpenTelemetry para aprimorar a rastreabilidade das requisições, e reavaliar a arquitetura visando maior escalabilidade e separação de responsabilidades. A instrumentação com OpenTelemetry pode ser expandida para capturar métricas adicionais e garantir monitoramento detalhado à medida que a aplicação cresce.