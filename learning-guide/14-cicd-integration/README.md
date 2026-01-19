# Module 14: CI/CD Integration

> *"The most reliable code is code that's consistently tested, reviewed, and deployed through automation."*

**Duration:** 6-7 hours  
**Type:** Critical Skill  
**Prerequisites:** [Module 13: Programmatic Usage](../13-programmatic-usage/README.md)

---

## Overview

**This module is marked as CRITICAL PRIORITY.**

CI/CD (Continuous Integration/Continuous Deployment) integration represents one of the highest-value applications of AI coding tools. By incorporating AI assistance into your automated pipelines, you can achieve automated code review, intelligent test generation, documentation updates, and much more—all triggered automatically on every push or pull request.

This module teaches you how to integrate AI coding tools with GitHub Actions and GitLab CI/CD, the two most popular CI/CD platforms. You'll learn to set up secure authentication, create practical workflows, manage costs, and handle the unique challenges of running AI in automated environments.

Mastering CI/CD integration transforms AI from a personal productivity tool into a team-wide force multiplier that improves code quality consistently and automatically.

**What you will learn:**
- Setting up AI coding tools in CI/CD environments
- Secure authentication and secrets management
- Practical GitHub Actions workflows
- GitLab CI/CD integration
- Cost management strategies for automated AI usage
- Best practices for production CI/CD with AI

---

## Table of Contents

