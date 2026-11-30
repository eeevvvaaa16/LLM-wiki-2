# Range-Only EKF-Based Relative Navigation for UAV Swarms in GPS-Denied Zones

Djedjiga Belfadel、David Haessig、Cherif Chibane，2024。[原文 PDF](https://doi.org/10.1109/ACCESS.2024.3481409)。以下頁碼依 PDF 順序。

## 研究問題

當 GPS 暫時無法使用時，節點間的距離資訊能否抑制慣性推算的漂移？「僅測距」指相對觀測的形式，系統仍使用慣性量測。（頁 1，摘要）

[跨篇比較](../topics/cooperative-localization.md) · [收藏清單](../index.md)

## 作法說明

以慣性量測單元（IMU）資料預測運動，再以節點間距離更新 EKF。作者比較加入測距和僅用航位推算兩種情況；圓形與方形軌跡的模擬各含三個固定和三個移動節點。另外以實測 IMU 資料搭配模擬測距進行驗證。（頁 8–10，圖 13–26）

## 結果說明

圓形與方形軌跡模擬均為 100 秒，作者報告移動節點 3 的位置誤差分別約為 0.5 m RMS 與 0.7 m RMS，單用航位推算的誤差較大。這兩個數字屬於指定軌跡的模擬；硬體資料測試另見圖 25–26，其中測距仍由模擬產生。（頁 8–10，圖 15–16、19–20、24–26）

