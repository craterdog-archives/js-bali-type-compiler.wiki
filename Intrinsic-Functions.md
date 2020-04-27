<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Intrinsic Functions
The following defines each intrinsice function supported by the Bali Virtual Machine™.

#### addItem(collection, item)
This function attempts to add the specified item to the specified collection.  It returns the
updated collection.

#### addItems(collection, items)
This function attempts to add the specified collection of items to the specified collection.
It returns the updated collection.

#### ancestry(component)
This function returns a list of names for the types that the specified component has in its
ancestry.

#### and(first, second)
This function returns the logical conjunction (AND) of the specified logical components.

#### arccosine(ratio)
This function returns the angle that is the inverse cosine of the specified ratio of sides of
a triangle.

#### arcsine(ratio)
This function returns the angle that is the inverse sine of the specified ratio of sides of a
triangle.

#### arctangent(opposite, adjacent)
This function returns the angle that is the inverse tangent of the ratio of the specified
sides of a triangle.

#### areEqual(first, second)
This function determines whether or not the specified components are equal to each other.

#### areSame(first, second)
This function determines whether or not the specified components are actually the same component.

#### areValid(current, next)
This function determines whether or not the specified next version string is a valid next version
string for the specified current version string.

#### association(key, value)
This function returns a new association between the specified key and value.

#### authority(reference)
This function returns as text the authority part of the specified reference.

#### base2(binary, indentation)
This function returns as text a base 2 encoding of the specified binary string prepending the
specified indentation to each line.

#### base16(binary, indentation)
This function returns as text a base 16 encoding of the specified binary string prepending the
specified indentation to each line.

#### base32(binary, indentation)
This function returns as text a base 32 encoding of the specified binary string prepending the
specified indentation to each line.

#### base64(binary, indentation)
This function returns as text a base 64 encoding of the specified binary string prepending the
specified indentation to each line.

#### binary(number, parameters)
This function returns a new binary string composed of the specified number of random bytes and
parameterized using the specified parameters.

#### boolean(component)
This function determines whether or not the specified component has an _interesting_ value.  Values
that are not considered interesting include `none`, `""`, `''`, `[ ]`, `[:]`, `false`, `0`, and
probabilities that are less than `.5`.

#### bytes(tag)
This function returns a binary string containing the bytes that make up the specified tag.

#### catalog(items, parameters)
This function returns a new catalog containing the specified items and parameterized
using the specified parameters.

#### coinToss(probability)
This function returns the results of a random coin toss where the coin is weighted with the specified
probability.

#### comparison(first, second)
This function returns a whole number in the range `-1..1` describing whether the first specified
component is less than (`-1`), equal to (`0`), or greater than (`1`) the second specified component.

#### complement(angle)
This function returns an angle that is the complement of the specified angle. The complementary angle
adds to the specified angle to equal `π/2`.

#### component(source)
This function returns the component defined by the specified source text.

#### concatenation(first, second)
This function returns a new chainable component that is the result of appending the second specified
chainable component to the first specified chainable component.

#### conjugate(number)
This function returns the complex conjugate of the specified complex number.

#### containsAll(collection, items)
This function determines whether or not *all* of the specified items are contained in the specified
collection.

#### containsAny(collection, items)
This function determines whether or not *any* of the specified items are contained in the specified
collection.

#### containsItem(collection, item)
This function determines whether or not the specified item is contained in the specified collection.

#### cosine(angle)
This function returns a number that is the ratio of the adjacent side to the hypotenuse of a right
triangle with the specified angle.

#### day(moment)
This function returns a number representing the day part of the specified moment.

#### days(duration)
This function returns the number of days in the specified duration.

#### default(component, defaultValue)
This function returns the specified component if its boolean representation is `true` and
the default value if it is `false`.

#### degrees(angle)
This function returns the number of degrees that is represented by the specified angle.

#### difference(first, second)
This function returns the difference between the two specified scalables.

#### document(component, indentation)
This function returns a text document representation of the specified component prepending
the specified indentation to each line.

#### doesMatch(component, pattern)
This function determines whether or not the specified component matches the specified
pattern.

#### duplicate(component)
This function returns an exact copy of the specified component.

#### duration(firstMoment, lastMoment)
This function returns the duration of time between the first specified moment and the last
specified moment.

#### earlier(moment, duration)
This function returns the moment in time that is earlier than the specified moment in time
by the specified duration of time.

#### exponential(base, exponent)
This function returns the number which is the specified base number raised to the specified
exponent.

#### extraction(catalog, keys)
This function returns a copy of the specified catalog containing only the associations with
the specified keys.  The associations will be in the same order as the specified keys.

#### factorial(number)
This function returns the number that is the factorial of the specified number.

#### first(range)
This function returns the first number in the specified range.

#### format(moment)
This function returns the text defining the ISO 8601 standard format of the specified moment.

