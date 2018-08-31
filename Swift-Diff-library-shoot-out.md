## tl;dr
[FlexibleDiff] is a library that has a clean and intuitive API, seems performant according to a competing library's [benchmark], and has good source quality in case you need to open the covers.


## Contenders evaluated

- [Dwifft]
- [DifferenceKit]
- [Differ]
- [DeepDiff]


## Notes

- My use case was to refresh an NSCollectionView without reloading the entire data set.
- Nearly all the diff libraries claim they are mega-fast. 
- Most diff libraries are good at working out insertions and deletions. Fewer are good at working out elements which have moved in the collection. Fewer still care about an element being updated, i.e. when an element has the same identity, but has different content after the change.
- Applying the diff result needs some care, as elements of the diff result cannot be arbitrarily re-ordered.


---
[FlexibleDiff]: https://github.com/RACCommunity/FlexibleDiff
[Dwifft]: https://github.com/jflinter/Dwifft
[benchmark]: https://github.com/ra1028/DifferenceKit#comparison-with-other-frameworks
[DeepDiff]: https://github.com/onmyway133/DeepDiff
[Differ]: https://github.com/tonyarnold/Differ
[DifferenceKit]: https://github.com/ra1028/DifferenceKit