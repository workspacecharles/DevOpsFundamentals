# Projetos do curso Aula Devops Fundamentals

codigoTerraform: recurso Terraform para a criação no Azure

website: site html para ser utilizado como teste no Git

> Este é um projeto de teste, criado para fins de estudo.

## Passo a passo da configuração

### 1. Registro do aplicativo

App registration `sp-azuredevops` no Microsoft Entra ID.

![Registro do aplicativo sp-azuredevops](assets/01-app-registration.png)

### 2. Certificados e segredos

Client secret `key-azuredevops` criado para o aplicativo.

![Client secret do aplicativo](assets/02-certificates&Secrets.png)

### 3. Grupos de recursos

Grupo de recursos `rg-formacaodevopsfundamentals` na região Brazil South.

![Lista de grupos de recursos](assets/03-resource-groups.png)

### 4. Tags

Tags aplicadas ao grupo de recursos.

![Tags do grupo de recursos](assets/04-tags.png)

### 5. Conta de armazenamento

Conta `stdevopsfundamental`, usada para o estado remoto do Terraform.

![Visão geral da conta de armazenamento](assets/05-storage-account.png)

### 6. Service connection

Service connection `sp-azuredevops` do Azure Resource Manager no Azure DevOps.

![Configuração da service connection](assets/06-service-connection.png)

### 7. Repositório no Azure DevOps

Arquivos do projeto no Azure Repos, na branch `master`.

![Repositório no Azure DevOps](assets/07-repo-devops.png)

### 8. Execuções do pipeline

Histórico de execuções na branch `master`: a primeira terminou com sucesso e as quatro seguintes falharam.

![Histórico de execuções do pipeline](assets/08-pipelines.png)

## Pipeline do Azure DevOps

O `azure-pipelines.yml` valida e aplica a infraestrutura ao executar na branch `master`. Antes de executar:

- Configure `azureServiceConnection` com o nome da service connection do Azure Resource Manager. O Azure DevOps fornece as credenciais ao passo `AzureCLI@2`; não as armazene no YAML.
- Configure `tfstateStorageAccount` com o nome de uma conta de armazenamento existente e crie nela o container `tfstate`.
- Conceda à identidade da service connection permissão para criar os recursos do projeto e a função **Storage Blob Data Contributor** no container do estado.

O container e a conta do estado devem existir antes da primeira execução; eles não são criados pelo `site.tf`.
