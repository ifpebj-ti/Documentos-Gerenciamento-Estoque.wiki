# Documento de Requisitos - Sistema de Gerenciamento de Estoque

## 1. Introdução
Este projeto tem como objetivo o desenvolvimento de um **Sistema de Gerenciamento de Solicitações de Estoque**. O sistema será responsável por automatizar o processo de acompanhamento de estoque, atualmente feito de maneira manual por muitas empresas

O desenvolvimento deste sistema visa eliminar a necessidade de trabalho manual, proporcionando uma interface única para acompanhamento do estoque. Com a nova solução, qualquer empresa poderá gerenciar seu estoque de forma mais eficiente, facilitando o monitoramento de todas as etapas do processo.

Este projeto é parte do curso de **Engenharia de Software** do IFPE e será utilizado como estudo de caso nas disciplinas de **Segurança e Auditoria de Sistemas**, **Tópicos Avançados em Redes de Computadores** e **Tópicos Avançados em Programação II**.

## 2. Tecnologias Utilizadas

### 2.1. Linguagens de Programação
- **Back-end**: Java
- **Front-end**: JavaScript

### 2.2. Frameworks e Bibliotecas
- **Back-end**: Spring Boot
- **Front-end**: Next.js

### 2.3. Banco de Dados
- **MySQL** para armazenamento e gerenciamento de dados

### 2.4. Ferramentas de Versionamento de Código
- **Git** para controle de versão
- **GitHub** para hospedagem de repositórios e colaboração

### 2.5. Ferramentas de DevOps
- **Docker** para containerização e gerenciamento de ambientes
- **Oracle** para serviços de DevOps e automação

## 3. Plano de Testes

### 3.1. Objetivo dos Testes
O objetivo dos testes é garantir que o **Sistema de Gerenciamento de Solicitações de Pedidos** da **Madelar** funcione corretamente, sem erros, e atenda aos requisitos funcionais e não funcionais especificados. Serão realizados testes contínuos ao longo do desenvolvimento para detectar e corrigir problemas o mais cedo possível.

### 3.2. Tipos de Testes
- **Testes de Unidade**: Verificar o funcionamento correto de componentes isolados, como funções e classes no back-end e front-end.
- **Testes de Integração**: Garantir que os módulos do sistema funcionem corretamente em conjunto.
- **Testes de Sistema**: Avaliar o comportamento do sistema como um todo, com foco na experiência do usuário e nas funcionalidades principais.
- **Testes de Aceitação**: Validar que o sistema atende aos critérios de aceitação definidos pelo cliente.
- **Testes de Performance**: Avaliar a capacidade do sistema de lidar com carga, garantindo que o desempenho atenda às expectativas.
- **Testes de Segurança**: Testar a robustez do sistema contra vulnerabilidades de segurança e garantir o controle de acesso.
- **Análise de Qualidade do Código**: Utilizar o **SonarQube** para realizar uma análise estática do código, verificando a presença de bugs, vulnerabilidades e problemas de manutenibilidade.

### 3.3. Ferramentas de Testes
- **JUnit**: Para testes de unidade e integração no back-end (Java com Spring Boot).
- **Jest**: Para testes de unidade e interface no front-end (Next.js).
- **Postman**: Para testes de API, garantindo que as requisições e respostas funcionem corretamente no sistema.
- **JMeter**: Para testes de performance e carga, simulando múltiplos usuários e solicitações simultâneas.
- **SonarQube**: Para análise contínua da qualidade do código, detectando bugs, vulnerabilidades e áreas que podem ser melhoradas.

### 3.4. Cenários de Testes
- **Teste de criação de um novo produto**: Verificar se é possível criar produtos corretamente e se todas as informações são armazenadas adequadamente no banco de dados.
- **Teste de anexação de imagens**: Garantir que diferentes arquivos de imagens possam ser anexados sem falhas.
- **Teste de permissões de usuários**: Verificar se o controle de acesso está funcionando corretamente, garantindo que apenas usuários autorizados possam realizar determinadas ações.
- **Teste de atualização e exclusão de produtos**: Validar a capacidade do sistema de editar e excluir produtos, com controle de permissões adequado.
- **Teste de resposta do sistema sob carga**: Simular múltiplos usuários utilizando o sistema simultaneamente para verificar o desempenho.
- **Análise de código**: Utilizar o **SonarQube** para garantir a qualidade do código e identificar possíveis melhorias.

