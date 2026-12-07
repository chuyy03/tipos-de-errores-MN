# Tipos de Error en Métodos Numéricos (Chapra)

Apuntes teóricos, fórmulas fundamentales e implementación en Python sobre cifras significativas, propagación y cuantificación del error numérico basados en *Métodos Numéricos para Ingenieros* de Steven C. Chapra.

## Conceptos Clave

La relación fundamental entre el valor exacto y su aproximación numérica es:

$$\text{Valor verdadero} = \text{Valor aproximado} + \text{Error verdadero}$$

* **Error verdadero ($E_t$):** $E_t = \text{Valor verdadero} - \text{Valor aproximado}$
* **Error relativo porcentual verdadero ($\varepsilon_t$):**

$$\varepsilon_t = \left\vert{} \frac{\text{Valor verdadero} - \text{Valor aproximado}}{\text{Valor verdadero}} \right\vert{} \times 100\%$$

* **Error relativo porcentual aproximado ($\varepsilon_a$):** Se utiliza en métodos iterativos cuando no se conoce la solución exacta:

$$\varepsilon_a = \left\vert{} \frac{\text{Aproximación actual} - \text{Aproximación anterior}}{\text{Aproximación actual}} \right\vert{} \times 100\%$$

* **Criterio de paro de Scarborough ($\varepsilon_s$):** Garantiza que el resultado sea correcto en al menos $n$ cifras significativas si $\vert{}\varepsilon_a\vert{} < \varepsilon_s$:

$$\varepsilon_s = (0.5 \times 10^{2-n})\%$$

* **Tipos principales de error:**
  * **Redondeo:** Causado por la representación finita de los números en computadora (ej. cancelación por resta de valores casi iguales).
  * **Truncamiento:** Causado por aproximar un proceso matemático infinito mediante uno finito (ej. cortar una serie de Taylor).

## Ejemplo en Python: Aproximación de $e^x$ con Serie de Maclaurin

```python
import math

def aproximar_exponencial(x, cifras_sig):
    es = 0.5 * (10 ** (2 - cifras_sig))  # Tolerancia de Scarborough (%)
    valor_verdadero = math.exp(x)
    
    aprox = 0.0
    ea = 100.0
    i = 0
    
    print(f"Tolerancia (es): {es:.6f}%\n")
    print(f"{'Iter':<6} {'Aproximación':<16} {'Et (%)':<14} {'Ea (%)':<14}")
    print("-" * 52)
    
    while ea >= es:
        aprox_anterior = aprox
        termino = (x ** i) / math.factorial(i)
        aprox += termino
        
        et = abs((valor_verdadero - aprox) / valor_verdadero) * 100
        if i > 0:
            ea = abs((aprox - aprox_anterior) / aprox) * 100
            
        ea_str = f"{ea:.6f}" if i > 0 else "N/A"
        print(f"{i+1:<6} {aprox:<16.8f} {et:<14.6f} {ea_str:<14}")
        i += 1

if __name__ == "__main__":
    aproximar_exponencial(x=0.5, cifras_sig=4
