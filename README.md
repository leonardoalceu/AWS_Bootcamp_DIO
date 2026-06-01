# AWS_Bootcamp_DIO

Este repositório serve como um guia rápido e central de estudos sobre os principais serviços e conceitos da **Amazon Web Services (AWS)**, focado em infraestrutura, computação e redes.

---

## 🏗️ 1. Computação (Compute)

Os serviços de computação gerenciam o processamento de dados e a execução de aplicações na nuvem.

* **Amazon EC2 (Elastic Compute Cloud):** Máquinas virtuais puras na nuvem (IaaS). Você escolhe o sistema operacional, CPU, memória e tem controle total do servidor.
* **AWS Lambda:** O coração do *Serverless*. Você executa código sem gerenciar servidores. É orientado a eventos e você só paga pelos milissegundos em que o código roda.
* **Amazon ECS / EKS:** Serviços para rodar e gerenciar containers (Docker e Kubernetes) em larga escala.

---

## 🌐 2. Redes e Entrega de Conteúdo (Networking)

A base de qualquer infraestrutura segura na nuvem passa por uma boa arquitetura de rede.



* **Amazon VPC (Virtual Private Cloud):** Sua rede lógica isolada dentro da AWS. Permite definir faixas de IP (CIDR), sub-redes, tabelas de roteamento e gateways.
    * **Sub-rede Pública:** Tem rota direta para a Internet via **Internet Gateway (IGW)**. Usada para balanceadores de carga ou servidores web.
    * **Sub-rede Privada:** Isolada da internet externa. Usada para bancos de dados e backend. Para acessar a internet (atualizações), usa um **NAT Gateway**.
* **Amazon Route 53:** O serviço de DNS (Domain Name System) altamente disponível da AWS. Traduz nomes de domínio (ex: `meusite.com`) em IPs da AWS.
* **Security Groups vs. ACLs de Rede (NACL):**
    * *Security Group:* Funciona como um firewall para a **instância** (Stateful - se a entrada é permitida, a saída é automática).
    * *NACL:* Funciona como um firewall para a **sub-rede** (Stateless - você precisa liberar explicitamente a entrada e a saída).

---

## 💾 3. Armazenamento e Bancos de Dados (Storage & Databases)

* **Amazon S3 (Simple Storage Service):** Armazenamento de objetos (arquivos, imagens, backups) com durabilidade altíssima. Organizado em *Buckets* estruturados em URLs.
* **Amazon EBS (Elastic Block Store):** O "HD/SSD" virtual que você acopla diretamente em uma instância EC2. Armazenamento em bloco de alta performance.
* **Amazon RDS (Relational Database Service):** Bancos de dados relacionais gerenciados (MySQL, PostgreSQL, SQL Server). A AWS cuida dos patches, backups e alta disponibilidade.

---

## 🔐 4. Segurança e Identidade (Security & IAM)

A regra número um da AWS é o **Modelo de Responsabilidade Compartilhada**: a AWS cuida da segurança *da* nuvem (hardware, data centers), e você cuida da segurança *na* nuvem (dados, acessos, portas abertas).

* **AWS IAM (Identity and Access Management):** Controla quem pode acessar o quê. Baseado no princípio do privilégio mínimo.
    * **Usuários (Users):** Pessoas ou sistemas reais que acessam o console/CLI.
    * **Grupos (Groups):** Coleção de usuários com as mesmas permissões.
    * **Regras (Roles):** Identidades temporárias assumidas por serviços (ex: dar permissão para o EC2 ler arquivos do S3).
    * **Políticas (Policies):** Documentos JSON que definem o que é permitido ou negado.

---

## 📊 5. Monitoramento e Gerenciamento

* **Amazon CloudWatch:** Monitora métricas de performance (uso de CPU do EC2, memória, tráfego de rede) e coleta logs do sistema. Excelente para criar alertas de infraestrutura.

---

## ⚡ Resumo Rápido de Equivalências

| Categoria | Serviço AWS | O que ele faz na prática? |
| :--- | :--- | :--- |
| **Computação** | EC2 | É o seu servidor Linux/Windows na nuvem |
| **Redes** | VPC | É o seu switch, roteador e topologia de rede |
| **Armazenamento** | S3 | É a sua pasta de arquivos infinita e pública/privada |
| **Armazenamento** | EBS | É o SSD conectado direto no servidor |
| **Segurança** | IAM | É o controle de usuários, chaves e permissões |

