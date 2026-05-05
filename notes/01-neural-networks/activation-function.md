### Activation function：讓模型可以表示非線性關係

> 如果只有線性轉換，不管疊幾層，本質上仍然只是線性模型。\
> Activation function 的作用是加入非線性，讓模型能表示更複雜的函式。

- **++Sigmoid activation++**：

  $$
  a = \sigma(r)=\frac{1}{1+\exp(-r)}
  $$
  - 輸出範圍在 $(0,1)$

  - 可以把輸入壓縮成類似「程度」或「機率」的值

- **++ReLU activation++**：

  $$
  a = \max(0,r)
  $$
  - 如果 $r<0$，輸出 $0$

  - 如果 $r>0$，輸出 $r$

  - ReLU 會產生 piecewise linear 的非線性形狀

- Hard sigmoid：
  - Hard sigmoid 可以看成 sigmoid 的 piecewise linear 近似。

  - 它用較簡單的線性片段模仿 sigmoid 的 S 型形狀。

- 為什麼 activation function 重要：
  - Linear model 只能表示線性關係。

  - 加入非線性 activation 後，模型可以組合出更複雜的曲線
