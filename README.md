## Pré-requisitos

-   Python 3.10 ou superior
-   PostgreSQL rodando localmente (ou ajuste as variáveis de ambiente)
-   Instalar dependências do projeto

## Instalação

1. Clone o repositório:

    ```sh
    git clone https://github.com/AndreCruz2005/IntegracaoExemploMonitoria/
    cd IntegracaoExemploMonitoria
    ```

2. Crie e configure o arquivo `.env` (veja `.env.example` para referência):

    ```
    DATABASE_USER="user"
    DATABASE_PASSWORD="pass"
    DATABASE_HOST="localhost"
    DATABASE_PORT="5432"
    DATABASE_NAME="postgres"
    ```

3. Instale as dependências:
    ```sh
    pip install -r requirements.txt
    ```
