# Notas e Aprendizados — Desafio DIO (CloudFormation)

## Ambiente
Conta AWS com permissões de CloudFormation, EC2, S3 e VPC.

## Comandos úteis
- Validar template: `aws cloudformation validate-template --template-body file://template.yaml`
- Criar stack: `aws cloudformation create-stack --stack-name dio-desafio-cf --template-body file://template.yaml --parameters file://parameters.json --capabilities CAPABILITY_NAMED_IAM`
- Descrever stack: `aws cloudformation describe-stacks --stack-name dio-desafio-cf`
- Deletar stack: `aws cloudformation delete-stack --stack-name dio-desafio-cf`

## Erros comuns
- AMI inválida: atualizar o ID da AMI conforme a região.
- Nome de bucket duplicado: S3 exige nomes globais únicos.

## Próximos passos
- Adicionar NAT Gateway e subnets privadas.
- Automatizar deploy via GitHub Actions.
