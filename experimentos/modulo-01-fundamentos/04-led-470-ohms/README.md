# 04 — LED com resistor de 470 Ω e fonte de 9 V

## Evidência observada

O screenshot recuperado da atividade mostra uma simulação com fonte rotulada 9 V, resistor rotulado 470, interruptor fechado e LED representado aceso em vermelho. A imagem foi inspecionada visualmente e contém somente o circuito, sem dados pessoais ou confidenciais visíveis. Não é fotografia de montagem física.

![Simulação do LED com resistor de 470 Ω e fonte de 9 V](imagens/led-9v-470ohms.png)

O print não fornece leitura numérica de corrente, tensão direta do LED ou potência. A cor exibida não confirma o modelo nem o datasheet do componente. Não foi executada uma nova simulação durante esta documentação.

## Componentes e funções

| Componente | Valor conhecido | Função |
|---|---|---|
| Fonte CC | 9 V no print | Alimentação |
| Resistor em série | 470 Ω no print | Limitação da corrente |
| LED | Modelo não identificado | Emissão de luz com polarização direta |
| Interruptor | Fechado no print | Controle do caminho da corrente |
| Fios | Conexões da simulação | Interligação |

Esquema funcional didático, não arquivo exportado:

```text
(+) 9 V ── interruptor ── 470 Ω ── LED (ânodo → cátodo) ── (−)
```

## Cálculo estimado — não medição

Adotando apenas como exemplo V_F = 2,0 V para o LED e componentes ideais:

- V_R = 9 − 2 = 7 V.
- I = (9 − V_F)/470 = 7/470 ≈ 0,0149 A = 14,9 mA.
- P_R = I² × 470 ≈ 0,104 W.
- P_LED = V_F × I ≈ 0,030 W.

O valor de 2,0 V é uma hipótese, não uma leitura do print. A corrente real depende do LED, da fonte, das tolerâncias e da temperatura. Sob essa hipótese, 0,104 W fica abaixo de 0,25 W; isso não confirma a potência nominal do resistor utilizado nem substitui a consulta ao datasheet para uma montagem física.

## Correções e pendências

O registro textual anterior descreve o circuito final como correto, mas não fornece detalhes verificáveis do erro inicial. Não se atribui uma causa específica nem se inventa uma correção. A confirmação disponível é o estado final mostrado acima.

Pendentes: exportação original do simulador, modelo do LED, leitura de I e V_F e potência nominal do resistor. Nenhum arquivo Falstad, LTspice ou KiCad estava disponível. Nenhum teste físico foi registrado.
