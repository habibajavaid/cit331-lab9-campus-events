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


   ## Task 3: list

| Address | Events shown |
|---|---|
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 4 |
| category=Talk&when=past | 0 |

1. What does `use ($category, $when, $q, $today)` do in the filter function?
   It imports the outer variables `$category`, `$when`, `$q`, and `$today` into the anonymous function's (closure's) local scope so the callback can compare each event against the current filter values and today's date. Without `use (...)`, those variables would be undefined inside the arrow/closure function.

2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?
   Dates are stored in ISO format `YYYY-MM-DD`. Because year, month, and day are fixed-width and ordered from largest unit to smallest, lexicographical (alphabetical/string) comparison gives the exact same result as chronological comparison. So `"2027-01-12" < "2027-02-01"` is true as a string and as a date. It would fail if formats like `d/m/Y` or `M j, Y` were used.

3. Why are the flash messages looked up in an array instead of printed?
   Security (prevent XSS / header/message injection). The `?msg=` value comes from the URL query string, so anyone can put arbitrary text or HTML/script in it. Using a whitelist array (e.g. `["added" => "...", "deleted" => "..."]`) and checking `array_key_exists($key, $messages)` ensures only predefined safe messages are ever displayed, and unknown values like `?msg=<b>hi</b>` are ignored.

4. Which array functions calculate the statistics?
   - `count($events)` — total number of events shown
   - `array_filter()` — count of upcoming events (and/or past events)
   - `array_column()` + `array_sum()` — total seats in total (or `array_reduce()`)
   - `array_count_values()` + `count()` — number of distinct categories