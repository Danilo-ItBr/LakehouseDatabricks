# PRD — Grid Intelligence (Luz do Vale Distribuidora S.A.)

## 1. Contexto de Negócio

A **Luz do Vale Distribuidora S.A.** é uma distribuidora de energia elétrica operando sob regulação da ANEEL, com três dores simultâneas mensuráveis financeiramente:

1. **Continuidade do fornecimento:** Interrupções além do limite regulatório geram compensação financeira automática ao consumidor.
2. **Perdas não técnicas (PNT):** Energia distribuída e não faturada (desvio, erro de medição, etc.).
3. **Atendimento ao cliente:** Milhares de ligações viram transcrições não lidas, onde está o aviso antecipado de reclamações na ouvidoria.

---

## 2. Glossário (Termos Oficiais)

| Termo | Definição |
|---|---|
| **UC — Unidade Consumidora** | O ponto de entrega de energia. **Não é sinônimo de cliente**: um cliente pode ter várias UCs. |
| **Conjunto** | Subdivisão geográfica da área de concessão. É a unidade de agregação do regulador. |
| **DEC** | Duração Equivalente de Interrupção por UC — tempo médio, em horas, sem fornecimento. |
| **FEC** | Frequência Equivalente de Interrupção por UC — número médio de interrupções. |
| **PNT** | Perdas Não Técnicas. |
| **Prioridade de inspeção** | Classificação de quanto uma UC merece visita técnica. |

---

## 3. Regras de Negócio

- **RN-01** — Só interrupções com **3 minutos ou mais** entram na apuração de DEC e FEC. A regra vive na camada de transformação, nunca no relatório.
- **RN-02** — (Reservada / implícita na modelagem de continuidade).
- **RN-03** — (Reservada / implícita na modelagem de continuidade).
- **RN-04** — DEC e FEC têm **uma única definição** no sistema, consumida por dashboard, agente e relatório.
- **RN-05** — (Reservada / implícita na modelagem de perdas).
- **RN-06** — Uma UC é candidata a inspeção quando o consumo cai em **dois eixos simultâneos**: contra o próprio baseline **e** enquanto a vizinhança permanece estável. Só o primeiro eixo apontaria o bairro inteiro depois de um apagão.
- **RN-07** — A saída da detecção é **prioridade de inspeção** — alta, média, baixa. **Nunca** um rótulo de fraude, furto ou culpa. Queda de consumo também é mudança de morador, imóvel desocupado, defeito de medidor e erro de leitura. Nenhuma coluna, variável ou comentário do projeto pode usar as palavras "fraude", "furto" ou "culpado" como rótulo de saída.
- **RN-08** — (Reservada / implícita na modelagem de atendimento).
- **RN-09** — Dado pessoal em transcrição é **mascarado antes** de qualquer análise de conteúdo.
- **RN-10** — O texto original identificado é preservado com **acesso restrito**. Duas proteções que coexistem: uma na leitura, outra na análise.
- **RN-11** — A camada de ingestão **não filtra, não corrige e não aplica regra de negócio**. Leitura inválida de medidor é um fato sobre o medidor.
- **RN-12** — Todo registro ingerido carrega origem e momento de ingestão.
- **RN-13** — O agente conversacional acessa **apenas a camada de negócio**.
- **RN-14** — As entidades da **camada gold** carregam descrição em linguagem de negócio — é o que o agente lê. Bronze e silver não precisam: são passagem.

---

## 4. Modelo de Informação e Dados

Quatro bases sintéticas em Parquet (4 anos de histórico, crescimento de 30% ao ano na carga, sazonalidade de verão no atendimento, e defeitos propositais para validação):

| Base | Grão | Volume aproximado |
|---|---|---|
| `unidades_consumidoras` | Uma por ponto de entrega | 4.000 |
| `interrupcoes` | Uma por evento de rede | 1.383 |
| `consumo_diario` | Uma por UC por dia | ~5,85 milhões |
| `chamados` | Uma por ligação, com transcrição | 2.801 |

### Arquitetura de Camadas (Medallion)
- **`raw`** (Volume `landing`): Arquivos Parquet brutos organizados por pasta de base.
- **`bronze`**: Ingestão fiel do volume, sem regra de negócio, com metadados de origem e momento de ingestão (RN-11, RN-12).
- **`silver`**: Limpeza, deduplicação, regra dos 3 minutos (RN-01), baseline de consumo, mascaramento de dados pessoais e enriquecimento de transcrições (RN-09, RN-10).
- **`gold`**: Entidades de negócio curadas com descrições em linguagem de negócio (RN-14) e metric view única de DEC/FEC (RN-04).

---

## 5. Entregas de Negócio Previstas

1. **Apuração Regulatória (DEC/FEC):** Cálculo único e governado de continuidade por Conjunto.
2. **Detecção de Perdas Não Técnicas (PNT):** Priorização de inspeção em UCs com queda de consumo em dois eixos simultâneos (RN-06, RN-07).
3. **Inteligência de Atendimento:** Transcrições anonimizadas e enriquecidas para antecipação de reclamações na ouvidoria (RN-09, RN-10).
4. **Consumo Executivo e Conversacional:** Dashboard AI/BI, Agente conversacional em português sobre a camada gold (RN-13, RN-14) e Relatório Executivo.
