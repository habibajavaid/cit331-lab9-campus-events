Task 1: arrays
What does unset() leave behind in the keys of an indexed array?
It leaves a gap. The other keys are not renumbered.
Why did array_filter print keys 2, 3, 4? How do I get a fresh list?
It keeps the original keys of the matching records. array_values() gives a list starting at 0.
What is the PHP equivalent of JavaScript's map, filter and reduce?
array_map, array_filter and array_reduce.
What does usort need as its second argument, and what does <=> return?
A comparison function. <=> returns -1, 0 or 1 for less, equal or greater.
Why is an array of records the same shape as JSON?
A list of associative arrays matches a JSON array of objects.