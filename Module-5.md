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
In Jolt, a "default" operation is used to set a default value for a field if it is missing or null in the input JSON. It ensures that the output JSON always contains a specified field, even if it is not present in the input. In this we cannot apply any functions. Here's an example of using the "default" operation in Jolt:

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

#### 4. sort :-

In Jolt, the "sort" operation is used to sort the elements of an array based on a specified field or fields. It allows you to reorder the elements within an array in a desired sequence. Here's an example of using the "sort" operation in Jolt:

Input JSON:
```json
{
  "students": [
    {
      "name": "John",
      "age": 20
    },
    {
      "name": "Alice",
      "age": 18
    },
    {
      "name": "Bob",
      "age": 22
    }
  ]
}
```

Jolt Specification:
```json
[
  {
    "operation": "sort"
  }
]
```

Output JSON:
```json
{
  "students" : [ {
    "age" : 20,
    "name" : "John"
  }, {
    "agejwygfwrrf" : 18,
    "name" : "Alice"
  }, {
    "age" : 22,
    "name" : "Bob"
  } ]
}
```

In this example, the input JSON contains an array of "students" with each student having "name" and "age" fields. We want to sort the students in descending order based on their "age". The Jolt specification includes a single "sort" operation that specifies the "students" array to be sorted. The "order" field is set to "DESC" to indicate descending order, and the "by" field is set to "age" to specify that the sorting should be based on the "age" field.

The Jolt specification for the "sort" operation follows this structure:
```json
{
  "operation": "sort",
}
```
where "arrayField" represents the array to be sorted, "order" specifies the sorting order as "ASC" (ascending) or "DESC" (descending), and "by" specifies the field(s) to sort by.

You can use the "sort" operation with multiple fields and specify different orders to achieve complex sorting requirements in your Jolt transformation.


#### 5. cardinality :-
In Jolt, the "cardinality" operation is used to determine the number of unique elements in an array field. It allows you to compute the distinct count of elements within an array. Here's an example of using the "cardinality" operation in Jolt:

Input JSON:
```json
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}
```

Jolt Specification:
```json
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```

Output JSON:
```json
{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    }
  ]
}
```

In this example, the input JSON contains an array field called "numbers" with duplicate values. We want to determine the distinct count of numbers in the array. The Jolt specification includes a single "cardinality" operation that specifies the "numbers" array. The output JSON provides the distinct count of numbers within the array.

The Jolt specification for the "cardinality" operation follows this structure:
```json
{
  "operation": "cardinality",
  "spec": {
    "arrayField": "distinctCount"
  }
}
```
where "arrayField" represents the array field for which you want to calculate the distinct count.

You can include multiple "cardinality" operations in a Jolt specification to calculate the distinct count of multiple array fields or combine it with other Jolt operations for more complex transformations. `MANY` `ONE`.


#### 6. modify-default-beta :-
Certainly! In Jolt, the "modify-overwrite-beta" operation is used to modify or overwrite the value of a field in the input JSON with a new value. It allows you to update specific fields or add new fields to the output JSON. Here's an example of using the "modify-overwrite-beta" operation in Jolt:

Input JSON:
```json
{
  "name": "John",
  "age": 30,
  "city": "New York"
}
```

Jolt Specification:
```json
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "name": "John Doe",
      "city": "San Francisco",
      "country": "USA"
    }
  }
]
```

Output JSON:
```json
{
  "name": "John Doe",
  "age": 30,
  "city": "San Francisco",
  "country": "USA"
}
```

In this example, the input JSON contains the fields "name", "age", and "city". We want to modify the value of the "name" field to "John Doe", update the "city" field to "San Francisco", and add a new "country" field with the value "USA". The Jolt specification includes a single "modify-overwrite-beta" operation that specifies the field modifications and additions. As a result, the output JSON reflects the updated and new field values.

