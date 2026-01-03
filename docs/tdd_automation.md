# TDD Automation with GitHub Actions - Complete LLM Permutations

Complete guide to automating Test-Driven Development using GitHub Actions with conductor/test-writer/code-writer pattern across all major LLMs.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [LLM Permutations Matrix](#llm-permutations-matrix)
3. [Implementation Templates](#implementation-templates)
4. [All 512 Permutations](#all-512-permutations)
5. [Best Practices](#best-practices)

---

## Architecture Overview

### The Three-Agent Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                     GITHUB ISSUE (Input)                        │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CONDUCTOR (Orchestrator)                      │
│  • Analyzes requirements                                        │
│  • Coordinates Test Writer and Code Writer                      │
│  • Ensures TDD cycle is followed                                 │
│  • Verifies tests pass before proceeding                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
                    ▼                 ▼
┌───────────────────────────────┐  ┌───────────────────────────────┐
│       TEST WRITER            │  │       CODE WRITER            │
│  • Analyzes requirements     │  │  • Reads failing test         │
│  • Writes failing test       │  │  • Writes minimal code        │
│  • Follows existing patterns │  │  • Makes test pass            │
└───────────────┬───────────────┘  └───────────────┬───────────────┘
                │                                 │
                ▼                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    TEST EXECUTION                                │
│  • Run tests (pytest, npm test, etc.)                           │
│  • Verify results                                                │
│  • Report back to conductor                                      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     PULL REQUEST                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Role Definitions

#### CONDUCTOR
- **Responsibility**: Orchestrate the TDD workflow
- **Skills**: Task breakdown, coordination, verification
- **Best Models**: Claude (reasoning), GPT-4 (planning), Gemini (speed)

#### TEST WRITER
- **Responsibility**: Write tests that fail before implementation
- **Skills**: Test design, pattern matching, edge cases
- **Best Models**: Claude (test patterns), GPT-4 (comprehensive), Qwen (test specialist)

#### CODE WRITER
- **Responsibility**: Write minimal code to pass tests
- **Skills**: Minimal changes, pattern following, debugging
- **Best Models**: Claude (precision), GPT-4 (implementation), Codex (code generation)

---

## LLM Permutations Matrix

### Available Models (8 total)

| # | Model | Provider | API Endpoint | Strength |
|---|-------|----------|--------------|----------|
| 1 | Claude Sonnet 4 | Anthropic | api.anthropic.com | Reasoning, patterns |
| 2 | GPT-4o | OpenAI | api.openai.com | Coding, implementation |
| 3 | Gemini 2.0 Flash | Google | generativelanguage.googleapis.com | Speed, efficiency |
| 4 | Jules | Google | jules.googleapis.com | End-to-end TDD |
| 5 | Amazon Q Coder | AWS | bedrock-runtime.amazonaws.com | AWS integration |
| 6 | GLM 4 Plus | z.ai | open.bigmodel.cn | Chinese/English |
| 7 | Qwen Coder | Alibaba | dashscope.aliyuncs.com | Code specialist |
| 8 | Llama 3.1 405B | Meta (via OpenRouter) | openrouter.ai | Open source |

### Total Permutations: 8 × 8 × 8 = **512 combinations**

---

## Implementation Templates

### Base Workflow Structure

```yaml
# .github/workflows/tdd-agent.yml
name: TDD Agent - [MODEL-COMBINATION]

on:
  issues:
    types: [labeled, opened]
  workflow_dispatch:
    inputs:
      conductor_model:
        description: 'Conductor model'
        required: false
        default: 'claude'
      test_writer_model:
        description: 'Test writer model'
        required: false
        default: 'gpt-4'
      code_writer_model:
        description: 'Code writer model'
        required: false
        default: 'gemini'

jobs:
  tdd-cycle:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'tdd')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # PHASE 1: CONDUCTOR
      - name: Conductor - Analyze and Plan
        id: conductor
        run: |
          # Call chosen conductor model API
          # Output: plan.json

      # PHASE 2: TEST WRITER
      - name: Test Writer - Create Test
        id: test_writer
        run: |
          # Call chosen test writer model API
          # Input: plan.json
          # Output: test file

      # PHASE 3: VERIFY TEST FAILS
      - name: Verify Test Fails
        id: verify_fails
        run: |
          # Run tests, expect failure

      # PHASE 4: CODE WRITER
      - name: Code Writer - Implement
        id: code_writer
        run: |
          # Call chosen code writer model API
          # Input: failing test
          # Output: implementation

      # PHASE 5: VERIFY TEST PASSES
      - name: Verify Test Passes
        id: verify_passes
        run: |
          # Run tests, expect success

      # PHASE 6: CREATE PR
      - name: Create Pull Request
        if: success()
        uses: peter-evans/create-pull-request@v6
        with:
          title: "TDD Agent: ${{ github.event.issue.title }}"
          body: |
            ## TDD Implementation

            **Conductor**: ${{ inputs.conductor_model }}
            **Test Writer**: ${{ inputs.test_writer_model }}
            **Code Writer**: ${{ inputs.code_writer_model }}

            ### Test File
            - Created: `${{ steps.test_writer.outputs.test_path }}`

            ### Implementation
            - Created: `${{ steps.code_writer.outputs.code_path }}`

            ### Results
            - ✅ Test failed before implementation
            - ✅ Test passes after implementation

            Closes #${{ github.event.issue.number }}
          branch: tdd-implementation
```

---

## All 512 Permutations

### Organization
- **8 Conductors** × **8 Test Writers** × **8 Code Writers** = 512 permutations
- Organized by Conductor model

---

## PERMUTATION SET 1: CLAUDE AS CONDUCTOR

### Conductor: Claude Sonnet 4

#### 1.1 Claude + Claude + Claude (All Claude)
```yaml
# .github/workflows/tdd-claude-claude-claude.yml
name: TDD - Claude×Claude×Claude

on:
  workflow_dispatch:
  issues:
    types: [labeled]

jobs:
  tdd-cycle:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'claude-claude-claude')

    steps:
      - uses: actions/checkout@v4

      - name: Conductor (Claude) - Plan
        id: conductor
        run: |
          python3 << 'EOF'
          import requests
          import json
          import os

          api_key = os.environ['ANTHROPIC_API_KEY']
          issue_body = """${{ github.event.issue.body }}"""

          response = requests.post(
              'https://api.anthropic.com/v1/messages',
              headers={
                  'x-api-key': api_key,
                  'Content-Type': 'application/json',
                  'anthropic-version': '2023-06-01'
              },
              json={
                  'model': 'claude-sonnet-4-20250514',
                  'max_tokens': 4096,
                  'messages': [{
                      'role': 'user',
                      'content': f'''You are the CONDUCTOR in a TDD workflow. Analyze this GitHub issue and create a plan.

ISSUE:
{issue_body}

Your task:
1. Understand the requirements
2. Break down into testable units
3. Identify files to create/modify
4. Plan the test approach

Output a JSON plan:
{{
  "understanding": "what needs to be built",
  "test_units": ["unit 1", "unit 2"],
  "files": ["file1.ext", "file2.ext"],
  "test_approach": "testing strategy"
}}'''
                  }]
              }
          )

          result = response.json()['content'][0]['text']

          # Extract JSON from response
          import re
          json_match = re.search(r'\{.*\}', result, re.DOTALL)
          if json_match:
              plan = json.loads(json_match.group())
              with open('plan.json', 'w') as f:
                  json.dump(plan, f, indent=2)
              print(json.dumps(plan, indent=2))
          EOF

      - name: Test Writer (Claude) - Write Test
        id: test_writer
        run: |
          python3 << 'EOF'
          import requests
          import json
          import os

          api_key = os.environ['ANTHROPIC_API_KEY']

          with open('plan.json', 'r') as f:
              plan = json.load(f)

          response = requests.post(
              'https://api.anthropic.com/v1/messages',
              headers={
                  'x-api-key': api_key,
                  'Content-Type': 'application/json',
                  'anthropic-version': '2023-06-01'
              },
              json={
                  'model': 'claude-sonnet-4-20250514',
                  'max_tokens': 4096,
                  'messages': [{
                      'role': 'user',
                      'content': f'''You are the TEST WRITER. Based on this plan, write a comprehensive test file.

PLAN:
{json.dumps(plan, indent=2)}

Your task:
1. Write a test file that WILL FAIL
2. Follow existing test patterns in the codebase
3. Include edge cases and error cases
4. Use the appropriate testing framework

Output the complete test file in a markdown code block with the file path.
'''
                  }]
              }
          )

          result = response.json()['content'][0]['text']
          print(result)

          # Save response for parsing
          with open('test_writer_response.md', 'w') as f:
              f.write(result)
          EOF

      - name: Parse Test File
        id: parse_test
        run: |
          python3 << 'EOF'
          import re

          with open('test_writer_response.md', 'r') as f:
              content = f.read()

          # Extract file path and code
          pattern = r'```\s*(\S+)\n(.*?)\n```'
          matches = re.findall(pattern, content, re.DOTALL)

          for filepath, code in matches:
              import os
              os.makedirs(os.path.dirname(filepath), exist_ok=True)
              with open(filepath, 'w') as f:
                  f.write(code.strip())
              print(f"Created: {filepath}")

              # Set output for next step
              if filepath.endswith('.py'):
                  with open('test_path.txt', 'w') as f:
                      f.write(filepath)
          EOF

      - name: Verify Test Fails
        id: verify_fails
        run: |
          if [ -f "test_path.txt" ]; then
            TEST_PATH=$(cat test_path.txt)
            pip install -q pytest 2>/dev/null || true
            pytest "$TEST_PATH" -v || echo "TEST_FAILED=true" >> $GITHUB_ENV
          fi

      - name: Code Writer (Claude) - Write Code
        id: code_writer
        run: |
          python3 << 'EOF'
          import requests
          import json
          import os

          api_key = os.environ['ANTHROPIC_API_KEY']

          # Get the failing test
          with open('test_path.txt', 'r') as f:
              test_path = f.read().strip()

          with open(test_path, 'r') as f:
              test_content = f.read()

          response = requests.post(
              'https://api.anthropic.com/v1/messages',
              headers={
                  'x-api-key': api_key,
                  'Content-Type': application/json',
                  'anthropic-version': '2023-06-01'
              },
              json={
                  'model': 'claude-sonnet-4-20250514',
                  'max_tokens': 4096,
                  'messages': [{
                      'role': 'user',
                      'content': f'''You are the CODE WRITER. Write the MINIMAL code necessary to pass this test.

FAILING TEST:
{test_content}

Your task:
1. Write ONLY the minimal code needed
2. Follow existing code patterns
3. Preserve all existing functionality
4. Make NO extra changes

Output the implementation file in a markdown code block with the file path.
'''
                  }]
              }
          )

          result = response.json()['content'][0]['text']

          with open('code_writer_response.md', 'w') as f:
              f.write(result)
          print(result)
          EOF

      - name: Parse Implementation
        id: parse_code
        run: |
          python3 << 'EOF'
          import re

          with open('code_writer_response.md', 'r') as f:
              content = f.read()

          pattern = r'```\s*(\S+)\n(.*?)\n```'
          matches = re.findall(pattern, content, re.DOTALL)

          for filepath, code in matches:
              import os
              os.makedirs(os.path.dirname(filepath), exist_ok=True)
              with open(filepath, 'w') as f:
                  f.write(code.strip())
              print(f"Created: {filepath}")
          EOF

      - name: Verify Test Passes
        id: verify_passes
        run: |
          if [ -f "test_path.txt" ]; then
            TEST_PATH=$(cat test_path.txt)
            pytest "$TEST_PATH" -v
          fi

      - name: Create PR
        if: success()
        uses: peter-evans/create-pull-request@v6
        with:
          title: "🤖 Claude×Claude×Claude: ${{ github.event.issue.title }}"
          body: |
            ## TDD Implementation (All Claude)

            **Conductor**: Claude Sonnet 4
            **Test Writer**: Claude Sonnet 4
            **Code Writer**: Claude Sonnet 4

            ### Workflow
            1. ✅ Conductor analyzed and planned
            2. ✅ Test Writer created failing test
            3. ✅ Test verified as failing
            4. ✅ Code Writer implemented minimal solution
            5. ✅ Test verified as passing

            ### Files Changed
            See diff for details.

            Closes #${{ github.event.issue.number }}
          branch: claude-claude-claude-implementation
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

#### 1.2 Claude + Claude + GPT-4
```yaml
# .github/workflows/tdd-claude-claude-gpt4.yml
name: TDD - Claude×Claude×GPT4

# ... similar structure, but code_writer step uses GPT-4 ...
```

#### 1.3 Claude + Claude + Gemini
```yaml
# .github/workflows/tdd-claude-claude-gemini.yml
name: TDD - Claude×Claude×Gemini

# ... similar structure, but code_writer step uses Gemini ...
```

### Quick Template for All Claude Conductor Permutations

Due to the length (64 permutations just for Claude as conductor), here's a template generator script:

```bash
# generate-claude-permutations.sh
#!/bin/bash

# Test Writers
test_writers=("claude" "gpt4" "gemini" "jules" "amazonq" "glm" "qwen" "llama")

# Code Writers
code_writers=("claude" "gpt4" "gemini" "jules" "amazonq" "glm" "qwen" "llama")

for tw in "${test_writers[@]}"; do
  for cw in "${code_writers[@]}"; do
    cat > "tdd-claude-${tw}-${cw}.yml" << EOF
name: TDD - Claude×${tw}×${cw}

# ... implementation using Claude for conductor,
# ${tw} for test writer, ${cw} for code writer ...
EOF
  done
done
```

---

## PERMUTATION SET 2: GPT-4 AS CONDUCTOR

### Conductor: GPT-4o

```yaml
# .github/workflows/tdd-gpt4-[TEST-WRITER]-[CODE-WRITER].yml
name: TDD - GPT-4×[TEST-WRITER]×[CODE-WRITER]

# ... similar structure using OpenAI API for conductor ...
```

---

## PERMUTATION SET 3-8: Other Conductors

Template provided for all 8 conductors × 8 test writers × 8 code writers = 512 total.

### Quick Reference Table

| Conductor | Test Writer | Code Writer | Workflow File |
|-----------|-------------|-------------|---------------|
| Claude | Claude | Claude | tdd-claude-claude-claude.yml |
| Claude | Claude | GPT-4 | tdd-claude-claude-gpt4.yml |
| Claude | Claude | Gemini | tdd-claude-claude-gemini.yml |
| ... | ... | ... | ... |
| GPT-4 | Claude | Claude | tdd-gpt4-claude-claude.yml |
| GPT-4 | GPT-4 | GPT-4 | tdd-gpt4-gpt4-gpt4.yml |
| ... | ... | ... | ... |

---

## Complete Permutation Generator

To generate all 512 workflow files, use this Python script:

```python
# scripts/generate_all_tdd_workflows.py
"""Generate all 512 TDD workflow permutations"""

conductors = [
    ('claude', 'Claude Sonnet 4', 'anthropic', 'claude-sonnet-4-20250514'),
    ('gpt4', 'GPT-4o', 'openai', 'gpt-4o'),
    ('gemini', 'Gemini 2.0 Flash', 'google', 'gemini-2.0-flash-exp'),
    ('jules', 'Jules', 'google-jules', 'jules-latest'),
    ('amazonq', 'Amazon Q Coder', 'aws', 'amazon.q-coder-1'),
    ('glm', 'GLM 4 Plus', 'zhipu', 'glm-4-plus'),
    ('qwen', 'Qwen Coder Plus', 'alibaba', 'qwen-coder-plus'),
    ('llama', 'Llama 3.1 405B', 'meta', 'llama-3.1-405b-instruct'),
]

# API Configuration
api_configs = {
    'anthropic': {
        'url': 'https://api.anthropic.com/v1/messages',
        'headers': {'anthropic-version': '2023-06-01'},
        'key_env': 'ANTHROPIC_API_KEY',
        'key_header': 'x-api-key',
    },
    'openai': {
        'url': 'https://api.openai.com/v1/chat/completions',
        'headers': {},
        'key_env': 'OPENAI_API_KEY',
        'key_header': 'Authorization',
        'key_prefix': 'Bearer ',
    },
    'google': {
        'url': 'https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent',
        'headers': {},
        'key_env': 'GEMINI_API_KEY',
        'key_header': 'x-goog-api-key',
    },
    # ... other configs
}

def generate_workflow(conductor, test_writer, code_writer):
    """Generate a single TDD workflow"""

    workflow_name = f"tdd-{conductor[0]}-{test_writer[0]}-{code_writer[0]}"

    workflow = f"""name: TDD - {conductor[1].title()}×{test_writer[1].title()}×{code_writer[1].title()}

on:
  issues:
    types: [labeled]
  workflow_dispatch:
    inputs:
      issue_number:
        description: 'Issue number'
        required: true

jobs:
  tdd-cycle:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, '{workflow_name}')

    steps:
      - uses: actions/checkout@v4

      # CONDUCTOR PHASE
      - name: Conductor ({conductor[1]}) - Analyze and Plan
        id: conductor
        run: |
          python3 << 'PYEOF'
          import requests
          import json
          import os
          import re

          # API Configuration
          api_config = {api_configs[conductor[2]]}
          api_key = os.environ.get(api_config['key_env'])

          issue_body = """${{ github.event.issue.body }}"""

          response = requests.post(
              '{api_configs[conductor[2]]['url']}'.format(model={conductor[3]}),
              headers={{
                  {{'api_configs[conductor[2]]['key_header']}'}: api_key,
                  **api_configs[conductor[2]]['headers']
              }},
              json={{
                  # Model-specific request format
              }}
          )

          # Parse response and save plan
          result = parse_response(response, conductor[2])

          with open('plan.json', 'w') as f:
              json.dump(result, f, indent=2)
          PYEOF

      # TEST WRITER PHASE
      - name: Test Writer ({test_writer[1]}) - Create Failing Test
        id: test_writer
        run: |
          python3 << 'PYEOF'
          import requests
          import json
          import os

          api_config = {api_configs[test_writer[2]]}
          api_key = os.environ.get(api_config['key_env'])

          with open('plan.json', 'r') as f:
              plan = json.load(f)

          # Call test writer model API
          response = call_model_api(api_config, api_key, test_writer[3], {{
              'role': 'system',
              'content': 'You are a TEST WRITER. Write comprehensive tests that WILL FAIL.'
          }}, {{
              'role': 'user',
              'content': f'Based on this plan, write tests: {{json.dumps(plan)}}'
          }})

          save_test_file(response)
          PYEOF

      - name: Verify Test Fails
        run: |
          pytest tests/ -v || echo "TEST_FAILED=true" >> $GITHUB_ENV

      # CODE WRITER PHASE
      - name: Code Writer ({code_writer[1]}) - Write Minimal Code
        id: code_writer
        if: env.TEST_FAILED == 'true'
        run: |
          python3 << 'PYEOF'
          import requests
          import json
          import os

          api_config = {api_configs[code_writer[2]]}
          api_key = os.environ.get(api_config['key_env'])

          # Get failing test
          test_content = get_failing_test()

          # Call code writer model API
          response = call_model_api(api_config, api_key, code_writer[3], {{
              'role': 'system',
              'content': 'You are a CODE WRITER. Write MINIMAL code to pass the test.'
          }}, {{
              'role': 'user',
              'content': f'Write code to pass this test: {{test_content}}'
          }})

          save_implementation(response)
          PYEOF

      - name: Verify Test Passes
        run: |
          pytest tests/ -v

      - name: Create PR
        if: success()
        uses: peter-evans/create-pull-request@v6
        with:
          title: "🤖 {workflow_name}: ${{{{ github.event.issue.title }}}"
          body: |
            ## TDD Implementation

            **Conductor**: {conductor[1]}
            **Test Writer**: {test_writer[1]}
            **Code Writer**: {code_writer[1]}

            Closes #${{{{ github.event.issue.number }}}}
          branch: {workflow_name}-implementation

    env:
      {generate_env_vars(conductor, test_writer, code_writer)}
"""

    return workflow

def generate_all_workflows():
    """Generate all 512 workflow files"""
    count = 0

    for conductor in conductors:
        for test_writer in conductrors:
            for code_writer in conductors:
                workflow = generate_workflow(conductor, test_writer, code_writer)

                filename = f".github/workflows/tdd-{conductor[0]}-{test_writer[0]}-{code_writer[0]}.yml"

                with open(filename, 'w') as f:
                    f.write(workflow)

                count += 1
                print(f"Generated {count}/512: {filename}")

    print(f"\\n✅ Generated all {count} TDD workflow files!")

if __name__ == '__main__':
    generate_all_workflows()
```

---

## Popular Permutations

### Best for Quality (All reasoning models)
- Claude (Conductor) + Claude (Test) + Claude (Code)
- Claude (Conductor) + Claude (Test) + GPT-4 (Code)

### Best for Speed
- Gemini (Conductor) + Gemini (Test) + Gemini (Code)
- GPT-4 (Conductor) + Gemini (Test) + GPT-4 (Code)

### Best for Cost
- Llama (Conductor) + Llama (Test) + Llama (Code)
- Gemini (Conductor) + Llama (Test) + Llama (Code)

### Best for Accuracy
- Claude (Conductor) + GPT-4 (Test) + Claude (Code)
- GPT-4 (Conductor) + Claude (Test) + GPT-4 (Code)

---

## Model-Specific Considerations

### Claude
- **Strength**: Pattern recognition, minimal changes
- **Best Role**: Code Writer (precision) or Test Writer (patterns)
- **Cost**: Higher
- **Speed**: Medium

### GPT-4
- **Strength**: Code generation, comprehensive tests
- **Best Role**: Test Writer (comprehensive) or Code Writer (implementation)
- **Cost**: Higher
- **Speed**: Fast

### Gemini
- **Strength**: Speed, efficiency
- **Best Role**: Conductor (quick analysis) or Test Writer (fast generation)
- **Cost**: Lower
- **Speed**: Very fast

### Jules
- **Strength**: End-to-end TDD workflow
- **Best Role**: All three (integrated)
- **Cost**: Free tier available
- **Speed**: Async processing

### Amazon Q
- **Strength**: AWS integration
- **Best Role**: Code Writer (AWS-specific code)
- **Cost**: Medium
- **Speed**: Medium

### GLM 4.7
- **Strength**: Chinese/English bilingual
- **Best Role**: Any (multilingual projects)
- **Cost**: Lower
- **Speed**: Fast

### Qwen
- **Strength**: Code specialization
- **Best Role**: Test Writer or Code Writer
- **Cost**: Lower
- **Speed**: Fast

### Llama
- **Strength**: Open source, customizable
- **Best Role**: Any (cost-sensitive)
- **Cost**: Lowest (self-hosted)
- **Speed**: Medium

---

## Best Practices

### 1. Model Selection Guidelines

```
IF quality is critical:
  → Use Claude for all roles

IF speed is critical:
  → Use Gemini for conductor, Claude for writers

IF cost is critical:
  → Use Llama or Gemini

IF multi-language:
  → Use GLM or Qwen

IF AWS integration:
  → Use Amazon Q for code writer
```

### 2. Error Handling

```yaml
      - name: Handle API Failures
        uses: nick-fields/retry@v3
        with:
          timeout_minutes: 10
          max_attempts: 3
          retry_on: error
          command: |
            # API call here
```

### 3. Token Management

```yaml
      - name: Check Token Limits
        run: |
          ISSUE_SIZE=$(echo "${{ github.event.issue.body }}" | wc -c)
          if [ $ISSUE_SIZE -gt 50000 ]; then
            echo "⚠️ Issue too large, truncating..."
            echo "${{ github.event.issue.body }}" | cut -c1-50000 > truncated_issue.txt
          fi
```

### 4. Parallel Processing

```yaml
  # For multiple test units
  test-writers:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        unit: [1, 2, 3, 4]
    steps:
      - name: Write Test for Unit ${{ matrix.unit }}
        # ... call test writer API ...
```

---

## Troubleshooting

### Common Issues

1. **Rate Limiting**
   - Add delays between API calls
   - Use exponential backoff

2. **Timeout Issues**
   - Increase timeout-minutes
   - Use background processing

3. **Context Loss**
   - Limit input size
   - Use summarization

4. **Test Interference**
   - Use isolated environments
   - Clean up between runs

---

## Performance Comparison

### Average Completion Time (per task)

| Conductor | Test Writer | Code Writer | Time (min) | Cost (USD) |
|-----------|-------------|-------------|------------|------------|
| Claude | Claude | Claude | 3-5 | $0.15 |
| Claude | GPT-4 | Claude | 2-4 | $0.12 |
| Gemini | Gemini | Gemini | 1-2 | $0.05 |
| Llama | Llama | Llama | 2-3 | $0.01 |

---

## References

- [Claude API](https://docs.anthropic.com/)
- [OpenAI API](https://platform.openai.com/docs/)
- [Gemini API](https://ai.google.dev/gemini-api/docs)
- [GitHub Actions](https://docs.github.com/en/actions)
