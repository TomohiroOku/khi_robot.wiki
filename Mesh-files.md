## メッシュ原点

メッシュ原点を base_link 側の底面に設定する。
軸受けが2つある場合は軸受けの中心を原点とする。

## 座標系

MeshLab と ROS はどちらも右手系。

ただし、x軸が一致しないと MeshLab と RViz でモデルの位相が 180° ずれる。そのときは MeshLab でモデルを 90° 回す。

## 軸の決定

1軸回転に対して、z軸を回転軸とし、xy面を base_link 側の底面に置く。

底面が2つある場合、どちらの面を基準にするかで回転の正方向が変わることに注意する。

## KHIロボットの回転軸

RS013N のモデルに回転方向が刻印されている。
1-3軸は左手系、4-6軸は右手系である。
他のモデルも同様の設定と推測される。

## 色設定

MeshLab で編集したファイルを stl/dae ファイルで出力すると Rviz で色の設定が認識されず、デフォルトのグレーになる。

## stl と dae

stl は collision 用、dae は visual 用。stl は色情報を保持しない。

## 鏡映面

URDF Preview と RViz とでモデルが鏡映反転する。モデル座標系の yz面に対して反転しており、+x方向が逆ということ。
これは右手系、左手系の違いであり、メッシュデータがCADでつくられたことが原因。CADは左手系。

![image](https://github.com/user-attachments/assets/f58f8bdc-6324-4535-82ea-1af8db5b8168)

![image](https://github.com/user-attachments/assets/a079dad9-22d8-48f1-9f48-8f824c40dac2)

RS007L_J0.stl（土台）を見ると、座標系がアプリ間で一致しているにもかかわらず側面ピンの取り付け位置が yz 面で反転している。
