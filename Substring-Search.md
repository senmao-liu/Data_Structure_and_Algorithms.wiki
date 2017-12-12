Explanation of partial match table (`PMT`):
1. If `i` chars matched, `i+1`-th unmatched, then you can not directly skip these `i` chars, you need to go back `PMT[i]` chars, "going back -1 char means go forward one more char."
1. If `string = 'ABCDABD'`, then its partial match table is `PMT = [-1, 0, 0, 0, -1, 0, 2]`