# Training plan: Olimpiada Informática, 21 January

Each day lists its problems, what each one asks, and the example input/output from the PDF. Write your program, run it on the example input, and check that your output matches **exactly**.

**Abbreviations used below**
- **UA I–VI**: Olimpiada Informática de la Universidad de Alicante, editions I (2014) to VI (2019).
- **OICV 2022–2026**: Olimpiada Informática de la Comunitat Valenciana. These are the real contest format.

**Python tips**
- Read all of the input at once with `import sys; data = sys.stdin.read().split()`. It doesn't matter how the input is split into lines.
- Truncating to 2 decimals: `int(x * 100) / 100`, printed with `f"{v:.2f}"`. Rounding: `f"{x:.2f}"`.
- Some UA problems are interactive (they print questions like "Introduce movimiento:"). For those, the example below is a sample run, not a fixed output.

---

## Sat 19 Dec — UA II (2015)

### 1. Dibujar figura
Ask for a number of lines and draw a figure with `' '`, `'*'` and `'o'`. Each `print` may output only one character.
**Example:** the figure is an image in the PDF (example for 6 rows). Look at it before you start.

### 2. Número mínimo de monedas
Given an amount in cents, print the minimum number of coins (1c, 2c, 5c, 10c, 20c, 50c, 1€, 2€) and how many of each.
```
Indique cantidad de céntimos: 487
Monedas necesarias: 7
2 de 2 euros
1 de 50 céntimos
1 de 20 céntimos
1 de 10 céntimos
1 de 5 céntimos
1 de 2 céntimos
```

### 3. Número del César
Encrypt or decrypt text by shifting each letter `n` positions, wrapping around the alphabet.
```
¿Quieres cifrar o descifrar? (c/d): c
Número del César: 3
Cadena: abcdefghijklmnopqrstuvwxyz
Resultado: defghijklmnopqrstuvwxyzabc
```

---

## Sun 20 Dec — UA II (2015) and UA III (2016)

### 4. Piedra, Papel, Tijera (UA II)
Play rock-paper-scissors against a random computer choice (`random.randint(0, 2)`).
```
¿Piedra, papel o tijera? (p/a/t): p
El ordenador ha elegido: Papel
¡Has perdido!
```

### 5. Adivinar número (UA II)
The computer guesses your number (0–100) in at most 10 tries, using your answers `>`, `<`, `=`. Hint: binary search.
```
Piensa un número
¿Has pensado ya tú número?
Creo que es el: 50
¿Es mayor, menor o he acertado? (>/</=): >
Creo que es el: 75
¿Es mayor, menor o he acertado? (>/</=): =
¡Bien, he ganado!
```

### 6. Palabras secretas (UA III)
Encode (`c`) or decode (`d`) a word by shifting letters by a seed number. Characters that aren't letters are copied unchanged.
```
codificar  HOLA!!!  semilla 5  ->  MTQF!!!
decodificar FINTX   semilla 5  ->  ADIOS
```

### 7. Dibujar rectángulo (UA III)
Ask for a character, rows, columns and C (outline) or R (filled), then draw the rectangle.
```
Introduce un carácter: +
Número de filas: 5
Número de columnas: 6
Contorno o Relleno (C o R): C
++++++
+    +
+    +
+    +
++++++
```

---

## Mon 21 Dec — Primes day

### 8. Calculador de números primos (UA IV, 2017)
Print all primes from 2 to m.
```
Introduzca el valor m: 21
Números primos: 2 3 5 7 11 13 17 19
```

### 9. OOIICCVV (OICV 2023)
For each case, read four numbers `no ni nc nv` and print that many O's, I's, C's and V's.
**Input**
```
4
1 1 1 1
2 2 2 2
1 3 4 2
0 2 0 1
```
**Output**
```
OICV
OOIICCVV
OIIICCCCVV
IIV
```

