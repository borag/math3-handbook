---
title: "Kalıtsal diskrepans"
source: content/D4-probabilistic-method/10-discrepancy/06-dsc-hereditary.md
source_hash: "be6c643a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sistemin diskrepansı, kolayca bozulabilen bir nedenle 0 olabilir. $[n]$ üzerinde herhangi bir $(T_1, \dots, T_m)$ sistemi alın ve $[2n]$ üzerinde $S_i = T_i \cup \{j + n : j \in T_i\}$ olsun. Her noktanın $j + n$ kopyasına karşıt rengi verin; o zaman her toplam 0'dır. Kopyaları silersek eski sistem, kendi diskrepansıyla geri gelir.

$X$ üzerindeki bir $\mathcal{S} = (S_1, \dots, S_m)$ sistemi ve boş olmayan bir $J \subseteq X$ kümesi için, $\mathcal{S}|_J$ kısıtlaması, $J$ üzerindeki $(S_1 \cap J, \dots, S_m \cap J)$ sistemidir.

::: definition def:dsc-hereditary (Kalıtsal ve doğrusal diskrepans)
$\mathcal{S} = (S_1, \dots, S_m)$, $n, m \ge 1$ olmak üzere, $[n]$ üzerinde bir küme sistemi olsun. $\mathcal{S}$'nin **kalıtsal diskrepans**ı (hereditary discrepancy)
$$ \operatorname{herdisc}(\mathcal{S}) = \max_{J} \operatorname{disc}(\mathcal{S}|_J) , $$
değeridir; maksimum, boş olmayan bütün $J \subseteq [n]$ kümeleri üzerinden alınır. $\mathcal{S}$'nin **doğrusal diskrepans**ı (linear discrepancy) ise şudur:
$$ \operatorname{lindisc}(\mathcal{S}) = \max_{w \in [-1, 1]^n} \; \min_{x \in \{-1, 1\}^n} \; \max_i \Bigl\lvert \sum_{j \in S_i} (x_j - w_j) \Bigr\rvert . $$ {#eq:dsc-lindisc}
:::

::: lean def:dsc-hereditary
:::

$w$ üzerinden maksimum vardır: sonlu sayıda $x$ üzerinden minimum, kapalı $[-1, 1]^n$ küpü üzerinde $w$'nin sürekli bir fonksiyonudur.

Doğrusal diskrepans, bileşenleri $[-1, 1]$'de olan bir $w$ vektörünü, her küme üzerinde küçük bir hatayla, bir işaret vektörüne ne kadar iyi yuvarlayabileceğimizi sorar. $w = 0$ seçimi $\operatorname{disc}(\mathcal{S}) \le \operatorname{lindisc}(\mathcal{S})$, $J = [n]$ ise $\operatorname{disc}(\mathcal{S}) \le \operatorname{herdisc}(\mathcal{S})$ verir. Yukarıdaki örnekte $\operatorname{disc} = 0$'dır, ama $\operatorname{herdisc}$ en az eski sistemin diskrepansı kadardır.

::: example ex:dsc-herdisc-intervals (Yeniden aralıklar)
$\mathcal{S}$, $[n]$'nin @ex:dsc-intervals örneğindeki aralıkları ve $J = \{j_1 < j_2 < \dots < j_k\}$ olsun. $[n]$'nin her aralığının $J$ ile kesişimi, ya ardışık $j_a, \dots, j_b$ noktalarından oluşan bir kümedir ya da boştur. $j_1, j_2, \dots$ boyunca dönüşümlü olan boyama böyle her kümeye 0 ya da $\pm 1$ toplamını verir. Bir noktalı bir aralığın toplamı her boyamada $\pm 1$'dir, dolayısıyla $\operatorname{herdisc}(\mathcal{S}) = 1$'dir.
:::

## Kalıtsal diskrepansla yuvarlama

Lovász, Spencer ve Vesztergombi, küçük bir kalıtsal diskrepansın her vektör için iyi bir yuvarlama verdiğini ispatladı [@lovaszspencervesztergombi1986]. İspat her seferinde bir ikili basamağı yuvarlar.

::: theorem thm:dsc-lindisc (Lovász, Spencer ve Vesztergombi) {lean="none: a rounding argument over binary digits; the proof is long"}
$n, m \ge 1$ olmak üzere, $[n]$ üzerindeki her $\mathcal{S}$ küme sistemi için $\operatorname{lindisc}(\mathcal{S}) \le 2 \operatorname{herdisc}(\mathcal{S})$'dir.
:::

::: proof
$H = \operatorname{herdisc}(\mathcal{S})$ olsun ve $x \in \{-1, 1\}^n$ ile $w \in [-1, 1]^n$ için $E(x, w) = \max_i \lvert \sum_{j \in S_i} (x_j - w_j) \rvert$ yazın. $D_k$, $[-1, 1]^n$'deki, bileşenleri $2^{-k}$'nin tam sayı katları olan vektörlerin kümesi olsun. $k$ üzerinden tümevarımla şunu ispatlarız: öyle bir $x$ vardır ki her $w \in D_k$ için $E(x, w) \le (2 - 2^{-k}) H$ olur.

$k = 0$ için $w$'nin bileşenleri $-1$, $0$ ya da $1$'dir. $w_j = \pm 1$ olan yerlerde $x_j = w_j$ olsun ve $J$, $w_j = 0$ olan $j$'lerin kümesi olsun. $J$ boşsa $E(x, w) = 0$'dır. Öteki durumda $J$'yi, $\mathcal{S}|_J$'nin diskrepansı en çok $H$ olan bir boyamasıyla boyayın. O zaman $\sum_{j \in S_i} (x_j - w_j) = x(S_i \cap J)$'dir, dolayısıyla $E(x, w) \le H$'dir.

$k \ge 1$ ve $w \in D_k$ olsun. $J$, $w_j$'nin $2^{-k}$'nin tek sayı katı olduğu $j$'lerin kümesi olsun. $J$ boşsa $w \in D_{k-1}$'dir ve $k - 1$ için iddia, onu $k$ için de verir. Öteki durumda $z$, $\mathcal{S}|_J$'nin diskrepansı en çok $H$ olan bir boyaması olsun ve $j \notin J$ için $z_j = 0$ olsun. $w' = w + 2^{-k} z$ olsun. $j \in J$ olan her $w_j$ kesin olarak $-1$ ile $1$ arasındadır, dolayısıyla $\lvert w_j \rvert \le 1 - 2^{-k}$'dir ve $w'$, $[-1, 1]^n$'dedir. Bileşenleri $2^{-k}$'nin çift sayı katlarıdır, dolayısıyla $w' \in D_{k-1}$'dir. $k - 1$ için iddia gereğince $E(x, w') \le (2 - 2^{-k+1}) H$ olan bir $x$ vardır. O zaman
$$ \sum_{j \in S_i} (x_j - w_j) = \sum_{j \in S_i} (x_j - w_j') + 2^{-k} z(S_i \cap J) , $$
dolayısıyla $E(x, w) \le (2 - 2^{-k+1}) H + 2^{-k} H = (2 - 2^{-k}) H$'dir.

Şimdi $w \in [-1, 1]^n$ herhangi bir vektör ve $k \ge 0$ olsun. Her bileşeni $2^{-k}$'nin en yakın bir katına yuvarlamak, $\lvert w_j - w^{(k)}_j \rvert \le 2^{-k}$ olan bir $w^{(k)} \in D_k$ verir. İddia gereğince $E(x, w) \le E(x, w^{(k)}) + n 2^{-k} \le 2H + n 2^{-k}$ olan bir $x$ vardır. Yalnızca $2^n$ tane $x$ vektörü vardır, dolayısıyla bunlardan biri sonsuz çoklukta $k$ için işe yarar. Bu $x$ için $E(x, w) \le 2H$'dir. Demek ki @eq:dsc-lindisc içindeki minimum her $w$ için en çok $2H$'dir.
:::

@ex:dsc-herdisc-intervals örneğindeki aralıklar için teorem $\operatorname{lindisc} \le 2$ verir.

## Aritmetik diziler

$[n]$ içindeki bir aritmetik dizi, $k \ge 1$ ve $d \ge 1$ olan bir $\{a, a + d, \dots, a + (k - 1) d\} \subseteq [n]$ kümesidir. $\mathcal{P}_n$, $[n]$ içindeki bütün aritmetik dizilerin, her küme bir kez listelenerek oluşturulan sistemi olsun.

::: proposition prop:dsc-progressions (Diziler ve rastgele bir boyama) {lean="none: rests on thm:dsc-random"}
Her $n \ge 1$ için $\mathcal{P}_n$ sisteminin en çok $n^3$ kümesi vardır ve $\operatorname{disc}(\mathcal{P}_n) \le \sqrt{6 n \ln(2n)}$'dir.
:::

::: proof
Bir noktalı $n$ küme vardır. $k \ge 2$ noktalı bir dizinin bir ilk noktası $a \le n$, bir adımı $d \le n - 1$ ve nokta sayısı $k \le n$ vardır ve bu üç sayı onu belirler. Dolayısıyla $\lvert \mathcal{P}_n \rvert \le n + n^2 (n - 1) \le n^3$'tür. $m \le n^3$ ile @thm:dsc-random, $\sqrt{2 n \ln(2 n^3)}$ sınırını verir. $2 n^3 \le (2n)^3$ olduğundan bu en çok $\sqrt{6 n \ln(2n)}$'dir.
:::

$n = 4$ için 13, $n = 5$ için 22 dizi vardır (@exr:dsc-progression-count). @fig:dsc-progressions, $[64]$'ün rastgele bir boyamasını ve onun en kötü dizisini gösteriyor.

::: figure fig:dsc-progressions {fig=d4-dsc-progressions width=1}
$[64]$'ün düzgün dağılımlı rastgele bir boyaması (tohum 3); koyu hücreler $+1$, açık hücreler $-1$'dir. Noktalar, $[64]$ içindeki 7888 aritmetik dizinin en kötüsünü işaretler: 19 noktalı ve toplamı 13 olan $25, 27, \dots, 61$ dizisi. @prop:dsc-progressions önermesindeki sınırlar, $m = 7888$ ile $\sqrt{2 n \ln(2m)} = 35.17$ ve $\sqrt{6 n \ln(2n)} = 43.16$'dır.
:::

Rastgele bir boyama burada gerçek değerden uzaktır. Roth, daha küçük mertebede bir alt sınır ispatladı.

::: proposition prop:dsc-roth (Roth) {lean="none: Roth's lower bound uses Fourier analysis; the proof is long"}
Öyle bir $c > 0$ sabiti vardır ki her $n \ge 1$ için $\operatorname{disc}(\mathcal{P}_n) \ge c \, n^{1/4}$ olur.
:::

Bu sonucu ispatsız veriyoruz [@roth1964]. Roth'un ispatı tam sayılar üzerinde Fourier analizi kullanır. Matoušek ve Spencer 1996'da, bir $C$ sabiti için $\operatorname{disc}(\mathcal{P}_n) \le C n^{1/4}$ olduğunu ispatladı [@matousekspencer1996]. İspatları, @sec:dsc-partial kısmındaki gibi kısmi boyamalar kullanır. Demek ki $\operatorname{disc}(\mathcal{P}_n)$, $n^{1/4}$ mertebesindedir.

::: check chk:dsc-hereditary
1. $\mathcal{S}$, yalnızca $S_1 = [n]$ kümesinden oluşan sistem olsun. $\operatorname{herdisc}(\mathcal{S})$'yi bulun.
2. @thm:dsc-lindisc teoreminin ispatında $k = 1$ için $n = 3$, $S_1 = [3]$ ve $w = (1/2, 1/2, 0)$ olsun. $J$'yi, bir $z$ boyamasını, $w'$ vektörünü ve $E(x, w) \le 3H/2$ olan bir son $x$'i bulun.
3. $[4]$ içindeki 13 aritmetik diziyi listeleyin.
:::
