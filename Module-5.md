# JOLT
Jolt is a powerful Java library used for JSON-to-JSON transformation. It allows you to define transformation rules using JSON-like specifications called "shifts" to convert JSON data from one structure to another.

Here's a brief overview of Jolt's key features:

1. JSON transformation: Jolt focuses on transforming JSON data. It provides a set of predefined transformations that allow you to modify, rearrange, or filter JSON documents.

2. Shift language: Jolt uses a JSON-like specification language called "shifts" to define the transformations. Shifts describe the desired structure of the output JSON document based on the input JSON structure.

3. Flexible transformations: Jolt supports a wide range of transformations, such as renaming fields, removing fields, flattening nested structures, mapping values, grouping data, and more. You can combine multiple transformations to achieve complex data manipulations.

4. Custom transformations: Jolt allows you to define custom transformations by implementing the `Spec` interface. This provides flexibility to handle unique or complex transformation requirements that are not covered by the predefined transformations.

5. Lightweight and efficient: Jolt is designed to be lightweight and efficient. It aims to provide fast JSON transformation with minimal overhead.

Jolt is commonly used in scenarios where you need to transform or reshape JSON data, such as in data integration, data pipeline processing, or API responses. It simplifies the process of manipulating JSON structures and allows you to define transformations in a declarative manner.

To use Jolt in your Java project, you need to include the Jolt library as a dependency. You can find the Jolt library on GitHub or in the Maven Central Repository. Once you have added the dependency, you can write Java code to define the transformation specifications using Jolt's shift language and apply the transformations to your JSON data.

## Operations
1. Shift
2. default
3. remove
4. sort
5. cardinality
6. modify-default-beta
7. modify-overwrite-beta

#### 1. Shift :- 
Changes the structure of a JSON, keeping the values contained in that same JSON file. Its use consists in navigating the JSON structure to the field or object that we want to get its value and then inform where this value should be placed in the new JSON that we want.

For example:

Input JSON
```JSON
{
  "customerName": "vishal singh",
  "customerEmail": "vishalsin66@gmail.com"
}
```

Jolt Spec
```JSON
[
  {
    "operation": "shift",
    "spec": {
      "customerName": "customer.Name",
      "customerEmail": "customer.Email"
    }
  }
]

```

Output :-
```JSON
{
  "customer" : {
    "Name" : "vishal singh",
    "Email" : "vishalsin66@gmail.com"
  }
}
```

#### 2. default :-
In Jolt, a "default" operation is used to set a default value for a field if it is missing or null in the input JSON. It ensures that the output JSON always contains a specified field, even if it is not present in the input. Here's an example of using the "default" operation in Jolt:

Input JSON:
```json
{
  "name": "John Doe",
  "age": 30
}
```

Jolt Specification:
```json
[
  {
    "operation": "default",
    "spec": {
      "city": "Unknown"
    }
  }
]
```

Output JSON:
```json
{
  "name": "John Doe",
  "age": 30,
  "city": "Unknown"
}
```

In this example, the input JSON contains the fields "name" and "age". We want to ensure that the output JSON always contains the "city" field, even if it is not present in the input. The Jolt specification includes a single "default" operation that sets the default value of "city" to "Unknown". Since the input JSON does not have the "city" field, the output JSON includes the "city" field with the default value.

The Jolt specification for the "default" operation follows this structure:
```json
{
  "operation": "default",
  "spec": {
    "field": "defaultValue"
  }
}
```
where "field" represents the field name that should have a default value, and "defaultValue" is the value assigned to the field if it is missing or null in the input JSON.

You can define multiple "default" operations in a Jolt specification to set default values for different fields in your JSON transformation.


#### 3. remove :-
In Jolt, the "remove" operation is used to remove a field or a set of fields from the input JSON. It allows you to selectively exclude specific fields from the output JSON. Here's an example of using the "remove" operation in Jolt:

Input JSON:
```json
{
  "name": "John Doe",
  "age": 30,
  "city": "New York"
}
```

Jolt Specification:
```json
[
  {
    "operation": "remove",
    "spec": {
      "city": ""
    }
  }
]
```

Output JSON:
```json
{
  "name": "John Doe",
  "age": 30
}
```

In this example, the input JSON contains the fields "name", "age", and "city". We want to remove the "city" field from the output JSON. The Jolt specification includes a single "remove" operation that specifies the "city" field to be removed. As a result, the "city" field is excluded from the output JSON.

The Jolt specification for the "remove" operation follows this structure:
```json
{
  "operation": "remove",
  "spec": {
    "field": ""
  }
}
```
where "field" represents the field name to be removed from the input JSON. In the example, the value for "field" is an empty string ("") to indicate the removal of the "city" field.

You can include multiple "remove" operations in a Jolt specification to remove multiple fields from your JSON transformation.

