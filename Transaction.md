# [Transaction](https://en.wikipedia.org/wiki/Transaction)의 필요성
모든 시스템에서 CRUD 가 진행될때 단순히 한번 진행된것 만으로도 모든 과정이 끝난 경우도 있지만
그외의 경우들은 1,2,3단계가 있다고 칠때 1,2단계가 문제없었다고 하더라도 3단계에서 문제가 발생한다면
1,2단계의 과정이 DB에 적용된다는것은 매우 큰 문제로 변화한다. 그렇기에 하나의 과정이 모두 끝난후에
commit을 적용하여 중간에 발생하여 DB에 문제를 만드는 일을 방지한다.

## spring Propagation
Transaction의 처리과정을 정의