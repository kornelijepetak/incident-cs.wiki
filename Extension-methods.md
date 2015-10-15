There are some extension methods in the default namespace that can be helpful.

```c#
T IEnumerable<T>.ChooseAtRandom<T>()
T List<T>.PickAtRandom<T>()
void IList<T>.Shuffle<T>()
string string.Capitalize()
IEnumerable<T> IEnumerable<T>.Repeat<T>(int count)
T Type.RandomEnumValue<T>()
```

`ChooseAtRandom` randomly chooses an element from a collection. 

`PickAtRandom` does the same but removes the chosen element. 

`Shuffle` does what it says - in-place. 

`Capitalize` uppercases every word in the string. 

`Repeat` reenumerates the collection specified amount of times. 

`RandomEnumValue` chooses a random enum value, for example `typeof(DayOfWeek).RandomEnumValue()`
