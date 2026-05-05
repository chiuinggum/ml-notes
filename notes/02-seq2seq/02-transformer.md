### Transformer：以 self-attention 為核心的 NN 架構

> 原始 Transformer 是 encoder-decoder 架構，常用於 seq2seq 任務。\
> 但現代 Transformer 也可以只保留 encoder 或只保留 decoder。

- Encoder-decoder architecture
  - Transformer encoder：用 self-attention 產生 contextualized input representations

  - Transformer decoder：用 masked self-attention 和 cross-attention 逐步產生 output sequence

  - e.g. original Transformer, T5

- Encoder-only transformer：常用於理解型任務
  - e.g. BERT

- Decoder-only transformer：常用於生成型任務
  - e.g. GPT

### Transformer encoder：用 self-attention 產生 contextualized input representations

- Encoder input：
  - 輸入一串 token embeddings。

  - 在進入 encoder 前，通常會加入 positional encoding，讓模型知道 token 的順序位置。

- Encoder output：
  - 輸出一串 representations。

  - 通常 input sequence length 和 output sequence length 相同。

  - 但每個 output representation 已經包含上下文資訊。

- Encoder 由多層 encoder blocks 堆疊而成。一個 Transformer encoder block 通常包含：
  1.  Multi-head self-attention：每個 token 可以參考同一段 input sequence 中的其他 tokens。

  2.  Add & Norm
      - Add：把 self-attention 的輸出加上原本的輸入，稱為 residual connection。

      - Norm：做 layer normalization。

  3.  Position-wise feed-forward network, FFN
      - 對每個 token position 分別套用同一個 MLP / fully connected network。

      - 不直接混合不同 token 位置的資訊；位置之間的資訊交換主要由 self-attention 負責。

  4.  Add & Norm

### Transformer decoder：用 masked self-attention 和 cross-attention 逐步產生 output sequence

- Decoder input：
  - 訓練時，decoder 通常接收 shifted target sequence。

  - 例如目標是 $(y_1, y_2, \dots, y_n)$，decoder input 可以是 $(\text{BOS}, y_1, \dots, y_{n-1})$。

  - 在進入 decoder 前，也會加入 positional encoding。

- Decoder output：
  - Decoder 會對每個 position 輸出一個 hidden representation。

  - 最後經過 linear projection 和 softmax，得到 vocabulary 上的機率分布。

- 一個 Transformer decoder block 通常包含：
  1.  Masked multi-head self-attention
      - Decoder tokens 只能參考自己和前面的 tokens。

      - 不能參考未來 tokens，否則訓練時會偷看答案。

      - 在 inference / testing 時，decoder 本來就是一個 token 一個 token 產生。

  2.  Add & Norm

  3.  Cross-attention：decoder 參考 encoder outputs。
      - Query 來自 decoder hidden states。

      - Key 和 value 來自 encoder outputs。

  4.  Add & Norm

  5.  Position-wise feed-forward network, FFN
      - 對每個 output position 分別套用同一個 MLP。

  6.  Add & Norm
