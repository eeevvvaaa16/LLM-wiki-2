# Decentralized triangular relative localization of multiple UAVs based on relative range and inertial measurements

Meysam Alizad、Hadi Nobahari，2024。[原文 PDF](https://doi.org/10.1016/j.isatra.2024.04.020)。以下頁碼依 PDF 順序。

## 研究問題

三架無人機能否只憑相互距離與慣性量測，估出彼此的相對位置和航向？作者以三角形的幾何關係約束多個估計值。（頁 1，摘要）

[跨篇比較](../topics/cooperative-localization.md) · [收藏清單](../index.md)

## 作法說明

每架無人機各自估計另外兩架的位置與相對航向，並交換估計。三條有方向的相對位置向量沿三角形繞一圈應回到原點，作者直接用這項限制修正估計。模擬以去中心化共識 EKF 為對照，分別加入量測雜訊、加速度擾動與短暫斷線。（頁 1，摘要；頁 8–10，實驗比較）

## 結果說明

在測試情境中，新方法比對照方法更能抑制累積誤差。斷線測試只涵蓋第 5 至 8 秒，其間使用最後收到的資料。作者認為差異源於幾何限制直接參與估計；作者也指出雜訊增大仍會使結果惡化。這是模擬證據，無法由此量化實際飛行的精度。（頁 9–11，圖 11–18、結論）

