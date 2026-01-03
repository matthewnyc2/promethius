# GitHub Agents - Complete Implementation Guide

Step-by-step guides for integrating various AI models as GitHub agents.

## Table of Contents

1. [Claude (Anthropic)](#1-claude-anthropic)
2. [GPT-4/GPT-5 (OpenAI)](#2-gpt-4gpt-5-openai)
3. [Gemini (Google)](#3-gemini-google)
4. [Jules (Google)](#4-jules-google)
5. [Amazon Q](#5-amazon-q)
6. [GLM 4.7](#6-glm-47)
7. [Qwen](#7-qwen)
8. [OpenRouter APIs](#8-openrouter-apis)

---

## 1. Claude (Anthropic)

### Overview
Claude excels at reasoning, terminal integration, and following existing patterns.

### Prerequisites
- Anthropic API key
- GitHub repository
- GitHub Actions enabled

### Step 1: Set Up API Key

```bash
# Add to GitHub Secrets
gh secret set ANTHROPIC_API_KEY --repo YOUR_USERNAME/YOUR_REPO
```

### Step 2: Create GitHub Action Workflow

```yaml
# .github/workflows/claude-agent.yml
name: Claude Agent

on:
  issues:
    types: [labeled, opened]
  workflow_dispatch:

jobs:
  claude-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'claude')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Call Claude API
        id: claude
        run: |
          RESPONSE=$(curl -s https://api.anthropic.com/v1/messages \
            -H "x-api-key: ${{ secrets.ANTHROPIC_API_KEY }}" \
            -H "Content-Type: application/json" \
            -H "anthropic-version: 2023-06-01" \
            -d '{
              "model": "claude-sonnet-4-20250514",
              "max_tokens": 4096,
              "messages": [{
                "role": "user",
                "content": "You are a coding agent. Address this GitHub issue:\n\n${{ github.event.issue.body }}\n\nProvide implementation code."
              }]
            }')

          echo "$RESPONSE" > claude_response.json

          # Extract the response text
          CONTENT=$(echo "$RESPONSE" | jq -r '.content[0].text')
          echo "content<<EOF" >> $GITHUB_OUTPUT
          echo "$CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Parse and Create Files
        run: |
          python3 << 'EOF'
          import json
          import os
          import re

          with open('claude_response.json', 'r') as f:
              response = json.load(f)

          content = response['content'][0]['text']

          # Extract code blocks
          code_blocks = re.findall(r'```(\w*)\n(.*?)\n```', content, re.DOTALL)

          for lang, code in code_blocks:
              if lang == 'python':
                  with open('solution.py', 'w') as f:
                      f.write(code)
              elif lang == 'javascript':
                  with open('solution.js', 'w') as f:
                      f.write(code)
              elif lang == 'typescript':
                  with open('solution.ts', 'w') as f:
                      f.write(code)
          EOF

      - name: Create Pull Request
        uses: peter-evans/create-pull-request@v6
        with:
          title: "Claude Agent: ${{ github.event.issue.title }}"
          body: |
            ## Claude's Implementation

            ${{ steps.claude.outputs.content }}

            Closes #${{ github.event.issue.number }}
          branch: claude-agent-implementation
          commit-message: "Implement solution via Claude Agent"
```

### Step 3: Usage

1. Create an issue
2. Add label `claude`
3. Claude agent will:
   - Analyze the issue
   - Generate implementation
   - Create a PR with code

### Step 4: Advanced - Multi-Turn Agent

```yaml
      - name: Multi-Turn Conversation
        run: |
          # First turn: Analyze
          curl https://api.anthropic.com/v1/messages \
            -H "x-api-key: ${{ secrets.ANTHROPIC_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{"model": "claude-sonnet-4-20250514", "max_tokens": 4096, "messages": [{"role": "user", "content": "Analyze this issue: ${{ github.event.issue.body }}"}]}' \
            > turn1.json

          # Second turn: Generate tests
          curl https://api.anthropic.com/v1/messages \
            -H "x-api-key: ${{ secrets.ANTHROPIC_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{"model": "claude-sonnet-4-20250514", "max_tokens": 4096, "messages": [{"role": "user", "content": "Based on analysis, write tests for: $ISSUE"}, {"role": "assistant", "content": "$(jq -r '.content[0].text' turn1.json)"}]}' \
            > turn2.json

          # Third turn: Implement
          curl https://api.anthropic.com/v1/messages \
            -H "x-api-key: ${{ secrets.ANTHROPIC_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{"model": "claude-sonnet-4-20250514", "max_tokens": 4096, "messages": [{"role": "user", "content": "Implement code to pass these tests"}, {"role": "assistant", "content": "$(jq -r '.content[0].text' turn2.json)"}]}' \
            > turn3.json
```

---

## 2. GPT-4/GPT-5 (OpenAI)

### Prerequisites
- OpenAI API key
- GitHub repository

### Step 1: Set Up API Key

```bash
gh secret set OPENAI_API_KEY --repo YOUR_USERNAME/YOUR_REPO
```

### Step 2: Create GitHub Action

```yaml
# .github/workflows/openai-agent.yml
name: OpenAI Agent

on:
  issues:
    types: [labeled]
  workflow_dispatch:

jobs:
  openai-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'gpt')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Call GPT API
        id: gpt
        run: |
          RESPONSE=$(curl -s https://api.openai.com/v1/chat/completions \
            -H "Authorization: Bearer ${{ secrets.OPENAI_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{
              "model": "gpt-4o",
              "messages": [
                {
                  "role": "system",
                  "content": "You are an expert coding agent. Analyze GitHub issues and provide complete implementations with tests."
                },
                {
                  "role": "user",
                  "content": "Address this issue: ${{ github.event.issue.body }}\n\nProvide:\n1. Test file\n2. Implementation\n3. Documentation"
                }
              ],
              "temperature": 0.7,
              "max_tokens": 4000
            }')

          echo "$RESPONSE" > gpt_response.json
          CONTENT=$(echo "$RESPONSE" | jq -r '.choices[0].message.content')

          echo "content<<EOF" >> $GITHUB_OUTPUT
          echo "$CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Extract and Write Files
        run: |
          python3 << 'EOF'
          import json
          import re

          with open('gpt_response.json', 'r') as f:
              response = json.load(f)

          content = response['choices'][0]['message']['content']

          # Parse file blocks: ```filename.py\ncontent\n```
          pattern = r'```(\w+/\w+\.\w+)\n(.*?)\n```'
          matches = re.findall(pattern, content, re.DOTALL)

          for filepath, code in matches:
              os.makedirs(os.path.dirname(filepath), exist_ok=True)
              with open(filepath, 'w') as f:
                  f.write(code.strip())
              print(f"Created: {filepath}")
          EOF

      - name: Run Tests
        run: |
          if [ -f "package.json" ]; then
            npm test
          elif [ -f "requirements.txt" ] || [ -f "pyproject.toml" ]; then
            pip install -q pytest && pytest
          fi

      - name: Create PR
        if: success()
        uses: peter-evans/create-pull-request@v6
        with:
          title: "GPT Agent: ${{ github.event.issue.title }}"
          body: |
            ## GPT Implementation

            ${{ steps.gpt.outputs.content }}

            ✅ All tests passing

            Closes #${{ github.event.issue.number }}
          branch: gpt-agent-implementation
```

### Step 3: Function Calling for Structured Output

```yaml
      - name: GPT with Function Calling
        run: |
          curl https://api.openai.com/v1/chat/completions \
            -H "Authorization: Bearer ${{ secrets.OPENAI_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{
              "model": "gpt-4o",
              "messages": [{"role": "user", "content": "Analyze: ${{ github.event.issue.body }}"}],
              "tools": [{
                "type": "function",
                "function": {
                  "name": "create_implementation_plan",
                  "description": "Create a structured implementation plan",
                  "parameters": {
                    "type": "object",
                    "properties": {
                      "files_to_create": {
                        "type": "array",
                        "items": {"type": "object", "properties": {
                          "path": {"type": "string"},
                          "description": {"type": "string"},
                          "content_type": {"type": "string"}
                        }}
                      },
                      "test_cases": {"type": "array", "items": {"type": "string"}},
                      "dependencies": {"type": "array", "items": {"type": "string"}}
                    },
                    "required": ["files_to_create", "test_cases"]
                  }
                }
              }],
              "tool_choice": {"type": "function", "function": {"name": "create_implementation_plan"}}
            }'
```

---

## 3. Gemini (Google)

### Prerequisites
- Google Cloud API key
- Gemini API access

### Step 1: Set Up API Key

```bash
gh secret set GEMINI_API_KEY --repo YOUR_USERNAME/YOUR_REPO
```

### Step 2: Create GitHub Action

```yaml
# .github/workflows/gemini-agent.yml
name: Gemini Agent

on:
  issues:
    types: [labeled]
  workflow_dispatch:

jobs:
  gemini-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'gemini')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Install Python SDK
        run: |
          pip install google-generativeai

      - name: Call Gemini
        id: gemini
        run: |
          python3 << 'EOF'
          import google.generativeai as genai
          import os

          genai.configure(api_key=os.environ['GEMINI_API_KEY'])
          model = genai.GenerativeModel('gemini-2.0-flash-exp')

          issue_body = """${{ github.event.issue.body }}"""

          prompt = f"""You are a coding agent. Address this GitHub issue:

          {issue_body}

          Provide:
          1. Analysis of requirements
          2. Test cases
          3. Complete implementation
          4. Documentation

          Format code in markdown blocks with file paths."""

          response = model.generate_content(prompt)

          with open('gemini_response.md', 'w') as f:
              f.write(response.text)

          print(response.text)
          EOF

      - name: Parse Files from Response
        run: |
          python3 << 'EOF'
          import re

          with open('gemini_response.md', 'r') as f:
              content = f.read()

          # Match ```path/to/file.ext\ncode\n```
          pattern = r'```(\S+)\n(.*?)\n```'
          matches = re.findall(pattern, content, re.DOTALL)

          for filepath, code in matches:
              import os
              os.makedirs(os.path.dirname(filepath), exist_ok=True)
              with open(filepath, 'w') as f:
                  f.write(code.strip())
              print(f"✅ Created: {filepath}")
          EOF

      - name: Create PR
        uses: peter-evans/create-pull-request@v6
        with:
          title: "Gemini Agent: ${{ github.event.issue.title }}"
          body: |
            ## Gemini Implementation

            See `gemini_response.md` for full details.

            Closes #${{ github.event.issue.number }}
          branch: gemini-agent-implementation
```

---

## 4. Jules (Google)

### Overview
Jules is Google's specialized AI coding agent that integrates directly with GitHub.

### Prerequisites
- Jules API access
- Google Cloud authentication

### Step 1: Set Up Authentication

```bash
gh secret set JULES_API_KEY --repo YOUR_USERNAME/YOUR_REPO
```

### Step 2: Create GitHub Action

```yaml
# .github/workflows/jules-agent.yml
name: Jules Agent

on:
  issues:
    types: [labeled]
  workflow_dispatch:

jobs:
  jules-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'jules')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Create Jules Session
        id: jules_session
        run: |
          # Create session
          RESPONSE=$(curl -s 'https://jules.googleapis.com/v1alpha/sessions' \
            -X POST \
            -H "Content-Type: application/json" \
            -H "X-Goog-Api-Key: ${{ secrets.JULES_API_KEY }}" \
            -d "{
              \"prompt\": \"${{ github.event.issue.body }}\",
              \"automationMode\": \"AUTO_CREATE_PR\",
              \"title\": \"${{ github.event.issue.title }}\",
              \"sourceContext\": {
                \"source\": \"sources/github/${{ github.repository_owner }}/${{ github.event.repository_name }}\",
                \"githubRepoContext\": {
                  \"startingBranch\": \"main\"
                }
              }
            }")

          SESSION_ID=$(echo "$RESPONSE" | jq -r '.name')
          echo "session_id=$SESSION_ID" >> $GITHUB_OUTPUT
          echo "$RESPONSE" > jules_session.json

      - name: Poll for Completion
        run: |
          SESSION_ID="${{ steps.jules_session.outputs.session_id }}"

          while true; do
            STATUS=$(curl -s "https://jules.googleapis.com/v1alpha/sessions/${SESSION_ID}" \
              -H "X-Goog-Api-Key: ${{ secrets.JULES_API_KEY }}" \
              | jq -r '.state')

            echo "Jules status: $STATUS"

            if [[ "$STATUS" == "COMPLETED" ]]; then
              echo "✅ Jules completed successfully"
              break
            elif [[ "$STATUS" == "FAILED" ]]; then
              echo "❌ Jules failed"
              exit 1
            fi

            sleep 30
          done

      - name: Pull Jules Results
        run: |
          # Jules creates PR automatically when AUTO_CREATE_PR is enabled
          # Or use jules CLI to pull results
          # jules remote pull --session "${{ steps.jules_session.outputs.session_id }}" --apply
```

---

## 5. Amazon Q

### Prerequisites
- AWS Account
- Amazon Q Developer access
- AWS credentials

### Step 1: Set Up AWS Credentials

```bash
gh secret set AWS_ACCESS_KEY_ID --repo YOUR_USERNAME/YOUR_REPO
gh secret set AWS_SECRET_ACCESS_KEY --repo YOUR_USERNAME/YOUR_REPO
gh secret set AWS_REGION --repo YOUR_USERNAME/YOUR_REPO -v "us-east-1"
```

### Step 2: Create GitHub Action

```yaml
# .github/workflows/amazon-q-agent.yml
name: Amazon Q Agent

on:
  issues:
    types: [labeled]
  workflow_dispatch:

jobs:
  amazon-q-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'amazon-q')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS
        run: |
          pip install boto3

      - name: Call Amazon Q
        id: amazonq
        run: |
          python3 << 'EOF'
          import boto3
          import json

          # Amazon Q uses Bedrock runtime
          client = boto3.client(
              service_name='bedrock-runtime',
              region_name=os.environ['AWS_REGION'],
              aws_access_key_id=os.environ['AWS_ACCESS_KEY_ID'],
              aws_secret_access_key=os.environ['AWS_SECRET_ACCESS_KEY']
          )

          issue_body = """${{ github.event.issue.body }}"""

          response = client.converse(
              modelId='amazon.q-coder-1',
              messages=[{
                  'role': 'user',
                  'content': [{'text': f'You are a coding agent. Address this issue:\n\n{issue_body}'}]
              }],
              inferenceConfig={
                  'maxTokens': 4096,
                  'temperature': 0.7
              }
          )

          content = response['output']['message']['content'][0]['text']

          with open('amazonq_response.md', 'w') as f:
              f.write(content)

          print(content)
          EOF

      - name: Create PR
        uses: peter-evans/create-pull-request@v6
        with:
          title: "Amazon Q: ${{ github.event.issue.title }}"
          body: |
            ## Amazon Q Implementation

            See `amazonq_response.md` for details.

            Closes #${{ github.event.issue.number }}
          branch: amazon-q-implementation
```

---

## 6. GLM 4.7

### Prerequisites
- GLM API key (z.ai or compatible)

### Step 1: Set Up API Key

```bash
gh secret set GLM_API_KEY --repo YOUR_USERNAME/YOUR_REPO
```

### Step 2: Create GitHub Action

```yaml
# .github/workflows/glm-agent.yml
name: GLM Agent

on:
  issues:
    types: [labeled]
  workflow_dispatch:

jobs:
  glm-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'glm')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Call GLM API
        id: glm
        run: |
          RESPONSE=$(curl -s https://open.bigmodel.cn/api/paas/v4/chat/completions \
            -H "Authorization: Bearer ${{ secrets.GLM_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{
              "model": "glm-4-plus",
              "messages": [
                {
                  "role": "system",
                  "content": "You are an expert coding agent for Chinese and international projects."
                },
                {
                  "role": "user",
                  "content": "作为编码代理，解决这个GitHub issue:\n\n${{ github.event.issue.body }}\n\n提供:\n1. 需求分析\n2. 测试用例\n3. 完整实现\n4. 文档"
                }
              ],
              "temperature": 0.7,
              "max_tokens": 4000
            }')

          echo "$RESPONSE" > glm_response.json
          CONTENT=$(echo "$RESPONSE" | jq -r '.choices[0].message.content')

          echo "content<<EOF" >> $GITHUB_OUTPUT
          echo "$CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Parse Response
        run: |
          python3 << 'EOF'
          import json
          import re

          with open('glm_response.json', 'r') as f:
              response = json.load(f)

          content = response['choices'][0]['message']['content']

          # GLM might use Chinese file markers
          pattern = r'```\s*(\S+?)\s*\n(.*?)\n```'
          matches = re.findall(pattern, content, re.DOTALL)

          for filepath, code in matches:
              import os
              os.makedirs(os.path.dirname(filepath), exist_ok=True)
              with open(filepath, 'w', encoding='utf-8') as f:
                  f.write(code.strip())
              print(f"✅ Created: {filepath}")
          EOF

      - name: Create PR
        uses: peter-evans/create-pull-request@v6
        with:
          title: "GLM Agent: ${{ github.event.issue.title }}"
          body: |
            ## GLM 4.7 Implementation

            ${{ steps.glm.outputs.content }}

            Closes #${{ github.event.issue.number }}
          branch: glm-agent-implementation
```

---

## 7. Qwen

### Prerequisites
- Alibaba Cloud API key

### Step 1: Set Up API Key

```bash
gh secret set QWEN_API_KEY --repo YOUR_USERNAME/YOUR_REPO
```

### Step 2: Create GitHub Action

```yaml
# .github/workflows/qwen-agent.yml
name: Qwen Agent

on:
  issues:
    types: [labeled]
  workflow_dispatch:

jobs:
  qwen-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'qwen')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Call Qwen API
        id: qwen
        run: |
          RESPONSE=$(curl -s https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions \
            -H "Authorization: Bearer ${{ secrets.QWEN_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{
              "model": "qwen-coder-plus",
              "messages": [
                {
                  "role": "system",
                  "content": "You are an expert coding agent specializing in various programming languages."
                },
                {
                  "role": "user",
                  "content": "作为编程专家，解决这个GitHub issue:\n\n${{ github.event.issue.body }}"
                }
              ],
              "temperature": 0.7,
              "max_tokens": 4000
            }')

          echo "$RESPONSE" > qwen_response.json
          CONTENT=$(echo "$RESPONSE" | jq -r '.choices[0].message.content')

          echo "content<<EOF" >> $GITHUB_OUTPUT
          echo "$CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Process Response
        run: |
          python3 << 'EOF'
          import json
          import re

          with open('qwen_response.json', 'r') as f:
              response = json.load(f)

          content = response['choices'][0]['message']['content']

          # Parse code blocks
          pattern = r'```\s*(\S+?)\s*\n(.*?)\n```'
          matches = re.findall(pattern, content, re.DOTALL)

          for filepath, code in matches:
              import os
              os.makedirs(os.path.dirname(filepath), exist_ok=True)
              with open(filepath, 'w', encoding='utf-8') as f:
                  f.write(code.strip())
              print(f"✅ Created: {filepath}")
          EOF

      - name: Create PR
        uses: peter-evans/create-pull-request@v6
        with:
          title: "Qwen Agent: ${{ github.event.issue.title }}"
          body: |
            ## Qwen Implementation

            ${{ steps.qwen.outputs.content }}

            Closes #${{ github.event.issue.number }}
          branch: qwen-agent-implementation
```

---

## 8. OpenRouter APIs

### Overview
OpenRouter provides access to multiple models through a single API.

### Prerequisites
- OpenRouter API key

### Step 1: Set Up API Key

```bash
gh secret set OPENROUTER_API_KEY --repo YOUR_USERNAME/YOUR_REPO
```

### Step 2: Create GitHub Action

```yaml
# .github/workflows/openrouter-agent.yml
name: OpenRouter Agent

on:
  issues:
    types: [labeled]
  workflow_dispatch:

jobs:
  openrouter-agent:
    runs-on: ubuntu-latest
    if: contains(github.event.issue.labels.*.name, 'openrouter')

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Select Model and Call
        id: openrouter
        run: |
          # Available models via OpenRouter:
          # - anthropic/claude-sonnet-4
          # - openai/gpt-4o
          # - google/gemini-2.0-flash-exp
          # - meta-llama/llama-3.1-405b-instruct
          # - qwen/qwen-2.5-coder-32b-instruct

          MODEL="${{ github.event.issue.labels.*.name | json_contains('[\"llama\"]') && 'meta-llama/llama-3.1-405b-instruct' || 'anthropic/claude-sonnet-4' }}"

          RESPONSE=$(curl -s https://openrouter.ai/api/v1/chat/completions \
            -H "Authorization: Bearer ${{ secrets.OPENROUTER_API_KEY }}" \
            -H "Content-Type: application/json" \
            -H "HTTP-Referer: ${{ github.server_url }}/${{ github.repository }}" \
            -d "{
              \"model\": \"$MODEL\",
              \"messages\": [
                {
                  \"role\": \"system\",
                  \"content\": \"You are an expert coding agent.\"
                },
                {
                  \"role\": \"user\",
                  \"content\": \"Address this issue: ${{ github.event.issue.body }}\"
                }
              ],
              \"temperature\": 0.7,
              \"max_tokens\": 4000
            }")

          echo "$RESPONSE" > openrouter_response.json
          CONTENT=$(echo "$RESPONSE" | jq -r '.choices[0].message.content')

          echo "content<<EOF" >> $GITHUB_OUTPUT
          echo "$CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Create PR
        uses: peter-evans/create-pull-request@v6
        with:
          title: "OpenRouter Agent: ${{ github.event.issue.title }}"
          body: |
            ## OpenRouter Implementation

            Model used: Determined by labels

            ${{ steps.openrouter.outputs.content }}

            Closes #${{ github.event.issue.number }}
          branch: openrouter-implementation
```

---

## Multi-Agent Orchestration

### Combining Multiple Agents

```yaml
# .github/workflows/multi-agent.yml
name: Multi-Agent TDD

on:
  issues:
    types: [labeled]

jobs:
  # Phase 1: Analysis (Claude - best at reasoning)
  analyze:
    if: contains(github.event.issue.labels.*.name, 'multi-agent')
    runs-on: ubuntu-latest
    outputs:
      analysis: ${{ steps.analyze.outputs.content }}
    steps:
      - uses: actions/checkout@v4
      - name: Claude Analysis
        # ... call Claude API ...

  # Phase 2: Test Generation (Gemini - fast and cheap)
  generate-tests:
    needs: analyze
    runs-on: ubuntu-latest
    outputs:
      test_file: ${{ steps.tests.outputs.test_path }}
    steps:
      - uses: actions/checkout@v4
      - name: Generate Tests
        # ... call Gemini API with analysis ...

  # Phase 3: Implementation (GPT-4 - strong coding)
  implement:
    needs: [analyze, generate-tests]
    runs-on: ubuntu-latest
    outputs:
      impl_file: ${{ steps.impl.outputs.impl_path }}
    steps:
      - uses: actions/checkout@v4
      - name: Implement Code
        # ... call GPT API with tests ...

  # Phase 4: Review (Qwen - code review specialist)
  review:
    needs: [analyze, generate-tests, implement]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Code Review
        # ... call Qwen API for review ...

  # Phase 5: Create PR
  create-pr:
    needs: [analyze, generate-tests, implement, review]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Create PR
        uses: peter-evans/create-pull-request@v6
        with:
          title: "Multi-Agent: ${{ github.event.issue.title }}"
          body: |
            ## Multi-Agent Implementation

            ### Analysis (Claude)
            ${{ needs.analyze.outputs.analysis }}

            ### Tests Generated (Gemini)
            - ${{ needs.generate-tests.outputs.test_file }}

            ### Implementation (GPT-4)
            - ${{ needs.implement.outputs.impl_file }}

            ### Review (Qwen)
            See review comments in the PR.
```

---

## Best Practices

### 1. Error Handling

```yaml
      - name: API Call with Retry
        uses: nick-fields/retry@v3
        with:
          timeout_minutes: 10
          max_attempts: 3
          retry_on: error
          command: |
            curl -f https://api.anthropic.com/v1/messages \
              -H "x-api-key: ${{ secrets.ANTHROPIC_API_KEY }}" \
              -d @request.json
```

### 2. Token Management

```yaml
      - name: Estimate Tokens
        run: |
          CONTENT="${{ github.event.issue.body }}"
          TOKEN_COUNT=$(echo "$CONTENT" | wc -c)
          # Rough estimate: 1 token ≈ 4 characters
          ESTIMATED_TOKENS=$((TOKEN_COUNT / 4))
          echo "Estimated tokens: $ESTIMATED_TOKENS"

          if [ $ESTIMATED_TOKENS -gt 100000 ]; then
            echo "⚠️ Content too large, truncating..."
            echo "${CONTENT:0:400000}" > truncated_input.txt
          fi
```

### 3. Rate Limiting

```yaml
      - name: Respect Rate Limits
        run: |
          # Add delay between API calls
          sleep 5

          # Use exponential backoff
          for i in {1..3}; do
            RESPONSE=$(curl -s https://api.example.com/endpoint)
            if echo "$RESPONSE" | grep -q "rate_limit_exceeded"; then
              WAIT_TIME=$((2 ** i))
              echo "Rate limited, waiting ${WAIT_TIME}s"
              sleep $WAIT_TIME
            else
              break
            fi
          done
```

### 4. Secret Rotation

```yaml
      - name: Use OIDC for GitHub Actions
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActions
          aws-region: us-east-1
```

---

## Troubleshooting

### Common Issues

1. **API Key Not Found**
   ```yaml
   - name: Verify Secrets
     run: |
       if [ -z "${{ secrets.ANTHROPIC_API_KEY }}" ]; then
         echo "❌ ANTHROPIC_API_KEY not set"
         exit 1
       fi
   ```

2. **Timeout Issues**
   ```yaml
   jobs:
     agent:
       timeout-minutes: 30
   ```

3. **Response Parsing Errors**
   ```yaml
   - name: Validate Response
     run: |
       if ! jq empty response.json 2>/dev/null; then
         echo "❌ Invalid JSON response"
         cat response.json
         exit 1
       fi
   ```

---

## References

- [Claude API Docs](https://docs.anthropic.com/)
- [OpenAI API Docs](https://platform.openai.com/docs/)
- [Gemini API Docs](https://ai.google.dev/gemini-api/docs)
- [Jules Documentation](https://github.com/google/jules)
- [Amazon Q Developer](https://docs.aws.amazon.com/amazonq/)
- [OpenRouter API](https://openrouter.ai/docs)
