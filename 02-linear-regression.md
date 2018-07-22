Regression 이란?

- Training : 학습데이터로 모델을 만드는 것
x/y 관계에 대한 함수 수업도 필요할 듯

트레이닝 데이터를 그래프에 표현해보면

- Regression이란? 가설을 세우는것
Linear Regression : 리그레이션의 가설이 선형적일때
(Regression : x와 y의 관계를 추정하기 위해 만든 식)

- ### 즉 H(x) = Wx+b

그래프 위에 있는 점을 최대한 많이 통과하는 함수를 추정한다!

- Cost function : 우리가 추정한 그래프가 얼마나 실제 데이터와 차이가 있는지?

H(x) - y 로 하면? 차이가 +일수도 -일수도 있음
그래서 제곱한다

- ### cost function = 1/m sigma (H(x^(i))-y^(i))^2

위의 식을 설명해줘야 함 (말로 풀어줘야 함)

즉 cost function 은 cost(W,b) 의 함수가 된다
(H(x) 가 W b로 이루어져 있으므로)

우리는 cost function 의 값을 최소화 하는 W와 b의 값을 찾는것이 목표