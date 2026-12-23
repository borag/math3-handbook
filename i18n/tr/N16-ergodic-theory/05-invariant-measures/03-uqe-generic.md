---
title: "Jenerik noktalar ve periyodik yörüngeler"
source: content/N16-ergodic-theory/05-invariant-measures/03-uqe-generic.md
source_hash: "c59b6b8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac1N \sum_{n < N} \delta_{T^n x}$ ölçüsü, $x$'in yörüngesinin ilk $N$ noktasının her birine, tekrarlar da sayılarak, $\frac1N$ kütlesini koyar. $f$'nin buna göre integrali $A_N f(x)$'tir.

::: definition def:uqe-generic (Jenerik nokta)
$X$ kompakt bir metrik uzay, $T : X \to X$ sürekli ve $\mu$, $X$ üzerinde bir Borel olasılık ölçüsü olsun. Her $f \in C(X)$ için $A_N f(x) \to \int f \, d\mu$ ise $x$ noktasına, $\mu$ ile gösterilen **ölçünün jenerik noktası** (generic point of a measure) denir.
:::

Bir nokta en çok bir ölçü için jenerik olabilir. $A_N (f \circ T)(x) - A_N f(x) = \frac1N (f(T^N x) - f(x)) \to 0$ olduğundan bu ölçü değişmezdir.

$\partial B$ sınırı, hem $B$'nin kapanışında hem de tümleyeninin kapanışında bulunan noktaların kümesidir.

::: lemma lem:uqe-boundary (Sınırı küçük olan kümeler)
$x$, $\mu$ için jenerik olsun ve $B$, $\mu(\partial B) = 0$ olan bir Borel kümesi olsun. O zaman $A_N 1_B(x) \to \mu(B)$ olur.
:::

::: proof
$B$ boşsa ispatlanacak bir şey yoktur. Değilse $g_j(y) = \max(1 - j \, d(y, \overline{B}), 0)$ olsun. Bu sürekli fonksiyonlar azalarak $1_{\overline{B}}$'ye yakınsar. Dolayısıyla her $j$ için $A_N 1_B(x)$'in üst limiti en çok $\int g_j \, d\mu$'dür ve bu, $\mu(\overline{B}) = \mu(B)$ değerine yakınsar. $B$'nin tümleyeni için aynı sınır alt limiti verir.
:::

::: theorem thm:uqe-generic (Hemen hemen her nokta jeneriktir)
$X$ kompakt bir metrik uzay ve $T : X \to X$ sürekli olsun. $\mu \in M(X, T)$ ergodikse $\mu$'ye göre hemen hemen her $x$, $\mu$ için jeneriktir.
:::

::: proof
Tek bir $f$ fonksiyonu için, @thm:bkh-birkhoff gereğince, sıfır ölçülü bir $E_f$ kümesinin dışında $A_N f \to \int f \, d\mu$ olur. Sayılamaz çoklukta fonksiyon vardır, bu yüzden bunların sayılabilir bir kümesini kullanırız. @cor:sw-separable gereğince sayılabilir ve yoğun bir $D \subseteq C(X)$ kümesi vardır. $E = \bigcup_{f \in D} E_f$ kümesi sıfır ölçülüdür.

$x \notin E$, $f \in C(X)$ ve $\varepsilon > 0$ olsun. $\lVert f - g \rVert_\infty < \varepsilon$ olan bir $g \in D$ seçin. O zaman $A_N f(x)$ ile $A_N g(x)$ arasındaki fark $\varepsilon$'dan küçüktür, $f$ ile $g$'nin integralleri arasındaki fark da öyledir. Dolayısıyla $\lvert A_N f(x) - \int f \, d\mu \rvert$ ifadesinin üst limiti, her $\varepsilon$ için, en çok $2\varepsilon$'dur.
:::

::: example ex:uqe-doubling (Tek bir dönüşümün jenerik noktaları)
$T$ ikiye katlama dönüşümü olsun. $0$ noktası $\delta_0$ için, $\frac13$ ise $\frac12(\delta_{1/3} + \delta_{2/3})$ için jeneriktir. Bir sayı, ancak ve ancak $2$ tabanında [[normal-number|normal]] ise $m$ için jeneriktir. Her sürekli fonksiyon, dyadik aralıklar üzerindeki basamak fonksiyonlarının düzgün limitidir; öbür yön ise @lem:uqe-boundary ile gelir.

$x$'i $2$ tabanında, $\frac14$ olasılıkla $1$ olan bağımsız basamaklarla yazın. $x$'in dağılımı başka bir ergodik ölçüdür (@exr:uqe-uncountable). @fig:uqe-generic içindeki resmin sağ kısmı, basamakları böyle olan bir yörüngenin başlangıcını gösterir.
:::

::: figure fig:uqe-generic {fig=n16-uqe-generic width=0.95}
İkiye katlama dönüşümünün iki yörüngesinin ilk $10^5$ noktası, $32$ aralığa ayrılmış olarak. Başlangıç noktasının ikili basamakları rastgeledir. Sol: $1$ basamağının olasılığı $\frac12$'dir. Sağ: olasılığı $\frac14$'tür. Siyah çizgiler dağılımdır: solda yükseklik $1$'dir, sağda ise $5$ uzunluğunda ve $j$ tane $1$ içeren bir kelime için $32 \cdot (\frac14)^j (\frac34)^{5 - j}$'dir.
:::

