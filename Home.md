![ydk-gen](https://cloud.githubusercontent.com/assets/17089095/14940593/640e7f5e-0f31-11e6-8738-2af355ecea60.jpg)

ydk-gen makes use of the pyang library to generate python model API from yang models. ydk-gen uses pyang to parse the yang models to generated data structure trees. These data structures are then passed to the printer which prints the API bindings in the specified language.

The above diagram gives a broad overview of ydk-gen.