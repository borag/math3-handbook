---
title: "Çözümler"
source: content/C5-data-analysis/04-ridge-lasso/solutions.md
source_hash: "71629b06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rgl-opening
1. Merkezlemeden sonra $X$'in her sütununun ve $y$ vektörünün ortalaması 0'dır. Sabit bir sütunla, normal denklemler $\bar y - \bar x^{\mathsf T} b$ sabit terimini verir; burada $\bar x$, sütun ortalamalarının vektörüdür. İki ortalama da 0'dır, dolayısıyla sabit terim 0'dır. Uyum sabit bir sütun gerektirmez ve öngörü $\bar y$'yi geri ekler.
2. Hayır. Miligram cinsinden sütun, gram cinsinden sütunun 1000 katıdır; $s_j$ ölçeği de öyledir. Standartlaştırılmış sütun aynıdır, dolayısıyla katsayısı da aynıdır.
3. Uyum, yeni şaraplar için sabit bir kuraldır ve test verisini kullanmamalıdır. Kendi ortalamaları ve ölçekleri olan bir test kümesi kuralı değiştirirdi; tek bir yeni şarabın ise ölçeği hiç yoktur.
:::

::: answer chk:rgl-ridge
1. O zaman $H_\lambda = X (nI + \lambda I)^{-1} X^{\mathsf T} = X X^{\mathsf T} / (n + \lambda)$ ve $\operatorname{df}(\lambda) = \operatorname{tr}(X^{\mathsf T} X)/(n + \lambda) = pn/(n + \lambda)$ olur.
2. Tekil değeri en küçük olan son temel doğrultuyu. Onun çarpanı 0.243'tür.
3. Ağırlık $\lambda = \sigma^2/\tau^2$'dir, dolayısıyla iki katına çıkar. Daha çok gürültü, önsele göre veriye daha az güvenilmesi gerektiği anlamına gelir.
:::

::: answer chk:rgl-lasso
1. Sonuç $(2, 0, 0)$'dır.
2. 0'dır. @eq:rgl-kkt gereğince sıfırdan farklı bir katsayı $x_j^{\mathsf T} r / n = \pm 0.1$ olmasını gerektirir.
3. Kareler toplamı $n$ ile büyür, ama ceza büyümez. $1/n$ çarpanı olmadan aynı $\lambda$, daha çok satır için daha zayıf bir ceza verir. Çarpanla birlikte birinci terim bir ortalamadır ve $\lambda$'nın anlamı her $n$ için aynıdır.
:::

::: answer chk:rgl-coordinate
1. Burada $a_j = 1$ ve $r = y$'dir, dolayısıyla güncelleme $S_{0.1}(0.3) = 0.2$'dir.
2. Güncelleme, $j$ sütunu olmadan hesaplanan $r_j = r + x_j b_j$ artığını gerektirir. O zaman $x_j^{\mathsf T} r_j / n = x_j^{\mathsf T} r / n + a_j b_j$ olur.
3. İnce bir ızgarada komşu ağırlıklardaki çözümler birbirine yakındır; bu yüzden sıcak başlangıç yeni çözüme yakındır ve az sayıda tarama gerekir. Kaba bir ızgarada başlangıç daha uzaktadır.
:::

::: answer chk:rgl-path
1. Burada $x_j^{\mathsf T} y / n$, $n$ böleniyle, $j$ ölçümünün kaliteyle kovaryansıdır. Sütunun ölçeği 1'dir, dolayısıyla bu, korelasyon ile $y$'nin ölçeğinin çarpımıdır. Demek ki $\lambda_{\max}$, $y$'nin ölçeği ile mutlak değerce en büyük korelasyonun çarpımıdır.
2. $x_1 = x_2$ olsun ve $c$, tek $x_1$ sütunlu lassoyu minimize etsin. O zaman $(c, 0)$ ve $(0, c)$ aynı uyumu ve aynı 1-normu verir ve ikisi de minimum noktasıdır. $0 \le t \le 1$ olan her $(tc, (1-t)c)$ de öyledir.
3. Yedi: alkol, uçucu asitlik, sülfatlar, toplam kükürt dioksit, klorürler, sabit asitlik ve pH. Sabit asitlik 0.0624'te girdi ve 0.0418'de çıkar, yani 0.05'te içeridedir.
:::

