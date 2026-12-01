# Ilhas do Caos

Death run em 3D jogável no navegador, no celular ou no computador. Ajude o **Hashnaldo** a atravessar ilhas flutuantes cheias de obstáculos sem cair no mar.

**Jogar:** https://alejandroprojects1.github.io/hashinaldo/

## Obstáculos

1. Ponte de placas
2. Ilha do varredor: barra baixa para pular e barra alta girando ao contrário
3. Plataformas móveis sobre a água
4. Ilha dos machados pendulares
5. Pisos que caem depois de pisar
6. Disco giratório com barra varredora
7. Corredor de pistões e trampolim
8. Chegada na ilha elevada

São 5 checkpoints, com cronômetro, contador de quedas e recorde salvo no navegador.

- **Fantasma do recorde:** sua melhor corrida vira um Hashnaldo translúcido que corre junto com você.
- **Parciais:** cada checkpoint mostra quanto você está à frente ou atrás do recorde.
- **Música e efeitos** gerados no próprio navegador, com opção de desligar no menu de pausa.

## Perguntas de criptografia

Durante a corrida aparecem perguntas sobre criptografia:

- **Quando:** em cada checkpoint, e ao tocar nas esferas roxas com **?** espalhadas pelo percurso.
- **Pontuação:** acertar tira 3s do tempo (1s se você usou a dica). Errar soma 5s.
- **Explicação:** depois de responder aparece a explicação, e o cronômetro fica parado enquanto você lê.

Temas (36 perguntas, sorteadas sem repetir até acabar o banco):

- Conceitos básicos: texto claro e cifrado, chave, criptoanálise, simétrica e assimétrica, força bruta, análise de frequência, substituição e transposição
- Cifra de César
- Quadrado de Políbio
- Esteganografia
- Cifra de cerca (rail fence)
- Cifra de Atbash

As perguntas de cifra trazem uma dica com o alfabeto deslocado, o quadrado 5×5, o alfabeto espelhado ou um exemplo de zigue-zague. Para editar ou criar perguntas, altere a lista `QUIZ` no `index.html`: a primeira opção é sempre a correta, e as opções são embaralhadas na tela.

## Controles

| Computador | Celular |
| --- | --- |
| WASD ou setas: mover | Joystick no lado esquerdo da tela |
| Espaço: pular (segure para pular mais alto) | Botão rosa: pular |
| Shift, E ou botão direito: mergulho para frente | Botão roxo: mergulho |
| Mouse: girar a câmera (clique para travar), roda para zoom | Arrastar no lado direito: girar a câmera |
| R: voltar ao checkpoint | Botão ↺ no topo |
| Esc ou P: pausar | Botão de pausa |
| 1 a 4: responder, Enter: continuar | Toque na resposta |

## Tecnologia

Um único `index.html` com [Three.js](https://threejs.org/) 0.160 (carregado do jsDelivr). Texturas, sons e efeitos são gerados pelo próprio código, sem imagens externas. Precisa de internet para carregar a biblioteca.

## Rodar localmente

Abra o `index.html` num navegador moderno, ou sirva a pasta:

```bash
python3 -m http.server 8000
```
