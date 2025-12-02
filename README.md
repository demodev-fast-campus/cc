# Claude Code 개요

> Claude Code에 대해 알아보세요. Anthropic의 에이전트 코딩 도구로 터미널에서 작동하며 아이디어를 코드로 변환하는 속도를 이전보다 훨씬 빠르게 해줍니다.

## 30초 안에 시작하기

필수 조건:

* [Claude.ai](https://claude.ai) (권장) 또는 [Claude Console](https://console.anthropic.com/) 계정

**Claude Code 설치:**

<Tabs>
  <Tab title="macOS/Linux">
    ```bash  theme={null}
    curl -fsSL https://claude.ai/install.sh | bash
    ```
  </Tab>

  <Tab title="Homebrew">
    ```bash  theme={null}
    brew install --cask claude-code
    ```
  </Tab>

  <Tab title="Windows">
    ```powershell  theme={null}
    irm https://claude.ai/install.ps1 | iex
    ```
  </Tab>

  <Tab title="NPM">
    ```bash  theme={null}
    npm install -g @anthropic-ai/claude-code
    ```

    [Node.js 18+](https://nodejs.org/en/download/)가 필요합니다
  </Tab>
</Tabs>

**Claude Code 사용 시작:**

```bash  theme={null}
cd your-project
claude
```

처음 사용할 때 로그인하라는 메시지가 표시됩니다. 끝입니다! [빠른 시작(5분)으로 계속하기 →](/ko/quickstart)

<Tip>
  설치 옵션은 [고급 설정](/ko/setup)을 참조하거나 문제가 발생하면 [문제 해결](/ko/troubleshooting)을 참조하세요.
</Tip>

<Note>
  **새로운 VS Code 확장(베타)**: 그래픽 인터페이스를 선호하시나요? 새로운 [VS Code 확장](/ko/vs-code)은 터미널 친숙도가 필요 없는 사용하기 쉬운 네이티브 IDE 환경을 제공합니다. 마켓플레이스에서 설치하고 사이드바에서 Claude로 직접 코딩을 시작하세요.
</Note>

## Claude Code가 당신을 위해 하는 것

* **설명에서 기능 구축**: Claude에게 일반 영어로 무엇을 구축하고 싶은지 알려주세요. 계획을 세우고, 코드를 작성하고, 작동하는지 확인합니다.
* **버그 디버깅 및 문제 해결**: 버그를 설명하거나 오류 메시지를 붙여넣으세요. Claude Code가 코드베이스를 분석하고, 문제를 식별하고, 수정을 구현합니다.
* **모든 코드베이스 탐색**: 팀의 코드베이스에 대해 무엇이든 물어보고 사려 깊은 답변을 받으세요. Claude Code는 전체 프로젝트 구조를 인식하고, 웹에서 최신 정보를 찾을 수 있으며, [MCP](/ko/mcp)를 사용하면 Google Drive, Figma, Slack과 같은 외부 데이터 소스에서 가져올 수 있습니다.
* **지루한 작업 자동화**: 까다로운 린트 문제를 해결하고, 병합 충돌을 해결하고, 릴리스 노트를 작성하세요. 개발자 머신에서 단일 명령으로 또는 CI에서 자동으로 모두 수행합니다.

## 개발자들이 Claude Code를 사랑하는 이유

* **터미널에서 작동**: 또 다른 채팅 창이 아닙니다. 또 다른 IDE가 아닙니다. Claude Code는 이미 사용하는 곳에서, 이미 사랑하는 도구로 만나줍니다.
* **조치를 취합니다**: Claude Code는 파일을 직접 편집하고, 명령을 실행하고, 커밋을 생성할 수 있습니다. 더 필요하신가요? [MCP](/ko/mcp)를 사용하면 Claude가 Google Drive의 디자인 문서를 읽고, Jira의 티켓을 업데이트하거나, *당신의* 커스텀 개발자 도구를 사용할 수 있습니다.
* **Unix 철학**: Claude Code는 조합 가능하고 스크립트 가능합니다. `tail -f app.log | claude -p "Slack me if you see any anomalies appear in this log stream"` *작동합니다*. CI는 `claude -p "If there are new text strings, translate them into French and raise a PR for @lang-fr-team to review"`를 실행할 수 있습니다.
* **엔터프라이즈 준비**: Claude API를 사용하거나 AWS 또는 GCP에서 호스팅하세요. 엔터프라이즈급 [보안](/ko/security), [개인정보 보호](/ko/data-usage), [규정 준수](https://trust.anthropic.com/)가 내장되어 있습니다.

## 다음 단계

<CardGroup>
  <Card title="빠른 시작" icon="rocket" href="/ko/quickstart">
    실제 예제로 Claude Code를 실행해보세요
  </Card>

  <Card title="일반적인 워크플로우" icon="graduation-cap" href="/ko/common-workflows">
    일반적인 워크플로우에 대한 단계별 가이드
  </Card>

  <Card title="문제 해결" icon="wrench" href="/ko/troubleshooting">
    Claude Code의 일반적인 문제에 대한 해결책
  </Card>

  <Card title="IDE 설정" icon="laptop" href="/ko/vs-code">
    IDE에 Claude Code 추가
  </Card>
</CardGroup>

## 추가 리소스

<CardGroup>
  <Card title="Agent SDK로 구축" icon="code-branch" href="https://docs.claude.com/en/docs/agent-sdk/overview">
    Claude Agent SDK로 커스텀 AI 에이전트 생성
  </Card>

  <Card title="AWS 또는 GCP에서 호스팅" icon="cloud" href="/ko/third-party-integrations">
    Amazon Bedrock 또는 Google Vertex AI로 Claude Code 구성
  </Card>

  <Card title="설정" icon="gear" href="/ko/settings">
    워크플로우에 맞게 Claude Code 커스터마이징
  </Card>

  <Card title="명령" icon="terminal" href="/ko/cli-reference">
    CLI 명령 및 제어에 대해 알아보기
  </Card>

  <Card title="참조 구현" icon="code" href="https://github.com/anthropics/claude-code/tree/main/.devcontainer">
    개발 컨테이너 참조 구현 복제
  </Card>

  <Card title="보안" icon="shield" href="/ko/security">
    Claude Code의 보안 조치 및 안전한 사용을 위한 모범 사례 발견
  </Card>

  <Card title="개인정보 보호 및 데이터 사용" icon="lock" href="/ko/data-usage">
    Claude Code가 데이터를 처리하는 방식 이해
  </Card>
</CardGroup>


---

> To find navigation and other pages in this documentation, fetch the llms.txt file at: https://code.claude.com/docs/llms.txt
