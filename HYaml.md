# How To Use

## HYaml

HYaml is a new way to manage yamls easily.

## Example

```java
HYaml myYaml = HYaml.create(plugin, "myYaml.yml", "myYaml.yml"); // create new HYaml from path "myYaml.yml"
System.out.println(myYaml.getInt("mynumber")); // print "mynumber" value from yaml
System.out.println(myYaml.getString("mystring")); // print "mystring" value from yaml
myYaml.reload(); // reload the yaml with no effort
```