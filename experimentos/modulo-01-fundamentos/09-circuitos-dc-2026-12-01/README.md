# Circuitos DC — estudo de 01/12/2026

Complemento aos experimentos 04, 05 e 07 existentes. Numeração 09 reservada para preservar o histórico do repositório. Todos os valores abaixo são de análise teórica ou simulação; nenhum ensaio físico foi realizado.

## 1. LED e resistência limitadora

Fonte DC de 9 V, resistor R1 em série com LED vermelho D1, modelo default-led. A queda de 2 V é aproximação didática, não uma constante física. Configuração visual relatada: vermelho 1, verde 0, azul 0; corrente de brilho máximo sugerida de 20 mA (não limita corrente).

```text
 +9 V ───[ R1 ]───|>|─── 0 V
                  D1
```

VR = Vin − Vf; I = VR/R1; PR = VR × I.

| R1 | I calculada (Vf ≈ 2 V) | I relatada no Falstad | VR relatada | Vf relatada | PR calculada |
|---|---:|---:|---:|---:|---:|
| 470 Ω | 14,89 mA | 15 mA | 7 V | 2 V | 0,104 W |
| 1 kΩ | 7 mA | 7 mA | 7 V | 2 V | 0,049 W |
| 100 Ω | 70 mA | 70 mA | 7 V | 2 V | 0,49 W |

Os valores informados foram arredondados pelo operador. Não há leitura com casas decimais confirmada. A queda direta real depende da corrente e da temperatura. A corrente é a mesma em todos os componentes em série. O teste de 100 Ω é somente virtual; 70 mA pode danificar um LED comum. Um resistor de ¼ W também fica sobrecarregado.

Dimensionamento ilustrativo: fonte de 12 V, Vf de 2 V e corrente alvo de 20 mA: R = (12 − 2)/0,020 = 500 Ω. Na montagem real, selecionar corrente e resistor de acordo com o datasheet e tolerâncias (por exemplo, 510 Ω para limitar um pouco mais a corrente). Não há montagem ou leitura confirmada desse caso.

## 2. Lei de Ohm e potência

V = R × I; I = V/R; R = V/I; P = V × I = V²/R = I²R para resistor ôhmico. A potência nominal indica capacidade térmica nas condições especificadas; não determina corrente. Valores calculados:

| Fonte | R | I | P | Potência nominal de referência* |
|---|---:|---:|---:|---:|
| 24 V | 1 kΩ | 24 mA | 0,576 W | 1 W |
| 30 V | 1 kΩ | 30 mA | 0,9 W | 2 W |
| 24 V | 680 Ω | 35,29 mA | 0,847 W | 2 W |
| 24 V | 1360 Ω | 17,65 mA | 0,424 W | 1 W |

*Recomendações didáticas com margem, sujeitas ao derating térmico e ao fabricante. Sob tensão constante, dobrar R reduz P pela metade. As anotações originais podem conter valores preliminares; usar esta tabela como referência corrigida.

## 3. Resistores em série e referência GND

```text
       TP1
 +5 V ──o──[ R1 ]──o──[ R2 ]──o── GND (0 V)
                   TP2        TP3
```

RT = R1 + R2; I = Vin/RT; VR1 = I×R1; VR2 = I×R2. Com saída sem carga, TP2 em relação ao GND é VR2. O GND estabelece referência e pode representar a rede comum de retorno; não implica conexão física ao terra de proteção PE.

| R1 | R2 | Vin | I | VR1 | VR2 = TP2 |
|---|---|---:|---:|---:|---:|
| 1 kΩ | 2 kΩ | 5 V | 1,67 mA | 1,67 V | 3,33 V |
| 2 kΩ | 2 kΩ | 5 V | 1,25 mA | 2,5 V | 2,5 V |
| 4 kΩ | 1 kΩ | 5 V | 1 mA | 4 V | 1 V |

A primeira configuração foi montada em Falstad conforme captura apresentada; a última linha foi calculada. Valores da tabela não são leituras independentes confirmadas.

## 4. Projeto de divisor de tensão sem carga

Requisito: adaptar 0–10 V para 0–5 V com corrente de 1 mA à entrada máxima, considerando fonte ideal e saída sem carga. Vout = Vin×R2/(R1+R2). Para metade de Vin, R1 = R2; RT = 10 V/1 mA = 10 kΩ; portanto R1 = R2 = 5 kΩ.

```text
Vin (TP1) ──[ R1 5 kΩ ]──o──[ R2 5 kΩ ]── GND
                         TP2
                         Vout
```

| Vin | Vout calculada | I calculada |
|---|---:|---:|
| 2 V | 1 V | 0,2 mA |
| 5 V | 2,5 V | 0,5 mA |
| 8 V | 4 V | 0,8 mA |
| 10 V | 5 V | 1 mA |

Potência calculada por resistor na entrada máxima: 5 V × 1 mA = 5 mW. Com resistores de 1 kΩ cada, o fator continua ½, porém a corrente é 5 mA a 10 V. A captura anterior mostra fonte de 8 V e resistores de 1 kΩ, para os quais se calculam 4 mA e 4 V na saída. Essa montagem não satisfaz o requisito de corrente de 1 mA a 10 V.

**Pendente de validação:** simular a configuração final de 5 kΩ + 5 kΩ e introduzir carga na saída. Divisores passivos não são fontes reguladas; a impedância da carga e a capacidade da fonte importam. Em aplicação real, validar limites e proteção da entrada analógica.

## Evidências

Fotos do caderno recebidas em 01/12/2026 registram desenhos e cálculos preliminares; os resultados acima são a referência técnica corrigida. As imagens não representam testes físicos. A publicação de arquivos de imagem depende da transferência binária.
