
# `require('x-vector')`

Returns an object contains:
 - Class [`VectorSpace`](#vectorspace)
 - Constant [operations](#operations) object [`BITS_OPERATIONS`](https://github.com/ksxnodemodules/x-vector/blob/v0.0.6/operations/bits-operations.js)
 - Constant [operations](#operations) object [`BOOLEAN_OPERATIONS`](https://github.com/ksxnodemodules/x-vector/blob/v0.0.6/operations/boolean-operations.js)
 - Constant [operations](#operations) object [`NUMBER_OPERATIONS`](https://github.com/ksxnodemodules/x-vector/blob/v0.0.6/operations/number-operations.js)

# `VectorSpace`

 * Source code: [vector-space.js](https://github.com/ksxnodemodules/x-vector/blob/v0.0.6/vector-space.js)

## Definition

```
class VectorSpace {
	public constructor(class vsuper, VectorIteratorCreator iterator, Operations<Scalar> operations);
	public const class Vector;
}
```

## Related

 * [`VectorIteratorCreator`](#vectoriteratorcreator)

 * [`Operations`](#operations)

 * [`Vector`](#vector)

# `Vector`

## Definition

```
template <class VectorSuper, VectorIteratorCreator iterator, Operations<Scalar> operations>
class Vector : VectorSuper {
	public constructor() : VectorSuper();
	public void add(Vector);
	public void multiply(Scalar);
	public Vector dot(Vector) const;
	public void assign(Vector);
	public static Vector sum2v(Vector, Vector);
	public static Vector sum(Vector ...);
	public static Vector multiply(Vector, Scalar);
	public static Scalar dot2v(Vector, Vector);
	public static Scalar dot(Vector ...);
	public static void assign(Vector &, Vector);
	public static Vector create(...);
}
```

## Related

 * [`VectorIteratorCreator`](#vectoriteratorcreator)

 * [`Operations`](#operations)

# `VectorIteratorCreator`

## Definition

```
either VectorIteratorCreator {
	unsigned int,
	function<VectorIterator>
}
struct VectorIterator {
	bool keepgoing() const;
	void forward();
}
```

# `Operations`

## Definition

```
template <class Scalar>
struct Operations {
	function<Scalar, void, Scalar, Scalar> plus,
	function<Scalar, void, Scalar, Scalar> times,
	either {function<Scalar>, Scalar} zero,
	either {function<Scalar>, Scalar} one,
	optional function<bool, void, Scalar> finite,
	optional function<bool, void, Scalar> nonzero
}
```
