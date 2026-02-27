# 2026-02-26 연결 에러 변경 — remote repository is empty

### 증상

`repo-server` 정상화 후 재연결 시도 시 에러 메시지가 바뀜
```
Unable to connect to repository: rpc error: code = Unknown
desc = error testing repository connectivity: unable to ls-remote HEAD
on repository: failed to list refs: remote repository is empty
```

### 원인

GitLab 저장소를 README 없이 완전히 빈 상태로 생성했기 때문에, Argo CD가 refs(브랜치, 커밋 등)를 읽을 수 없었음

### 해결 방법

GitLab 저장소에 파일을 하나 이상 Push하여 빈 저장소 상태를 해소  
→ Phase 2에서 `deployment.yaml`을 Push하면서 자연스럽게 해결


### 교훈

> Argo CD는 저장소가 완전히 비어있으면 연결 자체를 성공으로 인정하지 않는다.  
> 저장소 생성 시 **README라도 포함하여 초기 커밋**을 만들어두는 것이 좋다.