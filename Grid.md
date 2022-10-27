![grid](https://user-images.githubusercontent.com/28188300/198268331-de672695-1f92-4134-a7a8-f603ea18c766.png)
```
    const int BOARD_HEIGHT = 20;
    const int BOARD_WIDTH  = 10;
    ...
    int m_field[20][10]; //represent state of grid, 0 => empty space, others number means 'busy cell'
```
Set empty grid(all values are zero):
```
    for(int i = 0; i < BOARD_HEIGHT; ++i)
    {
        for(int j = 0; j < BOARD_WIDTH; ++j)
        {
            m_field[i][j] = 0;
        }
    }
```