- [Part 1: Why CI/CD Integration Matters](#part-1-why-cicd-integration-matters)
- [Part 2: GitHub Actions Setup](#part-2-github-actions-setup)
- [Part 3: GitHub Actions Workflows](#part-3-github-actions-workflows)
- [Part 4: GitLab CI/CD Setup](#part-4-gitlab-cicd-setup)
- [Part 5: GitLab CI/CD Pipelines](#part-5-gitlab-cicd-pipelines)
- [Part 6: Cost Management](#part-6-cost-management)
- [Part 7: Security Best Practices](#part-7-security-best-practices)
- [Part 8: Debugging CI Failures](#part-8-debugging-ci-failures)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Why CI/CD Integration Matters

### The Value Proposition

```
┌─────────────────────────────────────────────────────────────────┐
│               CI/CD + AI: MULTIPLICATIVE VALUE                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  WITHOUT AI IN CI/CD:                                           │
│  ┌─────────────────────────────────────┐                       │
│  │ PR Created                          │                        │
│  │     ↓                               │                        │
│  │ Run Tests (Automated)               │ ✓ Automated            │
│  │     ↓                               │                        │
│  │ Run Linters (Automated)             │ ✓ Automated            │
│  │     ↓                               │                        │
│  │ Wait for Human Review               │ ✗ BOTTLENECK           │
│  │     ↓ (hours to days)               │                        │
│  │ Merge                               │                        │
│  └─────────────────────────────────────┘                       │
│                                                                  │
│  WITH AI IN CI/CD:                                              │
│  ┌─────────────────────────────────────┐                       │
│  │ PR Created                          │                        │
│  │     ↓                               │                        │
│  │ AI Code Review (Automated)          │ ✓ Minutes, not hours   │
│  │     ↓                               │                        │
│  │ AI Generates Tests (Automated)      │ ✓ Coverage gaps filled │
│  │     ↓                               │                        │
│  │ AI Updates Docs (Automated)         │ ✓ Always current       │
│  │     ↓                               │                        │
│  │ Human Review (Informed)             │ ✓ Faster decision      │
│  │     ↓                               │                        │
│  │ Merge                               │                        │
│  └─────────────────────────────────────┘                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Common CI/CD Use Cases

| Use Case | Trigger | Output |
|----------|---------|--------|
| **Code Review** | PR opened | Review comments |
| **Test Generation** | New code pushed | Test files |
| **Documentation** | Code changed | Updated docs |
| **Translation** | i18n files changed | Translated strings |
| **Release Notes** | Tag created | CHANGELOG update |
| **Security Scan** | PR opened | Security findings |
| **Dependency Updates** | Dependabot PR | Compatibility analysis |
| **Bug Triage** | Issue created | Classification, suggestions |

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                 CI/CD + AI ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐         ┌──────────────┐                     │
│  │   GitHub/    │ trigger │  CI Runner   │                     │
│  │   GitLab     │────────▶│  (VM/Container)                    │
│  └──────────────┘         └───────┬──────┘                     │
│                                   │                              │
│                          ┌────────┴────────┐                    │
│                          │  AI Coding Tool │                    │
│                          │  (Headless)     │                    │
│                          └────────┬────────┘                    │
│                                   │                              │
│                          ┌────────┴────────┐                    │
│                          │   LLM Provider  │                    │
│                          │   (API)         │                    │
│                          └─────────────────┘                    │
│                                                                  │
│  Flow:                                                          │
│  1. Git event (push, PR) triggers workflow                      │
│  2. CI runner spins up with AI tool installed                   │
│  3. AI tool runs in headless mode with secrets                  │
│  4. AI analyzes code, generates output                          │
│  5. Results posted back (comments, commits, artifacts)          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 2: GitHub Actions Setup

### Prerequisites

1. GitHub repository with Actions enabled
2. API key for your LLM provider (Anthropic, OpenAI, etc.)
3. Repository secrets configured

### Setting Up Secrets

**Step 1: Generate API Key**

For Anthropic:
1. Go to https://console.anthropic.com/
2. Create API key
3. Copy the key (it won't be shown again)

For OpenAI:
1. Go to https://platform.openai.com/
2. Create API key
3. Copy the key

**Step 2: Add Repository Secret**

1. Go to your repository → Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Name: `ANTHROPIC_API_KEY` (or `OPENAI_API_KEY`)
4. Value: Your API key
5. Click "Add secret"

```
┌─────────────────────────────────────────────────────────────────┐
│               GITHUB SECRETS SETUP                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Repository Settings                                            │
│  └── Secrets and variables                                      │
│      └── Actions                                                │
│          ├── ANTHROPIC_API_KEY: sk-ant-xxxxx                    │
│          ├── GITHUB_TOKEN: (automatic)                          │
│          └── OTHER_SECRETS: ...                                 │
│                                                                  │
│  Access in workflow:                                            │
│  ${{ secrets.ANTHROPIC_API_KEY }}                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Basic Workflow Structure

```yaml
# .github/workflows/ai-assist.yml
name: AI Assistant

# When to run
on:
  pull_request:
    types: [opened, synchronize]
  push:
    branches: [main]

# Environment variables
env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

jobs:
  ai-review:
    runs-on: ubuntu-latest
    
    # Required permissions
    permissions:
      contents: read
      pull-requests: write
    
    steps:
      # 1. Checkout code
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for diff
      
      # 2. Setup Node.js (for npx)
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      # 3. Run AI tool
      - name: AI Code Review
        run: |
          npx -y @opencode/cli --prompt "Review the changes in this PR" \
            --output-format json \
            --output review.json
      
      # 4. Process results
      - name: Post Review
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json', 'utf8'));
            
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `## AI Code Review\n\n${review.text}`
            });
```

### Using Official Actions

**Claude Code GitHub Action:**

```yaml
- name: Claude Code Review
  uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    prompt: "Review this PR for code quality issues"
    output_file: review.md
```

**OpenCode GitHub Action:**

```yaml
- name: OpenCode Analysis
  uses: opencode/action@v1
  with:
    provider: anthropic
    api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    prompt: "Analyze code quality and suggest improvements"
```

### Workflow Permissions

GitHub Actions requires explicit permissions for security:

```yaml
permissions:
  contents: read        # Read repository files
  contents: write       # Push commits
  pull-requests: write  # Comment on PRs
  issues: write         # Comment on issues
  checks: write         # Create check runs
```

---

## Part 3: GitHub Actions Workflows

### Workflow 1: Automated Code Review

```yaml
# .github/workflows/ai-code-review.yml
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Get changed files
        id: changed
        run: |
          FILES=$(git diff --name-only origin/${{ github.base_ref }}...HEAD | grep -E '\.(ts|js|py|go)$' || true)
          echo "files<<EOF" >> $GITHUB_OUTPUT
          echo "$FILES" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: AI Review
        if: steps.changed.outputs.files != ''
        run: |
          cat << 'EOF' > prompt.txt
          Review the following code changes for:
          1. Bugs and logical errors
          2. Security vulnerabilities
          3. Performance issues
          4. Code style and best practices
          5. Missing error handling

          Changed files:
          ${{ steps.changed.outputs.files }}

          For each issue found:
          - Specify the file and line
          - Explain the problem
          - Suggest a fix

          If no issues, say "LGTM" with a brief positive note.
          EOF

          npx -y @opencode/cli \
            --prompt-file prompt.txt \
            --output review.md \
            --timeout 120000

      - name: Post review comment
        if: steps.changed.outputs.files != ''
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = fs.readFileSync('review.md', 'utf8');
            
            // Find existing bot comment
            const comments = await github.rest.issues.listComments({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number
            });
            
            const botComment = comments.data.find(c => 
              c.user.login === 'github-actions[bot]' && 
              c.body.includes('AI Code Review')
            );
            
            const body = `## 🤖 AI Code Review\n\n${review}\n\n---\n*Automated review by AI*`;
            
            if (botComment) {
              await github.rest.issues.updateComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                comment_id: botComment.id,
                body
              });
            } else {
              await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: context.issue.number,
                body
              });
            }
```

### Workflow 2: Test Generation

```yaml
# .github/workflows/generate-tests.yml
name: Generate Missing Tests

on:
  pull_request:
    paths:
      - 'src/**/*.ts'
      - 'src/**/*.js'

env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

jobs:
  generate-tests:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write

    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.head_ref }}
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Find files without tests
        id: find-untested
        run: |
          # Find source files
          SRC_FILES=$(find src -name '*.ts' -not -name '*.test.ts' -not -name '*.spec.ts')
          
          UNTESTED=""
          for file in $SRC_FILES; do
            test_file="${file%.ts}.test.ts"
            if [ ! -f "$test_file" ]; then
              UNTESTED="$UNTESTED$file\n"
            fi
          done
          
          echo "files<<EOF" >> $GITHUB_OUTPUT
          echo -e "$UNTESTED" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Generate tests
        if: steps.find-untested.outputs.files != ''
        run: |
          echo "${{ steps.find-untested.outputs.files }}" | while read -r file; do
            [ -z "$file" ] && continue
            
            test_file="${file%.ts}.test.ts"
            echo "Generating tests for: $file"
            
            npx -y @opencode/cli \
              --prompt "Generate comprehensive unit tests for $file using Jest. Include edge cases and error handling. Output only the test code." \
              --output "$test_file" \
              --tools "Read" \
              --timeout 60000
          done

      - name: Run generated tests
        id: test
        continue-on-error: true
        run: npm test -- --passWithNoTests

      - name: Commit tests
        if: success()
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          
          git add "**/*.test.ts"
          git diff --cached --quiet || git commit -m "feat: add AI-generated tests"
          git push

      - name: Comment on PR
        uses: actions/github-script@v7
        with:
          script: |
            const testResult = '${{ steps.test.outcome }}';
            const body = testResult === 'success'
              ? '✅ AI-generated tests have been added and pass!'
              : '⚠️ AI-generated tests were added but some may need adjustment.';
            
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body
            });
