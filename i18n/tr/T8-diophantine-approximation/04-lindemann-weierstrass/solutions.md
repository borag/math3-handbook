---
title: Çözümler
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/solutions.md
source_hash: "32f01920"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dlwt-opening
1. Birin küp kökleri üzerinden alınan $\prod(x - \zeta y)$ çarpımı $x^3 - y^3$'tür. $x = 1$ ve $y = e$ ile $1 - e^3$ elde ederiz.
2. Hayır. $\sqrt8 = 2\sqrt2$ olduğundan üsler $\mathbb{Q}$ üzerinde doğrusal bağımlıdır ve $e^{\sqrt8} = (e^{\sqrt2})^2$ olur.
3. Germenin tabanı $\gamma_1 = 1$'dir ve koordinatlar $\frac12$ ile $-\frac13$'tür. $d = 6$ ile $\delta_1 = \frac16$, $k_{11} = 3$ ve $k_{21} = -2$ elde ederiz. En küçük $M$ $2$'dir.
:::

::: answer chk:dlwt-ring
1. Karışık terimler sadeleşir ve çarpım $[2\sqrt2] - [0]$ olur. Değerler $(e^{\sqrt2} - 1)(e^{\sqrt2} + 1)$ ve $e^{2\sqrt2} - 1$'dir. Bunlar eşittir.
2. $1 - 5i \prec 1 + 5i \prec 2 - i \prec 2$. Gerçek kısmı daha küçük olanlar $1 \pm 5i$ sayılarıdır.
3. $A$ ve $A'$'nün en büyük üsleri $\lambda, \lambda'$, en küçük üsleri $\mu, \mu'$ olsun. @lem:dlwt-no-zero-divisors için verilen ispat en küçük üsler için de geçerlidir. Demek ki $\lambda + \lambda'$ ve $\mu + \mu'$, $[0]$'ın üsleridir ve her ikisi de $0$'dır. $\mu \preceq \lambda$ ve $\mu' \preceq \lambda'$ olduğundan @lem:dlwt-order $\mu = \lambda$ verir. Demek ki $A$'nın tek bir terimi vardır.
:::

::: answer chk:dlwt-reduction
1. Katsayılar tam sayıdır, dolayısıyla $B = A$ olur. O hâlde $C = (2 - [\sqrt5])(2 - [-\sqrt5]) = 5 - 2[\sqrt5] - 2[-\sqrt5]$. Demek ki $n = 3$'tür ve katsayılar $5$, $-2$, $-2$'dir.
2. Birincisi tamdır: $\frac12$ kendisinin eşleniğidir ve $i$, $-i$ aynı katsayıya sahiptir. İkincisinde $\sqrt[3]{2}$'nin öbür iki eşleniği eksiktir. Üçüncüsünün tam sayı olmayan bir katsayısı vardır.
3. Bir çarpanın değeri sıfır olduğu için çarpımın değerinin sıfır olduğu yerde kullanılır.
:::

::: answer chk:dlwt-integrals
1. Derece $np - 1 = 14$'tür. $\alpha_i$'deki sıfırın mertebesi $4$, öbür iki sıfırın mertebesi $5$'tir.
2. $\alpha_k$'deki açılımın bütün katsayılarını cebirsel tam sayı yapar. $np - 1$ tane doğrusal çarpan vardır ve her birine bir $l$ düşer.
3. $J_1 = 4(e^{\sqrt2} + e^{-\sqrt2}) - (20 + 4\sqrt2) = 17.4254\ldots - 25.6568\ldots = -8.2313\ldots$ Bu, $-25.6568\ldots$ değildir, çünkü $C$'nin değeri sıfır değildir.
:::

::: answer chk:dlwt-proof
1. $\alpha_1 = 0$, $\alpha_2 = 2$ ve $l = 1$ ile $D_1 = -2$, $D_2 = 2$, $D = -4$ ve $b = -2$ olur. İspat yalnızca $2$ asalından kaçınır.
2. $\alpha_1 = 0$ üssünü $\mathbb{Q}(\sqrt2)$'nin her iki otomorfizması da sabit bırakır, dolayısıyla $J_1$'i de sabit bırakırlar. Öbür otomorfizma $\alpha_2$'yi $\alpha_3$'e ve $J_2$'yi $J_3 \neq J_2$'ye gönderir.
3. @eq:dlwt-permutation eşitliğinde. Orada $\beta_k$'nin yerine $\beta_{\tau(k)}$ konur ve böylece $J_i$ için olan toplam, $J_{\tau(i)}$ için olan toplama dönüşür.
:::