#### fragment(reference)
This function returns as text the fragment part of the specified reference.

#### hash(component)
This function returns a number in the range -2147483648..2147483647 for the specified component
that is statistically spread evenly over the that range depending on the value of the component.

#### hasNext(iterator)
This function determines whether or not the specified iterator has another item after the
current slot.

#### hasPrevious(iterator)
This function determines whether or not the specified iterator has another item before the
current slot.

#### head(queue)
This function returns the item that is currently at the head of the specified queue.

#### hour(moment)
This function returns a number representing the hour part of the specified moment.

#### hours(duration)
This function returns the number of hours in the specified duration.

#### HTML(component, style)
This function returns a text HTML representation of the specified component using the
specified style sheet for formatting.

#### imaginary(number)
This function returns the imaginary part of the specified complex number.

#### index(sequence, item)
This function returns the index of the specified item in the specified sequence
as a number in the range from 1 to the number of items in the sequence, or `0`
if the specified item is not in the specified sequence.

#### insertItem(list, index, item)
This function inserts the specified item into the specified list at the specified index.
It returns the updated list.

#### insertItems(list, index, items)
This function inserts the specified items into the specified list at the specified index.
It returns the updated list.

#### interfaces(component)
This function returns a list of the names of the interfaces supported by the type of the
specified component.

#### inverse(scalable)
This function returns the inverse of the specified scalable component.

#### isEmpty(sequence)
This function determines whether or not the specified sequence is empty.

#### isInfinite(number)
This function determines whether or not the value of the specified number is infinite.

#### isLess(first, second)
This function determines whether or not the value of the first specified component is less
than the value of the second specified component.

#### isMore(first, second)
This function determines whether or not the value of the first specified component is more
than the value of the second specified component.

#### isParameterized(component)
This function determines whether or not the specified component is parameterized.

#### isType(component, type)
This function determines whether or not the specified component is of the specified type.

#### isUndefined(number)
This function determines whether or not the value of the specified number is undefined.

#### isZero(number)
This function determines whether or not the value of the specified number is zero.

#### item(sequence, index)
This function returns the item that is at the specified index in the specified sequence.

#### items(sequence, range)
This function returns the sequence of items for the specified index range in the specified
sequence.

#### iterator(sequence)
This function returns an iterator for the specified sequence.

#### key(association)
This function returns the key for the specified association.

#### keys(catalog)
This function returns a list of the keys for the specified catalog.  The order of the keys
is maintained.

#### keyValue(catalog, key)
This function returns the value associated with the specified key in the specified catalog.

#### last(range)
This function returns the last number in the specified range.

#### later(moment, duration)
This function returns the moment in time that is later than the specified moment in time
by the specified duration of time.

#### levels(version)
This function returns a list of numbers corresponding to the version levels for the specified
version string.

#### list(items, parameters)
This function returns a new list containing the specified items and parameterized
using the specified parameters.

#### logarithm(base, value)
This function returns the number which is the logarithm for the specified base number
of the specified number value.

#### magnitude(number)
This function returns the magnitude of the specified complex number.

#### millisecond(moment)
This function returns a number representing the millisecond part of the specified moment.

#### milliseconds(duration)
This function returns the number of milliseconds in the specified duration.

#### minute(moment)
This function returns a number representing the minute part of the specified moment.

#### minutes(duration)
This function returns the number of minutes in the specified duration.

#### month(moment)
This function returns a number representing the month part of the specified moment.

#### months(duration)
This function returns the number of months in the specified duration.

#### next(iterator)
This function returns the item following the current slot position for the specified iterator.

#### nextVersion(version, level)
This function returns the next version string for the specified version string incremented at
the specified level.

#### not(logical)
This function returns the logical inverse (NOT) of the specified logical component.

#### now()
This function returns the current moment in time.

#### number(numerical)
This function returns the number value for the specified numerical component.

#### or(first, second)
This function returns the logical disjunction (OR) of the specified logical components.

#### parameter(component, key)
This function returns the parameter value associated with the specified key in the parameters
for the specified component, or `none` if the parameter does not exist.

#### parameters(component)
This function returns the catalog of parameters associated with the specified component.

#### parent(tree)
This function returns the parent component for the specified tree.

#### path(reference)
This function returns as text the path part of the specified reference.

#### phase(number)
This function returns the phase angle of the specified complex number.

#### previous(iterator)
This function returns the item preceding the current slot position for the specified iterator.

#### probability()
This function returns a new random probability in the range from `0` (`false`) to `1` (`true`).

#### procedure(statements, parameters)
This function returns a new procedure component composed of the specified statements and
parameterized using the specified parameters.

#### product(first, second)
This function returns a number that is the product of the first specified number and the second
specified number.

#### query(reference)
This function returns as text the query part of the specified reference.

