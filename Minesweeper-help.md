# For example :
## 99 grids max
```
-----------------
|01 |02S|02M|04 |
-----------------
|05 |06 |07S|01M|
-----------------
|   |01M|01M|01M|
-----------------
|   |   |   |   |
-----------------
```
## 999 grids max
```
---------------------
|001 |002S| 2M |004 |
---------------------
|005 |006 |007S| 1M |
---------------------
|    | 1M | 1M | 1M |
---------------------
|    |    |    |    |
---------------------
```
# Represent for :
|Strings(texts)|Represent|
|:--|:--|
|Some numbers plus a space|Undigged grids|
|Some numbers plus “**```M```**” |Digged grids,and the numbers show how many mines in the 3*3 squeres|
|Nothing|Digged grids,and there is no mines in the 3*3 squeres|
|Some numbers plus “**```S```**”|Marked undigged grids|
|Some numbers plus “**```?```**”|Marked undigged grids with questions or problems|
|“**```M```**”|Show the mines when you lose a game and you're not mark it|
|“**```M √```**”|Show the mines when you lose a game and you're mark it correctly|
|“**```M ×```**”|When you lose a game,show the wrong marks(marks with no mines)|