# Navigating Together: The CoNaV Testbed and Framework for Benchmarking Cooperative Localization

Rohith Boyinine、Jayanth Ammapalli、Anusna Chakraborty、Rajnikant Sharma、Kevin Brink、Clark Taylor，2025。[原文 PDF](https://doi.org/10.33012/navi.722)。以下頁碼依 PDF 順序。

## 研究問題

如何在共同的測試平台上，分辨協同定位精度的改善究竟與估計方法、感測條件或地標配置有關？研究提供多載具平台 CoNaV 以及比較用的實驗。（頁 1，摘要；頁 21，表 3–4）

[跨篇比較](../topics/cooperative-localization.md) · [收藏清單](../index.md)

## 作法說明

作者比較擴展卡爾曼濾波器（EKF）與因子圖（factor graph, FG），改變地標和載具之間可用的距離觀測，並分開評估有無里程計的情況。除了核對位置誤差，也比較估計不確定性與可觀測性，也就是現有量測能否辨識系統狀態。（頁 8–11；頁 21–23，圖 15–17、表 3–4）

## 結果說明

無里程計時，即使理論上可觀測，定位誤差仍可能很大。合作通常有益，但三地標情境的第 2 架載具略為變差；作者解釋是融合了第 3 架較不可靠的估計。這個反例說明「可取得更多資訊」本身不足以保證每架都變準。本文將點對點通訊與去中心化架構列為後續工作。（頁 23，圖 17、結論）

