# Energias em Batalha

<p align="center">
  <img src="Assets/2764206a-6ef1-4afd-a92b-7efbcc0ed7dd.png" alt="Logo do Energias em Batalha" width="420">
</p>

Jogo de cartas educativo sobre consumo de energia, feito em Unity e C#. Escolhas sustentáveis (cartas do "Bem") enfrentam o desperdício e a poluição (cartas do "Mal") em batalhas por turnos contra um oponente controlado por IA.

Projeto final da disciplina Engenharia de Software I da UFVJM, desenvolvido durante o curso da Udemy *Learn To Create a Card Combat Game With Unity & C#*.

https://github.com/user-attachments/assets/d5882d13-cb66-4bd1-8299-a96f95fc33f0

## Como se joga

- Vence quem levar a vida do oponente de 50 pontos a zero. Cada lado joga com um baralho de 20 cartas.
- As cartas do "Bem" são baratas e defensivas. As do "Mal" causam muito dano, mas custam muita energia.
- A energia por turno varia de 10 a 12 pontos, para equilibrar a vantagem de quem começa.
- São três arenas: Campo do Consumo Consciente (fácil), Jardim da Energia Verde (médio) e Arena Azul da Energia Limpa (difícil).
- O combate é posicional: cada carta ataca a carta à sua frente ou, se não houver carta, atinge direto a vida do oponente.

Painel de regras do jogo:

![Painel de regras: ataque, defesa, energia e a diferença entre as cartas do Bem e do Mal](Assets/FUNDO%20REMOVIDO.png)

## Como funciona

| Script | Responsabilidade |
| --- | --- |
| `BattleController` | Fases do turno (vez do jogador, ataque do jogador, vez do oponente, ataque do oponente), energia, vida e tela de resultado |
| `EnemyController` | Oponente controlado por IA, com quatro comportamentos: jogar direto do baralho, aleatório, defensivo e agressivo |
| `DeckController`, `HandController` | Embaralhamento, compra de cartas e organização da mão do jogador |
| `Card`, `CardScriptableObject` | Comportamento das cartas e dados de cada carta, guardados como ScriptableObjects |
| `CardPointsController`, `CardPlacePoint` | Posições do tabuleiro e resolução dos ataques |
| `UIController`, `UIDamageIndicator` | Interface, números de dano, menu de pausa e troca de cenas |
| `AudioManager`, `AMLoader` | Música e efeitos sonoros que continuam entre as cenas |
| `MainMenu`, `BattleSelectButton` | Menu principal e seleção de arena |

## Estrutura do projeto

```
Assets/
├── Scripts/        Lógica do jogo (C#)
├── Cards/          As 20 cartas, como ScriptableObjects
├── Characters/     Ilustrações das cartas
├── Scenes/         Main Menu, Battle Select e Battle 1 a 3
├── Prefabs/        Prefabs da carta, do tabuleiro, da interface e do áudio
├── Card Model/     Modelo 3D da carta, materiais e shader holográfico
├── Settings/       Configurações do Universal Render Pipeline (URP)
└── Animations/, Audio/, Backgrounds/, Card Font/, Materials/, TextMesh Pro/, UI/
ProjectSettings/    Configurações do projeto Unity
```

## Como rodar

1. Instale o Unity 2021.3.0f1 (2021.3 LTS) pelo Unity Hub.
2. Clone este repositório e adicione a pasta no Unity Hub.
3. Abra `Assets/Scenes/Main Menu.unity` e clique em Play.

## Créditos

- Botões da interface: [UI Pack da Kenney](https://kenney.nl) (CC0).
- Fontes: PT Sans e Liberation Sans (SIL Open Font License). Os sprites EmojiOne vêm com o TextMesh Pro; veja `Assets/TextMesh Pro/Sprites/EmojiOne Attribution.txt`.
- Os demais recursos de arte e áudio pertencem aos seus respectivos autores.
