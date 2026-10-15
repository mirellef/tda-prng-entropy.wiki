Aqui enumeramos alguns gerador notoriamente defeituosos, desejamos investigar se o método proposto distingue apenas seus defeitos notórios ou alguma diferenças mais sutis entre os geradores.

### Mersenne Twister (MT19937)

Um algoritmo desenvolvido por Makoto Matsumoto e Takuji Nishimura, em 1997. É um algoritmo gerador de números pseudoaleatórios (PRNG, Pseudo-Random Number Generator) muito utilizado em simulações científicas, estatística, computação e experimentos de aprendizado de máquina. 

Seu nome vem de Mersenne prime, seus período máximo é ($2^{19937}-1$).
Tem propriedades determinística, pois uma vez fixado o estado inicial, os valores seguintes são determinados pelo algoritmo.

Portanto, o MT19937 é um gerador baseado em um recorrente linear sobre o corpo finito $\mathbb{F}_2$, isto é, um sistema de transformações em que as operações fundamentais são feitas sobre bits. 

O algoritmo usa operações como:
- XOR: combina bits de duas palavras.
- Deslocamentos de bits: movem os bits para a esquerda ou para a direita.
- Máscaras de bits: selecionam partes específicas de uma palavra.
- Adição e multiplicação modular, em etapas específicas da inicialização ou de implementações relacionadas.

Embora possua boas propriedades estatísticas, sua estrutura matemática é muito previsível quando se conhece informação suficiente sobre a sequência.* * 

***

### LCG - Linear Congruential Generator

O LCG é uma família de geradores de números pseudoaleatórios. Ele produz cada novo número a partir do anterior usando uma equação simples:

$$
X_{n+1} = (aX_n + c) \bmod m
$$

Onde:
* **$X_n$** (Estado atual): O número que o gerador possui nesta etapa.
* **$a$** (Multiplicador): Determina como o estado atual será escalado.
* **$c$** (Incremento): Uma constante somada ao produto. Se $c = 0$, temos um LCG multiplicativo.
* **$m$** (Módulo): Limita os resultados ao intervalo de inteiros de $0$ a $m-1$.

#### Exemplo

Considere os parâmetros: 
$$a = 5, \quad c = 1, \quad m = 16, \quad X_0 = 3$$

Aplicamos a fórmula repetidamente:

| $n$ | Cálculo | $X_n$ |
| :---: | :--- | :---: |
| 0 | Seed inicial | 3 |
| 1 | $(5 \cdot 3 + 1) \bmod 16$ | 0 |
| 2 | $(5 \cdot 0 + 1) \bmod 16$ | 1 |
| 3 | $(5 \cdot 1 + 1) \bmod 16$ | 6 |
| 4 | $(5 \cdot 6 + 1) \bmod 16$ | 15 |
| 5 | $(5 \cdot 15 + 1) \bmod 16$ | 12 |


Um LCG pode ter um período relativamente longo se seus parâmetros forem escolhidos adequadamente. Também pode apresentar padrões e correlações que o tornam inadequado para certas aplicações.

***

### RANDU

O RANDU foi um gerador utilizado em computadores IBM durante as décadas de 1960 e 1970. Ele ficou famoso por apresentar deficiências geométricas graves, especialmente em simulações científicas.
O RANDU é um caso particular de gerador congruencial linear multiplicativo: não possui incremento aditivo.

A sua recorrência clássica pode ser observada da seguinte maneira:

$$
X_{n+1} = 65539X_n \bmod 2^{31} 
$$

onde cada parâmetro representa:
* **$a = 65539$**
* **$c = 0$**
* **$m = 2^{31} = 2147483648$**

Em geral, os valores são normalizados para o intervalo $[0, 1)$:

$$
U_n = \frac{X_n}{2^{31}}
$$

Essa normalização facilita o uso dos números em simulações, mas não elimina os defeitos estruturais do gerador.

***

### LCG versus RANDU versus MT19937

| Característica | LCG | RANDU | MT19937 |
| :--- | :--- | :--- | :--- |
| **Tipo** | Família de geradores | LCG específico | Twisted generalized feedback shift register |
| **Recorrência linear** | Sim | Sim | Linear sobre bits |
| **Qualidade estatística** | Depende dos parâmetros | Deficiente em aspectos importantes | Boa em muitos testes tradicionais |
| **Padrões geométricos** | Podem ocorrer | Deficiência clássica grave | Muito menos problemático em testes usuais |
| **Segurança criptográfica** | Não, em geral | Não | Não |

***
### Os principais problemas dos PRNGs clássicos

Por que testes estatísticos padrão (como Dieharder ou NIST) às vezes falham em detectar estruturas geométricas:

🔄 **1. Período finito**  
O estado eventualmente se repete. Um período longo adia a repetição, mas não garante qualidade estatística;

🔀 **2. Dependências estruturais**  
Recorrências algébricas podem gerar correlações, relações entre tuplas e padrões geométricos que estatísticas marginais não detectam;

👁️ **3. Previsibilidade**  
Em geradores não criptográficos, observar saídas suficientes pode permitir recuperar o estado ou prever valores futuros;

📈 **4. Limitações dos testes**  
Testes estatísticos avaliam propriedades específicas e podem falhar em detectar defeitos fora de seu escopo;

📚 **5. Dependência da representação**  
Um método de avaliação só consegue detectar padrões preservados pela representação e pelas estatísticas utilizadas.

***
