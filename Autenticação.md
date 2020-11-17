
## Autenticação da API

A presente API utiliza-se do Método [OAuth](https://en.wikipedia.org/wiki/OAuth) para autenticação dos acessos. Logo, é necessário realizar um cadastro inicialmente, gerando um login e uma senha. Em seguida, é necessário fazer a requisição de um token que poderá ser utilizado por 30 minutos. Este token é gerado pelo método [Flask_jwt](https://pythonhosted.org/Flask-JWT/). 

Os tokens são necessários para o acesso dos métodos que geram a classificação dos temas("https://api-ouvidoria.herokuapp.com/ouvidoria") e subtemas("https://api-ouvidoria.herokuapp.com/ouvidoria/temas").

### Cadastro

```
reg_url = "https://api-ouvidoria.herokuapp.com/register"

payload = '{
    "username":<your-username>,
    "password":<your-password>,
    "acesso":2}'

headers = {'Content-Type': 'application/json'}

response = requests.request("POST", reg_url, headers=headers, data = payload)

print(response.text.encode('utf8'))

```



### Solicitação do token
```

token_url = "https://api-ouvidoria.herokuapp.com/auth"

payload = '{"username":<your-username> ,"password":<your-password>}'

response = requests.request("POST", token_url, headers=headers, data = payload)

print(response.text.encode('utf8'))

```