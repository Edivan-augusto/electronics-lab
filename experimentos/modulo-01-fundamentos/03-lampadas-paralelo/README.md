# 03 — Lâmpadas em paralelo

## Evidências e limites

Este circuito consta na lista de estudos anteriores. O print e os detalhes completos dessa montagem não estavam acessíveis ao preparar esta documentação. Não há medições verificadas, arquivo exportado ou teste físico registrado aqui. O esquema abaixo é uma representação didática da topologia, não uma reprodução validada da montagem original. Valores nominais dos componentes não confirmados.

## Componentes e topologia

Fonte CC, lâmpadas e fios. Exemplo didático com dois ramos:

```text
(+) fonte ──┬── L1 ──┬── (−) fonte
            └── L2 ──┘
```

## Princípios e cálculos teóricos

Cada lâmpada está ligada aos mesmos dois nós: V1 = V2 = V_fonte para fonte e fios ideais. A corrente da fonte se divide: I_fonte = I1 + I2. Correntes de ramo só são iguais quando as cargas têm o mesmo comportamento nas mesmas condições.

No modelo de resistências constantes: 1/R_eq = 1/R1 + 1/R2. A resistência do filamento real varia com a temperatura.

Abrir apenas um ramo preserva o caminho do outro. Para uma fonte ideal que mantém a tensão, cada lâmpada idêntica tende a apresentar o brilho de uma lâmpada sozinha nessa tensão. Uma fonte real pode apresentar queda de tensão ou limitação de corrente. Não foram verificadas medidas de brilho ou corrente nesta montagem.

## Próxima verificação

Registrar as tensões de ramo, as correntes individuais e a corrente total; abrir um ramo e observar o outro. Nenhum erro ou correção anterior foi confirmado.
