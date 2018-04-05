How to minimize cost

-Gradient decent algorithm
cost함수를 최소화하는 알고리즘이다.
다양한 최소화 문제에 사용되며 주어진 cost함수(Cost(W,b))에서 값이 최소가 되는 W, b를 찾아낸다.
함수가 cost(w1, w2, w3 ...)일 때도 사용 가능하다.

Lecture 02에서 구한 cost함수는 2차함수의 그래프를 보이고, 따라서 최소값이 존재한다.
또한 cost함수를 미분하면(Wx(i)-y(i))x(i) m개의 평균)임의의 값을 대입했을 때 그 값에 대응하는 그래프의 기울기를 구할 수 있고
그 기울기에 따라 값을 조금씩 바꿔서 대입하여 최소값을 구한다.