::: answer chk:rgl-choose
1. Yol boyunca test hataları gürültülü kestirimlerdir ve bunların birçoğundan en küçüğünü alırız. En küçükleri, seçilen uyumun gerçek hatasının altında kalma eğilimindedir. Ayrıca ağırlığı test kümesi seçti, dolayısıyla test kümesi artık uyumdan bağımsız değildir.
2. Hayır. Kazanç yaklaşık 0.6 standart hatadır ve bu büyüklükte bir kazanç çoğu zaman test kümesinin gürültüsünden gelir.
3. Uyum $\hat y = (\mathbf{1}\mathbf{1}^{\mathsf T}/n) y$'dir ve $\mathbf{1}\mathbf{1}^{\mathsf T}/n$'nin izi 1'dir. Bu bölümde $y$ merkezlenmiştir, ortalama sayılmaz ve bu uyumun ortalamanın ötesinde 0 serbestlik derecesi vardır.
:::

::: answer chk:rgl-recovery
1. Sınır 0'dır, dolayısıyla $X\hat\beta_\lambda = 0$ olur. Gerçekte $y = \varepsilon$'dur ve $\lambda$ üzerindeki koşul $\lambda \ge 2\lambda_{\max}$ verir. @prop:rgl-lambda-max gereğince lasso 0 döndürür.
2. O zaman her $j \notin S$ için $X_S^{\mathsf T} x_j = 0$'dır, dolayısıyla tanımdaki her vektör 0'dır. 1-normu $0 = 1 - 1$'dir.
3. $2 \cdot 10 \cdot \ln 190 \approx 105$ satır.
:::

## Alıştırmalar

::: solution exr:rgl-one-variable
Tek sütunla @eq:rgl-ridge, $(x^{\mathsf T} x + \lambda) b = x^{\mathsf T} y$ olur. En küçük kareler katsayısı $x^{\mathsf T} y / x^{\mathsf T} x$'tir, dolayısıyla $\hat\beta_\lambda$ bu katsayının $x^{\mathsf T} x / (x^{\mathsf T} x + \lambda)$ katıdır. Tek tekil değer $d = \lVert x \rVert$'tir ve @eq:rgl-df, aynı çarpan olan $\operatorname{df}(\lambda) = d^2/(d^2 + \lambda)$'yı verir. Çarpan $\lambda = x^{\mathsf T} x$ için $\frac12$'dir.
:::

::: solution exr:rgl-soft-numbers
@thm:rgl-orthonormal gereğince lasso $S_1(z) = (2, 0, 0.2)$ verir. Ridge regresyonu $nz/(n + n) = z/2 = (1.5, -0.25, 0.6)$ verir. 1 eşiğinde sert eşikleme $\lvert z_j \rvert > 1$ olan elemanları tutar ve $(3, 0, 1.2)$ verir. 1-normlar 2.2, 2.35 ve 4.2'dir, yani en küçüğü lassonunkidir. Ridge regresyonu üç elemanın hepsini tutar, sert eşikleme ise büyük elemanları olduğu gibi tutar.
:::

::: solution exr:rgl-augmented
$\tilde X$ ve $\tilde y$ alt alta eklenmiş matris ve vektör olsun. O zaman $\tilde X^{\mathsf T} \tilde X = X^{\mathsf T} X + \lambda I$ ve $\tilde X^{\mathsf T} \tilde y = X^{\mathsf T} y$ olur, dolayısıyla $\tilde X$'in normal denklemleri @eq:rgl-ridge denklemidir. $\tilde X v = 0$ ise son $p$ satır $\sqrt{\lambda} v = 0$ verir, yani $v = 0$'dır. Demek ki herhangi bir en küçük kareler çözücüsü ridge regresyonunu hesaplayabilir.
:::

