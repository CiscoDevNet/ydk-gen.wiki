![ydk-gen](http://i.imgur.com/v3ht7hl.png)


ydk-gen makes use of the pyang library to generate python model API from yang models. A ydk plugin is used to parse the yang models to generated some data structures (called 'Expanded Model API'). These data structures are then passed to the python module printer which generates the python model API.

The above diagram gives a broad overview of ydk-gen.