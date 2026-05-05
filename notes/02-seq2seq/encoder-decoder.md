### Encoder：讀 input sequence，產生 representation

- Input：一排 token / feature vectors

- Output：一排 representations

- Encoder 可以用 RNN、CNN、self-attention實作。

### Decoder：根據 representation 產生 output sequence

- Decoder 通常逐步產生 output tokens。
  - Token 不一定是完整單字或中文字。可以是 character 或是 word，現代模型常用 subword tokens。

- 根據產生 output sequence 的方式不同，decoder 分成兩種：
  - [Autoregressive decoder, AR decoder](/notes/02-seq2seq/ar-decoder.md)：依序產生 output tokens。

  - [Non-autoregressive decoder, NAR decoder](/notes/02-seq2seq/nar-decoder.md)：一次平行產生多個 output tokens。