### 10. Primos (OICV 2024)
For each case `n k`: if `k = 0`, print SI or NO (is n prime?). If `k > 0`, print the k primes bigger than n.
**Input**
```
4
17 0
12 0
12 4
17 3
```
**Output**
```
SI
NO
13 17 19 23
19 23 29
```

---

## Wed 23 Dec

### 11. Comprobador de ISBN (UA IV, 2017)
An ISBN is valid if 10·d1 + 9·d2 + … + 1·d10 is a multiple of 11 (`X` = 10). Part 2: if one digit is `?`, find it.
```
Introduzca ISBN: 0201103311
El ISBN es válido
Introduzca ISBN: 0201103411
El ISBN no es válido
Introduzca ISBN: 15688?111X
El dígito que falta es 1
```

### 12. Carrera de canguros (UA V, 2018)
Two kangaroos have a start position and a jump length. Do they ever land on the same spot at the same time?
```
Posición inicial canguro 1: 0
Longitud de salto canguro 1: 3
Posición inicial canguro 2: 4
Longitud de salto canguro 2: 2
Alcanza? SI
```
```
Posición inicial canguro 1: 0
Longitud de salto canguro 1: 2
Posición inicial canguro 2: 5
Longitud de salto canguro 2: 3
Alcanza? NO
```

---

## Thu 24 Dec — light day

### 13. Multiplicaciones de tres cifras (UA V, 2018)
Show a 3-digit × 3-digit multiplication step by step, like on paper.
```
Introduce el multiplicando (3 cifras): 367
Introduce el multiplicador (3 cifras): 251
El producto de la multiplicación es: 92117
El proceso es:
     367
   x 251
--------
     367
   1835x
   734xx
--------
   92117
```
(Check the exact alignment in the PDF.)

---

## Fri 25 Dec — rest 🎄

---

## Sat 26 Dec

### 14. Recuento de Borda (UA III, 2016)
Every ballot ranks n candidates. Position i gets n−i points. Print the p candidates with the most points. Ties go in the order of the candidate list. With no ballots, print `VOTACION ANULADA`. Read until the end of input.
**Input**
```
Borda
1
4
Pablo Rivera
Albert Sanchez
Pedro Iglesias
Mariano Garzon
1 4 2 3
2 3 1 4
3 2 1 4
4 2 3 1
4 3 2 1
1 4 2 3
```
**Output**
```
Albert Sanchez
```
With p = 2: `Albert Sanchez`, `Mariano Garzon`. With p = 3, add `Pablo Rivera`.

---

## Sun 27 Dec

### 15. Sopa de letras (UA IV, 2017)
Find each word in a letter grid (horizontal or vertical, both directions, case-insensitive). Print the row and column of its first letter. If a word appears more than once, use the occurrence nearest the top-left.
**Input**
```
8 11
abcDEFGhigg
hEbkWalDorf
FtaAwaldORm
FtmimrLqsrc
byBArBeTTYv
KlIbqwikomk
strEBGadhrb
yUiqlxcnBjk
4
Waldorf
Bambi
Betty
Dagbert
```
**Output**
```
2 5
2 3
1 2
7 8
```

---

## Mon 28 Dec

### 16. Juego de dados (UA VI, 2019)
Read 4 dice (6 faces each, values 1–8). Do dice 1+2 give every sum with the same frequency as dice 3+4?
```
Input A:              Input B:              Input C:
1 2 3 4 5 6           1 2 3 4 5 6           1 1 1 2 2 2
1 2 3 4 5 6           1 2 3 4 5 6           3 3 3 4 4 4
1 2 2 3 3 4           1 2 2 3 3 4           2 2 2 3 3 3
1 3 4 5 6 8           1 2 3 4 5 6           2 2 2 3 3 3
Output: Juego justo   Juego injusto         Juego justo
```

