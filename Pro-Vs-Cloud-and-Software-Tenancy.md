[[Next|https://github.com/lightspeedretail/webstore/wiki/Getting-Started]] |

LightSpeed offers two different point of sale solutions, both of which are now configured to work with Web Store. 
- LightSpeed Pro (which will be referred to as **Pro** moving forward) is on-premise software i.e. it must be installed on a specific machine(s) and device(s). 
- LightSpeed Cloud (which will be referred to as **Cloud** moving forward) is software that can be accessed from any computer or device with online connectivity. 

More information about these can be found on [our homepage](http://www.lightspeedretail.com/overview/).

### Significance of Software Tenancy

Cloud operates on an architectural principle known as [MultiTenancy](http://en.wikipedia.org/wiki/Multitenancy). Instead of each customer having their own instance of the software (which is the case for **Pro**), a single instance of the software runs on a server that each customer (tenant) accesses. Each customer has their own database of information which allows for everyone to use the same software instance but only manipulate their individual data.

Web Store is offered in both multitenant and single tenant environments. The environment that Web Store is in will affect the level of customization you wish to apply with your theme and how how portable it can be. 

There are 4 different environments:
- Cloud (Multitenant)
- Pro (Multitenant)
- Pro (Single tenant)
- Pro (Self hosted)

If your theme uses functionality that requires custom controllers (and/or models) to be created, then your client base will be limited to self hosted and single tenant stores, as only these stores have access to core Web Store folders and files where controllers and models reside.

If your theme can combine default functionality with additional javascript and css files (if neccessary) to achieve its look and 'feel' then your theme can be used in any environment. We recommend that you build your theme to meet this standard.

### [[Next|https://github.com/lightspeedretail/webstore/wiki/Getting-Started]] |
