### Gradient descent：沿著 loss 下降最快的方向更新參數

> Gradient descent 是一種 optimization 方法，用來尋找能讓 loss 變小的參數。

- Gradient descent 的核心想法：先隨機初始化參數，然後反覆根據 loss 對參數的 gradient 更新參數。

* Gradient descent 會重複更新參數，直到符合停止條件，例如：
  - 達到預先設定的最大迭代次數。

  - loss 的下降幅度變得很小。

  - gradient 的大小變得很小。

* 以線性模型為例，optimization 的目標可以寫成：$\displaystyle (b^*,\mathbf{w}^*)=\arg\min_{b,\mathbf{w}} L(b,\mathbf{w})$
  - 單一參數的情況，例如只有 $w$：

    $$
    w^{t+1}=w^t-\eta \frac{dL}{dw}\bigg|_{w=w^t}
    $$
    - $w^t$ 是第 $t$ 次更新前的參數值。

    - $\frac{dL}{dw}$ 表示 loss 對 $w$ 的斜率。

    - 如果斜率為正，代表往右會讓 loss 增加，因此要往左更新。\
       如果斜率為負，代表往右會讓 loss 降低，因此要往右更新。

    - $\eta$ 是 learning rate，決定每次更新的步伐大小。Learning rate 是人為設定的 hyperparameter。

  - 多個參數的情況，例如 $b$ 和 $w$：

    $$
    b^{t+1}=b^t-\eta \frac{\partial L}{\partial b}\bigg|_{b=b^t,w=w^t}
    $$

    $$
    w^{t+1}=w^t-\eta \frac{\partial L}{\partial w}\bigg|_{b=b^t,w=w^t}
    $$

    對多個參數來說，每個參數都根據 loss 對自己的 partial derivative 更新。這些更新通常使用同一輪的舊參數值一起計算，再同時更新。

- 更一般地，可以把模型中所有需要被學習的參數寫成一個 vector $\theta$
  - Optimization 的目標是找到一組最好的參數 $\theta^*$，使得 loss 最小：$\theta^*=\arg\min_{\theta} L(\theta)$

  - 更新參數方式：$\theta^{t+1}=\theta^t-\eta \nabla_{\theta}L(\theta^t)$

    其中 $\nabla_{\theta}L(\theta^t)$ 是 loss 對所有參數的 gradient vector，指出讓 loss 上升最快的方向。因此 gradient descent 會往它的反方向走，讓 loss 下降。

* Gradient descent 不一定保證找到 global minimum。
  - 如果 objective 是 convex，例如線性回歸搭配 MSE，local minimum 通常也是 global minimum。

  - 如果 objective 是 non-convex，例如 neural networks，可能遇到 local minimum、saddle point 或 plateau，因此最後找到的不一定是全域最佳解。

### Mini-batch training：每次只用一小部分資料估計 gradient 來更新參數

> Full-batch gradient descent 每次用全部 training data 計算 loss 和 gradient；mini-batch training 則每次只用一個 batch 估計 gradient，實作上更有效率。

- 假設 training data 有 $N$ 筆。

- Full training loss：$\displaystyle L(\theta)=\frac{1}{N}\sum_{n=1}^{N}\ell(\hat y_n,y_n)$

- Mini-batch loss：$\displaystyle L^{(i)}(\theta)=\frac{1}{|\mathcal{B}_i|}\sum_{n\in \mathcal{B}_i}\ell(\hat y_n,y_n)$
  - $\mathcal{B}_i$ 是第 $i$ 個 batch

  - $|\mathcal{B}_i|$ 是 batch size

- 實作上，每次 update 通常只用一個 batch：$\theta^{t+1}=\theta^t-\eta\nabla_\theta L^{(i)}(\theta^t)$

- 一次 Update：做一次 forward pass、loss computation、backward pass，並更新一次參數。

- 一個 Epoch：模型完整看過一次全部 training data。

- 例：如果 $N=1000$，batch size = 10，則一個 epoch 會有：1000 / 10 = 100 次 updates。