### 17. Números Perfectos y Ambiciosos (OICV 2022)
For each number (< 1000), print `P` if it is perfect (sum of proper divisors = itself) or `A` if it is "ambitious" (its aliquot sequence reaches a perfect number). Otherwise print `N`. A sequence with more than 10 terms doesn't count as ambitious.
The PDF text has no example input. This one is built from the examples in the statement (6 is perfect; 95 → 25 → 6 is ambitious; 15 → 9 → 4 → 3 → 1 is neither):
**Input**
```
3
6
95
15
```
**Output**
```
P
A
N
```

---

## Tue 29 Dec

### 18. Grandes números (UA V, 2018)
Read two positive integers with up to 1000 digits. Print each abbreviated (first 5 digits + `...` + last 5, or in full if it has ≤ 10 digits), then print their full sum. **Do the addition digit by digit with lists.** That's the point of the exercise, even though Python's `int` could do it directly.
```
Gran número 1: 12309...00001
Gran número 2: 12309...00002
Suma:
(the full sum, see PDF)
```

---

## Wed 30 Dec — UA I (2014)

### 19. El juego del Tic-tac-toe
Two players take turns entering `fila columna` (1–3). Reject invalid moves, show the board after each move, and detect a win or a draw. See the sample run in the PDF.

### 20. El juego de la vida
Conway's Game of Life on a toroidal (wrap-around) N×M board. The user chooses the "survive" and "birth" neighbour counts and the number of generations.
Start: 4×4 board with live cells (2,2), (2,3), (3,3), (3,4); survive = `2 3`, birth = `3`:
```
inicial      gen 1        gen 2        gen 3
----         ----         --#-         -###
-##-         -###         -#-#         -#-#
--##         -###         -#-#         -#-#
----         ----         --#-         -###
```

---

## Thu 31 Dec — light day

### 21. Con corazón (OICV 2024)
Smooth a signal with a moving average of k points (k odd), **rounded** to the nearest integer. Option 0: leave the edges unchanged. Option 1: extend the first and last values outwards.
**Input / Output 1**
```
0 27 3
0 2 1 4 16 3 -1 0 1 2 1 -2 -5 3 8 15 30 60 55 40 28 12 -1 -10 -6 -4 1
->
0 1 2 7 8 6 1 0 1 1 0 -2 -1 2 9 18 35 48 52 41 27 13 0 -6 -7 -3 1
```
**Input / Output 2**
```
1 27 3
0 2 1 4 16 3 -1 0 1 2 1 -2 -5 3 8 15 30 60 55 40 28 12 -1 -10 -6 -4 1
->
1 1 2 7 8 6 1 0 1 1 0 -2 -1 2 9 18 35 48 52 41 27 13 0 -6 -7 -3 -1
```
(With `k = 1`, the output equals the input.) Careful: Python's `round()` rounds 2.5 to 2. Check which rounding the examples expect.

---

## Fri 1 Jan — rest 🎉

---

## Sat 2 Jan

### 22. Monumentos (OICV 2023)
Read a version number and Roman numerals until `RIP`. Version 0: print how many there are. Version 1: print the oldest year as a normal number (no CM/CD/XC/XL/IX/IV). Version 2: print the two oldest years in Roman numerals (any valid numeral).
```
0 MM MCLXVII MDCCXV RIP          ->  3
1 MM MCLXVII MDCCXV RIP          ->  1167
2 MCDXCII MMXXII CMXLIX MCMLXXXIV RIP  ->  CMXLIX MCDXCII
```

### 23. Batalla de samuráis (UA VI, 2019)
Each team has 7 samurai whose powers must add up to 30. The fight starts at a random samurai and goes in order. The weaker one dies, and both die on a tie. A team loses when more than half of its samurai are dead.
```
> Equipo 1
> Introduce potencia de los samurai: 1 3 5 5 7 8 2
> Error no suma 30 la potencia total
> Introduce potencia de los samurai: 1 3 5 5 7 8 1
> Perfecto, equipo completado
> Equipo 2
> Introduce potencia de los samurai: 6 6 6 6 1 1 4
> Perfecto, equipo completado
> Empieza Batalla
> Empezamos batalla con samurai 3
> Samurai 3. Gana jugador 2. 5 vs 6
> Samurai 4. Gana jugador 2. 5 vs 6
> Samurai 5. Gana jugador 1. 7 vs 1
> Samurai 6. Gana jugador 1. 8 vs 1
> Samurai 7. Gana jugador 2. 1 vs 4
> Samurai 1. Gana jugador 2. 1 vs 6
> El equipo 2 vence, el jugador 1 tiene 4 bajas.
```

