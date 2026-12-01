# AWK — Linux Text Processing Notes

**Date:** 29 November 2026  
**Environment:** WSL2 Ubuntu 26.04.1 LTS  
**Learning source:** TryHackMe — Linux Modules (AWK task)  
**Purpose:** Learn how AWK reads structured text, separates fields, applies patterns, and formats output.

> This document records the concepts studied and the file-location troubleshooting performed. The TryHackMe task has not been marked as solved here. The final task-specific expressions are intentionally left for independent practice.

---

## 1. What is AWK?

`awk` is a text-processing language and command-line utility. It is especially useful for processing structured, line-oriented text such as logs, records, and command output.

AWK reads input one record at a time. By default:

- A record is a line.
- Fields are separated by whitespace (spaces and tabs).
- Fields are referenced using `$1`, `$2`, `$3`, and so on.
- `$0` represents the entire current record.
- `NF` is the number of fields in the current record.
- `$NF` refers to the final field in the current record.

The general command structure is:

```bash
awk 'PROGRAM' filename
```

- `awk` invokes the AWK interpreter.
- `'PROGRAM'` contains the AWK pattern/action instructions.
- `filename` is the input file AWK should process.

The file is input data; it is not an executable program that needs to be launched.

---

## 2. Understanding fields

The TryHackMe exercise supplied a text file with records in this general format:

```text
ippsec youtube hackthebox 34024
john youtube ctf 50024
thecybermentor tcmsec courses 25923
liveoverflow youtube ctf 45345
nahamsec hackerone bughunting 12365
stok hackerone bughunting 1234
```

For the first record, AWK's default field splitting gives:

| AWK reference | Value |
|---|---|
| `$0` | `ippsec youtube hackthebox 34024` |
| `$1` | `ippsec` |
| `$2` | `youtube` |
| `$3` | `hackthebox` |
| `$4` | `34024` |
| `NF` | `4` |
| `$NF` | `34024` |

The same field positions are applied to each input record.

### First experiments to run

Once the input file is in the current directory, use these commands to inspect the fields:

```bash
awk '{print $1}' awk.txt
awk '{print $2}' awk.txt
awk '{print $NF}' awk.txt
```

These are practice commands, not recorded outputs from a completed run in my terminal.

### Printing multiple fields

A command such as:

```bash
awk '{print $1 $3}' awk.txt
```

prints the first and third fields. With no explicit output separator between the expressions, the values are joined together.

This is different from:

```bash
awk '{print $1, $3}' awk.txt
```

In the second example, the comma in the `print` statement separates output expressions. AWK inserts the current output field separator (`OFS`) between them. Its default value is a single space.

---

## 3. Patterns and actions

A common AWK structure is:

```bash
awk 'PATTERN { ACTION }' filename
```

- A **pattern** determines which input records are selected.
- An **action** tells AWK what to do with selected records.
- The action is enclosed in braces `{ }`.

For example, this form searches for records containing a matching text pattern:

```bash
awk '/pattern/' file.txt
```

When a pattern is supplied without an explicit action, AWK's default action is to print the matching record.

An action can contain statements such as `print`, assignments, conditions, and other AWK operations. The braces delimit the action block; they do not mean that every statement is a function.

---

## 4. AWK execution stages: `BEGIN`, main rule, and `END`

An AWK program can have three stages:

```awk
BEGIN {
    # Runs before input records are processed
}

{
    # Runs for each input record
}

END {
    # Runs after all input records have been processed
}
```

### `BEGIN`

Runs once before AWK reads the input records. It is useful for initializing variables and setting formatting options.

### Main rule

The main rule runs once for each input record. This is where field processing and record-by-record output commonly happen.

### `END`

Runs once after all input records have been processed. It is useful for summaries, totals, and final output.

---

## 5. Field separator (`FS`) and output field separator (`OFS`)

Two important AWK variables are:

| Variable | Meaning | Default |
|---|---|---|
| `FS` | Input field separator | Whitespace |
| `OFS` | Output field separator | Single space |

