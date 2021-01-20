- [JS syntax](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Operators)
- [Parser API](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Parser_API)

# Number

	1.2
	NaN
	Infinity

# Boolean

	true
	false

# Void

	null
	undefined

# String

	// "foo" `foo${bar}foo`
	\foo
	.template
		\foo
		bar
		\foo

	// /foo\\n/mig
	.regexp
		source \foo\n
		multiline
		ignoreCase
		global

# Object

	// { a: 1, [ Symbol.iterate ]: 2 }
	.object
		pair
			key \a
			val 1
		pair
			key .chain
				Symbol
				\iterate
			val 2

	// [ 1, 2 ]
	.array
		1
		2

# Variable

	// this
	this

	// foo = bar
	.assign
		to foo
		from bar

	// foo += bar
	.assign
		mod \.summ
		to foo
		from bar

	// [ foo ] = [ bar ]
	.assign
		to .array foo
		from .array bar

	// const foo
	.assign
		def \const
		to foo

# Group

	// ( 1 )
	.group 1

	// { debugger }
	.scope .debugger

# Label

	// foo: debugger
	.label foo .debugger

	// continue foo
	.continue foo

	// break foo
	.break foo

# Funtion

	// function lol( foo, bar = 123 ) { debugger }
	.function
		name \lol
		param
			foo
			bar 123
		scope .debugger

	// async function*() { debugger }
	.function
		async
		generator
		scope .debugger

	// async ()=> 1
	.function
		async
		arrow
		scope .return 1

# Class

	// class Foo extends Zag {
	//   static bar() {}
	//   get pup() {}
	//   set kop( tip ) {}
	// }
	.class
		name \Foo
		extends Zag
		member
			.function
				static
				name \bar
			.function
				get
				name \pup
			.function
				set
				name \kop
				param tip

# Condition

	// foo ? bar : mig
	.if.expression
		when foo
		then bar
		else mig

	// if( foo ){ bar }else{ mig }
	.if.statement
		when foo
		then .scope bar
		else .scope mig

# Call

	// foo.bar( 1, 2 )
	.chain
		foo
		.string \bar
		.call
			1
			2

# Unary

	// -1
	.minus 1

	// +1
	.plus 1

	// ~1
	.bit.inverse 1

	// !true
	.not true

	// yield 1
	.yield 1

	// yield* [1]
	.yield.every .array 1

	// void 1
	.void 1

	// delete foo.bar
	.delete
		foo
		\bar

	// typeof foo
	.typeof foo

	// new Foo
	.new Foo

	// foo ++
	.increment foo

	// foo --
	.decrement foo

# Binary

	.in
	.instanceof
	.sum
	.subtract
	.multiply
	.divide
	.module
	.powук
	.lower
	.lower.equal
	.greater
	.greater.equal
	.equal.weak
	.equal.strong
	.shift.left
	.shift.right.signed
	.shift.right.unsigned
	.bit.and
	.bit.or
	.bit.xor
	.and
	.or
	.last