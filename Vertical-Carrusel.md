# Vertical Carrusel

APL to display a vertical list of items in a carrusel. Available on version `1.3.0`

# DataSource

```` javascript
const PublicDataSource = {
    title: 'TITLE_TEXT', //Title
    backgroundImageUrl: 'URL_BACKGROUND_IMAGE', // Background image
    logoUrl: 'URL_LOGO_IMAGE', // Skill icon logo image,
    items: [ItemModel] // List of items to display
}

const ItemModel = {
    itemIdentifier: '', // Unique value to identify the item
    primaryText: '', // Title cell
    secondaryText: '', // Subtitle cell
    tertiaryText: '', // Right principal text,
    imageURL: '' //Image displayed at the right of the cell
}
```` 
# Usage
Use the function `getInternalDataSource` from the module `APL_vertical_carrusel` using the provided Model and ItemModel.

```` javascript
const horitzonalManger = APL_MANAGER.APL_Horitzontal_Carrusel.dataSourceManager
        const dataSource = horitzonalManger.newPublicDataSource()
        var items = ["1", "2", "3", "4"]
        var itemDataSource = []
        items.forEach(element => {
            var newItem = horitzonalManger.newItemModel()
            newItem.primaryText = element
            newItem.secondaryText = element
            newItem.tertiaryText = element
            newItem.itemIdentifier = element
            newItem.imageURL = element
            itemDataSource.push(newItem)
        });
        dataSource.items = itemDataSource
        const document = APL_MANAGER.APL_Horitzontal_Carrusel.document
        const internalDataSource = horitzonalManger.getInternalDataSource(dataSource)
```` 

# Examples

## Small device (Echo dot)
![](https://user-images.githubusercontent.com/17494270/65531731-d64be880-defa-11e9-887c-1317f78ccb5a.PNG)

## Standar usage
![](https://user-images.githubusercontent.com/17494270/65531122-7a349480-def9-11e9-95be-616150db392e.PNG)
