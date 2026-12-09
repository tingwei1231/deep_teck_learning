# Transformer 教學風格示例（實際授課須查證）
前置：向量、矩陣乘法、softmax、token/embedding。先說明 attention 如何依上下文聚合資訊，再用短句與小矩陣追蹤 Q/K/V、分數、縮放、遮罩（適用時）、softmax、加權和。區分 self-attention 與 cross-attention、訓練與推論，以及 encoder/decoder 架構。公式每一步對照 tensor shape，進一步比較手寫版本與框架 API。
獨立檢查：因果遮罩為何不能讓位置看到未來 token？若題目涉及自回歸模型，再追問 KV cache 與計算成本。
