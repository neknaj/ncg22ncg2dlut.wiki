# ncg22ncg2dlutの最適化 #7　演算回路を通信路に組み込む

64 bitのOR、AND、XORを計算してから1個を選ぶと、選択器までは3本の64 bitバスが要る。ところで、どの演算も入力は同じ $A$ と $B$ である。bit 0のORとbit 0のXORなら、入力も出力先も同じだ。

そこで、[前回](https://github.com/neknaj/ncg22ncg2dlut/wiki/Optimization-06)の選択条件を含む演算を、bitごとに縦に並べてみた。

## 3列で1 bit

[64 bitの論理演算回路を開く](https://neknaj.github.io/ncg2dlut_web/#c=z.eNrt18EJhDAQheE5ed5a9uxhYAe8iCjoXWzBFixmy0gz3i1gDztiBMFUEP9HwiRfAy9pPtXb6qGXl8i-gxwp4myXrft9y1UlnTHGj-bLQgyO4ziet6tn8uxz9lzvOI7jeL5-9oL6B8H3rS9wHMfxPJ0exHEcf_z731RNEn2B4ziOZ-j0II7j-DP9DxvZlAc)

上辺から $A_i$ と $B_i$ を入力し、下辺の中央から結果を取り出す。座標を1から数えると、bit $i$ の3列は左から $3i+1, 3i+2, 3i+3$ である。最下位bitを左端に置いた。

```text
          A   R   B
          ↓   ↓   ↓
          ├─→ f ←─┤
          ↓   ↕   ↓
enable →  ┼ → ┼ → ┼ → 次のbit
          ↓   ↓   ↓
          A   R'  B
```

中央上のセルには上から前段の結果 $R$、左右から $A_i,B_i$、下から選択信号 $s$ が来る。下出力は $s=1$ のとき $f(A_i,B_i)$、$s=0$ のとき $R$ とする。中央下のセルは選択信号を上と右へ、演算結果を下へ送る。中央の2セルを結ぶ辺には選択信号と演算結果が逆向きに流れる。

1段は3×2セルである。初期値を0とし、上からOR、AND、XORの順に結果を上書きする。左辺の2、4、6行目がそれぞれの選択信号で、複数を同時に1にすると下の段が優先される。64 bitで192×6＝1,152セル、LUTは7種類となった。

## 加減算

[加減算を追加した回路を開く](https://neknaj.github.io/ncg2dlut_web/#c=z.eNrt2cEJwjAUxvEcC17sBkVwgJoFAga8FEHQgzcRN_DmqQN4dYGu4AI95OwYzmEeaaBgJ3j9f-0jzW-Br232293GN6ejWRoj05uURV7Xn-fjfX45M53LkPjo4-37ITiO47hudzHXGFnvMeM9juM4rtdzL7j4gRDnry9wHMdxnU4P4jiOz_793zvnzURf4DiO4wqdHsRxHJ-nV7d0tSF0oeu-bVsUITQNjuM4rtulBdI4d4ipqrqWGfcFjuM4rs_zyKmw93I6XJYyOI7juG6XWa2slVaQ_0J5j-M4jmt3Y6wVT-cCeY_jOI7r9h_L78vA)

下に5行追加した。左辺の10行目をADD、11行目をSUBとする。両方0なら論理演算の結果を出力する。加減算には次式を使う。

$$A+(B \mathbin{\mathrm{XOR}} \underbrace{ss\ldots s}_{64\,\mathrm{bit}})+s$$

$s$ はSUBである。$s=1$ のとき $B$ の全bitを反転し、最下位の桁上がり入力を1にする。例えば $A=3,B=5$ なら下位64 bitは `0xfffffffffffffffe` となる。

全加算器のセルは左右から来た2 bitと下から来た桁上がりを加算する。和を下、桁上がりを右、上から来た論理演算の結果を左に出力する。加算中も論理演算の結果は隣の列を通って選択器まで届く。

192×11＝2,112セルである。入力6組と制御信号32通りの組合せについて、入力を327 tick保持した時点の結果と桁上がりを確認した。減算時の桁上がりは $A \ge B$ のとき1となる。327 tickはテストの観測時刻である。

## シフトとローテート

右に $d$ bitシフトするとき、出力 $i$ は入力 $i$ と $i+d$ から選べばよい。例えば $d=4$ なら、bit 0、4、8、…を1行、bit 1、5、9、…を次の行に割り当てる。同じ行では隣り合う選択器の間隔が4列になる。右から左へデータを渡し、左から右へ選択信号を配る。

この方式で64 bitの右シフトを試作した。移動量1、2、4、8、16、32に対し合計63行、両端を含めて66列である。各段の左端から選択信号を入力する。

ローテートでは、例えば4 bit右回転なら入力0〜3を出力60〜63に戻す。候補は段内の逆向き配線である。試作したシフト回路ではこの方向を選択信号が使うため、両者をどう配線するかが次の課題となる。
