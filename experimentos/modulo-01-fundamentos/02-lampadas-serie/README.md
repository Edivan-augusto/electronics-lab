# 02 — Lâmpadas em série

## Evidências e limites

Este circuito consta na lista de estudos anteriores. O print e os detalhes completos dessa montagem não estavam acessíveis ao preparar esta documentação. Não há medições verificadas, arquivo exportado ou teste físico registrado aqui. O esquema abaixo é uma representação didática da topologia, não uma reprodução validada da montagem original. Valores nominais dos componentes não confirmados.

## Componentes e topologia

Fonte CC, duas lâmpadas e fios. As duas lâmpadas abaixo representam o caso didático mínimo; a quantidade da montagem original não foi verificada.

```text
(+) fonte ── L1 ── L2 ── (−) fonte
```

## Princípios e cálculos teóricos

Existe um único caminho: I1 = I2 = I_fonte. Pela lei das tensões de Kirchhoff, V_fonte = V1 + V2, desprezando quedas nos fios.

Para resistores constantes: R_eq = R1 + R2 e I = V_fonte/(R1 + R2). Para lâmpadas incandescentes, a resistência depende da temperatura. Lâmpadas idênticas em condições simétricas tendem a dividir a tensão igualmente; lâmpadas diferentes não necessariamente recebem metade da tensão.

Abrir qualquer ponto da cadeia interrompe a corrente em todas as lâmpadas. Em comparação com uma lâmpada idêntica sozinha na mesma fonte ideal, duas em série normalmente apresentam menor brilho. Essas são previsões teóricas, sem medida de brilho confirmada.

## Próxima verificação

Medir I, V1 e V2 na simulação, conferir a soma das tensões e observar o efeito de abrir a cadeia. Não há erro específico nem correção anterior verificável nos registros acessíveis.
