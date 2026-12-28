---
title: Deneyler ve bitişiklik
source: content/P7-mathematical-statistics/10-contiguity/02-cgla-experiments.md
source_hash: "ec2d836a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki dağılım da örneklem büyüklüğüyle değişiyorsa, bir dağılım altındaki küçük bir olasılık öteki dağılım altında ne zaman küçük kalır?

## Olabilirlik oranları

::: definition def:cgla-experiment (Deney)
Bir **istatistiksel deney** (statistical experiment), aynı $(\mathcal{X}, \mathcal{A})$ ölçülebilir uzayı üzerindeki dağılımların bir $(P_h : h \in H)$ ailesidir. $H$ kümesi parametre kümesidir.
:::

Bu, yeni bir sorusu olan bir istatistiksel modeldir: veri parametreleri birbirinden ne kadar iyi ayırabilir? Örneğin $N(\theta, 1)$'den gelen $n$ değer $\theta$ hakkında, $N(\theta, \frac1n)$'den gelen tek bir değer, yani ortalamaları, kadar şey söyler.

$P$ ve $Q$, σ-sonlu bir $\mu$ ölçüsüne göre yoğunlukları $p$ ve $q$ olan iki dağılım olsun. Her zaman $\mu = P + Q$ alınabilir. *Olabilirlik oranı* şudur:
$$ \frac{dQ}{dP} = \frac qp \qquad \text{şu yerde: } p > 0 . $$
$\{p = 0\}$ kümesinin $P$ altındaki olasılığı $0$'dır. $dQ/dP$'yi yalnızca $P$ altında kullanırız; orada $1$ olasılıkla sonludur. Her ölçülebilir $f \ge 0$ için şu sağlanır:
$$ E_Q f = E_P \Big[ f \, \frac{dQ}{dP} \Big] + E_Q \big[ f \, \mathbf{1} \{ p = 0 \} \big] . $$ {#eq:cgla-split}
İlk terim, $Q$'nun $P$'ye göre yoğunluğu olan parçasıdır. $f = 1$ ile şunu elde ederiz:
$$ E_P \frac{dQ}{dP} = 1 - Q(p = 0) \le 1 . $$ {#eq:cgla-mean-ratio}

## Bitişiklik

Her $n$ için $P_n$ ve $Q_n$, $n$ ile değişebilen ölçülebilir bir uzay üzerinde dağılımlar olsun; örneğin $n$ büyüklüğündeki bir örneklemin iki parametre altındaki dağılımları.

::: definition def:cgla-contiguous (Bitişik dağılımlar)
Bütün ölçülebilir $A_n$ kümeleri için $P_n(A_n) \to 0$ olması $Q_n(A_n) \to 0$ olmasını gerektiriyorsa, $Q_n$ dizisi $P_n$ dizisine **bitişik**tir (contiguous). $P_n$ de $Q_n$'ye bitişikse diziler *karşılıklı bitişiktir*.
:::

Sabit iki dağılım için bu, $P(A) = 0$ olmasının $Q(A) = 0$ olmasını gerektirdiğini söyler. Demek ki bitişiklik, limitler için mutlak sürekliliktir.

::: lemma lem:cgla-epsilon (Küçük olasılıklar) {lean="none: not in Mathlib"}
$Q_n$, ancak ve ancak her $\varepsilon > 0$ için, bütün $n \ge n_0$ ve bütün ölçülebilir $A$'lar için $P_n(A) < \delta$ olması $Q_n(A) < \varepsilon$ olmasını gerektirecek biçimde $\delta > 0$ ve $n_0$ varsa, $P_n$'ye bitişiktir.
:::

::: proof
İkinci koşul birincisini gerektirir. Şimdi ikincisi bir $\varepsilon$ için sağlanmasın. O zaman $j = 1, 2, \ldots$ için, $P_{n_j}(A_{n_j}) < \frac1j$ ve $Q_{n_j}(A_{n_j}) \ge \varepsilon$ olan $n_1 < n_2 < \cdots$ sayıları ve $A_{n_j}$ kümeleri vardır. Öteki $n$'ler için $A_n = \emptyset$ olsun. O zaman $P_n(A_n) \to 0$ olur, ama $Q_n(A_n)$ $0$'a gitmez.
:::

::: example ex:cgla-normal-shift ($1/\sqrt n$ mertebesinde normal bir öteleme)
$P_n$ ve $Q_n$, $N(0, 1)$'den ve $N(h/\sqrt n, 1)$'den gelen $n$ bağımsız değerin dağılımları olsun. $Z_n = \sqrt n \, \bar X$ ile olabilirlik oranı şudur:
$$ \frac{dQ_n}{dP_n} = \exp \big( h Z_n - \tfrac12 h^2 \big) . $$ {#eq:cgla-normal-ratio}
$P_n$ altında $Z_n \sim N(0, 1)$'dir, dolayısıyla bu oranın dağılımı $n$'ye bağlı değildir. Bu, bir $V$ değişkeninin dağılımı olsun. Her $M > 0$ sayısı ve her $A_n$ kümesi için şu sağlanır:
$$ Q_n(A_n) = E_{P_n} \Big[ \mathbf{1}_{A_n} \frac{dQ_n}{dP_n} \Big] \le M \, P_n(A_n) + E \big[ V \, \mathbf{1} \{ V > M \} \big] . $$
$P_n(A_n) \to 0$ olsun ve ardından $M \to \infty$ alalım. $E V$ sonlu olduğundan $Q_n(A_n) \to 0$ olur. Simetri gereğince diziler karşılıklı bitişiktir.
:::

::: example ex:cgla-not-contiguous (Bitişikliğin bozulduğu iki yol)
1. $P_n = N(0, 1)$ ve $Q_n = N(1, \frac1n)$ olsun. Her $n$ için iki dağılımın sıfır olasılıklı kümeleri aynıdır. $A_n$, $1$'in çevresinde yarıçapı $n^{-1/4}$ olan aralık olsun. O zaman $P_n(A_n) \to 0$ ve $Q_n(A_n) \to 1$ olur. Demek ki $Q_n$, $P_n$'ye bitişik değildir ve $A_n$'lerin tümleyenleri $P_n$'nin $Q_n$'ye bitişik olmadığını gösterir.
2. $P_n$ ve $Q_n$, $h > 0$ olmak üzere, $(0, 1)$ üzerinde ve $(0, 1 + \frac hn)$ üzerinde düzgün dağılımlı $n$ bağımsız değerin dağılımları olsun. $A_n$, $\max_i X_i > 1$ olayı olsun. O zaman $P_n(A_n) = 0$'dır ve şu sağlanır:
$$ Q_n(A_n) = 1 - \big( 1 + \tfrac hn \big)^{-n} \to 1 - e^{-h} > 0 . $$
Demek ki $Q_n$, $P_n$'ye bitişik değildir. @fig:cgla-contiguity (c) panelinin gösterdiği gibi, öteki yön doğrudur: her $A$ için $P_n(A) \le (1 + \frac hn)^n Q_n(A) \le e^h Q_n(A)$'dır.
:::

::: figure fig:cgla-contiguity {fig=p7-cgla-contiguity width=0.98 panels=3}
Üç çiftte $P_n$'nin (düz) ve $Q_n$'nin (kesikli) yoğunlukları. (a) @ex:cgla-normal-shift içinde $\sqrt n \, \bar X$'in, $h = 1$ ve her $n$ için dağılımı. (b) @ex:cgla-not-contiguous içindeki birinci çift, $n = 25$ için: $Q_n$, $P_n$ altındaki olasılığı küçük olan bir kümenin içine girer. (c) $h = 1$ için ikinci çift, $n (\max_i X_i - 1)$ ölçeğinde, $n = 25$ için: $Q_n$'nin boyalı parçası, $P_n$'nin kütlesinin olmadığı yerdedir.
:::

## Dağılımları yakın olan örneklemler

$P_n$ ve $Q_n$ şimdi *tek* bir gözlemin dağılımları, $P_n^n$ ve $Q_n^n$ de $n$ bağımsız gözlemin dağılımları olsun. Bir testin iki hatasının en iyi toplamı $1 - d_{TV}$'dir (@prop:umpt-error-sum). Çarpımlar için afinite daha kolaydır (@def:umpt-hellinger).

::: proposition prop:cgla-products (Yakın dağılımlardan örneklemler) {lean="none: Mathlib has no Hellinger distance"}
$H_n = H(P_n, Q_n)$ Hellinger uzaklığı ve $d_n = d_{TV}(P_n^n, Q_n^n)$ olsun.

1. $d_n \to 0$ ancak ve ancak $n H_n^2 \to 0$ ise, $d_n \to 1$ ancak ve ancak $n H_n^2 \to \infty$ ise olur.
2. $d_n$ sayıları, ancak ve ancak $n H_n^2$ bütün büyük $n$'ler için iki pozitif sayının arasında kalıyorsa $0$'dan ve $1$'den uzak kalır.
:::

::: proof
*Madde 1.* $P_n$ ve $Q_n$'nin afinitesi $\rho_n = 1 - \frac12 H_n^2$, örneklemlerinki $\rho_n^n$'dir. @prop:umpt-affinity-bounds gereğince şu sağlanır:
$$ 1 - \rho_n^n \le d_n \le \sqrt{1 - \rho_n^{2n}} . $$ {#eq:cgla-product-bounds}
Demek ki ancak ve ancak $\rho_n^n \to 1$ ise $d_n \to 0$, ancak ve ancak $\rho_n^n \to 0$ ise $d_n \to 1$ olur. $1 - u \le e^{-u}$'dan $\rho_n^n \le \exp(-\frac12 n H_n^2)$ elde ederiz. $H_n^2 \le 1$ ise, $u = \frac12 H_n^2 \le \frac12$ için $1 - u \ge e^{-2u}$ eşitsizliği $\rho_n^n \ge \exp(-n H_n^2)$ verir. $H_n^2 > 1$ ise $n H_n^2 > n$ ve $\rho_n^n \le 2^{-n}$'dir. Bu sınırlar birlikte madde 1'i verir.

*Madde 2.* Madde 1 her alt dizi boyunca geçerlidir. $d_n$ sayıları bir alt dizi boyunca, ancak ve ancak $n H_n^2$ bir alt dizi boyunca $0$'a ya da $\infty$'a gidiyorsa $0$'a ya da $1$'e yaklaşır.
:::

$H(P_\theta, P_{\theta_0})$, $\theta_0$ yakınında, $\lvert \theta - \theta_0 \rvert$'ın iki pozitif katının arasındaysa, uzaklığı $1/\sqrt n$ mertebesinde olan parametreler için $d_n$ $0$'dan ve $1$'den uzak kalır. Bilgi matrisi tersinir olan pürüzsüz modellerde durum budur (@sec:cgla-dqm). $N(0, 1)$ ve $N(h/\sqrt n, 1)$ için afinite $e^{-h^2/(8n)}$'dir, dolayısıyla $n H_n^2 \to \frac{h^2}{4}$ olur. $(0, 1)$ ve $(0, 1 + t)$, $t > 0$, üzerindeki düzgün dağılımlar için afinite $(1 + t)^{-1/2}$'dir. Demek ki $H^2 \approx t$'dir ve mertebe $\frac1n$'dir.

Uzaklık bitişikliği belirlemez. @ex:cgla-not-contiguous içindeki ikinci çiftte $n H_n^2 \to h$ sınırlıdır, ama $Q_n^n$, $P_n^n$'ye bitişik değildir.

::: check chk:cgla-experiments
1. Bütün $n$'ler için $P_n = N(0, 1)$ ve $Q_n = N(0, 2)$ olsun. Diziler karşılıklı bitişik midir? Örneklemlerin $P_n^n$ ve $Q_n^n$ dizileri karşılıklı bitişik midir?
2. $(0, 1)$ üzerindeki düzgün dağılım $P$ ve $(0, 2)$ üzerindeki düzgün dağılım $Q$ için $E_P \frac{dQ}{dP}$ ve $E_Q \frac{dP}{dQ}$'yu hesaplayın.
3. $Q_n$ $P_n$'ye, $R_n$ de $Q_n$'ye bitişik olsun. $R_n$, $P_n$'ye bitişik midir?
:::
