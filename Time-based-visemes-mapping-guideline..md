# Mapping

The mapping means we need to map Vowel to when the VA line is playing thought a certain word, for example: "This is too scary!" ---> Transfers into th(i)s-(i)s-too(u)-sc(a)ry(i), this is how you locate Vowel.

However words like "Name" -> "N(a)me", the "e" does not make a big difference in mouth shape, there is no soundly tone on it, so we can ignore that.

# Data Structure

We need a good `JSON` based format to hold the data on a timeline.

One file per genre and we will use the genre name for the key of the parenting JSON object.

Then, We will use the `fileName` for the key in the object, the ms TimeStamp, and the Vowel to construct a 2-element array to hold the timing and vowel letter, and we map the vowel to `0~4` so we can keep the elements in the sub-array always holds the same data type. (As C# is strongly typed language unlike Javascript)

One object in the full genre array, for example:

```JS
{
  BF:[ // The genre is Brake Failure
      BF_too_scary_000: [ // this is a timeline for file "BF_too_scary_000"
                           [85, 2], // at 85ms, the vowel is "i".
                           [522, 2], // at 522ms, the vowel is "i".
                           [728, 4], // at 728ms, the vowel is "u" ...
                           [1250, 0],
                           [1400, 2]
                        ] // please also make sure this is following the time order.
  ]
}
```