::: solution exr:rgl-equal-columns
Uyum yalnızca $s = b_1 + b_2$'ye bağlıdır. Sabit bir $s$ için $b_1^2 + b_2^2$ en küçük değerini $b_1 = b_2 = s/2$ noktasında alır ve bu değer $s^2/2$'dir. Dolayısıyla $s$, $\lVert y - xs \rVert^2 + \frac{\lambda}{2} s^2$ ifadesini minimize eder; bu da $s = x^{\mathsf T} y / (x^{\mathsf T} x + \lambda/2)$ verir. Ridge regresyonu ağırlığı eşit bölüştürür. Lassoda uyum aynı kalır, ama $s$'nin aynı işaretli iki parçaya her bölünüşü bir minimum noktasıdır; bu yüzden lassonun iki sütunu birden tutmak için bir nedeni yoktur.
:::

::: solution exr:rgl-lambda-max
İki sütun ortogonaldir ve her birinin uzunluğunun karesi 4'tür, dolayısıyla $X^{\mathsf T} X / n = I$'dır. Ayrıca $X^{\mathsf T} y / n = (8, 4)/4 = (2, 1)$'dir, yani $\lambda_{\max} = 2$'dir. @thm:rgl-orthonormal gereğince $\frac12$ ağırlığındaki lasso $(S_{1/2}(2), S_{1/2}(1)) = (1.5, 0.5)$'tir. Artık $r = y - 1.5 x_1 - 0.5 x_2 = (1, 0, 0, -1)$'dir. O zaman $x_1^{\mathsf T} r / 4 = \frac12$ ve $x_2^{\mathsf T} r / 4 = \frac12$ olur; bunlar, @eq:rgl-kkt koşulunun istediği gibi, $\lambda$ ile iki pozitif katsayının işaretlerinin çarpımlarıdır.
:::

::: solution exr:rgl-wine-df
$\operatorname{df}$ fonksiyonu 11'den 0'a iner, dolayısıyla $\log \lambda$ üzerinde ikiye bölme tek bir ağırlık bulur. Bu ağırlık $\lambda \approx 997$'dir ve test hatası 0.447'dir. Lasso yolundaki ilk beş ölçüm alkol, uçucu asitlik, sülfatlar, toplam kükürt dioksit ve klorürlerdir. Bu beşi üzerinde en küçük karelerin test hatası 0.435'tir. Demek ki seçilen beş ölçüm, on bir ölçümün hepsine yayılmış beş serbestlik dereceli ridge regresyonundan daha iyi öngörür. $\lambda = 997$ için ridge regresyonu güçlü ölçümlerin katsayılarını da çok küçültür.
:::

::: solution exr:rgl-df-derivative
$W$ ortogonal ve $M = \operatorname{diag}(\mu_1, \dots, \mu_p)$ olmak üzere $X^{\mathsf T} X = W M W^{\mathsf T}$ olsun. İz, devirli kaydırmalar altında değişmez, dolayısıyla $\operatorname{tr} H_\lambda = \operatorname{tr}\big( (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} X \big)$ olur. İzin içindeki matris $W (M + \lambda I)^{-1} M W^{\mathsf T}$'dir ve izi $\sum_j \mu_j / (\mu_j + \lambda)$'dır. Bu, $\mu_j = d_j^2$ ile @eq:rgl-df eşitliğidir. Her terimin türevi $-\mu_j/(\mu_j + \lambda)^2$, ikinci türevi $2\mu_j/(\mu_j + \lambda)^3 \ge 0$'dır. Demek ki $\operatorname{df}$ azalır ve dışbükeydir.
:::

