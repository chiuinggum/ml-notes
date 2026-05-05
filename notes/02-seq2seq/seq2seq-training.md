### Seq2seq training：用 token-level cross-entropy 訓練模型產生正確 sequence

> Seq2seq training 通常在 decoder 的每個 output position 上計算 loss，但 backpropagation 會更新整個 encoder-decoder model，包括 encoder、decoder，以及 attention / cross-attention 相關參數。

- 訓練流程：
  1.  Encoder 讀取 input sequence，產生 encoder representations。

  2.  Decoder 根據 encoder representations 和目前已知的 target prefix，預測下一個 token。

  3.  Decoder 每一步輸出一個 vocabulary 上的 probability distribution。

  4.  使用 cross-entropy 比較模型輸出的 distribution 和正確 token label。

  5.  將所有 output positions 的 loss 加總或平均，得到整個 sequence 的 training loss。

  6.  透過 backpropagation 更新模型參數。

- 訓練目標：
  - 讓模型輸出的機率分布接近正確 token 的 one-hot label。

  - 常用 loss function 是 cross-entropy。

- 若目標輸出 sequence 是：

  $$
  (y_1,\dots,y_n)
  $$

  訓練 AR decoder 時通常輸入：

  $$
  (\text{BOS}, y_1,\dots,y_{n-1})
  $$

  並學習輸出：

  $$
  (y_1,\dots,y_n,\text{EOS})
  $$

- Teacher forcing：
  - 訓練 AR decoder 時，把正確答案 token 當作下一步的輸入。

  - 優點：訓練更穩定，收斂較快。

  - 問題：訓練時 decoder 看到的是正確前文，但測試時 decoder 看到的是自己生成的前文。

- Exposure bias：
  - Teacher forcing 造成訓練階段和測試階段的輸入分布不同。

  - 測試時如果前面產生錯誤，後面可能因為錯誤輸入而繼續偏離。

- Scheduled sampling：
  - 訓練過程中逐漸減少 teacher forcing。

  - 讓 decoder 有時使用正確 token，有時使用模型自己產生的 token。

  - 目標是降低訓練和測試之間的落差。
