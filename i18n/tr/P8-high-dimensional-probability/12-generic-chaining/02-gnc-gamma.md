---
title: Kabul edilebilir diziler
source: content/P8-high-dimensional-probability/12-generic-chaining/02-gnc-gamma.md
source_hash: "f5de6357"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T$, Bölüm 10'daki gibi, $d$ uzaklığı ile verilen boş olmayan bir küme olsun. Sonlu bir $V \subseteq T$ kümesi için $d(t, V) = \min_{s \in V} d(s, t)$ yazarız.

::: definition def:gnc-gamma (Kabul edilebilir dizi ve $\gamma_2$) {lean="none: a new tie, planned for this chapter"}
$T$'nin alt kümelerinden oluşan ve aşağıdaki koşulu sağlayan bir $T_0 \subseteq T_1 \subseteq T_2 \subseteq \cdots$ dizisine $T$'nin bir **kabul edilebilir dizi**si (admissible sequence) denir:
$$ \lvert T_0 \rvert = 1 , \qquad 1 \le \lvert T_n \rvert \le 2^{2^n} \quad (n \ge 1) . $$
$T$'nin **$\gamma_2$ fonksiyoneli** (γ₂ functional) şu sayıdır:
$$ \gamma_2(T, d) = \inf \, \sup_{t \in T} \, \sum_{n=0}^\infty 2^{n/2} d(t, T_n) \in [0, \infty] , $$ {#eq:gnc-gamma}
burada infimum $T$'nin bütün kabul edilebilir dizileri üzerinden alınır.
:::

$2$ indisi $e^{-u^2}$ kuyruğuna aittir. $2^{2^n} \cdot 2^{2^n} = 2^{2^{n+1}}$ olduğundan, $n + 1$ düzeyinde $n$ düzeyinin bütün ikilileri için yer vardır ve indisi $1$ kaydırmak yalnızca $\sqrt2$ çarpanına mal olur. @fig:gnc-sequence, ince bir parçası olan bir bölge için ilk kümeleri gösteriyor.

::: figure fig:gnc-sequence {fig=p8-gnc-sequence width=1.0 panels=3}
Düzlemdeki bir bölge için kabul edilebilir bir dizinin $T_0$, $T_1$ ve $T_2$ kümeleri; sırasıyla $1$, $4$ ve $16$ noktaları vardır. Her doğru parçası bölgenin küçük bir noktasını kümenin en yakın noktasına birleştirir. Bölgenin yalnızca bazı noktaları gösterilmiştir.
:::

$T_0 = \{t_0\}$ ise toplamın $n = 0$ terimi $d(t, t_0)$ olur. İki noktanın uzaklığı en çok $t_0$'a uzaklıklarının toplamı kadardır, dolayısıyla
$$ \Delta(T) \le 2 \, \gamma_2(T, d) . $$ {#eq:gnc-diameter}
Bütün uzaklıklar $0$ ise $\gamma_2(T, d) = 0$ olur.

## Üst sınır

::: theorem thm:gnc-upper (Jenerik zincirleme ile sınır) {lean="none: it needs the sub-Gaussian norm, which Mathlib does not have"}
$(X_t)_{t \in T}$ süreci $d$ için $K$ sabitiyle alt Gauss artışlı olsun. O zaman
$$ \mathbb{E} \sup_{s, t \in T} \lvert X_s - X_t \rvert \le 7 K \, \gamma_2(T, d) . $$ {#eq:gnc-upper-pairs}
Süreç merkezlenmişse
$$ \mathbb{E} \sup_{t \in T} X_t \le 3.5 \, K \, \gamma_2(T, d) . $$ {#eq:gnc-upper}
@eq:chn-exponential sağlanıyorsa her iki sınırda da $K$ yerine $\sqrt2$ konabilir.
:::

Sonsuz bir $T$ için @eq:gnc-upper-pairs içindeki supremum @eq:chn-sup-finite kuralına uyar: sol taraf, $T$'nin bütün sonlu alt kümeleri üzerinden beklenen değerlerin supremumudur. Ayrılabilir bir süreç için bu, supremumun beklenen değeridir.

Fikir şudur: $n$ düzeyinde en çok $2^{(3/2) 2^n}$ bağ vardır ve eşikteki $2^{n/2}$ çarpanı, ortak bir $u$ çarpanıyla bütün $n$ için bu sayıyı yener.

::: proof
$\gamma_2(T, d) < \infty$ olduğunu varsayabiliriz. $S = \sup_t \sum_n 2^{n/2} d(t, T_n) < \infty$ olan kabul edilebilir bir dizi alalım. $t \in T$ için $\pi_n(t)$, $T_n$'nin $d(t, \pi_n(t)) = d(t, T_n)$ koşulunu sağlayan bir noktası olsun. Böylece bütün $t$ için $\pi_0(t) = t_0$ olur.

*İyi olay.* $u > 0$ olsun. $n \ge 1$ düzeyinin bir bağı, bir $(v, w) \in T_n \times T_{n-1}$ ikilisidir. Böyle ikililerin sayısı en çok $2^{2^n} \cdot 2^{2^{n-1}} = 2^{(3/2) 2^n}$ kadardır. @thm:sgv-equivalence gereğince
$$ \mathbb{P}\big( \lvert X_v - X_w \rvert > u K 2^{n/2} d(v, w) \big) \le 2 e^{-u^2 2^n} . $$
$d(v, w) = 0$ için bu geçerlidir, çünkü hemen hemen kesin olarak $X_v = X_w$ olur. Dolayısıyla bu eşitsizliklerden birinin, bir düzeyin bir bağı için bozulma olasılığı en çok şudur:
$$ G(u) = 2 \sum_{n=1}^\infty 2^{(3/2) 2^n} e^{-u^2 2^n} = 2 \sum_{n=1}^\infty \exp\Big( - 2^n \big( u^2 - \tfrac32 \log 2 \big) \Big) . $$ {#eq:gnc-failure}

*Bir nokta.* Hiçbir bağda eşitsizliğin bozulmadığını varsayalım. $t \in T$ ve $m \ge 1$ için
$$ \lvert X_{\pi_m(t)} - X_{t_0} \rvert \le \sum_{n=1}^m \lvert X_{\pi_n(t)} - X_{\pi_{n-1}(t)} \rvert \le u K \sum_{n=1}^m 2^{n/2} \big( d(t, T_n) + d(t, T_{n-1}) \big) \le (1 + \sqrt2) \, u K S , $$ {#eq:gnc-chain}
çünkü $2^{n/2} = \sqrt2 \cdot 2^{(n-1)/2}$. Sağ taraf $t$'ye ya da $m$'ye bağlı değildir.

*Limit.* $d(t, T_m) \le 2^{-m/2} S$ olduğundan $\mathbb{P}( \lvert X_t - X_{\pi_m(t)} \rvert > 2^{-m/4} K S ) \le 2 \exp(-2^{m/2})$ elde ederiz. @thm:borel-cantelli-first gereğince, sabit tutulan her $t$ için hemen hemen kesin olarak $X_{\pi_m(t)} \to X_t$ olur.

*Beklenen değer.* $F \subseteq T$ sonlu ve $Z = \max_{t \in F} \lvert X_t - X_{t_0} \rvert$ olsun. Son iki adım gereğince $\mathbb{P}(Z > (1 + \sqrt2) u K S) \le \min(1, G(u))$ olur. Sayısal integrasyon şunu verir:
$$ \mathbb{E} Z \le (1 + \sqrt2) K S \int_0^\infty \min(1, G(u)) \, du < 3.4 \, K S . $$
$s, t \in F$ için $\lvert X_s - X_t \rvert \le 2Z$ olur. Merkezlenmiş durumda $\mathbb{E} \max_F X_t = \mathbb{E} \max_F (X_t - X_{t_0}) \le \mathbb{E} Z$ olur. Önce $F$ üzerinden supremumu, sonra kabul edilebilir diziler üzerinden infimumu alalım.

@eq:chn-exponential sağlanıyorsa Chernoff sınırı, ispattaki kuyrukları $K$ yerine $\sqrt2$ ile verir.
:::

@ex:gnc-first-points içindeki noktalar için bu, her $n$ için $\mathbb{E} \max_k X_k \le 3.5 \cdot \sqrt2 \cdot 5.8 < 29$ verir. @prop:chn-gap içindeki birleşim sınırı $2.1$ verir.

@thm:chn-tails içinde olduğu gibi, büyük bir sapma yalnızca çapa mal olur.

::: corollary cor:gnc-tail (Kuyruk ve ikinci moment) {lean="none: it rests on thm:gnc-upper"}
$(X_t)_{t \in T}$, $d$ için $K$ sabitiyle alt Gauss artışlı, ayrılabilir bir süreç olsun; $\gamma_2(T, d) < \infty$ ve $Y = \sup_{s, t} \lvert X_s - X_t \rvert$ olsun. Her $u \ge 0$ için, olasılığı en çok $2 e^{-u^2}$ olan bir istisna dışında,
$$ Y \le 9 K \big( \gamma_2(T, d) + u \, \Delta(T) \big) . $$ {#eq:gnc-tail}
Ayrıca $( \mathbb{E} Y^2 )^{1/2} \le 40 K \, \gamma_2(T, d)$ olur.
:::

$2^n < u^2$ olan ilk düzeylerin bağlarının yerine $t_0$'dan çıkan bir bağ konur (@exr:gnc-tail).

## Entropi integrali ile karşılaştırma

::: proposition prop:gnc-dudley ($\gamma_2$ entropi integrali ile sınırlıdır) {lean="none: a tie would need covering numbers with open balls"}
$d$ uzaklığı ile verilen boş olmayan her $T$ kümesi için
$$ \gamma_2(T, d) \le 9 \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$
:::

İspat @exr:gnc-dudley alıştırmasındadır. Dolayısıyla @thm:gnc-upper, sabit farkıyla, @thm:chn-dudley sonucunu içerir. @ex:gnc-first-points gereğince karşıtı yanlıştır.

::: example ex:gnc-equal (Uzaklıkları eşit $N$ nokta)
$T$'nin $N \ge 2$ noktası olsun ve bunların herhangi ikisi arasındaki bütün uzaklıklar $a$ olsun. Entropi integrali $a \sqrt{\log N}$ olur. $0$ düzeyinde ve $2^{2^n} < N$ olan sonraki her düzeyde, bir noktanın $T_n$'ye uzaklığı $a$'dır. Dolayısıyla $\gamma_2(T, d)$, bu düzeyler üzerinden $2^{n/2}$ toplamının $a$ katıdır ve bu toplam $a \sqrt{\log N}$ mertebesindedir (@exr:gnc-equal). $a = \sqrt2$ için bu uzaklıkları veren Gauss süreci $g_1, \ldots, g_N$ olur. $N = 1000$ için entropi integrali $3.72$, $\gamma_2(T, d) = 10.24$ ve $\mathbb{E} \max_i g_i = 3.24$ olur.
:::

::: example ex:gnc-tree (Yaprakları farklı derinlikte olan bir ağaç)
$h \ge 1$ olsun. Bir ağacın iç düğümleri $v_0, \ldots, v_h$ olsun ve $v_{k+1}$, $v_k$'nin bir çocuğu olsun. Ayrıca $v_k$'nin çocuk olarak $2^{2^k}$ yaprağı, $v_h$'nin de bir $x$ yaprağı daha vardır. $T$ bütün yaprakların kümesi olsun. Kökten gelen yolları $v_k$'de ayrılan iki yaprağın uzaklığı $2^{-k/2}$ olur.

$T_0 = \{x\}$ olsun ve $n \ge 1$ için $T_n$, $x$'i ve $v_0, \ldots, v_{n-1}$ düğümlerinin yapraklarını içersin. O zaman $\lvert T_n \rvert \le 1 + 2^{2^0} + \cdots + 2^{2^{n-1}} \le 2^{2^n}$ olur. $v_k$'nin bir yaprağının $x$'e uzaklığı $2^{-k/2}$'dir ve bu yaprak $n > k$ için $T_n$'dedir. Dolayısıyla toplamı $\sum_{n \le k} 2^{n/2} \, 2^{-k/2} < 3.42$ olur. Buradan her $h$ için $\gamma_2(T, d) < 3.42$ elde ederiz. @eq:gnc-diameter gereğince bu değer en az $\frac12$'dir, yani hiçbir dizi $7$ çarpanından daha büyük bir çarpanla daha iyi olamaz. Entropi integrali $h$ ile büyür: $2^{-k/2} < \varepsilon \le 2^{-(k-1)/2}$ için $v_{k-1}$'in her yaprağı kendi yuvarını gerektirir. Dolayısıyla her $k \le h$ en az $\sqrt{\log 2} \, (1 - 2^{-1/2}) = 0.24$ ekler.
:::

@fig:gnc-two-sums, bu örneğin $2^{n/2} d(t, T_n)$ sayılarını gösteriyor. Entropi sınırı sütun maksimumlarını toplar. Jenerik zincirleme en büyük satır toplamını alır.

::: figure fig:gnc-two-sums {fig=p8-gnc-two-sums width=0.8}
@ex:gnc-tree içinde, $v_k$'nin bir $t$ yaprağı için $2^{n/2} d(t, T_n)$ sayıları; burada $h = 3$. Tablonun altında, toplamı $4$ olan sütun maksimumları vardır. Sağda satır toplamları vardır ve en büyüğü $2.56$'dır.
:::

## Bölüntüler

Kısım 12.5'teki alt sınır $T$'yi gitgide küçülen kümelere ayırır. Bunun için aşağıdaki biçim daha iyidir. $T$'nin *kabul edilebilir bir bölüntü dizisi*, $T$'nin bölüntülerinden oluşan, $\mathcal{A}_0 = \{T\}$ ve $\lvert \mathcal{A}_n \rvert \le 2^{2^n}$ koşullarını sağlayan ve $\mathcal{A}_{n+1}$'in her parçası $\mathcal{A}_n$'nin bir parçasının içinde kalan bir $\mathcal{A}_0, \mathcal{A}_1, \ldots$ dizisidir. $\mathcal{A}_n$'nin $t$'yi içeren parçası için $A_n(t)$ yazarız.

::: proposition prop:gnc-partitions (Noktalar ve bölüntüler) {lean="none: a tie is possible after the one for def:gnc-gamma"}
Öyle bir evrensel $C$ sabiti vardır ki şu sağlanır:
$$ \gamma_2(T, d) \le \inf \, \sup_{t \in T} \, \sum_{n=0}^\infty 2^{n/2} \Delta(A_n(t)) \le C \, \gamma_2(T, d) , $$ {#eq:gnc-partitions}
burada infimum $T$'nin bütün kabul edilebilir bölüntü dizileri üzerinden alınır.
:::

Soldaki eşitsizlik için her parçada bir nokta seçelim. $\mathcal{A}_n$'nin, seçilen noktası $s$ olan bir parçası $\mathcal{A}_{n+1}$'in parçalarına ayrılır ve bunlardan $s$'yi içeren parça $s$'yi korur. Böylece seçilen kümeler artar ve $d(t, T_n) \le \Delta(A_n(t))$ olur. Sağdaki eşitsizlik @exr:gnc-partitions alıştırmasıdır.

::: check chk:gnc-gamma
1. Doğru üzerindeki üç nokta $0, 1, 3$ için $\gamma_2(T, d)$ değerini bulun.
2. @thm:gnc-upper ispatında $\lvert T_n \rvert \le 2^{2^n}$ nerede kullanılır? $\lvert T_n \rvert \le 2^{4^n}$ için ne bozulur?
:::