### 3.5. Critérios de Aceitação
- O sistema deve processar, no mínimo, 100 solicitações de produtos por hora, sem apresentar falhas.
- Arquivos de até 10 MB devem ser anexados e armazenados corretamente.
- O controle de acesso deve garantir que usuários sem permissão não consigam visualizar ou modificar produtos.
- O sistema deve manter uma latência inferior a 2 segundos por solicitação durante o uso normal.
- O **SonarQube** deve identificar zero bugs críticos.

### 3.6. Ambiente de Testes
- **Banco de Dados**: MySQL
- **Containerização**: Docker
- **Ferramentas**: O ambiente de testes será configurado com MySQL para banco de dados, utilizando Docker para simular o ambiente de produção.

### 3.7. Responsabilidades
- **Desenvolvedores (Back-end e Front-end)**: Responsáveis pelos testes de unidade e integração, e pela análise contínua de qualidade do código com **SonarQube**.
- **Equipe de QA**: Responsável pelos testes de sistema e aceitação.
- **DevOps**: Responsável pelos testes de performance e segurança.

### 3.8. Plano de Execução dos Testes
- Os **testes de unidade** e **integração** serão executados automaticamente a cada commit no repositório, utilizando **JUnit** para o back-end e **Jest** para o front-end.
- **Testes de sistema** e **aceitação** serão realizados ao final de cada sprint, garantindo que o sistema esteja estável antes de passar para a próxima fase do desenvolvimento.
- **Testes de performance e segurança** serão executados em fases específicas do projeto, utilizando **JMeter** para simular a carga e testar a robustez do sistema.
- A análise de **qualidade do código** com **SonarQube** será contínua durante o desenvolvimento.

### 3.9. Relatórios de Testes
- Todos os bugs encontrados serão documentados no **GitHub**, e os resultados dos testes serão compartilhados em relatórios gerados após cada ciclo de testes. Relatórios da análise do **SonarQube** serão revisados e discutidos durante as reuniões quinzenais.

## 4. Requisitos

Todos os Requisitos listados neste documento foram atrelados a um ID possibilitando ser referenciado e imediatamente identificado em todo o contexto. Deste modo, estes podem ser representados com RF XX, ou RNF XX, quando se referir a um Requisito não funcional. Sendo que, o XX representa um número sequência para representar os requisitos. Assim como para cada requisito foi relatado uma descrição e um nível de prioridade, que pode ser “essencial” (requisito extremamente necessário para o bom funcionamento do sistema), “importante” (requisito relevante estar presente no sistema) ou “desejável” (requisito não urgente, que pode ser implementado em releases futuros do sistema).

### 4.1. Requisitos Funcionais

Entende-se como **requisitos funcionais**, as funcionalidades esperadas que o produto final entregue de valor ao cliente, de maneira em que venha satisfazer suas expectativas e que faça jus aos requisitos de qualidade requisitados.

#### 4.1.1 Apresentação dos Requisitos Funcionais