::: solution exr:rgl-posterior-cov
Burada $V$ ortogonaldir ve $X^{\mathsf T} X + \lambda I = V (D^2 + \lambda I) V^{\mathsf T}$ olur. Dolayısıyla sonsal kovaryans $\sigma^2 \sum_j v_j v_j^{\mathsf T} / (d_j^2 + \lambda)$'dır. Bir $w$ birim vektörü için $w^{\mathsf T} \beta$'nın sonsal varyansı $\sigma^2 \sum_j (v_j^{\mathsf T} w)^2 / (d_j^2 + \lambda)$'dır. Her terim en çok $\sigma^2 (v_j^{\mathsf T} w)^2 / d_j^2$'dir ve bir $v_j^{\mathsf T} w$ sıfırdan farklıdır, dolayısıyla toplam $\sigma^2 w^{\mathsf T} (X^{\mathsf T} X)^{-1} w$'den küçüktür. $\tau \to \infty$ olduğunda $\lambda = \sigma^2/\tau^2 \to 0$ olur ve $\hat\beta_\lambda = \sum_j d_j (u_j^{\mathsf T} y) v_j / (d_j^2 + \lambda)$ beklenen değeri, $\sum_j (u_j^{\mathsf T} y) v_j / d_j$ en küçük kareler kestirimine yakınsar.
:::

::: solution exr:rgl-prior-lasso
Sonsal yoğunluğun logaritması, bir sabit farkıyla, şudur:
$$ -\frac{1}{2\sigma^2} \lVert y - Xb \rVert^2 - \frac{1}{\tau} \lVert b \rVert_1 = -\frac{n}{\sigma^2} \Big( \frac{1}{2n} \lVert y - Xb \rVert^2 + \frac{\sigma^2}{n\tau} \lVert b \rVert_1 \Big) . $$
Mod bunu maksimize eder, dolayısıyla $\lambda = \sigma^2/(n\tau)$ ile @eq:rgl-lasso fonksiyonunu minimize eder. Tek katsayılı modelde mod, $\lambda = \sigma^2/\tau$ ile $S_\lambda(y)$'dir ve $\lvert y \rvert \le \sigma^2/\tau$ için 0'dır. $\pi(b)$ sonsal yoğunluğu her yerde pozitiftir. $y > 0$ ve $b > 0$ için $\pi(b)/\pi(-b) = e^{2yb/\sigma^2} > 1$'dir. Bu yüzden pozitif taraftaki kütle negatif taraftaki kütleden ağır basar ve beklenen değer pozitiftir. $y < 0$ durumu bunun ayna görüntüsüdür. Beklenen değer bütün sonsal üzerinden ortalama alır ve tam olarak 0 olması için bir neden yoktur.
:::

::: solution exr:rgl-orthonormal-net
$X^{\mathsf T} X = nI$ ile birinci terim $\frac{1}{2n}\lVert y \rVert^2 - z^{\mathsf T} b + \frac12 \lVert b \rVert^2$'dir. Dolayısıyla elastik ağ, bir sabit artı $j$ üzerinden şu terimlerin toplamıdır:
$$ \frac{1 + \lambda(1 - \alpha)}{2} b_j^2 - z_j b_j + \lambda\alpha \lvert b_j \rvert . $$
$1 + \lambda(1 - \alpha)$'ya bölün. O zaman her terim, $\lambda\alpha / (1 + \lambda(1 - \alpha))$ eşiğiyle, $z_j / (1 + \lambda(1 - \alpha))$ noktasındaki @eq:prox-soft olur. Sonuç, istenen formüldür. Bir katsayı, $\lambda\alpha$ ağırlıklı lassoda olduğu gibi, ancak ve ancak $\lvert z_j \rvert \le \lambda\alpha$ ise 0'dır. Öteki katsayılara yumuşak eşikleme uygulanır ve sonra, ridge regresyonunda olduğu gibi, $1 + \lambda(1 - \alpha)$'ya bölünürler.
:::

