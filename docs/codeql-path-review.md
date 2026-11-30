# CLI path boundary and CodeQL review

Reviewed November 30, 2026 against PCW revision
`a5f3111582b9e3a5b3a28771f9bc32df909c2f26` and GitHub CodeQL analysis
`2012423932` (CodeQL 2.27.3, Python category). This review covers the eight
runtime `py/path-injection` findings numbered 5–12. Earlier compatibility-test
findings are separate.

## Root selection is part of the local CLI contract

All 21 reported runtime code flows begin at
[`sys.argv` in `cli.main`](https://github.com/ajavanma/PointCloud-Workflows/blob/a5f3111582b9e3a5b3a28771f9bc32df909c2f26/src/pointcloud_workflows/cli.py#L330).
They pass a command-line file or directory argument through argparse and the
command dispatcher to a top-level path. None of these traces begins with a
network request or with a member path read from an artifact.

PCW is a local CLI, running as the invoking user. Choosing a configuration,
dataset, prepared manifest, model or output directory is an intended operation;
the current working directory is not an authorization root. Both absolute paths
and relative paths outside that directory are useful, supported inputs.
`--protocol-version 1` changes response encoding and error handling, not the
caller's filesystem authority. Restricting these paths to the working directory
would break the contract without establishing a meaningful authorization rule.

For this contract, the eight findings are false positives: the reported paths
are deliberately selected roots, not escapes from a constrained root. This
conclusion is specific to these flows and does not certify every filesystem
operation or an arbitrary application embedding PCW.

## Individual findings

| Alert | Reported sink | Caller-controlled operation | Separate boundary retained |
| --- | --- | --- | --- |
| [5](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/5) | `artifacts.py:28`, `new_output_directory` | `--output` for synthetic data, preprocessing, evaluation or prediction | Existing directories, files and symlinks are rejected; failure cleanup checks that it still owns the reserved directory. |
| [6](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/6) | `config.py:123`, `load_config` | `config validate --config` selects a YAML file | Strict safe YAML/schema validation; config validation does not create configured directories. Config path fields are also operator configuration, not remote filenames. |
| [7](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/7) | `datasets.py:156`, `load_manifest` | `data inspect` or `preprocess --manifest` selects a dataset manifest | `_scene_path` rejects absolute members and resolved traversal/symlink escapes from the manifest directory. |
| [8](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/8) | `ml.py:51`, `_check_output` | `--output` selects an ML destination | This check only detects existing destinations; the actual output writer separately reserves a new directory and rejects overwrite. |
| [9](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/9) | `prepared.py:80`, `load_prepared_manifest` | `--prepared` selects a prepared manifest | Scene members use `_scene_path`; loading rechecks containment after a symlink change and validates checksums. |
| [10](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/10) | `ml.py:440`, `_bundle_document` | Inference `--model` selects a model directory | `bundle.json` and the fixed `weights.safetensors` member must resolve inside that directory; the weight checksum and bundle schema are validated. |
| [11](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/11) | `runs.py:119`, `_root` | `run inspect --output` or `train --resume --output` selects an existing run | The root must be a directory rather than a symlink; member reads use `_contained` and regular-file checks. |
| [12](https://github.com/ajavanma/PointCloud-Workflows/security/code-scanning/12) | `runs.py:299`, `TrainingRun.__init__` | Training `--output` selects a new run or an explicitly resumed run | Exclusive creation, no-follow lock files, identity checks and member containment protect the selected run. |

## HTTP integration is a separate boundary

The inspected [pcw-go service](https://github.com/ajavanma/pcw-go/tree/443abd5ef4c16ee0ee2eeb8a84704f91b4ec589d/examples/service)
accepts only `dataset_id`, `seed` and `voxel_size`. Its decoder rejects unknown
fields, dataset IDs must match a bounded identifier syntax, and the ID resolves
through an operator-provided registry. The server reserves its own workflow
directory beneath a private output root, then passes those paths to the worker.
Clients cannot send a manifest, model or output path. See the
[protocol integration contract](protocol.md#client-compatibility).

An embedding application that instead forwards arbitrary remote paths must
authorize them at that application boundary. A subprocess, JSON response,
normalization with `Path.resolve()`, or a checksum does not supply that policy.
The registered dataset service assumes that operators keep source data immutable
and private output directories protected; this is not a proof against concurrent
modification by an attacker with the same filesystem authority.

## Verification and disposition

The review inspected the SARIF source-to-sink paths, the eight sinks and their
callers, nested-member checks, the service request decoder and its registry/output
construction. Existing tests exercise absolute root selection, operation from an
unrelated working directory, manifest traversal, symlink escapes, changed
symlinks, no-overwrite behavior, run member containment and fixed model weight
paths. No runtime sanitization or broad CodeQL exclusion is introduced.

Fifteen existing boundary tests passed locally on Python 3.12 with the CPU ML
dependencies. This was a targeted contract check, not GPU validation or a
general security certification.

Any dismissal should identify the individual flow and this authority boundary,
using **false positive**, rather than treating an unexplained high-severity alert
as accepted risk. Reassess these findings if a future interface accepts remote
paths, adds privilege separation, constrains roots, or changes member-path
validation. A future finding with an artifact-member source needs its own review.
