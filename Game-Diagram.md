```mermaid
graph LR
    subgraph GameLoop
        MonoZeldaGame[MonoZeldaGame.cs]
    end

    subgraph Controllers
        KeyboardController[KeyboardController]
        MouseController[MouseController]
        PlayerController[PlayerController]
        EnemyController[EnemyController]
    end

    subgraph SpriteManagement
        SpriteDrawer[SpriteDrawer]
        SpriteDict[SpriteDict]
    end

    subgraph Commands
        GameCommands[GameCommands]
        PlayerCommands[PlayerCommands]
    end

    subgraph GameObjects
        Player[Player]
        Enemy[Enemy]
        Tile[Tile]
    end
    
    MonoZeldaGame --> KeyboardController
    MonoZeldaGame --> MouseController
    MonoZeldaGame --> SpriteDrawer
    MonoZeldaGame --> EnemyController
    SpriteDict --> SpriteDrawer
    GameCommands --> KeyboardController
    GameCommands --> MouseController
    GameCommands --> MonoZeldaGame
    PlayerController --> Player
    PlayerCommands --> PlayerController
    PlayerCommands --> KeyboardController
    PlayerCommands --> MouseController
    EnemyController --> Enemy
    Player --> SpriteDict
    Enemy --> SpriteDict
    Tile --> SpriteDict

```