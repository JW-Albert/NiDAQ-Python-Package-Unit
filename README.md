# NiDAQ-Python-Package-Unit

讀取 NI MAX 匯出的 INI 檔，自動建立 NI-DAQmx 類比輸入 task，並持續讀取資料。支援電壓、電流和加速規通道。

這是早期的模組。需要存檔、錯誤處理或正常停止時，請改用
[daq-mq-bridge](https://github.com/JW-Albert/daq-mq-bridge)。

## 為什麼做

NI MAX 已經能設定通道、量程與取樣率，並匯出成 INI 檔。本專案直接使用這個檔案，不必在 Python 裡再寫一次相同的設定。

## 驗證狀態

**尚未驗證。** 本 repo 沒有實機測試紀錄。範例 INI 內的設備全部是 NI MAX 的模擬設備（`DevIsSimulated = 1`）。

## 快速開始

需要 Python 3.10 以上、[NI-DAQmx 驅動程式](https://www.ni.com/en/support/downloads/drivers/download.ni-daq-mx.html)
（Windows 或 Linux，不支援 macOS），以及 INI 檔中列出的設備。沒有硬體時，可在 Windows 的 NI MAX 建立同名的模擬設備。

```bash
git clone https://github.com/JW-Albert/NiDAQ-Python-Package-Unit.git && cd NiDAQ-Python-Package-Unit
pip install nidaqmx
python src/main.py
```

請在 repo 根目錄執行，設定檔路徑是 `./API/NiDAQ.ini`。`main.py` 只會不斷讀取並丟棄資料，不會顯示或存檔，請按
Ctrl+C 結束。要處理資料時，請在自己的程式中呼叫模組。`requirements.txt` 還列出了 `awsiotsdk`、`pyserial` 和
`pymodbus`，但這裡的程式沒有使用。

## 使用模組

以下程式請存在 `src/` 內，並從 repo 根目錄執行：

```python
from nidaq_module import init_task, read_task_data

task, samples_per_read, sample_rate, channel_names = init_task("./API/NiDAQ.ini")
try:
    for _ in range(10):
        rows = read_task_data(task, samples_per_read)   # [(ch0, ch1, ch2), ...]
        print(len(rows), rows[0])
finally:
    task.close()
```

| 函式 | 作用 |
|---|---|
| `init_task(ini_path)` | 建立 task 並設定通道與取樣時脈，回傳 task、每次讀取的樣本數、取樣率與通道名稱 |
| `read_task_data(task, samples_per_read)` | 讀取一批資料，每個樣本是一個 tuple，長度等於通道數 |
| `config_filter(ini_path, sections)` | 取出名稱以指定文字開頭的 INI 區段 |

## INI 檔中會用到的欄位

| 區段 | 欄位 |
|---|---|
| `[DAQmxChannel ...]` | `ChanType`（只處理 `Analog Input`）、`AI.MeasType`、`PhysicalChanName`、`AI.Min`、`AI.Max` |
| 加速規另外需要 | `AI.Accel.Sensitivity`（mV/g）、`AI.Excit.Val`（A） |
| `[DAQmxTask ...]` | `SampClk.Rate`、`SampQuant.SampPerChan`，只使用第一個 task |

範例為 3 個加速規通道，取樣率 12,800 Hz，每次讀取 12,800 個樣本。

其他欄位不會生效，包括 `SampQuant.SampMode`（一律為連續取樣）、耦合方式、端子組態、自訂 scale，以及機箱與模組區段。

## 限制

- 檔案中所有通道都會加入同一個 task，不會依 `Channels` 欄位篩選。
- 不支援的量測類型會直接略過，沒有警告，但名稱仍會出現在 `channel_names`。
- 沒有錯誤處理，讀取逾時或緩衝區溢位會讓程式結束。

## 授權

本 repo 目前沒有 LICENSE 檔。
