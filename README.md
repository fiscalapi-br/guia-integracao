# FiscalAPI: API de consulta fiscal para o Brasil

[![Site](https://img.shields.io/badge/site-fiscalapi.com.br-blue)](https://fiscalapi.com.br)
[![Docs](https://img.shields.io/badge/docs-docs.fiscalapi.com.br-green)](https://docs.fiscalapi.com.br)
[![Status](https://img.shields.io/badge/status-production-brightgreen)]()

**A FiscalAPI é uma API REST para consultar inscrição estadual (a mesma informação do SINTEGRA) nos 27 estados, CNPJ na Receita Federal, Simples Nacional, certidões (CND estadual, CND Federal, CNDT, CRF/FGTS), XML de NF-e pela chave de acesso, com ou sem certificado, e imóveis rurais (CNIR/CAFIR e SIGEF).** Resposta em JSON, no mesmo formato para todos os estados.

Este repositório traz o guia de cada endpoint e exemplos prontos em Python, Node.js, PHP, Java, C#, Ruby e cURL. Documentação completa: [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br). SDKs oficiais: [Python](https://github.com/fiscalapi-br/fiscalapi-python), [Node.js](https://github.com/fiscalapi-br/fiscalapi-node) e [PHP](https://github.com/fiscalapi-br/fiscalapi-php). Sem programar: [Google Sheets](https://docs.fiscalapi.com.br/docs/guias/google-sheets), [Excel](https://docs.fiscalapi.com.br/docs/guias/excel) e [n8n](https://github.com/fiscalapi-br/n8n-nodes-fiscalapi). Em agentes de IA: [servidor MCP](https://github.com/fiscalapi-br/fiscalapi-mcp).

Ideal para ERPs, plataformas de emissao de NF-e, sistemas contabeis, agritechs e qualquer aplicacao que precise validar dados fiscais de produtores rurais.

---

## Por que usar a FiscalAPI?

| Problema | Solucao FiscalAPI |
|----------|-------------------|
| Cada SEFAZ tem um portal diferente | Uma unica API padronizada para todos os estados |
| Portais exigem etapas manuais e certificado digital | A API faz a consulta e devolve JSON padronizado |
| Consulta manual, uma UF por vez | Consulta simultanea em todos os 27 estados |

## Endpoints Disponiveis

| Endpoint | Descricao | Docs |
|----------|-----------|------|
| `GET /api/consultar` | Consulta IE por UF (CPF, CNPJ ou IE) | [Ver docs](docs/endpoints/consultar-ie.md) |
| `GET /api/consultar-ie-todos` | Consulta IE em todos os estados | [Ver docs](docs/endpoints/consultar-ie-todos.md) |
| `GET /api/consultar-cnpj` | Consulta CNPJ na Receita Federal | [Ver docs](docs/endpoints/consultar-cnpj.md) |
| `GET /api/consultar-simples-nacional` | Situacao no Simples Nacional e SIMEI | [Ver docs](docs/endpoints/consultar-simples-nacional.md) |
| `GET /api/consultar-nfse` | NFS-e (padrao nacional) por chave de acesso, sem certificado | [Ver docs](docs/endpoints/consultar-nfse.md) |
| `GET /api/consultar-cnd` | CND Estadual (ICMS) por UF | [Ver docs](docs/endpoints/consultar-cnd.md) |
| `GET /api/consultar-cnd-todos` | CND em todos os estados | [Ver docs](docs/endpoints/consultar-cnd-todos.md) |
| `GET /api/consultar-cnd-federal` | CND Federal (Receita Federal + PGFN) | [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br) |
| `GET /api/consultar-cndt` | CNDT trabalhista (TST) | [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br) |
| `GET /api/consultar-crf-fgts` | CRF/FGTS (Caixa) | [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br) |
| `GET /api/certidoes-todas` | Todas as certidoes (estaduais + federais) de uma vez | [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br) |
| `GET /api/consultar-cnir` | Imoveis rurais CNIR/CAFIR | [Ver docs](docs/endpoints/consultar-cnir.md) |
| `GET /api/consultar-sigef` | Parcelas SIGEF (INCRA) | [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br) |
| `GET /api/consultar-car-imovel`, `GET`/`POST /api/consultar-car-entorno`, `GET /api/consultar-car-demonstrativo`, `GET /api/consultar-car-matriculas`, `POST /api/ler-recibo-car` | CAR (Cadastro Ambiental Rural): imovel com poligono, entorno, demonstrativo, matriculas e leitura do recibo | [Ver docs](docs/endpoints/consultar-car.md) |
| `GET /api/consultar-onr-imovel`, `GET /api/consultar-onr-entorno`, `GET /api/consultar-onr-circunscricao` | ONR (Registro de Imoveis): imovel por identificador, entorno e cartorio competente | [Ver docs](docs/endpoints/consultar-onr.md) |
| `POST /api/consultar-nfe-xml` | XML completo (nfeProc) da NF-e pela chave de acesso, com o seu certificado A1 | [Ver pagina](https://fiscalapi.com.br/nfe-por-chave/) |
| `POST /api/consultar-nfe-xml-sem-certificado` | Copia para leitura do XML da NF-e (modelo 55) so com a chave de acesso, sem certificado digital e sem a assinatura digital | [Ver docs](https://docs.fiscalapi.com.br/docs/nfe/consultar-nfe-xml-sem-certificado) |
| `POST /api/consultar-cte-xml` | XML completo (cteProc) do CT-e, CT-e OS ou GTV-e pela chave de acesso, com o seu certificado A1 | [Ver pagina](https://fiscalapi.com.br/cte-por-chave/) |
| `POST /api/monitor-nfe/chaves` | Monitor de NF-e: acompanha a nota na SEFAZ por ate 180 dias e avisa no seu webhook quando ela e cancelada, denegada ou recebe evento. Sem certificado | [Ver docs](docs/endpoints/monitor-nfe.md) |
| `POST /api/nfse/notas` | Emissao de NFS-e Nacional com o certificado A1 da sua empresa: empresas, certificado, emitir, consultar, cancelar, substituir, XML, DANFSe e webhook assinado. Homologacao gratis | [Ver docs](docs/endpoints/emissao-nfse.md) |
| `POST /api/consultar-difal-saida` | DIFAL de saida (Beta): NF-e com DIFAL e FCP, situacao da guia e valor em aberto por UF de destino (AC, AP, DF, GO, MS, MT, RR, RS, SC, SE), com o certificado A1 do emitente | [Ver docs](https://docs.fiscalapi.com.br/docs/difal/consultar-difal-saida) |
| `POST /api/triagem-ibs-cbs-produtor` | Triagem IBS/CBS do produtor rural pelo CPF (no corpo, nunca na URL): nivel de indicio de 1 a 4, motivos com base legal, perguntas ao produtor e quando reverificar. Com a declaracao do produtor, o nivel 1 traz a condicao e a data. Nao substitui o cadastro oficial | [Ver docs](https://docs.fiscalapi.com.br/docs/triagem-ibs-cbs/produtor-rural) |

## Inicio Rapido

### 1. Obtenha sua API Key

Crie uma conta em [app.fiscalapi.com.br](https://app.fiscalapi.com.br) e gere a chave em **Chave API** no painel. Pela API, toda consulta pede plano (a partir de R$ 50 por mes) ou creditos extras. As 10 consultas gratis do mes sao so no painel: teste la antes de assinar.

### 2. Faca sua primeira consulta

```bash
curl -X GET "https://api.fiscalapi.com.br/api/consultar?uf=MT&cpf=52998224725" \
  -H "X-API-Key: sua_api_key_aqui"
```

### 3. Receba os dados estruturados

```json
{
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "document": "52998224725",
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
- XML de NF-e sem certificado e NFS-e por chave, por nota: R$ 0,30 (Starter), R$ 0,195 (Pro) e R$ 0,05 (Enterprise) com os creditos do plano; R$ 0,36, R$ 0,255 e R$ 0,05 com creditos extras. Na NF-e sem certificado, toda chave valida e cobrada, mesmo se a nota nao for encontrada; a NFS-e so e cobrada quando a nota vem.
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
