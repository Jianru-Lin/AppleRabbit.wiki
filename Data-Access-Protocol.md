### get

```javascript
// request
{
	action: 'get',
	id: ''
}

// response (failed)
{
	error: ''
}

// response (ok)
{
	target: {
		id: '',
		// ...
	}
}
```

### set

```javascript
// request
{
	action: 'set',
	target: {
		id: '',
		// ...
	}
}

// response (failed)
{
	error: ''
}

// response (ok)
{
	target: {
		id: '',
		// ...
	}
}
```

### view

```javascript
// request
{
	action: 'view',
	name: ''
	// different view defines defferent arguments
}

// response (failed)
{
	error: ''
}

// response (ok)
{
    // different view defines different response
}
```

### update

```javascript
// request
{
	action: 'update',
	name: ''
	// different update defines defferent arguments
}

// response (failed)
{
	error: ''
}

// response (ok)
{
    // different update defines different response
}
```

### call

```javascript
// request
{
    action: 'call',
    name: '',           // procedure name to call
    args: {},           // arguments
}

// response (failed)
{
    error: ''
}

// response (ok)
{
    result: {}          // returned from procedure
}
```
