### Neural network：用多個 neurons 組成更有表達能力的函式

> Neural network 透過多個 neurons，把「線性轉換 + 非線性 activation function」組合出更複雜的函式。

- Neuron / hidden unit：neural network 中的基本計算單元

  $$
  a = \sigma(b + \mathbf{w}^\top \mathbf{x})
  $$
  - 一個 neuron 會先對 input 做 weighted sum：$r = b + \mathbf{w}^\top \mathbf{x}$
    - $\mathbf{x}$：input feature vector

    - $\mathbf{w}$：weights，控制每個 feature 對結果的影響

    - $b$：bias，控制整體偏移

    - $r$：pre-activation value，也就是 activation function 之前的值

  - 再通過 activation function 得到輸出：$a = \sigma(r)$
    - $\sigma$：activation function，例如 sigmoid 或 ReLU

    - $a$：neuron 的 output / activation

* Perceptron：早期的人工神經元模型
  - Perceptron 也會先計算 weighted sum：

    $$
    r = b + \mathbf{w}^\top \mathbf{x}
    $$

  - 但它通常使用 step function，輸出是離散的 $0$ 或 $1$：

    $$
    \hat y =
    \begin{cases}
    1, & r \ge 0 \\
    0, & r < 0
    \end{cases}
    $$

  - 因此 perceptron 可以看成一種比較早期、比較簡單的 neuron，常用來說明 binary classification。

- One-hidden-layer neural network 可以看成很多個 neurons 並排在同一層：

  $$
  \hat y
  = b + \mathbf{c}^\top \sigma(\boldsymbol{\beta} + W\mathbf{x})
  =b + \mathbf{c}^\top a
  $$
  - 對 input 做多組線性轉換：$\mathbf{r} = \boldsymbol{\beta} + W\mathbf{x}$
    - $\mathbf{x}$：input feature vector

    - $W$：input 到 hidden units 的 weights

    - $\boldsymbol{\beta}$：hidden units 的 biases

    - $\mathbf{r}$：每個 hidden unit 的 pre-activation value

  - 通過 [activation function](/notes/01-neural-networks/activation-function.md)：$\mathbf{a} = \sigma(\mathbf{r})$
    - $\sigma$：activation function，例如 sigmoid 或 ReLU

    - $\mathbf{a}$：hidden units 的 outputs / activations

  - 把 hidden units 組合成輸出：$\hat y = b + \mathbf{c}^\top \mathbf{a}$
    - $\mathbf{c}$：hidden units 到 output 的 weights

    - $b$：output bias

- Neural network 的 model space 比 linear model 更大，因為它可以透過多個 hidden units 和 non-linear activation functions 表示更複雜的函式。

- Model space 變大也代表模型更容易 overfitting。
