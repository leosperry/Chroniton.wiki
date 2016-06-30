Working with Croniton is easy.

To run a single job on a schedule, follow these steps:

1. Get the singularity

```C#
ISingularity singularity = Singularity.Instance;
```
or

```C#
ISingularityFactory factory = new SingularityFactory();
ISingularity = factory.GetSingularity();
```