
## View

### StartedPlan

```javascript
// request
{
	action: 'view',
    name: 'StartedPlan'
}

// response
{
    list: []    // started plan list, just summary
}
```

### PlanSummary

View target plan summary.

```javascript
// request
{
	action: 'view',
    name: 'PlanSummary',
    planId: ''  // which plan you want to get summary
}

// response (ok)
{
    id: '',                 // plan id
    status: '',             // started|stopped
    log: {                  // log summary
        all: {
            start: '',
            end: '',
            count: 0
        },
        working: {
            start: '',
            end: '',
            count: 0
        },
        ok: {
            start: '',
            end: '',
            count: 0
        },
        failure: {
            start: '',
            end: '',
            count: 0
        }
    }
}
```

### PlanLog

```javascript
// request
{
    action: 'view',
    name: 'PlanLog',
    planId: '',     // plan id
    kind: '',       // all|working|ok|failure
    start: '',      // start log id
    maxCount: 0,    // max count to return
}

// response (ok)
{
    planId: '',     // plan id
    logList: [{
        id: '',     // log id
        kind: '',   // ok|failure
        task: {},   // task - see 'Task' entity
        worker: {}, // worker- see 'Worker' entity
    }]
}
```

### PlanChallenge

```javascript
// request
{
    action: 'view',
    name: 'PlanChallenge',
    planId: '',     // plan id
}

// response (ok)
{
    list: []        // SmsChallenge list
}
```

## Update

### planStatus

```javascript
// request
{
    action: 'update',
    name: 'planStatus',
    planId: '',
    value: ''               // started|stopped
}

// response (ok)
{
}
```

### workerStatus

```javascript
// request
{
    workerId: '',
    value: ''
}

// response (ok)
{
}
```
