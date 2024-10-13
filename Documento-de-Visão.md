## 1. Descrição Geral do Projeto
Este projeto visa o desenvolvimento de um **Sistema de Gerenciamento de Solicitações de Pedidos** para a empresa **Madelar**. O sistema tem como propósito automatizar o processo de acompanhamento de pedidos e controle de arquivos, integrando-se com o sistema **Protheus** já em uso na empresa e eliminando a necessidade de transferência manual de informações para a ferramenta **Trello**. O projeto é realizado em parceria com o **Instituto Federal de Pernambuco (IFPE) - Campus Belo Jardim**, como parte do curso de **Engenharia de Software**.

## 2. Objetivos do Projeto
Os principais objetivos do projeto são:
- Desenvolver uma solução que se conecte ao **Protheus** e que automatize a transferência de dados dos pedidos.
- Automatizar o processo de transferência de dados entre sistemas, reduzindo erros e esforços manuais.
- Oferecer uma interface intuitiva para o acompanhamento de pedidos, permitindo a visualização, edição e anexação de arquivos sem restrições de tamanho.
- Cumprir os requisitos das disciplinas de Segurança e Auditoria de Sistemas, Redes e Programação Avançada do curso de Engenharia de Software.

## 3. Público-alvo
Os usuários finais do sistema serão:
- **Equipe interna da Madelar**: funcionários responsáveis pelo gerenciamento de solicitações de pedidos e controle de produção.
- **Gestores da Madelar**: que monitoram os processos e a produção.
- **Equipe de TI da Madelar**: responsável por dar suporte ao sistema no ambiente da empresa.

## 4. Escopo
### Incluído no Projeto:
- Desenvolvimento de uma plataforma web para o gerenciamento dos pedidos realizados no Protheus.
- Integração com o sistema **Protheus** da TOTVS.
- Funcionalidades para anexação de arquivos maiores (superior a 10 MB) sem as restrições do Trello.
- Ferramentas para acompanhar o status e a produção de cada pedido.
- Interface de fácil utilização e suporte para múltiplos usuários.
  
### Excluído do Projeto:
- Customizações diretas no sistema **Protheus** através da linguagem ADVPL.
- Gestão de outros tipos de processos empresariais fora do escopo de solicitações de compras.

## 5. Requisitos Funcionais
- Integração automática com o banco de dados do **Proteus** para importação de solicitações de compra.
- Capacidade de criar, editar e excluir solicitações de compra na nova plataforma.
- Acompanhamento do status de cada solicitação em múltiplas etapas (solicitado, em produção, concluído, etc.).
- Anexação de arquivos (imagens, vídeos, documentos) de tamanho superior a 10 MB.
- Controle de usuários e permissões para diferentes níveis de acesso (administrador, usuário comum).

## 6. Requisitos Não Funcionais
- **Desempenho**: O sistema deve ser capaz de processar e exibir informações de pedidos em tempo real, com baixa latência.
- **Segurança**: O sistema deve garantir o controle de acesso adequado, criptografia de dados e auditoria das ações dos usuários.
- **Usabilidade**: A interface deve ser intuitiva e fácil de usar, mesmo para usuários não técnicos.
- **Disponibilidade**: O sistema deve estar disponível 99,5% do tempo, com suporte para operação contínua.
- **Escalabilidade**: Deve ser capaz de gerenciar um grande número de solicitações e usuários simultâneos conforme o crescimento da empresa.

## 7. Restrições
- **Disponibilização da API do Proteus** pela TOTVS é essencial para a integração com o sistema.
- **Limitações orçamentárias** para infraestrutura em nuvem, exigindo soluções eficientes de custo.
- **Domínio da linguagem ADVPL** para customizações no Proteus não está disponível para a equipe, limitando a personalização do sistema atual.

## 8. Riscos
- **API do Protheus não ser disponibilizada**: Se a TOTVS não fornecer acesso à API, a integração direta será inviabilizada. Mitigação: considerar o uso de RPA (Robotic Process Automation) como alternativa.
- **Custo de infraestrutura em nuvem**: Os custos de computação em nuvem podem exceder o orçamento inicial. Mitigação: otimizar o uso de recursos e utilizar serviços gratuitos ou de baixo custo.
- **Falta de conhecimento em ADVPL**: A equipe não tem domínio dessa linguagem, o que limita modificações no Proteus. Mitigação: focar no desenvolvimento de soluções externas ao Protheus.

## 9. Cronograma
- **Fase 1**: Levantamento de requisitos e análise de integração com o Proteus - **2 semanas**.
- **Fase 2**: Desenvolvimento do protótipo do sistema - **3 semanas**.
- **Fase 3**: Integração com o Proteus e testes de funcionalidades - **3 semanas**.
- **Fase 4**: Seleção da Arquitetura e Codificação do sistema - **7 semanas**.
- **Fase 5**: Validação com o cliente (Madelar) e ajustes finais - **3 semanas**.
- **Fase 6**: Implementação e treinamento de usuários - **2 semanas**.
  
Total estimado: **20 semanas**.

## 10. Orçamento
- **Infraestrutura em Nuvem**: Em análise (estimativa para o uso de um servidor web e banco de dados).
- **Ferramentas de Desenvolvimento**: Em análise (ferramentas auxiliares, APIs).
- **Recursos Humanos**: Não há custos diretos, pois o desenvolvimento é realizado por estudantes como parte do curso.

Total estimado: Em análise.

## 11. Equipe
- **Fábio Braz**: DevOps e UX/UI.
- **Everson Nascimento**: Desenvolvimento Front-end e Banco de Dados.
- **Gustavo Henrique**: Desenvolvimento Back-end, Testes e Garantia de Qualidade.

## 12. Plano de Comunicação
A comunicação entre a equipe de desenvolvimento e a **Madelar** será realizada quinzenalmente ou de acordo com a necessidade dos stakeholders e desenvolvedores através de reuniões online, utilizando a plataforma Google Meet. As atualizações de progresso serão documentadas e enviadas por e-mail, e os feedbacks serão gerenciados em uma planilha compartilhada.

### Canais de Comunicação:
- **Reuniões quinzenalmente**: para discutir o andamento do projeto e revisar os próximos passos.
- **E-mail**: para comunicações formais e envio de documentação.
- **Ferramenta de gestão de projetos** (GitHub): para acompanhamento de tarefas e gestão da documentação.