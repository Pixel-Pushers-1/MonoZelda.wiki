```mermaid
graph LR
    subgraph GameLoop
        A[MonoZeldaGame.cs]
    end

    subgraph Controllers
        B[KeyboardController]
        C[MouseController]
        F[PlayerController]
        L[EnemyController]
    end

    subgraph SpriteManagement
        D[SpriteDrawer]
        E[SpriteDict]
    end

    subgraph Commands
        G[GameCommands]
        I[PlayerCommands]
    end

    subgraph GameObjects
        H[Player]
        J[Enemy]
        K[Tile]
    end
    
    A --> B
    A --> C
    A --> D
    A --> L
    E --> D
    G --> B
    G --> C
    G --> A
    F --> H
    I --> F
    I --> B
    I --> C
    L --> J
    H --> E
    J --> E
    K --> E


```