# Machine Learning Guidelines

1. Create a dataset file (*.arff) from your experimental data
2. Use Weka suite to train and generate a Weka model
3. Extend the AbstractClassifier<T> abstract class from Klassy [1] and implement the following methods:
```
ArrayList<Attribute> createAttributeList();
Instance calculateFeatures(T data);
```
4. Write a JUnit regression test that checks the model on your initial dataset (raw data). This acts as a testimony that your classification/regression algorithm works as expected. It also shows the client (user) how to use your library. Make sure all tests pass.
5. Package your module into a jar library. It must contain:
```
  * A weka arff file, raw dataset, etc. These usually go under test/resources folder
  * A weka model (generated binary file)
  * Your Klassy-fier class
  * Any additional classes (e.g. feature calculation, etc.)
```
6. Use example projects as a reference [2] - regression, [3] - classification

## _Important_
 * Your classes shall operate with pure data and data structures (it could be acquired from sensors, db, cloud, etc.) There must be no compile-time dependencies on the Android SDK.
 * Use as many standard Java functions (that come with JDK) as possible - so that your code can be transparently used on different JVMs (desktop, Android, cloud)
 * Follow the SOLID principles [4]: honor the Single responsibility principle and Open-closed principle in the first place.
 * Don’t repeat yourself [5], don’t copy-paste for no reason.


***
[1] https://github.com/maslick/klassy  
[2] https://github.com/maslick/realtor  
[3] https://github.com/maslick/iriska  
[4] https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)  
[5] https://en.wikipedia.org/wiki/Don%27t_repeat_yourself  

