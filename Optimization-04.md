# ncg22ncg2dlutの最適化 #4　24×24セルに256 Bを格納する

[前回](https://github.com/neknaj/ncg22ncg2dlut/wiki/Optimization-03)は64 bitの入出力時刻を揃えるために、記憶領域の外側に遅延線を配置した。今回は1 tickに1 bitずつ入出力する。64 bitのデータを連続して読み出すには、循環経路上に64 bitを連続して配置すればよい。

## 2,048 bitの循環経路を作る

幅W、高さHの格子には横に(W−1)H本、縦にW(H−1)本の辺がある。各辺で両方向に1 bitずつ保持できるので、内部の有向辺は計4WH−2W−2H本になる。記憶状態をモジュール内部で保持する場合、23×23セルでは2,024 bit、24×24セルでは2,208 bitが上限である。従って256 Bを格納できる最小の正方形は24×24セルである。

上2行を通信に使うと、残りの24×22セルには2,020本の有向辺がある。バースト版では左上の書込み制御に水平辺2組を割り当て、通信路の16セルで上下に往復する。

```text
2,020 − 2 × 2 + 16 × 2 = 2,048 bit
```

記憶に使う辺を両方向にたどれるようにすると、各頂点で入次数と出次数が一致する。連結なこのグラフからHierholzer法でオイラー閉路を求め、各セルでどの入力をどの出力へ接続するかを決定する。通信路の16セルでは、左右の通信中も下入力を下出力へ折り返している。

[24×24セルのバースト版を開く](https://neknaj.github.io/ncg2dlut_web/#c=z.eJzt0TFrAjEUwPE3O6WD0KUg7xv0PkGggYKIIMQvkCFfQKgdO75Rl5LZMaNuThk6dLjRbjfd0MHBUbciryKIcMPp0JO-hMcfcgR-d9d_es5Mb2hBAfDcw2Ed25q3H963r10NFYuIMMYIBOQ3fnNajBgv6bX3axXgzns_hpQSlmUJpD9x7dZAJkf0vm5T0to55wCM-T2_ugCIiJXVwwGPmtgVz2Q13_K8TWeLj6_vXd2qkC1t8fJz6f3z8lc2Of_PswKRMXmuB27EU-VobFUI1hbF0f_nHvE3wyX-26j4xS9-8Ytf_OIXv_ib4fpn_s7jYavAT7LlzVTxG4SwB4Y1Bik)

## 64 bitの転送に何tickかかるか

初期の単一閉路版は1 bitごとにIDを照合した。1 bitに21 tickかかるので、1語の読出しに1,344 tickかかる。バースト版は選択状態と書込み指定を2 tick周期の帰還で保持する。偶数tickと奇数tickの両方に同じ指定を与えるため、IDの各ビットを2 tickずつ送信する。

左辺の上から1番目を要求入力兼データ出力、2番目をシリアル入力とする。単体では要求開始から23 tick後に先頭ビットが出力される。以降は毎tick出力されるので、最終ビットは23 + 63 = 86 tick後に得られる。

| 256 Bの構成 | 循環周期 | 位相待ちの平均 | 要求から最終ビットまで | 平均読出し時間 |
|---|---:|---:|---:|---:|
| 単一閉路・ビット単位 | 2,048 | 1,023.5 | 1,344 | 2,367.5 |
| 単一閉路・バースト | 2,048 | 1,023.5 | 86 | 1,109.5 |
| 4バンク・24×32セル | 512 | 255.5 | 86 | 341.5 |

単位はtick。単体の要求可能時刻が循環周期内で一様に分布する場合の計算値である。転送を高速化すると、単一閉路では読出し時間の約92%を位相待ちが占める。

## 64 Bを1バンクとする

12×12セルの内部有向辺は528本ある。先頭行から水平辺8組を除くと512本になる。この閉路を共通の記憶回路として、固定容量版と連結版を作った。

| 構成 | 寸法 | 容量 | bit/セル | 連続要求の間隔 |
|---|---:|---:|---:|---:|
| 従来の4バンク版 | 24×32 | 256 B | 2.67 | 80 tick |
| [固定容量版](https://neknaj.github.io/ncg2dlut_web/#c=z.eJzt2CFrw0AYBuD7CScns_yCXX5BoB_MbKWBlPoRaiZHpk-ePXe6YoTaQSHVkWfjoqfKbFXL-Jq1YxsLbRb5fuHlFQdP_Dse3UZ0N02FFIJzI9q7-uzr2csoWt0_xuKPi6cJR-uq4ghBdFEonB9iwiX5-fuphTFE3sPv9uPk4Ymj7eK1qt-2fVu6aJ02z_tTS-fStGngn-f_ev9vw4cPHz58-PDhw4cPHz78b36g2k86fonWg7XkPzgHv9v_2ifIh0veJwZqQWSM9_C7_SBT-SFFtlFlvhuqeauytq7hw4cPHz58-PDhw4cPH_4PPys2Ki93vRt-L38STxIOrxFtLrvjPhIUQaFKVR5ba62ttRZ-t_8Bbv_qlA) | 48×24 | 512 B | 3.56 | 72 tick |
| [連結版](https://neknaj.github.io/ncg2dlut_web/#c=z.eJzzc3Y3cvEJDWEQYGAAYQkGCJCB0he32XbHmHBudmDAATo6OpRWrVrF0MHQkfYu7R0yrbRKaRU5NKp-GpvPwCCYlpZWznDgwAGlR48eMXQ4nFB6lfQKLK-kpEQqfeCAg0NSUlISKGjA4lQ238HBweHRIyTzHUIDQVhgQsgVEJ4w4QoYMzC4uBCFXZTSwLhDaZXLmbR3AjOMdoXcKfsHilgXlzNnaG2-Q2BSMQg3TFy0-cjVZ9_JpWHmwmmBGTNCQu7coZf5GPKU0qPmj5o_av6o-aPmj5pPQ_MVDCFQYAZIxmgX1WgBkA0zZtDa_NH252j7c7T9OXTLn1HzR80fNX_U_FHzR6b5Q739CQC_x9AC) | 24×28 | 256 B | 3.05 | 80 tick |

固定容量版は上辺と下辺に4ポートずつ配置した。各ポートでデータを入出力し、その右隣から書込み許可信号を1 tick先行して与える。バンク選択と転送長の管理を行う外部コントローラの面積は別に計上する。

連結版は12×14セルのバンクを縦横2個ずつ配置した。ID照合とバースト制御を含む。左右のバンクで通信路を共有し、左辺の上から1、2番目と15、16番目の2系統で4バンクを駆動する。右列は片道12 tick遠いので、格納位相を12 tickずらす。要求から最終ビットまでの時間は左列が86 tick、右列が110 tickである。

## 何故80 tick間隔で要求できるのか

連結版では語番号の下位2 bitでバンクを選ぶ。80 tickごとに次の語を要求すると、同じバンクに戻るのは320 tick後である。64 bit単位では5語分進む。1バンクに8語を格納するので、同じバンクの連続する8語は次の順に配置される。

```text
語番号           0   4   8  12  16  20  24  28
閉路上の区間     0   5   2   7   4   1   6   3
```

5と8は互いに素なので全区間を1回ずつ使用する。偶数語と奇数語は別の通信路を使用し、同じ通信路への要求間隔は160 tickになる。この配置で同一モジュール内の連続読出しと連続書込みを行った。

## 動作確認

固定容量版の全64語と連結版2台の各32語について、初期値、書込み後の値、反転値で上書きした結果をRustで照合した。各単体の生成バイナリはWeb版のWasmランタイムでも全語の書込みと読出しを確認した。

[生成方法と端子の仕様](https://github.com/neknaj/ncg22ncg2dlut/blob/46327cb/Memory.md)・[連結試験](https://github.com/neknaj/ncg22ncg2dlut/blob/46327cb/core/tests/arrays.rs)
