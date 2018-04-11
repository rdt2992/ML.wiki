Binary classification은 스팸 메일이나 페이스북 타임라인처럼 0또는 1로 분류하는 것이다.
Linear regression은 입력 값에 따라 0보다 작거나 1보다 훨신 더 큰 수가 나올 수 있어 적합하지 않다.
어떤 값을 넣어도 0과 1사이의 수가 나오는 함수는 시그모이드 함수가 있다.
g(z) = 1/(1+e^-z)
따라서 Hypothesis H(x) = 1/(1+e^-(xW)) 로 나타낼 수 있다.

이 Hypothesis를 이용해 cost함수를 만들어 그래프를 그리면 그래프가 울퉁불퉁한 모양이 돠어 gradient descent algorithm으로는
최소값이 아닌 극소값을 찾게 된다. 따라서 cost함수의 변형이 필요하다.
Cost(w) 는 각 hypothesis들의 평균이므로 c(H(x), y)의 합을 m으로 나눈 값인데
여기서 c(H(x), y)를 y=1일때는 -log(H(x))로, y=0일때는 -log(1-H(x))로 나타낸다.
이 식에서는 y=1일 때 x도 1이면 c는0으로, x가 틀리면 c는 무한으로 발산한다.
c(H(x), y) = -ylog(H(x))-(1-y)log(1-H(x))로 나타낼 수 있다.
cost(w) = -1/m시그마(-ylog(H(x))-(1-y)log(1-H(x))) 가 cost function이 되고, 이는 그래프로 그리면 2차함수와 같은 그래프가 된다.
따라서 gradient descent algorithm을 적용할 수 있다.