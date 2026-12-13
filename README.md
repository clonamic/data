# clonamic-data

데이터셋을 만들고 정리해 Hugging Face에 올리는 플러그인이다. 파인튜닝용 데이터도 다룬다.

## 왜 만들었나

큰 데이터를 다루다 보면 내려받는 도중에 디스크가 꽉 차거나, 작업을 끝낸 뒤에야 형식 오류를 발견하는 일이 잦다. 시작하기 전에 환경을 점검하고, 올리기 전에 형식을 검증하는 순서를 지키려고 만들었다.

## 기능

- 작업 규모에 맞춰 남은 저장 공간을 미리 확인한다.
- 큰 데이터는 한꺼번에 내려받지 않고 스트리밍으로 처리한다.
- JSONL 형식이 맞는지 검증한다.
- 데이터셋을 Hugging Face에 올린다. 기본값은 비공개 저장소다.

## 장점

- 오래 걸리는 데이터 작업이 중간에 실패할 위험을 줄인다.
- 작업 규모에 맞춰 점검 범위를 알맞게 조절한다.

## 사용법

- Claude Code: `/plugin marketplace add clonamic/data` 후 `/plugin install clonamic-data@clonamic-data`
- Codex: `codex plugin marketplace add clonamic/data` 후 `codex plugin add clonamic-data@clonamic-data`
- Grok: `grok plugin install https://github.com/clonamic/data --trust`
- Antigravity: `git clone --depth 1 https://github.com/clonamic/data /tmp/clonamic-data && agy plugin install /tmp/clonamic-data`

설치한 뒤 채팅창에서 바로 작업을 요청하면 된다.

```text
이 CSV를 파인튜닝용 JSONL로 바꾸고 검증해 줘
정리한 데이터셋을 Hugging Face에 비공개로 올려 줘
```

## 버전 기록

- v2.1.0: Antigravity 지원, 저장소를 clonamic/data로 옮김
- v2.0.0: 데이터 기능을 역할별로 재구성
