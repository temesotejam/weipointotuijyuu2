# Waypoint Following / Rmin Dubins Recovery Simulator

自律航行ボート向けの **ウェイポイント追従・ブイ通過・外乱復帰シミュレータ** です。  
ブイ周辺に通過ゲートを自動生成し、最小旋回半径 `Rmin` を考慮した経路追従と、外乱によって経路から外れた場合の復帰動作をブラウザ上で確認できます。

## Demo

GitHub Pages で以下から確認できます。

https://temesotejam.github.io/weipointotuijyuu2/

## Overview

このシミュレータでは、以下の流れで自律航行の経路追従を確認します。

1. 実コースのブイ座標をもとに通過順序を定義する
2. 各ブイの周辺に、ブイを安全に回るためのゲート列を生成する
3. 船の最小旋回半径 `Rmin` を考慮した円弧ゲートを配置する
4. 各ブイのゲート列の終端に、次のゲート列へ向きを整える整流区間を追加する
5. 船は生成されたゲート列を前方注視方式で追従する
6. 外乱により大きく経路から外れた場合は、Dubins 経路により復帰ゲートを生成する
7. 復帰が失敗した場合は再計算し、連続失敗時は安全退避モードに移行する

## Main Features

### 1. Gate generation around buoys

各ブイに対して、前後のブイの位置関係から外側方向を求めます。  
その外側方向に安全通過点を設定し、その点に接する `Rmin` 円弧上へ複数のゲートを配置します。

目的は、次の2つを同時に満たすことです。

- ブイに近づきすぎない
- 船の最小旋回半径より小さい急旋回を要求しない

### 2. Alignment section

ブイごとの円弧ゲート列を直接つなぐと、曲がり終わりで次ゲートへ向きを合わせるために膨らむことがあります。  
そのため、各ブイのゲート列の終端に、次のゲート列へ自然に接続するための整流ゲートを追加しています。

### 3. Path following

通常追従では、船の現在位置を追従パスへ射影し、少し先の前方注視点へ向かうように進みます。

ブイ付近では前方注視距離を短く、直線区間では長くすることで、以下を両立します。

- 直線区間での蛇行を抑える
- ブイ付近でのショートカットを抑える

### 4. Disturbance recovery using Dubins path

外乱により船が経路から大きく外れた場合、現在位置・現在方位から、元のゲート列の候補ゲートへ復帰する一時ゲート列を生成します。

復帰経路には Dubins path を用いています。

評価する候補は以下です。

- LSL
- RSR
- LSR
- RSL
- RLR
- LRL

ここで、

- `L`: 左旋回
- `R`: 右旋回
- `S`: 直進

を表します。

これにより、復帰経路でも `Rmin` を満たしたまま元のゲート列へ合流できます。

### 5. Recovery state machine

外乱復帰では、単純に横ずれだけを見るのではなく、状態遷移によって復帰を管理します。

主な状態は以下です。

- `NORMAL`: 通常ゲート追従
- `WARNING`: 経路から外れ気味だが、通常追従で復帰を試みる状態
- `RECOVERY`: Dubins 復帰ゲートを追従する状態
- `SAFE_ESCAPE`: 復帰に連続失敗した場合や危険接近時に、安全側へ退避する状態

### 6. Rmin fallback for safe escape

安全退避時に Dubins 経路が生成できない特殊な場合でも、直線的な折れ線経路には落とさず、以下のような `Rmin` を守る退避フォールバックを使います。

1. 現在方位からブイから離れる方向へ、`Rmin` 円弧で向きを整える
2. その後、ブイから離れる方向へ直進する

これにより、安全退避でも船の旋回能力を超えない経路を生成します。

## Simulation View

画面は主に以下の構成です。

- 全体表示: コース全体、ブイ、ゲート、船の航跡を表示
- 船中心拡大表示: 船を中心にした局所表示。船の周囲のゲートや経路を確認可能
- 操作パネル: 速度、`Rmin`、前方注視距離、復帰判定しきい値などを調整可能

## Key Parameters

主な調整パラメータは以下です。

| Parameter | Description |
|---|---|
| `Rmin` | 船の最小旋回半径 |
| `clearance` | ブイからの計画安全距離 |
| `gateCount` | 1つのブイ周りに配置するゲート数 |
| `alignCount` | 整流区間のゲート数 |
| `lookFar` | 直線区間での前方注視距離 |
| `lookNear` | ブイ付近での前方注視距離 |
| `replanThreshold` | 復帰計算を行う横ずれしきい値 |
| `emergencyThreshold` | 即時復帰を行う緊急横ずれしきい値 |
| `stuckTime` | 次ゲートに近づけていないと判断する時間 |
| `recoveryFailThreshold` | 復帰失敗と判断する横ずれしきい値 |
| `maxRetry` | 安全退避に移行するまでの復帰再計算回数 |

## Algorithm Summary

### Gate generation

対象ブイを `P`、前のブイを `P_prev`、次のブイを `P_next` とします。

```text
v_in  = normalize(P - P_prev)
v_out = normalize(P_next - P)

r_prev = normalize(P_prev - P)
r_next = normalize(P_next - P)

b_small = normalize(r_prev + r_next)
n = -b_small

P_contact = P + d_clear * n
C_turn = P + (d_clear - Rmin) * n
```

ここで、`n` は大きい角側の二等分線方向、`P_contact` はブイから `d_clear` 離れた計画接点、`C_turn` は `Rmin` 円の中心です。

ゲートは以下のように円弧上に配置します。

```text
G_i = C_turn + Rmin * [cos(theta_i), sin(theta_i)]
```

### Recovery planning

復帰計算では、現在の船の姿勢を始点、候補ゲートの姿勢を終点として Dubins 経路を計算します。

```text
q0 = (x0, y0, psi0)
q1 = (x1, y1, psi1)
```

候補ゲートごとに Dubins 経路長やゲート飛ばしペナルティなどを評価し、最も復帰しやすいゲートを選びます。

```text
score = L_dubins
      + skipPenalty
      + headingPenalty
      + closePenalty
      + buoyDangerPenalty
```

選ばれた Dubins 経路上に一時的な復帰ゲートを配置し、復帰完了後は元のゲート列追従へ戻ります。

## Recommended Development Flow

今後の開発では、以下の順で進める予定です。

1. 現在の GitHub Pages 版を基準版として固定する
2. アルゴリズム説明資料を作成する
3. 外乱条件ごとの評価項目を整理する
4. GPS 誤差・方位誤差をシミュレーションに追加する
5. 表示用コードと航法アルゴリズムを分離する
6. 実機向けの最小構成へ移植する

## Notes

このシミュレータは、実機アルゴリズムを検証するためのプロトタイプです。  
実機投入時には、以下の要素を追加で考慮する必要があります。

- GPS 誤差・欠測
- 方位センサの揺れ
- 水流・風
- 舵や推力の応答遅れ
- バッテリー電圧低下
- 通信遅延
- 速度や環境による実効 `Rmin` の変化

## License

未定です。必要に応じてライセンスを追加してください。
