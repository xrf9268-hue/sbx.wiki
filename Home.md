| 版本           | 适用场景                    | 迭代次数 |
  |----------------|-----------------------------|----------|
  | 优化版（50行） | 首次使用，需要更多指引      | 40       |
  | 精简版（10行） | Claude 已熟悉项目，追求效率 | 30       |

重构优化版
```
/ralph-wiggum:ralph-loop "sbx-lite Code Quality Refactoring

  GOAL: Apply KISS, YAGNI, DRY, SOLID principles to improve code quality.

  PROJECT CONTEXT:
  - Bash project: install.sh + lib/*.sh (21 modules, ~4,100 lines)
  - Standards: .claude/CODING_STANDARDS.md
  - Mandatory: set -euo pipefail, quoted variables, initialized locals

  PROGRESS TRACKING:
  - Check/create .claude/refactor-progress.md to track completed work
  - Read it first to see what was done in previous iterations
  - Update it after completing each task

  PHASE 1: ANALYSIS (if not done)
  - Scan for DRY violations (duplicate code >3 lines)
  - Find KISS violations (functions >50 lines, nesting >3 levels)
  - Identify YAGNI issues (unused functions, dead code)
  - Note SOLID violations (multi-responsibility functions, magic numbers)
  - Write findings to .claude/refactor-progress.md

  PHASE 2: REFACTOR (main work)
  - Fix issues one module at a time, starting with highest impact
  - DRY: Extract common patterns to helpers, use existing require/die/err
  - KISS: Split large functions, flatten nested conditionals, early returns
  - YAGNI: Delete unused code, remove speculative features
  - SOLID: Extract constants, ensure single responsibility per function
  - After EACH file change, run: bash -n FILE && shellcheck FILE

  PHASE 3: VALIDATE (before completion)
  Run ALL quality gates:
    bash tests/test-runner.sh unit
    bash tests/unit/test_bootstrap_constants.sh
    shellcheck lib/*.sh install.sh
    bash -u install.sh --help

  CODING RULES (from project standards):
  - Use require/die/err helpers, not raw echo for errors
  - Use create_temp_file/create_temp_dir, not raw mktemp
  - Initialize ALL local variables: local var=''
  - Quote ALL variables: \"\$var\"
  - No magic numbers, extract to readonly constants

  COMPLETION:
  Output <promise>REFACTORING COMPLETE</promise> when:
  - All modules reviewed and refactored
  - Zero ShellCheck warnings
  - All tests pass
  - Progress file shows all phases done
  " --completion-promise "REFACTORING COMPLETE" --max-iterations 40
```

可选：更激进的精简版

  如果您追求极致效率：

  /ralph-wiggum:ralph-loop "Refactor sbx-lite (lib/*.sh) applying KISS, YAGNI, DRY, SOLID.

  Track progress in .claude/refactor-progress.md (read first, update after work).

  For each module:
  1. Identify violations (duplicate code, large functions, unused code, magic numbers)
  2. Refactor following .claude/CODING_STANDARDS.md
  3. Validate: bash -n FILE && shellcheck FILE && bash tests/test-runner.sh unit

  Output <promise>DONE</promise> when all modules pass quality gates.
  " --completion-promise "DONE" --max-iterations 30