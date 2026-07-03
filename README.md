---

# Waypoint Following / Rmin Gate Route Simulator

GitHub Pages Demo:
[https://temesotejam.github.io/weipointotuijyuu2/](https://temesotejam.github.io/weipointotuijyuu2/)

## 概要

このリポジトリは、自律航行体・小型船舶を想定した **ウェイポイント追従 / ブイ回避 / 外乱復帰シミュレータ** です。

主な目的は、ブイを順番に通過するコースに対して、

* ブイに近づきすぎない
* 船の最小旋回半径 `Rmin` を破らない
* 急な折れ線経路を作らない
* 外乱で大きく外れた場合に元経路へ復帰できる
* 復帰に失敗した場合は安全退避する

という航法アルゴリズムを、ブラウザ上で視覚的に検証することです。

このシミュレータでは、通常追従用のゲート列を事前生成し、船はそのゲート列を前方注視で追従します。
また、外乱で経路から大きく外れた場合には、現在位置・現在方位から元のゲート列へ戻るための **Dubins 経路に基づく復帰ゲート** を一時的に生成します。

---

## デモ

以下のURLからブラウザで確認できます。

[https://temesotejam.github.io/weipointotuijyuu2/](https://temesotejam.github.io/weipointotuijyuu2/)

---

## 主な機能

* 実コースを想定したブイ列の表示
* Aスタート / Aゴールの周回コース
* ブイ外側へのゲート自動生成
* 最小旋回半径 `Rmin` を考慮した円弧ゲート
* 各ブイのゲート列の出口に整流区間を追加
* 船中心の拡大表示
* 前方注視による経路追従
* 外乱ボタンによる大外乱・小外乱の投入
* 経路逸脱時の自動復帰
* Dubins 経路による `Rmin` 制約つき復帰ゲート生成
* 復帰失敗時の再計算
* 連続失敗時の安全退避
* 安全退避時の `Rmin` 円弧フォールバック
* 各種しきい値をUIから調整可能

---

## コース定義

現在の想定コースは次の順番です。

```text
A → B → C → D → E → F → G → H → C → B → A
```

A はスタート兼ゴールです。

B と C は往路・復路で2回通過するため、同じ座標でも別イベントとして扱います。

```text
B往路
C往路
D
E
F
G
H
C復路
B復路
Aゴール
```

これにより、往路のBと復路のB、往路のCと復路のCを取り違えないようにしています。

---

## 座標系

GPS座標をそのまま扱うのではなく、ローカルな平面座標 `x, y` に変換して扱います。

緯度経度をそれぞれ

```text
lat
lon
```

とし、基準緯度経度を

```text
lat0
lon0
```

とします。

近似的に、

```text
kx = 111320 cos(lat0)
ky = 110574
```

として、

```text
x = (lon - lon0) kx
y = (lat - lat0) ky
```

でメートル単位の平面座標に変換します。

JavaScript上では、表示や経路計算の都合で km 単位を使う場合がありますが、アルゴリズム自体は `m` 単位でも同じです。

---

# アルゴリズム全体

このシミュレータのアルゴリズムは、大きく次の5つに分かれます。

```text
1. ブイ周辺の通常ゲート生成
2. 整流ゲート生成
3. 通常経路追従
4. 外乱復帰ゲート生成
5. 状態管理と安全退避
```

---

# 1. 通常ゲート生成

## 1.1 目的

通常ゲート生成の目的は、各ブイに対して、

```text
ブイから安全距離を保つ
最小旋回半径 Rmin を破らない
次のブイへ自然につながる
```

ような通過ゲート列を作ることです。

単純にブイ中心をウェイポイントにすると、船がブイへ突っ込んでしまいます。
そこで、ブイそのものではなく、ブイの外側に配置したゲート列を通過目標にします。

---

## 1.2 入力

対象ブイを `P`、前のブイを `P_prev`、次のブイを `P_next` とします。

```text
P_prev → P → P_next
```

各点は2次元ベクトルです。

```text
P      = (x, y)
P_prev = (x_prev, y_prev)
P_next = (x_next, y_next)
```

---

## 1.3 進入方向・退出方向

対象ブイへ入ってくる方向を `v_in`、対象ブイから出ていく方向を `v_out` とします。

```text
v_in  = normalize(P - P_prev)
v_out = normalize(P_next - P)
```

ここで、

```text
normalize(a) = a / |a|
```

です。

---

## 1.4 対象ブイから見た前後方向

対象ブイ `P` から見て、前のブイと次のブイがどちらにあるかを求めます。

```text
r_prev = normalize(P_prev - P)
r_next = normalize(P_next - P)
```

---

## 1.5 大きい角の二等分線方向

まず、小さい角の二等分線方向を求めます。

```text
b_small = normalize(r_prev + r_next)
```

今回使いたいのはブイの外側、つまり大きい角側なので、反転します。

```text
n = -b_small
```

この `n` が、ブイ外側の大きい角の二等分線方向です。

```text
n : ブイから外側へ向かう方向
```

前後の方向がほぼ一直線で `r_prev + r_next` がゼロに近い場合は、進行方向に対する法線方向を使うなどの例外処理を入れます。

---

## 1.6 4m計画接点

ブイ中心から外側方向 `n` に、安全距離 `d_clear` だけ離れた点を置きます。

```text
P_contact = P + d_clear n
```

現在の想定では、

```text
d_clear = 4 m
```

です。

この4mは物理的な絶対禁止距離ではなく、GPS誤差・制御誤差・船体サイズ・波や風によるズレを考慮した **計画用安全距離** です。

---

## 1.7 Rmin円の中心

船の最小旋回半径を `Rmin` とします。

4m計画接点に接するような、半径 `Rmin` の円を置きます。

Rmin円の中心 `C_turn` は、

```text
C_turn = P + (d_clear - Rmin) n
```

です。

位置関係は次のようになります。

```text
C_turn ---- P ---- P_contact
```

通常 `Rmin > d_clear` なので、Rmin円の中心はブイの反対側に置かれます。

これにより、船はブイから `d_clear` 程度まで近づきつつ、旋回半径は `Rmin` 以上になります。

---

## 1.8 中央基準角

Rmin円の中心 `C_turn` から、4m計画接点 `P_contact` を見た角度を中央基準角とします。

```text
theta0 = atan2(
    P_contact.y - C_turn.y,
    P_contact.x - C_turn.x
)
```

この角度が、ブイ周りの円弧ゲート列の中央になります。

---

## 1.9 旋回方向の決定

円周上の角度 `theta` における接線方向は、回転方向 `o` を使って次のように表せます。

```text
o = +1 : 反時計回り
o = -1 : 時計回り
```

接線方向は、

```text
tangent(theta, o) =
(
    -sin(theta) o,
     cos(theta) o
)
```

進入方向と退出方向の中間方向を、

```text
v_mid = normalize(v_in + v_out)
```

とし、中央基準角 `theta0` における接線方向が `v_mid` に近い方の回転方向を選びます。

```text
o = argmin over {+1, -1}
    angle_error( tangent(theta0, o), v_mid )
```

角度誤差は、

```text
angle_error(a, b) =
abs( wrap( atan2(a.y, a.x) - atan2(b.y, b.x) ) )
```

です。

---

## 1.10 入口角・出口角

ゲート列の入口側は `v_in` に接線方向が近く、出口側は `v_out` に接線方向が近くなるようにします。

接線方向と円周角の関係は、

```text
psi_tangent = theta + o π/2
```

なので、逆に、

```text
theta = psi_tangent - o π/2
```

です。

したがって、

```text
theta_in_target  = atan2(v_in.y,  v_in.x)  - o π/2
theta_out_target = atan2(v_out.y, v_out.x) - o π/2
```

中央基準角から見た相対角度は、

```text
s_in  = o wrap(theta_in_target  - theta0)
s_out = o wrap(theta_out_target - theta0)
```

入口側は中央より前、出口側は中央より後ろにしたいので、

```text
if s_in > 0:
    s_in = s_in - 2π

if s_out < 0:
    s_out = s_out + 2π
```

とします。

これにより、

```text
s_in  < 0
s_out > 0
```

になります。

---

## 1.11 円弧角度倍率

円弧を少し長め・短めに調整するため、倍率 `arc_scale` を掛けます。

```text
s_in  = arc_scale s_in
s_out = arc_scale s_out
```

例：

```text
arc_scale = 1.0
```

または、少し余裕を持たせたい場合は、

```text
arc_scale = 1.1
```

などにします。

---

## 1.12 Rmin円弧上のゲート配置

ゲート数を `N` とします。

```text
N = 15
```

など、奇数にすると中央ゲートが明確になります。

各ゲート `i` について、

```text
q = i / (N - 1)
```

とします。

入口から中央まで、中央から出口までを分けて、中央基準角からの相対角 `s` を決めます。

```text
if q <= 0.5:
    u = q / 0.5
    s = s_in (1 - u)
else:
    u = (q - 0.5) / 0.5
    s = s_out u
```

実際の円周角は、

```text
theta_i = theta0 + o s
```

ゲート中心位置は、

```text
G_i = C_turn + Rmin [cos(theta_i), sin(theta_i)]
```

つまり、

```text
G_i.x = C_turn.x + Rmin cos(theta_i)
G_i.y = C_turn.y + Rmin sin(theta_i)
```

です。

---

## 1.13 ゲートの通過方向

各ゲートには、位置だけでなく通過方向 `psi_i` を持たせます。

基本的には、次のゲートへの方向を使います。

```text
psi_i = atan2(
    G_{i+1}.y - G_i.y,
    G_{i+1}.x - G_i.x
)
```

最後のゲートだけは、直前ゲートからの方向を使います。

```text
psi_last = atan2(
    G_last.y - G_{last-1}.y,
    G_last.x - G_{last-1}.x
)
```

---

## 1.14 ゲートライン

ゲート中心を `G_i`、通過方向を `psi_i`、ゲート幅を `w` とします。

通過方向ベクトルは、

```text
t = [cos(psi_i), sin(psi_i)]
```

ゲート幅方向、つまり通過方向に垂直な方向は、

```text
p = [-sin(psi_i), cos(psi_i)]
```

ゲート線の両端は、

```text
G_left  = G_i - (w/2) p
G_right = G_i + (w/2) p
```

です。

---

# 2. 整流ゲート生成

## 2.1 目的

各ブイごとのRmin円弧ゲート列をそのまま直結すると、ブイを曲がり終わった直後に次のブイの入口へ無理に合わせようとして、船が少し膨らむ場合があります。

そこで、各ブイのゲート列の終わりに、次ブイのゲート列へ自然につなぐ **整流区間** を追加します。

```text
現在ブイのRmin円弧ゲート
↓
整流ゲート
↓
次ブイのRmin円弧ゲート
```

---

## 2.2 始点・終点

現在ブイの最後のゲートを、

```text
P0 = G_end
```

次ブイの最初のゲートを、

```text
P1 = G_next
```

とします。

それぞれの通過方向を、

```text
psi0
psi1
```

とします。

方向ベクトルは、

```text
u0 = [cos(psi0), sin(psi0)]
u1 = [cos(psi1), sin(psi1)]
```

です。

2点間距離を、

```text
d = |P1 - P0|
```

とします。

---

## 2.3 接線長さ

整流区間の接線長さ `L_align` を、

```text
L_align = min(0.42 d, L_align_max)
```

とします。

```text
m0 = L_align u0
m1 = L_align u1
```

ここで `m0`, `m1` は Hermite 補間で使う接線ベクトルです。

---

## 2.4 Hermite補間

整流曲線は、始点位置・始点方向・終点位置・終点方向を指定できる Hermite 補間で作ります。

`t` を `0〜1` とすると、

```text
H(t) =
( 2t^3 - 3t^2 + 1 ) P0
+ ( t^3 - 2t^2 + t ) m0
+ ( -2t^3 + 3t^2 ) P1
+ ( t^3 - t^2 ) m1
```

です。

---

## 2.5 Hermite曲線の微分

ゲートの通過方向を求めるため、微分を使います。

```text
H'(t) =
(6t^2 - 6t) P0
+ (3t^2 - 4t + 1) m0
+ (-6t^2 + 6t) P1
+ (3t^2 - 2t) m1
```

整流ゲートの通過方向は、

```text
psi_align(t) = atan2(H'(t).y, H'(t).x)
```

です。

---

## 2.6 整流ゲート配置

整流ゲート数を `M` とします。

```text
M = 5
```

各整流ゲートは、

```text
t_k = k / (M + 1)
```

```text
k = 1, 2, ..., M
```

として、

```text
G_align_k = H(t_k)
psi_align_k = atan2(H'(t_k).y, H'(t_k).x)
```

で求めます。

---

# 3. 最終的な通常経路

全ブイに対して、

```text
Rmin円弧ゲート
整流ゲート
```

を順番につなぎます。

```text
A
↓
B往路 Rmin円弧ゲート
↓
B往路 整流ゲート
↓
C往路 Rmin円弧ゲート
↓
C往路 整流ゲート
↓
D Rmin円弧ゲート
↓
...
↓
B復路 Rmin円弧ゲート
↓
Aゴール
```

このゲート列が通常追従用の経路になります。

---

# 4. 通常追従アルゴリズム

## 4.1 現在位置の経路射影

現在位置を `P_ship` とします。

経路は点列、

```text
Q_0, Q_1, ..., Q_n
```

で表します。

全経路へ射影すると計算量が増え、同じ場所を2回通るコースでは誤った場所に吸い寄せられる可能性があります。

そのため、探索範囲は現在ゲート付近だけに制限します。

```text
search range = activeGate 付近の数セグメント
```

各セグメント `Q_i → Q_{i+1}` に対して、

```text
a = Q_i
b = Q_{i+1}
v = b - a
w = P_ship - a
```

射影係数は、

```text
t = clamp( dot(w, v) / dot(v, v), 0, 1 )
```

射影点は、

```text
P_proj = a + t v
```

距離は、

```text
d_proj = |P_ship - P_proj|
```

最も `d_proj` が小さい点を現在の経路上位置とします。

---

## 4.2 前方注視点

経路上の進行距離を `s` とします。

前方注視距離を `L_d` としたとき、前方注視点は、

```text
P_look = path(s + L_d)
```

です。

ただし、ブイ付近ではショートカットを防ぐため、前方注視距離を短くします。

```text
直線区間:
    L_d = L_far

ブイ付近:
    L_d = L_near
```

また、次ゲートより先を見すぎない制限を入れます。

```text
s_look <= s_next_gate + L_gate_lead
```

つまり、

```text
s_look = min(s + L_d, s_next_gate + L_gate_lead)
```

です。

---

## 4.3 目標方位

船の現在位置を `P_ship`、前方注視点を `P_look` とします。

目標方位は、

```text
psi_des = atan2(
    P_look.y - P_ship.y,
    P_look.x - P_ship.x
)
```

現在方位を `psi` とすると、方位誤差は、

```text
psi_err = wrap(psi_des - psi)
```

です。

---

## 4.4 Pure Pursuit 風の曲率指令

シミュレーションでは、前方注視点追従として次の曲率指令を使います。

```text
kappa_cmd = gain * 2 sin(psi_err) / L_d
```

船の最小旋回半径 `Rmin` を超えないように、

```text
kappa_max = 1 / Rmin
```

```text
kappa_cmd = clamp(kappa_cmd, -kappa_max, kappa_max)
```

とします。

実機ではこの `kappa_cmd` をそのまま位置更新に使うのではなく、舵角指令や左右推力差指令へ変換します。

---

## 4.5 船体応答の一次遅れ

シミュレーションでは、船が指令曲率に一瞬で一致しないことを表すため、一次遅れを入れています。

```text
kappa = kappa + (kappa_cmd - kappa) alpha
```

ここで、

```text
alpha = 1 - exp(-dt / tau)
```

です。

マイコン実装では軽量化のため、

```text
alpha ≈ dt / tau
```

として、

```text
alpha = clamp(dt / tau, 0, 1)
```

でも十分です。

---

## 4.6 船の移動更新

シミュレーションでは、現在曲率 `kappa` に対して、

```text
r = v kappa
```

をヨーレートとします。

ここで、

```text
v : 船速
r : ヨーレート
```

です。

直線に近い場合は、

```text
x = x + v cos(psi) dt
y = y + v sin(psi) dt
```

で更新します。

曲率がある場合は、円弧移動として、

```text
psi_new = psi + r dt
```

```text
x_new = x + (v / r) (sin(psi_new) - sin(psi))
y_new = y - (v / r) (cos(psi_new) - cos(psi))
```

で更新します。

実機では位置はGPSから得るため、この位置更新はシミュレーション用です。

---

# 5. ゲート通過判定

各ゲートには中心 `G` と通過方向 `psi_g` があります。

通過方向ベクトルを、

```text
n = [cos(psi_g), sin(psi_g)]
```

ゲート幅方向を、

```text
p = [-sin(psi_g), cos(psi_g)]
```

とします。

船の位置を `P` としたとき、ゲートに対する前後方向距離は、

```text
s_gate(P) = dot(P - G, n)
```

横方向距離は、

```text
l_gate(P) = dot(P - G, p)
```

前回位置を `P_prev`、現在位置を `P_now` とすると、ゲート線を横切った条件は、

```text
s_gate(P_prev) < 0
and
s_gate(P_now) >= 0
```

です。

さらに、横方向がゲート幅内なら通過扱いにします。

```text
|l_gate(P_now)| < gate_width / 2
```

より厳密には、`P_prev → P_now` の線分がゲート線を横切る点を計算し、その交点で横方向距離を見ると安定します。

---

# 6. 外乱復帰アルゴリズム

## 6.1 目的

外乱で大きく経路から外れた場合、通常経路へ無理に戻ろうとすると、急旋回やUターンが必要になり、船の `Rmin` を超えることがあります。

そこで、現在姿勢から元のゲート列へ戻るための一時的な復帰ゲート列を生成します。

```text
現在姿勢
↓
Dubins復帰ゲート
↓
元ゲート列へ合流
↓
通常追従へ戻る
```

---

## 6.2 始点姿勢・終点姿勢

現在の船の姿勢を、

```text
q0 = (x0, y0, psi0)
```

復帰先ゲートの姿勢を、

```text
q1 = (x1, y1, psi1)
```

とします。

復帰では、単に位置だけでなく、

```text
位置 + 通過方向
```

を一致させることが重要です。

---

# 7. Dubins経路

## 7.1 Dubins経路とは

Dubins経路は、前進のみで移動し、最小旋回半径 `Rmin` を守りながら、始点姿勢から終点姿勢へ移動する最短経路です。

候補は6種類です。

```text
LSL
RSR
LSR
RSL
RLR
LRL
```

ここで、

```text
L : 左旋回
R : 右旋回
S : 直進
```

です。

---

## 7.2 正規化座標

まず、終点を始点基準の座標へ変換します。

```text
dx = x1 - x0
dy = y1 - y0
```

始点方位 `psi0` を基準に回転します。

```text
x' =  cos(psi0) dx + sin(psi0) dy
y' = -sin(psi0) dx + cos(psi0) dy
```

距離を `Rmin` で無次元化します。

```text
x = x' / Rmin
y = y' / Rmin
```

直線距離は、

```text
d = sqrt(x^2 + y^2)
```

終点方向の相対角は、

```text
phi = wrap(psi1 - psi0)
```

標準的なDubins式では、

```text
theta = atan2(y, x)
alpha = wrap(-theta)
beta  = wrap(phi - theta)
```

として扱います。

---

## 7.3 候補経路の評価

各候補は、

```text
[t, p, q]
```

で表します。

* `t` : 最初の旋回角
* `p` : 直進距離、または中央旋回角
* `q` : 最後の旋回角

実距離は、

```text
L_total = Rmin (t + p + q)
```

です。

6種類の候補をすべて計算し、成立するものの中で評価値が最も小さいものを選びます。

---

## 7.4 復帰先候補の選択

復帰先は必ず次ゲートとは限りません。

現在の次ゲートから先の複数ゲートを候補とします。

```text
candidate = activeGate, activeGate+1, ..., activeGate+searchAhead
```

各候補に対して、

```text
現在姿勢 → 候補ゲート姿勢
```

のDubins経路を計算します。

評価値は、概念的には次のようにします。

```text
score =
  L_dubins
+ w_skip   * skipped_gate_count
+ w_close  * close_penalty
+ w_heading * heading_penalty
+ w_buoy   * buoy_danger_penalty
+ w_failed * failed_target_penalty
```

各項目の意味は次の通りです。

```text
L_dubins:
    復帰経路が短いほど良い

skipped_gate_count:
    先のゲートへ飛びすぎるのを防ぐ

close_penalty:
    近すぎて向きを整えられない候補を避ける

heading_penalty:
    現在方位から入りにくい候補を避ける

buoy_danger_penalty:
    ブイに近づきすぎる復帰経路を避ける

failed_target_penalty:
    直前に失敗した復帰先を選びにくくする
```

---

## 7.5 復帰ゲート生成

採用されたDubins経路の総距離を `L_total` とします。

復帰ゲート間隔の最大値を `d_sample_max` とします。

復帰ゲート数 `N_rec` は、

```text
N_rec = max(N_min, ceil(L_total / d_sample_max))
```

で決めます。

各ゲートは、

```text
s_k = L_total * k / (N_rec + 1)
```

```text
k = 1, 2, ..., N_rec
```

として、Dubins経路上の姿勢をサンプリングして配置します。

```text
G_rec_k = poseOnDubinsPath(s_k)
```

各復帰ゲートは、

```text
G_rec_k = (x_k, y_k, psi_k)
```

を持ちます。

---

# 8. Dubins経路のサンプリング

Dubins経路は、L/R/S のセグメントの組み合わせです。

## 8.1 直進セグメント

距離 `ds` だけ直進する場合、

```text
x_new = x + ds cos(psi)
y_new = y + ds sin(psi)
psi_new = psi
```

です。

---

## 8.2 旋回セグメント

左旋回を `sigma = +1`、右旋回を `sigma = -1` とします。

弧長 `ds` だけ進むと、

```text
psi_new = psi + sigma ds / Rmin
```

位置は、

```text
x_new = x + sigma Rmin (sin(psi_new) - sin(psi))
y_new = y - sigma Rmin (cos(psi_new) - cos(psi))
```

です。

この式により、サンプリング点も常に `Rmin` 以上の旋回半径を満たします。

---

# 9. 復帰計算の発動条件

復帰計算は常に行うのではなく、必要なときだけ実行します。

基本的な状態は次の通りです。

```text
NORMAL:
    通常追従

WARNING:
    外れ気味だが通常追従で戻せるか様子を見る

RECOVERY:
    Dubins復帰ゲートを追従

SAFE_ESCAPE:
    復帰失敗または危険接近時に安全退避
```

---

## 9.1 横ずれ

現在位置と追従経路の最短距離を横ずれ `e_ct` とします。

```text
e_ct = distance(P_ship, projection_on_path)
```

注意状態に入る条件は、

```text
e_ct > softThreshold
```

復帰計算を発動する条件は、

```text
e_ct > replanThreshold
and
offCourseTime > holdTime
```

です。

緊急復帰は、

```text
e_ct > emergencyThreshold
```

です。

---

## 9.2 次ゲートへ近づいていない判定

次ゲートまでの距離を、

```text
d_gate = |P_ship - G_active|
```

とします。

過去最良距離を `best_d_gate` として、

```text
if d_gate < best_d_gate - improveMargin:
    best_d_gate = d_gate
    stuckTime = 0
else:
    stuckTime += dt
```

とします。

一定時間改善しない場合、

```text
stuckTime > stuckTimeLimit
```

で復帰計算を発動します。

---

## 9.3 方位不良判定

次ゲートが近いのに、船首方位が大きくずれている場合、通常追従では入りにくいと判定します。

次ゲート方向を、

```text
psi_to_gate = atan2(
    G_active.y - P_ship.y,
    G_active.x - P_ship.x
)
```

方位誤差を、

```text
psi_err_gate = wrap(psi_to_gate - psi_ship)
```

とします。

条件は、

```text
d_gate < headingCheckDistance
and
|psi_err_gate| > headingErrorLimit
and
e_ct > softThreshold
```

です。

---

## 9.4 Dubins比率判定

次ゲートまでの直線距離を、

```text
d_direct = |G_active - P_ship|
```

現在姿勢から次ゲート姿勢までのDubins経路長を、

```text
L_dubins
```

とします。

次の条件を満たす場合、直線距離は近くてもRmin制約のために入りにくいと判断します。

```text
d_direct > minDirectDistance
and
L_dubins > dubinsRatioLimit * d_direct
and
e_ct > softThreshold
```

---

## 9.5 ブイ危険接近

最寄りブイまでの距離を、

```text
d_buoy
```

とします。

```text
d_buoy < buoyDangerDistance
```

の場合は安全退避を優先します。

ただし、通常の4m計画距離と矛盾しないよう、初期値は `0` とし、必要になってから有効化するのが安全です。

---

# 10. 復帰中の成功・失敗判定

復帰中は、元の通常経路ではなく、生成された復帰経路に対して成功しているかを見ます。

---

## 10.1 復帰開始猶予

復帰ゲートを作った直後、船はまだ復帰経路に乗っていません。

そのため、復帰開始後しばらくは失敗判定を行わない猶予時間を設けます。

```text
t_recovery < recoveryGraceTime
```

の間は、失敗判定を抑制します。

---

## 10.2 復帰経路からの横ずれ

復帰経路からの横ずれを、

```text
e_rec
```

とします。

```text
e_rec > recoveryFailThreshold
```

が一定時間続いたら失敗とします。

```text
recoveryOffTime > recoveryHoldTime
```

---

## 10.3 復帰ゲートへの停滞

次の復帰ゲートへの距離を、

```text
d_rec_gate
```

とします。

これが改善しない時間を監視します。

```text
if d_rec_gate < best_d_rec_gate - improveMargin:
    best_d_rec_gate = d_rec_gate
    recoveryStuckTime = 0
else:
    recoveryStuckTime += dt
```

```text
recoveryStuckTime > recoveryStuckLimit
```

なら復帰失敗です。

---

## 10.4 復帰経路上の進行度

復帰経路上の進行度を、

```text
s_rec
```

とします。

```text
if s_rec > best_s_rec + progressMargin:
    best_s_rec = s_rec
    noProgressTime = 0
else:
    noProgressTime += dt
```

```text
noProgressTime > noProgressLimit
```

なら復帰失敗です。

---

## 10.5 最大復帰時間

復帰に時間がかかりすぎる場合も失敗とします。

```text
t_recovery > recoveryMaxTime
```

---

# 11. 復帰失敗時の処理

復帰に失敗した場合、現在位置・現在方位から復帰経路を再計算します。

```text
現在位置・現在方位を取得
↓
復帰先候補を再探索
↓
Dubins復帰経路を再生成
```

同じ復帰先に失敗し続けないよう、直前に失敗した復帰先にはペナルティを加えます。

```text
if candidate == lastFailedTarget:
    score += failedTargetPenalty
```

復帰失敗が一定回数を超えた場合は、安全退避へ移行します。

```text
retryCount > maxRetry
→ SAFE_ESCAPE
```

---

# 12. 安全退避

## 12.1 目的

安全退避は、復帰に連続失敗した場合や、ブイに危険接近した場合に、元経路へ戻るより先に安全距離を確保するための処理です。

---

## 12.2 退避方向

現在位置を `P_ship`、最寄りブイを `P_buoy` とします。

ブイから離れる方向は、

```text
n_escape = normalize(P_ship - P_buoy)
```

です。

退避目標点は、

```text
P_escape = P_ship + d_escape n_escape
```

です。

---

## 12.3 Dubinsによる安全退避

まず、現在姿勢から退避目標姿勢までのDubins経路を試します。

退避目標姿勢の方位は、

```text
psi_escape = atan2(n_escape.y, n_escape.x)
```

です。

```text
q_escape = (P_escape.x, P_escape.y, psi_escape)
```

この経路が作れれば、Dubins経路上に安全退避ゲートを配置します。

---

## 12.4 Dubinsが失敗した場合のRminフォールバック

Dubins経路が作れないエッジケースでは、直線ゲートへ落とすのではなく、Rmin円弧で逃げ方向へ向きを整えます。

現在方位を `psi`、退避方向方位を `psi_escape` とします。

```text
dpsi = wrap(psi_escape - psi)
```

旋回方向は、

```text
sigma = +1  if dpsi >= 0
sigma = -1  if dpsi < 0
```

です。

まず、`Rmin` 半径の円弧で `psi_escape` に近づけます。

弧長 `s` における姿勢は、

```text
psi_s = psi + sigma s / Rmin
```

```text
x_s = x + sigma Rmin (sin(psi_s) - sin(psi))
y_s = y - sigma Rmin (cos(psi_s) - cos(psi))
```

です。

必要な旋回弧長は、

```text
s_turn = Rmin |dpsi|
```

その後、退避方向へ直進ゲートを配置します。

```text
P_straight(s) = P_after_turn + s [cos(psi_escape), sin(psi_escape)]
```

これにより、安全退避フォールバックでも、

```text
旋回半径 >= Rmin
```

を保ちます。

---

# 13. 状態遷移

状態遷移は次のように整理できます。

```text
NORMAL
  ↓ 横ずれが softThreshold を超える
WARNING

WARNING
  ↓ 横ずれ継続 / 停滞 / 方位不良 / Dubins比率悪化
RECOVERY

NORMAL or WARNING
  ↓ 緊急横ずれ
RECOVERY

RECOVERY
  ↓ 復帰ゲート完了
NORMAL

RECOVERY
  ↓ 復帰失敗
RECOVERY_REPLAN

RECOVERY_REPLAN
  ↓ 再計算成功
RECOVERY

RECOVERY_REPLAN
  ↓ 再計算失敗 or 連続失敗
SAFE_ESCAPE

SAFE_ESCAPE
  ↓ 安全距離確保
RECOVERY
```

実装では、`RECOVERY_REPLAN` を独立状態にせず、`RECOVERY` 内で即時再計算してもよいです。

---

# 14. 実装用の擬似コード

## 14.1 メインループ

```cpp
switch (navMode) {

case NORMAL:
    followOriginalPath();
    updateNormalMetrics();

    if (shouldEnterWarning()) {
        navMode = WARNING;
    }

    if (shouldTriggerRecoveryImmediately()) {
        generateRecoveryPath();
        navMode = RECOVERY;
    }
    break;


case WARNING:
    followOriginalPath();
    updateNormalMetrics();

    if (backToNormal()) {
        navMode = NORMAL;
    }
    else if (shouldTriggerRecovery()) {
        generateRecoveryPath();
        navMode = RECOVERY;
    }
    break;


case RECOVERY:
    followTemporaryPath();
    updateRecoveryMetrics();

    if (recoveryFinished()) {
        restoreOriginalPath();
        navMode = NORMAL;
        retryCount = 0;
    }
    else if (recoveryFailed()) {
        retryCount++;

        if (retryCount <= maxRetry) {
            generateRecoveryPathFromCurrentState();
        } else {
            generateEscapePath();
            navMode = SAFE_ESCAPE;
        }
    }
    break;


case SAFE_ESCAPE:
    followTemporaryPath();
    updateEscapeMetrics();

    if (escapeFinished()) {
        generateRecoveryPathFromCurrentState();
        navMode = RECOVERY;
    }
    break;
}
```

---

## 14.2 復帰発動条件

```cpp
bool shouldTriggerRecovery() {
    if (!gpsValid) return false;
    if (activeGate >= gateCount) return false;

    if (crossTrackError > emergencyThreshold) {
        return true;
    }

    if (crossTrackError > replanThreshold &&
        offCourseTime > holdTime) {
        return true;
    }

    if (notApproachingGateTime > stuckTime &&
        crossTrackError > softThreshold) {
        return true;
    }

    if (distanceToGate < headingCheckDistance &&
        abs(headingErrorToGate) > headingErrorLimit &&
        crossTrackError > softThreshold) {
        return true;
    }

    if (directDistanceToGate > minDirectDistance &&
        dubinsLengthToGate > dubinsRatioLimit * directDistanceToGate &&
        crossTrackError > softThreshold) {
        return true;
    }

    if (buoyDangerDistance > 0 &&
        nearestBuoyDistance < buoyDangerDistance) {
        return true;
    }

    return false;
}
```

---

## 14.3 復帰失敗判定

```cpp
bool recoveryFailed() {
    if (recoveryTime < recoveryGraceTime) {
        return false;
    }

    if (recoveryCrossTrackError > recoveryFailThreshold &&
        recoveryOffTime > recoveryHoldTime) {
        return true;
    }

    if (recoveryStuckTime > recoveryStuckLimit) {
        return true;
    }

    if (recoveryNoProgressTime > recoveryNoProgressLimit) {
        return true;
    }

    if (recoveryTime > recoveryMaxTime) {
        return true;
    }

    return false;
}
```

---

# 15. 推奨初期パラメータ

| パラメータ                   |                意味 |     初期値の目安 |
| ----------------------- | ----------------: | ---------: |
| `d_clear`               |       ブイからの計画安全距離 |        4 m |
| `Rmin`                  |            最小旋回半径 |      実機測定値 |
| `gateCount`             | 1ブイあたりのRmin円弧ゲート数 |      13〜17 |
| `alignCount`            |            整流ゲート数 |        3〜7 |
| `alignLengthMax`        |           整流接線長上限 |  100〜200 m |
| `lookFar`               |         直線区間の前方注視 |   60〜100 m |
| `lookNear`              |         ブイ付近の前方注視 |    15〜30 m |
| `gateLead`              |         次ゲート先読み許可 |     5〜15 m |
| `softThreshold`         |             注意横ずれ |    20〜30 m |
| `replanThreshold`       |             復帰横ずれ |    50〜60 m |
| `emergencyThreshold`    |             緊急横ずれ |  120〜150 m |
| `holdTime`              |            外れ継続時間 |        3 s |
| `stuckTime`             |          次ゲート停滞時間 |    10〜20 s |
| `headingCheckDistance`  |         方位不良を見る距離 |   80〜120 m |
| `headingErrorLimit`     |            方位不良角度 | 90〜120 deg |
| `dubinsRatioLimit`      |    Dubins長 / 直線距離 |        3.0 |
| `recoveryGraceTime`     |            復帰開始猶予 |      3〜6 s |
| `recoveryFailThreshold` |      復帰経路からの失敗横ずれ |    50〜80 m |
| `recoveryStuckLimit`    |            復帰停滞時間 |    10〜20 s |
| `recoveryMaxTime`       |            最大復帰時間 |   60〜120 s |
| `maxRetry`              |         復帰再計算許容回数 |        2〜3 |
| `escapeDistance`        |            安全退避距離 |   50〜100 m |

---

# 16. 計算量について

## 通常追従

通常追従では、現在ゲート付近の数セグメントだけを探索します。

```text
計算量 ≈ O(1)
```

全ゲート数が増えても、毎ステップの探索数はほぼ一定です。

---

## 復帰計算

復帰計算では、復帰先候補数を `K`、Dubins候補数を `6` とすると、

```text
計算量 ≈ O(6K)
```

です。

例えば `K = 14` なら、

```text
6 × 14 = 84
```

通りを評価します。

これは毎周期ではなく、外乱で大きく外れたときだけ実行するイベント処理なので、マイコン実装でも現実的です。

---

## 安全退避フォールバック

安全退避フォールバックは、

```text
ブイから離れる方向を計算
現在方位との差を計算
Rmin円弧を数点サンプリング
直進ゲートを数点生成
```

だけです。

探索ではないため、

```text
計算量 ≈ O(1)
```

です。

---

# 17. 実機実装時の注意

このシミュレータは航法アルゴリズム検証用です。
実機に移植する場合は、以下の点を追加で考慮する必要があります。

* GPS誤差
* GPS欠測
* 方位センサのノイズ
* 方位の初期化誤差
* 水流・風
* 推力不足
* 舵角制限
* 舵角速度制限
* 通信遅延
* バッテリー電圧低下
* 速度による `Rmin` の変化
* ブイ位置の実測誤差

特に重要なのは、実機では `Rmin` が固定値ではないことです。

```text
速度
水流
舵の効き
推力
船体姿勢
```

によって実際の旋回半径は変化します。

そのため、実機では測定した最小旋回半径に安全係数を掛けて使うのが望ましいです。

```text
Rmin_used = safety_factor × Rmin_measured
```

例：

```text
safety_factor = 1.2〜1.5
```

---

# 18. 今後の拡張候補

* GPS誤差入りシミュレーション
* 方位誤差入りシミュレーション
* 水流・風のベクトル場モデル
* Rminを速度依存にする
* ブイ危険接近ペナルティの強化
* 復帰経路の安全距離チェック
* 実機用C++コードへの分離
* ログ出力
* 外乱シナリオごとの成功率評価
* パラメータ自動探索

---

# 19. このシミュレータの位置づけ

このシミュレータは、実機制御そのものではなく、

```text
ゲート生成
通常追従
外乱復帰
安全退避
```

のアルゴリズム構成を検証するためのプロトタイプです。

実機では、Canvas描画やシミュレーション用の船体運動モデルは使わず、

```text
GPS / IMU / 方位センサ
↓
現在位置・現在方位
↓
ゲート列・復帰経路計算
↓
目標方位または目標曲率
↓
舵角・推力指令
```

という構成になります。

---

# 20. まとめ

本シミュレータでは、通常時は軽量な前方注視追従でゲート列を追従し、外乱で大きく経路から外れた場合のみ、Dubins経路により `Rmin` 制約を満たす復帰ゲート列を生成します。

また、復帰に失敗した場合は現在状態から再計算し、連続して失敗した場合は安全退避へ移行します。

安全退避では、通常はDubins経路を用い、Dubins経路が生成できない場合でも、Rmin円弧と直線を組み合わせたフォールバックにより、曲がれない折れ線経路へ落ちることを防ぎます。

この構成により、

```text
通常時は軽い
外乱時はRminを守って復帰
失敗時は安全退避
```

という、実機実装を意識した階層的な航法アルゴリズムをブラウザ上で検証できます。
