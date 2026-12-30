# push_swap

*This project has been created as part of the 42 curriculum by pbailly.*

A C program that sorts a list of integers with two stacks and a limited set of moves, using as few moves as possible. It prints the moves to apply. A second program, `checker`, reads them and confirms that the list ends up sorted.

## Build and run

You need `make` and a C compiler.

```bash
git clone https://github.com/Alibababs/push_swap.git
cd push_swap
make
make bonus    # builds checker
```

```bash
./push_swap 4 67 3 87 23
./push_swap 4 67 3 87 23 | ./checker 4 67 3 87 23
```

`checker` prints `OK` if the list is sorted and `KO` if it is not. To count the moves for 100 random numbers:

```bash
ARG=$(shuf -i 1-1000 -n 100 | tr '\n' ' ')
./push_swap $ARG | wc -l
```

Text, duplicates and numbers outside the `int` range print `Error`.

## Moves

| Move | Effect |
| --- | --- |
| `sa` | Swap the first two numbers of stack A |
| `pa`, `pb` | Move the top number to A, or to B |
| `ra`, `rb` | Rotate up: the first number becomes the last |
| `rra`, `rrb` | Rotate down: the last number becomes the first |

`checker` also accepts `sb`, `ss`, `rr` and `rrr`.

## Algorithm

1. Each number gets its rank in the sorted list.
2. The smallest third of stack A goes to stack B. This repeats with the numbers that remain, until A holds only 3. Inside each third, `rb` keeps the smaller half and the larger half apart.
3. The 3 numbers left in A are sorted directly.
4. Numbers come back to A from largest to smallest. For each one, the program rotates B in the shorter direction.
5. When a useful number passes on top of B along the way, it waits at the bottom of A. This saves a second trip.

## Results

Measured on random lists, and every result was checked:

| Numbers | Lists tested | Average moves | Most moves |
| --- | --- | --- | --- |
| 3 | all 6 orders | 1.2 | 2 |
| 5 | all 120 orders | 8.6 | 11 |
| 100 | 300 | 578 | 624 |
| 500 | 100 | 4,966 | 5,266 |

## Project structure

| Path | Content |
| --- | --- |
| `srcs/operations/` | Moves on the stacks |
| `srcs/sort_algo.c` | Main algorithm |
| `srcs/parse_args.c` | Reading and checking the arguments |
| `srcs_bonus/` | `checker` |
| `libft/` | My own C library |
