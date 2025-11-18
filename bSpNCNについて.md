# 概要
- 予測符号化を取り入れたトップダウン予測符号化スパイキングニューラルネットワーク "SpNCN" を，双方向予測符号化に拡張する
- 価値ニューロン・生成的予測誤差ニューロン・識別的予測符号化ニューロンの3つで構成される

# 価値ニューロン
価値ニューロンへは電流$`j`$が入力されており，次の微分方程式によって表現される．
価値ニューロンにはパラメータ膜電位 $`\mathbf{v}`$ があり，入力電流 $\mathbf{j}^l(t)$ に応じて時間変化し，以下の微分方程式で記述される．
```math
\tau_m\frac{\partial\mathbf{v}^l}{\partial t}=-\gamma_m\mathbf{v}^l(t)+R_m\mathbf{j}^l(t)
```
ただし，$`\tau_m`$は漏れの時間スケールを扱う膜時定数で，$`\gamma_m`$は漏れの強さ，$`R_m`$は膜抵抗である．膜電位が特定の閾値 $`\mathbf{v}_{thr}`$ を超えると，ニューロンは発火し，デジタル値「1」を出力する．発火後，膜電位はリセットされる．また，電圧$`\mathbf{v}^l(t)`$はオイラー法を用いて離散化され，微小時間$`\Delta t`$に対して更新される．
```math
\mathbf{v}^l(t+\Delta t)=\mathbf{v}^l(t)+\frac{\Delta t}{\tau_m}(-\gamma_m\mathbf{v}^l(t)+R_m\mathbf{j}^l(t))
```
離散的なスパイク列 $\mathbf{s}^l(t)$ は，時間定数 $\tau_{tr}$ を持つローパスフィルタによって滑らかな連続値（トレース） $\mathbf{z}^l(t)$ に変換される．
```math
\mathbf{z}^l(t) = \mathbf{z}^l(t) + \left(-\frac{\mathbf{z}^l(t)}{\tau_{tr}} + \mathbf{s}^l(t)\right)
```