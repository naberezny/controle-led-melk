# Controle LED MELK

Página web para controlar fitas de LED endereçáveis com controladora Bluetooth **MELK** (as mesmas do app **Lotus Lamp X**; testado na MELK-OA10), direto do navegador, sem instalar nada.

**Abrir:** https://naberezny.github.io/controle-led-melk/

É um único arquivo `index.html` que usa a **Web Bluetooth** do Chrome para falar com a controladora.

## Recursos

- **Tutorial e tela de conexão:** na primeira vez, um guia rápido explica como preparar o celular; depois, uma tela só para conectar a fita.

- **Cor sólida:** cores prontas, seletor de qualquer cor (as cores escolhidas ficam salvas em "Minhas cores", com opção de remover) e brilho; a cor também pode entrar na playlist.
- **Efeitos:** todos os 213 efeitos da controladora (inclusive os que nenhum app mostra), organizados em grupos que abrem e fecham (Correndo, Ponto sobre fundo, Cauda, Água, Fluxo, Transição…). Dentro de cada grupo ficam as combinações de cores, com miniatura (incluindo as versões invertidas, cada uma com seu número), velocidade e brilho.
- **Playlist:** monte uma sequência juntando efeitos, com duração e velocidade de cada um, e salve com um nome. Um mini player fixo deixa tocar, parar e adicionar efeitos de qualquer aba.
- **Música:**
  - microfone da própria fita, com 8 estilos e sensibilidade;
  - música pelo microfone do celular, que manda cor e intensidade em tempo real.
- **Timer:** horários para ligar e desligar com dias da semana, e atalhos para desligar daqui a 15 min, 30 min, 1 h ou 2 h.
- **Ajustes avançados** (em tela separada): quantidade de pixels e ordem das cores (RGB, GRB…), que ficam gravadas na controladora.

## Como usar

1. Abra https://naberezny.github.io/controle-led-melk/ no **Chrome** (Android, Windows, macOS ou Linux). No iPhone, use o app **Bluefy**.
2. Feche o app que você usa com a fita (por exemplo, Lotus Lamp X), porque a controladora aceita só uma conexão por vez.
3. Toque em **Conectar** e escolha a fita (o nome começa com MELK ou ELK).

O modo "Música pelo celular" precisa de permissão de microfone e só funciona com a página aberta direto no navegador, fora de iframes.

## Compatibilidade

- Testado numa **MELK-OA10** com fita neon endereçável de 5 m (150 pixels, ordem GRB).
- Outras controladoras `MELK-O*` "Symphony" devem funcionar com a maior parte dos recursos.
- Navegadores sem Web Bluetooth (Safari, Firefox) não funcionam.

## Limitações conhecidas

- A MELK-OA10 **não aceita cores personalizadas dentro das animações**. Os efeitos têm combinações de cores fixas gravadas na controladora.
- O modo DIY do app oficial (cores e animação livres) só existe nas controladoras MELK-OD, OE, OF, OG e OH.
- Também não há comando para controlar LEDs individualmente nesse modelo.

Veja [PROTOCOLO.md](PROTOCOLO.md) para os comandos usados.

## Créditos

- O protocolo base vem do projeto aberto [cheap-leds](https://github.com/nukemberg/cheap-leds) (MIT).
- Os comandos de música, timer, ordem de cores e quantidade de pixels foram confirmados em testes numa fita real.

Projeto não oficial, sem relação com os fabricantes da controladora ou do app.
