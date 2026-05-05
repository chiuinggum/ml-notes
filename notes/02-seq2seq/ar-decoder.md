### Autoregressive decoder, AR decoder：依序產生 output tokens。

> 在第 $t$ 步，模型根據 encoder outputs 和目前已產生的 tokens 預測下一個 token

- 流程：
  1.  輸入 BOS / BEGIN，表示 sequence 開始。

  2.  經過 AR decoder 和 softmax，輸出下一個 token 的機率分布：
      - 輸出向量中的所有值可以視為一個機率分布，加總為 $1$。

      - 輸出機率分布的維度等於 vocabulary size。

      - Vocabulary 是模型所有可能輸出 token 的集合，通常包含：
        - 一般 tokens

        - 特殊 tokens，例如 BOS、EOS、PAD

  3.  從機率分布中選出下一個 token，例如用 argmax (greedy decoding) 或 beam search。

  4.  把剛剛輸出的 token 接到目前已生成的 sequence 後面，作為下一步 decoder 的輸入。

  5.  重複以上步驟，直到產生 EOS / END。

- 缺點：
  - 不能完全平行生成，速度較慢。

  - 可能產生 error propagation：如果前面某一步輸出錯了，錯誤 token 會成為後面步驟的輸入。後面的預測可能因此繼續偏離正確答案。
