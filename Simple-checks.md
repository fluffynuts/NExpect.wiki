The simplest checks are probably:

### Null
```
Expect(foo).To.Be.Null();
Expect(foo).Not.To.Be.Null();
Expect(foo).To.Not.Be.Null();
```

Further documentation will omit the negations -- they should become obvious.

### Equality
```
Expect(foo).To.Equal(bar);
Expect(foo).To.Be.Equal.To(bar);
```
Note that NExpect is strongly typed -- starting an Expectation on `foo` expects a comparison with a value of the same type. Expected implicit upcasts are catered for so that you can easily perform expectations with different numeric types:
```
Expect(intValue).To.Equal(longValue);
Expect(longValue).To.Equal(decimalValue);
Expect(decimalValue).To.Equal(intValue);
```
(A future feature is to allow comparison with minor variance, most especially for floating-point numbers. If this is important to you, raise an issue! User interaction with the project is welcome!)

### Deep Equality
Often, I've needed to test that a complex object (eg one retrieved via an ORM from a database) contains the same data as a reference one. Obviously, this doesn't help:
```
Expect(dbPerson).To.Equal(refPerson);
```
Since `dbPerson` and `refPerson` have different references and `.To.Equal` will do a reference comparison between them.

One might be tempted to test all of the properties:
```
Expect(dbPerson.Id).To.Equal(refPerson.Id);
Expect(dbPerson.Name).To.Equal(refPerson.Name);
Expect(dbPerson.DateOfBirth).To.Equal(refPerson.DateOfBirth);
// and so on
```
But this is really inconvenient. NExpect has deep equality checking built in:
```
Expect(dbPerson).To.Deep.Equal(refPerson);
```
In addition, one might only be interested in *some* of the properties, in which case, Intersection equality becomes useful:
```
Expect(dbPerson).To.Intersection.Equal(new {
  Name = "Douglas Adams",
  DateOfBirth = new DateTime(1952, 3, 11)
});
```
In the test above, the `Id` was probably db-generated, so not really important. 

*Deep and Intersection equality tests allow testing disparate types*, so you could have also done the Deep equality testing like so:
```
Expect(dbPerson).To.Deep.Equal(new {
  Id = 42,
  Name = "Douglas Adams",
  DateOfBirth = new DateTime(1952, 3, 11)
});
```