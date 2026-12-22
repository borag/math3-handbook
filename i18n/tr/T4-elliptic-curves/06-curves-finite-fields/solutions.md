---
title: Çözümler
source: content/T4-elliptic-curves/06-curves-finite-fields/solutions.md
source_hash: "ec4a7ff6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ecff-counting
1. $x = 0, 1, 2, 3, 4$ için küplerin mod 5 değerleri $0, 1, 3, 2, 4$'tür, bu yüzden $x^3 + 2$ ifadesi $2, 3, 0, 4, 1$ değerlerini alır. Mod 5 kareler 1 ve 4'tür, bu yüzden semboller $-1, -1, 0, 1, 1$ olur ve toplamları 0'dır. Dolayısıyla $\#E(\mathbb{F}_5) = 6$. 2. İspat tam kareye tamamlarken 2'ye böler ve 2, $\mathbb{F}_2$ içinde 0'dır. Ayrıca $\mathbb{F}_2$'nin her elemanının tek bir karekökü vardır, bu yüzden $1 + \left(\frac{f(x)}{p}\right)$ sayımının bir anlamı yoktur. 3. $\#E(\mathbb{F}_5) = 8$, bu yüzden $a_5 = 6 - 8 = -2$ ve $|-2| \le 2\sqrt{5} \approx 4.47$.
:::

::: answer chk:ecff-frobenius
1. $m \ge 1$ için @prop:ecff-frobenius-hom içindeki (b) maddesi ve tümevarım $\varphi(mP) = \varphi((m - 1)P) + \varphi(P) = m\varphi(P)$ verir. Ayrıca $\varphi(O) = O$ ve $\varphi$ bir homomorfizma olduğundan $\varphi(-P) = -\varphi(P)$. Böylece her tam sayı $m$ için $\varphi[m] = [m]\varphi$. 2. Hayır. $(2, 1)$ noktası eğri üzerindedir, çünkü $8 + 2 + 1 = 11 \equiv 1$. Görüntüsü $(4, 1)$ eğri üzerinde değildir, çünkü $64 + 4 + 1 = 69 \equiv 4 \ne 1$. 3. $a = 7 + 1 - 8 = 0$.
:::

::: answer chk:ecff-hasse
1. $|8 - N| \le 2\sqrt{7} \approx 5.29$, bu yüzden $N \in \{3, 4, \dots, 13\}$. 2. $r = s = 1$ ile @lem:ecff-char-poly gereğince $\deg(1 + \varphi) = 1 + a + q$. Bu, $\#E(\mathbb{F}_q) + 2a$ değerine eşittir, bu yüzden nokta sayısına yalnızca $a = 0$ iken eşit olur. 3. Burada $a = 0$, bu yüzden $\varphi^2 + 7 = 0$.
:::

::: answer chk:ecff-structure
1. $\mathbb{F}_5$ üzerinde: hayır, çünkü $n_1 = 3$ olsaydı $5 - 1 = 4$'ü bölmesi gerekirdi. $\mathbb{F}_7$ üzerinde: evet, $y^2 = x^3 + 2$ bunu verir. 2. $2\sqrt{10007} \approx 200.07$, bu yüzden $W = 200$ ve $2W + 1 = 401$. $20^2 = 400 < 401 \le 441 = 21^2$ olduğundan $m = 21$. 3. $N = n_1n_2$ ve $n_1 \mid n_2$ ise $n_1^2$ sayısı $N$'yi böler. Karesiz bir $N$ için $n_1 = 1$ olmak zorundadır.
:::

::: answer chk:ecff-supersingular
1. $\mathbb{F}_{11}$ üzerinde: evet, çünkü $11 \equiv 2 \pmod 3$ ve @prop:ecff-x3-plus-1 gereğince eğrinin 12 noktası vardır. $\mathbb{F}_{13}$ üzerinde: hayır, tablo 12 nokta verir, bu yüzden $a_{13} = 2$ ve $13 \nmid 2$. 2. $\mathbb{F}_3$ üzerinde süpertekil bir eğri için $3 \mid a$ ve $|a| \le 2\sqrt{3} \approx 3.46$ olur, bu yüzden $a \in \{-3, 0, 3\}$ ve nokta sayısı 7, 4 ya da 1'dir. Üçü de görülür: $y^2 = x^3 + 2x + 1$, $y^2 = x^3 + x$ ve $y^2 = x^3 + 2x + 2$. 3. $17 = 1^2 + 4^2$, burada $B = 4$ çift sayıdır ve $A + B = 5 \equiv 1 \pmod 4$, bu yüzden $A = 1$ ve $a_{17} = 2$. Tablo 16 nokta verir ve $18 - 16 = 2$.
:::

