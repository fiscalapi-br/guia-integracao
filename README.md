# FiscalAPI — API de Consulta Fiscal para o Brasil

[![Site](https://img.shields.io/badge/site-fiscalapi.com.br-blue)](https://fiscalapi.com.br)
[![Docs](https://img.shields.io/badge/docs-docs.fiscalapi.com.br-green)](https://docs.fiscalapi.com.br)
[![Status](https://img.shields.io/badge/status-production-brightgreen)]()

**API REST para consulta automatizada de Inscricao Estadual, CNPJ, CND Estadual e imoveis rurais (CNIR/CAFIR) em todos os 27 estados brasileiros.**

Ideal para ERPs, plataformas de emissao de NF-e, sistemas contabeis, agritechs e qualquer aplicacao que precise validar dados fiscais de produtores rurais.

---

## Por que usar a FiscalAPI?

| Problema | Solucao FiscalAPI |
|----------|-------------------|
| Cada SEFAZ tem um portal diferente | Uma unica API padronizada para todos os estados |
| Portais exigem etapas manuais e certificado digital | A API faz a consulta e devolve JSON padronizado |
| Consulta manual, uma UF por vez | Consulta simultanea em todos os 27 estados |

## Endpoints Disponiveis

| Endpoint | Descrição | Docs |
|----------|-----------|------|
| `GET /api/consultar` | [Inscrição estadual](https://fiscalapi.com.br/consulta-inscricao-estadual/) por UF (CPF, CNPJ ou IE) | [Guia](docs/endpoints/consultar-ie.md) · [Documentação](https://docs.fiscalapi.com.br/docs/consulta-ie/consultar-ie) |
| `GET /api/consultar-ie-todos` | Inscrição estadual em todos os estados | [Guia](docs/endpoints/consultar-ie-todos.md) · [Documentação](https://docs.fiscalapi.com.br/docs/consulta-ie/consultar-ie-todos) |
| `GET /api/consultar-cnpj` | [CNPJ na Receita Federal](https://fiscalapi.com.br/consulta-cnpj/), com o [regime tributário](https://fiscalapi.com.br/consulta-regime-tributario-cnpj/) | [Guia](docs/endpoints/consultar-cnpj.md) · [Documentação](https://docs.fiscalapi.com.br/docs/enriquecimento/consultar-cnpj) |
| `GET /api/consultar-simples-nacional` | Situação no [Simples Nacional](https://fiscalapi.com.br/consulta-simples-nacional/) e SIMEI | [Guia](docs/endpoints/consultar-simples-nacional.md) · [Documentação](https://docs.fiscalapi.com.br/docs/enriquecimento/consultar-simples-nacional) |
| `GET /api/consultar-cnd` | [CND estadual](https://fiscalapi.com.br/cnd-estadual/) (ICMS) por UF | [Guia](docs/endpoints/consultar-cnd.md) · [Documentação](https://docs.fiscalapi.com.br/docs/cnd/consultar-cnd) |
| `GET /api/consultar-cnd-todos` | CND estadual em todos os estados | [Guia](docs/endpoints/consultar-cnd-todos.md) · [Documentação](https://docs.fiscalapi.com.br/docs/cnd/consultar-cnd-todos) |
| `GET /api/consultar-cnd-federal` | [CND Federal](https://fiscalapi.com.br/cnd-federal/) (Receita Federal + PGFN) | [Documentação](https://docs.fiscalapi.com.br/docs/certidoes-federais/consultar-cnd-federal) |
| `GET /api/consultar-cndt` | [CNDT](https://fiscalapi.com.br/cndt/) trabalhista (TST) | [Documentação](https://docs.fiscalapi.com.br/docs/certidoes-federais/consultar-cndt) |
| `GET /api/consultar-crf-fgts` | [CRF/FGTS](https://fiscalapi.com.br/crf-fgts/) (Caixa) | [Documentação](https://docs.fiscalapi.com.br/docs/certidoes-federais/consultar-crf-fgts) |
| `GET /api/certidoes-todas` | [Todas as certidões](https://fiscalapi.com.br/certidoes/) (estaduais + federais) de uma vez | [Documentação](https://docs.fiscalapi.com.br/docs/certidoes-federais/certidoes-todas) |
| `POST /api/consultar-nfe-xml` | [XML completo da NF-e](https://fiscalapi.com.br/nfe-por-chave/) (nfeProc) pela chave de acesso, com o seu certificado A1 | [Documentação](https://docs.fiscalapi.com.br/docs/nfe/consultar-nfe-chave) |
| `POST /api/consultar-nfe-xml-sem-certificado` | [XML da NF-e sem certificado](https://fiscalapi.com.br/xml-nfe-sem-certificado/) (modelo 55), só com a chave de acesso. Traz os mesmos dados da nota autorizada; não serve para validar a assinatura | [Documentação](https://docs.fiscalapi.com.br/docs/nfe/consultar-nfe-xml-sem-certificado) |
| `POST /api/consultar-nfce`, `POST /api/consultar-nfce-situacao` | [NFC-e por chave](https://fiscalapi.com.br/consulta-nfce/) (cupom fiscal eletrônico, modelo 65), sem certificado: a nota completa ou só a situação, autorizada ou cancelada | [Exemplo](#consultar-nfc-e-pela-chave) · [Nota completa](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce) · [Situação](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce-situacao) |
| `POST /api/consultar-cte-xml` | [XML completo do CT-e](https://fiscalapi.com.br/cte-por-chave/) (cteProc), CT-e OS ou GTV-e pela chave de acesso, com o seu certificado A1 | [Documentação](https://docs.fiscalapi.com.br/docs/cte/consultar-cte-xml) |
| `GET /api/consultar-nfse` | [NFS-e por chave](https://fiscalapi.com.br/consulta-nfse/) (padrão nacional), sem certificado | [Guia](docs/endpoints/consultar-nfse.md) · [Documentação](https://docs.fiscalapi.com.br/docs/nfse/consultar-nfse) |
| `POST /api/nfse/notas` | [Emissão de NFS-e](https://fiscalapi.com.br/emissao-nfse/) Nacional com o certificado A1 da sua empresa: empresas, certificado, emitir, consultar, cancelar, substituir, XML, DANFSe e webhook assinado. Homologação grátis | [Guia](docs/endpoints/emissao-nfse.md) · [Documentação](https://docs.fiscalapi.com.br/docs/emissao-nfse/visao-geral) |
| `POST /api/monitor-nfe/chaves` | [Monitor de NF-e](https://fiscalapi.com.br/monitor-nfe/): acompanha a nota na SEFAZ por até 180 dias e avisa no seu webhook quando ela é cancelada, denegada ou recebe evento. Sem certificado | [Guia](docs/endpoints/monitor-nfe.md) · [Documentação](https://docs.fiscalapi.com.br/docs/monitor-nfe/visao-geral) |
| `POST /api/consultar-difal-saida` | [DIFAL de saída](https://fiscalapi.com.br/consulta-difal/) (Beta): NF-e com DIFAL e FCP, situação da guia e valor em aberto por UF de destino (AC, AP, DF, GO, MS, MT, RR, RS, SC, SE), com o certificado A1 do emitente | [Documentação](https://docs.fiscalapi.com.br/docs/difal/consultar-difal-saida) |
| `GET /api/consultar-cnir` | [Imóveis rurais no CNIR/CAFIR](https://fiscalapi.com.br/cnir-cafir/) | [Guia](docs/endpoints/consultar-cnir.md) · [Documentação](https://docs.fiscalapi.com.br/docs/cnir/imoveis-rurais) |
| `GET /api/consultar-sigef` | Parcelas SIGEF (INCRA) | [Documentação](https://docs.fiscalapi.com.br/docs/sigef/parcelas) |
| `GET /api/consultar-car-imovel`, `GET`/`POST /api/consultar-car-entorno`, `GET /api/consultar-car-demonstrativo`, `GET /api/consultar-car-matriculas`, `POST /api/ler-recibo-car` | [CAR](https://fiscalapi.com.br/consulta-car/) (Cadastro Ambiental Rural): imóvel com polígono, entorno, demonstrativo, matrículas e leitura do recibo | [Guia](docs/endpoints/consultar-car.md) · [Documentação](https://docs.fiscalapi.com.br/docs/car/imovel) |
| `GET /api/consultar-onr-imovel`, `GET /api/consultar-onr-entorno`, `GET /api/consultar-onr-circunscricao` | [ONR](https://fiscalapi.com.br/consulta-onr/) (Registro de Imóveis): imóvel por identificador, entorno e cartório competente | [Guia](docs/endpoints/consultar-onr.md) · [Documentação](https://docs.fiscalapi.com.br/docs/onr/imovel) |
| `POST /api/triagem-ibs-cbs-produtor` | [Triagem IBS/CBS do produtor rural](https://fiscalapi.com.br/triagem-ibs-cbs-produtor-rural/) pelo CPF (no corpo, nunca na URL): nível de indício de 1 a 4, motivos com base legal, perguntas ao produtor e quando reverificar. Com a declaração do produtor, o nível 1 traz a condição e a data. Não substitui o cadastro oficial | [Documentação](https://docs.fiscalapi.com.br/docs/triagem-ibs-cbs/produtor-rural) |

## Inicio Rapido

### 1. Obtenha sua API Key

Crie uma conta em [app.fiscalapi.com.br](https://app.fiscalapi.com.br) e gere a chave em **Chave API** no painel. Pela API, toda consulta pede plano (a partir de R$ 50 por mes) ou creditos extras. As 10 consultas gratis do mes sao so no painel: teste la antes de assinar.

### 2. Faca sua primeira consulta

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar?uf=MT&cpf=12345678909" \
  -H "X-API-Key: sua_api_key_aqui"
```

### 3. Receba os dados estruturados

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "document": "12345678909",
  "document_type": "cpf",
  "uf": "MT",
  "cached": false,
  "results": [
    {
      "inscricao_estadual": "13.123.456-7",
      "razao_social": "JOAO DA SILVA FAZENDA SANTA MARIA",
      "situacao_ie": "ATIVA",
      "tipo_ie": "PRODUTOR RURAL",
      "municipio": "RONDONOPOLIS",
      "cnae_codigo": "0111-3/01",
      "cnae_descricao": "CULTIVO DE ARROZ",
      "situacao_cadastral": "ATIVA",
      "regime_apuracao_icms": "NORMAL",
      "situacao_nfe": "HABILITADO"
    }
  ]
}
```

## Consultar NFC-e pela chave

A NFC-e é o cupom fiscal eletrônico (modelo 65). Basta a chave de acesso de 44 dígitos do cupom:

```bash
curl --max-time 100 -X POST "https://api.fiscalapi.com.br/api/consultar-nfce" \
  -H "X-API-Key: $FISCALAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"chave":"35261199999999000191650010000000011000000017"}'
```

A chave de acesso do exemplo é fictícia: com a [chave de homologação](https://docs.fiscalapi.com.br/docs/getting-started/homologacao) (`fapi_test_`), ela devolve um cupom de teste, sem custo. Trate a resposta pelo campo `status`: em `ok`, `situacao.codigo` vem `autorizada` ou `cancelada` (ou `desconhecida`, se não deu para conferir na hora) e `nota` traz `emitente`, `itens`, `valor_total` e `pagamentos`. Os outros valores são `nao_encontrado`, `erro` e `uf_indisponivel`.

| Rota | O que volta | Estados | Starter | Pro | Enterprise |
|---|---|---|---|---|---|
| [`POST /api/consultar-nfce`](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce) | Nota completa: emitente, itens, totais, pagamentos e situação | 24 (em AC, ES e RR, só a situação) | R$ 0,20 | R$ 0,13 | R$ 0,07 |
| [`POST /api/consultar-nfce-situacao`](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce-situacao) | Se o cupom existe, está autorizado ou foi cancelado | 27 | R$ 0,04 | R$ 0,025 | R$ 0,01 |

Preço por nota encontrada, com os créditos do plano. Nota não encontrada e falha não são cobradas. As duas rotas cobrem, em geral, notas dos últimos 6 meses; em SC e na PB, a nota completa vai até 5 anos. Limite por conta: 30 consultas por minuto e 6 ao mesmo tempo, somando as duas rotas.

## Exemplos por Linguagem

| Linguagem | Exemplo |
|-----------|---------|
| Python | [exemplos/python/](exemplos/python/) |
| JavaScript/Node.js | [exemplos/javascript/](exemplos/javascript/) |
| PHP | [exemplos/php/](exemplos/php/) |
| Java | [exemplos/java/](exemplos/java/) |
| C# / .NET | [exemplos/csharp/](exemplos/csharp/) |
| Ruby | [exemplos/ruby/](exemplos/ruby/) |
| cURL | [exemplos/curl/](exemplos/curl/) |

**Monitor de NF-e e webhook:** cadastro das chaves, corpo do aviso e verificacao da assinatura `X-FiscalAPI-Assinatura` em Python e Node.js em [docs/endpoints/monitor-nfe.md](docs/endpoints/monitor-nfe.md).

**Emissao de NFS-e:** primeira nota em homologacao (certificado, empresa, webhook, emissao, XML e DANFSe), cancelamento, substituicao e o aviso no webhook em [docs/endpoints/emissao-nfse.md](docs/endpoints/emissao-nfse.md).

**Consulta em lote:** [exemplos/python/consulta_ie_lote.py](exemplos/python/consulta_ie_lote.py) consulta a IE de milhares de CPFs e CNPJs em todos os estados, em paralelo e dentro do limite por minuto da conta, salvando o resultado em CSV.

## Autenticacao

Todas as requisicoes exigem a header `X-API-Key`:

```
X-API-Key: sua_api_key_aqui
```

Detalhes completos em [docs/autenticacao.md](docs/autenticacao.md).

## Casos de Uso

- **Emissao de NF-e**: Validar IE do destinatario antes de emitir nota fiscal
- **Onboarding de fornecedores**: Verificar situacao cadastral de produtores rurais
- **Compliance fiscal**: Consultar CND estadual para due diligence
- **Agritech**: Enriquecer cadastro de produtores com dados de todos os estados
- **ERP/Contabilidade**: Automatizar consultas que hoje sao feitas manualmente nos portais SEFAZ
- **Contas a pagar e recebimento**: Saber na hora quando uma NF-e recebida ou emitida e cancelada (Monitor de NF-e com webhook)
- **Faturamento de servicos**: Emitir a NFS-e do padrao nacional direto do seu sistema, com o certificado da empresa e o resultado por webhook
- **Credito rural**: Consultar imoveis rurais no CNIR/CAFIR, no CAR e no registro de imoveis (ONR) para analise de credito

## Limites e Planos

O saldo da conta e em creditos: 1 credito = R$ 1, e cada consulta desconta o preco dela.

| Plano | Preco | Creditos do plano por mes | Requisicoes/min | Acesso |
|-------|-------|---------------------------|-----------------|--------|
| **Gratis (so no painel)** | R$ 0 | — (10 consultas gratis) | - | So no painel: qualquer consulta avulsa, menos NF-e sem certificado, consultas em todos os estados, todas as certidoes de uma vez e lotes. Conta que nunca assinou, com e-mail confirmado e sem creditos extras. Nao vale para a API |
| **Starter** | R$ 50/mes | 50 creditos (500 consultas) | 20 | Painel + API |
| **Pro** | R$ 130/mes | 130 creditos (2.000 consultas) | 60 | Painel + API |
| **Enterprise** | R$ 250/mes | 250 creditos (10.000 consultas) | 120 | Painel + API |
| **Sob medida** | Fale com a gente | Acima de 10.000 consultas | - | Painel + API |

| Preco por consulta | Starter | Pro | Enterprise |
|--------------------|---------|-----|------------|
| Com os creditos do plano | R$ 0,10 | R$ 0,065 | R$ 0,025 |
| Com creditos extras | R$ 0,12 | R$ 0,085 | R$ 0,035 |

- NF-e por chave, so quando o XML vem: R$ 0,30 (Starter), R$ 0,195 (Pro) e R$ 0,025 (Enterprise) com os creditos do plano; R$ 0,36, R$ 0,255 e R$ 0,025 com creditos extras.
- Monitor de NF-e, por chave aceita (cobre todo o acompanhamento): R$ 0,03 (Starter), R$ 0,02 (Pro) e R$ 0,015 (Enterprise), com creditos do plano ou extras. Chave ja monitorada ou invalida nao cobra.
- Emissao de NFS-e, por nota autorizada em producao: R$ 0,15 (Starter), R$ 0,10 (Pro) e R$ 0,07 (Enterprise) com os creditos do plano; R$ 0,18, R$ 0,12 e R$ 0,07 com creditos extras. Rejeitada, cancelamento e homologacao (ate 1.000 notas por mes) nao cobram.
- CNPJ ao vivo: R$ 0,30, R$ 0,195 e R$ 0,075 com os creditos do plano; R$ 0,36, R$ 0,255 e R$ 0,105 com creditos extras.
- Consulta com erro da fonte nao cobra.
- Creditos extras: comprados no painel, com plano ativo, em pacotes de 50, 100, 250 ou 500 creditos ou outro valor a partir de 20. Nao vencem e so sao usados depois que os creditos do plano acabam.
- Sob medida: para mais de 10.000 consultas por mes, o plano e montado para o seu volume. Escreva para contato@fiscalapi.com.br.
- `GET /api/saldo` devolve o saldo em creditos e quantas consultas e notas ele ainda paga, sem cobrar.
- Quando o saldo em creditos nao cobre a consulta, ou a conta nao tem plano nem creditos extras, a API responde `402` com o codigo `LIMITE_ATINGIDO`. Sem chave, `403` com `API_KEY_ERROR`. Veja [docs/erros.md](docs/erros.md).

Tabela completa em [fiscalapi.com.br/precos](https://fiscalapi.com.br/precos/).

## Links

- **Site**: [fiscalapi.com.br](https://fiscalapi.com.br)
- **Documentacao completa**: [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br)
- **Guias** (Excel, Google Sheets, n8n, Make, Power Automate, Python, Node.js, PHP): [docs.fiscalapi.com.br/docs/guias](https://docs.fiscalapi.com.br/docs/guias)
- **Especificacao OpenAPI**: [docs.fiscalapi.com.br/openapi.json](https://docs.fiscalapi.com.br/openapi.json)
- **Servidor MCP**: [fiscalapi-br/fiscalapi-mcp](https://github.com/fiscalapi-br/fiscalapi-mcp)
- **Para desenvolvedores**: [fiscalapi.com.br/desenvolvedores](https://fiscalapi.com.br/desenvolvedores/)
- **SDKs**: [Python](https://github.com/fiscalapi-br/fiscalapi-python), [Node.js](https://github.com/fiscalapi-br/fiscalapi-node), [PHP](https://github.com/fiscalapi-br/fiscalapi-php), [n8n](https://github.com/fiscalapi-br/n8n-nodes-fiscalapi), [Postman](https://github.com/fiscalapi-br/fiscalapi-postman)
- **Dashboard**: [app.fiscalapi.com.br](https://app.fiscalapi.com.br)
- **Contato**: contato@fiscalapi.com.br

## Contribuicoes

Encontrou um erro na documentacao? Quer adicionar um exemplo em outra linguagem? Contribuicoes sao bem-vindas! Veja [CONTRIBUTING.md](CONTRIBUTING.md).

## Licenca

Este repositorio de documentacao e exemplos e licenciado sob [MIT](LICENSE).

---

Feito com dedicacao no Brasil para simplificar a burocracia fiscal.
