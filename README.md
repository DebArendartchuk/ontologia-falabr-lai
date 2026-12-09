# Ontologia FalaBR-LAI

Ontologia de domínio para a **representação e integração semântica de dados de pedidos de acesso à informação pública** (transparência passiva), com base na **Lei nº 12.527/2011 (Lei de Acesso à Informação — LAI)** e nos dados abertos do portal **FalaBR** (Controladoria-Geral da União).

Artefato desenvolvido como parte de Trabalho de Conclusão de Curso em Gestão da Informação (Universidade Federal do Paraná — UFPR), seguindo a metodologia *OntoForInfoScience* e formalizado em **OWL 2 DL**.

- **Autora:** Debora Arendartchuk
- **Ano:** 2026
- **IRI da ontologia:** `http://www.semanticweb.org/ufpr/falabr-lai`

## Visão geral

A ontologia formaliza o ciclo **pedido → resposta → recurso** da transparência passiva, com vocabulários controlados para decisões, instâncias recursais, tipos de resposta e categorias institucionais. Seu objetivo é padronizar semanticamente e integrar dados hoje heterogêneos entre órgãos públicos, em aderência aos Padrões de Interoperabilidade de Governo Eletrônico (ePING — OWL/RDF/SKOS).

**Versão atual:** 0.2 (esquema revisto em 2026, versão descrita no TCC).

**Números do esquema:** 32 classes · 23 propriedades de objeto (21 principais + 2 inversas) · 29 propriedades de dados · vocabulários controlados como indivíduos · 13 relações de subclasse. Consistência verificada com o *reasoner* HermiT (sem classes insatisfazíveis).

**Principais mudanças em relação à versão 0.1:** `Cidadao` passou a `Solicitante` (papel de qualquer pessoa, natural ou jurídica); `OrgaoPublico` passou a `OrgaoOuEntidadeSujeitaALAI`, com quatro subclasses por natureza jurídica (`OrgaoAdministracaoDireta`, `EntidadeAutarquica`, `EntidadeFundacional` e `EmpresaEstatal`); a antiga `temRecursoPrecedente` foi desdobrada em `temRecursoPrecedenteImediato` (asserida) e `temRecursoAntecessor` (transitiva, deduzida pelo *reasoner*).

**Revisão pós-defesa (dez/2026):** a antiga CQ8 (“núcleo mínimo interoperável”) deixou de ser questão de competência, por tratar da estrutura da própria ontologia, e foi mantida em `consultas_competencia.sparql` como consulta auxiliar. As questões seguintes foram renumeradas (CQ9 → CQ8; CQ10 → CQ9). O esquema OWL não mudou.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `falabr-lai.owl` | Ontologia (esquema/TBox) em RDF/XML — abra este no Protégé. |
| `falabr-lai.ttl` | Mesma ontologia em sintaxe Turtle. |
| `falabr-lai-altlabels.ttl` | Anotações `skos:altLabel` (mapeamento de vocabulários divergentes — QC8). |
| `consultas_competencia.sparql` | Consultas SPARQL das questões de competência: CQ1–CQ8 (agregação sobre dados asseridos) e CQ9, com as complementares CQ9b e CQ9c (dependem de inferência), além de uma consulta auxiliar com as relações centrais propostas para mapeamento. No TCC, as questões de competência são chamadas de QC. |
| `falabr-lai-amostra-protege.ttl` | Esquema + altLabels + uma **amostra** de instâncias (Camada 2), leve, para testar as consultas SPARQL no Protégé. |

## Como usar

1. Instale o [Protégé Desktop](https://protege.stanford.edu) (5.6 ou superior).
2. **File > Open** → `falabr-lai.owl`.
3. Verificação de consistência: menu **Reasoner > HermiT > Start reasoner**.
4. Consultas: **File > Open** → `falabr-lai-amostra-protege.ttl`; aba **Window > Tabs > SPARQL Query**; cole uma consulta de `consultas_competencia.sparql` e execute.
5. As consultas CQ9, CQ9b e CQ9c dependem de inferência: `temRecursoAntecessor` não é asserida em nenhuma tripla, e seus valores são deduzidos pelo *reasoner*. Execute-as com o HermiT ativo; com o *reasoner* desligado, retornam zero linhas.

> As datas usam `xsd:dateTime` (o HermiT não processa `xsd:date`).

## Como citar

> ARENDARTCHUK, Debora. **Ontologia FalaBR-LAI**: ontologia para integração de dados de pedidos de acesso à informação pública. Curitiba: Universidade Federal do Paraná, 2026. Disponível em: https://github.com/DebArendartchuk/ontologia-falabr-lai. Acesso em: [data].

## Licença

Distribuído sob a licença **Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)** — ver `LICENSE`. Você pode usar, compartilhar e adaptar, desde que cite a autoria.
