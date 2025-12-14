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

隠れ層の入力電流ダイナミクスは，以下のような微分方程式で表される．
```math
\tau_j\frac{\partial\mathbf{j}^l(t)}{\partial t} = -\kappa_j\mathbf{j}^l(t)
    + \phi_e \left( -\mathbf{e}_{gen}^l(t) - \mathbf{e}_{disc}^l(t) + \mathbf{E}_{gen}^l\cdot\mathbf{e}_{gen}^{l-1}(t) + \mathbf{E}_{disc}^l\cdot\mathbf{e}_{disc}^{l+1}(t) \right)
```
$\Delta t$に対する更新則は次のようになる．
```math
\mathbf{j}^l(t+\Delta t)
        =\mathbf{j}^l(t) +\frac{\Delta t}{\tau_j}\left( -\kappa_j\mathbf{j}^l(t)
        + \phi_e \left( 
    -\mathbf{e}_{gen}^l(t) - \mathbf{e}_{disc}^l(t) 
    + \mathbf{E}_{gen}^l\cdot\mathbf{e}_{gen}^{l-1}(t) + \mathbf{E}_{disc}^l\cdot\mathbf{e}_{disc}^{l+1}(t) \right)\right)
```

学習の際に入力層や出力層をデータにクランプ（固定）する場合がある．そのときは第0層と第$`L+1`$層を追加してデータ層とする．この2つの層はデータをスパイクとして保持しているため，予測誤差トレースを電流ダイナミクスに通してもう一度スパイクに戻す必要がある．
```math
\mathbf{j}^0(t+\Delta t)=\mathbf{j}^0(t)+\frac{\Delta t}{\tau_j}\left(-\kappa_j\mathbf{j}^0(t)+\left(\mathbf{W}^1\cdot\mathbf{s}^1(t)\right)\right)
```
```math
\left(\mathbf{v}^0(t),\;\mathbf{s}^0(t)\right)=f_{snm}\left(\mathbf{v}^0(t),\;\mathbf{j}^0(t)\right)
```
```math
\mathbf{e}^0=\left(\mathbf{z}^0(t)-\mathbf{z}_{gen}^0\right),\quad \mathbf{z}_{gen}^0=\mathbf{s}^0(t)
```
```math
\mathbf{j}^{L+1}(t+\Delta t)=\mathbf{j}^{L+1}(t)+\frac{\Delta t}{\tau_j}\left(-\kappa_j\mathbf{j}^{L+1}(t)+\left(\mathbf{V}^L\cdot\mathbf{s}^L(t)\right)\right)
```
```math
\left(\mathbf{v}^{L+1}(t),\;\mathbf{s}^{L+1}(t)\right)=f_{snm}\left(\mathbf{v}^{L+1}(t),\;\mathbf{j}^{L+1}(t)\right)
```
```math
\mathbf{e}^{L+1}=\left(\mathbf{z}^{L+1}(t)-\mathbf{z}_{disc}^{L+1}\right),\quad \mathbf{z}_{disc}^{L+1}=\mathbf{s}^{L+1}(t)
```