::: answer chk:ecff-zeta
1. $a = 6 - 8 = -2$, bu yüzden $t_3 = a^3 - 3qa = -8 + 30 = 22$ ve $\#E(\mathbb{F}_{125}) = 126 - 22 = 104$. 2. $a = \alpha + \bar{\alpha} = 4$ ve $\alpha\bar{\alpha} = 5$, bu yüzden eğrinin $\mathbb{F}_5$ üzerinde $5 + 1 - 4 = 2$ noktası vardır. Sonra $t_2 = 16 - 10 = 6$ ve $\#E(\mathbb{F}_{25}) = 26 - 6 = 20$. 3. $a = -3$, bu yüzden $Z(E/\mathbb{F}_5, T) = (1 + 3T + 5T^2)/((1 - T)(1 - 5T))$.
:::

## Alıştırmalar

::: solution exr:ecff-x3-plus-1-f7
Mod 7 küpler $0^3 = 0$, $1^3 = 2^3 = 4^3 = 1$ ve $3^3 = 5^3 = 6^3 = 6$'dır. Bu yüzden $x^3 + 1$ ifadesi $x = 0$ için 1, $x = 1, 2, 4$ için 2, $x = 3, 5, 6$ için 0 olur. Mod 7 kareler 1, 2 ve 4'tür, burada $1 = 1^2 = 6^2$ ve $2 = 3^2 = 4^2$. Böylece $x = 0$ için $(0, 1)$ ve $(0, 6)$ bulunur. $x = 1, 2, 4$ değerlerinin her biri $y = 3$ ve $y = 4$ verir, yani altı nokta. $x = 3, 5, 6$ değerlerinin her biri $y = 0$ verir, yani üç nokta. $O$ ile birlikte $2 + 6 + 3 + 1 = 12$ nokta vardır ve $a_7 = 8 - 12 = -4$.
:::

::: solution exr:ecff-a5
$x^3 + x + 1$ ifadesinin $x = 0, 1, 2, 3, 4$ için değerleri $1, 3, 1, 1, 4$'tür. $1 = 1^2 = 4^2$ ve $4 = 2^2 = 3^2$ olduğundan afin noktalar $(0, 1)$, $(0, 4)$, $(2, 1)$, $(2, 4)$, $(3, 1)$, $(3, 4)$, $(4, 2)$, $(4, 3)$'tür. 3 değeri bir kare değildir, bu yüzden $x = 1$ hiç nokta vermez. $O$ ile birlikte 9 nokta vardır ve $a_5 = 6 - 9 = -3$. @eq:ecff-legendre-count içinde semboller $1, -1, 1, 1, 1$'dir, toplamları 3'tür ve $6 + 3 = 9$.
:::

::: solution exr:ecff-x3-minus-x-f7
$x^3 - x$ ifadesinin $x = 0, \dots, 6$ için mod 7 değerleri $0, 0, 6, 3, 4, 1, 0$'dır. Mod 7 kareler 1, 2 ve 4'tür. Bu yüzden $x = 0, 1, 6$ için $(0, 0)$, $(1, 0)$, $(6, 0)$ bulunur. Sonra $x = 4$ için $(4, 2)$ ve $(4, 5)$, $x = 5$ için $(5, 1)$ ve $(5, 6)$ bulunur. 6 ve 3 değerleri kare değildir. $O$ ile birlikte 8 nokta vardır, bu yüzden $a_7 = 0$ ve $7 \mid a_7$: eğri süpertekildir, tıpkı @prop:ecff-x3-minus-x içinde $7 \equiv 3 \pmod 4$ için öngörüldüğü gibi.
:::

::: solution exr:ecff-lean-nine
`ZMod 5 × ZMod 5` sonlu tipinin 25 elemanı vardır ve `ZMod 5` içinde eşitlik karar verilebilirdir, bu yüzden `decide` 25 ikiliyi kontrol eder.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Data.Fintype.Prod

example : (Finset.univ.filter
    (fun p : ZMod 5 × ZMod 5 => p.2 ^ 2 = p.1 ^ 3 + p.1 + 1)).card = 8 := by
  decide
