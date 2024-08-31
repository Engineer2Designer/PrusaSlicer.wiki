### 模型導入
首先，您必須匯入模型。您可以將其直接拖曳到 PrusaSlicer 視窗中，使用頂部工具列中的「新增」按鈕或選擇「檔案」-「匯入」。
![import_optimized](https://github.com/user-attachments/assets/ba3a5ced-8b7e-4044-9823-ec234a4e176b)
支援的 3D 格式包括 STL、STEP、3MF、OBJ 和 AMF。

### 模型定位
匯入後您的模型可能方向不正確。如果是這種情況，您可以使用「放置在面上」 工具。當您選擇它時，模型上會出現幾個白色平面。點擊白色平面會將其與虛擬列印床對齊。
![orientation_optimized](https://github.com/user-attachments/assets/e9b1ed8a-e007-455e-9e90-bec9d9515217)
或者，您可以使用旋轉工具 右手動調整物件的方向。選擇旋轉軸時，可以使用短參考線以 5 度增量旋轉，或使用長參考線以 45 度增量旋轉。

### 選擇印表機
[如果您在設定精靈](https://github.com/Engineer2Designer/PrusaSlicer/wiki#install)中僅選擇了一台印表機和噴嘴尺寸，則您已經選擇了正確的印表機。如果您選擇匯入多個印表機設定文件，請從右側面板的下拉式選單中選擇您想要使用的一個。

![printer_select](https://github.com/user-attachments/assets/ee273af5-0961-44f2-aac2-3ed991cc37c6)

### 選材
不同的材料需要不同的列印溫度、列印速度、冷卻和各種其他設定。幸運的是，PrusaSlicer 附帶了許多不同材質的預設，因此您只需從右側面板的下拉式選單中選擇一種即可。

![filament_selection](https://github.com/user-attachments/assets/30a9698b-9869-4cf0-8369-b2ba998051bd)

### 選擇列印設定檔/層高
透過調整各個列印層的高度，您可以平衡列印品質和列印時間。 PrusaSlicer 有多種列印設定檔可供選擇。首先，我們建議使用 0.15 或 0.2 毫米層，因為它們可以在合理的列印時間內提供非常好的列印品質。

![print_settings](https://github.com/user-attachments/assets/ce98bfab-e4a8-4bfd-a9de-3185d97eb9c60)


### 支撐
由於每一層都位於前一層之上，因此可能需要在零件下方列印支撐結構，否則該支撐結構將在半空中列印。此外，印表機很難再現非常陡峭的懸垂。 PrusaSlicer 可以偵測放置支撐的位置並自動產生它們。若要開啟支撐，請從右側面板的下拉式選單中選擇「支撐：無所不在」或「支撐：僅在列印平台上」。
![supports](https://github.com/user-attachments/assets/911ad999-6c64-4f9b-9a69-53d6bb500394)
需要支撐的模型（左），已產生支撐的模型（右）

### 填充
物體通常不是實心列印的，但也不是空心的。稀疏填滿圖案用於填滿模型內部。填充物的主要目的是為頂層提供內部支撐結構，並提高印刷品的機械性能。另一方面，我們通常希望盡可能少地填充，以減少列印時間和材料消耗。
![infill](https://github.com/user-attachments/assets/ce8e2def-3fc2-4ffa-851c-20dc329280de)

填充量可以在右側面板中調整。一般來說，15% 左右的值效果很好。

### 帽邊
帽邊用於增加對列印床的附著力並減少翹曲的可能性。這是透過列印第一層的額外輪廓來完成的，當第一層的佔地面積非常小時，它特別有用。您可以透過右側面板中的複選框將其開啟。列印完成後，通常很容易用手去除帽邊。
![brim](https://github.com/user-attachments/assets/a40534b4-1f94-4edb-9657-77e044117a73)

### 列印前預覽 G 程式碼
在列印 G 程式碼之前始終預覽它是一個好習慣。當您按一下「立即切片」按鈕時，您將自動切換到預覽模式。或者，您可以使用左下角的 3D 視圖和預覽模式之間的切換或按 TAB 鍵。使用右側的滑桿，您可以調整預覽並檢查各個圖層。檢查模型的整體形狀並確保其與 3D 物件相符。小心零件，它們會在半空中開始列印，如果您發現任何零件，則有必要打開支撐生成。如果一切正常，您可以繼續並選擇“匯出 G 代碼”。

### 導出 G 程式碼
PrusaSlicer 會自動偵測您是否插入了 SD 卡、USB 隨身碟或其他可移動媒體。
偵測到後，「匯出 G 代碼」按鈕（右下角）旁邊將出現一個新的「匯出到 SD/USB 磁碟機」按鈕。按一下它將開啟檔案儲存對話框，路徑初始化為 SD 卡或 USB 隨身碟。
![sd_usb](https://github.com/user-attachments/assets/dec1ce70-3389-47f4-8514-23e7d82a8ec5)

如果偵測到多個 SD 卡或 USB 隨身碟，則會在上次造訪的可移動媒體上開啟檔案對話方塊。
將 G 代碼匯出到可移動媒體後，匯出 G 代碼按鈕旁邊會顯示彈出按鈕，該按鈕將安全地斷開裝置連接。

切片中的[招財貓](https://www.thingiverse.com/thing:923108)是由 [bs3](https://www.thingiverse.com/bs3)智慧財產許可[共享 - 署名 - 非商業 - 相同方式共享](https://creativecommons.org/licenses/by-nc-sa/4.0/)授權。