---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/02-global-plane-curves/exercises.md
source_hash: "bce84591"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gpc-ellipse-vertices {level=1}
$a > b > 0$ olsun. Saat yönünün tersine dolaşılan $x^2/a^2 + y^2/b^2 = 1$ elipsinin işaretli eğriliğinin en büyük ve en küçük değerini ve dört tepe noktasındaki oskülatör çemberlerin yarıçaplarını bulun. Hangi elipste en büyük değer, en küçük değerin $4$ katıdır?
:::

::: exercise exr:gpc-limacon-index {level=1}
$b = 2$ için $(b + \cos t)(\cos t, \sin t)$, $0 \le t \le 2\pi$ limaçonunun dönme indeksini @ex:gpc-index-examples örneğindeki yöntemle bulun. Eğriyi $b = \frac12$ ve $b = 2$ için çizin ve teğetin yatay olduğu noktaları işaretleyin.
:::

::: exercise exr:gpc-rounded-triangle {level=1}
$P$, çevre uzunluğu $p$ ve alanı $a$ olan bir dışbükey çokgen olsun. $C_\rho$, $P$'ye uzaklığı en çok $\rho > 0$ olan noktalar kümesinin sınırı olsun. $C_\rho$, $P$'nin kenarlarına paralel doğru parçalarından ve köşeler etrafındaki $\rho$ yarıçaplı çember yaylarından oluşur.

1. Yayların açılarını toplayarak $C_\rho$'nun toplam eğriliği $2\pi$ olan, $C^1$ sınıfından bir dışbükey eğri olduğunu gösterin.
2. $C_\rho$'nun uzunluğunun $p + 2\pi\rho$ olduğunu ve $a + p\rho + \pi\rho^2$ alanını sınırladığını gösterin.
3. $P$ birim kare olduğunda $C_\rho$ için izoperimetrik eşitsizliği kontrol edin.
:::

::: exercise exr:gpc-reflection-sign {level=2}
$M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ düzlemin bir rijit hareketi olsun ve $Q$, $2 \times 2$ boyutunda bir ortogonal matris olsun.

1. $QJ = (\det Q)\,JQ$ olduğunu gösterin.
2. $M \circ \boldsymbol{\beta}$ eğrisinin işaretli eğriliğinin $(\det Q)\,\kappa_s$ olduğunu gösterin.
3. Bir kapalı eğri ile ayna görüntüsünün dönme indekslerinin zıt işaretli olduğunu gösterin.
:::

::: exercise exr:gpc-rectangle-ratio {level=2}
1. Kenarları $a$ ve $b$ olan bir dikdörtgenin izoperimetrik oranının $\pi ab/(a + b)^2$ olduğunu ve bu oranın kare için en büyük olduğunu gösterin.
2. Uzunluğu $L$ olan ve $A$ alanını sınırlayan bir kapalı eğrinin, yarıçapı $\sqrt{A/\pi}$'den küçük hiçbir diskin içinde yer almadığını ve yarıçapı $L/2$ olan bir diskin içinde yer aldığını gösterin.
:::

::: exercise exr:gpc-closed-condition {level=2}
$\kappa$, periyodu $L$ olan sürekli bir fonksiyon olsun ve $\boldsymbol{\beta}$, $s_0 = 0$ alınarak @eq:gpc-rebuild ile verilen eğri olsun.

1. $\boldsymbol{\beta}$ periyodu $L$ olan bir kapalı eğri ise $\int_0^L \kappa\,ds$ değerinin $2\pi$'nin bir katı olduğunu gösterin.
2. $\kappa = 0$ alarak madde 1'deki koşulun $\boldsymbol{\beta}$'yı kapalı yapmadığını gösterin.
3. $\boldsymbol{\beta}$'nın, ancak ve ancak bir $n$ tam sayısı için $\int_0^L \kappa\,ds = 2\pi n$ ve $\int_0^L \mathbf{e}(\theta(s))\,ds = \mathbf{0}$ ise periyodu $L$ olan bir kapalı eğri olduğunu gösterin.
4. $\lvert c \rvert < 1$ olmak üzere $\kappa(s) = 1 + c\cos s$ ve $L = 2\pi$ olsun. $\boldsymbol{\beta}$'nın yalnızca $c = 0$ için kapalı olduğunu gösterin. @lem:gpc-moment ve @thm:gpc-four-vertex sonuçlarını kullanın.
:::

::: exercise exr:gpc-parallel-curve {level=2}
$\boldsymbol{\beta}$, uzunluğu $L$ ve işaretli eğriliği $\kappa_s$ olan bir oval olsun ve $r > 0$ olsun. $r$ uzaklığındaki [paralel eğri]{.idx}, ovalin dışında kalan $\boldsymbol{\beta}_r = \boldsymbol{\beta} - r\,J\mathbf{T}$ eğrisidir.

