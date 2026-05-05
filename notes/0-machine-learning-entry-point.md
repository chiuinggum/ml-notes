### 機器學習類似於「找到一個函式」，讓它幫我們完成想做的任務。因為這個函式通常太複雜，人類很難直接寫出明確規則，所以需要依賴機器從資料中找出這個函式

> 機器學習的目標不是記住訓練資料，而是希望這個函式在沒看過的新資料上也能做得好。

- 根據資料類型的不同，有不同的[學習方式](#學習方式可以根據訓練資料是否有標準答案來分類)

- 函式的輸出型態不同，會形成[不同類型的機器學習任務](#學習任務可以根據函式的輸出型態來區分)

### 「學習方式」可以根據訓練資料是否有標準答案來分類

- **Supervised learning**：訓練資料包含 input 和對應的標準答案，模型學習讓自己的 output 接近標準答案。

- **Unsupervised learning**：訓練資料沒有標準答案，模型要從資料本身找出結構，例如分群、壓縮表示或資料分布。

- **Semi-supervised learning**：訓練資料中只有一部分有標準答案，模型同時利用少量 labeled data 和大量 unlabeled data 學習。

- **Self-supervised learning**：資料沒有人工標準答案，但模型會從資料本身自動設計訓練任務，例如遮住文字再預測被遮住的部分。

### 「學習任務」可以根據函式的輸出型態來區分

- Regression：函式輸出一個連續數值，例如根據氣象資料預測氣溫。

- Classification：函式輸出給定選項中的其中一類，也就是做選擇，例如判斷一封 email 是否為垃圾郵件。
  - Binary classification：只有兩個選項，例如 yes / no、spam / not spam。

  - Multi-class classification：有多個選項，例如判斷一張圖片中的物體是貓、狗還是車。

  - Multi-label classification：同一個 input 可以同時對應多個類別，例如一張圖片同時包含人、車和狗。

- Structured learning / structured prediction：函式輸出的不是單一數值或單一類別，而是有內部結構的物件
  - Sequence task
    - [Sequence output / seq2seq](/notes/02-seq2seq)：輸入一段 sequence，輸出另一段 sequence，例如文字生成、語音辨識、機器翻譯。

    - Sequence labeling：每個 input position 輸出一個 label，例：詞性標註。輸入 sequence 和輸出 label sequence 長度相同。

    - Sequence classification：整段 sequence 輸出一個 label

  - Image / grid output：輸出具有空間結構，例如影像分割中，模型要替每個 pixel 預測類別。

  - Set / object output：輸出是一組物件，例如 object detection 要輸出多個 bounding boxes 和對應類別。

  - Graph / tree output：輸出是節點與邊構成的結構，例如句法樹解析、分子結構生成。

- Generative modeling 不是單純按照 output 型態分類，而是按照任務目標分類；它的目標是學會資料分布，並產生符合這個分布的新樣本，例如生成文字、圖片、音樂或影片。
