---
title: Çözümler
source: content/T4-elliptic-curves/03-torsion/solutions.md
source_hash: "0127572f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tors-points
1. $y$ değeri 0'dır, bu yüzden @prop:tors-order-two gereğince mertebesi 2'dir. 2. $x^3 - 2$ kübiğinin tek bir gerçek kökü vardır, o da irrasyonel olan $\sqrt[3]{2}$'dir. Yani $\mathbb{Q}$ üzerinde mertebesi 2 olan nokta yoktur, $\mathbb{R}$ üzerinde bir tane vardır. 3. $a = -1$ ve $b = 0$ için @eq:tors-psi3 eşitliği $\psi_3 = 3x^4 - 6x^2 - 1$ verir.
:::

::: answer chk:tors-division
1. @prop:tors-division-recursion önermesinin 1. maddesine göre derece $(5^2 - 1)/2 = 12$'dir. 2. Karakteristiği 2 olmayan cisimde $2y = 0$ ise $y = 0$ olur ve $y = 0$ olan bir $P \neq O$ noktasının mertebesi @prop:tors-order-two gereğince 2'dir. 3. $E[5]$ grubunun 25 noktası vardır. Biri $O$'dur. Hiçbirinde $y = 0$ olmaz, çünkü böyle bir noktanın mertebesi 2 olurdu ve 2, 5'i bölmez. Yani 24 noktada $y \neq 0$ olur, bunlar $\psi_5$'in 12 kökünün her birinin üstünde ikişer tanedir.
:::

::: answer chk:tors-nagell-lutz
1. Burada $D = 27 \cdot 4 = 108 = 2^2 \cdot 3^3$. $y = 0$ ya da $y^2 \mid 108$ olan $y \geq 0$ değerleri 0, 1, 2, 3 ve 6'dır. 2. Katsayılar tam sayı değilse sonuç bozulur. $y^2 = x^3 + 1/64$ eğrisinde $(1/2, 3/8)$ noktasının mertebesi 6'dır ve koordinatları tam sayı değildir. 3. $(1, 3)$ noktasındaki teğetin eğimi $3/6 = 1/2$'dir, yani $x(2P) = 1/4 - 2 = -7/4$. Bu bir tam sayı değildir, bu yüzden @thm:tors-nagell-lutz gereğince $2P$ sonsuz mertebelidir, $P$ de öyledir.
:::

