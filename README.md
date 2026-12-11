# ClinicConnect (Java web application)

A web-based student health records and clinic management prototype. A small Java server (built into the JDK, no libraries)
serves a browser interface and a JSON API on localhost. All clinic data are synthetic.

Build:  `sh build.sh`            (compiles to out/ and copies web/ to out/web)
Run:    `sh run.sh [port] [data-file]`   then open http://localhost:8080 in a browser
Demo accounts (synthetic): staff / staff123 (Staff), patient / patient123 (Patient).
Tests:  `java -cp out clinicconnect.test.TestRunner results`   (120 Java tests: unit, service, web/HTTP)
        `python3 test/browser_tests.py`   (9 browser tests in Chrome; needs Python Playwright and Chrome)
Benchmark: `java -cp out clinicconnect.test.Benchmark results`
Screenshots: `python3 test/screenshots.py`

Custom structures (no Java collection classes for clinic data): dynamic array, singly linked list (patient history), linked stacks (undo and redo of Call Next),
binary min-heap priority queue (waiting queue), hash table (accounts, Form ID index, word search index, medicine and doctor
indexes). Searching uses a hash-table word index; the master array is never scanned.
The data file is plain text (passwords are salted PBKDF2 hashes; the file itself is not encrypted). The server uses plain HTTP on
localhost and is not ready for the internet or for real patient data.
