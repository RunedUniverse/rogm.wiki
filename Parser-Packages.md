The Parser Packages provide the ability to serialize/deserialize Objects to/from Strings.

available Parser Packages:
+ [JSON](#json)

## JSON
The JSON Parser Package de-/serializes any Object from/to Strings as defined by the
[**J**ava**S**cript **O**bject **N**otation](https://www.w3schools.com/js/js_json_intro.asp)

**Maven Dependency:**
```xml
<!-- Parser: JSON -->
<dependency>
  <groupId>net.runeduniverse.lib.rogm.parser</groupId>
  <artifactId>rogm-parser-json</artifactId>
  <version>2.1.1</version>
</dependency>
```

**configurable Features:**
+ SERIALIZE_NULL_AS_EMPTY_OBJECT
  - **TRUE**  serializes `null` Objects to `{}`
  - **FALSE [D]** serializes `null` Objects to `null`
+ SERIALIZER_QUOTE_FIELD_NAMES
  - **TRUE [D]**  addes quotes field names like `"<key>": <value>`
  - **FALSE** writes field names as is, like `<key>: <value>`
+ DESERIALIZER_ALLOW_UNQUOTED_FIELD_NAMES
  - **TRUE**  reads unquoted field names as is
  - **FALSE [D]** throws Exception when encountering unquoted field names
+ DESERIALIZER_FAIL_ON_UNKNOWN_PROPERTIES
  - **TRUE**  throws Exception when encountering unmapped properties
  - **FALSE [D]** ignores unmapped properties
+ MAPPER_AUTO_DETECT_GETTERS
  - **TRUE [D]**  serializes variables returned by Object-Getters
  - **FALSE** ignores Object-Getters entirely
+ MAPPER_AUTO_DETECT_IS_GETTERS
  - **TRUE [D]**  serializes variables returned by Boolean-Getters
  - **FALSE** ignores Boolean-Getters entirely
+ MAPPER_AUTO_DETECT_SETTERS
  - **TRUE [D]**  deserializes variables required by Object-Setters
  - **FALSE** ignores Object-Setters entirely