::: answer chk:dlwt-consequences
1. Birincisi ve sonuncusu. Sonuncusunun biçimsel toplamı $\frac{1}{4i}([2i] - [-2i])$'dir. İkinci sayı $1$, üçüncüsü $3$'tür.
2. Hayır. $\pi^2$ sayısı aşkındır, dolayısıyla $\pm i\pi^2$ üsleri cebirsel değildir.
3. $1 = 2\sin\frac s2$ kirişi $s = \frac\pi3$ ya da $s = \frac{5\pi}{3}$ verir. Yarıçap ve kiriş cebirseldir, dolayısıyla @prop:dlwt-arcs gereğince $s$ aşkındır. Bu yine Lindemann teoremidir.
:::

::: answer chk:dlwt-e-functions
1. Burada $a_{2k} = (-1)^k$ ve $a_{2k+1} = 0$'dır. Bütün $a_n$'ler mutlak değeri en çok $1$ olan tam sayılardır ve $\cos'' + \cos = 0$ olur.
2. $k = 2$ için $a_4 = \frac{1}{16}\binom42 = \frac38$ elde ederiz. Kontrol: $\frac38 \cdot \frac{1}{4!} = \frac{1}{64} = \frac{1}{(2!)^2 2^4}$.
3. Her $f_i$'nin $0$'daki değeri $a_0$ cebirsel sayısıdır. Demek ki $0$'daki değerler hiçbir zaman cebirsel bağımsız değildir.
:::

::: answer chk:dlwt-schanuel
1. $1$, $\sqrt2$, $e$, $e^{\sqrt2}$ sayılarından ikisi cebirsel bağımsızdır. İlk ikisi cebirseldir, dolayısıyla bu iki sayı $e$ ve $e^{\sqrt2}$'dir. Bu, @thm:dlwt-independence gereğince bilinmektedir.
2. $i\pi$, $2i\pi$, $-1$, $1$ sayılarının hepsi $\mathbb{Q}(\pi)$ üzerinde cebirseldir. Demek ki bunların hiçbir ikisi cebirsel bağımsız değildir ve bu koşul olmadan sanı yanlıştır.
3. $\log\pi$ sayısı gerçektir ve $0$ değildir, dolayısıyla $i\pi$ ve $\log\pi$ doğrusal bağımsızdır. $i\pi$, $\log\pi$, $-1$, $\pi$ sayılarından ikisi cebirsel bağımsızdır. Demek ki $\pi$ ve $\log\pi$ cebirsel bağımsızdır ve özel olarak $\log\pi$ aşkındır.
:::

## Alıştırmalar

::: solution exr:dlwt-cube-root
Eşlenikler $x^3 - 2$'nin kökleridir. $\prod(x - \gamma) = x^3 - 2$ eşitliğinden $\prod(1 + \gamma e) = 1 + e\sum\gamma + e^2(\gamma_1\gamma_2 + \gamma_1\gamma_3 + \gamma_2\gamma_3) + e^3\gamma_1\gamma_2\gamma_3$ elde ederiz; burada $\gamma_1, \gamma_2, \gamma_3$ üç köktür. Köklerin toplamı ve ikişer kökün çarpımlarının toplamı $0$'dır, üçünün çarpımı ise $2$'dir. Demek ki sonuç $1 + 2e^3$'tür.
:::

::: solution exr:dlwt-log-two
$w = \log2$ olsun; o hâlde $w \neq 0$ ve $e^w - 2e^0 = 0$ olur. $w$ cebirsel ise $w$ ve $0$ üsleri farklı cebirsel sayılardır ve $1$ ile $-2$ katsayıları sıfır değildir. Bu, @thm:dlwt-linear ile çelişir.
:::

