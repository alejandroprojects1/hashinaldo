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

## Controles

| Computador | Celular |
| --- | --- |
| WASD ou setas: mover | Joystick no lado esquerdo da tela |
| Espaço: pular (segure para pular mais alto) | Botão rosa: pular |
| Shift, E ou botão direito: mergulho para frente | Botão roxo: mergulho |
| Mouse: girar a câmera (clique para travar), roda para zoom | Arrastar no lado direito: girar a câmera |
| R: voltar ao checkpoint | Botão ↺ no topo |
| Esc ou P: pausar | Botão de pausa |

## Tecnologia

Um único `index.html` com [Three.js](https://threejs.org/) 0.160 (carregado do jsDelivr). Texturas, sons e efeitos são gerados pelo próprio código, sem imagens externas. Precisa de internet para carregar a biblioteca.

## Rodar localmente

Abra o `index.html` num navegador moderno, ou sirva a pasta:

```bash
python3 -m http.server 8000
```