`FS` controls how AWK splits each input record into fields.

`OFS` controls the separator inserted by `print` between multiple output expressions.

The `-F` option sets the input field separator from the command line. The `-v` option assigns an AWK variable before the program starts.

General forms:

```bash
awk -F 'DELIMITER' '{ ... }' filename
```

```bash
awk -v OFS='DELIMITER' '{ ... }' filename
```

A `BEGIN` rule can also assign `OFS` before any records are processed. These are alternative ways to configure the output separator; choose the form that best fits the exercise.

---

## 6. Important AWK variables and options

### Built-in variables

| Variable | Meaning |
|---|---|
| `$0` | Entire current input record |
| `$1`, `$2`, ... | Individual fields |
| `$NF` | Last field in the current record |
| `NF` | Number of fields in the current record |
| `FS` | Input field separator |
| `OFS` | Output field separator |
| `NR` | Current record number across the input |
| `FNR` | Record number within the current input file |

### Options covered in the learning material

| Option | Purpose |
|---|---|
| `-F` | Set the input field separator (`FS`). |
| `-v` | Assign an AWK variable before program execution. |
| `-D` | Debug an AWK program (availability and behavior depend on the AWK implementation). |
| `-o` | The TryHackMe notes list this as an output-file option; verify against the installed AWK implementation before relying on it. |

**Important implementation note:** AWK implementations differ. The commonly used GNU AWK (`gawk`) has its own options and debugging facilities. Do not assume every option shown in a learning platform applies identically to every `awk` implementation. Check the local manual:

```bash
man awk
awk --version
```

If `awk --version` is not supported by the installed implementation, identify the implementation using the package information or its manual.

---

## 7. File management: where AWK finds its input

One of the main difficulties in this exercise was not AWK syntax. It was locating `awk.txt`.

### Linux home directory

My Ubuntu prompt showed:

```text
d3lo5@d3lo5:~$
```

The `~` symbol represents the current Linux user's home directory. In this environment, that directory is:

```text
/home/d3lo5
```

My Linux cybersecurity directory is:

```text
/home/d3lo5/cybersecurity
```

It contains these directories:

```text
labs
linux
networking
notes
python
web-security
```

### Windows user directory

I listed the Windows user directories mounted in WSL:

```bash
ls /mnt/c/Users/
```

Observed entries included:

```text
LENOVO
Public
Default
```

`LENOVO` is the Windows profile directory shown by this command. `d3lo5` is my Ubuntu username. They are different usernames in different environments.

My Windows Downloads directory was accessible at:

```text
/mnt/c/Users/LENOVO/Downloads
```

I listed its contents with `ls -l`. The displayed listing did not contain `awk.txt`.

### Why `cd LENOVO` failed

I tried:

```bash
cd LENOVO
```

This failed because I was in my Linux home directory, not inside `/mnt/c/Users/`.

A relative path is interpreted from the current working directory. To access the Windows profile, I needed to use its mounted path:

```bash
cd /mnt/c/Users/LENOVO
```

### Why `find awk.txt` did not locate the file

I ran:

```bash
find awk.txt
```

This searches for a path named `awk.txt` relative to the current directory. It does not search every directory on the computer.

I also ran:

```bash
file awk.txt
cat awk.txt
less awk.txt
```

Those commands failed because `awk.txt` was not present in the current working directory.

### A better search

To search the Linux home directory and the Windows profile recursively for the filename, use:

```bash
find /home/d3lo5 /mnt/c/Users/LENOVO -type f -iname "awk.txt" 2>/dev/null
```

- `find` searches directory trees.
- `/home/d3lo5` and `/mnt/c/Users/LENOVO` are the search starting points.
- `-type f` limits matches to regular files.
- `-iname` matches the filename without case sensitivity.
- `2>/dev/null` discards error messages (standard error), such as permission-denied messages.

**Status:** The terminal history provided for this write-up does not show a successful result from this search. The exact location of the downloaded `awk.txt` therefore remains unconfirmed.

### Verify a file before processing it

