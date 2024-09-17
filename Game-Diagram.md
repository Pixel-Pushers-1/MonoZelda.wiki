```mermaid
graph TD;
    A[MonoZeldaGame.cs]
    B[KeyboardController]
    C[MouseController]
    D[SpriteDrawer]
    E[SpriteDict]
    F[PlayerController]
    G[Command]
    
    A --> B
    A --> C
    A --> D
    A --> F
    E --> D
    G --> B
    G --> C
    G --> F
```