The naive string-matching algorithm is very intuitive. We can imagine this as sliding a template - P - next to our text T and finding where the characters will be the same.

`def naive(T, P):`

    `for s in range(len(T) - len(P) + 1):`
        `for i in range(1, len(P)):`
            `if T[s+i] != P[i]:`
                `break`
            `elif i == len(P)-1:`
                `print(s)`
 
 Let n be the length of the text and m be the length of the patern. Now let's take a look at it's complexity. The first loop goes n-m+1 times and the inner goes n-1 times, equalling to time complexity O((n-m+1)*(n-1)). Ignoring the constants and the smaller value of m, we can say this algorithm belongs to O(n^2).