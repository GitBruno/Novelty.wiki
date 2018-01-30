Some Expressions for Indesign's Find/Change to beat manuscripts into submission.

# Spaces (U+0020) that start or end paragraphs

Find:

    ( +(?=[\r]))|((?<=^) +)


# Editorial notes in brackets: [2-3]

    ^\[.*\]$
