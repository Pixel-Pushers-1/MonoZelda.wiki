```mermaid
graph LR
    subgraph GameLoop
        A[MonoZeldaGame.cs]
    end

    subgraph Controllers
        B[KeyboardController]
        C[MouseController]
        F[PlayerController]
        H[Player]
    end

    subgraph SpriteManagement
        D[SpriteDrawer]
        E[SpriteDict]
    end

    subgraph Commands
        G[GameCommands]
        I[PlayerCommand]
    end
    
    A --> B
    A --> C
    A --> D
    E --> D
    G --> B
    G --> C
    F --> H
    I --> F
    I --> B
    I --> C

```