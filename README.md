# Ontologia FalaBR-LAI

Ontologia de domínio para a **representação e integração semântica de dados de pedidos de acesso à informação pública** (transparência passiva), com base na **Lei nº 12.527/2011 (Lei de Acesso à Informação — LAI)** e nos dados abertos do portal **FalaBR** (Controladoria-Geral da União).

Artefato desenvolvido como parte de Trabalho de Conclusão de Curso em Gestão da Informação (Universidade Federal do Paraná — UFPR), seguindo a metodologia *OntoForInfoScience* e formalizado em **OWL 2 DL**.

- **Autora:** Debora Arendartchuk
- **Ano:** 2026
- **IRI da ontologia:** `http://www.semanticweb.org/ufpr/falabr-lai`

## Visão geral

A ontologia formaliza o ciclo **pedido → resposta → recurso** da transparência passiva, com vocabulários controlados para decisões, instâncias recursais, tipos de resposta e categorias institucionais. Seu objetivo é padronizar semanticamente e integrar dados hoje heterogêneos entre órgãos públicos, em aderência aos Padrões de Interoperabilidade de Governo Eletrônico (ePING — OWL/RDF/SKOS).

**Números do esquema:** 26 classes · 22 propriedades de objeto (20 + 2 inversas) · 30 propriedades de dados · vocabulários controlados como indivíduos. Consistência verificada com o *reasoner* HermiT (sem classes insatisfazíveis).

## Arquivos

| Arquivo | Descrição |
|---|---|
| `falabr-lai.owl` | Ontologia (esquema/TBox) em RDF/XML — abra este no Protégé. |
| `falabr-lai.ttl` | Mesma ontologia em sintaxe Turtle. |
| `falabr-lai-altlabels.ttl` | Anotações `skos:altLabel` (mapeamento de vocabulários divergentes — QC9). |
| `consultas_competencia.sparql` | As 9 consultas SPARQL das questões de competência (QC1–QC9). |
| `falabr-lai-amostra-protege.ttl` | Esquema + altLabels + uma **amostra** de instâncias (Camada 2), leve, para testar as consultas SPARQL no Protégé. |

## Como usar

1. Instale o [Protégé Desktop](https://protege.stanford.edu) (5.6 ou superior).
2. **File > Open** → `falabr-lai.owl`.
3. Verificação de consistência: menu **Reasoner > HermiT > Start reasoner**.
4. Consultas: **File > Open** → `falabr-lai-amostra-protege.ttl`; aba **Window > Tabs > SPARQL Query**; cole uma consulta de `consultas_competencia.sparql` e execute.

> As datas usam `xsd:dateTime` (o HermiT não processa `xsd:date`).

## Como citar

> ARENDARTCHUK, Debora. **Ontologia FalaBR-LAI**: ontologia para integração de dados de pedidos de acesso à informação pública. Curitiba: Universidade Federal do Paraná, 2026. Disponível em: <URL deste repositório>. Acesso em: [data].

## Licença

Distribuído sob a licença **Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)** — ver `LICENSE`. Você pode usar, compartilhar e adaptar, desde que cite a autoria.
