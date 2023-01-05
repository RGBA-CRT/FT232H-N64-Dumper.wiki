# v1.0
- Change Joybus CLK connection (edge connector pin 19)
- Change Joybus DAT connection (edge connector pin 21)
- Connect all VCC/GND in edge connector.

![Kairo_v1 0](https://user-images.githubusercontent.com/19349443/210826305-6a2c3ff3-aa8f-4ae0-b6a7-b6e6d57db137.svg)

# Note
- Joybus CLKには仕方ないのでFT232HのACBUS8から7.5MHzを与える
- Joybus DATの駆動は上記オーバークロック状態似合わせる必要があり、コントローラモードとEEPROMモードで速度が異なる