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



   ## Task 4: add

1. What is Post-Redirect-Get and which problem does it solve?
   Post-Redirect-Get (PRG) is a pattern where a POST form submission is processed by the server and then answered with an HTTP redirect (302/303) to a GET page (e.g., redirecting to events.php?msg=added). It solves the problem of duplicate form submissions: when the user refreshes the page or clicks Back, the browser performs a harmless GET request instead of resubmitting the POST data and creating duplicate events.

2. Which function validated the seats? What does it return for "ten"?
   filter_var($seats, FILTER_VALIDATE_INT, ...) was used. For "ten", filter_var() returns false (not a valid integer), so validation fails and adds an error message to the errors list.

3. How is the date validated (two checks)?
   1) First check: format/validity check using DateTimeImmutable::createFromFormat("!Y-m-d", $date) (or filter/pattern) and verifying the formatted date matches the input exactly (and has no errors like invalid day such as 2027-02-31).
   2) Second check: logical/range check comparing the date to today's date or allowed range (e.g., ensuring it is a valid real date and/or in the future / not empty), plus checking against the expected YYYY-MM-DD structure.

4. What was the message when I changed the category value in DevTools?
   An error message saying the category is invalid / must be one of the allowed categories (whitelist validation failed, e.g., "Category must be one of: Social, Workshop, Talk, Competition"). Because the server validates against a whitelist array, tampering with the <select> in DevTools is rejected.

5. Where should text be escaped: when it is saved or when it is printed? Why?
   When it is printed (output), using e() / htmlspecialchars(). Store the raw original text in the JSON file so the data stays accurate and flexible for other outputs (like JSON API or CSV export). Escaping at print time prevents XSS in HTML context without permanently altering the stored data (escaping on save would double-escape or corrupt text in non-HTML contexts).



   ## Task 5: delete and export

### HTTP Status Code Test Table

| Request | Expected Status Code | Actual Status Code / Result |
|---|---|---|
| GET delete.php?id=1 | 405 Method Not Allowed | 405 Method Not Allowed ("POST required") |
| GET delete.php (no id) | 405 Method Not Allowed | 405 Method Not Allowed |
| POST delete.php?id=9999 (missing id) | 404 Not Found | 404 Not Found ("Event not found") |
| POST delete.php?id=1 (valid) | 302 Found (Redirect) | 302 Redirect to events.php?msg=deleted |
| GET export.php | 200 OK | 200 OK (downloads events.csv) |

1. Why must delete use POST?
   HTTP GET requests should be safe and idempotent (only read data, never change state). If delete used GET, a browser preloader, search engine crawler, or an attacker embedding an image/link (<img src="delete.php?id=1">) could accidentally or maliciously delete events just by visiting or loading a URL. Requiring POST prevents accidental deletions via links/URLs and forces an explicit form submission.

2. What do the two headers in export.php do?
   - `header("Content-Type: text/csv; charset=utf-8");` tells the browser the response is a CSV file, not HTML.
   - `header("Content-Disposition: attachment; filename=\"events.csv\"");` tells the browser to download the response as a file named events.csv instead of displaying it in the browser window.

3. Why does delete.php use basename() before unlink()?
   To prevent path traversal attacks. If an event's poster path came from user-controlled data (e.g., "../../includes/functions.php"), calling basename() strips away any directory components and returns only the filename, ensuring unlink() only deletes inside the intended uploads/ folder and cannot delete arbitrary files on the server.

4. What does fputcsv do for a value that contains a comma?
   It automatically wraps that field in double quotes (e.g., "Main Hall, Block A") and escapes any internal double quotes so the comma is treated as part of the value rather than as a column separator, keeping the CSV structure valid when opened in Excel/Sheets.


   ## Task 6: upload

