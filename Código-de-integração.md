## Código de integração

```Javascript
<script>
    (function(e,a,n,t,r){e[r]=e[r]||function(){(e[r].data=e[r].data||[]).push(arguments)};
     var s=a.createElement(n),c=a.getElementsByTagName(n)[0];s.async=1,
     s.src=t,c.parentNode.insertBefore(s,c)
     })(window,document,'script','//app.replay4.me/in.js','r4me');

    r4me('domain',window.document.domain || window.location.href );

    r4me('params',{
        'token':'o token de autenticação',
        'embed':'código embed_token da playlist (ou trilha)'
    });


    r4me('action','embed');
    
    // Onde você gostaria de exibir o conteúdo 
    // Utilize seletores jQuery
    r4me('options',{
        'target': '#conteudo'
    });
    
    // Eventos
    r4me('events.onload',function(playlistInfo){
        console.log(playlistInfo);
    });
</script>
```