```

Bu 8 ikili, @exr:ecff-a5 alıştırmasındaki afin noktalardır.
:::

::: solution exr:ecff-no-twenty
@thm:ecff-hasse gereğince $|12 - N| \le 2\sqrt{11} \approx 6.63$, bu yüzden $|12 - N| \le 6$ ve $6 \le N \le 18$. 20 sayısı bu aralığın dışındadır, bu yüzden $\mathbb{F}_{11}$ üzerinde 20 noktalı bir eğri yoktur. İzin verilen sayılar $6, 7, \dots, 18$'dir.
:::

::: solution exr:ecff-char-two
$x = 0$ için denklem $y^2 + y = 0$ olur ve çözümleri $y = 0$ ile $y = 1$'dir. $x = 1$ için denklem $y^2 + y = 1$ olur, ama $\mathbb{F}_2$ içindeki her $y$ için $y^2 + y = 0$'dır. Bu yüzden $E(\mathbb{F}_2) = \{O, (0, 0), (0, 1)\}$ kümesinin 3 elemanı vardır ve $a = 2 + 1 - 3 = 0$. $2 \mid 0$ olduğundan eğri süpertekildir. Sonra $t_2 = a^2 - 2q = -4$ ve $\#E(\mathbb{F}_4) = 4 + 1 + 4 = 9$.
:::

::: solution exr:ecff-group-x3-plus-2
(a) @prop:glaw-formulas gereğince $P = (0, 3)$ noktasındaki teğetin eğimi $3x^2/(2y) = 0$'dır, yani teğet $y = 3$ doğrusudur. Bu doğru eğriyi $x^3 + 2 = 9$, yani $x^3 = 0$ olduğunda keser, bu da $x = 0$'da üç katlı bir köktür. Bu yüzden teğetin üçüncü noktası $P$'nin kendisidir ve $2P = -P = (0, 4)$. Dolayısıyla $3P = O$.

(b) $Q = (3, 1)$ noktasında eğim $3 \cdot 9/2 = 27/2 \equiv 6 \cdot 4 = 24 \equiv 3$ olur, bu yüzden teğet $y = 3x - 8 \equiv 3x + 6$ doğrusudur. Yerine koymak $9x^2 + 36x + 36 = x^3 + 2$ verir, bu da mod 7 $x^3 - 2x^2 + 6x + 1 = 0$ demektir. $27 \equiv 6$ ve $-27 \equiv 1$ olduğundan bu denklem $(x - 3)^3 = 0$ ile aynıdır. Yani $Q$ da bir bükümdür ve $3Q = O$. $P$'nin katları $O$, $(0, 3)$ ve $(0, 4)$'tür ve bunlar arasında $Q$ yoktur.

(c) $\langle P \rangle$ ve $\langle Q \rangle$ alt grupları 3 mertebelidir ve yalnızca $O$'da kesişir. Bu yüzden $0 \le i, j \le 2$ için $iP + jQ$ biçimindeki 9 nokta birbirinden farklıdır ve bunlar 9 noktalı $E(\mathbb{F}_7)$ grubunun tamamıdır. Dolayısıyla $(i, j) \mapsto iP + jQ$ bir $\mathbb{Z}/3 \times \mathbb{Z}/3 \to E(\mathbb{F}_7)$ izomorfizmasıdır.
:::

::: solution exr:ecff-extension-2x-plus-1
Burada $a = 5 + 1 - 7 = -1$. $T^2 + T + 5$ polinomunun kökleri $\alpha, \bar{\alpha} = (-1 \pm i\sqrt{19})/2$'dir, çünkü $1 - 20 = -19$. Sonra $t_2 = a^2 - 2q = 1 - 10 = -9$, bu yüzden $\#E(\mathbb{F}_{25}) = 26 + 9 = 35$. Ayrıca $t_3 = a^3 - 3qa = -1 + 15 = 14$, bu yüzden $\#E(\mathbb{F}_{125}) = 126 - 14 = 112$. $\mathbb{F}_{25}$ ve $\mathbb{F}_{125}$ üzerinde doğrudan sayım aynı sayıları verir.
:::

::: solution exr:ecff-order-0-1
Adım 1, $W = 20$, $L = 82$ ve $m = 7$ verir. Adım 2, $j = 0, \dots, 6$ için $jP$ noktalarını saklar. $k = 0$ için $Q = 82P = -2P$ noktasının $-Q = 2P$ değeri tablodadır, bu yüzden $M = 82 + 0 + 2 = 84$. Adım 7, $84 = 2 \cdot 2 \cdot 3 \cdot 7$ üzerinde çalışır. Önce $42P = 2 \cdot 21P = O$, bu yüzden $M = 42$. Sonra $21P = O$, bu yüzden $M = 21$. Sonra $7P = (28, 8) \ne O$ ve $3P = (72, 5) \ne O$, bu yüzden $M$ 21 olarak kalır. $P$'nin mertebesi 21'dir. $21 < 4\sqrt{101}$ olduğundan 84 değerinin $\#E(\mathbb{F}_{101})$ olması gerekmez; gerçekten de nokta sayısı 105'tir.
:::

::: solution exr:ecff-all-f5
Eğri, $4a^3 + 27b^2 \equiv 4a^3 + 2b^2 \equiv 0 \pmod 5$ olduğunda tekildir. Bu, $(0, 0)$, $(2, 2)$, $(2, 3)$, $(3, 1)$, $(3, 4)$ olmak üzere 5 ikili için olur. Diğer 20 ikili için @eq:ecff-legendre-count şu sayıları verir:

| $a \backslash b$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| 0 | tekil | 6 | 6 | 6 | 6 |
| 1 | 4 | 9 | 4 | 4 | 9 |
| 2 | 2 | 7 | tekil | tekil | 7 |
| 3 | 10 | tekil | 5 | 5 | tekil |
| 4 | 8 | 8 | 3 | 3 | 8 |

Hasse sınırı $|6 - N| \le 2\sqrt{5} \approx 4.47$, yani $2 \le N \le 10$ değerlerine izin verir. Dokuz değerin hepsi görülür: 2 bir kez, 3 iki kez, 4 üç kez, 5 iki kez, 6 dört kez, 7 iki kez, 8 üç kez, 9 iki kez ve 10 bir kez. Bu, @thm:ecff-deuring ile uyumludur.
:::

::: solution exr:ecff-37a-compute
`examples/T4/ecfp/ecfp_test.go` içindeki `TestHasse37a` bu hesabı çalıştırır. 37 dışında $p < 10^5$ olan 9591 asal vardır ve her birinde $|a_p| \le 2\sqrt{p}$. $a_p/(2\sqrt{p})$ değerinin en büyüğü yaklaşık $0.99756$'dır ve $p = 26699$, $a_p = 326$ için görülür. En küçüğü yaklaşık $-0.99750$'dir ve $p = 49531$, $a_p = -444$ için görülür. Tam olarak 31 asalda $a_p = 0$ olur, ilk dördü 17, 19, 257 ve 311'dir. $-1$ ile $1$ arasındaki on sınıftaki sayılar şöyledir:
$$ 496, \ 862, \ 1092, \ 1110, \ 1231, \ 1245, \ 1193, \ 1006, \ 847, \ 509 . $$
Yarım daire yaklaşık $499, 866, 1054, 1163, 1213, 1213, 1163, 1054, 866, 499$ değerlerini öngörür. İki liste her sınıfta en çok yaklaşık $\%5$ farkla uyuşur.
:::

::: solution exr:ecff-degree-form
(a) @lem:ecff-char-poly sonucunu $-s + r\varphi$ için uygulayın: derece $(-s)^2 + a(-s)r + qr^2 = qr^2 - ars + s^2$ olur.

(b) (a) gereğince $Q(x, y) = qx^2 - axy + y^2$ bir derecedir, bu yüzden tam sayılar $r$ ve $s$ için $Q(r, s) \ge 0$. $x = r/d$ ve $y = s/d$ rasyonelleri için $Q(x, y) = Q(r, s)/d^2 \ge 0$. Rasyoneller gerçek sayılar içinde yoğundur ve $Q$ süreklidir, bu yüzden $\mathbb{R}^2$ üzerinde $Q \ge 0$.

(c) $y = 1$ için $qx^2 - ax + 1$ polinomu hiç negatif değer almadığından iki farklı gerçek köke sahip değildir. Bu yüzden diskriminantı $a^2 - 4q$ en çok 0'dır, bu da Hasse sınırıdır.
:::

::: solution exr:ecff-families
(a) $x^3 + Ax$ polinomunun diskriminantı $-4A^3 \ne 0$'dır, bu yüzden tek sayı olan $p$ için eğri eliptiktir. $f(x) = x^3 + Ax$ olsun. Bu durumda $f(-x) = -f(x)$ ve @thm:qres-supplements gereğince $p \equiv 3 \pmod 4$ için $\left(\frac{-1}{p}\right) = -1$. @prop:ecff-x3-minus-x ispatındaki gibi, $\left(\frac{f(x)}{p}\right)$ sembollerinin toplamı $S$ için $S = -S$ olur. Bu yüzden $S = 0$ ve nokta sayısı $p + 1$'dir.

(b) $x^3 + B$ polinomunun diskriminantı $p \ge 5$ için $-27B^2 \ne 0$'dır. $\gcd(3, p - 1) = 1$ olduğundan $x \mapsto x^3$ dönüşümü, @prop:ecff-x3-plus-1 ispatındaki gibi, $\mathbb{F}_p$'nin birebir örten bir dönüşümüdür. Bu yüzden $x^3 + B$ ifadesi $\mathbb{F}_p$ üzerinde bir kez dolaşır. Sembollerin toplamı @prop:qres-half gereğince 0'dır ve nokta sayısı $p + 1$'dir.
:::

::: solution exr:ecff-fp2-torsion
@prop:ecff-x3-minus-x gereğince iz 0'dır, bu yüzden @eq:ecff-char-poly $\varphi^2 + p = 0$, yani $\varphi^2 = -p$ biçimini alır. @prop:ecff-frobenius-hom (c) gereğince $E(\mathbb{F}_{p^2})$, $\varphi^2 - 1 = -(p + 1)$ dönüşümünün çekirdeğidir. Bir nokta ancak ve ancak $p + 1$ ile sıfırlanıyorsa $-(p + 1)$ ile sıfırlanır, bu yüzden $E(\mathbb{F}_{p^2}) = E[p + 1]$. $p \nmid p + 1$ olduğundan @prop:ecff-degree (d) gereğince $E[p + 1] \cong \mathbb{Z}/(p + 1) \times \mathbb{Z}/(p + 1)$. $p = 7$ için bu, $64$ nokta öngörür. @thm:ecff-extension-count da aynı sonucu verir: $\alpha = i\sqrt{7}$, $t_2 = -14$ ve $49 + 1 + 14 = 64$.
:::

::: solution exr:ecff-fp-structure
@prop:ecff-x3-minus-x gereğince $\#E(\mathbb{F}_p) = p + 1$. @thm:ecff-structure içindeki gibi $E(\mathbb{F}_p) \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2$ yazın; burada $n_1 \mid n_2$, $n_1n_2 = p + 1$ ve $n_1 \mid p - 1$. $O$, $(0, 0)$, $(1, 0)$, $(-1, 0)$ noktaları $2P = O$ sağlar. Devirli bir grupta $2P = O$ sağlayan en çok iki eleman vardır, bu yüzden $n_1 \ne 1$. $\mathbb{Z}/n_1 \times \mathbb{Z}/n_2$ içinde 2 ile sıfırlanan her elemanın iki koordinatı da 2 ile sıfırlanır ve bunlardan 4 tane yalnızca $n_1$ çift sayıysa vardır. Sonra $n_1^2$ sayısı $n_1n_2 = p + 1$'i böler, bu yüzden $n_1$ hem $p + 1$'i hem $p - 1$'i böler, dolayısıyla farkları olan 2'yi de böler. Böylece $n_1 = 2$ ve $n_2 = (p + 1)/2$.
:::

::: solution exr:ecff-supersingular-counts
$p \ge 5$ için süpertekil bir eğride, @def:ecff-supersingular sonrasında gösterildiği gibi $a_p = 0$ olur. Bu yüzden $T^2 + p$ polinomunun kökleri $\alpha = i\sqrt{p}$ ve $\bar{\alpha} = -i\sqrt{p}$'dir. Tek sayı olan $n$ için $\bar{\alpha}^n = -\alpha^n$, bu yüzden $t_n = 0$ ve $\#E(\mathbb{F}_{p^n}) = p^n + 1$. Çift sayı olan $n = 2k$ için $\alpha^n = \bar{\alpha}^n = (-p)^k$, bu yüzden
$$ \#E(\mathbb{F}_{p^n}) = p^n + 1 - 2(-p)^{n/2} . $$
$\mathbb{F}_{p^n}$ üzerindeki iz $t_n$'dir ve oradaki sınır $2p^{n/2}$'dir. Tek sayı olan $n$ için $|t_n| = 0 < 2p^{n/2}$. Çift sayı olan $n$ için $|t_n| = 2p^{n/2}$, yani eşitlik sağlanır.
:::

::: solution exr:ecff-hasse1936
(a) @thm:ecff-extension-count gereğince $\alpha^n + \beta^n = q^n + 1 - \#E(\mathbb{F}_{q^n})$, bu yüzden $|\alpha^n + \beta^n| \le Cq^{n/2}$. @thm:ecff-extension-count ispatı yalnızca $\alpha + \beta = a$ ve $\alpha\beta = q$ eşitliklerini kullanır, Hasse sınırını kullanmaz. Dolayısıyla serinin terimleri $C(\sqrt{q}\,|T|)^n$ ile sınırlıdır ve $|T| < q^{-1/2}$ için geometrik bir seriyle karşılaştırma sayesinde seri yakınsar.

(b) $|T| < \min(1/|\alpha|, 1/|\beta|)$ için iki geometrik seriyi toplayın: $\sum_n \alpha^n T^n = \alpha T/(1 - \alpha T)$ ve $\beta$ için aynısı. Bu yüzden (a)'daki seri, $|T| < q^{-1/2}$ diski üzerinde holomorftur ve 0'ın yakınında $R(T) = \alpha T/(1 - \alpha T) + \beta T/(1 - \beta T)$ rasyonel fonksiyonuyla çakışır. Özdeşlik teoremi gereğince $R$, bütün diske holomorf olarak genişler. $\alpha \ne \beta$ ise $R$'nin $1/\alpha$'da bir kutbu vardır, çünkü ikinci terim orada sonludur. $\alpha = \beta$ ise $R = 2\alpha T/(1 - \alpha T)$ fonksiyonunun da $1/\alpha$'da bir kutbu vardır. Bu yüzden $|1/\alpha| \ge q^{-1/2}$, yani $|\alpha| \le \sqrt{q}$ ve aynısı $\beta$ için de geçerlidir.

(c) $|\alpha||\beta| = q$ ve iki çarpan da en çok $\sqrt{q}$'dur, bu yüzden ikisi de $\sqrt{q}$'ya eşittir. Sonra $|a| = |\alpha + \beta| \le 2\sqrt{q}$, yani $a^2 \le 4q$.
:::

::: solution exr:ecff-deuring1941
(a) $x = 0$ terimi $k \ge 1$ için 0'dır. $\mathbb{F}_p^\times$ grubu $p - 1$ mertebeli devirli bir gruptur; $g$ onun üreteci olsun. $(p - 1) \mid k$ ise her $x^k = 1$ olur ve toplam $p - 1 \equiv -1$'dir. Aksi hâlde $g^k \ne 1$ ve $x \mapsto gx$ dönüşümü $\mathbb{F}_p^\times$ üzerinde bir permütasyon olduğundan, $\mathbb{F}_p^\times$ üzerindeki toplam $S$ için $g^kS = S$ olur. Bu yüzden $S = 0$.

(b) $m = (p - 1)/2$ olsun. Euler ölçütü (@thm:qres-euler-criterion) gereğince, $f(x) = 0$ olduğunda da, $\left(\frac{f(x)}{p}\right) \equiv f(x)^m \pmod p$ olur. $f^m = \sum_k c_kx^k$ yazın; derecesi $3m < 2(p - 1)$'dir. $k = 0$ terimi $pc_0 \equiv 0$ katkısı yapar. (a) gereğince $k \ge 1$ içinde yalnızca $k = p - 1$ katkı yapar ve katkısı $-c_{p-1} = -c$'dir. Bu yüzden $\sum_x \left(\frac{f(x)}{p}\right) \equiv -c$ ve @eq:ecff-legendre-count gereğince $a_p = -\sum_x \left(\frac{f(x)}{p}\right) \equiv c \pmod p$. Dolayısıyla ancak ve ancak $c = 0$ ise $p \mid a_p$ olur.

(c) $f = x^3 - x$ için $f^m = x^m(x^2 - 1)^m$ ve $c$, $(x^2 - 1)^m$ içindeki $x^{2m - m} = x^m$ teriminin katsayısıdır. Bu polinomda yalnızca çift kuvvetler vardır. $p \equiv 3 \pmod 4$ için $m$ tek sayıdır, bu yüzden $c = 0$. Sonra $p \mid a_p$ ve $|a_p| \le 2\sqrt{p} < p$ olduğundan $a_p = 0$ olmak zorundadır. $p = 13$ için $m = 6$ ve $c = \binom{6}{3}(-1)^3 = -20 \equiv 6 \pmod{13}$. Gerçekten de $a_{13} = 6$.
:::
