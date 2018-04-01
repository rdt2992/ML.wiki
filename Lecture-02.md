Linear regression : training을 통해 선형 모델을 만든다. training data와 H(x) = Wx + b꼴의 가설을 비교하여 가장 cost가 낮은 것을 찾는다.

Cost(Loss) function : 가설과 실제 데이터를 비교하는 함수이다. (H(x) - y)^2   (H(x) : 가설, y : 실제 데이터)

Cost(W, b) 는 각 점들의 cost들을 구해서 제곱하여 양수로 만든 후 다 더하고 데이터의 개수로 나누어 평균을 구해준 값이다.