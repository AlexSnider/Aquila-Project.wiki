# 001: Decisão de Não Implementar Cadastro de Usuários

## Status: Rejeitado

## Contexto:
Nosso projeto envolve o desenvolvimento de uma API para registro de Sensores Geográficos requerendo confiabilidade nos registros. Houveram discussões sobre a implementação de um cadastro de usuários para que os sensores pudessem ser atrelados aos mesmo e gerenciados. Foram consideras as seguintes opções:
* **KeyCloak:** Ferramenta de código aberto para gerenciamento de identidade e acesso, oferecendo autenticação, autorização, SSO e MFA.
* **Desenvolvimento de API para gerenciamento de usuários:** API em Node.js e TypeScript para gerenciar usuários oferecendo endpoints para CRUD, usando Express e tipagem com TypeScript. A autenticação é feita com JWT, e o banco de dados pode ser MongoDB ou SQL.

Precisamos considerar a implementação, tempo viável e segurança.

## Decisão:
Após extensiva avaliação, o mentor do projeto optou pela rejeição da proposta de cadastro de usuários.

### **Racional:**

<u>Dificuldade e Viabilidade</u>
* **Implementação:** Keycloak é uma solução de gerenciamento de identidade e acesso, com recursos como SSO, MFA e suporte a protocolos como OAuth2 e SAML. Seu uso ainda encontra-se em experiência pelos desenvolvedores. Acerca do desenvolvimento de uma API própria para a função, foi considerada a falta de segurança (não medida) e domínio das tecnologias necessárias para o mesmo.
* **Tempo viável:** Com a experiência atual dos desenvolvedores, o mentor optou por manter o cadastro de usuários para um projeto futuro, pois estava prejudicando o tempo de desenvolvimento da API base (sensores geográficos).
* **Segurança:** Keycloak oferece uma enorme base de segurança já testada no mercado. Em relação ao desenvolvimento de uma API para o gerenciamento de usuários, inúmeras falhas poderiam surgir dado o nível de experiência dos desenvolvedores.

## Consequências:
**Impactos Positivos**: Dado a rejeição da proposta, o desenvolvimento da API de sensores recebeu total foco, tendo novas implementações, como SonarQube, Observabilidade, Atento a detalhes antes não vistos etc...

**Potenciais deixas**: Ao optar por não integrar um sistema de cadastro de usuários à API de sensores, alguns endpoints precisam receber um `user_id` alternativo (geradores randômicos de UUID) para o sucesso quanto ao registro de um sensor. Além disso, enpoints de busca (que são baseados em user_id), necessitam do parâmetro gerado de forma também alternativa.

**Ajustes**: Com a não implementação do cadastro de usuários, a API mantém-se em estado não totalmente otimizada e não pode performar 100% de sua capacidade.

**Melhorias futuras**: Com a capacitação dos desenvolvedores (via capacitação técnica), pode-se novamente avaliar a concepção do cadastro de usuários, garantindo assim, a plena operação da API de sensores geográficos. 
