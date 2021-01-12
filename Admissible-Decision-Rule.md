## 선택가능한 결정 규칙: 정의

**선택가능한 결정 규칙**이란 통계적인 의사결정을 하는 규칙이다. 일반적으로 말해서, 더 나은 다른 규칙이 없다는 것이다.

만약 선택가능하지 않다고 한다면, 그것은 _선택불가능_하다는 말이다. 선택불가능한 결정 규칙은 정의에 따라 더 나은 규칙이 항상 존재한다는 것이기 때문에 사용할 가치가 없다. 그러나 단지 어떤 규칙이 선택가능하다고 해서 그게 최선이라거나 가장 현명한 규칙을 의미하지는 않는다. 비록 일반적으로는 그보다 더 나은 규칙이 없을지라도, 특정 범위를 넘어서면 더 좋은 결정 규칙이 있을지도 모른다-그리고 그 범위는 우리 연구에 있어 가장 흥미로운 범위가 될 지도 모른다.

### 선택가능한 결정 규칙에 대한 기술적 정의

δ 를 결정 규칙, R(θ, x) 를 위험 함수라고 하자. 위험 함수는 우리가 δ 를 사용함으로써 감수할 위험, 또는 잘못된 결정을 할 가능성을 정량화한다. 여기서 θ 는 Θ 의 변수로 모든 자연상태를 포함한다. 말하자면, 무제한의 범위에서 모든 데이터를 말한다.

선택가능한 결정 규칙에 대해 다음과 같이 정의할 수 있다.

만약 모든 θ 에 대해 R(θ, δ') ≤ R(θ, δ) 를 만족하고, 
적어도 하나의 θ 에 대해 R(θ, δ') < R(θ, δ) 를 만족하는 

δ' 가 존재하지 않는다면, 결정 규칙 δ 은 선택가능하다.

다르게 표현하자면, 결정 규칙 δ 가 어떠한 결정 규칙 δ' 에 의해서도 종속되지 않는다면, 결정 규칙 δ 은 선택가능하다.

### 참고서적

- Shao, J. (2013). Mathematical Statistics. Springer.
- Lecture Notes on Decision Theory. Retrieved from http://www.maths.lu.se/fileadmin/maths/forskning_research/Undervisningsmaterial/Inferensteori_MASC02/decision.theory_02.pdf on February 18, 2018 
- Wellner, Jon. Stat 580 Lecture Notes, Chapter 5: Bayes Method and Elementary Decision Theory.
Retrieved from https://www.stat.washington.edu/jaw/COURSES/580s/581/LECTNOTES/ch5.pdf on February 18, 2018

***
원본 : [Admissible Decision Rule: Definition](https://www.statisticshowto.com/admissible-decision-rule/)