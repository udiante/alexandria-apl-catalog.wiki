# Full Image Title header

APL to display a fullscreen image with an icon and title.

# DataSource

```` javascript
module.exports = {
    bodyTemplate7Data: {
        type: 'object',
        objectId: 'bt7Sample',
        title: 'Today\'s Daily Photo of Cheese',
        backgroundImage: {
          contentDescription: null,
          smallSourceUrl: null,
          largeSourceUrl: null,
          sources: [
            {
              url: 'https://d2o906d8ln7ui1.cloudfront.net/images/BT7_Background.png',
              size: 'small',
              widthPixels: 0,
              heightPixels: 0
            },
            {
              url: 'https://d2o906d8ln7ui1.cloudfront.net/images/BT7_Background.png',
              size: 'large',
              widthPixels: 0,
              heightPixels: 0
            }
          ]
        },
        image: {
          contentDescription: null,
          smallSourceUrl: null,
          largeSourceUrl: null,
          sources: [
            {
              url: 'https://d2o906d8ln7ui1.cloudfront.net/images/MollyforBT7.png',
              size: 'small',
              widthPixels: 0,
              heightPixels: 0
            },
            {
              url: 'https://d2o906d8ln7ui1.cloudfront.net/images/MollyforBT7.png',
              size: 'large',
              widthPixels: 0,
              heightPixels: 0
            }
          ]
        },
        logoUrl: 'https://d2o906d8ln7ui1.cloudfront.net/images/cheeseskillicon.png',
        hintText: 'Try, "Alexa, search for blue cheese"'
      }
}
````



# Examples

## Small usage (Echo dot)
![](https://user-images.githubusercontent.com/17494270/61151927-5dd2af80-a4e7-11e9-9555-66363d319f02.png)

## Standar usage
![](https://user-images.githubusercontent.com/17494270/61151925-5dd2af80-a4e7-11e9-87eb-6b8ce753cbd7.png)