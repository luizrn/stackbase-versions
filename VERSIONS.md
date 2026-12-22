# Stackbase · Versões por canal

O aplicativo Android compara o código instalado com o código publicado no seu canal. A atualização é obrigatória quando o código instalado é menor, inclusive nas versões de teste.

```json
{
  "schema": 1,
  "builds": {
    "web": {
      "production": { "version": "0.1.0", "commit": "e41d2bc34d466849cae67c9f8fbf3464ad42b5fa", "builtAt": "2026-12-22T15:50:18Z" }
    },
    "android": {
      "preview": {
        "version": "0.1.4",
        "versionCode": 5,
        "builtAt": "2026-12-22T15:43:52Z",
        "abi": "arm64-v8a",
        "sha256": "8a1879ef89c21c5fec3138e02986c27efdbea01a2705cd934202aedfd039face"
      }
    }
  },
  "web": {
    "source": "0.1.0",
    "staging": null,
    "production": { "version": "0.1.0", "commit": "e41d2bc34d466849cae67c9f8fbf3464ad42b5fa", "publishedAt": "2026-12-22T15:50:18Z" }
  },
  "android": {
    "preview": { "version": "0.1.3", "versionCode": 4, "url": null, "distribution": "Firebase App Distribution", "release": "61gcr9hq8vns8", "available": { "version": "0.1.4", "versionCode": 5, "release": "47if7tlmh0qe8" } },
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

O campo opcional `available` registra a prévia já distribuída quando a versão mínima permanece anterior.

Mantenha um único bloco JSON. Use códigos inteiros crescentes em cada canal Android. Em distribuição gradual, atualize o código somente quando a versão estiver acessível a todo o canal. Para corrigir uma publicação, distribua uma nova compilação com código superior.

O campo `url` aceita links HTTPS do Google Play ou do domínio oficial do aplicativo. Nunca publique chaves, tokens, credenciais, links temporários assinados ou dados de clientes.