::: solution exr:dlwt-arctan
$\alpha = \arctan2$ olsun. O hâlde $\alpha \neq 0$ ve $\tan\alpha = 2$ olur. $\alpha$ cebirsel ise @cor:dlwt-functions gereğince $\tan\alpha$ aşkındır, ama $2$ aşkın değildir.
:::

::: solution exr:dlwt-formal-product
Altı terim $[0] - [1] + [2]$ ve $[1] - [2] + [3]$'tür. Üsleri $1$ ve $2$ olan terimler sadeleşir ve çarpım $[0] + [3]$ olur. Bu, $(1 + y)(1 - y + y^2) = 1 + y^3$ özdeşliğinin $y = [1]$ için hâlidir.
:::

::: solution exr:dlwt-pi-twice
$\pi$ cebirsel ise $i\pi$ ve $-i\pi$ de cebirseldir. Birincisi, $e^{i\pi} + e^0 = 0$, farklı $i\pi$ ve $0$ üsleriyle bir bağıntıdır. İkincisi, $\sin\pi = 0$ eşitliği $e^{i\pi} - e^{-i\pi} = 0$ verir; bu, farklı $i\pi$ ve $-i\pi$ üsleriyle bir bağıntıdır. Her biri teoremle çelişir.
:::

::: solution exr:dlwt-pairs
Rasyonel $a$, $b$ ile $a + b\sqrt2 = 0$ ise $a = b = 0$ olur, çünkü $\sqrt2$ irrasyoneldir. Demek ki $1$ ve $\sqrt2$, $\mathbb{Q}$ üzerinde doğrusal bağımsızdır ve @thm:dlwt-independence uygulanır. Üç sayı cebirsel bağımsız değildir. Sonuncusunun karesi $e \cdot e^{\sqrt2}$'dir, dolayısıyla bu sayılar $x_3^2 - x_1x_2 = 0$ eşitliğini sağlar.
:::

::: solution exr:dlwt-arc-end
Öbür uç $(\cos s, \sin s)$'dir; yay negatif yönde ilerliyorsa $(\cos s, -\sin s)$'dir. $s \neq 0$ cebirsel olduğundan @cor:dlwt-functions gereğince $\cos s$ ve $\sin s$ aşkındır. Burada $s > 2\pi$ olan bir yaya izin vardır, çünkü akıl yürütme $s$ için bir üst sınır kullanmaz.
:::

::: solution exr:dlwt-hyperbolic
$\sinh\alpha$ ve $\cosh\alpha$ sayıları $\frac12([\alpha] - [-\alpha])$ ve $\frac12([\alpha] + [-\alpha])$ biçimsel toplamlarının değerleridir. $\alpha \neq -\alpha$ olduğundan bu biçimsel toplamların sıfırdan farklı üsleri vardır ve @prop:dlwt-decide gereğince değerler aşkındır. Özel olarak $\cosh\alpha \neq 0$'dır, dolayısıyla $\tanh\alpha$ tanımlıdır. $\beta = \tanh\alpha$ cebirsel ise $(1 - \beta)e^\alpha - (1 + \beta)e^{-\alpha} = 0$ olur. Katsayıların farkı $(1 - \beta) - (-(1 + \beta)) = 2$'dir, dolayısıyla katsayıların en az biri sıfırdan farklıdır. Bu, @thm:dlwt-linear ile çelişir.
:::

::: solution exr:dlwt-tan-fixed
$x \neq 0$ bir çözüm olsun. $x$ cebirsel ise @cor:dlwt-functions gereğince $\tan x$ aşkındır. Ama $\tan x = x$ cebirseldir, bu bir çelişkidir.
:::

::: solution exr:dlwt-order-products
Gerçek $r > 0$ için $\operatorname{Re}(rz) = r\operatorname{Re}z$ ve $\operatorname{Im}(rz) = r\operatorname{Im}z$ sayıları bütün karşılaştırmaları korur. İkinci iddia için $z \prec w$'nin her iki yanına $-z - w$ ekleyin ve @lem:dlwt-order içindeki madde 2'yi kullanın.

