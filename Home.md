![ydk-gen](https://cloud.githubusercontent.com/assets/17089095/15234369/bf139898-1865-11e6-83a4-e615f92006f3.png)

ydk-gen makes use of the pyang library to generate the specified language bindings from yang models. ydk-gen uses pyang to parse the yang models to generated data structure trees. These data structures are then passed to the printer which prints the API bindings in the specified language.

The above diagram gives a broad overview of ydk-gen.