**Model Space：根據問題特性與 domain knowledge，選擇一類可能適合的函式形式**

- 以線性模型為例：假設輸入和輸出之間可以用線性關係描述
  - 單一 feature： $\hat y = b + w_1x_1$
    - $\hat y$：模型目前預測的輸出

    - $x_1$：已知的輸入特徵，稱為 feature

    - $b, w_1$：模型參數，會透過 training data 學出來
      - $b$：bias / intercept，控制整條線上下平移

      - $w_1$：weight，控制 feature $x_1$ 對預測結果的影響大小

  - 多個 features：$\hat y = b + w_1x_1 + w_2x_2 + \cdots + w_dx_d = b + \mathbf{w}^\top \mathbf{x}$
    - $x_1,\dots,x_d$ 是不同 features，$w_1,\dots,w_d$ 是對應的 weights

    - $\mathbf{x} = [x_1,\dots,x_d]^\top$，$\mathbf{w} = [w_1,\dots,w_d]^\top$

    - training 的目標就是找出合適的 $b, w_1, \dots, w_d$

* Model space：在某個 model family 下，所有可能被選到的函式集合
  - 例：在線性模型中，改變 $b$ 和 $w$ 可以得到很多不同的直線或超平面。這些所有可能的線性函式，就是這個模型的 hypothesis space

* 選擇 model space 的意義：不讓模型在所有可能函式中隨便找答案，而是先限制它只能在某一類函式中找。
  - 例：如果選擇 linear model，模型就只能學線性關係。
    - 如果真實資料關係接近線性，這個限制可以讓學習更穩定

    - 如果真實資料關係很複雜，linear model 可能無法表達，容易 underfitting

* Model bias：模型形式本身帶來的假設與限制
  - Linear model 的 model bias：輸入 feature 對輸出的影響大致是線性的

  - 這種 bias 可以幫助模型不要亂學，但也可能讓模型無法表示真正需要的複雜關係

- 如果資料關係不是線性的，可以選擇更有表達能力的 model family，例如 [neural network](/notes/01-neural-networks/)。
