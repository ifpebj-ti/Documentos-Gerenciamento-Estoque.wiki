# DevSecOps: CI/CD e Deploy para Sistema de Gestão de Estoque

## 1. Introdução

Este documento descreve as práticas de DevSecOps aplicadas ao projeto de Gestão de Estoque, abrangendo o pipeline de CI/CD, automação do deploy, estratégias de monitoramento e práticas de segurança. O objetivo é assegurar a entrega contínua de software confiável e de alta qualidade em um ambiente seguro, utilizando a infraestrutura AWS e o Docker como principais ferramentas.

---

## 2. Pipeline de CI/CD

O pipeline de CI/CD é essencial para manter um ciclo de desenvolvimento ágil e eficiente, permitindo a entrega contínua de novas funcionalidades e correções de forma segura e confiável. Essa abordagem promove agilidade, colaboração entre as equipes e identifica problemas rapidamente, garantindo qualidade no produto final.

### 2.1 Planejamento

O pipeline começa com o Product Owner (PO) criando **User Stories**, que são registradas como **issues** no GitHub. Essas **issues** descrevem os requisitos do sistema e orientam a equipe de desenvolvimento. O gerenciamento das tarefas é realizado com a ferramenta de **issues** do GitHub, permitindo acompanhamento claro e organizado do progresso.

---

### 2.2 Desenvolvimento

Durante o desenvolvimento, a equipe adota o **GitHub Flow**, seguindo os passos abaixo:

1. **Branching:** Cada nova funcionalidade ou correção de bug é desenvolvida em uma branch específica baseada em uma issue.
2. **Pull Requests (PRs):** Após o desenvolvimento, a equipe cria PRs para mesclar as mudanças no branch principal (`main`), passando por revisão de código para garantir a qualidade.
3. **Code Review:** Desenvolvedores revisam e validam os PRs antes de integrá-los.

---

### 2.3 Testes e Build Pack

O processo de integração contínua é automatizado com **GitHub Actions**, que executa tarefas sempre que há um commit ou PR. Essas tarefas incluem:

- **Build:** A construção da imagem Docker da aplicação.
- **Testes Automatizados:** A imagem gerada passa por uma bateria de testes automatizados, incluindo:
  - **Testes Unitários:** Garantem o correto funcionamento de componentes individuais.
  - **Testes de Integração:** Validam a interação entre diferentes partes do sistema.

Após a validação, a imagem é enviada ao **Docker Hub**, servindo como repositório central para versões da aplicação.

---

## 3. Deploy e Monitoramento

### 3.1 Infraestrutura e Deploy

O deploy ocorre em uma instância EC2 da **AWS**. A aplicação e o banco de dados MySQL são containerizados utilizando o Docker, promovendo isolamento e consistência.

#### Deploy da Aplicação

- **Back-end:** Subido como contêiner Docker configurado para rodar na porta 80, acessível pelo IP da EC2.
- **Front-end:** Também containerizado e exposto via porta configurada, ou servindo como aplicação estática.
- **Banco de Dados:** O MySQL é executado em um contêiner separado, com persistência de dados configurada por volumes Docker.

### 3.2 Monitoramento

O sistema é monitorado utilizando o **Portainer.io**, que fornece uma interface gráfica para gerenciamento e monitoramento dos contêineres Docker. O Portainer.io permite:

- Visualizar o status dos contêineres em tempo real.
- Gerenciar volumes e redes.
- Monitorar logs e uso de recursos.

Essa abordagem simplifica a administração dos serviços e garante que os contêineres estejam sempre operacionais.

---

## 4. Segurança

A segurança é integrada desde o início do processo de desenvolvimento:

- **Imagens Docker seguras:** Utilização de **Docker Scout** para verificar vulnerabilidades conhecidas em imagens Docker.
- **Firewall e Security Groups na AWS:** Configurados para restringir o acesso às portas expostas (80 para back-end, 3306 para MySQL).
- **Monitoramento de logs:** Logs dos contêineres são revisados regularmente via Portainer.io para identificar comportamentos suspeitos.

---

## 5. Conclusão

O fluxo descrito promove práticas modernas de DevSecOps, garantindo que segurança e qualidade sejam integradas ao ciclo de desenvolvimento. A automação de CI/CD e deploy com Docker na AWS permite entrega contínua de software, com mínimo esforço manual e máxima eficiência. O uso do Portainer.io facilita o monitoramento e a administração dos serviços em produção.
