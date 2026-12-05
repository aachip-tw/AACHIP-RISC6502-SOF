# AACHIP-RISC6502-SOF
是 AACHIP 1T 6502 FPGA 設計的預先編譯設定檔 用於ALTERA CYCLONE IV CPU1_EMULATOR
目標晶片與功能
- 目標晶片：Altera／Intel Cyclone IV E EP4CE6E22C8
- 1T 6502 CPU 設計，使用板上的 40 MHz 時脈及設計內的時脈使能機制
- 內部記憶體介面
- GPIO P0–P3，位址為 $E000–`$E003`
- FTDI SPI 程式載入與除錯介面
- Quartus 專案：`fpga_6502_1t.qpf`／`fpga_6502_1t.qsf`
- 專案使用 Quartus II 13.1 編譯
- 
下載

SOF 用來設定 FPGA 的揮發性 SRAM。FPGA 斷電後設定會消失，重新上電時需要再次下載。
使用 Quartus 設定 FPGA
1. 連接相容的 AACHIP FPGA 板及 JTAG 編程線。
2. 開啟 Quartus Programmer，選擇偵測到的 JTAG 硬體。
3. 將 output_files/fpga_6502_1t.sof 加入編程檔案清單。
4. 勾選該 SOF 項目的 Program/Configure，再按 Start。
5. 確認 Quartus 顯示設定成功。
搭配 AACHIP 6502 IDE 使用
設定 FPGA 後，在 AACHIP 6502 IDE 連接支援的 FTDI SPI 通道，並選擇與此設計相符的 FPGA 內部記憶體設定，再載入程式或進行除錯。

此 SOF 不應搭配 External Memory (Std 6502) 設定；該設定對應另一種 FPGA 設計。
需求與注意事項
- 請搭配 EP4CE6E22C8 相容板卡及正確的腳位配置使用。
- 相關硬體操作需要 Quartus Programmer 和 FTDI D2XX 驅動程式。
- SOF 僅包含 FPGA 設定，不包含 IDE、驅動程式、Quartus 或 FPGA 板卡。
- 若要從原始碼重新編譯，請使用 Quartus II 13.1 開啟 fpga_6502_1t.qpf 並編譯。RTL 原始碼位於 ../rtl_6502_1t/ 和 ../rtl_6502_std/。
IDE 設定及詳細操作方式請參閱儲存庫根目錄的 README.md。
