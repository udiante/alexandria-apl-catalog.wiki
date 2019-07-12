# Full Image Title header

APL to display a fullscreen image with an icon and title.

# DataSource

```` javascript
module.exports = {
    bodyTemplate7Data: {
        type: 'object',
        objectId: 'bt7Sample',
        title: 'TITLE_TEXT', //Title of the APL
        backgroundImage: {
          contentDescription: null,
          smallSourceUrl: null,
          largeSourceUrl: null,
          sources: [
            {
              url: 'URL_SMALL_BACKGROUND',
              size: 'small',
              widthPixels: 0,
              heightPixels: 0
            },
            {
              url: 'URL_LARGE_BACKGROUND',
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
              url: 'URL_SMALL_IMAGE', //ADD THE SMALL IMAGE FOR DOT SIZE
              size: 'small',
              widthPixels: 0,
              heightPixels: 0
            },
            {
              url: 'URL_LARGE_IMAGE', //ADD THE STAMDAR IMAGE
              size: 'large',
              widthPixels: 0,
              heightPixels: 0
            }
          ]
        },
        logoUrl: 'URL_LOG_IMAGE',
        hintText: 'Try, "Alexa, search for blue cheese"'
      }
}
````



# Examples

## Small usage (Echo dot)
![](https://user-images.githubusercontent.com/17494270/61151927-5dd2af80-a4e7-11e9-9555-66363d319f02.png)

## Standar usage
![](https://user-images.githubusercontent.com/17494270/61151925-5dd2af80-a4e7-11e9-87eb-6b8ce753cbd7.png)