::: answer chk:tors-proof
1. $3/40 = 3/(2^3 \cdot 5)$ olduğundan $v_2 = -3$ ve $v_5 = -1$. 2. $x = 129/100$ için $v_2(x) = v_5(x) = -2$ ve diğer bütün $p$ için $v_p(x) \geq 0$. Yani $2P$ noktası seviye 1'de $E(2)$ ve $E(5)$ içindedir, başka hiçbir $E(p)$ içinde değildir. 3. $pQ = O$ olduğundan $t(pQ) = 0$'dır. Teoremin 2. maddesi $0 \equiv p\,t(Q) \pmod{p^{5k'}}$ verir, bu yüzden $v(p\,t(Q)) = 1 + k'$ değeri en az $5k'$ olur.
:::

::: answer chk:tors-reduction
1. $\Delta = -16 \cdot 1728 = -2^{10} \cdot 3^3$, bu yüzden denklemin her $p \geq 5$ için iyi indirgemesi vardır. 2. 2'de $v_2(\Delta) = 16$ ve $x = 4x'$, $y = 8y'$ dönüşümü $v_2(\Delta') = 4$ olan $y'^2 = x'^3 + 1$ denklemini verir. Yani 2'de minimal değildir. 3'te $v_3(\Delta) = 3 < 12$ olduğundan minimaldir. 3. Burada $4a^3 + 27b^2 = 432 = 2^4 \cdot 3^3$, bu yüzden 5 ve 7 kullanılabilir. Burulma alt grubunun mertebesi $\gcd(6, 3) = 3$'ü böler. $(0, \pm 2)$ noktalarının mertebesi 3'tür, yani $E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/3\mathbb{Z}$.
:::

::: answer chk:tors-mazur
1. @thm:tors-mazur gereğince mertebesi 11 olan nokta yoktur. Tablodaki $\mathbb{Z}/12\mathbb{Z}$ satırının gösterdiği gibi mertebe 12 ortaya çıkar. 2. $c = 0$ için $2P = (b, bc) = (b, 0)$ ve @prop:tors-tate-normal-form gereğince $-2P = (b, 0)$. Yani $2P = -2P$ ve $4P = O$. 3. Teorem burulma noktalarının tam sayı koordinatlı olduğunu söyler, karşıtını söylemez. Burada $y^2 = 25$, $D = 7803$'ü bölmez, bu yüzden teorem $(2, 5)$ noktasının sonsuz mertebeli olduğunu gösterir.
:::

## Alıştırmalar

::: solution exr:tors-order-two-x3-4x
$x^3 - 4x = x(x - 2)(x + 2)$ olduğundan, @prop:tors-order-two gereğince mertebesi 2 olan noktalar $(0, 0)$, $(2, 0)$ ve $(-2, 0)$'dır. Üç kök de rasyoneldir, yani $E(\mathbb{Q})[2] = E[2] \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$.
:::

::: solution exr:tors-two-three-finite
$P = (2, 3)$ noktasındaki teğetin eğimi $\lambda = 12/6 = 2$'dir. Yani $x(2P) = 4 - 4 = 0$ ve $y(2P) = 2(2 - 0) - 3 = 1$, dolayısıyla $2P = (0, 1)$. $(2, 3)$ ve $(0, 1)$ noktalarından geçen kirişin eğimi 1'dir, bu yüzden $x(3P) = 1 - 2 - 0 = -1$ ve $y(3P) = 1 \cdot (2 + 1) - 3 = 0$. Yani $3P = (-1, 0)$ noktasının mertebesi 2'dir ve $6P = O$. $2P \neq O$ ve $3P \neq O$ olduğundan $P$'nin mertebesi 6'dır. @thm:tors-nagell-lutz ile uyumlu olarak $y^2 = 9$, 27'yi böler.
:::

::: solution exr:tors-delta-x3-8
$\Delta = -16 \cdot 27 \cdot 64 = -27\,648 = -2^{10} \cdot 3^3$. Denklemin 2'de ve 3'te kötü indirgemesi vardır. İki değerleme de 12'nin altındadır, bu yüzden denklem 2'de ve 3'te minimaldir. Eğrinin $p$-tam katsayılı her denkleminde bu durumda $p = 2$ için $v_p(\Delta) \geq 10$ ve $p = 3$ için $v_p(\Delta) \geq 3$ olur. Yani hiçbir denklem için $p \nmid \Delta$ olmaz ve eğrinin 2'de ve 3'te kötü indirgemesi vardır.
:::

::: solution exr:tors-lean-bound
Her ifade küçük sayılarla yapılan kapalı bir hesaptır ve `decide` onu değerlendirir. $\mathbb{Z}$ üzerinde bölünebilirlik de karar verilebilirdir. Liste, $0, \dots, 27$ üzerinde dolaşan `List.range 28` ile kurulur.

```lean
import Mathlib.Data.Int.GCD

/-- The bound of Nagell-Lutz on y^2 = x^3 + 1, with a = 0 and b = 1. -/
example : 3 ^ 2 ∣ 4 * 0 ^ 3 + 27 * 1 ^ 2 := by decide

example : (3 : ℤ) ^ 2 ∣ 4 * 0 ^ 3 + 27 * 1 ^ 2 := by decide

/-- The candidates y > 0 with y^2 dividing 27 are 1 and 3. -/
example : (List.range 28).filter (fun y => 0 < y ∧ 27 % (y * y) = 0) = [1, 3] := by decide
```
:::

::: solution exr:tors-x3-minus-2
Burada $D = 108 = 2^2 \cdot 3^3$. $y = 0$ için $x^3 = 2$ denkleminin tam sayı kökü yoktur. $y^2 \mid 108$ olan $y > 0$ değerleri 1, 2, 3 ve 6'dır, bunlar için $x^3 = 3$, 6, 11 ya da 38 gerekir. Hiçbiri bir küp değildir. Yani hiçbir afin nokta testi geçemez ve $E(\mathbb{Q})_{\mathrm{tors}} = \{O\}$. Özellikle $(3, 5)$ sonsuz mertebelidir. 25, 108'i bölmediğinden bu nokta testi doğrudan da geçemez. 5 ve 7 asalları $2D$'yi bölmez, sayımlar 6 ve 7'dir, bunların en büyük ortak böleni 1'dir ve bu, sonucu doğrular.
:::

::: solution exr:tors-x3-plus-4
Burada $D = 432 = 2^4 \cdot 3^3$, bu yüzden 5 ve 7 kullanılabilir. Sayımlar $\#\tilde{E}(\mathbb{F}_5) = 6$ ve $\#\tilde{E}(\mathbb{F}_7) = 3$'tür, yani burulma alt grubunun mertebesi 3'ü böler. $\psi_3 = 3x(x^3 + 16)$ ifadesi $x = 0$'da sıfır olduğundan $(0, \pm 2)$ noktalarının mertebesi 3'tür (@prop:tors-order-three-flex). Yani $E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/3\mathbb{Z}$.

3 asalı $D$'yi böler. 3 modülünde eğri $y^2 = x^3 + 1 = (x + 1)^3$ olur ve $(-1, 0)$ noktasında tekildir. $\tilde{O}$ ile birlikte 4 noktası vardır ve $\gcd(6, 3, 4) = 1$ yanlış olarak burulma alt grubunun aşikâr olduğunu düşündürürdü.
:::

::: solution exr:tors-psi3-general
(a) $\psi_3' = 12x^3 + 12ax + 12b = 12f$.

(b) Katlı bir $x_0$ kökü için $\psi_3(x_0) = \psi_3'(x_0) = 0$ olur, dolayısıyla $12 \neq 0$ olduğundan $f(x_0) = 0$. O zaman $\psi_3(x_0) = 2f(x_0)f''(x_0) - f'(x_0)^2 = -f'(x_0)^2$, yani $f'(x_0) = 0$ da olur. Böylece $x_0$, $f$'nin çift katlı bir köküdür; @prop:cubc-weierstrass-smooth bunu dışlar. $\psi_3$'ün derecesi 4 ve baş katsayısı $3 \neq 0$ olduğundan dört farklı kökü vardır.

(c) Her $x_0$ kökünde (b) gereğince $f(x_0) \neq 0$. $2 \neq 0$ olduğundan $y^2 = f(x_0)$ eşitliğini sağlayan iki farklı $y$ vardır. @prop:tors-order-three-flex gereğince $(x_0, y)$ biçimindeki sekiz nokta, mertebesi 3 olan noktaların ta kendileridir.
:::

::: solution exr:tors-37a
(a) $Y^2 = X^3 - 16X + 16$ için $4a^3 + 27b^2 = -16\,384 + 6912 = -9472 = -2^8 \cdot 37$. 3, 5 ve 7 asalları kullanılabilir, sayımlar 7, 8 ve 9'dur. En büyük ortak bölenleri 1'dir, yani kısa biçimin burulma alt grubu aşikârdır. $X = 4x$, $Y = 8y + 4$ dönüşümü izin verilebilir olduğundan bir grup izomorfizması verir (@def:glaw-change ve sonraki paragraf), dolayısıyla 37a'nın da burulma alt grubu aşikârdır.

(b) Her kısa biçimde $\Delta = -16(4a^3 + 27b^2)$ çift sayıdır ve @thm:tors-reduction-injective için $p$ tek sayı olmalıdır. Uzun denklemde $\Delta = 37$ tek sayıdır.

(c) $y^2 + y = x^3 - x$ için sayımlar $p = 2$'de 5 ve $p = 3$'te 7'dir. Mertebesi tek sayı olan burulma noktaları, mertebesi 5 olan bir gruba, mertebesi 3 ile aralarında asal olan burulma noktaları da mertebesi 7 olan bir gruba gömülür. Burulma alt grubunun mertebesini bölen bir $\ell$ asalı, $\ell \neq 2$ ise 5'i, $\ell \neq 3$ ise 7'yi bölerdi. Hiçbir asal ikisini birden bölmez, yani burulma alt grubu aşikârdır.
:::

::: solution exr:tors-x3-plus-4x
Burada $D = 4 \cdot 64 = 256 = 2^8$. $y = 0$ için $x(x^2 + 4) = 0$ denkleminden $x = 0$ bulunur. $y \in \{1, 2, 4, 8, 16\}$ için $x^3 + 4x = y^2$ gerekir ve bu $x \geq 0$ olmasını zorlar. $x = 0, \dots, 7$ için $x^3 + 4x$ değerleri 0, 5, 16, 39, 80, 145, 240, 371'dir. Yalnızca $y = 4$, $x = 2$ uyar. Yani adaylar $(0, 0)$ ve $(2, \pm 4)$'tür.

$(2, 4)$ noktasındaki teğetin eğimi $16/8 = 2$'dir, bu yüzden $x(2P) = 4 - 4 = 0$ ve $y(2P) = 2 \cdot 2 - 4 = 0$. Yani $2(2, 4) = (0, 0)$ noktasının mertebesi 2'dir ve $(2, 4)$ noktasının mertebesi 4'tür. Burulma alt grubu $\{O, (2, 4), (0, 0), (2, -4)\} \cong \mathbb{Z}/4\mathbb{Z}$'dir.
:::

::: solution exr:tors-order-five
Katsayılar $[0, -1, -1, 0, 0]$'dır, bu yüzden $b_2 = -4$, $b_4 = 0$, $b_6 = 1$, $b_8 = -1$ ve $\Delta = -16 \cdot (-1) - 27 = -11$. $b = c = 1$ için @prop:tors-tate-normal-form önermesi $2P = (1, 1)$, $3P = (1, 0)$ ve $-P = (0, 1)$ verir. $3P = (1, 0) = -2P$ olduğundan $5P = O$'dur. Doğrudan, kirişler ve teğetlerle: $(x, y)$ noktasının tersi $(x, 1 - y)$'dir. $P = (0, 0)$ noktasındaki teğet $y = 0$ doğrusudur ve eğriyle $x^2(x - 1) = 0$ olan yerde kesişir, yani $P * P = (1, 0)$ ve $2P = (1, 1)$. $P$ ve $2P$ noktalarından geçen kiriş $y = x$ doğrusudur ve eğriyle $x(x - 1)^2 = 0$ olan yerde kesişir. Yani $P * 2P = (1, 1)$ ve $3P = (1, 0)$. $2P$ noktasındaki teğet de $y = x$ doğrusudur ve üçüncü noktası $P$'dir, bu yüzden $2P * 2P = P$ ve $4P = -P = (0, 1)$. Dolayısıyla $5P = O$ ve $P$'nin mertebesi 5'tir.
:::

::: solution exr:tors-mordell-table
`examples/T4/torsion` içindeki `TestMordellTable` testi @alg:tors-nagell-lutz algoritmasını 200 değerin hepsinde çalıştırır. $k = 1, 64$ için $\mathbb{Z}/6\mathbb{Z}$, $k = 4, 9, 16, 25, 36, 49, 81, 100$ için $\mathbb{Z}/3\mathbb{Z}$ bulur. $k = -64, -27, -8, -1, 8, 27$ için $\mathbb{Z}/2\mathbb{Z}$, diğer 184 değer için aşikâr burulma bulur.

Mertebesi 3 olan bir nokta ancak ve ancak $k$ bir kare ise vardır. Burada $\psi_3 = 3x^4 + 12kx = 3x(x^3 + 4k)$. $x = 0$ kökü $y^2 = k$ verir ve $y$, ancak ve ancak $k$ bir kareyse rasyoneldir. Diğer kökler için $x^3 = -4k$ gerekir, yani $x = 2e$ ile $k = -2e^3$ ve sonra $y^2 = -3k = 6e^3$ olur. $|k| \leq 100$ için $e \in \{\pm 1, \pm 2, \pm 3\}$ ve $6e^3$ hiçbir zaman kare değildir. Daha büyük $k$ değerleri bu aileyi kullanabilir: $k = -432$ için $(12, \pm 36)$ noktalarının mertebesi 3'tür. Mertebesi 2 olan noktalar $k = m^3$ küplerinden gelir ve $(-m, 0)$ noktalarıdır. $k = 1$ ve $k = 64$ değerleri hem kare hem küptür, bu da mertebe 6 verir.
:::

::: solution exr:tors-levels
(a) $Q \in E(p)$ noktasının seviyesi $j \geq 1$ olsun. 1. ve 2. maddeler ve tümevarımla $t(mQ) \equiv m\,t(Q) \pmod{p^{5j}}$. $p \nmid m$ ise $v(m\,t(Q)) = j < 5j$, bu yüzden $v(t(mQ)) = j$. Dolayısıyla $t(mQ) \neq 0$, yani $mQ \neq O$ ve $mQ$ noktasının seviyesi $j$'dir. $m = p$ için $v(p\,t(Q)) = j + 1 < 5j$, bu yüzden $pQ \neq O$ noktasının seviyesi $j + 1$'dir. $p \nmid m$ olmak üzere $n = p^em$ yazın. O zaman $e$ üzerine tümevarımla $p^eP$ noktasının seviyesi $k + e$'dir ve $nP = m(p^eP)$ noktasının seviyesi $k + e$'dir.

(b) $P \in E(p)$, $P \neq O$ noktasının sonlu bir $n$ mertebesi olsaydı $nP = O$ olurdu ve bu (a) ile çelişirdi.

(c) $y^2 = x^3 - 2$ üzerindeki $P = (3, 5)$ için $2P$ noktasının seviyesi $p = 2$ ve $p = 5$'te 1'dir. $p = 2$'de, çift $n$ için $nP = (n/2)(2P)$ olduğundan (a) seviye olarak $1 + v_2(n/2) = v_2(n)$ verir. $n = 2, 4, \dots, 12$ için bu değerler resimdeki gibi 1, 2, 1, 3, 1, 2'dir. $p = 5$'te $1 + v_5(n/2)$ elde edilir, bu değer $n = 10$'da 2, diğer çift $n$ değerlerinde 1'dir. Tek sayılı katlar $E(p)$ dışında kalır: $n$ tek sayı ve $nP \in E(p)$ ise $P = nP - \frac{n - 1}{2}(2P) \in E(p)$ olurdu, bu yanlıştır.
:::

::: solution exr:tors-filtration-proof
(a) $s = t^3 + ats^2 + bs^3$ eşitliğinin türevini alın: $s' = 3t^2 + as^2 + 2atss' + 3bs^2s'$. Yani eğim $s' = (3t^2 + as^2)/(1 - 2ats - 3bs^2)$ olur. $t_1 = t_2 = t$ ve $s_1 = s_2 = s$ için $V = 3t^2 + as^2$ ve $U = 1 - 2ats - 3bs^2$.

(b) $P \in E(p^k)$ için $v(t(P)) \geq k$, yani $t(P) \in p^k\mathbb{Z}_{(p)}$. Teoremin 2. maddesine göre $P \mapsto t(P) + p^{5k}\mathbb{Z}_{(p)}$ dönüşümü bir homomorfizmadır. Çekirdeği $v(t(P)) \geq 5k$ olan $P$ noktalarının kümesidir, yani $E(p^{5k})$. Dolayısıyla $E(p^k)/E(p^{5k})$ üzerinde birebir bir homomorfizma doğurur.

(c) $k + 1 \leq 5k$ olduğundan, (b)'deki dönüşümün ardından $p^k\mathbb{Z}_{(p)}/p^{k+1}\mathbb{Z}_{(p)}$ üzerine izdüşüm uygulayın. Çekirdek $E(p^{k+1})$'dir. $\mathbb{Z}_{(p)}/p\mathbb{Z}_{(p)} \cong \mathbb{Z}/p\mathbb{Z}$ olduğundan hedef, $r \mapsto r/p^k \bmod p$ ile $\mathbb{Z}/p\mathbb{Z}$'ye izomorftur.
:::

::: solution exr:tors-reduction-proof
(a) $P$ için bileşenlerinin en büyük ortak böleni 1 olan iki üçlü, en sade biçimde yazılmış rasyonel bir $u/w$ çarpanıyla farklıdır. O zaman $w$, $u$ ile ilk üçlünün her bileşeninin çarpımını böler, yani $w = \pm 1$ ve aynı şekilde $u = \pm 1$. Üçlüler yalnızca işaretçe farklıdır ve indirgemeleri aynı noktayı verir. En büyük ortak bölen 1 olduğundan kalanların hepsi birden 0 değildir. Projektif $F(X, Y, Z) = 0$ denkleminin katsayıları tam sayıdır, bu yüzden $\tilde{F}(\tilde{X}, \tilde{Y}, \tilde{Z}) = 0$.

(b) Mertebesi 2 olan rasyonel bir nokta, $f(e) = 0$ olan $(e, 0)$ noktasıdır. Tam katsayılı monik $f$ kübiğinin rasyonel kökü $e$ bir tam sayıdır, bu yüzden $(e, 0)$ noktası $(\tilde{e}, 0)$ noktasına indirgenir. Bu nokta $\tilde{E}$ üzerindedir, $\tilde{O}$ değildir ve bu noktada $y = 0$'dır. $\tilde{E}$ tekil olmadığından ve $p \neq 2$ olduğundan @prop:tors-order-two gereğince mertebesi 2'dir. İki kök için $(e_1 - e_2)^2$, $f$'nin $\prod_{i < j}(e_i - e_j)^2 = -(4a^3 + 27b^2)$ diskriminantını böler ve $p$ bunu bölmez. Yani $e_1 \not\equiv e_2 \pmod p$ ve indirgemeler farklıdır.
:::

::: solution exr:tors-order-nonzero-y
(a) $y = 0$ ise $-P = (x, -y) = P$, yani $2P = O$ ve mertebe en çok 2'dir.

(b) @fig:tors-tate-normal içindeki resme göre $E(4, 2)$ üzerinde $P = (0, 0)$ noktasının katları $(4, 8)$, $(2, 2)$, $(2, 4)$, $(4, 0)$, $(0, 4)$, $O$'dur. Yani $(4, 0) = 5P$ noktasının mertebesi $7/\gcd(5, 7) = 7$'dir ve bu noktada $y = 0$'dır. Uzun biçimde $-(x, y) = (x, -y - a_1x - a_3)$, yani mertebenin 2 olması $2y + a_1x + a_3 = 0$ demektir. $(4, 0)$ için bu $0 - 4 - 4 = -8 \neq 0$ olur.

(c) @thm:tors-nagell-lutz gereğince $y = 0$ ya da $y^2 \mid D$. Karesiz bir $D$'nin 1'den başka kare böleni yoktur, bu yüzden $y \in \{0, \pm 1\}$. $y^2 = x^3 + x + 1$ için $D = 31$. $y = 0$ ile $x^3 + x + 1$ polinomunun tam sayı kökü yoktur, çünkü $\pm 1$ değerleri 3 ve $-1$ verir. $y = \pm 1$ ile $x^3 + x = 0$ denkleminden $x = 0$ bulunur. $(0, 1)$ noktasındaki teğetin eğimi $1/2$'dir, bu yüzden $x(2P) = 1/4$ bir tam sayı değildir. Yani $2P$ ve onunla birlikte $P = (0, 1)$ sonsuz mertebelidir, $(0, -1)$ de öyledir. Burulma alt grubu aşikârdır.
:::

::: solution exr:tors-psi-degree
Tek sayı olan $n$ için $d_n = (n^2 - 1)/2$, çift $n$ için $d_n = (n^2 - 4)/2$ olsun. $q_n$'nin derecesinin $d_n$ ve baş katsayısının $n$ olduğunu gösteriyoruz. $n \leq 4$ için bu tanımdan gelir: $q_1 = 1$, $q_2 = 2$, $q_3 = 3x^4 + \cdots$, $q_4 = 4x^6 + \cdots$.

Tek sayı olan $m = 2k + 1 \geq 5$. $k$ çiftse iki çarpım $f^2q_{k+2}q_k^3$ ve $q_{k-1}q_{k+1}^3$'tür, dereceleri $6 + d_{k+2} + 3d_k = 2k^2 + 2k$ ve $d_{k-1} + 3d_{k+1} = 2k^2 + 2k$. $k$ tek sayıysa bunlar $q_{k+2}q_k^3$ ve $f^2q_{k-1}q_{k+1}^3$'tür ve ikisinin de derecesi yine $2k^2 + 2k = d_m$'dir. Her iki durumda baş katsayılar $(k + 2)k^3$ ve $(k - 1)(k + 1)^3$'tür ve farkları $2k + 1 = m$'dir.

Çift $m = 2k \geq 6$. Parantezdeki çarpımlar $q_{k+2}q_{k-1}^2$ ve $q_{k-2}q_{k+1}^2$'dir. $k$ tek de olsa çift de olsa bunların her birinin derecesi $d_{k+2} + 2d_{k-1} = d_{k-2} + 2d_{k+1}$'dir ve $d_k$ eklenince $2k^2 - 2 = d_m$ bulunur. Baş katsayılar $(k + 2)(k - 1)^2 = k^3 - 3k + 2$ ve $(k - 2)(k + 1)^2 = k^3 - 3k - 2$'dir, farkları 4'tür. Yani $q_m$'nin baş katsayısı $k \cdot 4/2 = 2k = m$'dir. Her adımda baş katsayı $\mathbb{Z}$ içinde $m \neq 0$'dır, bu yüzden derece tam olarak $d_m$'dir.
:::

::: solution exr:tors-lutz
(a) @lem:tors-denominators lemması $v(x^3) = 3v(x)$, $v(a), v(b) \geq 0$, toplamın $v$ değeri için kuralı ve $v(y) \in \mathbb{Z}$ olduğunu kullanır. Bunların hepsi $a, b \in \mathbb{Z}_p$ için $\mathbb{Q}_p$ içinde geçerlidir. @thm:tors-filtration teoreminin ispatında Adım 1 bu kuralları ve bir $U$ tersinir elemanına bölmenin değerlemeleri koruduğunu kullanır. Adım 2 bir cisim üzerindeki kübiğin köklerinin toplamını ve herhangi bir cisimde geçerli olan @exr:glaw-collinear-sum alıştırmasını kullanır. Adım 3 aynı kuralları kullanır. Adım 4, $n$ tam sayıları için $v_p(n)$ değerini kullanır ve bu $\mathbb{Q}_p$ içinde aynıdır. Yani her adım $E(\mathbb{Q}_p)$ noktaları için geçerlidir.

(b) $v_p(x) < 0$ olan sonlu mertebeli bir nokta lemmaya göre $E(p)$ içindedir ve bu, teoremin 3. maddesiyle çelişir. Yani $v_p(x) \geq 0$ ve sonra $v_p(y) \geq 0$.

(c) $E(\mathbb{Q})$ içindeki sonlu mertebeli bir nokta, her $p$ için $E(\mathbb{Q}_p)$ içinde de sonlu mertebelidir. Yani her $p$ için $v_p(x) \geq 0$ ve $v_p(y) \geq 0$ olur ve bu $x$ ile $y$'yi tam sayı yapar. Her asal kendi $\mathbb{Q}_p$ cisminde ele alınır ve global bir argümana gerek yoktur.
:::

::: solution exr:tors-mazur-list
(a) $P$'nin mertebesi 4 ve $Q$'nun mertebesi 3 ise $P + Q$ noktasının mertebesi 12'dir. On beş grup arasında yalnızca $\mathbb{Z}/12\mathbb{Z}$ grubunda mertebesi 12 olan eleman vardır. $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$ grubunun üssü 6'dır.

(b) Burulma alt grubu $E[2] \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ grubunu içerir, yani devirli değildir ve mertebesi 4 ile 3'e bölünür. Listedeki tek böyle grup $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$'dır.

(c) Listedeki mertebeler devirli gruplar için 1'den 10'a kadar ve 12, diğerleri için 4, 8, 12, 16'dır. Yani mertebe en çok 16'dır. Bir mertebe, iki kez geçmiyorsa grubu belirler. İki kez geçenler 4 ($\mathbb{Z}/4\mathbb{Z}$ ya da $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$), 8 ($\mathbb{Z}/8\mathbb{Z}$ ya da $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$) ve 12'dir ($\mathbb{Z}/12\mathbb{Z}$ ya da $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$).
:::