Bu özelliğe sahip olanlar tam olarak gerçek $u > 0$ sayılarıdır. $u$'nun bu özelliğe sahip olduğunu varsayalım. $0 \prec i$'den $0 \prec ui$ elde ederiz; her $n$ tam sayısı için $-ni \prec 1$'den de $-nui \prec u$ elde ederiz. $u = a + bi$ yazalım. O hâlde $ui = -b + ai$ olur. Birinci koşul $b < 0$ olduğunu ya da $b = 0$ ve $a > 0$ olduğunu söyler. İkincisi her $n$ tam sayısı için $nb \leq a$ olduğunu söyler, dolayısıyla $b = 0$'dır. Demek ki $u = a > 0$ olur.
:::

::: solution exr:dlwt-pair-three
Burada $f_1(x) = (x - \sqrt2)^2(x + \sqrt2)^3$'tür. $a = 2\sqrt2$ ile şunu elde ederiz:
$$ f_1(\sqrt2 + y) = y^2(a + y)^3 = a^3y^2 + 3a^2y^3 + 3ay^4 + y^5, \qquad f_1(-\sqrt2 + y) = y^3(y - a)^2 = a^2y^3 - 2ay^4 + y^5 . $$
$a^2 = 8$ ve $a^3 = 16\sqrt2$ olduğundan bu şunu verir:
$$ F_1(\sqrt2) = 2 \cdot 16\sqrt2 + 6 \cdot 24 + 24 \cdot 6\sqrt2 + 120 = 264 + 176\sqrt2, \qquad F_1(-\sqrt2) = 48 - 96\sqrt2 + 120 = 168 - 96\sqrt2 . $$
Demek ki $J_1 = -(432 + 80\sqrt2)$ ve $J_2 = -(432 - 80\sqrt2)$ olur. Çarpım $N = 432^2 - 2 \cdot 80^2 = 173\,824$'tür ve $N/(2!)^2 = 43\,456 = 3 \cdot 14\,485 + 1$ olur. Öte yandan $D_1 = 2\sqrt2$ ve $D_2 = -2\sqrt2$'dir, dolayısıyla $D = -8$, $b = 1$ ve $(-1)^2 \cdot (-8)^3 = -512 = 3 \cdot (-171) + 1$ olur. Her ikisi de $3$ modülüne göre $1$'dir.
:::

::: solution exr:dlwt-omega
$x \leq 0$ için sol yan en çok $0$'dır. $x > 0$ üzerinde $xe^x$ fonksiyonu artandır; $0$'daki limiti $0$, $1$'deki değeri $e > 1$'dir. Demek ki tek bir çözüm vardır: $x = 0.5671\ldots$ Bu çözüm cebirsel ise $xe^x - e^0 = 0$, farklı $x$ ve $0$ üsleriyle ve sıfırdan farklı cebirsel katsayılarla bir bağıntıdır. Bu, @thm:dlwt-linear ile çelişir.
:::

::: solution exr:dlwt-e-coefficients
$\sin\beta z$ için $a_{2k+1} = (-1)^k\beta^{2k+1}$ ve $a_{2k} = 0$'dır. $l\beta$ bir cebirsel tam sayı ise ve $h \geq 1$ en az $\operatorname{house}(\beta)$ ise, katsayıların house değerleri en çok $h^n$'dir ve $l^n$, $n$ indisine kadar bir ortak paydadır. Her iki koşul da sağlanır.

$\sum z^n$ için $a_n = n!$'dir. $n! \geq (n/e)^n$ olduğundan bu, büyük $n$ için $n^{n/2}$'den büyüktür ve koşul 2 sağlanmaz.

$\sum z^n/(n!)^2$ için $a_n = 1/n!$'dir. Koşul 2 sağlanır. Ama $da_n = d/n!$ bir tam sayı ise $d \geq n!$ olur ve bu, büyük $n$ için $n^{n/2}$'den büyüktür. Demek ki koşul 3 sağlanmaz.
:::

