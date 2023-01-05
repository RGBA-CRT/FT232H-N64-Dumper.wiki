# Upgrade from v0.0
- Change Joybus CLK connection (edge connector pin 19)
- Change Joybus DAT connection (edge connector pin 21)
- Connect all VCC/GND in edge connector.
- Need to change FT232H EEPROM configuration. see [FT232H-EEPROM-config](https://github.com/RGBA-CRT/FT232H-N64-Dumper/wiki/FT232H-EEPROM-config)

![Kairo_v1 0](https://user-images.githubusercontent.com/19349443/210834283-783f9d30-9be5-4cfd-b3d3-d63a52b4a0fe.png)

# Note
- Joybus CLKには仕方ないのでFT232HのACBUS8から7.5MHzを与える
- Joybus DATの駆動は上記オーバークロック状態似合わせる必要があり、コントローラモードとEEPROMモードで速度が異なる