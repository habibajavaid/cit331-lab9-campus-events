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




## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
   LOCK_EX requests an exclusive (write) lock on the file while file_put_contents() writes to it. A web application can receive multiple requests at the same time; without LOCK_EX, two requests writing at once could interleave and corrupt or truncate the JSON file. LOCK_EX makes the second writer wait until the first write finishes.

2. What does loadEvents return when the file is damaged? Why not let the error show?
   It returns an empty array []. We do not let raw warnings/errors show because displaying file paths, JSON syntax errors, or stack traces to visitors leaks internal server details and looks broken; handling it gracefully lets the app keep running safely and report the issue in a controlled way.

3. Why is the data folder blocked with .htaccess?
   To prevent visitors from requesting data/events.json directly in the browser. If the data folder is publicly readable, anyone could download all event records (including email addresses) or potentially try to tamper with files. Blocking direct web access with .htaccess keeps the JSON file private so only PHP on the server can read/write it.

4. What did the test page print for each row?
   Each row printed the event's ID, title, category, formatted date (e.g. 12 Jan 2027), and seats count loaded from data/events.json, followed by the write/reload check showing that saving with LOCK_EX succeeded, the test event was found after reload, and the original event count was restored.

5. What would happen to the data if two visitors saved at the same instant without a lock?
   Both requests would read and write the same file concurrently. The second write could overwrite the first, or the two writes could interleave and produce incomplete/invalid JSON (causing json_decode to fail on the next load and data to be lost/corrupted).