```

### Workflow 3: Documentation Update

```yaml
# .github/workflows/update-docs.yml
name: Update Documentation

on:
  push:
    branches: [main]
    paths:
      - 'src/**'

env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

jobs:
  update-docs:
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Get changed files
        id: changed
        run: |
          FILES=$(git diff --name-only HEAD~1 HEAD | grep -E '^src/.*\.(ts|js)$' || true)
          echo "files=$FILES" >> $GITHUB_OUTPUT

      - name: Update API documentation
        if: steps.changed.outputs.files != ''
        run: |
          npx -y @opencode/cli --prompt "
          Update the API documentation based on the changed source files.
          
          Changed files: ${{ steps.changed.outputs.files }}
          
          1. Read each changed file
          2. Update docs/api.md with:
             - New functions/classes
             - Updated signatures
             - New examples
          3. Keep existing documentation intact
          4. Use consistent markdown formatting
          " --timeout 180000

      - name: Commit documentation
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          
          git add docs/
          git diff --cached --quiet || git commit -m "docs: update API documentation"
          git push
```

### Workflow 4: Release Notes Generation

```yaml
# .github/workflows/release-notes.yml
name: Generate Release Notes

on:
  push:
    tags:
      - 'v*'

env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

jobs:
  release-notes:
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Get previous tag
        id: prev-tag
        run: |
          PREV=$(git describe --tags --abbrev=0 HEAD^ 2>/dev/null || echo "")
          echo "tag=$PREV" >> $GITHUB_OUTPUT

      - name: Get commits since last tag
        id: commits
        run: |
          if [ -n "${{ steps.prev-tag.outputs.tag }}" ]; then
            COMMITS=$(git log --oneline ${{ steps.prev-tag.outputs.tag }}..HEAD)
          else
            COMMITS=$(git log --oneline)
          fi
          echo "commits<<EOF" >> $GITHUB_OUTPUT
          echo "$COMMITS" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Generate release notes
        run: |
          cat << 'EOF' > prompt.txt
          Generate release notes for version ${{ github.ref_name }}
          
          Commits since last release:
          ${{ steps.commits.outputs.commits }}
          
          Format as:
          ## What's New
          - Feature descriptions
          
          ## Bug Fixes
          - Bug fix descriptions
          
          ## Breaking Changes
          - Any breaking changes (if none, omit section)
          
          ## Contributors
          - Thanks to contributors
          
          Be concise but informative. Group related commits.
          EOF
          
          npx -y @opencode/cli \
            --prompt-file prompt.txt \
            --output release-notes.md \
            --timeout 60000

      - name: Create GitHub Release
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const notes = fs.readFileSync('release-notes.md', 'utf8');
            
            await github.rest.repos.createRelease({
              owner: context.repo.owner,
              repo: context.repo.repo,
              tag_name: '${{ github.ref_name }}',
              name: 'Release ${{ github.ref_name }}',
              body: notes,
              draft: false,
              prerelease: false
            });
