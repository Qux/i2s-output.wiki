To read equations clearly, set appearance into light.

# Triangle
## Basic triangle wave
![t_equation](https://latex.codecogs.com/gif.latex?\bg_white&space;t&space;=&space;-1&space;&plus;&space;2\frac{\theta}{2\pi})

* `θ`は `0≦θ≦2π` なので`t`は `-1≦t≦1` の範囲ののこぎり波となる。
* `t`の絶対値を取ると、 `0≦|t|≦1` の三角波ができあがる。
* この三角波の振幅と振動中心を調整すると、フル振幅の三角波が完成。

## Triangle wave with duty cycle

![triangle wave](https://i.gyazo.com/d4fb15c178660b16f8b74ee9d11fb8ff.jpg)

![calculation](https://i.gyazo.com/2017dd88f1745ae5a070e104e7ef13d1.jpg)

# Square
* `phase`と`duty * TWO_PI`の大小を比較して、duty比のある矩形波となる。
![Square](https://i.gyazo.com/05bb66b002010dd5e8ebb39405f15d07.jpg)

# Sawtooth
* `duty<0.5`のとき下り坂`、0.5≦duty`のとき上り坂。
![duty < 0.5](https://i.gyazo.com/dd98d1b7d9cbd7e7c744e9dad1de367a.jpg)
![0.5 ≦ duty](https://i.gyazo.com/7202486e8b7679ccf68131a6314ad3e4.jpg)