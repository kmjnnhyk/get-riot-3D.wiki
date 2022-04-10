
### Quick start
- `npm i -g hygen`

<br/>

### Component 탬플릿 생성
- 목적 : 컨벤션에 맞는 tsx 파일과 scss 파일 생성
- default 경로(src/components/) : `hygen component new --name MyComponent`
- custom 경로 : `hygen component new --name MyComponent --route src/components/Common`

```typescript
import { FunctionComponent } from 'react'

import styles from './<%=Name%>.module.scss'

type <%=Name%>Props = {}

const <%=Name%>: FunctionComponent<<%=Name%>Props> = function ({}) {
  return <div>hi!</div>
}

export default <%=Name%>
```

