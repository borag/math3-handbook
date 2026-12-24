---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/07-sunflowers/exercises.md
source_hash: "5ecac73c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sunf-eight-triples {level=1}
$[7]$ içindeki üçlülerden oluşan $124$, $135$, $236$, $147$, $257$, $346$, $156$, $237$ ailesinde üç taç yapraklı tam iki ayçiçeği vardır. Bunları bulun ve çekirdeklerini verin. (En çok sayıda üyede bulunan noktalar hangileridir?)
:::

::: exercise exr:sunf-two-petals {level=1}
$r = 2$ olsun.

1. @eq:sunf-erdos-rado ve blok ailesi $f_2(w)$ hakkında ne söyler? Gerçek değerle karşılaştırın.
2. $[n]$ kümesinin alt kümelerinden oluşan ve iki taç yapraklı ayçiçeği içermeyen bir ailenin kaç üyesi olabilir?
3. $0 \le k < w$ ve $n \ge 2w - k$ olsun. $[n]$ içindeki bütün $w$-kümelerin ailesinde, iki taç yapraklı ve çekirdeği $k$ noktalı kaç ayçiçeği vardır?
:::

::: exercise exr:sunf-four-values {level=1}
$A$, her biri $\frac 14$ olasılıkla seçilmek üzere, $\emptyset$, $\{1\}$, $\{1, 2\}$, $\{1, 2, 3\}$ ailesinin rastgele bir üyesi olsun. $H(A)$ değerini kural 1 ile hesaplayın. Sonra $H(A_1)$, $H(A_2 \mid A_1)$ ve $H(A_3 \mid A_1, A_2)$ değerlerini hesaplayın ve zincir kuralını kontrol edin. $H(A_2)$ ve $H(A_2 \mid A_1)$ sayılarından hangisi daha büyüktür?
:::

::: exercise exr:sunf-one-or-two {level=1}
$n \ge 2$ olsun ve $\mathcal{F}$, $[n]$ kümesinin 1'i ya da 2'yi (ya da her ikisini) içeren bütün alt kümelerinin ailesi olsun. $\mathcal{F}$ ailesinin birleşime kapalı olduğunu gösterin, üyelerini sayın ve bütün sıklıkları bulun.
:::

::: exercise exr:sunf-pairs-four {level=2}
$f_4(2) = 10$ olduğunu gösterin.

1. Dört taç yapraklı ayçiçeği içermeyen, 10 ikiliden oluşan iki farklı aile bulun. (Birincisi için 7 köşeli bir çizge, ikincisi için bir bileşeni üçgen olan bir çizge kullanın.)
2. $G$, en büyük derecesi en çok 3 olan ve ikişer ikişer ayrık en çok 3 ayrıtı bulunan bir çizge olsun. Tutte-Berge formülünü (@thm:gmat-tutte-berge) kullanarak $G$'nin en çok 10 ayrıtı olduğunu gösterin. (En iyi $S$ kümesi için $G - S$ çizgesinin bileşenlerine bakın. 3, 5 ya da 7 köşeli bir bileşenin kaç ayrıtı olabilir?)
:::

::: exercise exr:sunf-disjoint-spread {level=2}
$w \ge 1$ ve $r \ge 2$ olsun.

1. $\mathcal{F}$, ikişer ikişer ayrık $m$ tane $w$-kümeden oluşan bir aile olsun. Bu ailenin $\tau$-yayılmış olduğu en küçük $\tau$ değerini bulun.
2. $\kappa > (r-1)w$ olsun ve $\mathcal{H}$, $\frac 1\kappa$-yayılmış, $w$-düzgün bir aile olsun. $\mathcal{H}$ ailesinin ikişer ikişer ayrık $r$ üyesi olduğunu gösterin.
3. @lem:sunf-spread-link yardımıyla $f_r(w) \le ((r-1)w)^w$ sonucuna varın. Bunu @eq:sunf-erdos-rado ile karşılaştırın.
:::

::: exercise exr:sunf-threshold-two {level=2 compute=true}
@sec:sunf-history kısmındaki iki sınırı $r = 2$ için karşılaştırın.

1. $(w!)^{1/w} > \frac we$ eşitsizliğini kullanarak, @thm:sunf-log-bound ile verilen sınırın $1914 \le w \le 2047$ koşulunu sağlayan bütün $w$ değerleri için ve bütün $w \ge 2088$ değerleri için daha küçük olduğunu elle gösterin.
2. Daha iyi olan sınırın değiştiği bütün $w$ değerlerini bir programla bulun.
3. $f_2(w)$ sayısının gerçek değeri nedir? Bu, iki üst sınırın karşılaştırılması hakkında ne söyler?
:::

