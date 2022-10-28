Empty frame for logic block:

![empty_frame](https://user-images.githubusercontent.com/28188300/198232947-6a9a5086-f58c-4335-93bb-0aaee9d9563c.png)

```
    //I
    m_figures[0][0] = 1;
    m_figures[0][1] = 3;
    m_figures[0][2] = 5;
    m_figures[0][3] = 7;
```
![I_block](https://user-images.githubusercontent.com/28188300/198233596-69fb2270-077e-4a30-8912-693a32aae85e.png)

```
    //S
    m_figures[1][0] = 2;
    m_figures[1][1] = 4;
    m_figures[1][2] = 5;
    m_figures[1][3] = 7;
```

![S_block](https://user-images.githubusercontent.com/28188300/198234005-dd89ca6c-3139-4a78-9b17-3a599396bba9.png)

```
    //Z
    m_figures[2][0] = 3;
    m_figures[2][1] = 5;
    m_figures[2][2] = 4;
    m_figures[2][3] = 6;
```
![Z_block](https://user-images.githubusercontent.com/28188300/198234126-02073adc-fc19-41af-a9b8-b9461d8262f0.png)

```
    //T
    m_figures[3][0] = 3;
    m_figures[3][1] = 5;
    m_figures[3][2] = 4;
    m_figures[3][3] = 7;
```
![T_block](https://user-images.githubusercontent.com/28188300/198234480-6a4bbfd0-ffe0-4377-b7ca-632b4ec5125e.png)

```
    //L
    m_figures[4][0] = 2;
    m_figures[4][1] = 3;
    m_figures[4][2] = 5;
    m_figures[4][3] = 7;
```
![L_block](https://user-images.githubusercontent.com/28188300/198234634-bf230343-65f4-46e8-9f9b-5dc6ef170baf.png)

```
    //J
    m_figures[5][0] = 3;
    m_figures[5][1] = 5;
    m_figures[5][2] = 7;
    m_figures[5][3] = 6;
```
![J_block](https://user-images.githubusercontent.com/28188300/198234719-19a15f73-5468-468e-a9c2-4daa4f885f12.png)

```
    //O
    m_figures[6][0] = 2;
    m_figures[6][1] = 3;
    m_figures[6][2] = 4;
    m_figures[6][3] = 5;
```
![O_block](https://user-images.githubusercontent.com/28188300/198234870-d9242d16-10be-423e-a1e9-b9768ed5e8a5.png)

All blocks are kept in ```int m_figures[7][4];```

If you want to expanding frame use this pattern(for 3):
![expand_empty_frame](https://user-images.githubusercontent.com/28188300/198534711-ba8d15df-5860-4ba5-9cec-6cc59a85c51d.png)
