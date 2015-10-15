## Primitives

Primitives are basic data blocks of your .NET program, such as integers, doubles, datetimes, etc.

All primitives are available via `Incident.Primitive`.

```c#
bool .Boolean

byte .Byte
byte .ByteBetween(int start, int end)

sbyte .SignedByte
sbyte .SignedByteBetween(int start, int end)

short .Short
short .PositiveShort
short .ShortBetween(int start, int end)

ushort .UnsignedShort
ushort .UnsignedShortBetween(int start, int end)

int .Integer
int .PositiveInteger
int .IntegerBetween(int start, int end)

uint .UnsignedInteger
uint .UnsignedIntegerBetween(int start, int end)

float .Float
float .FloatUnit
float .FloatBetween(float start, float end)

double .Double
double .DoubleUnit
double .DoubleBetween(double start, double end)

Guid .Guid

DateTime .DateTime
DateTime .TimeBetween(DateTime start, DateTime end)
```