---

## Sun 3 Jan

### 24. ¡Están vivos! (OICV 2023)
Simulate creatures in a vector (0 = food, 1 = child, 2 = adult, 3 = adult with child) for It iterations, following 4 rules (read them carefully in the PDF). Print every state, including the first. Build each new state in a **new** list.
**Input / Output 1**
```
6 1
0 0 1 2 0 0
->
0 0 1 2 0 0
0 0 2 2 0 0
```
**Input / Output 2**
```
10 6
0 0 0 0 0 2 2 0 0 0
->
0 0 0 0 0 2 2 0 0 0
0 0 0 0 1 3 3 0 0 0
0 0 0 0 2 2 2 0 0 0
0 0 0 1 3 3 2 0 0 0
0 0 0 2 2 2 2 0 0 0
0 0 1 3 3 3 3 1 0 0
0 0 2 2 0 0 2 2 0 0
```
**Input / Output 3**
```
12 5
2 2 0 0 1 3 3 1 2 2 2 0
->
2 2 0 0 1 3 3 1 2 2 2 0
3 3 1 0 2 2 0 0 2 3 3 1
0 2 2 1 3 3 0 0 2 2 0 0
1 3 3 0 2 2 0 1 3 3 0 0
0 2 2 1 3 3 0 2 2 2 0 0
1 3 3 0 2 2 1 3 3 2 0 0
```

---

## Mon 4 Jan

