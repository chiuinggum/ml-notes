### Non-autoregressive decoder, NAR decoder：一次平行產生多個 output tokens。

- 流程：
  1.  決定輸出長度
      - 使用 length predictor / classifier：
        - 輸入可以是 encoder input 或 encoder outputs。

        - 輸出是 decoder 應該產生的 sequence length。

      - 給一個足夠大的最大長度：
        - Decoder 先輸出多個 tokens。

        - 之後忽略 EOS 後面的 tokens，或用其他方式裁切輸出。

  2.  經過 NAR decoder 和 softmax，對每個 output position 輸出一個機率分布。

  3.  對每個位置選出 token。

  4.  取全部輸出，或丟棄 EOS 後面的 tokens。

- 優點：
  - 可以平行計算，生成速度通常比 AR decoder 快。

  - 輸出長度比較容易被控制，因為模型可以先指定或預測 output length。

- 缺點：
  - 通常比 AR decoder 更難訓練。

  - 對於有多種合理答案的任務，NAR decoder 容易遇到 multi-modality problem。
