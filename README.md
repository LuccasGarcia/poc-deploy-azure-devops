## Deploy de aplicação na Azure

Estudo prático sobre CI/CD e deploy na Azure utilizando Azure DevOps (Repositorios GitHub/DevOps e Pipelines).

### Passos necessários
1. Criar projeto no Azure DevOps (Figura 1) e ResourceGroup no Portal Azure
2. Clonar Repositorio do projeto criado (Figura 2)
3. Configurar Dockerfile, atenção a pasta de destino
4. Criar e configurar o Recurso Container Registry(ACR) no Portal Azure.
5. Criar o recurso WebApp no Portal Azure.
6. Criar o Pipeline no Azure DevOps. Deverá escolher a origem do repositório para conectar (Azure Repos Git), o repositório disponível e configurar as ações do pipeline (Pré iniciado ou arquivo .yml limpo).
7. Criar a Service Connection, no caso de um Azure Container Registry (ACR).
8. Liberar o admin do ACR para update com o comando: **az acr update -n \<acrName> --admin-enabled true**
9. No WebApp, configurar o Deployment Center para buscar o ACR criado e alterar o campo **SCM Basic Auth Publishing Credentials** para **On** no menu Settings > Configuration.


Obs.: Na configuração do Pipeline deve estar marcado na guia Triggers o campo Override the YAML e configurar o Include na branch main do Azure Repos Git. (Figura 6)