```

### Workflow 5: Translation Updates

```yaml
# .github/workflows/translations.yml
name: Update Translations

on:
  push:
    branches: [main]
    paths:
      - 'locales/en/**'

env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

jobs:
  translate:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write

    strategy:
      matrix:
        language: [es, fr, de, ja, zh]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Find new keys
        id: new-keys
        run: |
          # Compare English to target language
          EN_KEYS=$(cat locales/en/messages.json | jq -r 'keys[]')
          TARGET_KEYS=$(cat locales/${{ matrix.language }}/messages.json | jq -r 'keys[]' 2>/dev/null || echo "")
          
          NEW_KEYS=""
          for key in $EN_KEYS; do
            if ! echo "$TARGET_KEYS" | grep -q "^$key$"; then
              NEW_KEYS="$NEW_KEYS$key\n"
            fi
          done
          
          echo "keys<<EOF" >> $GITHUB_OUTPUT
          echo -e "$NEW_KEYS" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Translate new keys
        if: steps.new-keys.outputs.keys != ''
        run: |
          npx -y @opencode/cli --prompt "
          Translate these English strings to ${{ matrix.language }}:
          
          Keys to translate: ${{ steps.new-keys.outputs.keys }}
          
          English source file: locales/en/messages.json
          
          Output a JSON object with just the translations for the new keys.
          Maintain the same JSON structure.
          " --output translations.json --timeout 120000
          
          # Merge translations
          jq -s '.[0] * .[1]' \
            locales/${{ matrix.language }}/messages.json \
            translations.json \
            > merged.json
          
          mv merged.json locales/${{ matrix.language }}/messages.json

      - name: Create PR
        if: steps.new-keys.outputs.keys != ''
        uses: peter-evans/create-pull-request@v5
        with:
          commit-message: "i18n: add ${{ matrix.language }} translations"
          title: "🌐 Translation update: ${{ matrix.language }}"
          body: |
            Automated translation update for ${{ matrix.language }}.
            
            New keys translated:
            ${{ steps.new-keys.outputs.keys }}
            
            Please review the translations for accuracy.
          branch: translations/${{ matrix.language }}
```

---

## Part 4: GitLab CI/CD Setup

### Setting Up Variables

**Step 1: Add CI/CD Variables**

1. Go to your project → Settings → CI/CD → Variables
2. Click "Add variable"
3. Key: `ANTHROPIC_API_KEY`
4. Value: Your API key
5. Check "Mask variable" (hides in logs)
6. Optionally check "Protect variable" (only on protected branches)

```
┌─────────────────────────────────────────────────────────────────┐
│               GITLAB CI/CD VARIABLES                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Settings → CI/CD → Variables                                   │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ Key: ANTHROPIC_API_KEY                                 │    │
│  │ Value: ••••••••••••••••                                │    │
│  │ Type: Variable                                          │    │
│  │ [✓] Mask variable                                       │    │
│  │ [ ] Protect variable                                    │    │
│  │ [ ] Expand variable reference                           │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
│  Access in .gitlab-ci.yml:                                      │
│  $ANTHROPIC_API_KEY                                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Basic Pipeline Structure

