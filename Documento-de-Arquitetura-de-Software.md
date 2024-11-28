# **Documento de Arquitetura de Software (DAS)**  
**Projeto**: Sistema de Gerenciamento de Estoque  

---

## **1. Visão Geral do Sistema**  

### **Descrição Geral**  
O Sistema de Gerenciamento de Estoque é uma aplicação voltada para empresas que buscam automatizar e otimizar o controle de produtos, pedidos e usuários. Ele oferece uma plataforma centralizada para o gerenciamento de estoque com segurança, precisão e alta performance.

### **Objetivo Principal**  
Fornecer um sistema confiável e escalável para gerenciar produtos e pedidos, reduzir erros operacionais e gerar relatórios para suporte à tomada de decisão.

### **Público-Alvo**  
- **Administradores**: Gerenciam usuários, produtos e permissões.  
- **Usuários**: Realizam operações no estoque conforme suas permissões.  

---

## **2. Restrições**
- **Back-End**: Desenvolvido em Java usando Spring Boot.  
- **Front-End**: Desenvolvido em React.  
- **Banco de Dados**: MySQL.  
- **Hospedagem**: AWS EC2.  
- **Containerização**: Docker com gerenciamento via Portainer.io.  
- **Padrões de Código**: Clean Code.  
- **CI/CD**: Implementação de pipelines com validação de qualidade pelo SonarQube.  

---

## **3. Arquitetura de Alto Nível**

### **3.1. Estilo Arquitetural**
O sistema adota a arquitetura **Cliente-Servidor**, com separação de responsabilidades entre o front-end (React) e o back-end (Spring Boot), ambos comunicando-se por APIs RESTful.

### **3.2. Componentes Principais**
- **Front-End**:  
  - Interface desenvolvida em React para interação do usuário.  
  - Comunicação com a API para operações CRUD.  
- **Back-End**:  
  - Serviço em Spring Boot para lógica de negócio e APIs REST.  
  - Gerenciamento de autenticação e autorização.  
- **Banco de Dados**:  
  - Banco MySQL para armazenamento persistente de dados.  
  - Modelagem relacional com tabelas para produtos, usuários, pedidos e logs.  
- **Containerização**:  
  - Todos os serviços serão containerizados usando Docker.  
  - Portainer.io para monitoramento e gerenciamento de containers.  
- **CI/CD**:  
  - Pipelines configuradas para deploy automatizado e validação de qualidade com SonarQube.  

---

## **4. Detalhes Técnicos**

### **4.1. Tecnologias Utilizadas**
- **Back-End**:  
  - Spring Boot (Java 17+).  
  - JPA/Hibernate para persistência de dados.  
- **Front-End**:  
  - React com bibliotecas modernas (Redux, Axios).  
  - Design responsivo utilizando CSS frameworks (ex.: TailwindCSS ou Bootstrap).  
- **Banco de Dados**:  
  - MySQL (versão 8+).  
  - Integração com Docker para persistência.  
- **Containerização e Monitoramento**:  
  - Docker para isolamento de serviços.  
  - Portainer.io para monitoramento.  

---

## **5. Estrutura de Implantação**

### **5.1. Ambientes**
- **Desenvolvimento**: Configuração local usando Docker Compose.  
- **Teste**: Ambiente replicado na EC2 com banco de dados de teste.  
- **Produção**: Implantação definitiva na EC2.  

### **5.2. Processo de Deploy**
1. Código armazenado em repositórios Git (separados para front-end e back-end).  
2. Pipeline CI/CD:  
   - Verificação de qualidade no SonarQube.  
   - Testes automatizados.  
   - Build de imagens Docker para cada serviço.  
3. Deploy automatizado para a EC2 utilizando Docker Compose e Portainer.

---

## **6. Segurança**
- **Autenticação e Autorização**:  
  - JWT (JSON Web Tokens) para controle de sessões.  
  - Políticas de acesso baseadas em permissões (administrador vs usuário).  
- **Proteção de Dados**:  
  - Criptografia de senhas com bcrypt.  
  - SSL/TLS para comunicação segura entre cliente e servidor.  
- **Monitoramento de Logs**:  
  - Logs de atividades armazenados para auditoria.  
  - Alertas configurados para atividades suspeitas.  

---