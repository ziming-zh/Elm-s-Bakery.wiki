# Risk Assessment 

### Game proposal from P2Team17

## Core

| Feature                         | Time Estimate(h) | Fallback                                                                           |Strategy|
|---------------------------------|------------------|------------------------------------------------------------------------------------|--|
| Character animation             | 3-5              | No view difference for player facing in different directions                      |Keyboard detection & boundary detection  
| Valve manipulation              | 2-4              | Only rotation valve is involved                                                    |Rotation logic & boundary control   
| Flow animation of magic creams  | 6-8              | Not flowing dynamically using DFS but follow a pre-defined direction               |DFS / BFS algorithm & path detection
| Full animation w.r.t. time elapse | 2-4              |/| Integrate all the functions with time          |
| **Total**                         | **13-21**        | /                                              |/|





## Design

| Feature                         | Time Estimate(h) | Fallback                                                     |Strategy|Size|Type|
| ------------------------------- | ---------------- | ------------------------------------------------------------ |--|--|--|
| Map Design for different levels | 5-6              | 3 different maps                                                                   |Logic Design for every level, balancing difficulty, providing hint |<100kB|png|
| UI Design                       | 6-8              | Only basic design such as level info and current progress, no hints for the player |Page Settings, the positions of items, level prompts and hints for passing |<40kB|png|
| Cake Design                     | 3-5              | Only different layers of cakes, no decorations such as candles                     |Cake Layers Design, candles, and other related items in a cake shop |<60kB|png|
| **Total**                       | **14**-**19**    | /                                                            |/|<200kB|/|

## Extra

| Feature                                    | Time Estimate(h) | Fallback |Size|Type|
| ------------------------------------------ | ---------------- | -------- |--|--|
| Poster                                     | 3-4              | /        |/|pdf/png|
| Booklet & Instruction guideline            | 6-8              | /        |/|pdf|
| Video Trailor| 4-6|/|<5MB|mp4|
| Background music or Customized Level (TBD) | 3-5              | BGM only, no sound effect when a cake is successfully made         |<500kB|mp3|
| **Total**                                  | **12**-**17**    | /        |/|