# Consultar ONR (Registro de Imoveis)

Consulta o mapa publico do registro de imoveis (ONR): imovel por identificador, imoveis no entorno de um ponto ou area e o cartorio competente por um ponto.

Cada chamada e uma consulta e cobra 1 credito, inclusive "nao encontrado" e resposta do cache. Fonte fora do ar volta `200` com `source_status.status` igual a `error` e nao cobra.

| Rota | Para que serve | Pagina |
|------|----------------|--------|
| `GET /api/consultar-onr-imovel` | Imovel por identificador | [Imovel](https://docs.fiscalapi.com.br/docs/onr/imovel) |
| `GET /api/consultar-onr-entorno` | Imoveis numa area | [Entorno](https://docs.fiscalapi.com.br/docs/onr/entorno) |
| `GET /api/consultar-onr-circunscricao` | Cartorio competente pelo ponto | [Circunscricao](https://docs.fiscalapi.com.br/docs/onr/circunscricao) |

## Imovel

**Endpoint:** `GET /api/consultar-onr-imovel`

| Parametro | Tipo | Obrigatorio | Descricao |
|-----------|------|-------------|-----------|
| `tipo` | string | Sim | `cnm`, `sigef-certificacao`, `snci-certificacao`, `ccir`, `rip`, `sncr`, `nome-imovel` (3 a 120 caracteres), `car` ou `cns-matricula` |
| `valor` | string | Sim, exceto em `cns-matricula` | O identificador |
| `cns` | string | So em `cns-matricula` | CNS do cartorio (6 digitos) |
| `matricula` | string | So em `cns-matricula` | Numero da matricula |

Cache de 24 h.

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar-onr-imovel?tipo=cns-matricula&cns=000000&matricula=12345" \
  -H "X-API-Key: sua_api_key_aqui"
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "cached": false,
  "source_status": { "status": "success" },
  "total": 1,
  "imoveis": [
    {
      "matricula": "12345",
      "cns": "000000",
      "cnm": null,
      "cartorio": "Registro de Imoveis Exemplo",
      "municipio": "Exemplo",
      "nome_imovel": "Sitio Exemplo",
      "situacao": "Ativa",
      "area_ha": 85.4,
      "perimetro_m": 3720.5,
      "origem": "registro",
      "parcela_sigef": null,
      "geometria": {
        "type": "Polygon",
        "coordinates": [[[-49.3634, -27.7116], [-49.3600, -27.7116], [-49.3600, -27.7090], [-49.3634, -27.7116]]]
      },
      "precisao_geometria": "completa"
    }
  ]
}
```

`origem` e `registro` (matricula georreferenciada) ou `sigef` (parcela SIGEF; `matricula` e `cns` ficam `null` quando ainda nao ha registro).

## Entorno

**Endpoint:** `GET /api/consultar-onr-entorno`

| Parametro | Tipo | Descricao |
|-----------|------|-----------|
| `lat` + `lng` | number | Ponto central, em graus, com `raio_m` (1 a 5.000 m, padrao 500) |
| `bbox` | string | `minx,miny,maxx,maxy` em graus (EPSG:4326) |
| `camadas` | string | `registro`, `sigef` ou `registro,sigef` (padrao) |
| `geometria_precisa` | boolean | Poligonal completa de cada matricula, so com ate 20 matriculas do registro na area (as parcelas SIGEF nao contam) |

Area ate 0,25 x 0,25 grau. Ate 500 imoveis por camada; `truncado: true` quando passou disso. A poligonal vem simplificada (cerca de 10 m, `precisao_geometria: aproximada_10m`); com `geometria_precisa=true` vem completa. Sem cache.

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar-onr-entorno?lat=-27.7116&lng=-49.3634&raio_m=500&camadas=registro,sigef" \
  -H "X-API-Key: sua_api_key_aqui"
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "source_status": { "status": "success" },
  "total": 1,
  "truncado": false,
  "imoveis": [
    {
      "matricula": "12345",
      "cns": "000000",
      "cartorio": "Registro de Imoveis Exemplo",
      "municipio": "Exemplo",
      "nome_imovel": "Sitio Exemplo",
      "area_ha": 85.4,
      "origem": "registro",
      "geometria": {
        "type": "Polygon",
        "coordinates": [[[-49.3634, -27.7116], [-49.3600, -27.7116], [-49.3600, -27.7090], [-49.3634, -27.7116]]]
      },
      "precisao_geometria": "aproximada_10m"
    }
  ]
}
```

## Circunscricao

**Endpoint:** `GET /api/consultar-onr-circunscricao`

| Parametro | Tipo | Obrigatorio | Descricao |
|-----------|------|-------------|-----------|
| `lat` | number | Sim | Latitude, em graus |
| `lng` | number | Sim | Longitude, em graus |

Devolve o cartorio de registro de imoveis com competencia sobre o ponto. `exata: false` indica o cartorio mais proximo, quando o ponto cai numa lacuna do mapa. Sem cache.

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar-onr-circunscricao?lat=-27.7116&lng=-49.3634" \
  -H "X-API-Key: sua_api_key_aqui"
```

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "consultado_em": "2026-11-30T10:15:00-03:00",
  "source_status": { "status": "success" },
  "circunscricoes": [
    {
      "cns": "000000",
      "cartorio": "Registro de Imoveis Exemplo",
      "uf": "SC",
      "comarca": "Exemplo",
      "abrangencia": "Municipio de Exemplo",
      "exata": true
    }
  ]
}
```

## Erros

O corpo do erro e `application/problem+json`: o codigo vem em `title` (por exemplo `"title": "PARAMETRO_INVALIDO"`), o texto em `detail` e tambem vem `status` e `request_id`. Veja [erros](../erros.md).

| HTTP | Codigo | Quando |
|------|--------|--------|
| 400 | `PARAMETRO_AUSENTE`, `PARAMETRO_INVALIDO`, `MODO_DE_BUSCA_INVALIDO`, `MODO_DE_BUSCA_CONFLITANTE`, `RECORTE_INVALIDO`, `GEOMETRIA_PRECISA_LIMITE` | Entrada invalida (`GEOMETRIA_PRECISA_LIMITE`: mais de 20 matriculas do registro com `geometria_precisa=true`) |
| 402 | `LIMITE_ATINGIDO` | Saldo nao cobre a consulta |
| 403 | `PRODUTO_NAO_LIBERADO` | Consulta ainda nao liberada para a conta |
| 429 | `CONSULTAS_SIMULTANEAS` | Mais de 2 consultas desta conta ao mesmo tempo |
| 503 | `FONTE_OCUPADA` | Fonte ocupada: no maximo uma nova tentativa, respeitando `Retry-After` |

## Caso de Uso

- **Due diligence imobiliaria**: Achar a matricula e o cartorio de um imovel rural
- **Credito rural**: Confirmar a poligonal registrada da garantia
- **Cruzamento com o CAR**: Comparar o mapa do registro com o imovel declarado no CAR