::: exercise exr:sunf-lower-twelve {level=2}
1. $f_3(12)$ için iki noktalı bloklardan, 6 ikiliden ve 20 üçlüden gelen alt sınırları karşılaştırın. Bunları @eq:sunf-erdos-rado üst sınırıyla karşılaştırın.
2. Bütün $w \ge 1$ için $f_3(w) \ge 0.73 \cdot 20^{w/3}$ olduğunu gösterin.
3. $f_4(2) = 10$ eşitliğini kullanarak, $w$ çift olduğunda $f_4(w)$ için $3^w$ alt sınırını iyileştirin.
:::

::: exercise exr:sunf-small-member {level=2}
$\mathcal{F}$ sonlu ve birleşime kapalı bir aile olsun.

1. $\{a\} \in \mathcal{F}$ olsun. $a$'nın sıklığının en az $\frac 12$ olduğunu gösterin.
2. $a \ne b$ olmak üzere $\{a, b\} \in \mathcal{F}$ olsun. $a$'nın ya da $b$'nin sıklığının en az $\frac 12$ olduğunu gösterin. (Üyeleri $\{a, b\}$ ile kesişimlerine göre ayırın.)
:::

::: exercise exr:sunf-union-entropy {level=2}
$0 < p < 1$ olsun ve $A$ ile $B$, $[n]$ kümesinin her noktayı bağımsız olarak $p$ olasılıkla içeren bağımsız rastgele alt kümeleri olsun. $H(A)$ ve $H(A \cup B)$ değerlerini hesaplayın ve $H(A \cup B) > H(A)$ eşitsizliğinin ancak ve ancak $p < \psi$ ise sağlandığını gösterin.
:::

::: exercise exr:sunf-small-n {level=2}
$k \ge 2$ ve $n \ge k + 1$ olsun. $[n]$ içindeki $k$-kümelerden oluşan $(k-1)$-kesişen bir ailenin en çok $\max(n - k + 1, \, k + 1)$ üyesi olduğunu ve her iki sayının da ortaya çıktığını gösterin. Buna göre hangi $n$ değerleri için bir $(k-1)$-kümenin yıldızı en büyük aile değildir? (Aile bir yıldızın içinde değilse, bütün üyelerinin $k + 1$ noktalı ortak bir kümenin içinde olduğunu gösterin.)
:::

::: exercise exr:sunf-intersections {level=2}
$[n]$ kümesinin alt kümelerinden oluşan bir $\mathcal{G}$ ailesi için, bütün $A, B \in \mathcal{G}$ kümeleri $A \cap B \in \mathcal{G}$ koşulunu sağlıyorsa, bu aileye kesişime kapalı denir. $\mathcal{G}$, $[n]$ kümesinden farklı en az bir üyesi olan böyle bir aile olsun.

1. $[n]$ kümesinin en az bir noktasının en çok $0.6181 \, \lvert \mathcal{G} \rvert$ üyede bulunduğunu gösterin.
2. Böyle aileler için Frankl'ın sanısına denk olan bir sanı ifade edin ve denk olduğunu ispatlayın.
:::

::: exercise exr:sunf-equality {level=3}
@lem:sunf-two-variables içindeki eşitsizlikte eşitliği sağlayan, $[0, 1]^2$ içindeki bütün $(x, y)$ ikililerini bulun.
:::

::: exercise exr:sunf-log-frequency {level=3}
$\mathcal{F}$, hepsi sonlu olan $m \ge 2$ üyeli, birleşime kapalı bir aile olsun. En az bir noktanın en az $\frac{m - 1}{\log_2 m}$ üyede bulunduğunu entropi kullanmadan gösterin. (Boş olmayan her üyeyle kesişen en küçük bir $T$ nokta kümesi alın. $A \in \mathcal{F}$ olmak üzere $A \cap T$ kümeleri hakkında ne söyleyebilirsiniz?)
:::

::: exercise exr:sunf-kernel-size {level=3}
$0 \le l < k \le n$ ve $r \ge 2$ olsun. $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden oluşan ve $r$ taç yapraklı, çekirdeği en çok $l$ noktalı hiçbir ayçiçeği içermeyen bir aile olsun. (Çekirdeği daha büyük olan ayçiçeklerine izin vardır.) Şunu gösterin:
$$ \lvert \mathcal{F} \rvert \le \frac{k!}{(k-l-1)!} \, (r-1)^{l+1} \binom{n-l-1}{k-l-1} . $$
$k$, $l$ ve $r$ sabit tutulduğunda $n^{k-l-1}$ mertebesinin doğru olduğunu gösteren bir örnek verin.
:::