### 25. Laberinto aritmético (OICV 2024)
Start at an arrow and follow the arrows (`^ v < >`). Collect the digits and operators you pass, compute the result when you reach `@`, and print it. Print `SIN SOLUCION` if you leave the board, loop forever, or the operation sequence is invalid.
**Input**
```
5 6
0 1
0>03v0
>v00+0
=0v40<
0@*0>^
^2<000
```
**Output**
```
14
```
(Path: (3 + 4) * 2 = 14. To detect an endless loop, remember each (row, column, direction) you've already visited.)

---

## Tue 5 Jan

### 26. Concierto (OICV 2024)
A circular list of 12 bands (in the PDF). Starting from a given band, choose N bands in list order, with each jump ≤ S positions and at most one full lap, ending back at the first band. Count the possible concerts.
**Input**
```
Aitana
4
3
```
**Output**
```
1
```
(The only option is [Aitana, Dorian, Love of Lesbian, The Killers, Aitana].) Use recursion: from the current position, try jumps of 1..S.

---

## Wed 6 Jan

### 27. Juego automático de Tic-tac-toe (UA I, 2014)
Add a computer player "Joshua" (plays `x`) to problem 19. It must choose the best move by looking at all of the opponent's possible replies: **minimax**. See the sample run in the PDF.

---

## Fri 8 Jan

### 28. La maleta de medicamentos (OICV 2023)
Up to 5 types of medicine boxes, each with a volume, a value and a minimum number of boxes. Maximise the total value without going over the case's capacity. Idea: put the minimum boxes in first, then do an **unbounded knapsack** on the space that's left.
**Input**
```
3 10000
135 8 10
190 11 4
20 1 9
```
**Output**
```
589
```

---

## Sat 9 Jan

### 29. Exposición de pinturas (OICV 2024)
Given up to 10 rectangles (corners in 0–99), print the perimeter of their union. Idea: mark each 1×1 cell on a 100×100 grid, then count the cell edges that border an empty cell.
```
Example 1:            Example 2:     Example 3:     Example 4:
4                     2              2              2
2 3 5 8               1 1 4 4        1 1 5 5        2 2 7 7
4 6 10 12             5 5 8 8        3 3 8 8        3 3 6 6
9 5 13 9
7 2 11 4
Output: 54            24             28             20
```

### 30. La búsqueda del tesoro (UA III, 2016)
A text adventure on a map of rooms 0–5 (the map is a figure in the PDF). A vampire and a treasure are placed randomly. Move with N/E/S/O until you find one of them. Reject invalid directions.
```
Estás en la habitación: 0
¿A dónde quieres ir? ["N", "E"] > E
Has escogido la dirección: Este
Y te mueves a la habitación: 1
...
Has encontrado el tesoro!!
```

---

## Sun 10 Jan — 📝 PRACTICE EXAM 1: OICV 2025, 3 hours

Do the 4 problems without looking at the examples below first. Use them afterwards to check your work.

### E1. Streamer Stats Challenge
For each streamer, print the peak viewers, the "most hyped" moment (highest messages/viewers ratio) and the longest run of rising viewers. Then print the three awards.
**Input**
```
3
Rubius 4 1000 500 1500 800 2000 1200 1800 1000
Ibai 3 2500 1500 3000 2000 2800 1800
Auronplay 5 1200 600 1300 700 1100 500 1400 800 1600 1000
```
**Output**
```
Rubius
MAX= 2000
HYPE= 3 (0.60)
RACHA= 3
Ibai
MAX= 3000
HYPE= 2 (0.67)
RACHA= 2
Auronplay
MAX= 1600
HYPE= 5 (0.62)
RACHA= 3
PREMIOS ESLAND
PREMIO AUDIENCIA Ibai (3000)
PREMIO RATIO Ibai (0.64)
PREMIO CONSTANTE Ibai (16.67)
```
More examples:
```
1
ElRubius 5 1000 100 1500 200 2000 300 2500 400 3000 500
->
ElRubius
MAX= 3000
HYPE= 5 (0.17)
RACHA= 5
PREMIOS ESLAND
PREMIO AUDIENCIA ElRubius (3000)
PREMIO RATIO ElRubius (0.14)
PREMIO CONSTANTE ElRubius (66.67)
```
```
1
Ibai 4 5000 1000 1000 800 8000 2000 2000 1000
->
Ibai
MAX= 8000
HYPE= 2 (0.80)
RACHA= 2
PREMIOS ESLAND
PREMIO AUDIENCIA Ibai (8000)
PREMIO RATIO Ibai (0.44)
PREMIO CONSTANTE Ibai (87.50)
```

### E2. El emperador de 'words'
Score each word against the original. Every shared k-letter sequence is worth k points, and each sequence counts only once. A word is disqualified (−1) if it shares a sequence of length n, or if it is shorter than n. Print the words sorted by score, keeping the input order on ties.
```
1 maneras nevera              ->  nevera -1
1 nevera tetera               ->  tetera -1
2 nevera horno                ->  horno 2
3 nevera eva                  ->  eva 5
4 nevera tetera tartera       ->  tetera 10 / tartera 10
3 nevera tetera frigorifico   ->  frigorifico 1 / tetera -1
4 nevera tetera frigorifico   ->  tetera 10 / frigorifico 1
```
(`/` means a new line.)

### E3. Viajando con números en la cabeza
Chained numbers: each number starts with the last half of the previous one's digits (rounded up for odd lengths: 236 → 36…), and leading zeros count. Mode 1: is the sequence valid? Mode 2: the same, but every number must also be prime and none can repeat. Mode 3: build the chain from a starting prime, always choosing the largest unused prime.
**Mode 1**
```
1
6
4 236 360 601 018
4 236 360 601 18
5 9826 2671 7182 8254 5479
4 223 231 305 153
7 9826 2671 7182 8254 5426 2671 7119
4 9826 2671 718 1821
->
1
0
1
0
0
0
```
**Mode 2**
```
2
5
4 223 233 337 379
4 223 239 937 373
7 9829 2939 3929 2939 3911 1103 0311
5 3929 2939 3911 1103 311
4 9829 2939 3939 3929
->
1
0
0
0
0
```
**Mode 3**
```
3
3
13
701
1234
->
7 13 37 79 97 73 31 19
11 701 019 199 997 977 773 739 397 971 719 197
0
```
(Numbers go up to 2,000,000, so use a **sieve of Eratosthenes**.)

### E4. Sudoku Checker (statement in Valencian)
Read the mode (1 or 2) and a 9×9 grid (0 = empty). Print `OK` or `ERROR`. In mode 2, if there's an error, also print the grid with every correct, non-duplicated cell replaced by `.`.
**Input**
```
1
9 2 3 7 6 1 8 4 5
5 4 6 8 9 2 3 7 1
8 1 7 5 4 3 9 6 2
7 6 9 2 5 4 1 3 8
1 3 5 9 8 6 4 2 7
4 8 2 1 3 7 6 5 9
2 7 4 3 1 9 5 8 6
6 9 8 4 7 5 2 1 3
3 5 1 6 2 8 7 9 4
```
**Output:** `OK`

**Input**
```
2
1 2 3 4 5 6 7 8 9
2 0 4 5 6 7 8 9 1
3 4 5 0 7 8 9 1 2
4 5 6 7 8 9 1 2 3
5 6 7 8 9 1 9 3 4
6 7 8 9 1 0 3 4 5
7 8 9 1 2 3 4 1 6
8 9 1 2 3 4 5 6 7
9 1 2 3 4 5 6 7 8
```
**Output**
```
ERROR
. 2 3 . 5 6 . 8 9
2 0 4 5 6 7 8 9 1
3 4 . 0 7 . 9 1 .
. 5 6 . 8 9 . . 3
5 6 7 8 9 1 9 3 4
6 7 . 9 1 0 3 4 .
. 8 9 1 2 3 . 1 6
8 9 1 2 3 4 . 6 7
9 1 . 3 4 . 6 7 .
```

---

## Mon 11 Jan

- **Review exam 1.** Fix every problem until all the examples above pass.

### 31. Conecta 4 (UA VI, 2019)
Connect Four on an n×n board, one player against the computer. Pieces drop to the lowest free cell. Check 4 in a row horizontally, vertically and on both diagonals. Show the board before each move. See the sample run in the PDF.

---

## Fri 15 Jan

### 32. Zona de bajas emisiones (OICV 2023)
Pollution stations measure levels in each time slot. A slot's **scenario** depends on the second-highest reading: < 180 → 1, ≥ 180 → 2, ≥ 200 → 3, ≥ 400 → 4, ≥ 500 → 5. Caso 1: print the scenarios for the requested days. Caso 2: score each vehicle's hours in the zone using Tabla 3 in the PDF (the first penalised hour is free).
**Caso 1 input**
```
3 3 5
1 1 505 699 34 88 614
1 2 535 391 493 84 472
1 3 373 401 34 480 285
3 1 55 468 98 611 367
3 2 313 367 187 688 673
3 3 328 393 456 510 30
2 1 678 386 214 425 227
2 2 77 387 582 348 25
2 3 505 587 260 573 207
1
1
3
2
```
**Output**
```
1 5 4 1 1 4
3 3 3 2 5 3
2 5 3 3 4 3
```
(The first line is missing from the PDF text. I worked it out from the rule above, and it matches the other two lines.)

**Caso 2 input**
```
2 3 12
1 1 262 473 398 89 446 71 229 201 166 445 176 154
1 2 90 389 458 485 276 431 438 174 522 561 109 381
1 3 305 421 392 260 496 325 313 486 28 221 110 593
2 1 463 339 372 104 600 494 81 154 127 532 106 110
2 2 357 191 256 503 555 152 214 58 307 41 476 469
2 3 236 519 237 56 568 473 34 157 518 465 553 535
2
B 2 1 9 12 2 20 22
C 3 1 10 11 2 0 5 2 7 12
ECO 3 1 10 11 2 0 5 2 7 12
CERO 3 1 10 11 2 0 5 2 7 12
SIN 3 1 10 11 2 0 5 2 7 12
```
**Output**
```
-4
2
1
2
-17
```

- If you have time left, **redo *¡Están vivos!* or *Laberinto aritmético* from scratch**, timed.

---

## Sat 16 Jan — 📝 PRACTICE EXAM 2: OICV 2026, 3 hours

### E5. Código secreto
Build a substitution alphabet by counting n letters around the alphabet and removing each selected letter (like the Josephus problem). Encrypt the text after removing spaces, commas and full stops. Input `0 n2` means decrypt.
```
1                                ->  ABCD
ABCD

5                                ->  EJOT
ABCD

5                                ->  OZWTETUYRHUYRZIRYOBYHU
CUIDADO, ESTO ES UN SECRETO.

0 5                              ->  CUIDADOESTOESUNSECRETO
OZWTETUYRHUYRZIRYOBYHU
```

### E6. La ciudad de los colores
A board game: a card with C moves you to the next square of colour C, and a card with CC moves you to the second one. If there is no such square ahead, you go to the last square. Part 1: one player, print the cards used and the final square. Part 2: 2–4 players and several games, ending with a line `0 …`.
**Part 1**
```
1 13 6
RYGPBRYGBRPOP
R
GG
B
P
B
P
->
5 13
```
**Part 2**
```
2 13 8
RYGPBRYGBRPOP
R
B
GG
Y
P
B
P
RR
2 6 5
RYGRYB
R
YY
G
G
B
3 9 6
QQQQQQQQQ
Q
QQ
Q
Q
QQ
Q
0 6 0
->
El jugador 1 gana con 7 cartas.
El jugador 2 gana con 4 cartas.
Nadie gana con 6 cartas.
```

### E7. Incidencia acumulada de virus
Mode n = 1: cumulative average up to each day. n ≥ 2: moving average of the last n days (average from the start for the first n−1 days). n ≤ 0: `VALOR INICIAL NO VALIDO`. Results are **truncated** to 2 decimals, not rounded.
```
1          ->  1.00
4              2.00
1              2.66
3              3.75
4
7
```
```
0          ->  VALOR INICIAL NO VALIDO
3
2
2
2
```
```
5          ->  1.00
10             2.00
1              2.66
3              3.75
4              4.80
7              7.00
9              9.40
12             11.80
15             13.20
16             13.40
14
10
```
(The input is the left column, one number per line: n, number of days, then the daily cases.)

### E8. Incendio forestal
Fire (F) spreads to orthogonally adjacent trees (T) each step. Empty cells (E) block it. K = −1: spread until nothing changes. K > 0: at most K steps. Print the number of burnt trees and the final grid.
```
-1 3 4      ->   9
TFTT             FFFF
TTTT             FFFF
TEET             FEEF
```
```
3 5 5       ->   9
TFTTT            FFFFF
TTTTT            FFFFT
TEETT            FEETT
TETTT            TETTT
TTTTT            TTTTT
```
```
-1 4 5      ->   4
FTTTT            FFFFF
EEEEE            EEEEE
TTTTT            TTTTT
TTTTT            TTTTT
```
(There is a 4th, 10×10 example in the PDF.)

---

## Sun 17 Jan
- **Review exam 2.** Fix everything until all the examples pass.

## Mon 18 Jan — last practice day (light)
- Redo 2 easy problems as fast as you can (for example *Primos* and *OOIICCVV*).
- Write your template: fast input reading, the sieve, and 2-decimal formatting (truncate vs round).

## Tue 19 – Wed 20 Jan
School. No problems. Sleep well.

## Thu 21 Jan — 🏆 OLYMPIAD
Read every problem first. Collect the easy test groups (10–30 points) on each problem, then go for the full solutions.