| **ID** | **Descrição**                                                                                             | **História de Usuário**                                                                                                                                                                      |**Critério de Aceitação**                                                                                              |**Prioridade** |
|------------|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|---------------|
| RF 001    | Realizar login.                                                                                         | Como um usuário, quero realizar login sempre que entrar no sistema para ter uma melhor segurança, pois nem todo mundo pode acessar.  | Todo usuário deve realizar login com email e senha para acessar o sistema. | Essencial        |
| RF 002    | Realizar logout.                                                                                       | Como um usuário, quero realizar logout para encerrar minha sessão com segurança após o uso do sistema. | O sistema deve encerrar a sessão do usuário com uma mensagem de confirmação após o logout. | Essencial |
| RF 003    | Recuperar senha.                                                                                        | Como um usuário, quero poder recuperar minha senha caso eu a esqueça para ter acesso ao sistema novamente. | O sistema deve permitir que o usuário solicite um email com link de recuperação de senha. | Essencial |
| RF 004    | Buscar pedidos no estoque.                                                                               | Como um usuário, quero buscar pedidos no estoque para verificar se há itens disponíveis antes de confirmar vendas. | O sistema deve retornar resultados com base na busca por código, nome ou categoria do pedido. | Importante |
| RF 005    | Cadastrar novo usuário.                                                                                 | Como um administrador, quero cadastrar novos usuários para garantir que somente pessoas autorizadas acessem o sistema. | O sistema deve validar e salvar dados como nome, email e função para o novo usuário. | Essencial |
| RF 006    | Atualizar senha do usuário.                                                                             | Como um usuário, quero poder atualizar minha senha regularmente para manter minha conta segura. | O sistema deve permitir atualização de senha mediante confirmação da senha antiga. | Importante |
| RF 007    | Deletar usuário.                                                                                        | Como um administrador, quero poder deletar usuários para revogar acesso de pessoas que não utilizam mais o sistema. | O sistema deve excluir usuários e exibir uma confirmação da exclusão. | Importante |
| RF 008    | Cadastrar quantidade crítica de produto.                                                                | Como um administrador, quero cadastrar a quantidade crítica para cada produto, para facilitar o controle de estoque. | O sistema deve permitir cadastrar uma quantidade mínima e notificar quando o estoque atingir esse nível. | Importante |
| RF 009    | Cadastrar produtos no estoque.                                                                          | Como um administrador, quero cadastrar produtos no estoque para garantir que todos os itens estejam disponíveis no sistema. | O sistema deve salvar os dados dos produtos como nome, categoria, preço e quantidade. | Essencial |
| RF 010    | Editar produtos do estoque.                                                                             | Como um administrador, quero editar as informações de produtos para atualizar detalhes como preço e quantidade. | O sistema deve permitir editar dados do produto com um feedback de confirmação de sucesso. | Importante |
| RF 011    | Filtrar produtos do estoque por categoria.                                                              | Como um usuário, quero filtrar produtos por categoria para localizar itens mais facilmente. | O sistema deve exibir uma lista filtrada dos produtos conforme a categoria selecionada. | Desejável |
| RF 012    | Excluir produtos do estoque.                                                                            | Como um administrador, quero poder excluir produtos do estoque para manter os registros atualizados e remover itens descontinuados. | O sistema deve permitir exclusão de produtos e confirmar a ação antes de finalizá-la. | Importante |
| RF 013    | Buscar usuários.                                                                                        | Como um administrador, quero buscar usuários cadastrados para verificar e atualizar informações, se necessário. | O sistema deve permitir buscar usuários por nome ou email e exibir os detalhes básicos. | Desejável |
| RF 014    | Visualizar detalhes dos produtos.                                                                       | Como um usuário, quero visualizar os detalhes de um produto para decidir sobre sua compra ou uso. | O sistema deve exibir informações como nome, categoria, quantidade e preço do produto. | Desejável |
| RF 015    | Editar dados do usuário.                                                                                | Como um usuário, quero poder editar meus dados, como email ou telefone, para manter meu perfil atualizado. | O sistema deve permitir que o usuário edite seus dados com confirmação de alteração. | Importante |

#### 4.2.1 Descrição requisitos funcionais

| RF 001 - Realizar login. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir que o usuário faça login com suas credenciais para acessar suas funcionalidades. |
| **Métricas**:                                                               |
| Tempo de resposta inferior a 2 segundos em 95% dos logins bem-sucedidos. |

| RF 002 - Realizar logout. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir que o usuário faça logout, encerrando sua sessão com segurança. |
| **Métricas**:                                                               |
| Logout concluído em até 1 segundo após a solicitação. |

| RF 003 - Recuperar senha. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir que o usuário recupere sua senha por meio de um processo seguro de verificação. |
| **Métricas**:                                                               |
| 100% das solicitações de recuperação enviadas ao e-mail registrado. |