```yaml
# .gitlab-ci.yml
stages:
  - review
  - test
  - document

variables:
  NODE_VERSION: "20"

# Base template for AI jobs
.ai-base:
  image: node:${NODE_VERSION}
  before_script:
    - npm install -g @opencode/cli

ai-code-review:
  extends: .ai-base
  stage: review
  script:
    - |
      opencode --prompt "Review this merge request for code quality issues" \
        --output review.md \
        --timeout 120000
  artifacts:
    paths:
      - review.md
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

---

## Part 5: GitLab CI/CD Pipelines

### Pipeline 1: Merge Request Review

```yaml
# .gitlab-ci.yml
stages:
  - review
  - test
  - deploy

variables:
  GIT_DEPTH: 0  # Full git history

.ai-base:
  image: node:20
  before_script:
    - npm install -g @opencode/cli

ai-review:
  extends: .ai-base
  stage: review
  script:
    # Get changed files
    - |
      CHANGED_FILES=$(git diff --name-only $CI_MERGE_REQUEST_DIFF_BASE_SHA..HEAD | grep -E '\.(ts|js|py)$' || true)
      
      if [ -z "$CHANGED_FILES" ]; then
        echo "No source files changed"
        exit 0
      fi
      
      cat << EOF > prompt.txt
      Review the following changed files in this merge request:
      
      $CHANGED_FILES
      
      Check for:
      1. Bugs and logic errors
      2. Security issues
      3. Performance problems
      4. Code style
      
      Format your response as markdown suitable for a GitLab comment.
      EOF
      
      opencode --prompt-file prompt.txt --output review.md --timeout 120000
    
    # Post comment using GitLab API
    - |
      if [ -f review.md ]; then
        BODY=$(cat review.md | jq -Rs .)
        curl --request POST \
          --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
          --header "Content-Type: application/json" \
          --data "{\"body\": $BODY}" \
          "$CI_API_V4_URL/projects/$CI_PROJECT_ID/merge_requests/$CI_MERGE_REQUEST_IID/notes"
      fi
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  allow_failure: true
```

### Pipeline 2: Automated Testing

```yaml
ai-generate-tests:
  extends: .ai-base
  stage: test
  script:
    - npm ci
    - |
      # Find source files without tests
      for file in $(find src -name '*.ts' -not -name '*.test.ts'); do
        test_file="${file%.ts}.test.ts"
        if [ ! -f "$test_file" ]; then
          echo "Generating tests for: $file"
          opencode --prompt "Generate Jest tests for $file" \
            --output "$test_file" \
            --tools "Read" \
            --timeout 60000
        fi
      done
    - npm test
  artifacts:
    paths:
      - coverage/
    reports:
      junit: junit.xml
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      changes:
        - src/**/*.ts
```

### Pipeline 3: Documentation

```yaml
ai-update-docs:
  extends: .ai-base
  stage: document
  script:
    - |
      opencode --prompt "
      Update the project documentation based on recent code changes.
      
      1. Review changed files in src/
      2. Update relevant documentation in docs/
      3. Keep changes minimal and focused
      " --timeout 180000
    
    - |
      if git diff --quiet docs/; then
        echo "No documentation changes needed"
      else
        git config user.email "gitlab-ci@example.com"
        git config user.name "GitLab CI"
        git add docs/
        git commit -m "docs: update documentation [skip ci]"
        git push "https://oauth2:$GITLAB_TOKEN@$CI_SERVER_HOST/$CI_PROJECT_PATH.git" HEAD:$CI_COMMIT_REF_NAME
      fi
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      changes:
        - src/**/*
```

### Pipeline 4: Security Scanning

```yaml
ai-security-scan:
  extends: .ai-base
  stage: review
  script:
    - |
      opencode --prompt "
      Perform a security review of this codebase:
      
      1. Check for common vulnerabilities (injection, XSS, CSRF)
      2. Review authentication and authorization
      3. Check for exposed secrets or credentials
      4. Review dependency security
      5. Check for insecure configurations
      
      Output findings in SARIF format for GitLab integration.
      " --output security-report.sarif --timeout 300000
  artifacts:
    reports:
      sast: security-report.sarif
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

---

## Part 6: Cost Management

### Understanding Costs

