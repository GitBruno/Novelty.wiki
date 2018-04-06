Some Expressions for Indesign's Find/Change to beat manuscripts into submission.

## Spaces (U+0020) that start or end paragraphs

    ( +(?=[\r]))|((?<=^) +)


## Editorial notes (Bracketed paragraphs [2-3])

    ^\[.*\]$

> Usefull in combination with paragraph style


## File References


    (?<=[\s'"])(.+\.)(jpe?g|png|psd|tif)(?=[\s'"])
    
Samples:

    filename.jpg


