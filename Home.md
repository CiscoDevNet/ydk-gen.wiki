![ydk-gen](https://cloud.githubusercontent.com/assets/17089095/14944075/3589cfa4-0f9e-11e6-9b0d-549f04bab6b8.jpg)

ydk-gen makes use of the pyang library to generate the specified language bindings from yang models. ydk-gen uses pyang to parse the yang models to generated data structure trees. These data structures are then passed to the printer which prints the API bindings in the specified language.

The above diagram gives a broad overview of ydk-gen.