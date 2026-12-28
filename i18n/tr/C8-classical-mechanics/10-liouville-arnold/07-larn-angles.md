---
title: "Etki-açı değişkenleri"
source: content/C8-classical-mechanics/10-liouville-arnold/07-larn-angles.md
source_hash: "a60df4b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her tor üzerinde açılarımız, torlara enine etkilerimiz var. İkisi birlikte kanonik koordinatlar olsun diye her tor üzerindeki açıları kaydırırız [@arnold1989, §50].

## Teorem

::: theorem thm:larn-action-angle (Etki-açı değişkenleri) {lean="none: the proof needs a smooth family of invariant tori and closed forms on it, which Mathlib does not have"}
$F_1, \dots, F_n$, $(N, \omega)$ üzerinde $H$'nin involüsyondaki integralleri ve $\mathcal{T}$, $M_{f^0}$'ın kompakt bir regüler bileşeni olsun. Bir $W \supseteq \mathcal{T}$ açık kümesi, bir $D \subseteq \mathbb{R}^n$ açık kümesi ve bir $(\varphi, I) \colon W \to T^n \times D$ difeomorfizması vardır, öyle ki
$$ \omega = \sum_{j = 1}^nd\varphi_j \wedge dI_j , $$ {#eq:larn-canonical}
$I$, $F$'nin bir fonksiyonudur ve $H$, $I$'nın bir $E(I)$ fonksiyonudur. $N$ üzerinde $\omega = -d\lambda$ ise $I_j$ olarak @eq:larn-action-integral etkileri alınabilir. Bu koordinatlarda Hamilton denklemleri şunlardır:
$$ I_j' = 0 , \qquad \varphi_j' = \nu_j(I) = \frac{\partial E}{\partial I_j}(I) , $$ {#eq:larn-equations}
çözümleri $I = \text{sabit}$, $\varphi(t) = \varphi(0) + t\nu(I)$'dır.
:::

::: proof
$\Psi \colon T^n \times B \to W$, açılarını $\tilde\varphi$ ile yazdığımız, @lem:larn-neighbor-tori lemmasındaki aile olsun.

*Torun yakınında bir ilkel.* $\Psi^*\omega$ formu kapalıdır ve @prop:larn-lagrangian gereğince $T^n \times \{f^0\}$ üzerinde sıfırdır. $B$ bir yuvar olduğundan, $T^n \times B$'nin birim dönüşümü $(\tilde\varphi, f) \mapsto (\tilde\varphi, f^0)$ dönüşümüne homotoptur. @thm:drc-homotopy-invariance gereğince $\Psi^*\omega$'nın sınıfı, bu dönüşüm altındaki geri çekmesinin sınıfıdır ve bu $0$'dır. Demek ki bir $\lambda$ için $W$ üzerinde $\omega = -d\lambda$'dır. $T^*Q$ üzerinde $\lambda = \sum p_i\,dq^i$ alırız.

*$(\tilde\varphi, I)$ koordinatları.* @lem:larn-actions-independent gereğince $f \mapsto I(f)$ dönüşümü bir yerel difeomorfizmadır. $B$'yi küçülttükten sonra bir $D$ açık kümesi üzerine bir difeomorfizmadır ve $B$'yi, $D$ bir yuvar olacak biçimde seçebiliriz. Demek ki $(\tilde\varphi, I)$, $W$ üzerinde koordinatlardır. Aynı lemma gereğince bu koordinatlardaki $\partial_{\tilde\varphi_j}$ alanı $I_j$'nin Hamilton alanıdır. Demek ki bütün $w$'ler için $\omega(\partial_{\tilde\varphi_j}, w) = dI_j(w)$'dir ve
$$ \omega = \sum_jd\tilde\varphi_j \wedge dI_j + \beta , \qquad \beta = \sum_{i < j}\beta_{ij}\,dI_i \wedge dI_j . $$ {#eq:larn-before-shift}

*Kaydırma.* $d\omega = 0$ olduğundan $d\beta = 0$'dır. $d\beta$'nın $d\tilde\varphi_k \wedge dI_i \wedge dI_j$ içeren parçası $\partial\beta_{ij}/\partial\tilde\varphi_k$'dır. Demek ki $\beta$ yalnızca $I$'ya bağlıdır ve $D$ yuvarı üzerinde kapalı bir formdur. @thm:drc-poincare-lemma gereğince $\alpha = \sum_js_j(I)\,dI_j$ ile $\beta = d\alpha$'dır. $\varphi_j = \tilde\varphi_j + s_j(I)$ koyun. O zaman
$$ \sum_jd\varphi_j \wedge dI_j = \sum_jd\tilde\varphi_j \wedge dI_j + d\alpha = \omega . $$
Her tor üzerinde açılar yalnızca sabitler kadar kaydırılır, dolayısıyla $(\varphi, I)$ yine $T^n \times D$ üzerine bir difeomorfizmadır.

*Denklemler.* $H$ her tor üzerinde sabittir: $dH = \omega(X_H, \cdot)$, @prop:larn-commuting önermesinin 4. iddiası ve @prop:larn-lagrangian gereğince, torun teğet vektörleri üzerinde sıfırdır. Demek ki $H = E(I)$'dır ve @eq:larn-equations, konum olarak $\varphi$ ve momentum olarak $I$ ile, kanonik koordinatlardaki Hamilton denklemleridir.
:::

::: definition def:larn-action-angle (Etki-açı değişkenleri) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
@thm:larn-action-angle teoremindeki gibi, $\varphi_j$ açıları $2\pi$ modülünde olan $(\varphi, I)$ koordinatlarına $\mathcal{T}$'nin yakınında **etki-açı değişkenleri** (action-angle variables) denir. $I_j$'ler **etki değişkenleri**, $\varphi_j$'ler ise **açı değişkenleri**dir.
:::

Yeni açılar her tor üzerinde, bir sabit farkıyla, @thm:larn-liouville-arnold teoreminin açılarıyla uyuşur. Demek ki @eq:larn-equations içindeki frekanslar eskileridir, ama şimdi $I$'nın fonksiyonlarıdır. $\varphi(t) = \varphi(0) + t\nu(I)$ olduğundan yakın torlar üzerindeki iki hareketin uzaklığı $t$'ye göre en çok doğrusal büyür. @fig:lagm-chaos içindeki gibi üstel büyüme $W$'nin içinde ortaya çıkmaz.

Bunlar ne ölçüde biriciktir? $(\varphi', I')$, $W$ üzerinde, $I' = \text{sabit}$ torları aynı olan başka etki-açı değişkenleri olsun. O zaman $I'$, $I$'nın bir fonksiyonudur ve $I'_j$'nin akışı $\varphi$'yi $s\,\partial I'_j/\partial I_k$ kadar hareket ettirir. $s = 2\pi$'de bu birim dönüşümdür, dolayısıyla bütün $\partial I'_j/\partial I_k$'ler tam sayıdır. Süreklilik gereğince bağlantılı $D$ için sabittirler. Demek ki bir $C$ tam sayı matrisiyle $I' = CI + \text{sabit}$'tir. Simetri gereğince $C^{-1}$ de bir tam sayı matrisidir ve $C \in \mathrm{GL}_n(\mathbb{Z})$'dir.

::: example ex:larn-oscillator-variables (Osilatör)
$n = 1$ ve $\nu > 0$ ile $H = \frac12(p^2 + \nu^2q^2)$ olsun. $H = E$ düzeyi, yarı eksenleri $\sqrt{2E}/\nu$ ve $\sqrt{2E}$ olan bir elipstir. Alanı $2\pi E/\nu$'dür, dolayısıyla
$$ I = \frac E\nu , \qquad E(I) = \nu I , \qquad q = \sqrt{\frac{2I}\nu}\sin\varphi , \quad p = \sqrt{2I\nu}\cos\varphi . $$ {#eq:larn-oscillator}
@ex:cano-polar ve $(q, p) \mapsto (q/\sqrt\nu, \sqrt\nu\,p)$ kanonik dönüşümü gereğince $dq \wedge dp = d\varphi \wedge dI$'dır. $dE/dI = \nu$ frekansı $I$'ya bağlı değildir. $I$ fonksiyonu orijinde pürüzsüzdür, ama $\varphi$ orada tanımlı değildir. Orijin regüler bir nokta değildir.
:::

## Bir üreteç fonksiyon

Klasik kitaplar açıları bir $S$ fonksiyonundan bulur. Bu, Bölüm 9'un yöntemidir (@def:hjac-generating-function ve @prop:hjac-separation).

::: proposition prop:larn-generating ($S$'den açılar) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$N = T^*Q$ olsun ve $x \in W$, yakınında $(q, I) = (q^1, \dots, q^n, I_1, \dots, I_n)$'nin $N$'nin koordinatları olduğu bir nokta olsun. $x$'in yakınında şu koşulu sağlayan pürüzsüz bir $S(q, I)$ fonksiyonu vardır:
$$ p_i = \frac{\partial S}{\partial q^i} , \qquad \varphi_j = \frac{\partial S}{\partial I_j} . $$ {#eq:larn-generating}
Sabit tutulan $I$ için $S$'nin farkları, tor üzerindeki eğriler boyunca $\int p\,dq$ integralleridir.
:::

::: proof
$x$'in yakınında açıların $\mathbb{R}$'de pürüzsüz değerleri vardır. @eq:larn-canonical gereğince $d\bigl( \sum p_i\,dq^i + \sum\varphi_j\,dI_j \bigr) = -\omega + \omega = 0$'dır. Demek ki bu form $x$'in yakınında $dS$'dir. Kısmi türevleri $(q, I)$ koordinatlarında okuruz. $dI = 0$ için $dS = \sum p_i\,dq^i$ elde ederiz.
:::

@eq:larn-action-integral gereğince bütün $\gamma_j$ eğrisi boyunca $S$ fonksiyonu $2\pi I_j$ kadar büyür. Demek ki $S$'nin tor üzerinde birçok değeri vardır. $\varphi_j$ türevleri, olması gerektiği gibi, $2\pi$ kadar büyür.

::: pitfall pit:larn-folds (Konumlar torun tamamı üzerinde koordinat değildir)
Bir torun $Q$ üzerinde kıvrımları vardır: $Q$'ya izdüşümün bir yerel difeomorfizma olmadığı noktalar. $n = 1$ için bunlar dönüş noktalarıdır. Orada $q$, tor üzerinde bir koordinat değildir. $S(q)$ fonksiyonunun orada birleşen iki kolu vardır ve $\partial^2S/\partial q^2$ sınırlı değildir. Demek ki @thm:larn-action-angle teoreminin yalnızca $S$'yi kullanan bir ispatının kıvrımlarda bir boşluğu vardır. Yukarıdaki ispat $q$'yu kullanmaz.
:::

## Bir serbestlik derecesinin periyodu

::: corollary cor:larn-period (Periyot ve etki) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$n = 1$ olsun ve bir açık aralıktaki her $E$ için $H = E$'nin regüler bileşeni, pürüzsüz bir aile içinde, kapalı bir eğri olsun. $I(E)$, $\gamma$ hareket boyunca yönlendirilmek üzere, onun etkisi olsun. O zaman periyot şudur:
$$ T(E) = 2\pi\,\frac{dI}{dE}(E) . $$ {#eq:larn-period}
:::

Bunu @exr:larn-period alıştırmasında ispatlarsınız. Özel olarak burada $dI/dE > 0$'dır, dolayısıyla $E(I)$'nın türevi $\nu = 2\pi/T \ne 0$'dır. Osilatör için $I = E/\nu$, $T = 2\pi/\nu$ verir. $H$'nin bir minimumu etrafındaki eğriler için aynı bağıntı alan için de geçerlidir: $T$, çevrelenen alanın enerjiyle büyüme hızıdır.

@fig:larn-action-angle sarkacın etki-açı değişkenlerini gösteriyor. $\varphi$'nin sabit olduğu çizgiler her periyodu eşit sürelere böler.

::: figure fig:larn-action-angle {fig=c8-larn-action-angle width=0.95}
Ayırıcı eğrisinin içinde sarkaç. (a) $I$'nın eşit adımlarıyla beş düzey ve on iki $\varphi = \text{sabit}$ eğrisi. Bir halkanın bütün hücrelerinin alanı aynıdır. (b) $\varphi$ ve $I$ düzleminde aynı eğriler. Hareket yatay doğruları izler; $I$ büyüdükçe daha yavaştır. Kesikli doğru ayırıcı eğridir: $I = 8/\pi$.
:::

## Bilgisayarda etki

Dönüş noktaları $a < b$ olan $H = p^2/(2m) + U(q)$ için etki $\frac1\pi\int_a^b\sqrt{2m(E - U)}\,dq$'dur. İntegrandın uçlardaki eğimi sonsuzdur. 3\. adımdaki değişken değiştirme bunu giderir.

::: algorithm alg:larn-action (Bir düzey eğrisinin etkisi)
1. girdi: $m > 0$, $U$, $E$, $U(a) = U(b) = E$, aralarında $U < E$, $U'(a) \ne 0$ ve $U'(b) \ne 0$ olan $a < b$ dönüş noktaları ve bir $n \ge 1$ düğüm sayısı
2. $J = 0$ koyun
3. $j = 0, \dots, n - 1$ için: $s = (j + \frac12)\pi/n$ ve $q = \frac{a + b}2 - \frac{b - a}2\cos s$ koyun
4. aynı adımda $p = \sqrt{2m\max(0, E - U(q))}$'yu hesaplayın ve $p\,\frac{b - a}2\sin s$'yi $J$'ye ekleyin
5. $J/n$'yi döndürün
:::

```go file=examples/C8/actionangle/actionangle.go region=action
c, d := (a+b)/2, (b-a)/2
sum := 0.0
for j := 0; j < n; j++ {
    s := (float64(j) + 0.5) * math.Pi / float64(n)
    q := c - d*math.Cos(s)
    p := math.Sqrt(math.Max(0, 2*m*(e-u(q))))
    sum += p * d * math.Sin(s)
}
return sum / float64(n)
```

$s$'ye göre integrand, periyodu $2\pi$ olan pürüzsüz bir fonksiyona genişler. Orta nokta kuralının burada bu kadar iyi olmasının nedeni budur. $0$ ile alınan maksimum, $a$ ve $b$'deki yuvarlama hatalarından doğan negatif bir sayıya karşı korur. Bir ayırıcı eğri üzerindeki gibi $U'(a) = 0$ ise dönüş noktasına sonlu sürede ulaşılmaz. İntegral yine vardır, ama kural daha yavaş yakınsar.

::: algorithm alg:larn-frequency (Etkiden periyot)
1. girdi: kapalı eğrilerin bir ailesi için bir $E \mapsto I(E)$ fonksiyonu, bir $E$ enerjisi ve $E - h$ ile $E + h$ aileye ait olacak biçimde bir $h > 0$ adımı
2. $I_+ = I(E + h)$ ve $I_- = I(E - h)$'yi hesaplayın
3. $T = 2\pi(I_+ - I_-)/(2h)$'yi döndürün
:::

```go file=examples/C8/actionangle/actionangle.go region=frequency
return 2 * math.Pi * (action(e+h) - action(e-h)) / (2 * h)
```

Hata yaklaşık $\frac{2\pi}6h^2I'''(E)$'dir; buna $10^{-16}/h$ büyüklüğünde yuvarlama hataları eklenir. Bir periyot için ne harekete ne de saate, yalnızca iki alana gerek vardır. Bir ayırıcı eğrinin yakınında $I'''$ büyüktür ve $h$, ona uzaklığa göre küçük olmalıdır.

::: check chk:larn-angles
1. $n = 1$ ve $I > 0$ için $E(I) = I + I^2$ olsun. Periyodu $E$'nin bir fonksiyonu olarak bulun.
2. $E(I) = \nu_1I_1 + \nu_2I_2$ için $\varphi' = (\varphi_1 + \varphi_2, \varphi_2)$ yeni açılarını kullanın. $I'$'yü ve $E(I')$'yü bulun.
3. Kütlesi $m$ olan bir parçacık, aralarındaki uzaklık $\ell$ olan iki duvar arasında serbestçe hareket ediyor. $I(E)$'yi alandan bulun ve @eq:larn-period eşitliğini kontrol edin.
:::
