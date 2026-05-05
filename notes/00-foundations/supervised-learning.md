### Supervised learning：調整模型參數，讓輸出更接近標準答案

> Supervised learning 的 training data 包含輸入和對應的標準答案，因此模型可以透過比較自己的輸出和標準答案之間的差距來學習。

1. [Model / hypothesis space](/notes/00-foundations/model-space.md)：根據問題特性與 domain knowledge，選擇一類可能適合的模型。這等於限制機器只能在某一類函式中尋找答案。
   - 常見的 model family 包含 linear model、decision tree、neural network 等；不同 model family 會形成不同的 hypothesis space。

2. 提供輸入和對應的標準答案，讓模型知道什麼樣的 input 應該對應到什麼樣的 output。
   - Prediction / forward pass：把 input 丟進目前的模型，得到模型目前產生的 output。

   - **[Loss function / objective function](/notes/00-foundations/loss-function.md)**：衡量目前模型的 output 和標準答案差多少，我們希望差距越小越好。

   - **[Optimization](/notes/00-foundations/gradient-descent.md)**：根據 loss 調整模型參數，讓下一次的 prediction 更接近標準答案。

> Training loop：重複 prediction、loss computation 和 optimization，讓模型逐漸在 training data 上做得更好。
