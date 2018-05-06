Learning rate가 너무 크면 cost가 오히려 커지는 overshooting이 발생할 수 있으며
반대로 너무 작으면 cost가 충분히 작아지지 않을 수 있다.(최소값이 아닌 local minimum이 구해진다.)

x의 값이 여러개일 때 특정 x항목의 차이가 크다면 정규화를 해주어야 한다.
Standardization in python : x_std[:,0] = (x[:, 0]-x[:, 0].mean())/x[:,0].std()

overfitting : training set 에 너무 맞게 만들어지면 실제 data에서는 틀릴 수 있다.
solution : 더 많은 training data, feature의 개수 줄이기, regulation.
regulation : weight의 값을 너무 크게 만들지 않기.
code : l2reg=0.001*tf.reduce_sum(tf.squarae(W))
여기서 상수 0.001은 람다이다.

data를 training set 과 test data set으로 나누어서 사용.
trainingset으로 학습 후 test data set으로 비교해볼 수 있다.
구조 : Training set | validation set | Test set
validation : learning rate와 lamda값을 조절하기 위한 set이다.
training set으로 학습, validation으로 상수값 조절, test로 시험

online learning : data set이 너무 많을 때 나누어서 각각의 결과를 model에 저장하여 추가로 학습하는 것.