## Analise da API

 #### URL da documentação: 

* https://api.nasa.gov/

 #### URl de acesso da API:

* https://api.nasa.gov/planetary/apod

 #### Métodos e dados de autenticação:

  * Método: GET

  * Autenticação: precisa de API Key

  * Exemplo de chamada: https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY

 #### Métodos disponíveis (endpoints):

  * /planetary/apod: Retorna a imagem do dia

  * /planetary/apod?date=YYYY-MM-DD: Retorna imagem de uma data específica

 #### Atributos/parâmetros solicitados por cada método:

  * api_key
    * Tipo: string 
    * Descrição: Chave de autenticação

  * date 
    * Tipo: string 
    * Descrição: Data desejada (YYYY-MM-DD)

 #### Dados retornados (dicionário de dados):

  * Date
    * Tipo: string 
    * Descrição: Data da imagem

  * Title
    * Tipo: string 
    * Descrição: Título da imagem

  * Explanation
    * Tipo: string 
    * Descrição: Descrição da imagem

  * URL
    * Tipo: string 
    * Descrição: Link da imagem