The Jolt specification for the "modify-overwrite-beta" operation follows this structure:
```json
{
  "operation": "modify-overwrite-beta",
  "spec": {
    "field1": "newValue1",
    "field2": "newValue2",
    ...
  }
}
```
where "field1", "field2", etc., represent the fields you want to modify or add, and "newValue1", "newValue2", etc., represent the new values for those fields.

You can include multiple "modify-overwrite-beta" operations in a Jolt specification to perform multiple updates or additions to the JSON structure.

#### 7. modify-default-beta :-
This is same as default operation the only difference is that here we can apply functions as well. For example

Input JSON
```json
{
  "name": "John",
  "age": 30,
  "city": "New York"
}
```
Output JSON
```json
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "name": "=toLower(@(1,name))",
      "city": "San Francisco",
      "country": "=toLower(@(1,city))"
    }
  }
]
```
## Wildcard

1. &
2. \* (asterisk)
3. @
4. $
5. \#
6. | (pipe)


#### 1. & Ampersand wildcard :-

In Jolt, the "&" wildcard is used to group multiple operations together within a single Jolt specification. It allows you to apply multiple transformations to the same field or set of fields in a concise manner. Here's an example of using the "&" wildcard in Jolt:

Input JSON:
```json
{
  "person": {
    "name": "John",
    "age": 30
  }
}
```

Jolt Specification:
```json
[
  {
    "operation": "shift",
    "spec": {
      "person": {
        "name": "&",
        "age": "&"
      }
    }
  }
]
```

Output JSON:
```json
{
  "name": "John",
  "age": 30
}
```

In this example, the input JSON has a nested "person" object with "name" and "age" fields. We want to extract these fields and place them directly in the output JSON without the "person" wrapper. The Jolt specification includes a single "shift" operation that uses the "&" wildcard to group the transformations. As a result, the output JSON contains the "name" and "age" fields at the top level.

The Jolt specification with the "&" wildcard follows this structure:
```json
{
  "operation": "shift",
  "spec": {
    "field1": "&",
    "field2": "&"
  }
}
```
where "field1", "field2", etc., represent the fields you want to extract or transform, and "&" is used as the wildcard to group multiple operations on the same field(s).

You can include multiple fields and operations using the "&" wildcard in a Jolt specification to perform various transformations on different fields while keeping the transformations concise and grouped together.


#### 2. \* Asterisk Wildcard :-
In Jolt, the wildcard character (*) can be used as part of the field name in Jolt specifications to match multiple fields with similar patterns. It allows you to perform transformations on fields that share a common prefix or suffix. `It can be used in LHS only.` . Here's an example of using the wildcard in Jolt:

Input JSON:
```json
{
  "person1_name": "John",
  "person1_age": 30,
  "person2_name": "Alice",
  "person2_age": 25
}
```

Jolt Specification:
```json
[
  {
    "operation": "shift",
    "spec": {
      "*name": "&.name",
      "*age": "&.age"
    }
  }
]
```

Output JSON:
```json
{
  "person1_name" : {
    "name" : "John"
  },
  "person1_age" : {
    "age" : 30
  },
  "person2_name" : {
    "name" : "Alice"
  },
  "person2_age" : {
    "age" : 25
  }
}
```

In this example, the input JSON contains fields with names like "person1_name", "person1_age", "person2_name", and "person2_age". We want to group these fields together based on the common prefix "person" and extract the name and age for each person. The Jolt specification includes a single "shift" operation that uses the wildcard (*) to match fields with the pattern "person*". The "&0" and "&1" symbols are used to refer to the matched value in the output JSON structure.

The Jolt specification for the "shift" operation with wildcard follows this structure:
```json
{
  "operation": "shift",
  "spec": {
    "fieldPrefix*": {
      "field1": "&0",
      "field2": "&1"
    }
  }
}
```
where "fieldPrefix*" represents the common prefix of the fields you want to match, and "field1" and "field2" represent the field names you want to extract or transform. The "&0" and "&1" symbols reference the matched values in the output JSON.

You can use the wildcard in combination with other Jolt operations to perform more complex transformations on fields that share common patterns in their names.

