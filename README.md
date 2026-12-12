# 42-piscine

C programming exercises from the 42 Piscine.

This repository contains my solutions from the Piscine, the selection bootcamp of 42 school: modules `C00` through `C08` (61 files) and 35 exam practice exercises in `EXAM`. Most exercises implement standalone C functions or headers using only `write` and `malloc`, while `C06` and the `main`-based files in `EXAM` are standalone command-line programs.

## Contents

| Module | Topic | Exercises |
| --- | --- | --- |
| [`C00`](C00) | Basic output and loops (`ex00`-`ex07`) | `ft_putchar.c`, `ft_print_alphabet.c`, `ft_print_reverse_alphabet.c`, `ft_print_numbers.c`, `ft_is_negative.c`, `ft_print_comb.c`, `ft_print_comb2.c`, `ft_putnbr.c` |
| [`C01`](C01) | Pointers, strings, and integer arrays (`ex00`-`ex08`) | `ft_ft.c`, `ft_ultimate_ft.c`, `ft_swap.c`, `ft_div_mod.c`, `ft_ultimate_div_mod.c`, `ft_putstr.c`, `ft_strlen.c`, `ft_rev_int_tab.c`, `ft_sort_int_tab.c` |
| [`C02`](C02) | String copying, character checks, and formatting (`ex00`-`ex11`) | `ft_strcpy.c`, `ft_strncpy.c`, `ft_str_is_alpha.c`, `ft_str_is_numeric.c`, `ft_str_is_lowercase.c`, `ft_str_is_uppercase.c`, `ft_str_is_printable.c`, `ft_strupcase.c`, `ft_strlowcase.c`, `ft_strcapitalize.c`, `ft_strlcpy.c`, `ft_putstr_non_printable.c` |
| [`C03`](C03) | String comparison, concatenation, and search (`ex00`-`ex05`) | `ft_strcmp.c`, `ft_strncmp.c`, `ft_strcat.c`, `ft_strncat.c`, `ft_strstr.c`, `ft_strlcat.c` |
| [`C04`](C04) | String output and integer parsing (`ex00`-`ex03`) | `ft_strlen.c`, `ft_putstr.c`, `ft_putnbr.c`, `ft_atoi.c` |
| [`C05`](C05) | Iteration, recursion, math, and primes (`ex00`-`ex07`) | `ft_iterative_factorial.c`, `ft_recursive_factorial.c`, `ft_iterative_power.c`, `ft_recursive_power.c`, `ft_fibonacci.c`, `ft_sqrt.c`, `ft_is_prime.c`, `ft_find_next_prime.c` |
| [`C06`](C06) | Command-line arguments (`ex00`-`ex03`) | `ft_print_program_name.c`, `ft_print_params.c`, `ft_rev_params.c`, `ft_sort_params.c` |
| [`C07`](C07) | Dynamic memory allocation (`ex00`-`ex03`) | `ft_strdup.c`, `ft_range.c`, `ft_ultimate_range.c`, `ft_strjoin.c` |
| [`C08`](C08) | Header files, macros, and structs (`ex00`-`ex05`) | `ft.h`, `ft_boolean.h`, `ft_abs.h`, `ft_point.h`, `ft_strs_to_tab.c`, `ft_show_tab.c` |
| [`EXAM`](EXAM) | Exam practice (levels 0 to 2) | **Level 0:** `0_aff_a.c`, `0_aff_first_param.c`, `0_aff_last_param.c`, `0_aff_z.c`, `0_ft_countdown.c`, `0_ft_print_numbers.c`, `0_hello.c`, `0_maff_alpha.c`, `0_maff_revalpha.c`, `0_only_a.c`, `0_only_z.c`<br>**Level 1:** `1_first_word.c`, `1_fizzbuzz.c`, `1_ft_putstr.c`, `1_ft_strcpy.c`, `1_ft_strlen.c`, `1_ft_swap.c`, `1_repeat_alpha.c`, `1_rev_print.c`, `1_rot_13.c`, `1_rotone.c`, `1_search_and_replace.c`, `1_ulstr.c`<br>**Level 2:** `2_alpha_mirror.c`, `2_ft_atoi.c`, `2_ft_strcmp.c`, `2_ft_strdup.c`, `2_ft_strrev.c`, `2_inter.c`, `2_is_power_of_2.c`, `2_last_word.c`, `2_max.c`, `2_reverse_bits.c`, `2_union.c`, `2_wdmatch.c` |

## Compiling an exercise

Standalone programs (all of `C06` and the `main`-based files in `EXAM`) can be compiled directly with `cc`. Function-only exercises require a test `main` file.

```sh
$ cc -Wall -Wextra -Werror C06/ex02/ft_rev_params.c -o ft_rev_params
$ ./ft_rev_params one two three
three
two
one
```