| RF 004 - Gerar relatórios. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve gerar relatórios em PDF ou xlsx com informações detalhadas sobre dados de estoque solicitados pelo usuário. |
| **Métricas**:                                                               |
| Relatórios gerados em até 10 segundos, com precisão mínima de 99%. |

| RF 005 - Cadastrar novo usuário. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir o cadastro de novos usuários com informações como nome, senha, e-mail, função e empresa. |
| **Métricas**:                                                               |
| Cadastro concluído em até 5 segundos; 100% de conformidade com os campos obrigatórios. |

| RF 006 - Atualizar senha do usuário. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir que a senha dos usuário seja atualizada, refletindo as mudanças no sistema. |
| **Métricas**:                                                               |
| Atualização realizada em até 3 segundos; 100% de precisão nos dados atualizados. |

| RF 007 - Deletar usuário. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir que usuários sejam excluídos, com a remoção do seu acesso ao sistema. |
| **Métricas**:                                                               |
| Exclusão concluída em até 2 segundos. |

| RF 008 - Registrar log das atividades dos usuários. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve registrar logs das atividades realizadas pelos usuários para fins de auditoria e segurança. |
| **Métricas**:                                                               |
| 100% das atividades críticas registradas com data, hora e ID do usuário. |

| RF 009 - Cadastrar produtos atrelados a uma empresa. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir o cadastro de novos produtos no estoque, incluindo nome, código, categoria, quantidade atual, quantidade crítica e empresa. |
| **Métricas**:                                                               |
| Cadastro realizado em até 5 segundos; 100% dos produtos registrados com informações completas. |

| RF 010 - Editar produtos atrelados a uma empresa. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir a edição dos dados dos produtos cadastrados, atualizando informações conforme necessário. |
| **Métricas**:                                                               |
| Edição concluída em até 3 segundos; 100% de precisão nas alterações. |

| RF 011 - Listar produtos atrelados a uma empresa. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve listar todos os produtos cadastrados atrelados a uma empresa para fácil visualização e controle de estoque. |
| **Métricas**:                                                               |
| Lista carregada em até 2 segundos em 95% das consultas. |

| RF 012 - Filtrar produtos atrelados a uma empresa. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir a filtragem de produtos atrelados a uma empresa por critérios como nome, categoria e código para facilitar a busca. |
| **Métricas**:                                                               |
| Filtro aplicado em até 2 segundos em 95% das consultas. |

| RF 013 - Excluir produtos atrelados a uma empresa. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir a exclusão de produtos atrelados a uma empresa, removendo-os do estoque de forma segura e registrada. |
| **Métricas**:                                                               |
| Exclusão concluída em até 5 segundos após a solicitação. |

| RF 014 - Listar usuários atrelados a uma empresa. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve listar todos os usuários associados a uma determinada empresa, exibindo suas informações. |
| **Métricas**:                                                               |
| Lista de usuários carregada em até 5 segundos em 95% das consultas. |

| RF 015 - Cadastrar quantidade crítica de produto atrelados a uma empresa. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir o cadastro de uma quantidade mínima de segurança para cada produto atrelados a uma empresa, que servirá como alerta. |
| **Métricas**:                                                               |
| Quantidade crítica registrada em até 5 segundos. |

| RF 016 - Enviar e-mail com alerta de produto em quantidade crítica. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve enviar um e-mail de alerta sempre que um produto atingir a quantidade crítica cadastrada. |
| **Métricas**:                                                               |
| E-mail enviado em até 2 minutos após o evento de quantidade crítica. |

### 4.2. Requisitos não funcionais

Nesta seção, serão apresentados os **requisitos não funcionais** do projeto, requisitos esses que estão relacionados a como se dará o comportamento na execução das funcionalidades (RF), e ao uso da aplicação em termos de desempenho, usabilidade, confiabilidade, segurança, disponibilidade, manutenção, tecnologias envolvidas, assim como as restrições e imposições de políticas organizacionais da empresa.

