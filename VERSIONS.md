# Stackbase · Versões por canal

O aplicativo Android compara o código instalado com o código publicado no seu canal. A atualização é obrigatória quando o código instalado é menor, inclusive nas versões de teste.

```json
{
  "schema": 1,
  "web": {
    "source": "0.1.0",
    "staging": null,
    "production": null
  },
  "android": {
    "preview": { "version": "0.1.1", "versionCode": 2, "url": null },
    "internal": null,
    "closed": null,
    "open": null,
    "production": null
  },
  "ios": {
    "testflight": null,
    "production": null
  }
}
```

| Canal | Distribuição |
| --- | --- |
| preview | APK de teste entregue diretamente pela equipe |
| internal | Teste interno da Google Play |
| closed | Teste fechado da Google Play |
| open | Teste aberto da Google Play |
| production | Versão pública da plataforma |
| staging | Homologação web |
| source | Versão declarada no código web |
| testflight | Teste iOS |

Um canal nulo ainda não tem versão confirmada. A prévia indica a versão de teste definida para a próxima distribuição direta. Sem link público, solicite o instalador à equipe.

## Publicação

Mantenha um único bloco JSON. Use códigos inteiros crescentes em cada canal Android. Em distribuição gradual, atualize o código somente quando a versão estiver acessível a todo o canal. Para corrigir uma publicação, distribua uma nova compilação com código superior.

O campo `url` aceita links HTTPS do Google Play ou do domínio oficial do aplicativo. Nunca publique chaves, tokens, credenciais, links temporários assinados ou dados de clientes.
