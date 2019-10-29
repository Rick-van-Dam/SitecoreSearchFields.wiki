SingleLinkField is similar to a Multilist field in that it will store a list of references to items. The main difference is however that you don't select the item from a list but you will select a item using a feature rich search modal. This enables you to easily find items even if there are thousands of items or even more.

## Actions
This field supports the following actions:
- Search: opens a search modal where you can search for a item you want to reference. This reference will be added to the already existing references.
- Open: If you click on the magnifying glass icon inside the field the referenced item will be opened
- Delete: If you click on the red cross inside the field the reference to that item will be removed.

## Source Parameters
The following parameters are supported for this field:
- id: gets mapped to the id parameter in the [Search Dialog](./SearchDialog)
- pfilter gets mapped to the pfilter parameter in the [Search Dialog](./SearchDialog)
- dfilter gets mapped to the dfilter parameter in the [Search Dialog](./SearchDialog)

## Example Video:
![multilinkSample1](https://user-images.githubusercontent.com/19387223/66863390-329ea700-ef93-11e9-89ad-081105331e3b.gif)