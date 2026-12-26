# BisectBoundaryReceipt

[配布ZIPをダウンロード](./BisectBoundaryReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline migration planner for Python bisect/insort record-key boundaries and stable IDs.** Python 3.10+ standard library · MIT · no network, account, package installation or real application data.

日本語（配布ZIP内: `README.ja.md`） · Verification and sources（配布ZIP内: `VALIDATION.md`）

## Why

Changing bisect_left to bisect_right may return the opposite boundary of a duplicate-key run; changing the insertion variant changes the order of real records with equal comparison keys even if the sorted values still look identical. Restricting lo/hi changes which records are visible, and a fixed hi can become stale after an insertion. The key callback in bisect search applies to the stored elements, not the scalar search value x. In contrast insort applies the key to the inserted record during its search step, then inserts the original record. A seemingly convenient refactoring can change subsequent lookups.

This tool describes a bounded program of searches and inserts in explicitly supplied synthetic record-list fixtures, old policies and permitted choices, and observation targets. It finds the smallest permitted policy edits that preserve specified old/candidate observations, while requiring every selected step to satisfy the sorted-slice and bounds preconditions. Every evaluated layout is independently compared with real CPython bisect/insort where the preconditions hold. It reports identities, key projections, absolute boundaries, neighbors and order after each step.

## Quick start

From the extracted folder, using fresh output paths:

    python -B bisect_boundary.py plan examples/01-equal-key-insertion-order-and-followup.json --out receipt.json --export reviewed
    python -B bisect_boundary.py check examples/01-equal-key-insertion-order-and-followup.json receipt.json
    python -B reviewed/replay.py reviewed/recipe.json

Example 01: initial A/B have key 1, C key 2. Old insort_right of D with key 1 produces A,B,D,C; candidate insort_left produces D,A,B,C. The permitted right-side policy restores both insertion identity order and later left-boundary search witness in one edit. Example 07 exposes raw versus projected lookup value using abs_k. Example 15 checks the later consequence of an insertion into a restricted portion; Example 28 illustrates minimizing a soft equal-run observation after equal primary edit cost.

Export contains recipe.json, standalone replay.py, trace.json and observations.json. No code from the caller is executed and no original record list is modified in place outside the experiment. Review the selected policies before manually adapting your actual data structure.

## Input contract

A complete small example:

    {
      "version":1,
      "steps":[
        {
          "kind":"insert",
          "old":{"key":"k","side":"right","lo":0,"hi":null,"input":"record"},
          "choices":[
            {"key":"k","side":"left","lo":0,"hi":null,"input":"record"},
            {"key":"k","side":"right","lo":0,"hi":null,"input":"record"}
          ]
        }
      ],
      "fixtures":{
        "Main":{
          "initial":[{"id":"A","k":1,"alt":7},{"id":"B","k":1,"alt":8}],
          "inputs":[{"record":{"id":"C","k":1,"alt":9}}]
        }
      },
      "views":[{"id":"order","fixture":"Main","stage":1,"metric":"ids","target":"old"}]
    }

- steps: 1–48 immutable kinds search or insert, each old policy and 1–5 distinct explicitly allowed choices; choice zero is candidate. A policy contains key (k, alt, abs_k or bucket_k where latter is floor k//10), side left/right, lo, hi (null = dynamic current length), input. Bounds are nonnegative integer ≤128; runtime requires 0≤lo≤hi≤current len. Actual search window [lo,hi) is half-open, result index absolute in full list.
- fixtures: 1–6 named scenarios, each initial ordered list ≤80 records and one input per step. Each record has unique ASCII letter-led id (letters/digits/underscore/hyphen, ≤32 chars), k and alt signed integer -10,000..10,000 (no booleans/floats). Initial and all insert IDs distinct within scenario; equal keys allowed. Insert input is {record: {...}} and input mode record; original record is inserted untouched via native insort_{left,right} using the selected key callback. Search input is {raw: integer, probe: {k, alt}} and input mode raw or projected. Raw passes raw scalar (no callback applied to x), projected passes selected key(probe) scalar. No arbitrary callbacks or heterogeneous comparison types.
- Before each operation, the bounded key slice must be sorted nondecreasing and bounds must hold. A bad bound yields invalid_bounds; unordered slice yields unsorted_slice. No native bisect/insort is called on those invalid kinds; list remains unchanged and later stages are skipped. Old program must be valid in every fixture, otherwise input error. Candidate may be invalid and is reported but can never be selected unless repaired to a fully valid program. This guard avoids claiming a predictable output for an operation outside the contract.
- A locally sorted slice may coexist with an unsorted full list, and insertion constrained to a slice may make the full list unsorted. This is a valid local operation; global_sorted is observed after each completed operation under that step's key. If the user needs whole-list ordering, declare it explicitly. Future steps still must pass their own sorted-slice/bounds guard. No silent sorting, clipping, mutation repair, or recommendation of unsupported whole-list insertion.
- Views: 1–60 unique IDs with fixture, stage, metric, target. Stage 0 initial (only state/ids/status); stages 1..N after each step. status initial/ok/invalid_bounds/unsorted_slice/skipped; state full ordered record list; ids ordered identities; index returned/inserted absolute index; left/right pre-operation equality-run bounds; equal_ids ordered matching IDs before the operation within the selected slice; before/after pre-operation neighbors inside the slice at chosen index (null at boundary); global_sorted and keys full projected order **after** completed operation, before failed guard; scope pre-operation bounds [lo,hi], key_value actual scalar search value; valid overall program status at final stage only. In invalid/skipped stages unavailable boundaries/neighbors/outputs are null, rather than falsely ordinary missing-match results. A valid missing equality match has [].
- Targets old restore original value, candidate protect choices-0 value, soft may change but count toward second cost. Unlisted observations are not protected; at least one hard view required. 6 MB input/receipt, duplicate JSON keys, unexpected fields, invalid IDs/types/ranges rejected. Max 15,000 layout evaluations default; candidate counts as one.

## Proof and results

Search visits all permitted layouts by increasing number of changed policy slots. At first feasible depth evaluate the full depth, then minimize declared observation changes relative to candidate, then lexicographic candidate choice-index vector in step order. **Every selected layout must be valid across all fixtures**, even if a later invalid step is not in a declared view. Cap in the successful depth returns hold_cap without selected result, even if a satisfying configuration was already encountered.

Every evaluated layout is independently checked against a real CPython trace with actual record-key bisect_left/right and insort_left/right on valid windows. The model computes the bounds by linear counts and simulates exact record identity/order; invalid windows are detected first and no call is made. Native precondition/result discrepancy aborts rather than claiming certification. Receipt includes canonical contract SHA-256, runtime, operation kinds and old/current/selected policies, complete per-stage traces, hard expected targets, native profile/stage count (including guard checks), nominal layouts/evaluated, edits, indices and score.

Exit 0 match/repair; exit 3 hold_infeasible or hold_cap with no selected policies/export; exit 2 malformed/unsupported input, invalid old baseline, native disagreement, I/O or check mismatch. check reruns the whole bounded proof. New output paths only; I/O error may leave a new directory partially written, verify successful completion and canonical receipt.

## Reproduction and boundaries

    python -B tests/oracle.py
    python -B tests/matrix.py
    python -B tests/release.py

Verified CPython 3.12.16 built-in _bisect. Independent adapter computes key array before calling actual scalar bisect on a sliced list and then inserts the real record separately; independent linear first-match checks verify bounds, and Cartesian enumerates all layouts. Matrix includes valid and rejected windows, same-key ordering, empty and partial windows, key projection, dynamic length, insertion effects and direct callback experiment proving the search value isn't passed to key but an insort record is. Standalone exported replay directly re-executes actual record-key methods.

This is a bounded synthetic list-program migration planner, not a general sorted container library, arbitrary comparator, concurrency safety verifier, stable-sort proof, application runtime optimizer, production data store or direct code rewrite. No floating NaN/heterogeneous comparisons, custom objects/callback side effects, arbitrary key functions, deletions, key mutation, descending order, concurrent list mutation, amortized costs, real system data or behavior outside declared sorted windows. Guard rejects rather than extrapolating undefined results. Review your actual sorted invariant separately. No market adoption claim.
