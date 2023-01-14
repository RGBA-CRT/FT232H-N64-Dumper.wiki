# Upgrade from v0.0
- Joybus CLKの接続先を変更 (edge connector pin 19)
- Joybus DATの接続先を変更 (edge connector pin 21)
- エッジコネクタのVCC/GNDをすべて接続（しなくても動くが）
- FT232H EEPROMに書いている設定の変更が必要です. [FT232H-EEPROM-config](https://github.com/RGBA-CRT/FT232H-N64-Dumper/wiki/FT232H-EEPROM-config)を参照

![Kairo_v1 0](https://user-images.githubusercontent.com/19349443/212476830-cd4a8e6a-6bd5-4de0-b401-70895d3c92f5.png)


# Note
- SRAM Protect Blockはなくても動作する。ただしSRAM採用ゲームは高確率でセーブデータが壊れる。
- EEPROM CLK Genは4分周する回路であれば何でも良い。
- Joybus CLKには本来2MHz与えるがクロック源がないため、FT232HのACBUS8から7.5MHzを出力しそれを1/4に分周した1.8MHzを与える
- Joybus DATの駆動は上記遅いクロックを与えているため、コントローラモードとEEPROMモードで速度が異なる