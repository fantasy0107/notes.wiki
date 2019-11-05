[The left expression of the compound assignment is an uninitialized value. The computed value will also be garbage
](https://stackoverflow.com/questions/58286737/the-left-expression-of-the-compound-assignment-is-an-uninitialized-value-the-co)

```
react-native/ReactCommon/yoga/yoga/Yoga.cpp

3813   (performLayout ? layoutMarkerData.cachedLayouts
3814                     : layoutMarkerData.cachedMeasures) += 1;
```
