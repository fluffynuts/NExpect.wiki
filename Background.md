I've often had the development experience of having to switch back and forth between Javascript / Typescript development and .NET development (specifically, C#, but the language shouldn't matter that much).

Typically, in Javascript, I'm either using [Jasmine](https://jasmine.github.io/) or "the trinity" - [Mocha](http://mochajs.org/), [Sinon](http://sinonjs.org/), [Chai](http://chaijs.com/) - and typically, that means that I'm writing tests like:

(in Jasmine)
```
expect(foo).toEqual(bar);
expect(moo).not.toEqual(cow);
```
(with Chai)
```
expect(foo).to.equal(bar);
expect(moo).not.to.equal(cow);
```

Typically, in C#, I'm using [NUnit](http://nunit.org/), so my assertions would have been more like:

```
Assert.AreEqual(foo, bar);
// or, the "newer syntax":
Assert.That(foo, Is.EqualTo(bar));
// or, with AssertionHelper:
Expect(foo, Is.EqualTo(bar));
```

The last syntax was what I settled on in 2016, but in early 2017, AssertionHelper was deprecated - the NUnit team felt that the cost of maintaining it wasn't worth the value to the user-base. They may be right.

Quickly, I whipped up [NUnit.StaticExpect](https://github.com/fluffynuts/NUnit.StaticExpect) (<https://www.nuget.org/packages/nunit.staticexpect>)