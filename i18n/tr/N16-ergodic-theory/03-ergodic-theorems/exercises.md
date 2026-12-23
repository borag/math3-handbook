---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/03-ergodic-theorems/exercises.md
source_hash: "491c4185"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bkh-permutation {level=1}
$T$, sonlu bir kümenin bir permütasyonu olsun. Her $x$ noktası için $\lim_N A_N f(x)$'i bulun.
:::

::: exercise exr:bkh-axis {level=1}
$U$, $\mathbb{R}^3$'ün, $u$ birim vektöründen geçen eksen çevresinde bir $\varphi \in (0, 2\pi)$ açısı kadar dönmesi olsun. $H^U$ ve $Pf$'yi bulun ve $\lVert A_N f - Pf \rVert$'yi hesaplayın.
:::

::: exercise exr:bkh-no-limit {level=1}
$[0, 1)$ içinde, ilk $N$ ikili basamağı arasında $1$ basamağının oranının alt limiti $0$ ve üst limiti $1$ olan bir sayı bulun.
:::

::: exercise exr:bkh-third {level=1}
$R_{1/3}$ dönmesi için $\mathcal{I}$ ve $\mathbb{E}[f \mid \mathcal{I}]$'yi bulun. $f = e_k$ için sonuç nedir?
:::

::: exercise exr:bkh-lp {level=2}
@cor:bkh-lp sonucunu ispatlayın.
:::

::: exercise exr:bkh-zero {level=2}
$f \ge 0$ integrallenebilir olsun ve hemen her yerde $A_N f \to 0$ olsun. Hemen her yerde $f = 0$ olduğunu ispatlayın. $f$'nin integrallenebilir olması gerekli midir?
:::

::: exercise exr:bkh-next-term {level=2}
$f \in L^1(\mu)$ olsun. Hemen hemen her $x$ için $\frac1n f(T^n x) \to 0$ olduğunu ispatlayın.
:::

::: exercise exr:bkh-infinite {level=2}
Sistem ergodik olsun ve $f \ge 0$, $\int f \, d\mu = \infty$ olan ölçülebilir bir fonksiyon olsun. Hemen her yerde $A_N f \to \infty$ olduğunu ispatlayın.
:::

::: exercise exr:bkh-every-base {level=2}
Hemen hemen her sayının aynı anda bütün $b \ge 2$ tabanlarında normal olduğunu ispatlayın.
:::

::: exercise exr:bkh-past {level=3}
$T$ tersinir ve $f \in L^1(\mu)$ olsun. Hemen hemen her $x$ için, $f$'nin $x, T^{-1}x, T^{-2}x, \dots$ boyunca ortalamalarının limitinin $A_N f(x)$'inkiyle aynı olduğunu ispatlayın.
:::

::: exercise exr:bkh-transfer {level=3}
$g$ ölçülebilir olsun ve $f = g \circ T - g$ integrallenebilir olsun. $\int f \, d\mu = 0$ olduğunu ispatlayın. $g$ fonksiyonu integrallenebilir olmayabilir.
:::

::: exercise exr:bkh-differences {level=3}
$n_1 < n_2 < \dots$ pozitif tam sayılar, $A \in \mathcal{B}$ ve $\varepsilon > 0$ olsun. $\mu(A \cap T^{-(n_j - n_i)}A) > \mu(A)^2 - \varepsilon$ olan $i < j$ bulunduğunu ispatlayın. Buradan @thm:bkh-khinchin teoremini çıkarın.
:::

::: exercise exr:bkh-return-to-zero {level=3}
Sistem ergodik olsun ve $f : X \to \mathbb{Z}$, $\int f \, d\mu = 0$ olan integrallenebilir bir fonksiyon olsun. Hemen hemen her $x$ için $S_n f(x)$ toplamının sonsuz çoklukta $n$ için $0$ olduğunu ispatlayın. İpucu: $A$, bütün $n \ge 1$ için $S_n f \ne 0$ olan küme olsun ve $A$'ya uğrama anlarındaki toplamları karşılaştırın.
:::

::: exercise exr:bkh-zero-exponent {level=3}
Bağımsız rastgele matrisler, satırları $(2, 0), (0, \frac12)$ ve $(0, 1), (1, 0)$ olan iki matristen birine, her birine $\frac12$ olasılıkla, eşittir. En büyük Lyapunov üssünün $0$ olduğunu ispatlayın.
:::

::: exercise exr:bkh-no-rate {level=4 source=krengel1978}
$\alpha$ irrasyonel olsun ve $a_N \to 0$ olan $a_N > 0$ sayıları verilsin. $R_\alpha$ dönmesi için, $\int f \, dm = 0$ olan ve her $x$'te $\limsup_N \frac{1}{a_N} \lvert A_N f(x) \rvert = \infty$ olan sürekli bir $f : \mathbb{T} \to \mathbb{C}$ kurun.
:::

::: exercise exr:bkh-wiener-wintner {level=4 source=wienerwintner1941}
@thm:bkh-wiener-wintner teoremini ikiye katlama dönüşümü için ispatlayın. İpucu: önce $\lvert u_n \rvert \le 1$ ve $1 \le H \le N$ için şunu gösterin:
$$ \Big\lvert \frac1N \sum_{n=0}^{N-1} u_n \Big\rvert^2 \le \frac{N + H}{N} \bigg( \frac1H + \frac2H \sum_{h=1}^{H-1} \Big\lvert \frac1N \sum_{n=0}^{N-h-1} u_{n+h} \overline{u_n} \Big\rvert \bigg) . $$
:::

::: exercise exr:bkh-fibonacci-run {level=2 compute=true}
@ex:bkh-fibonacci örneğindeki matrislerin en büyük üssünü $10^7$ adımdan, @sec:bkh-computing kısmının kullanmadığı bir tohumla hesaplayın. Hatayı, bilinen değeri kullanmadan kestirin.
:::

::: exercise exr:bkh-lean {level=2 lean=true}
$a_n \ge 0$ ve bütün $m, n$ için $a_{m+n} \le a_m + a_n$ ise $\frac{a_n}{n}$'nin yakınsadığını Mathlib ile Lean'de ispatlayın.
:::

## Konuşalım

Bir arkadaşınız art arda on tura attı. “Ortalamalar $\frac12$'ye yakınsar,” diyor, “demek ki şimdi yazı daha sık gelmeli.” Güçlü yasa sonraki atışlar hakkında ne söyler ve ortalama yolunu nasıl geri bulur?
