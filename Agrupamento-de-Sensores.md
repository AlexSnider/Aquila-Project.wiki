# 003: Decisão de Atualizar a API Base com Agrupamento de Sensores

## Status: Aceito

## Contexto:
Nosso projeto envolve o desenvolvimento de uma API para registro de Sensores Geográficos, com foco na confiabilidade e integridade dos dados. Em discussões anteriores, identificou-se a necessidade de reestruturar o modelo de dados para introduzir o conceito de agrupamento de sensores, com o objetivo de melhorar a organização e facilitar o gerenciamento dos registros.

* **Agrupamento de Sensores:** O agrupamento de sensores organiza os sensores em grupos, onde cada sensor pertence a um único grupo. Cada grupo pode conter inúmeros sensores, e diversos grupos podem ser criados. Isso permite uma gestão estruturada e escalável dos dados.

A decisão de adotar o agrupamento de sensores visa melhorar o controle dos registros e otimizar as consultas com segmentação. Isso também representa um desafio técnico positivo para a equipe de desenvolvimento.

## Decisão:
Após uma avaliação detalhada, a decisão de adotar o agrupamento de sensores foi aceita pela equipe de desenvolvimento.

### Racional:
<u>Viabilidade</u>
* **Implementação:**
A implementação do agrupamento de sensores envolve a criação de uma estrutura no banco de dados para associar sensores a grupos, garantindo que cada sensor pertença a um único grupo. Será necessário atualizar a API para incluir operações de criação, leitura, atualização e remoção de grupos, além de permitir a associação de sensores a esses grupos. A equipe de desenvolvimento realizará essas alterações de forma incremental, priorizando a integridade dos dados e a compatibilidade com as funcionalidades existentes.
* **Tempo viável:**
O tempo para a implementação dependerá da disponibilidade e capacidade da equipe de desenvolvimento, sem um prazo definido. O progresso será monitorado conforme as sprints do time.
* **Segurança:**
A segurança será tratada com base nas práticas já adotadas no projeto, incluindo middlewares de validação de dados de schema. Esses middlewares garantirão que as entradas de dados estejam de acordo com o formato e restrições do banco de dados antes de serem processadas pela API. As alterações não introduzirão novas vulnerabilidades, pois se alinham com os controles de segurança existentes.
## Consequências:
**Impactos positivos:**
A organização e escalabilidade dos dados serão significativamente melhoradas, permitindo uma gestão mais eficiente dos sensores. A otimização das consultas ocorrerá devido à possibilidade de segmentar dados por grupo, reduzindo a complexidade das buscas e melhorando a performance. Além disso, a decisão trará um desafio técnico positivo para a equipe, promovendo o aprimoramento das habilidades de desenvolvimento e arquitetura.

**Potenciais deixas:**
A introdução de grupos pode aumentar a complexidade no gerenciamento dos dados, exigindo mais atenção ao relacionamento entre sensores e grupos. Também há uma dependência de uma estrutura bem definida de agrupamento para garantir que os dados sejam corretamente alocados e utilizados.

**Ajustes:**
O agrupamento exigirá uma reestruturação completa da API para atender ao novo padrão, o que pode implicar em ajustes significativos nas rotas, validações e lógica de negócios. Além disso, será necessário revisar e possivelmente reformular o modelo de dados no banco, visando suportar o agrupamento de forma eficiente.

**Melhorias futuras:**  
Poderá ser avaliada a adição de filtros mais avançados e a personalização na organização e consulta dos grupos de sensores. Existe a possibilidade de implementar agrupamentos dinâmicos ou hierárquicos, caso se identifique a necessidade de maior flexibilidade no gerenciamento. Além disso, o rastreamento e controle de mudanças nos grupos podem ser aprimorados futuramente, conforme a evolução do uso da aplicação.