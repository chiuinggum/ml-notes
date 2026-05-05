### Attention：選擇性參考其他位置資訊的機制

- [Self-attention：同一段 sequence 內部彼此參考，讓每個 token 的 representation 融合上下文資訊。](#self-attention同一段-sequence-內部彼此參考讓每個-token-的-representation-融合上下文資訊)
  - 例：encoder 裡的 input tokens 彼此參考。

- Cross-attention：decoder 參考 encoder 的輸出

- Guided attention：訓練時透過額外 loss 或 mask，引導 attention matrix 符合任務預期的對應關係。
  - 常見於語音辨識或語音合成等輸入輸出大致具有對應關係的任務。

  - 例：前面的語音片段通常對應前面的文字，後面的語音片段通常對應後面的文字。

### Self-attention：同一段 sequence 內部彼此參考，讓每個 token 的 representation 融合上下文資訊。

- 輸入一串 token representations：$a^1, a^2, \dots, a^L$\
   輸出一串新的 contextual representations：$b^1, b^2, \dots, b^L$

- 輸出的 $b^i$ 不只包含原本 $a^i$ 的資訊，也融合了其他 tokens 的上下文資訊。

- 對每個位置 $i$，self-attention 會做三件事：
  1.  判斷第 $i$ 個 token 和每個 tokens 的相關程度。

  2.  把相關程度轉成 attention weights。

  3.  根據 attention weights，對所有 tokens 的 value vectors 做加權平均。

- Self-attention 的用途：
  - 在 encoder 中：讓 input tokens 彼此參考。

  - 在 decoder 中：讓已生成的 output tokens 彼此參考。

  - 在 decoder 中通常會使用 masked self-attention，避免生成時偷看未來 tokens。

### Query / Key / Value：self-attention 的計算流程

> Self-attention 會把每個 token representation 轉成 query、key、value，分別用來查詢、被匹配、以及提供實際資訊。

1. 對每個輸入向量 $a^i$，模型會產生三個向量：

   $$
   q^i = W^q a^i
   $$

   $$
   k^i = W^k a^i
   $$

   $$
   v^i = W^v a^i
   $$
   - $q^i$：query，第 $i$ 個 token 用來查詢其他 tokens 的向量

   - $k^i$：key，第 $i$ 個 token 用來被其他 query 比較的向量

   - $v^i$：value，第 $i$ 個 token 實際提供的資訊

   - $W^q, W^k, W^v$：learnable parameters

2. 對第 $i$ 個 token 來說，它會用自己的 query $q^i$ 去和每個 token 的 key $k^j$ 比較：

   $$
   s_{ij} = (q^i)^\top k^j=q^i \cdot k^j
   $$
   - $s_{ij}$ 是 attention score。

   - 分數越高，代表第 $i$ 個 token 越注意第 $j$ 個 token。

3. 用 softmax 把 scores 轉成 attention weights：

   $$
   \alpha_{ij} =
   \frac{\exp(s_{ij})}
   {\displaystyle\sum_{l=1}^{L}\exp(s_{il})}
   $$
   - 對固定的 $i$ 來說，所有 $\alpha_{ij}$ 加總為 $1$。

4. 對 value vectors 做加權平均，得到第 $i$ 個 output representation：

   $$
   b^i = \sum_{j=1}^{L}\alpha_{ij}v^j
   $$

### Self-attention 的矩陣表示：一次平行計算所有 tokens 的 output representations

> Self-attention 不需要一個 token 一個 token 依序計算，而是可以用矩陣乘法平行算出所有 tokens 的 outputs。

- 假設 input matrix 是：

  $$
  X \in \mathbb{R}^{L \times d}
  $$
  - $L$：sequence length

  - $d$：每個 token representation 的維度

  - 每一列代表一個 token representation

1. 先計算 $Q,K,V$：

   $$
   Q = XW^Q
   $$

   $$
   K = XW^K
   $$

   $$
   V = XW^V
   $$

2. 計算 attention scores：

   $$
   S = QK^\top
   $$
   - $S \in \mathbb{R}^{L \times L}$

   - $S_{ij}$ 表示第 $i$ 個 token 對第 $j$ 個 token 的 attention score。

   Transformer 中通常使用 scaled dot-product attention：

   $$
   S = \frac{QK^\top}{\sqrt{d_k}}
   $$
   - $d_k$ 是 key/query 的維度。

   - 除以 $\sqrt{d_k}$ 可以避免 dot product 數值過大，使 softmax 更穩定。

3. 對每一列做 softmax，得到 attention weights：

   $$
   A = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)
   $$
   - $A_{ij}$ 表示第 $i$ 個 token 對第 $j$ 個 token 的注意力權重。

   - 每一列加總為 $1$。

4. 最後加權 value vectors：

   $$
   O = AV
   $$
   - $O \in \mathbb{R}^{L \times d_v}$

   - 每一列是對應 token 的新 representation。

- 計算複雜度：
  - Attention matrix 大小是 $L \times L$。

  - 因此 self-attention 對 sequence length 的計算與記憶體成本通常是 $O(L^2)$。

### Multi-head self-attention：用多組 attention heads 學不同關係

> Multi-head self-attention 不是只做一次 self-attention，而是用多組不同的 $W^Q,W^K,W^V$，讓模型從不同 representation subspaces 學習不同關係。

- Single-head self-attention：
  - 只產生一組 $Q,K,V$。

  - 只計算一組 attention pattern。

- Multi-head self-attention：
  - 產生多組 $Q,K,V$。

  - 每一組稱為一個 attention head。

  - 不同 heads 可以學到不同類型的關係。

- 例
  - 某個 head 可能關注語法關係。

  - 某個 head 可能關注長距離依賴。

  - 某個 head 可能關注局部相鄰 token。

- 最後，多個 heads 的輸出會被合併，再通過線性轉換，形成最終輸出。

### Positional encoding：把 token 的位置資訊加入 self-attention 的機制

- 如果沒有 positional encoding：
  - Self-attention 可以知道 tokens 的內容，但不知道 token 出現在第幾個位置。

  - 模型本身不會自然區分「同樣的 token 出現在不同位置」的差異。

- Positional encoding 的做法：
  - 為每個位置產生一個 positional vector。

  - 將 positional vector 加到 token embedding 上：

    $$
    x^i = a^i + e^i
    $$
    - $a^i$：第 $i$ 個 token 的 embedding

    - $e^i$：第 $i$ 個位置的 positional vector

    - $x^i$：加入位置資訊後的 input representation

- 常見位置資訊設計：
  - Fixed sinusoidal positional encoding

  - Learnable positional embedding

  - Relative positional encoding

### Self-attention vs RNN / CNN：不同 sequence 或 spatial data 建模方式的差異

- Self-attention vs RNN：
  - RNN 通常按順序處理 tokens，因此較難完全平行化。

  - Self-attention 可以讓所有 tokens 同時彼此參考，因此較容易平行計算。

  - RNN 對遠距離依賴通常較難處理。

  - Self-attention 可以直接計算任意兩個 tokens 之間的關係。

- Self-attention vs CNN：
  - CNN 通常先看 local receptive field。

  - Self-attention 可以直接讓每個位置參考所有位置。

  - CNN 有較強的 locality inductive bias，因此在資料較少時可能更穩定。

  - Self-attention 彈性較高，但通常需要更多資料、regularization 或好的架構設計。

- 對 image 來說：
  - CNN 把影像當成 grid，透過 convolution 擷取局部 pattern。

  - Vision Transformer 把影像切成 patches，把 patches 當成 sequence，再用 self-attention 建模 patch 之間的關係。
