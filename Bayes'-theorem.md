## Bayes' theorem

Prior(사전확률), Likelihood(가능도, 우도), Posterior(사후확률) 을 이해하기 위해서는 Bayes' theorem(베이즈 정리)와 Bayesian inference(베이즈 추론)를 이해하여야 한다.

### 정의
* Bayes' theorem(베이즈 정리)는 두 확률 변수의 사전 확률과 사후 확률 사이의 관계를 나타내는 정리이다.
* 베이즈 정리를 이용하여 Prior(사전확률)로부터 Posterior(사후확률)을 구할 수 있음.

* 확률공간 ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/5b4bf96c46183e4510816275ba2ce93563bbdf11)에서 ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/3369b1e5f363218119052630bde92bb9896c3b93)가 측정 가능한 집합이라고 하고, ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/fdcf739d6ac68eee16a24d0f07fc73c7c299dbc7)이라고 하면, 베이즈 정리에 따라 다음이 성립한다. <br/><br/>
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/a78fd5590d6d984dbd14ae1cc47b5d5da8575bc6)
<hr/>

### 해석
* ![Prior-A](https://wikimedia.org/api/rest_v1/media/math/render/svg/73acce4b7989bbfd543e36d2be5f6e433a9bbaf4)는 ![A](https://wikimedia.org/api/rest_v1/media/math/render/svg/7daff47fa58cdfd29dc333def748ff5fa4c923e3)의 Prior(사전 확률, 아직 사건 ![B](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a)에 관한 어떠한 정보도 알지 못하는 것을 의미).
* ![Posterior](https://wikimedia.org/api/rest_v1/media/math/render/svg/89c0ad9ef5f96608454db55ddbd340305e8bc811)는 ![B](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a)의 값이 주어진 경우에 대한 ![A](https://wikimedia.org/api/rest_v1/media/math/render/svg/7daff47fa58cdfd29dc333def748ff5fa4c923e3)의 Posterior(사후 확률).
* ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/931b9e93f530d0038c3a8aedc968e02844ca4461)는 ![A](https://wikimedia.org/api/rest_v1/media/math/render/svg/7daff47fa58cdfd29dc333def748ff5fa4c923e3)가 주어졌을 때 ![B](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a)의 조건부 확률.
* ![Likelihood](https://wikimedia.org/api/rest_v1/media/math/render/svg/6bdd805beef03cc681bcbd13706fc29eec53eead)는 ![B](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a)가 주어졌을 때 ![A](https://wikimedia.org/api/rest_v1/media/math/render/svg/7daff47fa58cdfd29dc333def748ff5fa4c923e3)의 Likelihood(가능도, 우도).
* ![Prior-B](https://wikimedia.org/api/rest_v1/media/math/render/svg/6f5373723bea294e4778e426e82a2b4fb995976f)는 ![B](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a)의 사전 확률이며, 정규화 상수의 역할을 함. ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/cabe64b5b5b0f6095b9ee54d13410eba8f802915)를 이용하여 계산.

* 위에서 ![A](https://wikimedia.org/api/rest_v1/media/math/render/svg/7daff47fa58cdfd29dc333def748ff5fa4c923e3)는 불확실성을 계산해야 하는 대상이며, ![B](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a)는 관측하여 값을 알아낼 수 있는 대상으로 생각한다면,
* ![A](https://wikimedia.org/api/rest_v1/media/math/render/svg/7daff47fa58cdfd29dc333def748ff5fa4c923e3)의 확률은 ![B](https://wikimedia.org/api/rest_v1/media/math/render/svg/47136aad860d145f75f3eed3022df827cee94d7a)가 관측된 후 ![P(A)](https://wikimedia.org/api/rest_v1/media/math/render/svg/4f264d19e21604793c6dc54f8044df454db82744)에서 ![P(A|B)](https://wikimedia.org/api/rest_v1/media/math/render/svg/2133a4f7790e55022dcc8e9f889dfffe4b177c5e)로 변화하며, 베이즈 정리는 이 때의 변화를 계산하는 방법을 제공한다.
<hr/>

### Bayesian inference (베이즈 추론)
* 추론 대상의 사전 확률과 추가적인 정보를 통해 해당 대상의 사후 확률을 추론하는 방법.
* 베이즈 추론은 베이즈 확률론을 기반으로 하며, 이는 추론하는 대상을 확률변수로 보아 그 변수의 확률분포를 추정하는 것을 의미.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/a9deb72fb98d404146f831e7ba2aa03100cbfc8e)

* 데이터 y, 파라미터 ![theta](https://wikimedia.org/api/rest_v1/media/math/render/svg/6e5ab2664b422d53eb0c7df3b87e1360d75ad9af)인 경우 Prior, Likelihood, Posterior, Evidence
![](http://slideplayer.com/slide/4865099/15/images/7/Bayes%E2%80%99+Theorem+Given+data+y+and+parameters+%EF%81%B1,+the+conditional+probabilities+are:+Eliminating+p(y,%EF%81%B1)+gives+Bayes%E2%80%99+rule:.jpg)
