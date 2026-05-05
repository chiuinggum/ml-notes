### Loss function：把 prediction 和 label 的差距轉成一個可以被 optimization 最小化的數字

> Loss 的輸出是一個純量，代表目前模型的錯誤程度，我們希望這個數字越小越好。

> Objective function 是 optimization 真正要最佳化的目標。它可以被設計成要最大化，也可以被設計成要最小化。在 supervised learning 中，我們通常把 objective 寫成 average loss，所以目標是最小化它。

- 以線性模型為例
  - 單一 feature：$\hat y = b + wx$：loss 可以寫成 $L(b,w)$

  - 多個 features：$\hat y = b + \mathbf{w}^\top \mathbf{x}$：Loss 可以寫成：$L(b, \mathbf{w})$

- 對整個 training data 來說，optimization 通常不只看單筆資料，而是最小化所有 training examples 的平均 loss。
  - $\ell(\hat y_n, y_n)$ 是第 $n$ 筆資料的 loss

  - $L(b,\mathbf{w})=\frac{1}{N}\sum_{n=1}^{N}\ell(\hat y_n, y_n)$ 是整個 training data 上的平均 loss

- 不同任務會選擇不同的 loss function：
  - Mean Absolute Error, MAE：$\ell(\hat y, y)=|\hat y-y|$

  - Mean Squared Error, MSE：$\ell(\hat y, y)=(\hat y-y)^2$

  - Cross-entropy：若模型輸出的是各類別的 probability distribution，而 label 也可以表示成目標分布，常會使用 cross-entropy。它衡量的是模型給出的機率分布和真實答案分布有多不一致。

- 不論模型是 linear model 還是 neural network，只要模型有參數，就可以把 loss 寫成參數的函式。
  - Linear model：$L(b,\mathbf{w})$

  - [Neural network](/notes/01-neural-networks/nerual-network.md)：$L(\theta)$，其中 $\theta$ 包含所有 weights 和 biases
