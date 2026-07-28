# ☁️ Desafio DIO - Gerenciamento de Instâncias EC2 na AWS

## 📖 Sobre o desafio

Este repositório foi criado como parte do laboratório da DIO com o objetivo de consolidar os conhecimentos adquiridos sobre **Amazon Web Services (AWS)**, com foco no gerenciamento de **instâncias Amazon EC2**.

Durante o laboratório foram estudados conceitos fundamentais da computação em nuvem, criação e gerenciamento de máquinas virtuais, armazenamento e boas práticas de utilização dos serviços da AWS.

---

# ☁️ O que é AWS?

A **Amazon Web Services (AWS)** é a plataforma de computação em nuvem da Amazon que oferece centenas de serviços para infraestrutura, armazenamento, banco de dados, redes, inteligência artificial, segurança e muito mais.

### Principais vantagens

- Alta disponibilidade
- Escalabilidade
- Pagamento conforme o uso (Pay as You Go)
- Segurança integrada
- Presença global através de diversas regiões

---

# 🌎 Regiões e Zonas de Disponibilidade

## Região (Region)

Uma região representa uma localização geográfica onde existem datacenters da AWS.

Exemplos:

- us-east-1 (Norte da Virgínia)
- us-east-2 (Ohio)
- sa-east-1 (São Paulo)

A escolha da região influencia:

- Latência
- Disponibilidade de serviços
- Custos

---

## Zona de Disponibilidade (Availability Zone)

Cada região possui uma ou mais **Availability Zones (AZs)**.

Cada AZ possui:

- Energia independente
- Rede independente
- Datacenters separados fisicamente

Isso aumenta a tolerância a falhas.

---

# 💻 Amazon EC2

O **Amazon Elastic Compute Cloud (EC2)** é o serviço da AWS responsável pela criação de servidores virtuais na nuvem.

Com ele é possível:

- Hospedar aplicações
- Executar sistemas
- Criar servidores web
- Executar bancos de dados
- Ambientes de desenvolvimento

---

# Responsabilidades do Cliente

Na EC2 aplica-se o modelo de responsabilidade compartilhada.

O cliente é responsável por:

- Configurar o sistema operacional
- Instalar aplicações
- Atualizar softwares
- Configurar firewall (Security Groups)
- Gerenciar usuários

A AWS é responsável por:

- Hardware
- Infraestrutura física
- Energia
- Rede
- Segurança física dos datacenters

---

# Tipos de Instâncias

Alguns exemplos:

| Família | Utilização |
|----------|------------|
| T3/T4g | Uso geral |
| M5 | Aplicações comuns |
| C5 | Alto processamento |
| R5 | Grande quantidade de memória |
| G5 | GPU e IA |

---

# Armazenamento

## Amazon EBS (Elastic Block Store)

O EBS fornece armazenamento em blocos para instâncias EC2.

Características:

- Persistente
- Alto desempenho
- Pode ser anexado às instâncias
- Suporta snapshots

---

## Snapshots

Snapshots são cópias de segurança dos volumes EBS.

Permitem:

- Backup
- Recuperação de dados
- Criação de novos volumes
- Cópia entre regiões

---

# Amazon S3

O Amazon S3 é um serviço de armazenamento de objetos.

Pode armazenar:

- Arquivos
- Imagens
- Vídeos
- Logs
- Backups

---

## Classes de armazenamento

### S3 Standard

Ideal para arquivos acessados frequentemente.

---

### S3 Standard-IA

Para arquivos acessados ocasionalmente.

---

### S3 One Zone-IA

Características:

- Dados armazenados em apenas uma Zona de Disponibilidade
- Menor custo
- Indicado para dados recriáveis

---

### S3 Glacier

Ideal para:

- Arquivos antigos
- Backups
- Arquivamento de longo prazo

Possui custo reduzido, porém maior tempo para recuperação.

---

# Segurança

A AWS oferece diversos mecanismos de segurança.

Entre eles:

- IAM (Identity and Access Management)
- Security Groups
- Criptografia
- MFA (Autenticação Multifator)

---

# Modelo Pay as You Go

Na AWS o pagamento ocorre conforme o uso dos recursos.

Vantagens:

- Não é necessário comprar servidores físicos.
- Escalabilidade sob demanda.
- Redução de custos.

---

# Conhecimentos adquiridos

Durante o laboratório foi possível compreender:

- Funcionamento da infraestrutura em nuvem.
- Diferença entre Regiões e Availability Zones.
- Criação de instâncias EC2.
- Utilização do Amazon EBS.
- Criação de Snapshots.
- Funcionamento do Amazon S3.
- Diferença entre as classes de armazenamento.
- Modelo de responsabilidade compartilhada da AWS.
- Conceito de escalabilidade e alta disponibilidade.

---

# Conclusão

Este laboratório permitiu compreender os principais conceitos da AWS relacionados ao serviço Amazon EC2, armazenamento utilizando EBS e S3, além das boas práticas de gerenciamento de infraestrutura em nuvem.

Os conhecimentos adquiridos servirão como base para estudos futuros e para a utilização prática da plataforma AWS em projetos profissionais.

---

## 📚 Referências

- https://aws.amazon.com/
- https://docs.aws.amazon.com/
- https://aws.amazon.com/ec2/
- https://aws.amazon.com/ebs/
- https://aws.amazon.com/s3/

---

## 👨‍💻 Autor
- [Kauã Heidemann Santos](https://github.com/khsantos)

Projeto desenvolvido como parte dos laboratórios da **DIO (Digital Innovation One)**.