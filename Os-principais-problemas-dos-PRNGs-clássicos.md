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