## 1. Descrição Geral do Projeto
Este projeto visa o desenvolvimento de um **Sistema de Gerenciamento de Solicitações de Pedidos** para empresas que buscam automatizar o processo de acompanhamento de pedidos e controle de arquivos, integrando-se com o sistema ERP existente. A ideia é eliminar a necessidade de transferências manuais de informações e permitir maior controle e eficiência. O projeto é realizado em parceria com o **Instituto Federal de Pernambuco (IFPE) - Campus Belo Jardim**, como parte do curso de **Engenharia de Software**.

## 2. Objetivos do Projeto
Os principais objetivos do projeto são:
- Desenvolver uma solução que se conecte ao sistema ERP da empresa e que automatize a transferência de dados dos pedidos.
- Reduzir erros e esforços manuais por meio da automação de processos entre sistemas.
- Oferecer uma interface intuitiva para o acompanhamento de pedidos, permitindo a visualização, edição e anexação de arquivos sem restrições de tamanho.
- Cumprir os requisitos das disciplinas de Segurança e Auditoria de Sistemas, Redes e Programação Avançada do curso de Engenharia de Software.

## 3. Público-alvo
Os usuários finais do sistema serão:
- **Equipe interna da empresa**: funcionários responsáveis pelo gerenciamento de solicitações de pedidos e controle de produção.
- **Gestores**: que monitoram os processos e a produção.
- **Equipe de TI**: responsável por dar suporte ao sistema no ambiente da empresa.

## 4. Escopo
### Incluído no Projeto:
1. ### Desenvolvimento de uma plataforma web para o gerenciamento de pedidos realizados no sistema ERP da empresa.
2. ### Integração com o sistema ERP da empresa (como o Protheus da TOTVS).
3. ### Funcionalidades para anexação de arquivos de grande tamanho, sem as restrições de outras ferramentas.
4. ### Ferramentas para acompanhamento do status e produção de cada pedido.
5. ### Interface de fácil utilização e suporte para múltiplos usuários.

### Excluído do Projeto:
1. ### Customizações diretas no sistema ERP que requeiram linguagens específicas não dominadas pela equipe.
2. ### Gestão de processos empresariais fora do escopo de solicitações de compras.

## 5. Requisitos Funcionais
- Integração automática com o banco de dados do ERP para importação de solicitações de compra.
- Capacidade de criar, editar e excluir solicitações de compra na nova plataforma.
- Acompanhamento do status de cada solicitação em múltiplas etapas (solicitado, em produção, concluído, etc.).
- Anexação de arquivos (imagens, vídeos, documentos) de tamanho superior ao permitido por outras ferramentas.
- Controle de usuários e permissões para diferentes níveis de acesso (administrador, usuário comum).

## 6. Requisitos Não Funcionais
- **Desempenho**: O sistema deve ser capaz de processar e exibir informações de pedidos em tempo real, com baixa latência.
- **Segurança**: O sistema deve garantir o controle de acesso adequado, criptografia de dados e auditoria das ações dos usuários.
- **Usabilidade**: A interface deve ser intuitiva e fácil de usar, mesmo para usuários não técnicos.
- **Disponibilidade**: O sistema deve estar disponível 99,5% do tempo, com suporte para operação contínua.
- **Escalabilidade**: Deve ser capaz de gerenciar um grande número de solicitações e usuários simultâneos conforme o crescimento da empresa.

## 7. Restrições
- **Disponibilização da API do ERP** pela empresa fornecedora é essencial para a integração.
- **Limitações orçamentárias** para infraestrutura em nuvem, exigindo soluções eficientes de custo.
- **Domínio da linguagem ADVPL ou similar** para customizações no ERP não está disponível para a equipe, limitando a personalização no sistema atual.

## 8. Riscos
- **API do ERP não ser disponibilizada**: Caso a API não seja fornecida, a integração direta será inviabilizada. Mitigação: considerar o uso de RPA (Robotic Process Automation) como alternativa.
- **Custo de infraestrutura em nuvem**: Os custos de computação em nuvem podem exceder o orçamento inicial. Mitigação: otimizar o uso de recursos e utilizar serviços gratuitos ou de baixo custo.
- **Falta de conhecimento em linguagens específicas do ERP**: A equipe pode não dominar as linguagens nativas do ERP, o que limita customizações. Mitigação: focar no desenvolvimento de soluções externas ao ERP.

## 9. Cronograma
- **Fase 1**: Levantamento de requisitos e análise de integração com o ERP - **2 semanas**.
- **Fase 2**: Desenvolvimento do protótipo do sistema - **3 semanas**.
- **Fase 3**: Integração com o ERP e testes de funcionalidades - **3 semanas**.
- **Fase 4**: Seleção da Arquitetura e Codificação do sistema - **7 semanas**.
- **Fase 5**: Validação com o cliente e ajustes finais - **3 semanas**.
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
A comunicação entre a equipe de desenvolvimento e a empresa cliente será realizada quinzenalmente ou de acordo com a necessidade dos stakeholders e desenvolvedores através de reuniões online, utilizando a plataforma Google Meet. As atualizações de progresso serão documentadas e enviadas por e-mail, e os feedbacks serão gerenciados em uma planilha compartilhada.

### Canais de Comunicação:
- **Reuniões quinzenais**: para discutir o andamento do projeto e revisar os próximos passos.
- **E-mail**: para comunicações formais e envio de documentação.
- **Ferramenta de gestão de projetos** (GitHub): para acompanhamento de tarefas e gestão da documentação.
