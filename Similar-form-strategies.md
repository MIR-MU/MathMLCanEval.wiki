# Under construction

This page shows methods of searching similar formulas among system

## Distance method
Distance method works in following way:

1. String representation is taken and converted into `Document` object
1. Empty string is created called `resultString`
1. Recursively on each node we call method called `extractText`
1. If current node is text then its value is appended to `resultString`

Algorithm is identical to [DFS](http://en.wikipedia.org/wiki/Depth-first_search). So in other words if current node is text leaf its appended to `restulString`, otherwise we continue deeper or terminate current branch call. Lets take for example following formula

    <mrow>
      <mi>x</mi>
      <mo>+</mo>
      <mrow>
        <mi>a</mi>
        <mo>/</mo>
        <mi>b</mi>
      </mrow>
    </mrow>

We append to `x` to `resultString` then `+`,`a`,`/`,`b` resulting in `resultString = x+a/b`
Once done result is written into `Lucene` `Document` `Field` called `distanceMethod`. This method works great when the same formula is written in different way. For example in projects `$rootFolder/testbase` we might take documents `2.xml` with following content

    <msqrt>
      <mo>-</mo>
      <mn>1</mn>
    </msqrt>

and `3.xml` having following content

    <msqrt>
      <mrow>
        <mo>-</mo>
        <mn>1</mn>
      </mrow>
    </msqrt>

Now both documents are representing same math formula `$\sqrt{-1}$` written in LaTeX. Because square root symbol is expressed with element `msqrt` it is ignored and applying `Distance` method on both formulas results in `-1` which is proper match identical match. Distance method has high chance on hit when we care about content values. Later on it is possible to apply `Levensthein` distance on these values. Then for example `E=mc^2` might have similar output for example with `E=mc^3`

## Element count method
This method resolves similarity based on element count based on following algorithm:

1. String representation is taken and converted into `Document` object
1. `Map<Element,Count> mapResult` is created
1. Recursively on each node we call method called called `extractElementName` which selects node name
  1. if `mapResult` contains this node name, then `Count` is increased by `1`
  1. otherwise new pair is inserted into `mapResult`
1. when recursive search is done `mapResult` is sorted by `Count` in descending mode so elements with highest occurrence are at the top of `Map`

Now let's take following example from testfile `35.xml`

    <mfrac>
      <mrow>
        <mi>x</mi>
        <mo>+</mo>
        <mi>y</mi>
        <mo>+</mo>
        <mi>z</mi>
      </mrow>
      <mrow>
        <mi>x</mi>
        <mphantom>
          <mo>+</mo>
        </mphantom>
        <mphantom>
          <mi>y</mi>
        </mphantom>
        <mo>+</mo>
        <mi>z</mi>
      </mrow>
    </mfrac>

Applying Element count algorithm will transform previous source into into `{mi=5, mo=3, mrow=2, mfrac=1}`. This method has high success rate when we are looking for formulas having "similar" structure. The structure is lost because we store only element occurrences. If we would apply this method on same documents as in `Distance method` the results would be same because canonicalizer removes `mrow` element which results in in almost identical files, file `03.xml` would have to empty lines more, but empty lines play no role in content matching. So for `02.xml = {mn=1, mo=1, msqrt=1}` and `03.xml = {mn=1, mo=1, msqrt=1}`. This method would once again result in exact match.

## Longest leaf method
Last currently implemented method for matching formulas is so called longest leaf method. The algorithm is pretty simple

1. `maxDepth` is set to `0`
1. recursively using `DFS` we iterate over document
1. if current leaf has greater depth than `maxDepth` then `maxDepth` is set to current depth

The success of this algorithm increases with complexity of formula. The more nested elements are the higher probability is that there are 2 branches with same depth. In the future this implementation will be slightly changed so the longest branch will also store position in xml document where the longest branch starts, or if there are multiple branches from root element, the algorithm will store them as well.

## Element count method
The algorithm simply counts how many elements are in document.
### Not Yet Implemented