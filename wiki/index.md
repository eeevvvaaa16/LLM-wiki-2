# 知識索引

## 論文收藏清單

| 篇名 | 作者與年份 | 依摘要整理 | 來源與筆記 |
|---|---|---|---|
| Distributed Cooperative Localization for Unmanned Systems Using UWB/INS Integration in GNSS-Denied Environments | Tuan Li、Xiaoyang Yu、Qiufang Lin、Yuezu Lv、Guanghui Wen、Chuang Shi，2025 | 作者以車間測距與慣性導航進行分散式協同定位。實驗中，相較於單用 INS，位置 RMSE 約降低 50%。 | [DOI](https://doi.org/10.1109/TIM.2025.3559161) · [精讀筆記](papers/li-2025-uwb-ins.md) |
| Distributed Multirobot Localization | Stergios I. Roumeliotis、George A. Bekey，2002 | 多台機器人如何分享相對位姿量測，又能各自推算自己的運動？作者把一個聯合卡爾曼濾波器（Kalman filter）拆成多個能交換資訊的本地濾波器。（頁 1，摘要） | [精讀筆記](papers/multi.md) |
| Cooperative Localization for Mobile Agents: A Recursive Decentralized Algorithm Based on Kalman-Filter Decoupling | Solmaz S. Kia、Stephen Rounds、Sonia Martínez，2016 | 能否在各節點獨立預測的同時，保留集中式擴展卡爾曼濾波器（extended Kalman filter, EKF）的更新結果？本文同時分析定位精度與通訊代價。（頁 13–15，表 1、結論） | [精讀筆記](papers/kia-2016.md) |
| Decentralized triangular relative localization of multiple UAVs based on relative range and inertial measurements | Meysam Alizad、Hadi Nobahari，2024 | 三架無人機能否只憑相互距離與慣性量測，估出彼此的相對位置和航向？作者以三角形的幾何關係約束多個估計值。（頁 1，摘要） | [精讀筆記](papers/triangle.md) |
| Range-Only EKF-Based Relative Navigation for UAV Swarms in GPS-Denied Zones | Djedjiga Belfadel、David Haessig、Cherif Chibane，2024 | 當 GPS 暫時無法使用時，節點間的距離資訊能否抑制慣性推算的漂移？「僅測距」指相對觀測的形式，系統仍使用慣性量測。（頁 1，摘要） | [精讀筆記](papers/range.md) |
| Navigating Together: The CoNaV Testbed and Framework for Benchmarking Cooperative Localization | Rohith Boyinine、Jayanth Ammapalli、Anusna Chakraborty、Rajnikant Sharma、Kevin Brink、Clark Taylor，2025 | 如何在共同的測試平台上，分辨協同定位精度的改善究竟與估計方法、感測條件或地標配置有關？研究提供多載具平台 CoNaV 以及比較用的實驗。（頁 1，摘要；頁 21，表 3–4） | [精讀筆記](papers/conav.md) |

## 主題與跨篇比較

[六篇協同定位研究比較](topics/cooperative-localization.md)

[更新紀錄](log.md)
