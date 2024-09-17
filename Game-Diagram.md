```mermaid
graph TD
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
    A --> F
    E --> D
    G --> B
    G --> C
    G --> F
    F --> H
    I --> F
```