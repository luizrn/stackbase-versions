# Stackbase · Versões por canal

O aplicativo Android compara o código instalado com o código publicado no seu canal. A atualização é obrigatória quando o código instalado é menor, inclusive nas versões de teste.

```json
{
  "schema": 1,
  "builds": {
    "web": {
      "build20261230_0907": { "version": "0.1.0", "commit": "f5813cde32eb676ea7bf90dbcb0ff6ef1a7fd1cc", "builtAt": "2026-12-30T09:07:18Z", "artifact": "f5813cde32eb676ea7bf90dbcb0ff6ef1a7fd1cc" },
      "build20261230_0949": { "version": "0.1.0", "commit": "dbb3f2d6709ba52092d568d9808192bd2680f15f", "builtAt": "2026-12-30T09:49:09Z", "artifact": "dbb3f2d6709ba52092d568d9808192bd2680f15f" },
      "build20261231_1257": { "version": "0.1.0", "commit": "11da94899e62be0b777ed982c38f0fc15b01fccf", "builtAt": "2026-12-31T12:57:39Z", "artifact": "11da94899e62be0b777ed982c38f0fc15b01fccf" },
      "build20261231_1723": { "version": "0.1.0", "commit": "f00a81d43be1f59d877180c4fe092babea848169", "builtAt": "2026-12-31T17:23:35Z", "artifact": "f00a81d43be1f59d877180c4fe092babea848169" },
      "production": { "version": "0.1.0", "commit": "f00a81d43be1f59d877180c4fe092babea848169", "builtAt": "2026-12-31T17:23:35Z", "artifact": "f00a81d43be1f59d877180c4fe092babea848169" }
    },
    "android": {
      "previewBuild6": {
        "version": "0.1.5",
        "versionCode": 6,
        "builtAt": "2026-12-28T23:42:57Z",
        "abi": "arm64-v8a",
        "sha256": "76e65716b50238d95b132826ad14cd5e740b2211aead96bd1359c3a02ad06842",
        "runnerValidation": {
          "status": "validated",
          "packageName": "br.com.stackbase.mobile.preview",
          "artifact": "stackbase-preview-build6.apk",
          "sourceRevision": "c5e02ff"
        },
        "distribution": "Firebase App Distribution",
        "release": "34u4q2q1vvct8"
      },
      "preview": {
        "version": "0.1.5",
        "versionCode": 6,
        "builtAt": "2026-12-29T01:06:22Z",
        "abi": "arm64-v8a",
        "sha256": "76e65716b50238d95b132826ad14cd5e740b2211aead96bd1359c3a02ad06842",
        "runnerValidation": {
          "sourceRevision": "be9dd01ddcaaac67997c5718deb05ea9f82c65ad",
          "builtAt": "2026-12-22T21:32:45Z",
          "artifact": "stackbase-preview-be9dd01ddcaa-20261222T213245Z.apk",
          "sha256": "571908341be9b9925fb7c7af71806443548097606b20e941bdbada8b34034185",
          "status": "validated"
        }
      }
      ,"previewRebuild20261229": {
        "version": "0.1.5",
        "versionCode": 6,
        "builtAt": "2026-12-29T10:17:48Z",
        "abi": "arm64-v8a",
        "sha256": "4b63dffc37d3d70569d4667bc7be03bbef528b4c18112cc64238598c87faf3a8",
        "runnerValidation": {
          "status": "validated",
          "packageName": "br.com.stackbase.mobile.preview",
          "artifact": "stackbase-preview-be9dd01ddcaa-20261229T101748Z.apk",
          "sourceRevision": "346d3bd"
        },
        "distribution": "Firebase App Distribution",
        "release": "34u4q2q1vvct8"
      },
      "previewRebuild20261229_1541": {
        "version": "0.1.5",
        "versionCode": 6,
        "builtAt": "2026-12-29T15:41:18Z",
        "abi": "arm64-v8a",
        "sha256": "ac9ba9a74b8148db1ad69b560ef12ed46746fe15d9db6c1262f7a20b6d226c7f",
        "runnerValidation": {
          "status": "validated",
          "packageName": "br.com.stackbase.mobile.preview",
          "artifact": "stackbase-preview-be9dd01ddcaa-20261229T154118Z.apk",
          "sourceRevision": "be9dd01ddcaaac67997c5718deb05ea9f82c65ad"
        },
        "distribution": "Firebase App Distribution",
        "release": "5f0idirfr6qg8"
      },
      "previewRebuild20261229_1648": {
        "version": "0.1.5",
        "versionCode": 6,
        "builtAt": "2026-12-29T16:48:48Z",
        "abi": "arm64-v8a",
        "sha256": "46c1c19a991dda87562ffa6995534895d1e5832e64da63bf79b01f67aaa03d1c",
        "runnerValidation": {
          "status": "validated",
          "packageName": "br.com.stackbase.mobile.preview",
          "artifact": "stackbase-preview-346d3bdf8f36-20261229T164848Z.apk",
          "sourceRevision": "346d3bdf8f362b173decf1b1e2525e67f237f0be"
        },
        "distribution": "Firebase App Distribution",
        "release": "5nduj0l351ifo"
      },
      "localPreview20261230_0337": {
        "version": "0.1.5",
        "versionCode": 6,
        "builtAt": "2026-12-30T03:37:06Z",
        "abi": "arm64-v8a",
        "sha256": "807FBBEA23412D26E90260278E94BA29321AAE588E1852C063FEC3FED9CA5CCB",
        "runnerValidation": {
          "status": "built_locally",
          "packageName": "br.com.stackbase.mobile.preview",
          "artifact": "D:/z/android/app/build/outputs/apk/preview/app-preview.apk",
          "sourceRevision": "working-tree"
        },
        "distribution": "local preview"
      }
    }
  },
  "web": {
    "source": "0.1.0",
    "staging": null,
    "production": { "version": "0.1.0", "commit": "f00a81d43be1f59d877180c4fe092babea848169", "publishedAt": "2026-12-31T17:23:35Z" }
  },
  "android": {
    "preview": { "version": "0.1.5", "versionCode": 6, "url": "https://appdistribution.firebase.google.com/testerapps/1:516198446409:android:e9223182b7d7cc82689698/releases/5nduj0l351ifo", "distribution": "Firebase App Distribution", "release": "5nduj0l351ifo" },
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
