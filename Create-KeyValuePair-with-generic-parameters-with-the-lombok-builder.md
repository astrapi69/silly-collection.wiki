The silly-collections uses the lombok library that contains a Builder annotation.

Here is an example how to use this builder:

```
KeyValuePair.<Person, Gender> person = 
                                       KeyValuePair.<Person, Gender>builder()
                                         .key(Person.builder().name("John").build())
                                         .value(Gender.MALE)
                                         .build();

```