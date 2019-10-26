SingleLinkField is similar to a Multilist field in that it will store a list of references to items. The main difference is however that you don't select the item from a list but you will select a item using a feature rich search modal. This enables you to easily find items even if there are thousands of items or even more.

## Source Parameters
The following parameters are supported for this field:
- id: The item under which will be searched. If the item has bucket settings these will be applied to the search modal.
- pfilter: The persistent filter which will be applied to the search modal. Will be appended to the persistent filter in the bucket settings if this exists.

## Example Video:
![multilinkSample1](https://user-images.githubusercontent.com/19387223/66863390-329ea700-ef93-11e9-89ad-081105331e3b.gif)