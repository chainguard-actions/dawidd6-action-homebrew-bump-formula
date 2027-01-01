<!-- markdownlint-disable -->

# Hardening Report: dawidd6--action-homebrew-bump-formula/v12

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **dawidd6--action-homebrew-bump-formula/v12** was hardened automatically. 0 finding(s) were identified and resolved across 1 iteration(s).

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Quoted $GITHUB_ACTION_PATH in the composite run step: brew ruby "$GITHUB_ACTION_PATH/main.rb" (shell: sh, so $VAR syntax is correct).