::: solution exr:rgl-elastic-update
$b_j$ dışındaki bütün katsayıları sabitleyin. @prop:rgl-coordinate-update ispatındaki gibi, $b_j$'ye göre amaç fonksiyonu bir sabit farkıyla şudur:
$$ \frac{1}{2} \Big( \frac{\lVert x_j \rVert^2}{n} + \lambda(1 - \alpha) \Big) b_j^2 - \frac{x_j^{\mathsf T} r_j}{n} b_j + \lambda\alpha \lvert b_j \rvert . $$
@exr:rgl-orthonormal-net çözümü tek koordinatla formülü verir. $x_j = x_k$ eşit sütunları için bir $\hat b$ minimum noktasında $b_j$ ile $b_k$'nin yerini değiştirin. Uyum ve iki ceza da değişmez, dolayısıyla sonuç da bir minimum noktasıdır. $\alpha < 1$ için amaç fonksiyonu kesin dışbükeydir, çünkü $\lambda(1 - \alpha) \lVert b \rVert^2/2$ terimi öyledir. Demek ki minimum noktası tektir ve $\hat b_j = \hat b_k$ olur.
:::

::: solution exr:rgl-wine-raw
Ham birimlerde $\lambda_{\max} = 4.896$'dır ve onu toplam kükürt dioksit belirler. İlk giren dört ölçüm toplam kükürt dioksit, alkol, serbest kükürt dioksit ve sabit asitliktir. @fig:rgl-lasso-path içinde bunlar alkol, uçucu asitlik, sülfatlar ve toplam kükürt dioksitti. Ham bir sütun standartlaştırılmış sütunun $s_j$ katıdır, dolayısıyla $y$ ile kovaryansı da $s_j$ katıdır. Kükürt dioksitlerin ölçekleri litre başına yaklaşık 34 ve 10 mg iken uçucu asitliğinki litre başına 0.18 g'dır. Bu yüzden ceza, büyük ölçekli sütunlar için ucuzdur. Bu, 1-norm için @pit:ols-ridge-scale durumudur: lassonun hangi ölçümleri tutacağını birimlerin seçimi belirler.
:::

::: solution exr:rgl-wine-seed
5 tohumuyla test kümesi değişir, eğitim ortalamaları ve ölçekleri de değişir. Lassonun en küçük test hatası $\lambda \approx 0.0062$'de 0.435'tir. On ölçüm tutar: yoğunluk dışındakilerin hepsini. Ridge regresyonunun en küçük test hatası $\lambda = 10^{2.45} \approx 282$'de 0.430'dur. En küçük karelerin hatası 0.437, ortalamanınki 0.617'dir. Lasso yolundaki ilk dört ölçüm, önceki gibi, alkol, uçucu asitlik, sülfatlar ve toplam kükürt dioksittir. Yol başlangıcında kararlıdır, ama seçilen ağırlık ve tutulan ölçümlerin sayısı kararlı değildir.
:::

::: solution exr:rgl-wine-path
`examples/C5/shrink/cd.go` içindeki `Path` yöntemi bunu $10^{-12}$ toleransıyla yapar. Katsayılar 0'dan @sec:rgl-path kısmındaki düğümlerin sırasıyla ayrılır: alkol, uçucu asitlik, sülfatlar, toplam kükürt dioksit, klorürler, sabit asitlik ve pH, sonra serbest kükürt dioksit, sitrik asit, kalıntı şeker ve yoğunluk. Sabit asitlik 0.042 yakınında 0'a döner ve 0.0068 yakınında 0'dan yeniden ayrılır. Test hataları @fig:rgl-test-error içindeki lasso eğrisidir; en küçüğü 0.0298'de 0.432'dir. Bütün yol 4938 tarama alır. İlk ağırlıklar 1 ya da 2 tarama gerektirir ve daha çok sütun girdikçe bu sayı büyür. Yoğunluk girdikten sonraki son 19 ağırlığın her biri yaklaşık 140 tarama gerektirir. Yoğunluğun varyans şişirme faktörü büyüktür ve koordinat inişi korelasyonlu sütunlar boyunca yavaştır.
:::

