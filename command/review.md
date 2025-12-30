---
description: Multi-agent code review for staged or specified files
---

Provide a thorough code review using multiple specialized agents.

## Usage

Review staged changes:
```
/review
```

Review specific files:
```
/review src/api/handler.go src/api/handler_test.go
```

## Process

Follow these steps precisely:

1. **Determine scope**: If `$ARGUMENTS` contains file paths, review those files. Otherwise, get staged changes with `git diff --cached --name-only`. If no staged changes, ask the user what to review.

2. **Gather context**: Launch @codebase-explorer to find relevant AGENTS.md files:
   - The root AGENTS.md file, if it exists
   - Any AGENTS.md files in directories containing files being reviewed

3. **Summarize changes**: Read the files/diff and create a summary of the changes.

4. **Parallel review**: Launch these agents in parallel to independently review. Each agent returns a list of issues with description and category.

   - @agents-compliance - AGENTS.md compliance audit
   - @bug-scanner - Scan for obvious bugs
   - @logic-security-reviewer - Security and logic review
   - @code-simplicity-reviewer - Simplicity scan
   - @power-of-ten-reviewer - Power of Ten review

   **CRITICAL: HIGH SIGNAL issues only:**
   - Objective bugs that will cause incorrect behavior at runtime
   - Clear AGENTS.md violations where you can quote the exact rule broken
   - Security vulnerabilities

   **Do NOT flag:**
   - Subjective concerns or suggestions
   - Style preferences not in AGENTS.md
   - Potential issues that "might" be problems
   - Anything requiring interpretation

   If uncertain, do not flag it.

5. **Validate issues**: For each issue from bug-scanner, logic-security-reviewer, code-simplicity-reviewer, and power-of-ten-reviewer, use @issue-validator to confirm the issue is real with high confidence by checking the actual code.

6. **Filter**: Remove any issues not validated in step 5.

7. **Check for existing MR**: Check if there's a merge request for the current branch:
   ```bash
   glab mr view --web=false 2>/dev/null
   ```
   If an MR exists, note the MR number for adding comments.

8. **Report**: Output the final review:

---

## Code Review

**Files reviewed:**
- list of files

**Summary:**
Brief summary of what changed

**Issues found:**

### [Category] Issue title
**File:** `path/to/file.go:42`
**Severity:** High/Medium/Low

Description of the issue.

**Suggested fix:**
```go
// corrected code or description
```

---

If no issues found:

---

## Code Review

**Files reviewed:**
- list of files

**Summary:**
Brief summary of what changed

No issues found. Checked for bugs and AGENTS.md compliance.

---

9. **Post to MR** (if MR exists and issues found): Ask the user if they want to post the review as a comment on the merge request. If yes, use the GitLab CLI:
   ```bash
   glab mr note <mr-number> --message "$(cat <<'EOF'
   ## Code Review
   
   <review content here>
   EOF
   )"
   ```

## False Positives (do NOT flag)

- Pre-existing issues not introduced in this change
- Pedantic nitpicks a senior engineer would ignore
- Issues a linter will catch (do not run the linter)
- General code quality concerns unless required by AGENTS.md
- Issues explicitly silenced in code (lint ignore comments)

## Notes

- Create a todo list before starting
- For simplicity reviews use @code-simplicity-reviewer
- For Power of Ten reviews use @power-of-ten-reviewer
- Cite AGENTS.md rules when flagging violations
