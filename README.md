# 🗄️ Challenge Lab AWS — Construa Seu Servidor de Banco de Dados

![Badge AWS](https://img.shields.io/badge/AWS-RDS_Aurora-orange) ![Badge Challenge](https://img.shields.io/badge/Lab-Challenge_Level-blue) ![Badge MySQL](https://img.shields.io/badge/Database-MySQL_Client-critical) ![Badge Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

Este repositório documenta um **Challenge Lab** prático da AWS focado na criação e gestão de instâncias de banco de dados relacional usando Amazon RDS Aurora, com operações avançadas de SQL e integração entre tabelas.

---

## 🎯 Desafio do Laboratório

Após completar este laboratório desafiador, você será capaz de:

- Criar uma instância **Amazon RDS** com engine Aurora ou MySQL
- Configurar **Security Groups** para conectividade segura
- Instalar e utilizar o **cliente MySQL** em instância EC2
- Criar tabelas relacionais com estrutura complexa
- Executar operações **INSERT** e **SELECT** avançadas
- Realizar **JOIN** entre múltiplas tabelas

---

## 🏗️ Arquitetura da Solução

| Componente | Configuração | Especificações |
|------------|--------------|----------------|
| **RDS Instance** | Aurora MySQL ou MySQL | db.t3.micro a db.t3.medium |
| **Storage** | General Purpose SSD (gp2) | Até 100 GB |
| **Network** | Lab VPC | Subnets privadas |
| **Security** | Custom Security Group | Acesso apenas do LinuxServer |
| **EC2 Client** | Linux Server | MySQL Client instalado |

---

## ⚡ Execução do Challenge

### 1) Criação da Instância RDS
![Dashboard RDS](images/foto1.jpeg)

**Configuração da instância:**
```bash
Engine: Aurora MySQL ou MySQL
Template: Dev/Test ou Free Tier
Instance Class: db.t3.micro a db.t3.medium
Storage: gp2 (até 100GB)
VPC: Lab VPC
Security Group: Custom (acesso LinuxServer)
Enhanced Monitoring: Desativado
```

**Endpoint criado:**
```
database-1-instance-1.cjdkjno9q2y0u.s-west-2.rds.amazonaws.com:3306
```

### 2) Conexão ao Linux Server e Instalação do Cliente
![Conexão MySQL](images/foto2.jpeg)

**Comando de conexão:**
```bash
mysql -u admin --password='admin123' -h database-1.cluster-cgmajs09q290.us-west-2.rds.amazonaws.com
```

**Status da conexão:**
- MySQL connection id: 14
- Server version: 5.0.39
- Prompt: MySQL [(none)]>

### 3) Verificação do Ambiente de Banco de Dados
![Show Databases e Tabelas](images/foto4.jpeg)

**Listagem dos bancos disponíveis:**
```sql
SHOW DATABASES;
```
**Resultado:**
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| restart_db         |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
```

**Seleção do banco e verificação de tabelas:**
```sql
USE restart_db;
SHOW TABLES;
```
**Resultado:** 1 tabela - `RESTART`

### 4) Criação do Banco de Dados e Tabelas

#### 🗃️ Banco de Dados Principal
```sql
CREATE DATABASE restart_db;
USE restart_db;
```

#### 📊 Tabela RESTART
![Criação Tabela RESTART](images/foto3.jpeg)

**Schema da tabela:**
```sql
CREATE TABLE RESTART (
    Student_ID INT,
    Student_Name VARCHAR(100),
    Restart_City VARCHAR(100),
    Graduation_Date DATETIME
);
```

**Inserção de 10 registros:**
```sql
INSERT INTO RESTART VALUES (1001, 'John Smith', 'New York', '2024-06-15 00:00:00');
INSERT INTO RESTART VALUES (1002, 'Sarah Johnson', 'Los Angeles', '2024-07-20 00:00:00');
INSERT INTO RESTART VALUES (1003, 'Michael Brown', 'Chicago', '2024-05-10 00:00:00');
INSERT INTO RESTART VALUES (1004, 'Emily Davis', 'Houston', '2024-08-08 00:00:00');
INSERT INTO RESTART VALUES (1005, 'David Wilson', 'Phoenix', '2024-06-30 00:00:00');
INSERT INTO RESTART VALUES (1006, 'Jennifer Miller', 'Philadelphia', '2024-07-16 00:00:00');
INSERT INTO RESTART VALUES (1007, 'Robert Taylor', 'San Antonio', '2024-03-25 00:00:00');
INSERT INTO RESTART VALUES (1008, 'Lisa Anderson', 'San Diego', '2024-09-12 00:00:00');
INSERT INTO RESTART VALUES (1009, 'William Martinez', 'Dallas', '2024-06-08 00:00:00');
INSERT INTO RESTART VALUES (1010, 'Karen Thomas', 'San Jose', '2024-07-30 00:00:00');
```

**Consulta da tabela RESTART:**
```sql
SELECT * FROM RESTART;
```
**Resultado:** 10 registros de estudantes com dados completos

#### ☁️ Tabela CLOUD_PRACTITIONER
![Criação Tabela Cloud Practitioner](images/foto5.jpeg)

**Schema da tabela:**
```sql
CREATE TABLE CLOUD_PRACTITIONER (
    Student_ID INT,
    certification_date DATETIME
);
```

**Inserção de 5 registros:**
```sql
INSERT INTO CLOUD_PRACTITIONER VALUES 
(1001, '2024-03-18 00:00:00'),
(1005, '2024-04-30 00:00:00'), 
(1006, '2024-05-10 00:00:00'),
(1007, '2024-06-30 00:00:00'),
(1008, '2024-07-30 00:00:00');
```

### 5) Consultas e Operações Avançadas

#### 🔍 SELECT das Tabelas Individuais
**Tabela RESTART:**
```sql
SELECT * FROM RESTART;
```
- **Resultado:** 10 registros retornados

**Tabela CLOUD_PRACTITIONER:**
```sql
SELECT * FROM CLOUD_PRACTITIONER;
```
- **Resultado:** 5 registros retornados

#### 🔗 INNER JOIN Entre Tabelas
![Consulta JOIN](images/foto6.jpeg)

**Consulta com JOIN avançado:**
```sql
SELECT 
    r.Student_ID AS 'Student_ID',
    r.Student_Name AS 'Student Name', 
    DATE_FORMAT(c.certification_date, '%Y-%m-%d') AS 'Certification Date'
FROM RESTART r
INNER JOIN CLOUD_PRACTITIONER c ON r.Student_ID = c.Student_ID;
```

**Resultado do JOIN:**
| Student_ID | Student Name | Certification Date |
|------------|--------------|-------------------|
| 1001 | John Smith | 2024-03-18 |
| 1005 | David Wilson | 2024-04-30 |
| 1006 | Jennifer Miller | 2024-05-10 |
| 1007 | Robert Taylor | 2024-06-30 |
| 1008 | Lisa Anderson | 2024-07-30 |

---

## 🎓 Estrutura de Dados Implementada

### Tabela RESTART
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Student_ID | INT | Identificador único do estudante |
| Student_Name | VARCHAR(100) | Nome completo do estudante |
| Restart_City | VARCHAR(100) | Cidade do programa Restart |
| Graduation_Date | DATETIME | Data de formatura |

### Tabela CLOUD_PRACTITIONER
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Student_ID | INT | Chave estrangeira para RESTART |
| certification_date | DATETIME | Data de certificação AWS |

---

## 🔧 Tecnologias e Ferramentas Utilizadas

### AWS Services
- **Amazon RDS**: Banco de dados relacional gerenciado
- **Amazon Aurora**: Engine MySQL compatível de alta performance
- **Amazon VPC**: Rede virtual privada isolada
- **Amazon EC2**: Instância Linux para cliente MySQL

### Ferramentas de Cliente
- **MySQL Client**: Interface de linha de comando
- **SSH Client**: Conexão segura ao LinuxServer

### Operações SQL
- **DDL**: CREATE DATABASE, CREATE TABLE
- **DML**: INSERT, SELECT, JOIN
- **Funções**: DATE_FORMAT para formatação de datas

---

## ✅ Critérios de Sucesso do Challenge

### [✓] Criação da Instância RDS
- Engine Aurora ou MySQL configurada
- Security Groups apropriados
- Conectividade VPC correta

### [✓] Configuração do Cliente MySQL
- Cliente instalado no LinuxServer
- Conexão bem-sucedida ao RDS
- Autenticação com credenciais

### [✓] Desenvolvimento do Schema
- Banco de dados `restart_db` criado
- Tabelas com estrutura especificada
- Tipos de dados apropriados

### [✓] Operações de Dados
- 10 registros na tabela RESTART
- 5 registros na tabela CLOUD_PRACTITIONER
- Consultas SELECT funcionais

### [✓] Consulta Avançada
- INNER JOIN entre tabelas
- Formatação de datas com DATE_FORMAT
- Alias de colunas para melhor legibilidade

---

## 🎯 Habilidades Demonstradas

### Competências Técnicas
- **Gestão de Banco de Dados**: Provisionamento e configuração RDS
- **Segurança de Rede**: Configuração de VPC e Security Groups
- **Administração SQL**: Criação de schemas complexos
- **Otimização de Consultas**: JOINs eficientes entre tabelas
- **Formatação de Dados**: Manipulação de datas e strings

### Boas Práticas AWS
- **Cost Optimization**: Uso de instâncias Burstable (t3)
- **Security**: Acesso privado via VPC, sem acesso público
- **Reliability**: Configuração de alta disponibilidade
- **Performance**: Escolha adequada de storage gp2

---

**Challenge Lab concluído com sucesso!** 🏆  
*AWS Training and Certification - Advanced Database Challenge*  
*"Mastering relational database management with AWS RDS and advanced SQL operations"*

---

## 📚 Recursos de Aprendizado

- [Amazon RDS Documentation](https://docs.aws.amazon.com/rds/)
- [MySQL JOIN Syntax](https://dev.mysql.com/doc/refman/8.0/en/join.html)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

*© 2025 Amazon Web Services, Inc. and its affiliates. All rights reserved.*

---