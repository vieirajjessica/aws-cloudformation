# 🚀 Projeto: Infraestrutura Automatizada com AWS CloudFormation

## 📖 Descrição
Projeto desenvolvido para o desafio da DIO — automação de infraestrutura na AWS utilizando **CloudFormation**. O objetivo é provisionar um ambiente básico reproduzível (VPC, subnets, EC2, S3 e recursos associados) e documentar o processo.

## 🧩 Objetivos de Aprendizagem
- Aplicar conceitos de IaC (Infrastructure as Code) com **AWS CloudFormation**;
- Criar e gerenciar recursos AWS de forma automatizada;
- Documentar passo a passo e evidências para fins de portfólio;
- Versionar e disponibilizar o projeto no **GitHub**.

## ⚙️ Recursos Criados
- VPC com 1 CIDR (10.0.0.0/16);
- 2 Subnets públicas e 2 Subnets privadas (multi-AZ);
- Internet Gateway e Route Tables;
- EC2 Instance com Security Group para SSH;
- S3 Bucket para armazenamento.

## 🪜 Passo a Passo de Deploy (via AWS CLI)
1. Configure o AWS CLI com `aws configure`.
2. Valide o template:
```bash
aws cloudformation validate-template --template-body file://template.yaml
```
3. Crie a stack:
```bash
aws cloudformation create-stack --stack-name dio-desafio-cf --template-body file://template.yaml   --parameters file://parameters.json --capabilities CAPABILITY_NAMED_IAM
```
4. Para deletar a stack:
```bash
aws cloudformation delete-stack --stack-name dio-desafio-cf
```

## 📸 Evidências
Inclua capturas de tela em `/images` mostrando a criação da stack.

## 🔗 Referências
- AWS CloudFormation: https://docs.aws.amazon.com/cloudformation
- GitHub Markdown: https://guides.github.com/features/mastering-markdown/
