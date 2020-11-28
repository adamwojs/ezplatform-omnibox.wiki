In order to create custom autosuggestion provider in your bundle:

1.  Create /src/bundle/Resources/public/js/ezomnibox-helloworld.js:

```javascript
((window, document) => {
    document.addEventListener('ezplatform.omnibox.init', (event) => {
        event.detail.providers.push({
            name: 'helloworld',
            displayKey: 'value',
            source: (query, callback) => {
                const data = [
                    {
                        value: 'Hello world!'
                    }
                ];

                callback(data);
            },
            templates: {
                suggestion: (suggestion, answer) => {
                    return suggestion.value;
                }
            }
        });
    })
})(window, window.document);
```

2\. Add entry to bundle configuration src/bundle/Resources/encore/ez.config.manager.js:

```javascript
const path = require('path');

module.exports = (eZConfig, eZConfigManager) => {
    eZConfigManager.add({
        eZConfig,
        entryName: 'ezplatform-admin-ui-layout-js',
        newItems: [
            path.resolve(__dirname, '../public/js/ezomnibox-helloworld.js')
        ],
    });
};
```