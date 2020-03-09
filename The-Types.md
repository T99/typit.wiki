## Typit Types

Typit contains a number of built-in types that describe primitive types (`strings`, `booleans`, `numbers`, etc), common type bounds (`void`, `never`, etc), as well as type 'concepts' (`unknown`, `not-present`, etc).

This page serves as an overview of all of these built-in types and their functions/general use cases.

For more information on any of the types specified on this page, links will also be present to go to the more in-depth reference material for each type.

## Table of Contents

 - [StandardType](#standardtype)
   - [`NUMBER`](#standardtypenumber)
   - [`BOOLEAN`](#standardtypeboolean)
   - [`STRING`](#standardtypestring)
 - [SpecialType](#specialtype)
   - [`ANY`](#specialtypeany)
   - [`VOID`](#specialtypevoid)
   - [`UNDEFINED`](#specialtypeundefined)
   - [`NULL`](#specialtypenull)
   - [`NOT_PRESENT`](#specialtypenotpresent)
   - [`UNKNOWN`](#specialtypeunknown)

## StandardType

The `StandardType` class enumerates the types of the regular primitive types found in JavaScript/TypeScript. 

---

#### `StandardType.NUMBER`

Numeric values conform to this type:

```typescript
StandardType.NUMBER.checkConformity(5); // true
```

Non-numeric values do not:

```typescript
StandardType.NUMBER.checkConformity("goober");    // false
StandardType.NUMBER.checkConformity("11");        // false
StandardType.NUMBER.checkConformity(true);        // false
StandardType.NUMBER.checkConformity({ key: 42 }); // false
```

Note that the `NaN` ('not a number') value is _technically actually a numeric value_:

```typescript
StandardType.NUMBER.checkConformity(NaN); // true
```

If you need to additionally check that a given value is not `NaN` you can just check directly against it:

```typescript
if (value === NaN) { /* Handle NaN value. */ }
```

---

#### `StandardType.BOOLEAN`

Boolean values (`true` and `false`) conform to this type:

```typescript
StandardType.BOOLEAN.checkConformity(true);  // true
StandardType.BOOLEAN.checkConformity(false); // true
```

Non-boolean values do not:

```typescript
StandardType.BOOLEAN.checkConformity("booger");       // false
StandardType.BOOLEAN.checkConformity("true");         // false
StandardType.BOOLEAN.checkConformity(1711);           // false
StandardType.BOOLEAN.checkConformity({ key: "wee" }); // false
```

---

#### `StandardType.STRING`

String value conform to this type:

```typescript
StandardType.STRING.checkConformity("Hello, world!"); // true
StandardType.STRING.checkConformity("");              // true
StandardType.STRING.checkConformity("09182734");      // true
```

Non-string values do not:

```typescript
StandardType.BOOLEAN.checkConformity(41210);                      // false
StandardType.BOOLEAN.checkConformity(false);                      // false
StandardType.BOOLEAN.checkConformity([ 1, 2, 3, 'a', 'b', 'c' ]); // false
StandardType.BOOLEAN.checkConformity({ key: "bar" });             // false
```

---

## SpecialType

Description.

---

#### `SpecialType.ANY`

Content.

---

#### `SpecialType.VOID`

Content.

---

#### `SpecialType.UNDEFINED`

Content.

---

#### `SpecialType.NULL`

Content.

---

#### `SpecialType.NOT_PRESENT`

Content.

---

#### `SpecialType.UNKNOWN`

Content.