#### 4.2.1 Apresentação requisitos não funcionais

| **Número** | **Descrição**                                                       |
|------------|----------------------------------------------------------------------|
| RNF 001    | O sistema deve garantir disponibilidade de 99,5% do tempo de operação. |
| RNF 002    | O sistema deve manter uma latência inferior a 2 segundos por requisição durante o uso normal. |
| RNF 003    | A interface deve ser intuitiva, permitindo que usuários sem conhecimentos técnicos utilizem o sistema eficientemente. |
| RNF 004    | O sistema deve fornecer acompanhamento e retorno de feedback às ações do usuário no sistema. |
| RNF 005    | O sistema deve utilizar autenticação OAuth2 com tokens JWT para controle de acesso seguro. |
| RNF 006    | O sistema deve ser compatível com os navegadores mais utilizados. |
| RNF 007    | O sistema deve atender às normas legais, tais como padrões e leis. |
| RNF 008    | Todas as ações críticas dos usuários devem ser registradas para auditoria através de logs. |
| RNF 009    | O sistema deve suportar o upload de arquivos de até 10 MB sem restrições de formato. |
| RNF 010    | O sistema deve suportar um pipeline de integração contínua que execute build e testes automáticos após cada commit. |
| RNF 011    | A documentação do sistema deve ser mantida atualizada e acessível para todos os desenvolvedores. |

#### 4.2.2 Descrição requisitos não funcionais

| RNF 001 - O sistema deve garantir disponibilidade de 99,5% do tempo de operação. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| A disponibilidade do sistema mede a capacidade dele estar acessível e operacional para os usuários finais. O tempo de inatividade planejado, como manutenções, será considerado dentro do limite de tolerância para a métrica. |
| **Métricas**:                                                               |
| Disponibilidade medida mensalmente, com um limite de tempo de inatividade não superior a 3,65 horas por mês. |

| RNF 002 - O sistema deve manter uma latência inferior a 2 segundos por requisição durante o uso normal. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| A latência se refere ao tempo que o sistema leva para processar uma solicitação de um usuário e retornar uma resposta. Um tempo de resposta baixo é essencial para garantir uma boa experiência do usuário. |
| **Métricas**:                                                               |
| Tempo de resposta médio inferior a 2 segundos em 95% das requisições. |

| RNF 003 - A interface deve ser intuitiva, permitindo que usuários sem conhecimentos técnicos utilizem o sistema eficientemente. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| A interface deve ser fácil de navegar, com uma curva de aprendizado mínima, permitindo que usuários sem experiência técnica possam realizar suas tarefas sem dificuldades. |
| **Métricas**:                                                               |
| Resultados de testes de usabilidade com no mínimo 80% de sucesso nas tarefas definidas para usuários não técnicos. |

| RNF 004 - O sistema deve fornecer acompanhamento e retorno de feedback às ações do usuário no sistema. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve ser capaz de fornecer respostas visuais ou por notificação sobre as ações do usuário (por exemplo, confirmação de sucesso ou erro ao enviar uma solicitação). |
| **Métricas**:                                                               |
| Feedback visível para o usuário em menos de 1 segundo após qualquer ação relevante. |

| RNF 005 - O sistema deve utilizar autenticação OAuth2 com tokens JWT para controle de acesso seguro. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve implementar autenticação segura usando OAuth2, onde os tokens JWT serão usados para gerenciar autenticação e autorização de usuários, garantindo proteção de dados e validação segura de permissões. |
| **Métricas**:                                                               |
| 100% das requisições protegidas por autenticação JWT, tempo de validade do token de 30 minutos. |

| RNF 006 - O sistema deve ser compatível com os navegadores mais utilizados. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve ser testado e funcionar corretamente em navegadores populares como Google Chrome, Firefox, Safari e Microsoft Edge. |
| **Métricas**:                                                               |
| Suporte para as três últimas versões estáveis dos navegadores mencionados; 95% de compatibilidade de funcionalidades. |

