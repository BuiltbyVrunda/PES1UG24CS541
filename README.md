# PES-VCS: A Version Control System from Scratch

**Name:** Vrunda.C  
**SRN:** PES1UG24CS541  
**Course:** Operating Systems / Systems Programming  
**Platform:** Ubuntu 22.04 (ARM64)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Phase 1 — Object Storage](#phase-1--object-storage)
3. [Phase 2 — Tree Objects](#phase-2--tree-objects)
4. [Phase 3 — The Index (Staging Area)](#phase-3--the-index-staging-area)
5. [Phase 4 — Commits and History](#phase-4--commits-and-history)
6. [Final Integration Test](#final-integration-test)
7. [Analysis Questions — Phase 5 & 6](#analysis-questions--phase-5--6)

---

## Project Overview

PES-VCS is a local version control system built from scratch in C, modelled directly on Git's internal design. It implements content-addressable object storage, a staging area (index), tree snapshots, and a linked commit history — all persisted to disk under a `.pes/` directory.

The five commands implemented are:

```
pes init              Create .pes/ repository structure
pes add <file>...     Stage files (hash + update index)
pes status            Show modified/staged/untracked files
pes commit -m <msg>   Create commit from staged files
pes log               Walk and display commit history
```

---

## Phase 1 — Object Storage

**Concepts:** Content-addressable storage, directory sharding, atomic writes, SHA-256 hashing for integrity.

**Implementation summary:**

- `object_write` — Prepends a type header (`"blob <size>\0"`, `"tree <size>\0"`, `"commit <size>\0"`) to the data, computes the SHA-256 hash of the combined bytes, checks for deduplication, creates the shard directory (`.pes/objects/XX/`), writes to a temp file, calls `fsync()`, then `rename()` atomically, and finally `fsync()`s the directory to persist the rename.
- `object_read` — Reads the file, recomputes the SHA-256 and compares it to the filename hash for integrity verification, parses the type from the header, then returns a malloc'd copy of the data portion (after the `\0`).

The atomic write pattern (write to temp → fsync → rename) ensures that a crash mid-write never leaves a partial object in the store — the rename is atomic on POSIX systems.

---

### Screenshot 1A — `./test_objects` passing all Phase 1 tests

All three Phase 1 unit tests pass: blob storage correctly hashes and stores a blob, deduplication confirms the same content produces the same hash and is stored only once, and integrity checking detects a corrupted object by recomputing the hash.

![Screenshot 1A](images/1.png)

---

### Screenshot 1B — `find .pes/objects -type f` showing sharded directory structure

Three objects are stored under `.pes/objects/` sharded by the first two hex characters of their SHA-256 hash into subdirectories `25/`, `d5/`, and `2a/` — preventing any single directory from accumulating too many entries.

![Screenshot 1B](images/2.png)

---

## Phase 2 — Tree Objects

**Concepts:** Directory representation, recursive structures, file modes and permissions, binary serialization.

**Implementation summary:**

`tree_from_index` builds a complete tree hierarchy from the staged index entries:

1. Loads the index and sorts all entries by path.
2. Iterates through entries; if a path has no `/`, it is a direct file and becomes a blob entry in the current tree.
3. If a path contains a `/`, all entries sharing the same leading directory component are grouped and recursed into a subtree via `write_tree_level()`.
4. Each level calls `tree_serialize()` to produce the binary representation, then `object_write(OBJ_TREE, ...)` to store it, returning the root tree hash.

The binary tree format per entry is: `"<octal-mode> <name>\0<32-byte-raw-hash>"`.

---

### Screenshot 2A — `./test_tree` passing all Phase 2 tests

Both Phase 2 unit tests pass: the serialize/parse roundtrip correctly preserves all entry modes, names, and hashes (including sorting entries alphabetically), and the determinism test confirms that two trees with the same entries in different input orders produce byte-identical serializations.

![Screenshot 2A](images/3.png)

---

### Screenshot 2B — Identifying the tree object and its raw binary format (xxd)

A helper loop identifies the object types stored after a commit: one blob, one commit, and one tree object. The tree object path is identified by reading its first 5 bytes.

![Screenshot 2B — Object type identification](images/4.png)

The `xxd` output of the raw tree object shows the on-disk binary format: the ASCII header `tree 98\0` followed by entries in the form `100644 file1.txt\0<32 raw hash bytes>`, demonstrating how filenames and binary hashes are packed together with no separators.

![Screenshot 2B — xxd of tree object](images/5.png)

---

## Phase 3 — The Index (Staging Area)

**Concepts:** Text file format design, atomic writes, fast change detection using mtime and size metadata.

**Implementation summary:**

- `index_load` — Opens `.pes/index` with `fopen("r")` and reads entries line by line using `fscanf` with the format `"%o %64s %llu %u %511s"` (mode, hex-hash, mtime, size, path). If the file does not exist, initialises an empty index (not an error — first use).
- `index_save` — Sorts a copy of the entries array by path using `qsort`, writes them to a temp file with `fopen("w")` + `fprintf`, calls `fflush` → `fsync` → `fclose`, then `rename()` atomically over the real index file.
- `index_add` — Reads the target file into memory, calls `object_write(OBJ_BLOB, ...)` to store it, retrieves metadata via `lstat()`, then updates the existing index entry (found via `index_find`) or appends a new one, and saves with `index_save`.

The text format (one entry per line: `<mode-octal> <64-hex-hash> <mtime> <size> <path>`) is intentionally human-readable. The mtime and size fields enable fast dirty-file detection without re-hashing.

---

### Screenshot 3A — `pes init` → `pes add file1.txt file2.txt` → `pes status`

The repository is initialised, both files are staged successfully, the status output confirms them under "Staged changes" with nothing unstaged, and all other working-directory files appear as untracked (they are present but not yet added to the index).

![Screenshot 3A](images/6.png)

---

### Screenshot 3B — `cat .pes/index` showing the text-format index

The index file contains two lines, one per staged file, each with the file mode (`100644`), the 64-character SHA-256 hex hash of the file's contents, the modification timestamp in Unix seconds, the file size in bytes, and the relative path.

![Screenshot 3B](images/7.png)

---

## Phase 4 — Commits and History

**Concepts:** Linked structures on disk, reference files, atomic pointer updates, parent chains.

**Implementation summary:**

`commit_create` performs the following steps:

1. Calls `tree_from_index()` to build and store the complete directory snapshot, obtaining the root tree hash.
2. Attempts `head_read()` to obtain the parent commit hash — if HEAD points to a branch with no commits yet, there is no parent (`has_parent = 0`).
3. Populates a `Commit` struct with the tree hash, optional parent hash, author string from `pes_author()`, and the current Unix timestamp from `time(NULL)`.
4. Calls `commit_serialize()` to produce the text-format commit object, then `object_write(OBJ_COMMIT, ...)` to store it.
5. Calls `head_update()` to atomically write the new commit hash to the current branch ref file (via temp + rename), advancing the branch pointer.

The commit text format is:
```
tree <64-hex>
parent <64-hex>          ← omitted for the first commit
author <name> <timestamp>
committer <name> <timestamp>

<message>
```

---

### Screenshot 4A — `pes log` showing three commits

Three successive commits are displayed in reverse chronological order, each showing the full 64-character SHA-256 commit hash, the author string (`PES User <PES1UG24CS541>`), a Unix timestamp, and the commit message — demonstrating the linked parent chain walking correctly from the latest commit back to the root.

![Screenshot 4A](images/8.png)

---

### Screenshot 4B — `find .pes -type f | sort` showing object store growth

After three commits, the object store contains 12 files: HEAD, the index, the refs/heads/main pointer, and 9 content objects (3 commits + 3 trees + 3 blobs for the staged files across the three commits), all sharded into two-character subdirectories under `.pes/objects/`.

![Screenshot 4B](images/9.png)

---

### Screenshot 4C — `cat .pes/HEAD` and `cat .pes/refs/heads/main`

`HEAD` contains `ref: refs/heads/main` (a symbolic reference, not a raw hash), and `.pes/refs/heads/main` contains the SHA-256 hash of the most recent commit — confirming the two-level indirection that allows HEAD to follow the branch pointer automatically on each new commit.

![Screenshot 4C](images/10.png)

---

## Final Integration Test

### Screenshot — `make test-integration` (Part 1)

The full `test_sequence.sh` integration test begins: the repository initialises correctly (all three PASS checks for `.pes/objects`, `.pes/refs/heads`, `.pes/HEAD`), both files are staged and confirmed via status, and the first commit is created and verified in the log.

![Integration Test Part 1](images/11.png)

---

### Screenshot — `make test-integration` (Part 2)

All three commits complete successfully, the full history is displayed in correct reverse order, the reference chain shows `HEAD → refs/heads/main → latest commit hash`, and the object store confirms 10 objects were created — all integration tests completed successfully.

![Integration Test Part 2](images/12.png)

---

## Analysis Questions — Phase 5 & 6

### Q5.1 — How would you implement `pes checkout <branch>`?

**What files need to change in `.pes/`:**

1. **`.pes/HEAD`** — Updated to contain `ref: refs/heads/<branch>`, pointing to the new branch.
2. **Working directory files** — Added, removed, or overwritten to match the target branch's tree snapshot.

**Step-by-step algorithm:**

1. Read the target branch ref: open `.pes/refs/heads/<branch>` and read the commit hash.
2. Read the commit object to extract the root tree hash.
3. Recursively walk the target tree: for each blob entry, read the blob object and write its contents to the corresponding working directory path. Create intermediate directories as needed. Remove any tracked files that exist in the current tree but not in the target tree.
4. Write `ref: refs/heads/<branch>\n` to `.pes/HEAD`.

**What makes this operation complex:**

- **Three-way reconciliation:** The operation must compare three states — the current HEAD tree (what was last committed), the index (what is staged), and the target branch tree (where we are going). Files must be updated, created, or deleted appropriately in each.
- **Dirty file protection:** If a file differs between the current HEAD and the target branch, and that file has also been locally modified (detected by comparing index mtime/size against the working directory), the checkout must be refused to avoid silently overwriting the user's work.
- **Untracked file conflicts:** If the target branch introduces a file that does not exist in the current tree but already exists as an untracked file in the working directory, the checkout must refuse rather than silently overwrite it.
- **Atomicity:** Partially updating the working directory and then crashing leaves the repository in an inconsistent state. A robust implementation would stage all changes before applying any of them.

---

### Q5.2 — How would you detect a "dirty working directory" conflict during checkout?

The detection uses only the index and the object store — no re-hashing of working directory files is required for a fast check.

**Algorithm:**

1. **Identify files that differ between the current branch and the target branch:**
   - Read the root tree of the current HEAD commit (via `head_read` → commit object → tree hash).
   - Read the root tree of the target branch's latest commit.
   - Walk both trees recursively; collect all paths where the blob hash differs, or where a path exists in one tree but not the other. Call this set `D` (differing paths).

2. **Check if any differing path is dirty in the working directory:**
   - For each path in `D`, look it up in the current index using `index_find`.
   - If an index entry exists for the path, call `stat()` on the working directory file.
   - Compare `st.st_mtime` and `st.st_size` with the stored `mtime_sec` and `size` in the index entry.
   - If either differs, the file has been locally modified since it was last staged — this is a conflict. Refuse checkout and report the conflicting path.
   - If the file does not exist on disk but the index entry does, the file has been deleted without staging — also a conflict.

3. **Check for untracked conflicts:**
   - For each path that exists in the target tree but not in the current tree, check whether the file already exists on disk via `access()`. If it does and it is not in the index, it is an untracked file that would be overwritten — refuse checkout.

This approach is O(number of differing files) and requires no expensive re-hashing, relying instead on the metadata already stored in the index.

---

### Q5.3 — What is "detached HEAD" and how do you recover commits made in that state?

**What detached HEAD means:**

Normally, `.pes/HEAD` contains a symbolic reference: `ref: refs/heads/main`. This means HEAD points to a *branch*, and the branch pointer advances on every commit. In detached HEAD state, `.pes/HEAD` contains a raw commit hash directly (e.g., `a1b2c3d4...`). There is no branch being tracked.

**What happens if you make commits in detached HEAD state:**

Each new commit is created normally — the tree is built, the parent is set, and the commit object is stored. However, `head_update` writes the new hash directly back into `.pes/HEAD` (since it reads HEAD and finds no `ref:` prefix, it treats HEAD itself as the target). So the commits are stored in the object store and HEAD advances correctly *for that session*.

The danger arises when you checkout a branch: HEAD is overwritten to `ref: refs/heads/<branch>`. The commits made in detached HEAD state are now **unreachable** — no branch or tag points to them. They will be deleted by the next garbage collection run.

**How to recover:**

1. **Before switching away**, note the current commit hash shown in HEAD: `cat .pes/HEAD`. This gives the hash of the latest detached commit.
2. Create a new branch pointing to that commit: create the file `.pes/refs/heads/<new-branch>` containing that hash.
3. Update `.pes/HEAD` to `ref: refs/heads/<new-branch>`.

In Git, `git reflog` provides a log of every position HEAD has pointed to, making recovery possible even after switching away. PES-VCS does not implement a reflog, so recovery after switching branches requires knowing the commit hash in advance (e.g., from terminal history or a note taken before switching).

---

### Q6.1 — Algorithm for garbage collection (finding and deleting unreachable objects)

**Algorithm: Mark-and-Sweep**

**Mark phase — find all reachable objects:**

1. Initialise an empty hash set `reachable` (e.g., a hash table keyed by 64-character hex strings).
2. Enumerate all branch refs by reading every file under `.pes/refs/heads/`. Also read `.pes/HEAD` (handling both symbolic refs and detached hashes). This gives a set of starting commit hashes.
3. For each starting commit hash, perform a depth-first traversal:
   - Read the commit object → add its hash to `reachable`.
   - Add the commit's tree hash to a work queue.
   - If the commit has a parent, add the parent hash to the work queue and continue.
4. For each tree hash in the work queue:
   - Read the tree object → add its hash to `reachable`.
   - For each entry: if it is a blob (`100644`/`100755`), add the blob hash to `reachable`. If it is a subtree (`040000`), add to the work queue and recurse.

**Sweep phase — delete unreachable objects:**

5. Walk all files under `.pes/objects/XX/YYYY...` using `opendir`/`readdir`.
6. For each file, reconstruct its hash from `XX` + `YYYY...`.
7. If the hash is not in `reachable`, delete the file with `unlink()`. Optionally remove empty shard directories with `rmdir()`.

**Data structure:** A hash set (`unordered_set<string>` in C++, or an open-addressing hash table in C) provides O(1) average-case insert and lookup. A sorted array with binary search also works and uses less memory.

**Estimate for 100,000 commits and 50 branches:**

Assume an average of 20 unique blob objects and 5 tree objects per commit (many are shared between commits via deduplication). The mark phase visits:
- 100,000 commit objects
- Up to 100,000 × 5 = 500,000 tree objects (with heavy sharing, likely 50,000–100,000 unique trees)
- Up to 100,000 × 20 = 2,000,000 blob references (with deduplication, likely 200,000–500,000 unique blobs)

**Total objects visited (mark phase): approximately 300,000–700,000 unique objects.** The sweep phase visits every file in `.pes/objects/`, which is the same set. The dominant cost is disk I/O, not computation.

---

### Q6.2 — Race condition between garbage collection and a concurrent commit

**The race condition:**

Consider two concurrent operations — a GC run and a `pes commit`:

| Time | GC process | Commit process |
|------|-----------|----------------|
| T1 | Begins mark phase; reads all branch refs | — |
| T2 | Marks all reachable objects; mark phase complete | — |
| T3 | — | Writes new blob object to `.pes/objects/` |
| T4 | — | Writes new tree object referencing the new blob |
| T5 | Begins sweep phase; sees new blob — **not in reachable set** | — |
| T6 | **Deletes the new blob** | — |
| T7 | — | Writes commit object referencing the tree |
| T8 | — | Updates HEAD to new commit hash |

**Result:** The repository now has a commit whose tree references a blob that no longer exists on disk. Any future `pes log` or checkout that tries to read that blob will fail with a "file not found" error — the repository is silently corrupted.

**How Git avoids this:**

1. **Grace period (`gc.pruneExpire`, default 2 weeks):** Git's GC never deletes any object whose filesystem modification time is newer than the grace period, even if it appears unreachable. Any in-progress operation will complete within seconds — far less than 2 weeks — so all newly written objects are protected by default.

2. **Lock files:** Git uses `.lock` files on ref files during commit, preventing GC from reading an inconsistent ref state mid-update.

3. **Loose object retention:** Objects written during `git add` (before the commit is finalised) are "loose" objects with a recent mtime. The grace period ensures GC will not touch them.

4. **Two-phase deletion:** Real GC tools (like `git gc --prune=now`) are careful about ordering — they prune only objects that were already unreachable *before* the GC run started, using a timestamp recorded at the beginning of the run as the cutoff.

The fundamental principle is: **never delete an object that is newer than the oldest possible in-progress write operation**, which the grace period enforces conservatively.

---

*Report generated for PES-VCS Lab — PES1UG24CS541*