::: solution exr:dlwt-log-independent
Rasyonel $a$, $b$ ile $a\log2 + b\log3 = 0$ ise bir ortak paydayla çarpın. O zaman tam sayılarla $2^a3^b = 1$ olur, dolayısıyla çarpanlara ayrılışın biricikliği gereğince $a = b = 0$'dır. Demek ki $z_1 = \log2$ ve $z_2 = \log3$, $\mathbb{Q}$ üzerinde doğrusal bağımsızdır. Sanıya göre $\log2$, $\log3$, $2$, $3$ sayılarından ikisi cebirsel bağımsızdır ve bunlar $\log2$ ile $\log3$ olmak zorundadır.
:::

::: solution exr:dlwt-polynomial-value
$P(\alpha, y) = \sum_jp_jy^j$ yazalım; burada $p_j$'ler cebirseldir ve en az biri sıfırdan farklıdır. O hâlde $P(\alpha, e^\alpha)$, $A = \sum_jp_j[j\alpha]$ biçimsel toplamının değeridir. $j\alpha$ üsleri birbirinden farklıdır, çünkü $\alpha \neq 0$'dır. Demek ki $A \neq 0$'dır ve @thm:dlwt-linear gereğince değer sıfır değildir.

@prop:dlwt-decide gereğince değer, ancak ve ancak yalnızca $0$ üssü ortaya çıkıyorsa, yani bütün $j \geq 1$ için $p_j = 0$ ise cebirseldir. Demek ki değer, ancak ve ancak $P(\alpha, y)$ polinomu sabit ise cebirseldir.
:::

::: solution exr:dlwt-tower
$z_1 = 1$ ve $z_2 = e$ alın. Bunlar $\mathbb{Q}$ üzerinde doğrusal bağımsızdır, çünkü $e$ irrasyoneldir. $1$, $e$, $e$, $e^e$ sayılarından ikisi cebirsel bağımsızdır ve hepsi $\mathbb{Q}(e, e^e)$ içindedir. Demek ki $e$ ve $e^e$ cebirsel bağımsızdır.

Şimdi $z_1 = 1$, $z_2 = e$, $z_3 = e^e$ alın. Bunlar arasındaki rasyonel katsayılı bir doğrusal bağıntı, $e$ ile $e^e$ arasında bir polinom bağıntısıdır. Birinci kısma göre bu bağıntı sıfırdır, dolayısıyla bu sayılar doğrusal bağımsızdır. $1$, $e$, $e^e$, $e$, $e^e$, $e^{e^e}$ sayılarından üçü cebirsel bağımsızdır ve hepsi $e$, $e^e$ ve $e^{e^e}$ tarafından üretilen cismin içindedir. Demek ki bu üç sayı cebirsel bağımsızdır.
:::

::: solution exr:dlwt-linear-form
$\eta = a_0 + a_1e + a_2e^2$ olsun. $a_0 \neq 0$ olduğunu varsayabiliriz. $a_0 = 0$ ise $\lvert\eta\rvert \geq \lvert\eta\rvert/e = \lvert a_1 + a_2e\rvert$ olur; ayrıca $a_1 = 0$ ise $\lvert\eta\rvert \geq e^2$ olur. Demek ki ilk katsayısı $0$ olmayan formlar için bir sınır, bütün formlar için bir sınır verir.

*Kesirler.* $p > 2$, $p \nmid a_0$ olan bir asal olsun ve $Q$, $P_1$, $P_2$, @prop:dliu-hermite-fractions içindeki tam sayıların $m = 2$ ve $s = p$ için olanları olsun. O hâlde şu geçerlidir:
$$ Q\eta = (a_0Q + a_1P_1 + a_2P_2) + a_1(Qe - P_1) + a_2(Qe^2 - P_2) . $$
Birinci parantezdeki sayı bir tam sayıdır. $p$ modülüne göre bu sayı $a_0Q \equiv a_02^p \not\equiv 0$'dır. Demek ki mutlak değeri en az $1$'dir. Önermenin madde 3'ü gereğince geri kalan en çok şudur:
$$ H(e + 2e^2)\frac{2^{3p-1}}{(p-1)!} \leq \frac{9H \cdot 8^p}{(p-1)!} , $$
çünkü $e + 2e^2 < 18$'dir. $18H \cdot 8^p \leq (p-1)!$ olduğunu varsayalım. O zaman geri kalan en çok $\frac12$'dir ve $\lvert\eta\rvert \geq 1/(2\lvert Q\rvert)$ olur.

