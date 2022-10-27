```
    const int Game::COUNT_OF_COLORS = 10;
    const int Game::COUNT_OF_FIGURES = 7;
    const int Game::COUNT_OF_BLOCKS = 4;
    ...
    srand(time(0)); // For every different seed value used in a call to srand, the pseudo-random number generator can be expected to generate 
                   //    a different succession of results in the subsequent calls to [rand](https://cplusplus.com/rand).
    m_colorNum = (rand() % (Game::COUNT_OF_COLORS - 1)) + 1;
    int n = rand() % Game::COUNT_OF_FIGURES;
    for (int i = 0; i < Game::COUNT_OF_BLOCKS; i++)
    {
        m_a[i].x = (m_figures[n][i] % 2) + BOARD_WIDTH/2-1;
        m_a[i].y = m_figures[n][i] / 2;
    }

```
![Z_block](https://user-images.githubusercontent.com/28188300/198272214-beef974d-40eb-4f67-900c-d2a120ec6556.png)

```
    //Z
    m_figures[2][0] = 3;
    m_figures[2][1] = 5;
    m_figures[2][2] = 4;
    m_figures[2][3] = 6;
```
i = 0, n = 2, BOARD_WIDTH = 10

```
        m_a[0].x = (m_figures[2][0] % 2) + 10/2-1 =(3%2)+4 = 5;
        m_a[0].y = m_figures[2][0] / 2 = 3/2 = 1;
```
i = 1, n = 2, BOARD_WIDTH = 10
```
        m_a[1].x = (m_figures[2][1] % 2) + 10/2-1 =(5%2)+4 = 5;
        m_a[1].y = m_figures[2][1] / 2 = 5/2 = 2;
```
i = 2, n = 2, BOARD_WIDTH = 10
```
        m_a[2].x = (m_figures[2][2] % 2) + 10/2-1 =(4%2)+4 = 4;
        m_a[2].y = m_figures[2][2] / 2 = 4/2 = 2;
```
i = 3, n = 2, BOARD_WIDTH = 10
```
        m_a[3].x = (m_figures[2][3] % 2) + 10/2-1 =(6%2)+4 = 4;
        m_a[3].y = m_figures[2][3] / 2 = 6/2 = 3;
```
 Generated points:
a[0] = {5, 1}
a[1] = {5, 2}
a[2] = {4, 2}
a[3] = {4, 3}
