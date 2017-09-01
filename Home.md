# Documentation for ember-cli-dom-observer

**Brief Description**
Implementation of [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) / [DOM Mutation Observers](http://dom.spec.whatwg.org/#mutation-observers) as an Ember component.

***

**Properties**

Property Name         |Type             | Description
--------              |----             | -----------
childList             |bool             | Set to true if additions and removals of the target node's child elements (including text nodes) are to be observed.
attributes            |bool             | Set to true if mutations to target's attributes are to be observed.
characterData         |bool             | Set to true if mutations to target's data are to be observed.
subtree               |bool             | Set to true if mutations to target and target's descendants are to be observed.
attributeOldValue     |bool             | Set to true if attributes is set to true and target's attribute value before the mutation needs to be recorded.
characterDataOldValue |bool             | Set to true if characterData is set to true and target's data before the mutation needs to be recorded.
attributeFilter       |string JSON array| Set to an array of attribute local names (without namespace) if not all attribute mutations need to be observed.
targetId              |string           | Set to the id of the element that should be observed.

**Methods**

_**`handleMutations(array mutationRecord[], MutationObserver observer)`**_

**Description**: Action method acting as the callback function for observed elements.

**Parameters**:
`mutationRecords` - [mutationRecord](https://developer.mozilla.org/en-US/docs/Web/API/MutationRecord)
`MutationObserver` - [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)

**Examples**