#### 3. @ Wildcard :-

In Jolt, the `@` symbol can be used as a wildcard in the "RHS" (right-hand side) of a Jolt specification to reference the value of a key in the input JSON. It allows you to access the value of a key and use it in a transformation rule. Here's an example of using the `@` wildcard in the "RHS" of a Jolt specification:

Input JSON:
```json
{
  "name": "John",
  "age": 30,
  "city": "New York"
}
```

Jolt Specification:
```json
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "name": "=concat('hello ',@(1,name))"
    }
  }
]
```

Output JSON:
```json
{
  "name" : "hello John",
  "age" : 30,
  "city" : "New York"
}

```

In this example, the input JSON contains three keys: "name", "age", and "city". We want to modify the value of the "name" field to include the name of the person and their age. The Jolt specification includes a single "modify-overwrite-beta" operation that specifies the new value for the "name" field using the `@` wildcard. The `@` wildcard is used to reference the value of the "name" key in the input JSON, and the `@age` wildcard is used to reference the value of the "age" key. As a result, the output JSON includes the modified value of the "name" field.

The Jolt specification using the `@` wildcard follows this structure:
```json
{
  "operation": "modify-overwrite-beta",
  "spec": {
    "field": "@(level, key)"
  }
}
```
In this example, `"field"` represents the field that you want to modify or add, `"New value"` represents the new value for the field, and `"@key"` represents the wildcard that references the value of a specific key in the input JSON.

The `@` wildcard is useful when you want to modify the value of a field based on the value of another field or perform calculations based on the values of different fields. It allows you to reference the values of specific keys and use them in your transformation rules.


#### 4. $ Wildcard :-
It can only be used in left hand side(LHS). It is used to create a list of keys we have in our JSON object.

For Example:-

Input JSON
```json
{
  "name": "vishal singh",
  "age": 21,
  "number": "9752982098"
}
```
Jolt Specification
```json
[
  {
    "operation": "shift",
    "spec": {
      "*": {
        "$": "keys"
      }
    }
  }
]

```

Output JSON

```json
{
  "keys" : [ "name", "age", "number" ]
}

```


#### 5. \# Wildcard :-

If used in LHS, it has the function of entering values ​​manually in the output JSON.

In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

Example of LHS :-

Input JSON 
```json
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "weight": 25
  }
}
```

Jolt Specification
```json
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "#default value": "product.keys"
      }
    }
  }
]

```

Output JSON

```json
{
  "product" : {
    "keys" : "default value"
  }
}
```

Example of RHS :-

Input JSON
```json
{
  "products": [
    {
      "code": "PROD-A",
      "value": 10
    },
    {
      "code": "PROD-B",
      "value": 20
    }
  ]
}
```

Jolt Specification

```json
[
  {
    "operation": "shift",
    "spec": {
      "products": {                     
        "*": {                          
          "code": "products[#2].&",     

          "value": "products[#2].price" 
        }
      }
    }
  }
]

```

Output JSON

```json
{
  "products": [
    {
      "code": "PROD-A",
      "value": 10
    },
    {
      "code": "PROD-B",
      "value": 20
    }
  ]
}
```

#### | (pipe) Wildcard :-

It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

For Example :-
Input JSON

```json
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  },
  "broker": {
    "brokerName": "demo",
    "email": "demo@email.com"
  }
}
```

Jolt Specification
```json
[
  {
    "operation": "shift",
    "spec": {
      "*": {
        "fullName|brokerName": "customer.name",
        "email": "customer.&"
      }
    }
  }
]

```

Output JSON

```json
{
  "customer" : {
    "name" : [ "Customer Example", "demo" ],
    "email" : [ "customer-example@email.com", "demo@email.com" ]
  }
}
```
## Functions In Jolt

In jolt we can use various functions as per our requirements. We can only use functions in mainly two operation they are `modify-overwrite-beta` and `modify-default-beta`. 

Usages
     
     "field_name":"=function_name(field)"


