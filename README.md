<img src="logo-tempooeste.png" alt="TempoOeste" width="110">

# TempoOeste: Simulador de Ambiente Convectivo

Página interativa para estudar como umidade, instabilidade, levantamento e cisalhamento definem o tipo de tempestade que um ambiente favorece.

**Acesse:** https://tempooeste.github.io

**Uso didático.** Não é ferramenta de alerta nem de previsão. Em situação de risco, siga os avisos do INMET e da Defesa Civil.

## O ambiente de simulação

O simulador representa uma única coluna da atmosfera, da superfície até 16 km, com níveis a cada 50 m. Os controles montam uma sondagem sintética, e todos os índices são calculados sobre ela.

| Ingrediente | O que você ajusta | O que observar |
|---|---|---|
| Umidade | Ponto de orvalho, camada úmida, umidade entre 3 e 6 km | LCL, água precipitável |
| Instabilidade | Temperatura, camada de mistura, tampa, gradientes | CAPE, CIN, LFC, EL, DCAPE |
| Levantamento | Forçamento em altitude, convergência em superfície | Chance relativa de iniciar |
| Cisalhamento | Vento à superfície, cisalhamento, curvatura do hodógrafo | SRH, cisalhamento efetivo, SCP, STP |

## Recursos

- Skew-T e hodógrafo editáveis com o mouse ou o toque
- Oito cenários prontos, do ambiente fraco ao tornádico
- Hemisfério Sul e Hemisfério Norte
- Comparação entre dois cenários
- Análise de sensibilidade de cada índice
- Link do cenário e exportação em PNG e CSV

## Limitações

- As notas de 0 a 100, a chance de iniciar e o modo convectivo são regras didáticas, sem calibração com observações.
- Os índices seguem fórmulas publicadas, mas a implementação não foi comparada com programas de referência, como o SHARPpy.
- Os limiares dos índices compostos vêm sobretudo de dados dos Estados Unidos.
- Não simula nuvens, radar, relevo nem a evolução da tempestade.

## Como executar

Abra `index.html` no navegador. Não há nada para instalar.
