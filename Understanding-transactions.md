A single transaction is counted any time a MapRenderer is initialized. This includes any time a MapRenderer is initialized in the Unity editor. To reduce transaction overhead during development, you can disable displaying map data in the editor. 

See [[Configuring the MapRenderer]] for more details.

For the _Dev/Test_ or _Other Public Mobile App_ key types, a number of free transactions are allowed, currently 125,000 per year. This is typically enough transactions to make it through prototyping and development phases, and depending on the size of the user base, into release.

For more information about usage tracking see [Understanding Bing Maps Transactions](https://docs.microsoft.com/en-us/bingmaps/getting-started/bing-maps-dev-center-help/understanding-bing-maps-transactions).
