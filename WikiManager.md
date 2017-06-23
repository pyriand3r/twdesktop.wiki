Class managing list of instances of registered wikis. Performs updates on list (adding new wikis, deleting old ones, etc.)

## Features
- Reading list of wikis from config
- Creating and storing instance if [WikiWindow](WikiWindow) for every wiki in config
- providing name based access to wikis
- providing getter for context menu entries for wikis
- manages adding, removing of wikis on the fly

## API

- show(<wikiName>)
    - calls show on the wiki stored under name <wikiName>
- hide(<wikiName>)
    - calls hide on  the wiki stored under name <wikiName>
- update()
    - updates wiki list based on the configuration
- showDefault()
    - call show on the defined default wiki
- hideDefault()
    - call hide on the defined default wiki

## Events

- wikilist:updated
    - thrown when the wiki list has changed.
    - parameter: wikiManager