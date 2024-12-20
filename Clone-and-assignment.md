# Context

## Duplication

Currently, there are two ways to duplicate data

**Assignment**

```v
a = b
```
* E.g., works well for simple types (i.e., int, float, string)

**Cloning**

```v
a = b.clone()
```
* Works with arrays and maps (required by compiler for maps)

## Type Implementation

Types are implemented as either data, or a reference to data. Some require special handling to duplicate (in any meaningful way):

| Type | Implementation | Special handling required? |
|------|----------------|----------------------------|
| simple | data | no |
| struct | data (which may contain references) | yes, if structs contain fields of types with reference implementations, or embedded structs which do |
| array | reference | yes, if array of type with reference implementation |
| sumtype | reference | yes |
| map | reference | yes, if map of type with reference implementation |

# Problem

## Results of using assignment and clone

The result of using assignment and clone on different types is not consistent and is often not obvious.

| Type | Result of assignment | Result of clone() |
|------|----------------------|-------------------|
| simple | ✔️ copy | ❌ unavailable |
| struct | ⚠️ partial copy<sup>1</sup> | ❌ unavailable |
| array | ✔️ reference to shared array | ⚠️ shallow copy (of n-dimentional array, reference values not duplicated)<sup>2</sup> |
| sumtype | ✔️ reference to shared value | ❌ unavailable<sup>3</sup> |
| map | ❌ unavailable / ✔️ reference to shared map<sup>4</sup> | ⚠️ shallow copy (reference values not duplicated)<sup>5</sup> |

<sup>1</sup> struct fields which are simple types (including fields which are sub-structs) are duplicated, however fields (including fields in any sub-structs) which are array, map and sumtype values are references to shared values (and are not duplicated)

<sup>2</sup> inconsistent result of clone()ing array values:
* array of simple types: duplicate
* array of sumtypes or maps: references to shared values
* array of structs: partially duplicate (can include references to shared values, see <sup>1</sup>)

<sup>3</sup> there is no built-in way to duplicate a sumtype value

<sup>4</sup> compiler requires clone() for maps, but allows assignment as a struct field, in which case it duplicates a reference to a shared map

<sup>5</sup> inconsistent result of clone()ing map values:
* map of simple types: duplicate 
* map of structs, sumtypes, maps and arrays: reference to shared value

## Summary

* Assignment is *mostly* consistent. But it needs to be understood that:

  * assignment a) duplicates data, and b) duplicates references to a shared data

  * arrays, maps and sumtypes are references and will not be duplicated by assignment

  * structs may contain references -- including in embedded structs -- to arrays, maps and sumtypes, which will not be duplicated by assignment

* Clone()ing is inconsistent and often unavailable.

## Issues

(A) Requiring use of clone() for maps is inconsistent (not required for arrays, required for maps).

(B) There is no provided way to duplicate sumtypes.

(C) There is no consistent way to shallow copy types (assignment for struct, clone() for array and map)

(D) There is no provided way to deep copy types (arrays, maps, struct, sumtype).

## Versions

Correct as of `V 0.4.8 eb74422`.

# Proposals

## Proposal 1: Make clone() perform deep copy everywhere

Extend clone() function, making it available for all types (including built-in types), to always return a deep copy, recursively calling clone() on contained values (as necessary) to ensure complete duplication.

* Compiler can optimise-away clone() for simple types
* Compiler generates default clone() for structs to recurse on reference-type fields
  * User-defined clone() function overrides default
* Array and map clone() updated to recurse on reference-type values
* Compiler generates sumtype clone(), which recurses on value

**Resolves**: Issues B, C and D

**Compatibility**: Existing code which uses clone() on maps and arrays and which relies on duplicate references to shared data (e.g., by changing shared values in maps, arrays or struct fields) will break.

**Issues**:

* No way to create shallow copies of arrays, maps and sumtypes.

### Variation A: Make assignment of reference types perform shallow copies

Compiler converts `a = b` to code which performs shallow copies of reference types (as is the case with clone() currently).

**Issues**:

* Provides no way to duplicate references to shared values.

* Tricky to enforce in (e.g.) struct assignment-copying.

## Proposal 2: Make clone() perform shallow copy and dup() perform deep copy everywhere

Provides complete facilities to a) duplicate references, b) shallow copy, and c) deep copy.

Assignment unchanged: it duplicates data and references to shared values.

Extend clone(), making it available for all types (including built-in types), to always return a shallow copy.  E.g., cloning an array of maps would duplicate the array but not the maps.

Introduce dup(), making it available for all types (including built-in types), to always return a deep copy, recursively calling dup() on contained values (as necessary) to ensure complete duplication.

* Compiler can optimise-away clone() and dup() for simple types
* Compiler generates clone() for structs and sumtypes, which is identical to assignment
* Compiler generates default dup() for structs to recurse on reference-type fields
  * User-defined dup() function overrides default
* Compiler generates dup() for array, map and sumtypes, which recurses on reference-type values

**Resolves**: Issues B, C and D

**Compatibility**: Existing code which already defines dup(), possibly with different signature, will break.

**Issues** None

## Proposal 3: Stop requiring clone() for maps

Assignment results in a reference to a shared map. This is how assignment works for arrays. Duplicating a reference to a shared map may be desirable behaviour.

**Resolves**: Issue A

**Compatibility**: 100%

**Issues:** None

## Proposal 4: Require clone() for arrays, structs and sumtypes

For consistency, since they can all duplicate references to shared values.

**Resolves**: Issue A

**Compatibility**: Very bad!

**Issues:**

* Being required to clone() everything may raise user blood pressure.

# Principals

## Some level of understanding of type implementation required

User is a software engineer. User can be expected to understand that some types are data and some are references to data.

**If true:**

* We should document this and make it as obvious as possible.

* Assignment should do what is does in C: copy data, duplicate references.

* We should provide a consistent way for the user to make shallow and deep copies.

**If false:**

* We should make it as transparent as possible.

* Assignment should "just work" for all types.

  * Could take Java approach, where everything is a reference?

  * Could make any assignment perform deep copy and get rid of clone() altogether?
