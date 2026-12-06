# Protocolo MELK-OA10 (resumo)

- Serviço GATT `0xFFF0`.
- Escrita em `0xFFF3` (write without response).
- Notificações em `0xFFF4`.

Formato de cada comando (9 bytes):

```
7E <len> <cmd> p0 p1 p2 p3 p4 EF
```

`len` normalmente é `07`, ou `04` no brilho e `06` no relógio. Parâmetros não usados valem `FF`, e o `p4` vale `00`.

## Comandos testados na fita

| Função | Comando |
|---|---|
| Ligar / desligar | `7E 07 04 FF 00 01 02 01 EF` / `7E 07 04 00 00 00 02 01 EF` |
| Cor fixa | `7E 07 05 03 RR GG BB 10 EF` |
| Brilho (0–100) | `7E 04 01 BB 01 FF 02 01 EF` |
| Velocidade (0–100) | `7E 07 02 SS FF FF FF 00 EF` |
| Efeito interno (0–212) | `7E 07 03 ID 06 FF FF 00 EF` |
| Microfone da fita liga/desliga | `7E 07 07 01 …` / `7E 07 07 00 …` |
| Sensibilidade do microfone | `7E 07 06 SS FF FF FF 00 EF` |
| Estilo de ritmo (8 estilos) | `7E 07 03 80..87 04 FF FF 00 EF` |
| Cor de música (enviada em tempo real) | `7E 07 05 03 RR GG BB 20 EF` |
| Ordem das cores (gravada) | `7E 07 81 a b c FF 00 EF` (1 = R, 2 = G, 3 = B) |
| Quantidade de pixels (gravada) | `7E 07 21 LO HI 00 FF 00 EF` |
| Acertar relógio | `7E 06 83 hh mm ss diaSemana 00 EF` (0 = domingo) |
| Timer | `7E 07 82 hh mm 00 TIPO MÁSCARA EF` (TIPO 00 = ligar, 01 = desligar; máscara: bit0 = seg … bit6 = dom, bit7 = ativo) |

## Efeitos

- A maioria dos efeitos vem em pares: o `id` roda num sentido e o `id + 1` no sentido contrário.
- Os ids 113–141 e 167–180 são as variações "ponto sobre fundo" e "7 cores sobre fundo".

## O que não funciona na MELK-OA10

- **Modo DIY** (comandos `0x32`, `0x33` e `0x34`): o app oficial só usa esse modo nas MELK-OD, OE, OF, OG e OH. Na OA10, a controladora interpreta mal esses comandos e dispara o efeito automático.
- **Comando `0x0A` ("custom")**: não teve efeito visível.
- **Cor com flag `0x20` sobre um efeito**: troca o efeito por uma cor fixa, sem colorir a animação.

## Comandos que não devem ser enviados

- `7E 07 87 …`: restaura a configuração de fábrica.
- Comandos de senha, pareamento e atualização de firmware.
