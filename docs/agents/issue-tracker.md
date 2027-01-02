# GitHub Issues

기술 이슈는 [GitHub Issues](https://github.com/BoxLogoDev/boxlogodev.github.io/issues)에서 검색해 같은 요청이 있으면 이어 쓴다. 공개할 수 있는 내용만 기록한다.

**PRs as a request surface: no.**

등록 전 `gh repo view --json nameWithOwner` 결과가 `BoxLogoDev/boxlogodev.github.io`인지 확인한다. 다르면 대상을 확인할 때까지 쓰지 않는다. 아래 명령은 저장소 안에서 요청받은 범위에 사용한다.

```sh
gh issue list --state open --json number,title,labels
gh issue view NUMBER --json number,title,body,labels,comments
gh issue create --title "TITLE" --body-file BODY_FILE --label needs-triage
gh issue edit NUMBER --remove-label OLD --add-label NEW
gh issue comment NUMBER --body "REASON"
gh issue close NUMBER
```

하위 이슈는 `gh issue edit PARENT --add-sub-issue CHILD`, 선행 조건은 `gh issue edit CHILD --add-blocked-by BLOCKER`로 연결한다. 시작 전 미해결 선행 이슈를 확인하고, 종료 사유는 닫기 전에 댓글로 남긴다.