1. $\boldsymbol{\beta}_r$ eğrisinin regüler olduğunu, hızının $1 + r\kappa_s$ ve işaretli eğriliğinin $\kappa_s/(1 + r\kappa_s)$ olduğunu gösterin.
2. $\boldsymbol{\beta}_r$ eğrisinin uzunluğunun $L + 2\pi r$ olduğunu gösterin.
3. İçteki paralel eğri $\boldsymbol{\beta} + r\,J\mathbf{T}$ hangi $r$ değerleri için regülerdir?
:::

::: exercise exr:gpc-curvature-bound {level=2}
1. Uzayda bir kapalı eğrinin her yerde $\kappa \le 1/R$ olsun. Uzunluğunun en az $2\pi R$ olduğunu gösterin.
2. $C^2$ sınıfından bir kapalı düzlem eğrisinin dönme indeksi $n \ne 0$ olsun ve $\lvert \kappa_s \rvert \le 1/R$ olsun. Uzunluğunun en az $2\pi R\lvert n \rvert$ olduğunu gösterin.
3. Her iki sınıra da ulaşıldığını gösterin.
:::

::: exercise exr:gpc-epicycle-proof {level=3}
$k \ne 1$ ve $k \ne 0$ bir tam sayı olsun, $a\lvert k \rvert \ne 1$ olacak şekilde $a > 0$ olsun ve karmaşık gösterimde $0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = e^{it} + a\,e^{ikt}$ olsun.

1. $\boldsymbol{\gamma}$ eğrisinin regüler olduğunu gösterin.
2. Dönme indeksinin, $a\lvert k \rvert < 1$ ise $1$, $a\lvert k \rvert > 1$ ise $k$ olduğunu gösterin.
3. @fig:gpc-rotation içindeki dördüncü eğri olan $e^{-it} + 0.4\,e^{2it}$ eğrisinin indeksi kaçtır?
:::

::: exercise exr:gpc-hemisphere-sharp {level=3}
1. $S^2$ üzerinde, uzunluğu $2\pi$ olan ve hiçbir açık yarım kürenin içinde yer almayan, $C^1$ sınıfından bir kapalı eğri bulun.
2. $S^2$ üzerindeki bir kapalı eğrinin, ancak ve ancak her büyük çemberle kesişiyorsa hiçbir açık yarım kürenin içinde yer almadığını gösterin. Buradan, $S^2$ üzerinde her büyük çemberle kesişen bir kapalı eğrinin uzunluğunun en az $2\pi$ olduğu sonucunu çıkarın.
3. $(\cos t, \sin t, c\sin 2t)$ kapalı uzay eğrisinin toplam eğriliğini $c = 0.1$ ve $c = 1$ için sayısal olarak bulun ve $2\pi$ ile karşılaştırın.
:::

::: exercise exr:gpc-wirtinger {level=3}
$f(s) = \sum_{k=-N}^{N} c_k e^{iks}$ ve $g(s) = \sum_{k=-N}^{N} d_k e^{iks}$, karmaşık katsayılı trigonometrik polinomlar olsun.

