### Pipeline Metodológico

1. **Geração da Sequência:** Amostragem paralela utilizando geradores de referência e congruenciais:
   - **Mersenne Twister (MT19937)**
   - **LCG / RANDU**
2. **Reconstrução de Espaço de Fases:** Aplicação de *delay embedding* na sequência.
3. **Representação Geométrica:** Construção da nuvem de pontos (*Point Cloud*) e identificação da estrutura geométrica resultante.
4. **Análise Topológica de Dados:** Cálculo da homologia persistente via complexo de Vietoris-Rips.
5. **Sumarização:** Quantificação da diversidade estrutural por meio da **Entropia Persistente**.

---
#### Fluxograma da Metodologia

```text
                 SEQUÊNCIA
                     │
          ┌──────────┴──────────┐
          │                     │
    Mersenne Twister        LCG/RANDU
          │                     │
          ▼                     ▼
     sequência PRNG        sequência PRNG
          │                     │
          └──────────┬──────────┘
                     │
               delay embedding
                     │
                     ▼
                POINT CLOUD
                     │
                     ▼
            estrutura geométrica
                     │
                     ▼
           homologia persistente
                     │
                     ▼
           entropia persistente
```