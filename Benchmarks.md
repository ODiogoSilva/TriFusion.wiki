

## Time (seconds) / RAM (Mb) benchmarks for TriFusion

Operations showing a :exclamation: symbol are scheduled for re-evaluation and eventual improvement

|        | DS1     | DS2    | DS3    | DS4    | DS5     | DS6    | DS7        |
|--------|  :---:  |  :---: | :---:  |:------:|:-------:|:------:|:------:    |
| Files  | 614     | 3093   | 3093   | 3093   | 7378    | 1      | 1          |
| Taxa   | 48      | 48     | 141    | 376    | 29      | 40     | 40         |
| Bases  | ~350k   | 1.25M  | 1.25M  | 1.25M  | ~601k   | 4.5M   | 4.5M       |
| Notes  |         |        |        |        |         |        | Interleave |
|**Parsing**| | | | | |
|*Alignment reading*  |0.8 / **13.7** | 3.4 / **53.6**|6.2 / **86.2** |11.6 / **169.4**|11.5 / **117.8** |1.2 / **10.7** |10.0 / **3.3**    |
|**Main operations**| | | | | |
|*Conversion (nexus)*| 0.7 / **42.5** | 9.7 / **82.7** | 11.1 / **115.4**| 18.7 /  **2.4k**:exclamation: | 96.3 / **147.2** | 1.0 **778.6**:exclamation:| 1.0  / **753.0**:exclamation:|
|*Conversion (interleave)*|0.7 / **43.0**|11.7 / **83.0**|14.6 / **117.0** |38.8 / **4.8k**:exclamation:|98.4/ **147.3**| 4.7 / **1.5k**:exclamation:|4.9 / **1.4k**:exclamation:|
|*Concatenation (only)*|4.7 / **46.9** | 59.0 / **103.0** | 204.6 / **137.2** | 564.2 / **247.9**| 207.7 / **154.0** | 0.8 / **222.4**| 0.8 / **81.0** |

##