---
description: A shared type that represents an XML node
---

# Y.XmlElement

```javascript
import * as Y from 'yjs'

const ydoc = new Y.Doc()
const fragment = ydoc.getXmlFragment('content')
const yxmlElement = new Y.XmlElement('paragraph')

// Insert the named element before editing or reading its contents.
fragment.insert(0, [yxmlElement])

const yxmlText = new Y.XmlText()
yxmlElement.insert(0, [yxmlText])
yxmlText.insert(0, 'Hello')
yxmlElement.setAttribute('lang', 'en')

yxmlElement.firstChild === yxmlText // => true
yxmlElement.toString() // => '<paragraph lang="en">Hello</paragraph>'
```

## API

> Inherits from [Y.XmlFragment](y.xmlfragment.md).

**`const yxmlElement = Y.XmlElement(nodeName: string)`**

**`yxmlElement.nodeName: string`**\
The name of this Y.XmlElement as a String.

**`yxmlElement.prevSibling: Y.XmlElement | Y.XmlText | null`**\
The previous sibling of this type. Is null if this is the first child of its parent.

**`yxmlElement.nextSibling: Y.XmlElement | Y.XmlText | null`**\
The next sibling of this type. Is null if this is the last child of its parent.

**`yxmlElement.toString(): string`**\
Returns the XML-String representation of this element. E.g. `"<div height="30px"></div>"`

**`yxmlElement.setAttribute(name: string, value: string | Y.AbstractType)`**\
Set an XML attribute. Technically, the value can only be a string. But we also allow shared types. In this case, the XML type can't be properly converted to a string.

**`yxmlElement.removeAttribute(name: string)`**\
Remove an XML attribute.

**`yxmlElement.getAttribute(name: string): string | Y.AbstractType`**\
Retrieve an XML attribute.

**`yxmlElement.getAttributes(): Object<string, string | Y.AbstractType>`**\
Retrieve all XML attributes.

## Observing changes: Y.XmlEvent

The `yxmlElement.observe` callback fires `Y.XmlEvent` events that you can use to calculate the changes that happened during a transaction. We use an adaption of the [Quill delta format](https://quilljs.com/docs/delta/) to calculate insertions & deletions of child-elements. Changes on the xml-attributes are expressed using the same API from [Y.Map](y.map.md#observing-changes-y-mapevent).

```javascript
// Continue with the yxmlElement from the example above.
yxmlElement.observe(event => {
  console.log(event.target === yxmlElement) // => true
  console.log(event.changes.delta) // Child insertions and deletions

  event.changes.keys.forEach((change, key) => {
    if (change.action === 'add') {
      console.log(key, 'added', yxmlElement.getAttribute(key))
    } else if (change.action === 'update') {
      console.log(key, 'changed from', change.oldValue, 'to', yxmlElement.getAttribute(key))
    } else if (change.action === 'delete') {
      console.log(key, 'removed', change.oldValue)
    }
  })
})

yxmlElement.insert(1, [new Y.XmlText()]) // => [{ retain: 1 }, { insert: [Y.XmlText] }]
yxmlElement.delete(1, 1) // => [{ retain: 1 }, { delete: 1 }]

yxmlElement.setAttribute('key', 'value') // key added value
yxmlElement.setAttribute('key', 'new value') // key changed from value to new value
yxmlElement.removeAttribute('key') // key removed new value
```

### Y.XmlEvent API

\[todo]

describe childListChanged and attributesChanged

See [Y.Event](../y.event.md) API. The API is inherited from Y.Event.I'm still in the process of moving the documentation to this place. For now, you can find the API docs in the README:

{% embed url="https://github.com/yjs/yjs#API" %}
API DOCS
{% endembed %}