```
┌─────────────────────────────────────────────────────────────────┐
│                 CI/CD COST FACTORS                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  INPUT COSTS (what you send):                                   │
│  ├── Source code in context                                     │
│  ├── Prompt instructions                                        │
│  └── Additional context (docs, schemas)                         │
│                                                                  │
│  OUTPUT COSTS (what AI generates):                              │
│  ├── Reviews and comments                                       │
│  ├── Generated code (tests, docs)                               │
│  └── Analysis reports                                           │
│                                                                  │
│  MULTIPLIERS:                                                   │
│  ├── PRs per day: 10-100+                                       │
│  ├── Files per PR: 1-50+                                        │
│  └── Runs per PR: 1-5+ (updates)                                │
│                                                                  │
│  Example: 50 PRs/day × 10 files × $0.01/file = $5/day           │
│           Monthly: ~$150                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Cost Optimization Strategies

**1. Conditional Execution**

```yaml
# Only run on significant changes
ai-review:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      changes:
        - src/**/*
        - lib/**/*
      # Skip for docs-only changes
      when: always
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      changes:
        - "*.md"
        - docs/**/*
      when: never
```

**2. File Filtering**

```bash
# Only review changed source files, not all files
CHANGED=$(git diff --name-only HEAD~1 | grep -E '\.(ts|js)$' | head -20)

# Limit to first 20 files to cap costs
```

**3. Model Selection**

```yaml
# Use cheaper models for simple tasks
variables:
  REVIEW_MODEL: "claude-3-haiku-20240307"  # Fast, cheap
  COMPLEX_MODEL: "claude-sonnet-4-20250514"  # When needed

ai-simple-check:
  script:
    - opencode --model $REVIEW_MODEL --prompt "Quick lint check"

ai-deep-review:
  script:
    - opencode --model $COMPLEX_MODEL --prompt "Deep security analysis"
  rules:
    - if: $CI_MERGE_REQUEST_LABELS =~ /security/
```

**4. Caching Context**

```yaml
# Cache project analysis
ai-review:
  cache:
    key: ai-context-$CI_COMMIT_REF_SLUG
    paths:
      - .ai-cache/
  script:
    - |
      # Check if we have cached context
      if [ -f .ai-cache/project-summary.txt ]; then
        CONTEXT=$(cat .ai-cache/project-summary.txt)
      else
        # Generate and cache project summary
        opencode --prompt "Summarize this project structure" --output .ai-cache/project-summary.txt
        CONTEXT=$(cat .ai-cache/project-summary.txt)
      fi
```

**5. Budgeting and Limits**

```yaml
ai-review:
  variables:
    MAX_TOKENS: "4000"
    TIMEOUT: "60000"
  script:
    - |
      # Set token limit
      opencode --prompt "Review code" \
        --max-tokens $MAX_TOKENS \
        --timeout $TIMEOUT
```

### Cost Monitoring

```yaml
# Track costs in CI
ai-review:
  script:
    - |
      RESULT=$(opencode --prompt "Review" --output-format json)
      
      # Extract token usage
      INPUT_TOKENS=$(echo "$RESULT" | jq '.usage.input_tokens')
      OUTPUT_TOKENS=$(echo "$RESULT" | jq '.usage.output_tokens')
      
      # Log for monitoring
      echo "AI_INPUT_TOKENS=$INPUT_TOKENS" >> metrics.txt
      echo "AI_OUTPUT_TOKENS=$OUTPUT_TOKENS" >> metrics.txt
      
      # Send to monitoring system
      curl -X POST "$METRICS_ENDPOINT" \
        -d "input_tokens=$INPUT_TOKENS&output_tokens=$OUTPUT_TOKENS"
  artifacts:
    paths:
      - metrics.txt
```

---

## Part 7: Security Best Practices

### Secrets Management

```
┌─────────────────────────────────────────────────────────────────┐
│               SECRETS SECURITY CHECKLIST                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ✓ Store API keys in CI/CD secrets, never in code               │
│  ✓ Mask secrets in logs (GitHub/GitLab do this by default)      │
│  ✓ Use protected variables for production secrets               │
│  ✓ Rotate API keys periodically                                 │
│  ✓ Use separate keys for CI vs development                      │
│  ✓ Limit key permissions (if provider supports it)              │
│  ✓ Monitor API key usage for anomalies                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Protecting Sensitive Data

