## Como Exibir o conteúdo

Após autenticar, utilize o token gerado e o código "embed_token" da playlist para exibir o conteúdo na sua plataforma.


## Código de integração

```Javascript
(function(e,a,n,t,r){e[r]=e[r]||function(){(e[r].data=e[r].data||[]).push(arguments)};
 var s=a.createElement(n),c=a.getElementsByTagName(n)[0];s.async=1,
 s.src=t,c.parentNode.insertBefore(s,c)
 })(window,document,'script','//app.replay4.me/in.js','r4me');

r4me('domain',window.document.domain || window.location.href );

r4me('params',{
    'token':'o token de autenticação', // TOKEN Gerado via autenticação
    'embed':'código embed_token da playlist (ou trilha)' // Embed Token da playlist que será exibida
});


r4me('action','embed');

// Onde você gostaria de exibir o conteúdo ?
// Utilize seletores jQuery
r4me('options',{
    'target': '#conteudo'
});

// Eventos
r4me('events.onload',function(playlistInfo){
    console.log(playlistInfo);
});
```


## Exemplo (HTML)

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>Minha página</title>
</head>
<body>

    <div class="content">
        <div class="content">
            <!-- conteúdo será exibido aqui -->
        </div>
    </div>

    <script>
        (function(e,a,n,t,r){e[r]=e[r]||function(){(e[r].data=e[r].data||[]).push(arguments)};
         var s=a.createElement(n),c=a.getElementsByTagName(n)[0];s.async=1,
         s.src=t,c.parentNode.insertBefore(s,c)
         })(window,document,'script','//app.replay4.me/in.js','r4me');

        r4me('domain',window.document.domain || window.location.href );

        r4me('params',{
            'token':'o token de autenticação', // TOKEN Gerado via autenticação
            'embed':'código embed_token da playlist (ou trilha)' // Embed Token da playlist que será exibida
        });


        r4me('action','embed');

        // Onde você gostaria de exibir o conteúdo ?
        // Utilize seletores jQuery
        r4me('options',{
            'target': '.content'
        });

        // Eventos
        r4me('events.onload',function(playlistInfo){
            console.log(playlistInfo);
        });
    </script>

</body>
</html>
```