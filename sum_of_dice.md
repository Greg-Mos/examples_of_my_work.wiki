```python
# get the probability of distribution of sums from rolling two six-sided fair dice
>>> probability_of_sums_from_rolling_dice(n_sides=6, n_dice=2)
      Roll  Sum
0   (1, 1)    2
1   (1, 2)    3
2   (1, 3)    4
3   (1, 4)    5
4   (1, 5)    6
5   (1, 6)    7
6   (2, 1)    3
7   (2, 2)    4
8   (2, 3)    5
9   (2, 4)    6
10  (2, 5)    7
11  (2, 6)    8
12  (3, 1)    4
13  (3, 2)    5
14  (3, 3)    6
15  (3, 4)    7
16  (3, 5)    8
17  (3, 6)    9
18  (4, 1)    5
19  (4, 2)    6
20  (4, 3)    7
21  (4, 4)    8
22  (4, 5)    9
23  (4, 6)   10
24  (5, 1)    6
25  (5, 2)    7
26  (5, 3)    8
27  (5, 4)    9
28  (5, 5)   10
29  (5, 6)   11
30  (6, 1)    7
31  (6, 2)    8
32  (6, 3)    9
33  (6, 4)   10
34  (6, 5)   11
35  (6, 6)   12
```

![Fig1](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/sum_of_dice/Figure_1.png)

```python
# get the probability of distribution of sums from rolling two ten-sided fair dice
>>> probability_of_sums_from_rolling_dice(n_sides=10, n_dice=2)
        Roll  Sum
0     (1, 1)    2
1     (1, 2)    3
2     (1, 3)    4
3     (1, 4)    5
4     (1, 5)    6
..       ...  ...
95   (10, 6)   16
96   (10, 7)   17
97   (10, 8)   18
98   (10, 9)   19
99  (10, 10)   20

[100 rows x 2 columns]
```
![Fig2](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/sum_of_dice/Figure_2.png)

```python
# get the probability of distribution of sums from rolling three six-sided fair dice
>>> probability_of_sums_from_rolling_dice(n_sides=6, n_dice=3)
Roll  Sum
0    (1, 1, 1)    3
1    (1, 1, 2)    4
2    (1, 1, 3)    5
3    (1, 1, 4)    6
4    (1, 1, 5)    7
..         ...  ...
211  (6, 6, 2)   14
212  (6, 6, 3)   15
213  (6, 6, 4)   16
214  (6, 6, 5)   17
215  (6, 6, 6)   18

[216 rows x 2 columns]
```
![Fig3](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/sum_of_dice/Figure_3.png)