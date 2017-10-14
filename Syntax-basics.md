Generally, with NExpect, you will expect something to be, equal, contain, or have something else. Your expectations start like:

```
Expect(foo).To
Expect(foo).To.Be
Expect(fooCollection).To.Contain
```

Some word-properties have been added simply as user-extension points, eg:
```
Expect(foo).To.Have
Expect(foo).To.Be.A
Expect(foo).To.Be.An
```

Negation can be handled in two ways:
```
Expect(foo).Not.To
Expect(foo).To.Not
```

NExpect isn't trying to be opinionated about grammar -- it's just trying to facilitate readable tests. Both read well, and NExpect will prevent silliness like:
```
Expect(foo).Not.To.Not // etc
```

But enough of this -- let's get on to [[Simple checks]]