Once the search returns a path, inspect it first:

```bash
ls -l "/full/path/to/awk.txt"
file "/full/path/to/awk.txt"
cat "/full/path/to/awk.txt"
```

Then either change into its directory:

```bash
cd "/directory/containing/the/file"
```

or pass the full path to AWK:

```bash
awk 'PROGRAM' "/full/path/to/awk.txt"
```

The placeholder `PROGRAM` must be replaced with the AWK expression being tested.

---

## 8. Troubleshooting lessons

1. **Check the current directory.** Run `pwd` before assuming where a relative filename will be found.
2. **List the directory.** Run `ls -la` to see its contents, including hidden files.
3. **Understand absolute and relative paths.** `/mnt/c/...` is an absolute path; `awk.txt` is a relative path.
4. **Remember that WSL has its own Linux home directory.** `~` means `/home/d3lo5`, not the Windows `LENOVO` profile.
5. **Use the exact case and spelling.** Linux paths are case-sensitive. `cybersecurity` and `cibersecurity` are different names.
6. **Use `find` with an appropriate starting directory.** Searching the current directory is not the same as searching the whole computer.
7. **Do not confuse the input file with the program.** AWK is the command; `awk.txt` is the data file.

---

## 9. TryHackMe exercise — practice objectives

The supplied file contains four whitespace-separated fields per record:

1. A username or handle.
2. A platform.
3. A topic or category.
4. A numeric value.

The exercise asks for two different output formats:

- One output uses the first and fourth fields, separated by a colon.
- Another output prints the first field from each record, separated by comma-space, with a trailing comma.

The second part specifically asks for a solution using variables initialized in a `BEGIN` pattern.

**Learning objective:** Practice field selection, output separators, and `BEGIN` initialization. The task-specific final AWK expressions are intentionally not included here so I can solve and verify them independently.

---

## 10. References

- [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/)
- [GNU Awk — Invoking awk](https://www.gnu.org/software/gawk/manual/html_node/Invoking-Gawk.html)
- [GNU Awk — Built-in Variables](https://www.gnu.org/software/gawk/manual/html_node/Built_002din-Variables.html)
- [GNU Awk — BEGIN and END](https://www.gnu.org/software/gawk/manual/html_node/BEGIN_002fEND.html)
- [TryHackMe — Linux Modules](https://tryhackme.com/room/linuxmodules)

---

**Author's note:** This is a practical learning record. It distinguishes concepts studied, commands attempted, and steps that still need to be completed. The TryHackMe exercise remains in progress until the file is located and the output is tested.

11/30/2026

## Exercise 1: print `name:number` from the task file

**Goal:** from a 4-column, space-separated file, print the first and
fourth fields joined by a colon.

**What worked:** `{print $1,$4}`, plus a `BEGIN` block that sets `OFS`
(output field separator). awk splits each line on whitespace, so
`$1` is the first word and `$4` is the fourth. The comma in `print`
inserts `OFS` between the two. Without `OFS` the default is a space.
Without the `BEGIN` block, `{print $1,$4}` prints the two fields
separated by a space (`ippsec 34024`). The separator is the only thing
`OFS` changes.

**Why I got stuck (and what fixed it):**
- I used the wrong filename. `awk.md` is my notes file for this repo,
  not the task data. The TryHackMe download was
  `awk_1611727975315.txt`.
- I also mistyped the name (`awk.mda`, `awh.md`). Linux does not guess.
- `ls -la` showed the real names and sizes: 189 bytes for the task
  file vs 11 KB for the notes. A 6-line file cannot be 11 KB.
- Reading the filename from `ls` (or using Tab completion) removes
  this whole class of error.

**Lessons:**
1. `pwd` and `ls -la` before debugging anything. "No such file or
   directory" usually means wrong folder or wrong name.
2. WSL2 mounts Windows drives under `/mnt/c/`.
3. Build awk commands in steps: `{print $1}` first, add the next
   column, then add `BEGIN`.

*Exercise 2 is in progress. I'm not posting full answers to the room's
questions.*
