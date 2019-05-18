# Examples

The examples below demonstrate how some command-line tasks can be performed with shell-functools. Note that we are not implying that the shell-functools solutions are better in any sense (conciseness, speed, etc.).

## Replacing `awk`

Given the following file `scores.txt`:
```
Alice 8
Bob 6
Eve 2
Mallory 10
Trent 4
```

We can get all students with a score greater or equals (`ge`) 6:
```
▶ cat scores.txt | map split " " | filter -c2 ge 6
Alice	8
Bob	6
Mallory	10
```

We could also compute the sum of all scores:
```
▶ cat scores.txt | map split " " | foldl1 -c2 add          
30
```

## Replacing `grep`

`grep ^pattern` => `filter starts_with pattern`