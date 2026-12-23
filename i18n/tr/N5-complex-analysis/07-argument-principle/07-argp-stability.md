---
title: Kararlılık
source: content/N5-complex-analysis/07-argument-principle/07-argp-stability.md
source_hash: "87661906"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y''' + a y'' + b y' + c y = 0$ doğrusal diferansiyel denkleminin, $p(z) = z^3 + a z^2 + b z + c$ polinomunun her $\lambda$ kökü için bir $e^{\lambda t}$ çözümü vardır. Bu denklemin bütün çözümleri, ancak ve ancak bütün köklerin gerçek kısmı negatifse $t \to \infty$ iken $0$'a yakınsar. Mühendisler böyle bir polinoma kararlı der. Argüman ilkesi, kökleri hesaplamadan, kararlılığa $p$'nin sanal eksen üzerindeki değerlerinden karar verir.

## Sanal eksen boyunca argüman değişimi

::: proposition prop:argp-imaginary-axis (Sanal eksen boyunca argüman) {lean="none: needs a continuous argument along the axis and a sum over the zeros; the proof is long"}
$p$, sanal eksen üzerinde sıfırı olmayan, derecesi $n$ olan bir polinom olsun. Sol yarı düzlemde $L$, sağ yarı düzlemde $R$ sıfırı bulunsun (mertebeleriyle sayılarak). $y$, $-\infty$'dan $\infty$'a giderken $p(iy)$'nin sürekli bir argümanı $\pi (L - R)$ kadar artar.
:::

::: proof
$p(z) = c \prod_j (z - z_j)$ yazalım. Bir çarpımın argümanı, çarpanların argümanlarının toplamıdır. Bu yüzden $z_j = x_j + i y_j$ olmak üzere tek bir $iy - z_j$ çarpanını incelemek yeter. Bu çarpanın gerçek kısmı $-x_j$'dir ve işareti sabittir. $x_j < 0$ ise $iy - z_j$ noktası, $\operatorname{Re} = -x_j > 0$ düşey doğrusu boyunca yukarı doğru, $-i$ yönünden $i$ yönüne hareket eder ve argümanı $\pi$ kadar artar. $x_j > 0$ ise doğru $0$'ın solunda kalır ve argüman $\pi$ kadar azalır.
:::

Önerme, $\rho \to \infty$ limitinde $\{ |z| < \rho, \operatorname{Re} z < 0 \}$ yarım diski üzerindeki argüman ilkesidir. Büyük yarım çember üzerinde $p$'nin argümanı yaklaşık $n\pi$ kadar değişir. Bu yüzden derecesi $n$ olan bir polinom, $p(iy)$'nin argümanı olabilecek en büyük değer olan $n \pi$ kadar arttığında kararlıdır. O zaman sanal eksenin görüntüsü, $0$ çevresinde saat yönünün tersine olabildiğince hızlı dönmelidir.

::: example ex:argp-two-cubics (Biri kararlı, biri kararsız iki üçüncü derece polinom)
$p(z) = z^3 + 2z^2 + 2z + 1 = (z + 1)(z^2 + z + 1)$ polinomunun sıfırları $-1$ ve $(-1 \pm i\sqrt 3)/2$'dir ve hepsi sol yarı düzlemdedir. Eksen üzerinde $p(iy) = (1 - 2y^2) + i (2y - y^3)$ olur. $q(z) = z^3 + z^2 + z + 2$ polinomunun bir sıfırı $-1.35$ yakınındadır, iki sıfırının gerçek kısmı ise $0.18$'dir. Eksen üzerinde $q(iy) = (2 - y^2) + i (y - y^3)$ olur. @fig:argp-nyquist iki görüntü eğrisini gösteriyor. $p(iy)$'nin argümanı $3\pi$ kadar, $q(iy)$'nin argümanı ise $\pi (1 - 2) = -\pi$ kadar artar.
:::

::: figure fig:argp-nyquist {fig=n5-argp-nyquist width=1}
(a) Kararlı $p(z) = z^3 + 2z^2 + 2z + 1$ polinomu için $-1.6 \le y \le 1.6$ aralığında $p(iy)$ eğrisi. Eğri $0$'ın yanından saat yönünün tersine geçer. (b) Sağ yarı düzlemde iki sıfırı olan $q(z) = z^3 + z^2 + z + 2$ polinomu için $q(iy)$ eğrisi. Eğri $0$'ın yanından saat yönünde geçer.
:::

Kararlı üçüncü derece polinomda, $1 - 2y^2$ gerçek kısmının ve $2y - y^3$ sanal kısmının sıfırları eksen boyunca birbirini izler: $y = 0$, $y^2 = 1/2$, $y^2 = 2$. Eğri bir eksenle her kesiştiğinde, saat yönünün tersi sırayla bir sonraki çeyrek düzleme geçer. $q$ için ise gerçek kısmın $y^2 = 2$ sıfırı ile sanal kısmın $y^2 = 1$ sıfırı yanlış sırayla gelir. Gerçek katsayılı $z^3 + a z^2 + b z + c$ polinomunda gerçek kısım $c - a y^2$, $y^2 = c/a$ noktasında; sanal kısım $by - y^3$, $y = 0$ ve $y^2 = b$ noktalarında sıfır olur. Doğru sıra için $0 < c/a < b$ gerekir. Bu da klasik kuralı verir: üçüncü derece polinom, ancak ve ancak $a$, $b$ ve $c$ pozitif ve $ab > c$ ise kararlıdır.

## Routh ve Hurwitz ölçütü

$a_0 > 0$ olan gerçek katsayılı $p(z) = a_0 z^n + a_1 z^{n - 1} + \dots + a_n$ polinomu için Hurwitz matrisi, elemanları $h_{ij} = a_{2j - i}$ olan $n \times n$ boyutlu $H$ matrisidir. Burada $k < 0$ ve $k > n$ için $a_k = 0$ alınır. $n = 3$ için,
$$ H = \begin{pmatrix} a_1 & a_3 & 0 \\ a_0 & a_2 & 0 \\ 0 & a_1 & a_3 \end{pmatrix} . $$

::: theorem thm:argp-routh-hurwitz (Routh-Hurwitz ölçütü, ispatsız) {lean="none: the criterion of Routh and Hurwitz is not in Mathlib; the book gives no proof"}
$a_0 > 0$ olan gerçek katsayılı $p(z) = a_0 z^n + \dots + a_n$ polinomunun bütün sıfırları, ancak ve ancak Hurwitz matrisinin $\Delta_1, \dots, \Delta_n$ baş minörlerinin hepsi pozitif ise sol yarı düzlemdedir.
:::

Üçüncü derece polinom için $\Delta_1 = a_1$, $\Delta_2 = a_1 a_2 - a_0 a_3$ ve $\Delta_3 = a_3 \Delta_2$ olur. $a_0 = 1$ iken üç koşul $a_1 > 0$, $a_1 a_2 > a_3$ ve $a_3 > 0$ der. Bu, yukarıdaki kuraldır. @ex:argp-two-cubics içindeki $p$ için $\Delta = (2, 3, 3)$; $q$ için $\Delta_2 = 1 - 2 < 0$ bulunur. İspat, $p(iy)$'nin argüman değişimini, gerçek ve sanal kısımlarının sıfırları üzerinden bir Sturm dizisi ile sayar. Notlar tarihçeyi verir.

## Nyquist ölçütü

Bir geri besleme döngüsünde, kazancı $G(s)$ rasyonel fonksiyonu olan bir yükselteç, çıktısını girdisine geri besler. $1 + G$'nin kapalı sağ yarı düzlemde sıfırı yoksa döngü kararlıdır. Büyük yarım diskler üzerindeki argüman ilkesi bunu bir resme indirger.

::: theorem thm:argp-nyquist (Nyquist ölçütü, ispatsız) {lean="none: the criterion of Nyquist is not in Mathlib; the book gives no proof"}
$G$, $\operatorname{Re} s \ge 0$ bölgesinde kutbu olmayan ve $\infty$'da $-1$'den farklı sonlu bir limiti olan bir rasyonel fonksiyon olsun. O zaman $1 + G$'nin $\operatorname{Re} s \ge 0$ bölgesinde, ancak ve ancak $-\infty \le y \le \infty$ için $G(iy)$ kapalı eğrisi $-1$'den geçmiyor ve $-1$ çevresinde dolanmıyorsa, sıfırı yoktur.
:::

$G(iy)$ eğrisi, açık döngünün frekans tepkisidir. Bir mühendis bunu $G$ için bir formül bilmeden ölçebilir.

::: check chk:argp-stability
1. $z^3 + 3z^2 + 3z + 1$ kararlı mı? $z^3 + z^2 + 2z + 3$ kararlı mı?
2. Gerçek $b$ ve $c$ için $z^2 + bz + c$ polinomunun ancak ve ancak $b > 0$ ve $c > 0$ ise kararlı olduğunu göstermek için @prop:argp-imaginary-axis önermesini kullanın.
3. Hangi gerçek $k$ değerleri için $z^3 + 2z^2 + 3z + k$ kararlıdır?
:::
