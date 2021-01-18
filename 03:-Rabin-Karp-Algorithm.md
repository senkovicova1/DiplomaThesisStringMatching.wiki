The Rabin-Karp algorithm also slides a template along the given text, however it does it only in some cases, making this algorithm's time complexity vastly smaller. 
Rabin-Karp selects when the pattern is to be checked against given part of the text by using the modulo function and then comparison.

`def rabinKarp(T, P, d, q):`

    `n = len(T)`
    `m = len(P)`
    `h = (d**(m-1)) % q`
    `p = 0`
    `t = 0`
    `for i in range(0, m):`
        `p = (d*p + ord(P[i])) % q`
        `t = (d*t + ord(T[i])) % q`
    `for s in range(0, n-m-1):`
        `if (p == t):`
            `if P == T[s+1:s+m+1]:`
                `print(s)`
        `if s < n-m:`
            `t = (d*(t - ord(T[s])*h) + ord(T[s+m+1])) % q`