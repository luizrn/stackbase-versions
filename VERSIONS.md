# Stackbase · Versões por canal

O aplicativo Android compara o código instalado com o código publicado no seu canal. A atualização é obrigatória quando o código instalado é menor, inclusive nas versões de teste.

```json
{
  "schema": 1,
  "builds": {
    "web": {
      "production": { "version": "0.1.0", "commit": "05a5dce42843f5ab1bce7f68380d847a30dfcf8f", "builtAt": "2026-12-22T02:21:25Z" }
    },
    "android": {
      "preview": {
        "version": "0.1.2",
        "versionCode": 3,
        "builtAt": "2026-12-22T02:35:09Z",
        "abi": "arm64-v8a",
        "sha256": "c878f2f9df2761163159b60c4ab047847f84bd2e1f227c727dc3e6151d755d4c"
      }
    }
  },
  "web": {
    "source": "0.1.0",
    "staging": null,
    "production": { "version": "0.1.0", "commit": "05a5dce42843f5ab1bce7f68380d847a30dfcf8f", "publishedAt": "2026-12-22T02:21:25Z" }
  },
  "android": {
    "preview": { "version": "0.1.2", "versionCode": 3, "url": null, "distribution": "Firebase App Distribution", "release": "6ipfc8ovt2970" },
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

Um canal nulo ainda não tem versão confirmada. A prévia indica a versão de teste para distribuição direta. Sem link público, solicite o instalador à equipe.

## Publicação

Atualize este arquivo a cada build concluída e a cada nova publicação, inclusive em teste e homologação. Em `builds`, registre a última compilação verificada de cada plataforma e canal, com versão, data UTC e identificador do artefato. Esse registro não exige atualização dos aparelhos. Os canais de distribuição na raiz do JSON indicam as versões disponíveis e determinam o bloqueio.

Mantenha um único bloco JSON. Use códigos inteiros crescentes em cada canal Android. Em distribuição gradual, atualize o código somente quando a versão estiver acessível a todo o canal. Para corrigir uma publicação, distribua uma nova compilação com código superior.

O campo `url` aceita links HTTPS do Google Play ou do domínio oficial do aplicativo. Nunca publique chaves, tokens, credenciais, links temporários assinados ou dados de clientes.