### String
     1. toLower
     2. toUpper
     3. concat
     4. join
     5. split
     6. substring
     7. trim
     8. leftPad
     9. rightPad

1. toLower :- This function is used for converting the given string into lower case.






### Number
     1.  min
     2.  max
     3.  abs
     4.  avg
     5.  intSum
     6.  doubleSum 
     7.  longSum
     8.  intSubtract
     9.  doubleSubtract
     10. longSubtract
     11. divide
     12. divideAndRound


### Type
     1. toInteger
     2. toDouble
     3. toLong
     4. toBoolean
     5. toString
     6. recursivelySquashNulls
     7. squashNulls 
     8. size

### List
     1. firstElement
     2. lastElement
     3. elementAt
     4. toList
     5. sort



## Alternative Of Jolt 

Few alternative of JOLT are:-

1. JSONata: JSONata is a query and transformation language for JSON. It provides a concise and powerful syntax for transforming JSON data. JSONata supports a wide range of operations, including filtering, mapping, grouping, and aggregation.

2. JSONPath: JSONPath is a query language for JSON that allows you to extract data from JSON documents based on a path-like expression. It provides a simple syntax for navigating and filtering JSON structures.

3. jq: jq is a lightweight and flexible command-line tool for parsing, filtering, and transforming JSON data. It has a rich set of built-in functions and operators for manipulating JSON structures. jq is particularly useful for processing JSON data in shell scripts or as part of command-line operations.

4. JMESPath: JMESPath is a query language for JSON data that allows you to extract and transform JSON using a simple and intuitive syntax. It provides a wide range of functions and operators for filtering, projecting, and manipulating JSON structures.

5. Apache NiFi: Apache NiFi is a data integration and processing framework that includes powerful capabilities for working with JSON data. It provides a visual interface for designing and executing data flows, including JSON transformations using a variety of processors and functions.


## Demerits of JOLT 
1. Jolt is not "stream" based, so if you have a very large JSON document to transform you need to have enough memory to hold it.
2. The transform process will create and discard a lot of objects, so the garbage collector will have work to do.

## Advantages of using JOLT
There are several advantages to using Jolt for JSON transformations:

1. Declarative Transformation: Jolt allows you to define transformations in a declarative manner using a JSON-based specification. This approach provides a clear separation between the input and output data structures, making it easier to understand and maintain the transformation logic.

2. Wide Range of Transformations: Jolt supports a variety of transformation operations, such as "shift," "modify," "remove," "sort," "concat," and more. This allows you to perform complex transformations, including data restructuring, field manipulation, filtering, sorting, and aggregation, all within a single framework.

3. JSON-centric Approach: Jolt is designed specifically for JSON data transformations. It provides a lightweight and efficient solution tailored to the unique characteristics of JSON, such as its hierarchical structure and flexible data types. This focus on JSON ensures that Jolt can handle complex JSON transformations efficiently and accurately.

4. Ease of Use: Jolt simplifies the process of writing JSON transformations by providing a straightforward syntax and intuitive set of operations. The JSON-based specification is easy to understand, even for non-programmers, and allows for quick development of transformation rules.

5. Wide Language Support: Jolt is implemented in Java but can be used in various programming languages through language-specific libraries or integrations. This enables developers to leverage Jolt's transformation capabilities in their preferred programming language or technology stack.

6. Open Source and Active Community: Jolt is an open-source project with an active community of contributors and users. This means that you can benefit from ongoing improvements, bug fixes, and community support. Additionally, the open-source nature of Jolt allows for customization and extensibility to suit specific requirements.

7. Performance: Jolt is designed to be performant, with optimizations for handling large JSON datasets efficiently. It leverages Java's speed and memory management capabilities to provide fast and scalable JSON transformations.

8. Integration Capabilities: Jolt can be easily integrated into existing data processing pipelines, frameworks, or systems. It supports various input and output formats, including JSON, CSV, Avro, and more, enabling seamless integration with other data processing tools and platforms.