| RNF 007 - O sistema deve atender às normas legais, tais como padrões e leis. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve estar em conformidade com as normas legais e regulatórias aplicáveis, incluindo a LGPD (Lei Geral de Proteção de Dados) e as leis de comércio eletrônico. |
| **Métricas**:                                                               |
| Auditoria anual para garantir conformidade; 100% das funcionalidades críticas compatíveis com as normas. |

| RNF 008 - Todas as ações críticas dos usuários devem ser registradas para auditoria através de logs. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| Ações críticas, como exclusão de pedidos, atualizações de dados sensíveis e alterações de permissões, devem ser registradas em logs detalhados, incluindo data, hora e ID do usuário. |
| **Métricas**:                                                               |
| 100% das ações críticas logadas e armazenadas, registros disponíveis para auditoria em até 24 horas. |

| RNF 009 - O sistema deve suportar o upload de arquivos de até 20 MB sem restrições de formato. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve permitir o upload de arquivos de imagens, sem limitações de formato e com feedback ao usuário sobre o progresso do upload. |
| **Métricas**:                                                               |
| Suporte para upload de arquivos de até 10 MB, com tempo de upload de até 40 segundos em conexões de banda larga. |

| RNF 010 - O sistema deve suportar um pipeline de integração contínua que execute build e testes automáticos após cada commit. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| O sistema deve integrar-se com ferramentas de CI/CD para garantir que builds automáticos e testes unitários/integrados sejam executados após cada commit, garantindo qualidade contínua. |
| **Métricas**:                                                               |
| Tempo de execução do pipeline inferior a 10 minutos; 100% de cobertura de testes unitários e 80% de cobertura de testes integrados. |

| RNF 011 - A documentação do sistema deve ser mantida atualizada e acessível para todos os desenvolvedores. |
|----------------------------------------------------------------------------|
| **Descrição**                                                              |
| A documentação técnica deve ser atualizada regularmente, incluindo instruções de instalação, uso e desenvolvimento, e disponibilizada para toda a equipe de desenvolvimento. |
| **Métricas**:                                                               |
| Atualização mensal da documentação; 100% de cobertura para todos os componentes críticos do sistema. |

## 5. Equipe
A equipe de desenvolvimento do **Sistema de Gerenciamento de Solicitações de Pedidos - Madelar** é composta pelos seguintes membros:

- **Everson Nascimento**: Responsável pelo **desenvolvimento front-end** e **UX/UI**, garantindo que a interface do sistema seja intuitiva e amigável para os usuários.
- **Fábio Braz**: Atua como **UX/UI Designer**, **Product Owner (PO)** e **DevOps**, assegurando a qualidade da experiência do usuário, o alinhamento com as expectativas da Madelar e a gestão da infraestrutura do projeto.
- **Gustavo Nascimento**: Desenvolvedor **back-end** e **DevOps**, responsável por implementar a lógica de negócios no sistema e garantir que a infraestrutura suporte as funcionalidades do projeto.

## 6. Plano de Comunicação

A comunicação entre a equipe de desenvolvimento e a **Madelar** será realizada de forma eficiente e estruturada para garantir o alinhamento entre todas as partes interessadas e o bom andamento do projeto.

### Canais de Comunicação:
- **Reuniões Online (Google Meet)**: Quinzenais, com o cliente e a equipe de desenvolvimento, para discutir o progresso e próximos passos.
- **E-mails**: Para comunicações formais e envio de relatórios mensais de progresso e feedback.
- **Ferramenta de Gestão de Projetos (GitHub)**: Utilizada para acompanhamento das tarefas, controle de versões, e gestão de documentação.
- **WhatsApp**: Para comunicações rápidas e informais entre os membros da equipe.

### Responsabilidades:
- **Product Owner (Fábio Braz)**: Responsável por enviar relatórios ao cliente e supervisionar a comunicação geral do projeto.
- **Equipe de Desenvolvimento**: Atualizações diárias no GitHub e participação ativa nas reuniões quinzenais.
- **Cliente (Madelar)**: Participação nas reuniões e fornecimento de feedback sobre o andamento do projeto.

