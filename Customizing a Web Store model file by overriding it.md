[[Prev|https://github.com/lightspeedretail/webstore/wiki/Creating-a-custom-controller]] | 

To override a Web Store model file you can place a modified copy of the model file from `core/protected/models` in the `custom/models` directory.

Bear in mind that this solution is fragile to changes in the Web Store codebase. If you take this approach to customization, it is recommend that you retest your changes with each Web Store upgrade.

In the future we may try to find a way to allow models to be extended rather than copied in their entirety. This would reduce, but not eliminate completely, the chance of problems after a Web Store upgrade.

### [[Prev|https://github.com/lightspeedretail/webstore/wiki/Creating-a-custom-controller]] |