Some Expressions for Indesign's Find/Change to beat manuscripts into submission.

# Spaces
## Remove spaces (U+0020) that start or end paragraphs

Find:

    ( +(?=[\r]))|((?<=^) +)

Replace:

    //Nothing

