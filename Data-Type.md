
### Plan

```javascript
{
	type: 'Plan',
	status: ''	        // started|stopped
	storeList: [''],    // store name list
	accountList: [{     // account list
	    email: '',
	    password: ''
	}]
}
```

### Task

```javascript
{
    type: 'Task',
    planId: '',         // which plan this task belongs to
    status: '',         // progressing|success|failure|canceled
	storeName: ''
	storeUrl: ''
	appleId: ''
	password: ''
	governmentId: {
		firstName: '',	// can be undefined
		lastName: '',	// can be undefined
		type: '',		// CN.PRCID
		value: ''		// generate random one if not provided
	},
	productType: ''     // iPhone|Mac
}
```

### Worker

```javascript
{
	type: 'Worker',
	status: '',     // working|idling
	name: '',       // worker name
	group: ''       // group name belongs to
}
```

### SmsChallenge

```javascript
{
	type: 'SmsChallenge',
	
	// request
	spPhoneNo: '',	// service provider phone number
	reqText: '',	// text to send

	// response
	status: '',     // progressing|success|failure
	resCode: '',	// reservation code apple responded
	phoneNo: '',	// the phone number which sended the reqText
}
```