::: exercise exr:sunf-infinite {level=3}
Sonsuz ayçiçeği, farklı iki üyesinin bütün kesişimleri aynı küme olan sonsuz bir küme ailesidir.

1. $w \ge 1$ olsun. $w$-kümelerden oluşan her sonsuz ailenin sonsuz bir ayçiçeği içerdiğini gösterin.
2. Sonlu kümelerden oluşan ve üç taç yapraklı ayçiçeği içermeyen sonsuz bir aile bulun.
:::

::: exercise exr:sunf-nearly-closed {level=4 source=chaselovett2022}
Bu alıştırma, birleşime neredeyse kapalı olan aileler için $\psi$ sabitinin olabilecek en iyi sabit olduğunu gösterir [@chaselovett2022]. Büyük $n$ için $m = \lceil \psi n + n^{2/3} \rceil$ olsun. $\mathcal{F}_1$, $[n]$ içindeki bütün $m$-kümelerin ailesi, $\mathcal{F}_2$, $[n]$ kümesinin en az $(1 - \psi) n$ noktalı bütün alt kümelerinin ailesi ve $\mathcal{F} = \mathcal{F}_1 \cup \mathcal{F}_2$ olsun.

1. $\binom nm \ge \frac{1}{n+1} 2^{h(m/n) n}$ olduğunu gösterin. (Parametreleri $n$ ve $\frac mn$ olan bir binom rastgele değişkeninin en olası değeri hangisidir?)
2. $\lvert \mathcal{F}_2 \rvert / \lvert \mathcal{F}_1 \rvert \to 0$ olduğunu $n \to \infty$ için gösterin.
3. $A$ ve $B$, $\mathcal{F}$ ailesinin bağımsız ve düzgün dağılımlı rastgele üyeleri olsun. $\mathbb{P}(A \cup B \in \mathcal{F}) \to 1$ olduğunu gösterin. (Önce $A$ ve $B$'yi $\mathcal{F}_1$ içinde alın. $\lvert A \cup B \rvert$ sayısının beklenen değerini bulun ve Chebyshev eşitsizliğini kullanın.)
4. $\mathcal{F}$ içinde bütün noktaların sıklığının aynı olduğunu ve bu sıklığın $\psi$'ye yakınsadığını gösterin.
:::

::: exercise exr:sunf-six-points {level=2 compute=true}
$\mathcal{F}$, $[6]$ içindeki üçlülerden oluşan ve üç taç yapraklı ayçiçeği içermeyen bir aile olsun.

1. $\lvert \mathcal{F} \rvert \le 10$ olduğunu elle gösterin. (Bir nokta ikilisi kaç üyede bulunabilir?)
2. Bir programla 10 üyeli bir aile bulun. Böyle kaç aile vardır? Ailenizde herhangi iki üyenin kesiştiğini kontrol edin.
3. @prop:sunf-copies yardımıyla $f_3(3) \ge 20$ olduğunu gösterin.
:::

::: exercise exr:sunf-lean {level=2 lean=true}
`X : Finset α` olsun. Aşağıdakileri Lean'de Mathlib ile ifade edin ve ispatlayın:

1. `X.powerset` ailesi birleşime kapalıdır.
2. `a ∈ X` ise `X.powerset` ailesinin üyelerinin tam yarısı `a` elemanını içerir. (Bölmeden kaçının: bir sayının iki katının başka bir sayı olduğunu söyleyin.)
:::

## Konuşalım

- Bütün örnekler yarıma işaret ederken, birleşimler için entropi argümanı neden 0.38196'da durur? Yarım için bir ispat, bu ispatın görmediği neyi görmek zorunda olurdu?
- *Öğretin.* Her öğrenciye, üzerinde bir sayı ikilisi ya da üçlüsü olan bir kart verin. Sınıf, ayçiçeği oluşturan üç kart bulsun ve her zaman başarılı olmak için kaç kart gerektiğini saysın.
- Proje: En büyük sıklığı $\frac 12$ değerine yakın olan ama kuvvet kümesi olmayan birleşime kapalı aileler arayın. Rastgele üreteçlerle başlayın ve her seferinde bir üreteci değiştirin. Ailelerinizden hangileri daha küçük ailelerin çarpımıdır?