::: solution exr:rgl-lean
@exr:dmx-lean alıştırmasında olduğu gibi, Gram matrisi `Matrix.posSemidef_conjTranspose_mul_self` gereğince pozitif yarı tanımlıdır. $tI$ matrisi $t > 0$ için `Matrix.PosDef.one.smul` gereğince pozitif tanımlıdır. Pozitif yarı tanımlı bir matris ile pozitif tanımlı bir matrisin toplamı pozitif tanımlıdır. İspat, el kitabının Mathlib sürümüyle denetimden geçti.

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) {t : ℝ} (ht : 0 < t) :
    (Xᵀ * X + t • (1 : Matrix (Fin p) (Fin p) ℝ)).PosDef := by
  have h : (Xᵀ * X).PosSemidef := by
    simpa using Matrix.posSemidef_conjTranspose_mul_self X
  exact Matrix.PosDef.posSemidef_add h (Matrix.PosDef.one.smul ht)
```
:::

::: solution exr:rgl-kkt-direct
$r = y - X\hat b$ ve $c_j = x_j^{\mathsf T} r / n$ olsun. O zaman
$$ F(\hat b + t e_j) - F(\hat b) = -t c_j + \frac{t^2}{2n} \lVert x_j \rVert^2 + \lambda \big( \lvert \hat b_j + t \rvert - \lvert \hat b_j \rvert \big) . $$
$\hat b$ minimum noktası olsun. $\hat b_j \ne 0$ ise küçük $t$ için son terim $\lambda t \operatorname{sign} \hat b_j$'dir. $t > 0$ ile ve $t < 0$ ile bölün ve $t \to 0$ alın: bu, $c_j \le \lambda \operatorname{sign} \hat b_j$ ve $c_j \ge \lambda \operatorname{sign} \hat b_j$ verir. $\hat b_j = 0$ ise son terim $\lambda \lvert t \rvert$'dir ve aynı limitler $c_j \le \lambda$ ve $c_j \ge -\lambda$ verir.

Karşıtı için $g = c/\lambda$ olsun. @eq:rgl-kkt gereğince her $j$ için $\lvert g_j \rvert \le 1$'dir ve $g^{\mathsf T} \hat b = \lVert \hat b \rVert_1$'dir. Dolayısıyla her $b$ için $g^{\mathsf T} b \le \lVert b \rVert_1$ olur. Kareyi açın:
$$ F(b) - F(\hat b) = \frac{1}{2n} \lVert X(b - \hat b) \rVert^2 - \lambda g^{\mathsf T} (b - \hat b) + \lambda \big( \lVert b \rVert_1 - \lVert \hat b \rVert_1 \big) . $$
Son iki terimin toplamı $\lambda( \lVert b \rVert_1 - g^{\mathsf T} b ) \ge 0$'dır. Bu, eşitsizliği verir ve $\hat b$ minimum noktasıdır.
:::

::: solution exr:rgl-unique
@prop:rgl-fit-unique gereğince bütün minimum noktalarının uyumu, dolayısıyla $r$ artığı ve $E$ kümesi aynıdır. @eq:rgl-kkt gereğince sıfırdan farklı bir katsayı için $\lvert x_j^{\mathsf T} r \rvert / n = \lambda$'dır, dolayısıyla her minimum noktası $E$'nin dışında 0'dır. O zaman iki minimum noktası $b$ ve $b'$, $X_E b_E = X_E b'_E$ eşitliğini sağlar ve sütunlar bağımsız olduğundan $b_E = b'_E$ olur. $E$ üzerinde @eq:rgl-kkt, $s_j = x_j^{\mathsf T} r / (n\lambda)$ ile $X_E^{\mathsf T} (y - X_E b_E) = n\lambda s$ biçimindedir ve bunu çözmek $A = E$ ile @eq:rgl-piece eşitliğini verir. $b_E$'nin bazı elemanları 0 olabilir. Örnek için $\lVert x \rVert^2 = n$ olmak üzere $x_1 = x_2 = x$ ve $y = x$ olsun. $0 < \lambda < 1$ için $E = \{1, 2\}$'dir ve $0 \le t \le 1 - \lambda$ olan her $(t, 1 - \lambda - t)$ minimum noktasıdır.
:::

::: solution exr:rgl-path-two
Birinci katsayı $\lambda_1 = c_1$'de girer ve birinci parçada $b = (c_1 - \lambda, 0)$'dır. İkinci sütunun artıkla kovaryansı $c_2 - \rho(c_1 - \lambda)$'dır. Bu, $+\lambda$'ya $\lambda_2 = (c_2 - \rho c_1)/(1 - \rho)$'da ulaşır; $c_2 > \rho c_1$ olduğunda bu değer $(0, c_1)$ içindedir. $-\lambda$'ya ise $\lambda_2 = (\rho c_1 - c_2)/(1 + \rho)$'da ulaşır; $c_2 < \rho c_1$ olduğunda bu değer pozitiftir. $c_2 = \rho c_1$ için ikinci katsayı $\lambda = 0$'a kadar 0 kalır. $\lambda_2$'nin altında, $(1, s_2)$ işaretleriyle @eq:rgl-piece şunu verir:
$$ b_1 = \frac{c_1 - \rho c_2 - \lambda(1 - \rho s_2)}{1 - \rho^2} , \qquad b_2 = \frac{c_2 - \rho c_1 - \lambda(s_2 - \rho)}{1 - \rho^2} . $$
$\lambda_2$'de bu, $b_2 = 0$ verir ve $\lambda_2$'nin altında $b_2$'nin işareti $s_2$'dir. $[0, \lambda_2]$ üzerinde $b_1 > 0$ olduğu kontrol edilir, dolayısıyla başka düğüm yoktur. $c_2 < \rho c_1$ olduğunda birinci sütun zaten $c_2$ kovaryansından fazlasını açıklar ve ikinci katsayı bunu negatif bir işaretle düzeltir.
:::

::: solution exr:rgl-fast-rate
$\Delta = \hat\beta_\lambda - \beta^*$ yazın. $S$ üzerinde $\lvert \hat\beta_j \rvert \ge \lvert \beta^*_j \rvert - \lvert \Delta_j \rvert$, $S$'nin dışında ise $\hat\beta_j = \Delta_j$'dir. Bu, alıştırmadaki eşitsizliği verir. Hölder eşitsizliği ve $\lambda$ üzerindeki koşul gereğince @eq:rgl-basic şunu verir:
$$ \frac{1}{2n} \lVert X\Delta \rVert^2 \le \frac{\lambda}{2} \lVert \Delta \rVert_1 + \lambda \Big( \sum_{j \in S} \lvert \Delta_j \rvert - \sum_{j \notin S} \lvert \Delta_j \rvert \Big) = \frac{3\lambda}{2} \sum_{j \in S} \lvert \Delta_j \rvert - \frac{\lambda}{2} \sum_{j \notin S} \lvert \Delta_j \rvert . $$
Sol taraf en az 0'dır, dolayısıyla $\Delta$ konidedir. Son terimi atın ve $\sum_{j \in S} \lvert \Delta_j \rvert \le \sqrt{k} \lVert \Delta \rVert$ eşitsizliğini ve koşulu kullanın:
$$ \kappa \lVert \Delta \rVert^2 \le \frac{1}{n} \lVert X\Delta \rVert^2 \le 3\lambda\sqrt{k} \lVert \Delta \rVert . $$
Demek ki $\lVert \Delta \rVert \le 3\sqrt{k}\lambda/\kappa$ ve ardından $\frac1n \lVert X\Delta \rVert^2 \le 3\lambda\sqrt{k} \cdot 3\sqrt{k}\lambda/\kappa = 9k\lambda^2/\kappa$ olur.
:::

::: solution exr:rgl-tibshirani
1. $\hat b$, @eq:rgl-lasso fonksiyonunu minimize etsin ve $t = \lVert \hat b \rVert_1$ olsun. $\lVert b \rVert_1 \le t$ olan her $b$ için $F(b) \ge F(\hat b)$, $\frac{1}{2n}\lVert y - Xb \rVert^2 \ge \frac{1}{2n}\lVert y - X\hat b \rVert^2 + \lambda(t - \lVert b \rVert_1) \ge \frac{1}{2n}\lVert y - X\hat b \rVert^2$ verir. Demek ki $\hat b$ kısıtlı problemi çözer. Kısıtlı problemin her $b'$ çözümü de @eq:rgl-lasso fonksiyonunu minimize eder: $\lVert y - Xb' \rVert^2 \le \lVert y - X\hat b \rVert^2$ ve $\lVert b' \rVert_1 \le t$, $F(b') \le F(\hat b)$ verir. Dolayısıyla iki problemin çözümleri aynıdır. Tersine, $t > 0$, bir en küçük kareler çözümünün alabileceği en küçük 1-normun altında olsun ve $\hat b$ kısıtlı problemi çözsün. Kısıt dışbükeydir ve bir iç noktası vardır; bu yüzden KKT koşulları, $\hat b$'nin $\frac{1}{2n}\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1$ ifadesini minimize ettiği bir $\lambda \ge 0$ çarpanı verir. $\lambda = 0$ olsaydı $\hat b$, $\lVert \hat b \rVert_1 \le t$ olan bir en küçük kareler çözümü olurdu; bu olanaksızdır. Demek ki $\lambda > 0$'dır ve tamamlayıcı gevşeklik $\lVert \hat b \rVert_1 = t$ verir. O zaman ilk yarı, bu $\lambda$ ile, iki problemin çözümlerinin aynı olduğunu gösterir.
2. Her $s$ için $s^{\mathsf T} b \le \lVert b \rVert_1$'dir ve $s_j = \operatorname{sign} b_j$ için eşitlik vardır. Dolayısıyla $\lVert b \rVert_1 = \max_s s^{\mathsf T} b$ olur. Problem, dışbükey bir kuadratik fonksiyonu $2^p$ doğrusal kısıt altında minimize eder.
3. @thm:rgl-orthonormal gereğince $\lVert \hat\beta_\lambda \rVert_1 = \sum_j (\lvert z_j \rvert - \lambda)_+$'dır. Bu, $\lambda$'ya göre sürekli ve parçalı doğrusaldır ve 0'a ulaşana kadar kesin azalır. $t$ verildiğinde $\lvert z_{(1)} \rvert \ge \dots \ge \lvert z_{(p)} \rvert$ biçiminde sıralayın, $z_{(p+1)} = 0$ koyun ve $\sum_{i \le m} (\lvert z_{(i)} \rvert - \lvert z_{(m+1)} \rvert) \ge t$ olan en küçük $m$'yi alın. O zaman $\lambda = \big( \sum_{i \le m} \lvert z_{(i)} \rvert - t \big)/m$ olur.
:::

::: solution exr:rgl-lars
1. $c = X^{\mathsf T} (y - Xb)/n$ olsun. Bir $b_A \leftarrow b_A + \gamma d_A$ adımı $c_A$'yı $-\gamma X_A^{\mathsf T} X_A d_A / n = -\gamma s$ kadar değiştirir. Her aktif $c_j$'nin işareti $s_j$, büyüklüğü $C$'dir; dolayısıyla her büyüklük $C - \gamma$ olur.
2. Aktif olmayan bir kovaryans $c_k - \gamma a_k$ olur ve büyüklüğü $C - \gamma$'ya eşit olduğunda katılır. $c_k - \gamma a_k = C - \gamma$ denklemi $\gamma = (C - c_k)/(1 - a_k)$'yı, $c_k - \gamma a_k = -(C - \gamma)$ ise $\gamma = (C + c_k)/(1 + a_k)$'yı verir. Değişken, bunların pozitif olan ilkinde girer.
3. Satır 9 olmadan aktif bir katsayı bir parça üzerinde 0'dan geçebilir, bu sırada kovaryansı $s_j$ işaretini korur. O noktanın ötesinde $b_j$'nin işareti $-s_j$'dir ve $c_j = \lambda s_j$, $\lambda \operatorname{sign} b_j$ değildir; dolayısıyla @eq:rgl-kkt bozulur. Böyle bir ilk geçişten önce LARS yolu her $\lambda$'da @eq:rgl-kkt koşulunu sağlar, yani bir lasso çözümüdür. Lassonun minimum noktasının tek olduğu yerde iki yol uyuşur.
:::
