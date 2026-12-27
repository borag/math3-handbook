---
title: Birden çok yer
source: content/T8-diophantine-approximation/08-roth/08-drot-places.md
source_hash: "fef5eca9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Roth teoreminin ispatı tek bir yer kullandı: gerçek mutlak değer. Paydalar $2$'nin kuvvetleriyse $2$-sel mutlak değer ek bilgi verir ve aynı ispat daha küçük bir üs verir.

## Ridout teoremi

::: theorem thm:drot-ridout (Ridout) {lean="none: rests on Roth's method, which is not in Mathlib"}
$\alpha \neq 0$, rasyonel olan ya da olmayan bir gerçek cebirsel sayı olsun. $S$ ve $T$ asalların ayrık sonlu kümeleri olsun, $0 \leq \mu, \nu \leq 1$ olsun, $c > 0$ ve $\varepsilon > 0$ olsun. $q \geq 1$ ve $p/q \neq \alpha$ koşullarını sağlayan, $p = p^*p'$ ve $q = q^*q'$ biçimindeki $(p, q)$ tam sayı ikililerini ele alalım. Burada $p'$ ve $q'$ pozitif tam sayılardır, $p'$ sayısının asal çarpanları $S$ içinde, $q'$ sayısınınkiler $T$ içindedir. $0 < \lvert p^*\rvert \leq c\lvert p\rvert^\mu$ ve $0 < q^* \leq cq^\nu$ olsun. Bu ikililerin yalnızca sonlu tanesi şu eşitsizliği sağlar:
$$ \Bigl\lvert\alpha - \frac pq\Bigr\rvert < \frac1{q^{\mu + \nu + \varepsilon}} . $$
:::

