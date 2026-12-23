---
title: "Modifikasyonlar"
source: content/P4-stochastic-processes/10-brownian-construction/02-bmc-modifications.md
source_hash: "13c81c8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aynı olasılık uzayı üzerindeki iki süreç zayıf bir anlamda, sabit tutulan her bir anda, ya da güçlü bir anlamda, bütün yol boyunca uyuşabilir.

::: definition def:bmc-modification (Modifikasyon)
$X = (X_t)_{t \in T}$ ve $Y = (Y_t)_{t \in T}$, aynı olasılık uzayı üzerinde, değerleri aynı uzayda olan süreçler olsun. Her bir $t \in T$ için $\mathbb{P}(X_t = Y_t) = 1$ ise $Y$'ye, $X$ ile verilen **sürecin modifikasyonu** (modification of a process) denir; ona $X$'in bir versiyonu da denir.
:::

::: lean def:bmc-modification
:::

::: definition def:bmc-indistinguishable (Ayırt edilemez süreçler)
Bütün $\omega \in \Omega_0$ ve bütün $t \in T$ için $X_t(\omega) = Y_t(\omega)$ olacak biçimde, $\mathbb{P}(\Omega_0) = 1$ olan bir $\Omega_0$ olayı varsa $X$ ve $Y$ süreçlerine **ayırt edilemez** (indistinguishable) denir.
:::

::: lean def:bmc-indistinguishable
:::

Birinci tanımda $\{X_t \ne Y_t\}$ sıfır ölçülü kümesi $t$'ye bağlı olabilir. İkincisinde tek bir sıfır ölçülü küme bütün anlar için yeter. Bir $\Omega_0$ olayı isteriz, çünkü $T$ sayılamaz olduğunda $\{X_t = Y_t \text{, bütün } t \text{ için}\}$ kümesi bir olay olmayabilir.

Ayırt edilemez süreçler birbirinin modifikasyonudur. Bir modifikasyonun sonlu boyutlu dağılımları sürecinkilerle aynıdır: $t_1, \ldots, t_m$ için $(X_{t_i})$ ve $(Y_{t_i})$ vektörleri, $m$ tane sıfır ölçülü kümenin bir birleşiminin dışında uyuşur.

::: example ex:bmc-jump (Sıçraması olan bir modifikasyon)
$B$ her yolu sürekli olan bir Brown hareketi, $U$, $[0, 1]$ üzerinde düzgün ve $B$'den bağımsız olsun ve $B'_t = B_t + \mathbf{1}_{\{t = U\}}$ koyun. Her bir $t$ için $\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(U = t) = 0$'dır, dolayısıyla $B'$, $B$'nin bir modifikasyonudur. Ama $B'$'nün her yolu $B$'nin yolundan yalnız bir anda, $U(\omega)$'da farklıdır. Dolayısıyla $\{B'_t = B_t \text{, bütün } t \text{ için}\}$ boştur ve ikisi ayırt edilemez değildir. @fig:bmc-modification içindeki resim tek bir yol ikilisi gösterir.
:::

::: figure fig:bmc-modification {fig=p4-bmc-modification width=1.0 panels=2}
(a)'da simüle edilmiş bir $B$ Brown yolu ve (b)'de onun $B'$ modifikasyonu, numpy tohumu $3$ ile. $B'$'nün yolunun, burada $U = 0.832$ olan rastgele $U$ anındaki değeri $B_U + 1$'dir ve bütün öteki anlarda $B$ ile uyuşur.
:::

Sabit anlardan oluşan bir ızgara sıçramayı $1$ olasılıkla kaçırır. Sıçrama, bütün anlara bakan birine görünür; zaman değişkenine göre süreklilik ise onu dışlar.

::: proposition prop:bmc-indistinguishable (Düzenli modifikasyonlar ayırt edilemez)
$X$ ve $Y$, $[0, \infty)$ üzerinde gerçek süreçler ve $Y$, $X$'in bir modifikasyonu olsun. $X$'in hemen hemen her yolu ve $Y$'nin hemen hemen her yolu sağdan sürekliyse $X$ ve $Y$ ayırt edilemezdir.
:::

::: proof
$\Omega_0$, olasılığı $1$ olan ve üzerinde şu üç şeyin geçerli olduğu bir olay olsun: $X$'in yolu sağdan süreklidir, $Y$'nin yolu sağdan süreklidir ve bütün rasyonel $q \ge 0$ için $X_q = Y_q$'dur. Son koşul, olasılığı $1$ olan olayların sayılabilir bir kesişimidir, dolayısıyla böyle bir olay vardır. $\omega \in \Omega_0$ ve $t \ge 0$ olsun. $q_n \to t$ olan rasyonel $q_n > t$ sayıları seçin. O zaman
$$ X_t(\omega) = \lim_n X_{q_n}(\omega) = \lim_n Y_{q_n}(\omega) = Y_t(\omega) . $$
:::

::: lean prop:bmc-indistinguishable
:::

Aynı ispat, yolları sürekli olan süreçler için $[0, 1]^d$ üzerinde de işler, çünkü rasyonel noktalar yoğundur. Dolayısıyla bir sürecin, ayırt edilemezlik farkıyla, en çok bir sürekli modifikasyonu vardır. Geriye bir tane bulmak kalır.

İki sürecin de sağdan sürekli olması, yani sürekliliğin aynı yandan olması gerekir. $N$ Poisson süreci ve onun $N_{t-}$ sol limitleri, biri sağdan sürekli, öteki soldan sürekli olmak üzere, birbirinin modifikasyonudur ve @exr:bmc-left-limits bunların ayırt edilemez olmadığını gösterir.

::: check chk:bmc-modifications
1. $T$ sayılabilir olsun. $X$'in bir modifikasyonunun $X$'ten ayırt edilemez olduğunu gösterin.
2. $Z \sim N(0, 1)$, $X_t = tZ$ ve $Y_t = -tZ$ olsun. $X$ ve $Y$'nin sonlu boyutlu dağılımları aynı mıdır? $Y$, $X$'in bir modifikasyonu mudur?
3. @ex:bmc-jump örneğinde $U$, $\frac13$ ve $\frac23$ değerlerinin her birini $\frac12$ olasılıkla alsın. $B'$ yine $B$'nin bir modifikasyonu mudur?
:::