```yaml
ai-review:
  script:
    - |
      # Exclude sensitive files from context
      opencode --prompt "Review code" \
        --exclude ".env*" \
        --exclude "**/secrets/**" \
        --exclude "**/*.pem" \
        --exclude "**/*.key"
```

### Access Control

**GitHub:**
```yaml
# Restrict to protected branches
on:
  pull_request:
    branches:
      - main
      - 'release/**'

# Require approval for external PRs
jobs:
  review:
    if: github.event.pull_request.head.repo.full_name == github.repository
```

**GitLab:**
```yaml
ai-review:
  rules:
    # Only internal MRs
    - if: $CI_MERGE_REQUEST_SOURCE_PROJECT_ID == $CI_PROJECT_ID
    # Or require approval
    - if: $CI_MERGE_REQUEST_APPROVED == "true"
```

### Audit Logging

```yaml
ai-review:
  script:
    - |
      # Log AI usage for audit
      echo "$(date -Iseconds) | PR: $PR_NUMBER | User: $ACTOR | Model: $MODEL" >> /var/log/ai-audit.log
      
      # Run AI
      opencode --prompt "Review" --output review.md
      
      # Log completion
      echo "$(date -Iseconds) | PR: $PR_NUMBER | Status: complete" >> /var/log/ai-audit.log
```

---

## Part 8: Debugging CI Failures

### Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| "Authentication failed" | Invalid/expired API key | Check/rotate secret |
| "Rate limited" | Too many requests | Add retry logic, reduce frequency |
| "Timeout" | Task too complex | Increase timeout, simplify prompt |
| "Context too long" | Too many files | Filter files, summarize |
| "No output" | Prompt issue | Check prompt, add error handling |

### Debug Mode

```yaml
ai-review:
  variables:
    DEBUG: "true"
  script:
    - |
      # Enable verbose output
      export OPENCODE_DEBUG=1
      
      # Run with increased logging
      opencode --prompt "Review" --verbose 2>&1 | tee debug.log
  artifacts:
    paths:
      - debug.log
    when: on_failure
```

### Retry Logic

```yaml
ai-review:
  script:
    - |
      MAX_RETRIES=3
      RETRY_DELAY=10
      
      for i in $(seq 1 $MAX_RETRIES); do
        echo "Attempt $i of $MAX_RETRIES"
        
        if opencode --prompt "Review" --output review.md; then
          echo "Success!"
          exit 0
        fi
        
        EXIT_CODE=$?
        
        if [ $EXIT_CODE -eq 4 ]; then  # Rate limited
          echo "Rate limited, waiting ${RETRY_DELAY}s..."
          sleep $RETRY_DELAY
          RETRY_DELAY=$((RETRY_DELAY * 2))
        else
          echo "Failed with code $EXIT_CODE"
          exit $EXIT_CODE
        fi
      done
      
      echo "All retries exhausted"
      exit 1
  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure
```

### Health Checks

```yaml
ai-health-check:
  stage: .pre
  script:
    - |
      # Verify AI service is accessible
      if ! opencode --prompt "Say 'OK'" --timeout 10000 | grep -q "OK"; then
        echo "AI service health check failed"
        exit 1
      fi
      echo "AI service is healthy"
```

---

## Exercises

### Exercise 14.1: Basic GitHub Action

Create a simple GitHub Action that uses AI to review PRs.

**Requirements:**
1. Set up repository secrets for your API key
2. Create a workflow that triggers on PR events
3. Run an AI code review on changed files
4. Post the review as a PR comment
5. Test with a sample PR

### Exercise 14.2: Test Generation Workflow

Create a workflow that generates tests for new code.

**Requirements:**
1. Trigger when source files change
2. Identify files without corresponding test files
3. Generate tests using AI
4. Run the generated tests
5. Create a commit with the new tests

### Exercise 14.3: GitLab CI Pipeline

Replicate the PR review workflow in GitLab CI.

**Requirements:**
1. Set up CI/CD variables
2. Create a `.gitlab-ci.yml` with AI review stage
3. Post review to merge request notes
4. Handle errors gracefully
5. Test with a sample MR

### Exercise 14.4: Cost Optimization

Optimize an existing CI/CD AI workflow for cost.

**Requirements:**
1. Add file filtering to reduce context size
2. Implement conditional execution
3. Use appropriate model selection
4. Add token usage monitoring
5. Set up budget alerts

### Exercise 14.5: Multi-Language Review

