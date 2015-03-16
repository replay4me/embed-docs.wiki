## Como listar módulos

Exibe todos os módulos cadastrados na empresa

```
http://api.replay4.me/embed/modules
```

## Informações

<table>
    <tbody>
        <tr>
            <td>Tipo</td>
            <td>GET</td>
        </tr>
        <tr>
            <td>Formato</td>
            <td>JSON</td>
        </tr>
        <tr>
            <td>Requer autenticação</td>
            <td>Sim</td>
        </tr>
        <tr>
            <td>Limite de requisições</td>
            <td>Não</td>
        </tr>
        <tr>
            <td valign="top">Respostas</td>
            <td>
                <table>
                    <thead>
                        <tr>
                            <th>Código</th>
                            <th></th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>200</td>
                            <td>OK</td>
                        </tr>
                        <tr>
                            <td>400</td>
                            <td>Request inválido</td>
                        </tr>
                        <tr>
                            <td>403</td>
                            <td>Acesso negado</td>
                        </tr>
                    </tbody>
                </table>
            </td>
        </tr>
    </tbody>
</table>

## Parâmetros

<table>
    <tbody>
        <tr>
            <td valign="top"><strong>client_id</strong></td>
            <td>
                <table>
                    <tr>
                        <td>Descrição</td>
                        <td>ID do cliente</td>
                    </tr>
                    <tr>
                        <td>Obrigatório</td>
                        <td>Sim</td>
                    </tr>
                </table>
            </td>
        </tr>
        <tr>
            <td valign="top"><strong>client_secret</strong></td>
            <td>
                <table>
                    <tr>
                        <td>Descrição</td>
                        <td>Token para autenticar usuário</td>
                    </tr>
                    <tr>
                        <td>Obrigatório</td>
                        <td>Sim</td>
                    </tr>
                </table>
            </td>
        </tr>
    </tbody>
</table>

## Resposta

```json
{
    "meta": {
        "code": 200,
        "msg": "OK"
    },
    "data": {
        "modules": [
            {
                "id": "21",
                "title": "Planejamento ABC",
                "menu_order": "1",
                "updated_at": "2014-12-05 13:37:46",
                "created_at": "2014-12-05 13:37:46"
            },
            {
                "id": "30",
                "title": "Atas de Reunião DEF",
                "menu_order": "2",
                "updated_at": "2014-12-22 16:42:46",
                "created_at": "2014-12-22 16:42:46"
            }
        ]
    }
}
```



## Exemplo de código (PHP)

```php
<?php
$ch = curl_init('http://api.replay4.me/embed/modules');
curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HEADER => false,
    CURLOPT_POSTFIELDS => http_build_query([
        'client_id' => 1235, // seu client_id
        'client_secret' => 'asdfgasdfgasdfg', // seu client_secret
    ])
]);

$response = curl_exec($ch);

curl_close($ch);

$modules = json_decode($response);
```