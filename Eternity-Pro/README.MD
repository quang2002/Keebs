# Eternity Pro

## Materials
- Diodes 1N4148: 68
- Switches: 67
- Sockets for hotswap (Optional): 67
- Rotary Encoder: 1
- Oled 1.3" [128x64] I2C: 1 
- STM32F401 Micro-Controller: 1

## Layout
![Layout](./images/layout.png)

This keyboard has:
- 68 keys (include rotary switch)
- Space 6.25U
- Right Shift 1.75U
- Left Shift 2.25U
- Enter 2.25U
- Backspace 2U
- A block seperate arrows key to function key

Raw Data:
```JSON
[{a:7},"ESC",{a:4},"!\n1","@\n2","#\n3","$\n4","%\n5","^\n6","&\n7","*\n8","(\n9",")\n0","_\n-","+\n=",{a:7,w:2},"Backspace",{w:2,h:2},"Oled 1.3\""],
[{w:1.5},"Tab",{a:4},"Q","W","E","R","T","Y","U","I","O","P","{\n[","}\n]",{w:1.5},"|\n\\"],
[{c:"#ff6b6b",a:7,w:1.75},"Caps Lock",{c:"#cccccc",a:4},"A","S","D",{n:true},"F","G","H",{n:true},"J","K","L",":\n;","\"\n'",{c:"#ff6b6b",a:7,w:2.25},"Enter",{c:"#cccccc"},"Home","Ins"],
[{w:2.25},"Shift",{a:4},"Z","X","C","V","B","N","M","<\n,",">\n.","?\n/",{a:7,w:1.75},"Shift","↑","End","Del"],
[{w:1.25},"Ctrl",{w:1.25},"Win",{w:1.25},"Alt",{c:"#ff6b6b",w:6.25},"",{c:"#cccccc",w:1.25},"Alt",{w:1.25},"Fn",{x:0.5},"←","↓","→","Rotary"]
```

## Wiring 
![Wiring](./images/wiring.png)

I make a keys matrix with 5 rows and 16 cols, number of GPIO pins on STM32F401 is 36. This config just use 21/36 pins. Oled screen need 2 pins for I2C communication (SDA, SCL). Rotary Encoder need 2 pins for encoder output (CLK, DT).

## Vial keyboard layout
My keyboard firmware support vial keymap, this is my configuration for vial.json

![Vial Configuration](./images/vial-config.png)

Layout Data:

```JSON
["0,0","0,1","0,2","0,3","0,4","0,5","0,6","0,7","0,8","0,9","0,10","0,11","0,12",{"w":2},"0,13"],
[{"a":4,"w":1.5},"1,0","1,1","1,2","1,3","1,4","1,5","1,6","1,7","1,8","1,9","1,10","1,11","1,12",{"w":1.5},"1,13"],
[{"c":"#ff6b6b",w:1.75},"2,0",{"c":"#cccccc"},"2,1","2,2","2,3",{"n":true},"2,4","2,5","2,6",{"n":true},"2,7","2,8","2,9","2,10","2,11",{"c":"#ff6b6b","w":2.25},"2,13",{"c":"#cccccc"},"2,14","2,15"],
[{"w":2.25},"3,0","3,1","3,2","3,3","3,4","3,5","3,6","3,7","3,8","3,9","3,10",{"w":1.75},"3,11","3,13","3,14","3,15"],
[{"w":1.25},"4,0",{"w":1.25},"4,1",{"w":1.25},"4,2",{"c":"#ff6b6b","w":6.25},"4,5",{"c":"#cccccc","w":1.25},"4,9",{"w":1.25},"4,10",{"x":0.5},"4,11","4,13","4,14","4,15"]
```

## Source code Vial-QMK
