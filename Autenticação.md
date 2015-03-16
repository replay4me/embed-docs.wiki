## Autenticação Embed

Para autenticar na aplicação e capturar as credenciais necessárias para autenticar um usuário (via embed), utilize 

```
http://api.replay4.me/embed/access_token_request
```

## Informações

|  |  |
| --- | ---- |
| Tipo de Resposta | JSON |
| Requer autenticação | Sim |
| Limite de requisições | Não |

## Parâmetros




## Exemplo

```php
define('CLIENT_ID',9999); // seu client id
define('CLIENT_SECRET', 'seu client secret');
define('DOMAIN','api.replay4.me');

$ch = curl_init('http://'.DOMAIN.'/embed/access_token/request');
curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HEADER => false,
    CURLOPT_POSTFIELDS => http_build_query([
        'client_id' => CLIENT_ID,
        'client_secret' => CLIENT_SECRET,
        'email' => 'emaildousuariocomacesso@dominio.com.br',
        'name' => 'Nome do Usuário'
    ])
]);

$response = curl_exec($ch);

curl_close($ch);

$credentials = json_decode($response); // Token para autenticação
```