| Test | Result |
|---|---|
| Normal PNG | Accepted. Saved to `uploads/` with a random 16-char hex name, and thumbnail shown in the Poster column of `events.php`. |
| File over 1 MB | Rejected. Validation error shown: "The poster must be smaller than 1 MB." |
| fake.jpg (really text) | Rejected. `finfo` detects `text/plain` (not in allowed image MIME types), so error shown: "The poster must be a real JPG, PNG or WEBP image." |
| shell.png (really PHP) | Rejected. `finfo` detects PHP/text MIME type instead of `image/png`, and `getimagesize()` returns false, so it is blocked. |

1. Why is the real type checked with finfo and not with the file name or the browser's type?
   The file extension (file name) and the browser-supplied `$_FILES["poster"]["type"]` can both be easily forged by an attacker. For example, a user can rename `shell.php` to `shell.png` or alter the HTTP request header to say `image/png`. `finfo` inspects the actual bytes/magic numbers inside the file on the server, and combined with `getimagesize()`, it reliably confirms the file is genuinely an image.

2. Why does the file get a random name?
   - Prevents filename collisions (two users uploading `poster.png` would overwrite each other).
   - Prevents attackers from choosing dangerous filenames (like `shell.php` or path traversal `../functions.php`).
   - Makes the uploaded file path unguessable (`bin2hex(random_bytes(8))`).
   - Ensures the extension matches the verified MIME type (`.jpg`, `.png`, `.webp`).

3. What does .htaccess in uploads protect against?
   It disables script execution inside the `uploads/` folder (blocks PHP/Apache from running `.php` files there). Even if a malicious script somehow bypassed the MIME checks and got uploaded, Apache would serve it as plain text instead of executing it, preventing Remote Code Execution (RCE).

4. Which PHP settings limit upload size? (Search upload_max_filesize in php.ini.)
   - `upload_max_filesize` — maximum size allowed for a single uploaded file (e.g. `2M` in `php.ini`).
   - `post_max_size` — maximum size of the entire POST request (must be >= `upload_max_filesize`).
   - `max_file_uploads` — maximum number of files allowed per request.
   - `memory_limit` — caps memory used when processing uploads.



   ## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
|---|---|---|---|
| 1 | Added an event with title `<img src=x onerror=alert(1)>` | Displayed as literal text in the table; no alert/script ran | `e()` using `htmlspecialchars()` when printing title |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Shown as literal text inside the search box; no alert/script ran | `e($q)` when printing the search input value |
| 3 | Opened `delete.php` directly in the address bar (GET) | HTTP 405 Method Not Allowed; no data changed | `if ($_SERVER["REQUEST_METHOD"] !== "POST") { http_response_code(405); exit(...); }` |
| 4 | Sent POST to `delete.php` with `id=abc` (changed hidden input in DevTools) | Redirected/shown "does not exist"; no data changed | `filter_var($id, FILTER_VALIDATE_INT)` + 404 check / "event does not exist" |
| 5 | Uploaded a 2 MB image | Size error message shown; event not saved | `$file["size"] > 1_000_000` check in `add.php` |
| 6 | Uploaded a text file renamed to `.png` | Image validation error shown; nothing saved | `finfo` MIME check (`FILEINFO_MIME_TYPE`) + `getimagesize()` check |
| 7 | Opened `data/events.json` and `uploads/` in browser | 403 Forbidden / access refused; directory listing blocked | `.htaccess` (`Require all denied` / `Options -Indexes`) in `data/` and `uploads/` |
| 8 | Opened `api/events.php?id=1%20OR%201=1` | 404 JSON error (`id` validated as integer) | `filter_var($id, FILTER_VALIDATE_INT)` + `http_response_code(404)` in `api/events.php` |

Something I would still improve (hint: CSRF tokens for forms, login for the admin pages, a real database):
Add CSRF tokens to the add and delete forms so cross-site requests cannot delete events, add login/authentication to protect admin pages, and move storage from JSON files to a real database (e.g., SQLite/MySQL with prepared statements) for better concurrency and security.