1. Parseval formülünü gösterin: $\frac{1}{2\pi}\int_0^{2\pi} \overline{f}\,g\,ds = \sum \overline{c_k}\,d_k$.
2. Wirtinger eşitsizliğini ispatlayın: $c_0 = 0$ ise $\int_0^{2\pi} \lvert f' \rvert^2\,ds \ge \int_0^{2\pi} \lvert f \rvert^2\,ds$ olur ve eşitlik ancak ve ancak $f = c_1 e^{is} + c_{-1}e^{-is}$ ise sağlanır.
3. Hurwitz, madde 1'deki formülün, toplamlar yerine Fourier katsayılarının serileri alındığında, periyodu $2\pi$ olan bütün sınırlı integrallenebilir fonksiyonlar için geçerli olduğunu ispatladı [@hurwitz1902, Nr. 1]. Bunu kabul edin. $z(s) = x(s) + iy(s)$, birim hızlı, uzunluğu $2\pi$ olan, $C^1$ sınıfından, pozitif yönlendirilmiş bir basit kapalı eğri olsun ve Fourier katsayıları $c_k$ olsun. $z'$ türevinin katsayılarının $ikc_k$ olduğunu, $\sum k^2\lvert c_k \rvert^2 = 1$ olduğunu ve alanın $A = \frac12\int_0^{2\pi} \operatorname{Im}(\overline{z}\,z')\,ds = \pi\sum k\lvert c_k \rvert^2$ olduğunu gösterin.
4. $A \le \pi$ olduğu sonucunu çıkarın. Bu, $L = 2\pi$ için @eq:gpc-isoperimetric eşitsizliğidir ve eşitlik yalnızca çemberde sağlanır. Bu, Hurwitz'in ispatıdır.
:::

::: exercise exr:gpc-limacon-vertices {level=3}
1. $r > 0$ ve $C^2$ sınıfından olmak üzere $\boldsymbol{\gamma}(t) = r(t)(\cos t, \sin t)$ olsun. İşaretli eğriliğinin $(r^2 + 2r'^2 - rr'')/(r^2 + r'^2)^{3/2}$ olduğunu gösterin.
2. @eq:gpc-limacon-curvature denklemini ve @sec:gpc-four-vertex kısmındaki $d\kappa_s/dt$ formülünü türetin.
3. $b > 2$ için limaçonun tam olarak dört tepe noktası olan bir oval olduğunu gösterin ve bu noktaları bulun. $1 < b < 2$ için ne olur?
:::

::: exercise exr:gpc-rotation-compute {level=2 compute=true}
@alg:gpc-rotation-index algoritmasının programını $a = 0.2$, $0.3$ ve $0.5$ için $e^{it} + a\,e^{3it}$ eğrilerinde, $2000$ noktayla örnekleyerek kullanın. İndeksleri @exr:gpc-epicycle-proof ile karşılaştırarak kontrol edin. Sonra programın $100$ noktayla ilk kez başarısız olduğu $a$ değerini iki basamağa kadar bulun ve nedenini açıklayın.
:::

::: exercise exr:gpc-lean {level=2 lean=true}
$\kappa_s = 1$ olan çember, $2\pi$ yay uzunluğundan sonra kapanır ve toplam eğriliği $2\pi$'dir. Mathlib'de `∫ s in a..b, f s` ifadesi `f` fonksiyonunun $[a, b]$ üzerindeki integralidir ve `Real.pi` sayısı $\pi$'dir. Bu ifadenin arkasındaki üç integralin ispatını tamamlayın.

```lean
open Real in
example : (∫ s in (0:ℝ)..2 * π, cos s) = 0 ∧ (∫ s in (0:ℝ)..2 * π, sin s) = 0 ∧
    (∫ s in (0:ℝ)..2 * π, (1:ℝ)) = 2 * π := by
  sorry
```

İlk iki integral @eq:gpc-rebuild ile nasıl ilişkilidir?
:::

::: lean exr:gpc-lean
:::

::: exercise exr:gpc-hopf-paper {level=4 source=hopf1935}
Hopf'un Umlaufsatz üzerine makalesinin Nr. 1 ve Nr. 2 bölümlerini okuyun [@hopf1935]. Hopf, bir noktaya göre yıldız biçimli bir küme üzerindeki dönüşüm için yükseltmeyi ispatlar. Onun ispatını @thm:gpc-lifting ispatıyla karşılaştırın ve onun üçgeninin ve en alçak noktadan başlamasının @thm:gpc-hopf ispatıyla nasıl örtüştüğünü açıklayın. Hopf teoremi kime atfeder ve ispatlı ilk açık ifadesi için kimi anar?
:::

::: exercise exr:gpc-whitney-paper {level=4 source=whitney1937}
Whitney'nin makalesini okuyun [@whitney1937]. Kendi kendini yalnızca basit kesişimlerle kesen eğriler hakkındaki Teorem 1'ini ve Teorem 2'sini ifade edin ve Teorem 2'nin @thm:gpc-hopf teoremini nasıl verdiğini açıklayın. Teorem 2'yi sekiz şeklinde ve @ex:gpc-index-examples örneğindeki limaçonda kontrol edin.
:::

::: exercise exr:gpc-hurwitz-paper {level=4 source=hurwitz1902}
Hurwitz'in makalesinin Nr. 2 ve Nr. 6 bölümlerini okuyun [@hurwitz1902]. $L^2$ ve $F$ alanı için formüllerini, @exr:gpc-wirtinger içindeki gösterimle Fourier katsayıları cinsinden yazın. Nr. 2'deki ispatı hangi eğriler için işler ve Nr. 6 ne ekler?
:::

::: exercise exr:gpc-four-vertex-survey {level=4 source=deturck2006}
DeTurck, Gluck, Pomerleano ve Vick'in derlemesinin [@deturck2006] 1-3. kısımlarını okuyun. Dört tepe noktası teoremi için Osserman'ın verdiği ispatı açıklayın: eğri, kendisini içine alan en küçük çemberle neden en az iki noktada ya da bir yay boyunca kesişir ve her parça neden iki tepe noktası verir? Bir çember kullanmasını, @thm:gpc-four-vertex ispatındaki bir doğrunun kullanımıyla karşılaştırın.
:::
