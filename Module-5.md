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

#### 1. Shift :- It is used for changing the values, structure of the a JSON keeping the values contained in the same JSON.

