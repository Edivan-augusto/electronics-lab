# 08 — Carga e descarga de capacitor através de LED

## Montagem
Fonte de 9 V e chave alimentam dois ramos em paralelo: capacitor de 999 µF e LED em série com resistor de 470 Ω.

**Observado:** na captura, a chave está aberta e o LED aceso. Com chave fechada, a fonte carrega o capacitor e alimenta o LED. Ao abrir a chave, o capacitor descarrega pelo ramo do LED.

**Calculado:** RC = 470 Ω × 999 µF ≈ 0,47 s. Aproximação usando modelo de LED com queda direta constante; não representa o tempo de brilho medido. A curva real depende da característica I–V do LED.

**Próximos testes:** alterar capacitância para 100, 1000, 4700 e 10000 µF e observar a descarga. Resultados ainda não registrados. Em montagem física, considerar limitação da corrente inicial de carga e a polaridade e tensão nominal do capacitor.

## Captura do Falstad

![Captura da simulação](simulacao.png)

Captura fornecida durante o experimento, redimensionada e com paleta reduzida para publicação, sem metadados originais. Não é uma nova simulação.