@thm:uqe-generic ergodik bir $\mu$ gerektirir: $\mu = \frac12(\delta_0 + \delta_1)$ ve $\{0, 1\}$ kümesinin birim dönüşümü için hiçbir nokta jenerik değildir. Bir dönüşümün, hiçbir ölçü için jenerik olmayan noktaları da olabilir (@exr:uqe-no-limit).

## Tam kaydırmada periyodik yörüngeler

$T^q p = p$ ise $p$, $\frac1q \sum_{n<q} \delta_{T^n p}$ için jeneriktir. İrrasyonel bir dönmenin böyle ölçüleri yoktur. Bir tam kaydırmada ise bunlar her değişmez ölçüye yaklaşır. $\Sigma_k^{\pm}$ uzayının topolojisi için bkz. @prop:symb-two-sided. $w = w_0 \dots w_{l-1}$ kelimesinin $[w]$ [[cylinder-set|silindir kümesi]], $0 \le i < l$ için $x_i = w_i$ olan $x$ dizilerinin kümesidir.

::: theorem thm:uqe-periodic-dense (Periyodik yörüngeler ölçüler arasında yoğundur)
$X$, $\sigma$ kaydırmasıyla birlikte, tek yönlü $\Sigma_k$ uzayı ya da iki yönlü $\Sigma_k^{\pm}$ uzayı olsun. Ergodik olsun ya da olmasın, her $\mu \in M(X, \sigma)$ için, ölçüleri $\mu$'ye zayıf yakınsayan bir periyodik nokta dizisi vardır.
:::

::: proof
Şunu ileri sürüyoruz: her $L$ ve $\varepsilon > 0$ için öyle bir $p$ periyodik noktası vardır ki $\mu_p$ ölçüsü, uzunluğu $\le L$ olan her $w$ kelimesi için $\lvert \mu_p([w]) - \mu([w]) \rvert < \varepsilon$ koşulunu sağlar. Bu yeter: $L \to \infty$ ve $\varepsilon \to 0$ alın. Her iki ölçü de değişmezdir, dolayısıyla başka yerlerdeki bir silindirin ölçüsü, $0, \dots, l - 1$ yerlerindeki silindirin ölçüsüyle aynıdır. Sonlu sayıda koordinatın bir fonksiyonu, silindirlerin gösterge fonksiyonlarının bir bileşimidir, dolayısıyla integralleri yakınsar. $X$ üzerindeki sürekli bir fonksiyon düzgün sürekli olduğundan bu fonksiyonlar $C(X)$'te yoğundur.

*Uzun kelimelerin içinde sayma.* $n \ge L$ olsun ve $w$'nin uzunluğu $l \le L$ olsun. $n$ uzunluğundaki bir $u$ kelimesi için $\lvert u \rvert_w$, $u$ içinde $w$'nin bulunduğu yerlerin sayısı olsun. Her $j \le n - l$ için $\mu([w]) = \mu(\sigma^{-j}[w])$ ölçüsü, $n$ uzunluğunda olup $w$'yi $j$ yerinde bulunduran $u$ kelimeleri üzerinden $\mu([u])$'ların toplamıdır. $j$ üzerinden toplarız ve $(n - l + 1) \, \mu([w]) = \sum_{u} \mu([u]) \, \lvert u \rvert_w$ elde ederiz.

*Yapıştırma.* $\sum_u c_u = c$ ve $\sum_u \lvert \frac{c_u}{c} - \mu([u]) \rvert < \frac1n$ olacak biçimde $c \ge 1$ ve $c_u \ge 0$ tam sayılarını seçin. Her $u$ kelimesinin $c_u$ kopyasını art arda yazın ve $p$, $cn$ uzunluğundaki bu bloğu taşıyan periyodik dizi olsun. $w$'nin bir periyot içinde bulunduğu yerler, bir $u$'nun bir kopyasının içindeki yerlerdir; bunlara, iki kopyanın buluştuğu $c$ yerin her biri için en çok $l - 1$ yer eklenir. Dolayısıyla $\mu_p([w])$ ile $\frac{1}{cn} \sum_u c_u \lvert u \rvert_w$ arasındaki fark en çok $\frac{l - 1}{n}$'dir. $\lvert u \rvert_w \le n$ olduğundan bu toplam ile $\frac1n \sum_u \mu([u]) \lvert u \rvert_w$ arasındaki fark $\frac1n$'den küçüktür. Yukarıdaki sayıma göre bu son sayı, en çok $\frac{l - 1}{n}$ hatayla $\mu([w])$'dir. Hata toplam olarak $\frac{2L}{n}$'den küçüktür ve $n \ge \frac{2L}{\varepsilon}$ alırız.
:::

Periyodik bir ölçü ergodiktir. Demek ki bir tam kaydırmada $M(X, \sigma)$'nın köşeleri, @fig:uqe-simplex içindekilerden farklı olarak, onda yoğundur.

::: check chk:uqe-generic
1. $x \in \Sigma_2$ dizisinin $1, 2, 4, 8, \dots$ yerlerindeki sembolü $0$, öbür yerlerdeki sembolü $1$ olsun. $x$ hangi ölçü için jeneriktir? Yörüngesi, $111\ldots$ olmayan dizilerin açık $U$ kümesinde zamanın ne kadarını geçirir ve bu neden @lem:uqe-boundary ile çelişmez?
2. @thm:uqe-generic ispatı $X$'in kompakt olmasını nerede kullanır?
3. $\Sigma_2$ üzerinde $\mu = \frac12(\delta_{000\ldots} + \delta_{111\ldots})$ olsun. Her $n$ için, ölçüsü $\mu$'ye yakın olan bir periyodik nokta verin.
:::
