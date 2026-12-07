# Mercado de Energia em Pernambuco

### Investigação e inteligência de mercado

![Capa do projeto — Mercado de Energia em Pernambuco](imagens/capa_projeto_pe_v4.png)

**Referência metodológica:** Atlas do Mercado de Energia de Santa Catarina  
**Status:** reconhecimento das fontes concluído; preparação e auditoria das bases em andamento.

---

## Objetivo

Investigar como o mercado de energia elétrica se organiza em Pernambuco, considerando geração, infraestrutura, agentes, consumo e território.

## Pergunta central

**Como está configurado o mercado de energia elétrica em Pernambuco: de onde vem a energia, como ela é gerada e distribuída, quem a consome e como a oferta e a demanda se organizam no território?**

## Eixos de investigação

1. **Geração e fontes:** fontes, capacidade instalada, evolução e localização dos empreendimentos.
2. **Infraestrutura e agentes:** geração, transmissão, distribuição, comercialização e concessões.
3. **Consumo e mercado:** evolução do consumo, classes, consumidores cativos e livres e atividade industrial.
4. **Território e economia:** distribuição espacial da geração e do consumo e relações com a atividade econômica, conforme a disponibilidade dos dados.

## Fontes prioritárias

| Fonte | Contribuição |
|---|---|
| EPE | Consumo e informações energéticas |
| ANEEL | Regulação, agentes, geração e geração distribuída |
| Neoenergia Pernambuco | Concessão, distribuição e informações operacionais |
| IBGE | População, território e estrutura econômica |
| Órgãos estaduais | Contexto econômico, territorial e energético |

As bases serão selecionadas conforme sua aderência às perguntas da investigação.

## Método

**Reconhecer fontes → auditar bases → preparar dados → analisar → interpretar → comunicar.**

As conclusões deverão considerar a origem, a granularidade, o período, as unidades e as limitações de cada conjunto de dados.

## Princípios de análise

- Consumo não é geração.
- Potência instalada não é energia efetivamente gerada.
- Transmissão não é distribuição.
- Mercado cativo, isoladamente, não representa o mercado total.
- Geração centralizada não é geração distribuída.
- Dados estaduais não sustentam conclusões municipais.
- Correlação não demonstra causalidade.

**Toda conclusão deve ser sustentada por dados, fonte identificada e método verificável.**

## Situação atual

- **EPE:** levantamento inicial realizado. A tabela `CONSUMO E NUMCONS SAM UF` permite analisar o consumo por UF, classe e tipo de consumidor; não possui identificação municipal.
- **ANEEL:** conjuntos prioritários localizados e inspecionados.
- **Neoenergia Pernambuco:** informações institucionais e operacionais consultadas.

**Próxima atividade:** auditar `data/EPE/epe_consumo_mensal_original.csv` com Python e Pandas, verificando estrutura, registros, período, UFs, valores ausentes, duplicidades e possíveis efeitos dos filtros aplicados na exportação. Nenhuma análise será feita antes dessa validação.

## Estrutura do projeto

- `data/` — bases originais e derivadas.
- `docs/` — documentação essencial.
- `imagens/` — recursos visuais.
- `README.md` — orientação central do projeto.

Explorações e registros intermediários podem permanecer na pasta operacional, fora do repositório principal.

---

### Bússola

**Pergunta antes da base.  
Base antes do indicador.  
Indicador antes da visualização.  
Evidência antes da conclusão.**
