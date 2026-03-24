# Terraform no Azure: Datalake com Uso de `terraform.tfvars`

Este repositório é um guia prático focado no estudo de **Terraform** para provisionamento de infraestrutura na **Microsoft Azure**. O principal objetivo deste lab é demonstrar a criação de um Data Lake (Storage Account) ressaltando agora uma das melhores práticas na gerência de configurações: o uso do arquivo `terraform.tfvars`.

## 📌 Visão Geral da Infraestrutura

Os seguintes recursos são provisionados na nuvem:
- **Resource Group**: Um contêiner lógico para agrupar os recursos gerados (exemplo: `rg-lab-storage-tfvars`).
- **Storage Account (Data Lake)**: Armazenamento criado para comportar dados, configurado inicialmente para replicação local e tipo "Standard" (exemplo: `storageluizdevops`).

Toda a infraestrutura é por padrão configurada para a região `eastus2`, mas isto é adaptável através de variáveis.

## ⚙️ A Importância das Variáveis e do `terraform.tfvars`

Neste projeto, reforçamos uma organização escalável separando o código base (.tf) de suas informações preenchíveis através de dois arquivos cruciais:

1. **`variables.tf`**: É o local onde **declaramos** quais variáveis nosso código receberá do mundo exterior. Documentamos seus tipos (ex: `string`) e as descrições de seu propósito na arquitetura.
2. **`terraform.tfvars`**: É o arquivo responsável por **atribuir os valores práticos/definitivos** às variáveis previamente declaradas (ex: `location = "eastus2"`). O Terraform, de maneira automática, identifica, analisa e repassa os valores configurados neste arquivo sem precisar de intervenção via prompts de linha de comando. 

Essa separação ajuda enormemente não só na legibilidade, mas principalmente na reutilização de código e segurança, permitindo provisionar diferentes ambientes (Desenvolvimento, Homologação e Produção) com base num mesmo conjunto de código principal.

## 🚀 Passo-a-Passo para Execução

### Pré-requisitos
- [Terraform](https://developer.hashicorp.com/terraform/downloads) ferramenta base instalada.
- [Azure CLI](https://learn.microsoft.com/pt-br/cli/azure/install-azure-cli) para gerir as chaves e sessões contra sua nuvem Microsoft.

### Passo 1: Autenticação
Antes de usar o Terraform, faça login na sua conta do Azure localmente:
```bash
az login
```

### Passo 2: Inicializar o Backend e os Providers
Rode o comando inicial dentro do diretório do projeto. Isso permite o download dos módulos de comunicação com a Azure (o _provider_ hashicorp/azurerm):
```bash
terraform init
```

### Passo 3: Conferência Pré-Modificação
Gere e analise o plano do que o Terraform pretende alterar ou construir usando os atributos do seu `.tfvars`:
```bash
terraform plan
```

### Passo 4: Criando seu Datalake
Aplique a configuração! Após o planejamento e a sua simples confirmação (`yes`), ele provisionará a infraestrutura na sua subscription.
```bash
terraform apply
```

### Passo 5: Verificação dos Outputs
Utilizando o recurso contido em `outputs.tf`, o Terraform emitirá de volta os IDs, nomes em nuvem e a região exata que seu Resource Group e Storage Account subiram. Isso ajuda a capturar saídas para ligar pipelines e projetos futuros usando as respostas da própria cloud!

### Passo 6: Excluir os Recursos (Rollback completo)
Estudos terminados? Evite cobranças mantendo a infraestrutura local em sinergia e remova tudo da nuvem:
```bash
terraform destroy
```

## 📂 Visão Rápida dos Arquivos

- `main.tf`: Contém os blocos das instâncias efetivas e liga as engrenagens aos blocos com `var.variavel`.
- `provider.tf`: Delimitação da versão de módulo que a Hashicorp usará.
- `variables.tf`: Arquivo responsável pela declaração dos campos.
- `terraform.tfvars`: Arquivo com a injeção definitiva de valores.
- `outputs.tf`: Arquivo focado em retornar feedback sobre os itens construídos.