#### queue(items, parameters)
This function returns a new queue containing the specified items and parameterized
using the specified parameters.

#### quotient(first, second)
This function returns a number that is the quotient of the first specified number and the second
specified number.

#### radians(angle)
This function returns the number of radians that is represented by the specified angle.

#### range(first, last, parameters)
This function returns a range element defined by the specified first and last numbers and
parameterized by the specified parameters.

#### real(number)
This function returns the real part of the specified complex number.

#### reciprocal(number)
This function returns the number that is the reciprocal of the specified number.

#### remainder(first, second)
This function returns a number that is the *remainder* of the quotient of the first specified number
and the second specified number.

#### removeAll(collection)
This function removes all items from the specified collection.  It returns the updated collection.

#### removeHead(queue)
This function removes from the specified queue the head item and returns it.

#### removeIndex(list, index)
This function removes from the specified list the item at the specified index and returns it.

#### removeItem(set, item)
This function removes from the specified set the specified item.  The updated set is returned.

#### removeItems(set, items)
This function removes from the specified set the specified items.  The updated set is returned.

#### removeRange(list, range)
This function removes from the specified list the items for the specified index range.  The
updated list is returned.

#### removeTop(stack)
This function removes from the specified stack the top item and returns it.

#### removeValue(catalog, key)
This function removes from the specified catalog the value associated with the specified key.  The
updated catalog is returned.

#### removeValues(catalog, keys)
This function removes from the specified catalog the values associated with the specified keys.  The
updated catalog is returned.

#### reverseItems(sortable)
This function reverses the order of the items in the specified sortable collection.  The updated
sortable collection is returned.

#### sans(first, second)
This function returns the logical material nonimplication (SANS) of the specified logical components.

#### scaled(scalable, factor)
This function returns a scalable component that is the specified scalable component scaled by the
specified number factor.

#### scheme(reference)
This function returns as text the scheme part of the specified reference.

#### second(moment)
This function returns a number representing the second part of the specified moment.

#### seconds(duration)
This function returns the number of seconds in the specified duration.

#### set(items, parameters)
This function returns a new set containing the specified items and parameterized
using the specified parameters.

#### setItem(list, index, item)
This function sets the value at the specified index in the specified list to the specified item.  The
updated list is returned.

#### setSubcomponent(composite, element, subcomponent)
This function sets the value associated with the specified element key in the specified composite
component to the specified subcomponent value.  The updated composite component is returned.

#### setValue(catalog, key, value)
This function sets the value associated with the specified key in the specified catalog to the
specified value.  The updated catalog is returned.

#### shuffleItems(list)
This function shuffles the order of the items in the specified list.  The updated list is returned.

#### sine(angle)
This function returns a number that is the ratio of the opposite side to the hypotenuse of a right
triangle with the specified angle.

#### size(sequence)
This function returns the number of items that are in the specified sequence.

#### sortItems(sortable)
This function places the items in the specified sortable collection in their _natural_ order.  The
updated sortable collection is returned.

#### stack(items, parameters)
This function returns a new stack containing the specified items and parameterized
using the specified parameters.

#### statements(procedure)
This function returns the statements that define the specified procedure.

#### subcomponent(composite, element)
This function returns the value associated with the specified element key in the specified composite
component.

#### sum(first, second)
This function returns a number that is the sum of the first specified number and the second
specified number.

#### supplement(angle)
This function returns an angle that is the supplement of the specified angle. The supplementary
angle adds to the specified angle to equal `π`.

#### supportsInterface(component, iface)
This function determines whether or not any of the ancestors of the specified component support
the specified interface name.

#### tag(size)
This function returns a new random tag with the specified number of bytes.

#### tangent(angle)
This function returns a number that is the ratio of the opposite side to the adjacent side of a
right triangle with the specified angle.

#### toEnd(iterator)
This function moves the specified iterator to the slot that is just past the last item in the
sequence being iterated over.

#### top(stack)
This function returns the item that is currently on top of the specified stack.

#### toSlot(iterator, slot)
This function moves the specified iterator to the specified slot in the sequence being iterated
over.

#### toStart(iterator)
This function moves the specified iterator to the slot that is just before the first item in the
sequence being iterated over.

#### tree(type, children)
This function returns a new tree component of the specified type name containing the specified
children nodes.

#### type(component)
This function returns the name of the type of the specified component.

#### value(association)
This function returns the key for the specified association.

#### values(catalog, keys)
This function returns a list of the values associated with the specified keys in the specified
catalog.

#### weeks(duration)
This function returns the number of weeks in the specified duration.

#### xor(first, second)
This function returns the logical exclusive disjunction (XOR) of the specified logical components.

#### year(moment)
This function returns a number representing the year part of the specified moment.

#### years(duration)
This function returns the number of years in the specified duration.