Create a workflow that handles multiple programming languages.

**Requirements:**
1. Detect file types in the PR
2. Apply language-specific review prompts
3. Handle mixed-language PRs
4. Aggregate results into a single report
5. Test with different file types

### Exercise 14.6: Complete CI/CD Pipeline

Build a comprehensive CI/CD pipeline with multiple AI stages.

**Requirements:**
1. Stage 1: Code review
2. Stage 2: Security scanning
3. Stage 3: Test generation
4. Stage 4: Documentation update
5. Include cost tracking and error handling
6. Add proper caching and optimization

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What are the main benefits of integrating AI coding tools into CI/CD pipelines?

2. How do you securely store API keys for use in GitHub Actions? What about GitLab CI?

3. What permissions does a GitHub Action need to comment on pull requests?

4. How would you implement a conditional workflow that only runs AI review on substantial code changes?

5. What strategies can you use to manage costs when running AI in CI/CD?

6. How do you handle rate limiting in CI/CD workflows?

7. What security considerations are important when running AI in automated pipelines?

8. How would you debug a CI workflow where the AI step is timing out?

9. What's the difference between running AI review on push vs pull_request events?

10. How would you set up a workflow that generates release notes from git commit history?

---

## Platform Comparison

| Concept | GitHub Actions | GitLab CI/CD | Notes |
|---------|---------------|--------------|-------|
| Config file | `.github/workflows/*.yml` | `.gitlab-ci.yml` | Different locations |
| Secrets | Settings → Secrets | Settings → CI/CD → Variables | Similar concept |
| Trigger syntax | `on: pull_request` | `rules: if: $CI_PIPELINE_SOURCE` | Different syntax |
| PR comments | `github.rest.issues.createComment` | GitLab API `/notes` | Different APIs |
| Artifacts | `actions/upload-artifact` | `artifacts:` | Similar concept |
| Caching | `actions/cache` | `cache:` | Similar concept |
| Matrix builds | `strategy.matrix` | Parallel jobs | Different syntax |
| Protected branches | Branch protection rules | Protected branches | Similar concept |

---

## Quick Reference

### GitHub Actions Template

```yaml
name: AI Review
on:
  pull_request:
    types: [opened, synchronize]

env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npx -y @opencode/cli --prompt "Review" --output review.md
```

### GitLab CI Template

```yaml
stages:
  - review

ai-review:
  image: node:20
  stage: review
  script:
    - npm install -g @opencode/cli
    - opencode --prompt "Review" --output review.md
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

### Cost Optimization Checklist

- [ ] Filter files to only review source code
- [ ] Use cheaper models for simple tasks
- [ ] Cache project context
- [ ] Set token limits
- [ ] Add conditional execution rules
- [ ] Monitor usage and set alerts

### Security Checklist

- [ ] API keys in secrets/variables only
- [ ] Mask variables in logs
- [ ] Exclude sensitive files from context
- [ ] Restrict to internal PRs/MRs
- [ ] Audit log AI usage
- [ ] Rotate keys periodically

---

## Summary

In this module, you learned:

- **Why CI/CD integration matters**: Transforming AI from personal tool to team-wide force multiplier
- **GitHub Actions setup**: Secrets, permissions, and workflow structure
- **Practical workflows**: Code review, test generation, documentation, release notes, translations
- **GitLab CI/CD**: Variables, pipeline structure, and equivalent workflows
- **Cost management**: Strategies to control spending in automated environments
- **Security practices**: Protecting secrets, controlling access, and audit logging
- **Debugging**: Common issues and how to resolve them

CI/CD integration is one of the highest-impact applications of AI coding tools, providing consistent, automated assistance that improves code quality across your entire team.

---

## Next Steps

With CI/CD integration mastered, you're ready to explore the flexibility of working with different LLM providers and models.

Continue to [Module 15: Providers and Models](../15-providers-and-models/README.md).

---

## Further Reading

- GitHub Actions Documentation: https://docs.github.com/en/actions
- GitLab CI/CD Documentation: https://docs.gitlab.com/ee/ci/
- Claude Code GitHub Actions: https://code.claude.com/docs/en/github-actions
- Claude Code GitLab CI/CD: https://code.claude.com/docs/en/gitlab-ci-cd
- OpenCode GitHub Integration: https://opencode.ai/docs/github/
- OpenCode GitLab Integration: https://opencode.ai/docs/gitlab/
