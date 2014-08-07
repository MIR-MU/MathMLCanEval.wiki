# Under construction
# How to find similar formulas
When we have successfully imported formula, then under its detail there is a panel holding so called Canonic Outputs (`co`) which are the results of canonicalizers. When we open any `co` then at the top of details panel there is a button `Find similar` which pops up the following modal window

![Similarity setup modal](http://oi60.tinypic.com/2ut20j7.jpg)

You can read about what these method do later on this page. In this scenario we pick `Element count method` by checking `Use this method` and use profile `Should`. The last 2 checkboxes are important. **Override** means that if there are any similar forms already found and attached to given formula, then they will be erased. **Direct import** means that upon hitting submit any found similar forms will be directly attached. In this scenario we aren't going to use this functionality. Submitting modal windows brings us to next page shown [here](http://oi62.tinypic.com/1445flg.jpg). First cell just shows the matched formula id, 2nd one means whether we want to add formula into result. Then there is rendered value of matched formula, and for convenient usage there is requested formula output. We choose formulas with ids 58,56,13 and 2 as similiar. After we have picked all similar outputs, there is again an option for overriding previous matches. In this case because this is first run we leave checkbox unchecked. After submitting the form we are redirected to requested formula where the following output is now shown

![equivalent formulas](http://oi60.tinypic.com/a0dkdg.jpg)

# How indexing works
## Distance method
Distance method works in following way:

1. String representation is taken and converted into `Document` object
1. Empty string is created called `resultString`
1. Recursively on each node we call method called `extractText`
1. If current node is text then its value is appended to `resultString`

Algorithm is identical to [DFS](http://en.wikipedia.org/wiki/Depth-first_search). So in other words if current node is text leaf its appended to `resultString`, otherwise we continue deeper or terminate current branch call. An example for formula would be following:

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
Once done result is written into `Lucene` `Document` `Field` called `distanceMethod`.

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

Applying Element count algorithm will transform previous source into into `{mi=5, mo=3, mrow=2, mfrac=1}`. 

## Longest leaf(branch) method
Last currently implemented method for matching formulas is so called longest leaf method. The algorithm is pretty simple

1. `maxDepth` is set to `0`
1. recursively using `DFS` we iterate over document
1. if current leaf has greater depth than `maxDepth` then `maxDepth` is set to current depth

Applying this method on document `35.xml` would result in number `4`. Because Lucene works properly only with String number is left padded with `0` up to length of 4. So `4` is actually stored as `0004`.

## Element count method
The algorithm simply counts how many elements are in document.
### Not Yet Implemented

# How search method works
## Distance method
You can read how method indexes the input on this page before. Now lets take an example how lookup works. We take formulas from project `$rootFolder/testbase` from documents `2.xml` with following content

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

Now both documents are representing same math formula `$\sqrt{-1}$` written in LaTeX. Because square root symbol is expressed with element `msqrt` it is ignored and applying `Distance` method on both formulas results in `-1` which is proper match identical match. Distance method has high chance on hit when we care about content values. Because search uses fuzzy() query content is matched based on Levenshtein distance, so for example after indexing `(a+b)` indexed `a+b`, anything similar e.g. `a+z` `a-b` end so on. Acceptable distance is set on modal form seen at the top of a page.

## Element count method
This method has high success rate when we are looking for formulas having "similar" structure. The structure is lost because we store only element occurrences. If we would apply this method on same documents as in `Distance method` the results would be same because canonicalizer removes `mrow` element which results in almost identical files. File `03.xml` would have two more empty lines, but empty lines play no role in content matching. So for `02.xml = {mn=1, mo=1, msqrt=1}` and `03.xml = {mn=1, mo=1, msqrt=1}`. This method would once again result in exact match. User can adjust behaviour by setting `Method profile`. Currently there are two available options. One is `Should` which puts `or` condition between each token of indexed formula. So for `02.xml` the query would be like `mn=1 OR mo=1 OR msqrt=1` The other value is `must` which puts `and` between each token.

## Longest branch method
The success of this algorithm increases with complexity of formula. The more nested elements are the higher probability is that there are 2 branches with same depth. Method takes as input value `B` which based on value translated into intervals with following algorithm:
* if `B` = `A` then exact match is found
* if `B` = `-A` then `[currentLength-A;currentLength]` is matched
* if `B` = `+A` then `[currentLength;currentLength+A]` is matched
* if `B` = `+-A` or `-+A` then `[currentLength-A;currentLength+A]` is matched

where `currentLength` is the longest branch in requested formula.


In the future this implementation will be slightly changed so the longest branch will also store position in xml document where the longest branch starts, or if there are multiple branches from root element, the algorithm will store them as well. 