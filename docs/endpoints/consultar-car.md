# Consultar CAR (Cadastro Ambiental Rural)

Consulta imoveis do CAR (SFB/SICAR) pelo codigo de inscricao: dados do imovel e poligono, imoveis no entorno, demonstrativo, matriculas e leitura do recibo de inscricao. Nenhuma rota devolve dados do proprietario.

Cada chamada e uma consulta e cobra 1 credito, inclusive "nao encontrado" e resposta do cache. Fonte fora do ar volta `200` com `source_status.status` igual a `error` e nao cobra.

| Rota | Para que serve | Pagina |
|------|----------------|--------|
| `GET /api/consultar-car-imovel` | Imovel pelo codigo, com poligono | [Imovel](https://docs.fiscalapi.com.br/docs/car/imovel) |
| `GET /api/consultar-car-entorno` | Imoveis numa area (codigo, ponto ou bbox) | [Entorno](https://docs.fiscalapi.com.br/docs/car/entorno) |
| `POST /api/consultar-car-entorno` | Imoveis que cruzam um poligono | [Entorno](https://docs.fiscalapi.com.br/docs/car/entorno) |
| `GET /api/consultar-car-demonstrativo` | Demonstrativo: situacao, areas e restricoes | [Demonstrativo](https://docs.fiscalapi.com.br/docs/car/demonstrativo) |
| `GET /api/consultar-car-matriculas` | Matriculas ligadas ao imovel | [Matriculas](https://docs.fiscalapi.com.br/docs/car/matriculas) |
| `POST /api/ler-recibo-car` | Le o recibo de inscricao (PDF) | [Recibo](https://docs.fiscalapi.com.br/docs/car/recibo) |

O codigo do CAR e aceito com ou sem pontos. Nos exemplos: `SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12`.

## Imovel

**Endpoint:** `GET /api/consultar-car-imovel`

| Parametro | Tipo | Obrigatorio | Descricao |
|-----------|------|-------------|-----------|
| `codigo` | string | Sim | Codigo do CAR |
| `force_fresh` | boolean | Nao | `true` ignora o cache (24 h) e le de novo |

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar-car-imovel?codigo=SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12" \
  -H "X-API-Key: sua_api_key_aqui"
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "cached": false,
  "source_status": { "status": "success" },
  "encontrado": true,
  "imovel": {
    "codigo": "SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12",
    "status": "AT",
    "condicao": "Em analise",
    "tipo": "IRU",
    "area_ha": 85.4,
    "modulos_fiscais": 4.27,
    "uf": "SC",
    "municipio": "Exemplo",
    "data_cadastro": "2015-03-12",
    "vertices": 4,
    "geometria": {
      "type": "Polygon",
      "coordinates": [[[-49.3634, -27.7116], [-49.3600, -27.7116], [-49.3600, -27.7090], [-49.3634, -27.7116]]]
    },
    "referencia": false
  }
}
```

`encontrado` e `false` so quando a fonte respondeu que o codigo nao existe. Com a fonte fora do ar, `encontrado` e `null` e `source_status` explica: confira `source_status` antes de concluir que nao ha cadastro.

## Entorno

**Endpoints:** `GET /api/consultar-car-entorno` e `POST /api/consultar-car-entorno`

Use **um** modo de busca por chamada:

| Parametro (GET) | Tipo | Descricao |
|-----------------|------|-----------|
| `codigo` | string | Entorno de um CAR, com `raio_m` em volta do poligono (0 a 5.000 m, padrao 500). O proprio CAR volta com `referencia: true` |
| `lat` + `lng` | number | Ponto central, em graus, com `raio_m` (1 a 5.000 m, padrao 500) |
| `bbox` | string | `minx,miny,maxx,maxy` em graus (EPSG:4326) |
| `limite` | integer | Imoveis por pagina, de 1 a 1.000 (padrao 200) |
| `pagina` | integer | Pagina, de 1 a 50 |
| `geometria_saida` | string | `completa` (padrao) ou `nenhuma`, que omite os poligonos |

A area de `lat` + `lng` ou `bbox` vai ate 0,25 x 0,25 grau depois do raio. Em area de divisa, o `limite` e dividido entre os estados e `tem_mais: true` diz que algum estado tem mais imoveis. No modo por codigo, o CAR de referencia abre a pagina 1 (que pode ter limite + 1 itens) e nao se repete nas paginas seguintes. Sem cache.

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar-car-entorno?lat=-27.7116&lng=-49.3634&raio_m=500&limite=200&geometria_saida=nenhuma" \
  -H "X-API-Key: sua_api_key_aqui"
```

### Por poligono (POST)

O corpo e JSON, com o poligono em `geometria` (GeoJSON `Polygon` ou `MultiPolygon`, ate 5.000 vertices, corpo ate 1 MB). Campos opcionais: `buffer_m` (0 a 5.000), `limite`, `pagina` e `geometria_saida`.

```bash
curl -X POST "https://api.fiscalapi.com.br/api/consultar-car-entorno" \
  -H "X-API-Key: sua_api_key_aqui" \
  -H "Content-Type: application/json" \
  -d '{
    "geometria": {
      "type": "Polygon",
      "coordinates": [[[-49.3634, -27.7116], [-49.3600, -27.7116], [-49.3600, -27.7090], [-49.3634, -27.7116]]]
    },
    "buffer_m": 100,
    "geometria_saida": "nenhuma"
  }'
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "source_status": { "status": "success" },
  "encontrado": true,
  "recorte": [-49.3645, -27.7127, -49.3589, -27.7079],
  "pagina": 1,
  "tem_mais": false,
  "imoveis": [
    {
      "codigo": "SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12",
      "status": "AT",
      "condicao": "Em analise",
      "tipo": "IRU",
      "area_ha": 85.4,
      "modulos_fiscais": 4.27,
      "uf": "SC",
      "municipio": "Exemplo",
      "vertices": null,
      "geometria": null,
      "referencia": false
    }
  ]
}
```

Com `geometria_saida=nenhuma`, `geometria` e `vertices` vem `null` (menos quando a busca e por poligono). Cada pagina e uma consulta.

## Demonstrativo

**Endpoint:** `GET /api/consultar-car-demonstrativo`

| Parametro | Tipo | Obrigatorio | Descricao |
|-----------|------|-------------|-----------|
| `codigo` | string | Sim | Codigo do CAR |
| `force_fresh` | boolean | Nao | So le de novo se o dado do cache tiver mais de 6 h |

Ate 10 consultas por minuto e teto diario por conta. Ao atingir o teto, a API responde `429` com `LIMITE_DIARIO_DEMONSTRATIVO`: tente de novo no dia seguinte. Nao repita o pedido em erro `5xx` sem necessidade, cada tentativa e uma consulta.

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar-car-demonstrativo?codigo=SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12" \
  -H "X-API-Key: sua_api_key_aqui"
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "cached": false,
  "source_status": { "status": "success" },
  "encontrado": true,
  "demonstrativo": {
    "codigo": "SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12",
    "status": "AT",
    "condicao": "Em analise",
    "data_registro": "2015-03-12",
    "data_retificacao": null,
    "data_analise": null,
    "houve_retificacao": false,
    "aderiu_pra": false,
    "modulos_fiscais": 4.27,
    "area_ha": 85.4,
    "centroide": { "lng": -49.3617, "lat": -27.7103 },
    "municipio": "Exemplo",
    "uf": "SC",
    "areas": {
      "area_app": 6.1,
      "area_vegetacao_nativa": 31.2,
      "area_uso_consolidado": 40.0,
      "area_rl_declarada": 17.1,
      "area_sobreposicao_outros_imoveis": 0.0
    },
    "restricoes": [
      { "descricao": "Exemplo de restricao", "data": "2020-05-10" }
    ],
    "tem_ti": false,
    "tem_tq": false
  }
}
```

`areas` traz as areas declaradas em hectares (APP, reserva legal, vegetacao nativa, uso consolidado, sobreposicoes e outras); os campos sem valor vem `null`.

## Matriculas

**Endpoint:** `GET /api/consultar-car-matriculas`

| Parametro | Tipo | Obrigatorio | Descricao |
|-----------|------|-------------|-----------|
| `codigo` | string | Sim | Codigo do CAR |
| `force_fresh` | boolean | Nao | Ignora o cache e refaz o cruzamento |

Nenhuma das duas listas e a matricula declarada no CAR: essa so consta no recibo do proprietario, que voce le em [`/api/ler-recibo-car`](#recibo).

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar-car-matriculas?codigo=SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12" \
  -H "X-API-Key: sua_api_key_aqui"
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "cached": false,
  "source_status": { "status": "success" },
  "codigo_car": "SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12",
  "encontrado": true,
  "vinculadas": [
    {
      "matricula": "12345",
      "cns": "000000",
      "cartorio": "Registro de Imoveis Exemplo",
      "cnm": null,
      "origem": "registro",
      "tipo": "vinculada_no_registro",
      "fracao_do_car": 0.98,
      "fracao_da_matricula": 0.97,
      "parcela_sigef": null
    }
  ],
  "sobreposicao": [],
  "sobreposicao_truncada": false,
  "aviso": "Sobreposição registral indica matrículas cuja poligonal publicada cruza o CAR. Não é a matrícula declarada no CAR, que só consta no recibo do proprietário. Use /api/ler-recibo-car para ler o recibo."
}
```

| Campo | Descricao |
|-------|-----------|
| `vinculadas` | Matriculas vinculadas ao CAR pelo Registro de Imoveis (`tipo: vinculada_no_registro`). As fracoes ficam em 0 quando a matricula nao tem poligono |
| `sobreposicao` | Matriculas cuja poligonal publicada cruza o CAR em pelo menos 5% (de qualquer um dos lados), ate 20, com a fracao de cada lado (`tipo: sobreposicao_registral`) |
| `fracao_do_car` | Parte do imovel do CAR coberta pela matricula (0 a 1) |
| `fracao_da_matricula` | Parte da matricula dentro do imovel do CAR (0 a 1) |
| `sobreposicao_truncada` | `true` quando a lista de sobreposicao foi cortada |

## Recibo

**Endpoint:** `POST /api/ler-recibo-car`

Le o recibo de inscricao do imovel no CAR. O PDF vai como **corpo cru**, com `Content-Type: application/pdf`, ate 5 MB e 10 paginas. O bloco do proprietario nao e lido nem devolvido, e o arquivo nao e guardado. O codigo, o nome do imovel e a area sao conferidos com a base do CAR.

Arquivo que nao e recibo do CAR volta `422` e nao cobra. `413` para arquivo acima de 5 MB e `415` para o que nao e PDF. `503` com `RECIBO_OCUPADO` quer dizer muitas leituras ao mesmo tempo: tente de novo em instantes, sem cobranca.

```bash
curl -X POST "https://api.fiscalapi.com.br/api/ler-recibo-car" \
  -H "X-API-Key: sua_api_key_aqui" \
  -H "Content-Type: application/pdf" \
  --data-binary @recibo.pdf
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "source_status": { "status": "success" },
  "codigo_car": "SC-4200705-AB12AB12AB12AB12AB12AB12AB12AB12",
  "nome_imovel": "Sitio Exemplo",
  "municipio": "Exemplo",
  "uf": "SC",
  "area_ha": 85.4,
  "modulos_fiscais": 4.27,
  "data_cadastro": "2015-03-12",
  "matriculas": [
    {
      "numero": "12.345",
      "numero_normalizado": "12345",
      "data": null,
      "livro": null,
      "folha": null,
      "municipio_cartorio": "Exemplo"
    }
  ],
  "conferencia": {
    "car_na_base": true,
    "area_confere": true,
    "status_na_base": "AT"
  }
}
```

`matriculas` sao as **declaradas** no recibo, como impressas. `conferencia.car_na_base` e `null` quando a base do CAR nao respondeu e nao deu para conferir.

## Erros

O corpo do erro e `application/problem+json`: o codigo vem em `title` (por exemplo `"title": "CODIGO_CAR_INVALIDO"`), o texto em `detail` e tambem vem `status` e `request_id`. Veja [erros](../erros.md).

| HTTP | Codigo | Quando |
|------|--------|--------|
| 400 | `CODIGO_CAR_INVALIDO`, `PARAMETRO_AUSENTE`, `PARAMETRO_INVALIDO`, `MODO_DE_BUSCA_INVALIDO`, `MODO_DE_BUSCA_CONFLITANTE`, `RECORTE_INVALIDO`, `GEOMETRIA_INVALIDA`, `JSON_INVALIDO` | Entrada invalida |
| 402 | `LIMITE_ATINGIDO` | Saldo nao cobre a consulta |
| 403 | `PRODUTO_NAO_LIBERADO` | Consulta ainda nao liberada para a conta |
| 413 / 415 | `CORPO_GRANDE`, `ARQUIVO_GRANDE`, `ARQUIVO_NAO_PDF` | Corpo acima de 1 MB (entorno) ou recibo acima de 5 MB / que nao e PDF |
| 422 | `RECIBO_INVALIDO`, `IMOVEL_GRANDE_DEMAIS` | Arquivo que nao e recibo do CAR; imovel de referencia grande demais |
| 429 | `CONSULTAS_SIMULTANEAS`, `LIMITE_DIARIO_DEMONSTRATIVO` | Mais de 2 consultas desta conta ao mesmo tempo; teto diario do demonstrativo |
| 503 | `FONTE_OCUPADA`, `RECIBO_OCUPADO` | Fonte ocupada; muitas leituras de recibo ao mesmo tempo |

Nao repita automaticamente um `429` com `CONSULTAS_SIMULTANEAS` ou `LIMITE_DIARIO_*`. Em `503`, no maximo uma nova tentativa, respeitando `Retry-After`.

## Caso de Uso

- **Credito rural**: Conferir o imovel da garantia no CAR e as areas declaradas
- **Compliance socioambiental**: Verificar restricoes e sobreposicoes do imovel
- **Triagem de fornecedores**: Ler o recibo e cruzar o codigo com a base do CAR