*$Q$'nun büyüklüğü.* $x^{p-1}(x-1)^p(x-2)^p$ polinomunun derecesi $3p - 1$'dir ve katsayılarının mutlak değerlerinin toplamı en çok $2^p3^p$'dir. Demek ki $\lvert Q\rvert \leq \lvert F(0)\rvert \leq (3p)!\,6^p \leq (3p)^{3p}6^p$ olur.

*$p$'nin seçimi.* $X = \max(\log H, 200)$ olsun. $(p-1)! \geq \frac1p(p/e)^p$ eşitsizliğinden, $18H \cdot 8^p \leq (p-1)!$ eşitsizliğinin şundan çıktığını görürüz:
$$ p(\log p - 1 - \log8) \geq \log H + \log(18p) . $$
$p \geq X$ için $\log p > 5.29$ ve $1 + \log8 < 3.08$'dir. Demek ki sol yan en az $2.2p$'dir. Ayrıca $\log(18p) \leq p$ ve $\log H \leq p$'dir, dolayısıyla eşitsizlik sağlanır. $a_0$'ı bölmeyen bir $p > X$ asalına ihtiyacımız var. $a_0$'ı bölen farklı asalların çarpımı en çok $H$'dir, dolayısıyla logaritmalarının toplamı en çok $\log H \leq X$'tir. @thm:cheb-bounds gereğince $n$'ye kadar en az $c_1n/\log n$ asal vardır; burada $c_1 > 0$'dır. $n$ büyükse bunların en az yarısı $\sqrt n$'den büyüktür ve o zaman logaritmalarının toplamı en az $\frac14c_1n$'dir. @prop:cheb-primorial gereğince $X$'e kadar olan asalların logaritmalarının toplamı en çok $X\log4$'tür. Demek ki öyle bir $c_2$ mutlak sabiti vardır ki $(X, c_2X]$ içindeki asalların logaritmalarının toplamı $X$'ten büyüktür. Bunların en az biri $a_0$'ı bölmez. Böyle bir $p$ asalı alın.

*Sınır.* $p \leq c_2X$'tir, dolayısıyla $\log(2\lvert Q\rvert) \leq 3p\log(3p) + p\log6 + \log2 \leq c_3X\log X$ olur. $X\log X$'in $\log H \cdot \log\log H$'ye oranı $H \geq 3$ için sınırlıdır, çünkü $\log\log 3 > 0$'dır. Demek ki şu geçerlidir:
$$ \lvert\eta\rvert \geq \frac{1}{2\lvert Q\rvert} \geq e^{-c\log H\log\log H} = H^{-c\log\log H} . $$
Bütün sabitler hesaplanabilir. Popken, üssün $H \to \infty$ için sınırlı kaldığı daha iyi bir sınır ispatladı [@popken1929].
:::

::: solution exr:dlwt-lean
Birinci iddia, tek terimlilerin çarpımları üzerine bir lemmadır. İkincisi bir örnek gerektirir: Mathlib, $\mathbb{Q}$ üzerindeki bir vektör uzayının “iki üssün toplamlarından en az birine yalnızca bir kez ulaşılır” özelliğine sahip olduğunu bilir. @lem:dlwt-no-zero-divisors sıralamayı kullanarak bunu ispatlar.

```lean
import Mathlib.Algebra.Group.UniqueProds.VectorSpace
import Mathlib.Algebra.MonoidAlgebra.NoZeroDivisors
import Mathlib.Analysis.Complex.Basic

open AddMonoidAlgebra in
example (z w : ℂ) :
    (single z 1 * single w 1 : AddMonoidAlgebra ℂ ℂ) = single (z + w) 1 := by
  rw [single_mul_single, one_mul]

example (a b : AddMonoidAlgebra ℂ ℂ) (ha : a ≠ 0) (hb : b ≠ 0) :
    a * b ≠ 0 :=
  mul_ne_zero ha hb
```
:::
