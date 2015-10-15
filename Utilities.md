Ah well, these don't fit a specific category. These are all around tools.

`Repeat` will create a string by repeatedly calling the `itemGenerator`. However, since most of the Incident randomizators are in the form of a property, it will generate a different one in each iteration.

`CreateWheel` is a tool for randomly selecting items from a finite set depending on their probability.

Create a wheel with `Incident.Utils`.

```c#
IRandomWheel<T> .CreateWheel<T>(Dictionary<T, double> chances, bool saveChances?)
string .Repeat(Func<string> itemGenerator, int count)
```