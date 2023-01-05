# v1.0
- Change Joybus CLK connection (edge connector pin 19)
- Change Joybus DAT connection (edge connector pin 21)
- Connect all VCC/GND in edge connector.

<img src="https://user-images.githubusercontent.com/19349443/210828875-034eb97a-b089-4d05-ae92-9c9742888fee.svg" alt="Kairo_v1 0" style="background-color: lightgray;">

# Note
- Joybus CLKには仕方ないのでFT232HのACBUS8から7.5MHzを与える
- Joybus DATの駆動は上記オーバークロック状態似合わせる必要があり、コントローラモードとEEPROMモードで速度が異なる