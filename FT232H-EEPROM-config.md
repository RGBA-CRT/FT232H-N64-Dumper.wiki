FT232HのEEPROMの設定をする

やっていることは
- D2XXモードにする
- ACBus8から7.5MHzを出力する（EEPROM用）

# 手順
1. FT_Progを用意する
2. config_FT232H.xmlをFT232Hに書き込む

# 詳細手順
1. install FT_Prog from FTDI website.
1. Scan device
  - ![image](https://user-images.githubusercontent.com/19349443/210836397-bf4b9d6c-b529-4cc2-91b8-d6b3e60722e0.png)
1. Right click device -> "Apply Templete" -> "From File"
  - ![image](https://user-images.githubusercontent.com/19349443/210836962-bd9cc558-2f9a-49bf-b6f7-a7706d6fe890.png)
1. Select config_FT232H.xml
1. Press "Program Devices"
 - ![image](https://user-images.githubusercontent.com/19349443/210837413-9a0a8aca-696a-408c-9126-2a6a9f3d1129.png)
1. Press "Program" and "Cycle Ports"
 - ![image](https://user-images.githubusercontent.com/19349443/210837750-d36dde22-c2bf-4363-baef-e4dd312de781.png)
