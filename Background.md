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