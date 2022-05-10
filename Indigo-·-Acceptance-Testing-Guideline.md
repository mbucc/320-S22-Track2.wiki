# IMPORTANT: Date in Tests

Please note that all dates passing into intercept functions are `moment`, not simple `Date`.

You may need a proper import: `import moment from 'moment';`.

For creating the current time: `moment()`.

For creating the 30 minutes ago: `moment().subtract(30, 'minutes')`.

You can check the usage of moment.js in `business-process/integration/integration-table.spec.js` or here: https://momentjs.com/docs/#/get-set/

# Available Functions

## `goThroughLogin`

Use this function to go through the login once we visit the page.

```javascript
goThroughLogin();
```

## `inputStartDate`

Input things into start date field and hit enter automatically.

```javascript
inputStartDate('-1d');
```

You can also input the actual date with `moment`.

```javascript
const theTime = moment();
inputStartDate(theTime.format('MM/DD/YYYY HH:mm:ss'));
```

## `inputEndDate`

Input things into end date field and hit enter automatically.

```javascript
inputEndDate('+10m');
```

## `interceptTreeAPI`

Please note that all dates passing into the intercept function is `moment`, not simple `Date`.

```javascript
interceptTreeAPI({ // IMPORTANT! Here is a single parameter JSON! Not multiple parameters of a function!
  startDate: past30Minutes,
  endDate: currentTime,
}).as('getTree');
// `as` function is assign the result to a stored variable (in cypress).
// You can put the name you like into the string.

// Then you can use `@getTree` to check if it is called.
cy.wait('@getTree');
```

When we are setting any EAI domains or publishing business domains:
```javascript
interceptTreeAPI({
  startDate: past30Minutes,
  endDate: currentTime,
  // If you do not need EAI Domains in your test, remove the following line.
  eaiDomains: [...], // put an array in.
  // If you do not need Publishing Business Domains in your test, remove the following line.
  pubDomains: [...], // put an array in.
}).as('getTree');
```

## `interceptGridAPI`

This function is used to intercept the original grid API in order to populate mock data or check if it is called correctly.

Please note that all dates passing into the intercept function is `moment`, not simple `Date`.

```javascript
interceptGridAPI({ // IMPORTANT! Here is a single parameter JSON! Not multiple parameters of a function!
  eaiTransactionId: testingEAITransactionId,
}).as('getGrid');

// The usage of all these functions will be the same with `interceptTreeAPI`.
cy.wait('@getTree');
````

## `interceptEAIDomainList`

This is used to populate the dropdown data for EAI Domain Selector.

```javascript
interceptEAIDomainList();
```

## `interceptPubDomainList`

This is used to populate the dropdown data for Publishing Business Domain Selector.

```javascript
interceptPubDomainList();
```

## `interceptBusinessDomainList`

This is used to populate the dropdown data for Business Domain Selector (in Activity Filter).

```javascript
interceptBusinessDomainList();
```

## `selectTreeItem`

We can select the tree item by its EAI Transaction ID if there is one.

In your test, you can pre-determine a business process instance, copy its EAI transaction ID, and use it here.

It is not necessary to expand the tree before calling this function because we handled this inside the function.

```javascript
const testingEAITransactionId = '...';
selectTreeItem(testingEAITransactionId);
```

## `clickTreeApplyButton`

Click the tree filter apply button.

```javascript
clickTreeApplyButton();
```

## `clickTableApplyButton`

Click the activity filter apply button.

```javascript
clickTableApplyButton();
```

## `selectEAIDomain`

**Randomly** pick some domains to select. It will return the list of selected domains by using promise.

In the example, I am randomly selecting 2 domains.

```javascript
selectEAIDomain(2); // The parameter is the number of domains you want to select.
```

To get the selected domains?
```javascript
selectEAIDomain(2).then((selectedDomains) => {
  // Do something.
});
```

## `selectPubDomain`

Usage is similar to `selectEAIDomain` describing above.

## `selectBusinessDomain`

Usage is similar to `selectEAIDomain` describing above.

## `selectSpecificEAIDomain`

Select a specific EAI domain by providing its name. This is useful in acceptance test because you already know what to select.

```javascript
selectSpecificEAIDomain('THE_DOMAIN_NAME');
```

## `selectSpecificPubDomain`

Usage is similar to `selectSpecificEAIDomain` describing above.

## `selectSpecificBusinessDomain`

Usage is similar to `selectSpecificEAIDomain` describing above.