Bu teoreme **Ridout teoremi** (Ridout's theorem) denir [@ridout1957]. $S = T = \emptyset$ ve $\mu = \nu = 1$ ile Roth teoremini içerir. $\mu = 1$ ve $\nu = 0$ ile şunu söyler: $q$'nun bütün asal çarpanları $T$ içindeyse $2 + \varepsilon$ üssü $1 + \varepsilon$ değerine iner. $1$'den küçüğü olanaksızdır, çünkü en yakın $p$ için $\lvert\alpha - p/q\rvert \leq 1/(2q)$ olur. Teoremi ispatlamıyoruz. İspat, Kısım 8.7'deki ispattır; yalnız @prop:drot-index-at-fractions içinde $\ell \in S \cup T$ için $\lvert P(r)\rvert_\ell$ mutlak değerleri de kullanılır ve sıfırdan farklı bir tam sayının en az $1$ olduğu olgusunun yerini çarpım formülü alır.

## İki sonuç

::: corollary cor:drot-lacunary (Üsleri hızlı büyüyen toplamlar) {lean="none: rests on Ridout's theorem"}
$c > 1$ gerçek olsun. O zaman $\sum_{k\geq1}2^{-\lfloor c^k\rfloor}$ aşkındır.
:::

::: proof
$\alpha$ bu toplam olsun ve $n_k = \lfloor c^k\rfloor$ olsun. O zaman $n_{k+1}/n_k \to c$ ve $n_{k+1} - n_k \to \infty$ olur. $0 < \varepsilon < c - 1$ olan bir $\varepsilon$ sayısını sabit tutalım ve $K_0$ sayısını, $k \geq K_0$ için $n_{k+1} > n_k$ ve $K \geq K_0$ için $n_{K+1} - 1 > (1 + \varepsilon)n_K$ olacak şekilde seçelim. $K \geq K_0$ için $q = 2^{n_K}$ ve $p = q\sum_{k\leq K}2^{-n_k}$ olsun; $p$ bir tam sayıdır. O zaman şu elde edilir:
$$ 0 < \alpha - \frac pq = \sum_{k>K}2^{-n_k} < 2\cdot2^{-n_{K+1}} < 2^{-(1+\varepsilon)n_K} = q^{-1-\varepsilon} . $$
Demek ki $p/q \neq \alpha$ olur ve $K \geq K_0$ için $(p, q)$ ikilileri birbirinden farklıdır. $S = \emptyset$, $T = \{2\}$, $\mu = 1$, $\nu = 0$, sabit olarak $1$, $p^* = p$, $p' = 1$, $q^* = 1$, $q' = q$ alalım. $\alpha$ cebirsel olsaydı, sonsuz sayıdaki bu ikililer @thm:drot-ridout ile çelişirdi.
:::

Roth teoremi bunu yalnızca $c > 2$ için verir, çünkü hata yaklaşık $q^{-c}$ kadardır (@exr:drot-ten-power). Sıradaki sonuç Mahler'indir [@mahler1957] (@fig:drot-powers).

::: corollary cor:drot-mahler (3/2'nin kuvvetleri) {lean="none: rests on Ridout's theorem"}
$\lVert x\rVert$, $x$'in en yakın tam sayıya uzaklığı olsun. Her $\varepsilon > 0$ için, yeterince büyük bütün $n$ sayılarında $\lVert(3/2)^n\rVert > e^{-\varepsilon n}$ olur.
:::

::: proof
$n \geq 1$ olsun ve $k \geq 1$, $(3/2)^n$ sayısına en yakın bir tam sayı olsun. $p = 2^nk$ ve $q = 3^n$ diyelim. O zaman şu geçerlidir:
$$ \Bigl\lvert1 - \frac pq\Bigr\rvert = \frac{2^n}{3^n}\Bigl\lvert\Bigl(\frac32\Bigr)^n - k\Bigr\rvert = \Bigl(\frac23\Bigr)^n\Bigl\lVert\Bigl(\frac32\Bigr)^n\Bigr\rVert , $$
ayrıca $p \neq q$ olur, çünkü $p$ çift, $q$ tektir. $\alpha = 1$, $S = \{2\}$, $T = \{3\}$, $p' = 2^n$, $p^* = k$, $q' = q$, $q^* = 1$, $\nu = 0$ ve $\mu = \log(3/2)/\log3$ alalım; böylece $q^\mu = (3/2)^n$ olur. O zaman $k \leq (3/2)^n + \frac12 \leq 2q^\mu$ olur ve $p \geq 2^n((3/2)^n - \frac12) \geq q/2$ eşitsizliği $q^\mu \leq 2p^\mu$ verir. Demek ki $0 < p^* \leq 4p^\mu$ olur. $\varepsilon' = \varepsilon/\log3$ olsun. $\lVert(3/2)^n\rVert \leq e^{-\varepsilon n} = 3^{-\varepsilon'n}$ ise $\lvert1 - p/q\rvert \leq (2/3)^n3^{-\varepsilon'n} = q^{-\mu-\varepsilon'}$ olur ve @thm:drot-ridout, $c = 4$ ile ve $\varepsilon'/2$ sayısı $\varepsilon$ yerine alınarak, böyle $n$ sayılarının yalnızca sonlu tanesine izin verir.
:::

::: figure fig:drot-powers {fig=t8-drot-powers width=0.9}
$\lVert(3/2)^n\rVert$ uzaklığı, $1 \leq n \leq 200$ için logaritmik ölçekte, $(3/4)^n$ ve $2^{-n}$ eğrileriyle birlikte. En küçük değer $0.0045$'tir ve $n = 163$ için alınır. Noktalar yalnızca $n = 1, 2, 3, 4, 7$ için $(3/4)^n$ eğrisinin altına düşer.
:::

Bu sonuç etkin değildir: sınırın hangi $n$'den başlayarak geçerli olduğunu söylemez.

::: remark rem:drot-waring (Waring problemi)
$g(k)$, @sec:sqs-three-waring kısmındaki sayı olsun: her pozitif tam sayının $s$ tane $k$'inci kuvvetin toplamı olmasını sağlayan en küçük $s$. $N = 2^k\lfloor(3/2)^k\rfloor - 1$ olsun. $N < 3^k$ olduğundan yalnızca $1$ ve $2^k$ kullanılabilir, bu yüzden $g(k) \geq 2^k + \lfloor(3/2)^k\rfloor - 2$ olur. $(3/2)^k$ sayısının kesirli kısmı en çok $1 - (3/4)^k$ olduğunda eşitliğin geçerli olduğu bilinmektedir [@hardy2008, Bölüm 21]. $\varepsilon < \log\frac43$ ile @cor:drot-mahler gereğince bu koşul yeterince büyük bütün $k$ sayıları için sağlanır. Bir hesaplama, koşulu $2 \leq k \leq 200$ için doğrular.
:::

## Lang teoremi

$K$ bir sayı cismi olsun. $K$'nin her $v$ yeri için $\lvert\cdot\rvert_v$, $\mathbb{Q}$ üzerindeki alışılmış mutlak değeri genişleten mutlak değerin $[K_v : \mathbb{Q}_v]/[K : \mathbb{Q}]$ kuvveti olsun. O zaman bütün $\lvert x\rvert_v$ değerlerinin çarpımı, $x \in K^\times$ için $1$'dir. Mutlak yükseklik $H(x) = \prod_v\max(1, \lvert x\rvert_v)$ ile verilir.

::: theorem thm:drot-lang (Lang) {lean="none: rests on Roth's method, which is not in Mathlib"}
$S$, $K$'nin yerlerinden oluşan sonlu bir küme olsun ve her $v \in S$ için $\alpha_v \in K_v$, $K$ üzerinde cebirsel olsun. Her $\varepsilon > 0$ için yalnızca sonlu sayıda $x \in K$ şu eşitsizliği sağlar:
$$ \prod_{v\in S}\min\bigl(1, \lvert x - \alpha_v\rvert_v\bigr) < H(x)^{-2-\varepsilon} . $$
:::

Bu teoremi de ispatlamıyoruz [@lang1960; @bombierigubler2006, Bölüm 6]. $K = \mathbb{Q}$, $S = \{\infty\}$ ve en sade biçimdeki, $q \geq \lvert p\rvert$ olan $x = p/q$ için $H(x) = q$ olur ve teorem Roth teoremidir. İspatın üç satırı değişir. Siegel lemması $K$ üzerinde kullanılır (@cor:dgsc-siegel-number-field). Sıfırdan farklı bir tam sayının en az $1$ olduğu olgusunun yerini çarpım formülü alır. Gauss lemması, polinomların yükseklikleriyle, yerlerin her birinde ayrı ayrı uygulanır.

::: check chk:drot-places
1. Hangi $\mu$, $\nu$, $S$ ve $T$, @thm:drot-ridout ifadesinden Roth teoremini verir, hangileri $10^n$ paydaları için $1 + \varepsilon$ üssünü verir?
2. @cor:drot-mahler içindeki eşitsizliği $\varepsilon = \frac1{10}$ için, @fig:drot-powers içindeki en alçak nokta olan $n = 163$ değerinde kontrol edin.
3. Roth teoremi hangi $c$ sayıları için @cor:drot-lacunary sonucunu Ridout teoremi olmadan ispatlar?
:::
