---
title: Çözümler
source: content/T4-elliptic-curves/10-complex-multiplication/solutions.md
source_hash: "f111743a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cmul-examples
1. $(-x)^3 - (-x) = -(x^3 - x) = -y^2 = (-iy)^2$ olduğundan dönüşüm $E$'yi kendisine gönderir, $O \mapsto O$ olur ve dönüşüm rasyoneldir. Bu dönüşüm $[i]^3 = [-1][i] = [-i]$'dir. 2. $\alpha = 2i$, çünkü $2i \cdot 1 = 2i$ ve $2i \cdot 2i = -4$ sayıları $\Lambda_{2i}$ içinde yer alır. 3. Evet. $[\omega]$ endomorfizması $\mathbb{C}$ üzerinde tanımlıdır ve $\mathbb{Z}$ içinde değildir. Kafesi $\Lambda_\omega$ ile homotetiktir, dolayısıyla $\tau = \omega$ olur (@exr:cmul-lattice-x3-plus-1).
:::

::: answer chk:cmul-orders
1. $\beta = 3i$ için $\operatorname{disc} = (6i)^2 = -36 = 3^2 \cdot (-4)$ olur, dolayısıyla kondüktör 3'tür. 2. Hayır. Normu $(1 + 5)/4 = 3/2$'dir, oysa @lem:cmul-integral gereğince bir düzenin her elemanının normu tam sayıdır. 3. @eq:cmul-end-lattice gereğince $\operatorname{End}(E) \cong R(\Lambda)$ ve $\Lambda = \varpi\mathbb{Z}[i]$'dir. Bu halka, $K = \mathbb{Q}(i)$ için $\mathcal{O}_K$ olan $\mathbb{Z}[i]$'yi içerir. @thm:cmul-orders teoreminin 2. maddesi gereğince $K$'nin her düzeni $\mathcal{O}_K$ içinde yer alır, dolayısıyla $R(\Lambda) = \mathbb{Z}[i]$ olur.
:::

::: answer chk:cmul-forms
1. $x \mapsto x - y$ dönüşümü $[5, -2, 1]$ verir, değiş tokuş $[1, 2, 5]$ verir ve $x \mapsto x - y$ dönüşümü $[1, 0, 4]$ verir. 2. Hayır: $|b| = a$ ama $b < 0$. $x \mapsto x + y$ hamlesi indirgenmiş olan $[2, 2, 3]$ formunu verir. 3. Burada $a \le \sqrt{8/3}$ olduğundan $a = 1$, $b = 0$ ve $c = 2$ bulunur. Dolayısıyla $h(-8) = 1$ ve form $[1, 0, 2]$'dir.
:::

::: answer chk:cmul-j-values
1. $\mathbb{Z}[\sqrt{-3}] = \mathcal{O}_{-12}$ olduğundan form $[1, 0, 3]$'tür, $\tau_f = \sqrt{-3}$ olur ve $j = 54\,000 = 2 \cdot 30^3$ bulunur. 2. O zaman $\operatorname{Re}\tau_f = -b/(2a)$ değeri $0$ ya da $-1/2$ olur, dolayısıyla $q = e^{2\pi i\tau_f}$ gerçektir. @eq:cmul-q-expansion açılımının katsayıları tam sayıdır, dolayısıyla $j(\tau_f)$ gerçektir. 3. İki, çünkü $\mathbb{Z}[\sqrt{-5}] = \mathcal{O}_{-20}$ ve $h(-20) = 2$'dir ve @prop:cmul-forms-curves uygulanır.
:::

::: answer chk:cmul-integrality
1. Diskriminantı $-16$ olan tek ilkel indirgenmiş form $[1, 0, 4]$'tür, çünkü $[2, 0, 2]$ ilkel değildir. Dolayısıyla $H_{-16}(x) = x - j(2i) = x - 287\,496$. 2. @eq:cmul-h-20 gereğince kökler $632\,000 \pm \sqrt{632\,000^2 + 681\,472\,000} = 632\,000 \pm 282\,880\sqrt5$ olur ve $\sqrt5$ irrasyoneldir. 3. Bu eğrinin $j$ değeri rasyoneldir ve @thm:cmul-integrality gereğince $\mathbb{Q}$ üzerinde derecesi $h(D)$'dir, dolayısıyla $h(D) = 1$ olur.
:::

::: answer chk:cmul-counting
1. $A + B = 9 \equiv 1 \pmod 4$ olduğundan $A = 7$ ve $a_{53} = 14$ bulunur. 2. İspattaki 8 nokta $E(\mathbb{F}_p)$ içinde yer alır. 3. $19 = 5^2 - 5 \cdot 2 + 2^2$ ve burada $5$ tek sayı, $2$ çift sayıdır ve $5 + 2 \equiv 1 \pmod 3$ olur. Dolayısıyla $a_{19} = 8$ ve $\#E(\mathbb{F}_{19}) = 16 - 8 + 4 = 12$ bulunur.
:::

## Alıştırmalar

::: solution exr:cmul-forms-twenty
Burada $3a^2 \le 20$ olduğundan $a \in \{1, 2\}$ olur ve $b^2 \equiv -20 \pmod 4$ olduğundan $b$ çift sayıdır. $a = 1$ için $b = 0$ ve $c = 20/4 = 5$ bulunur. $a = 2$ için $b \in \{0, 2\}$ olur. $b = 0$ iken $c = 20/8$ olur ve bu bir tam sayı değildir, $b = 2$ iken $c = 24/8 = 3$ bulunur. İndirgenmiş formlar $[1, 0, 5]$ ve $[2, 2, 3]$'tür, dolayısıyla $h(-20) = 2$ olur. Köklerinden biri sanal eksen üzerindeki $\sqrt{-5} \approx 2.236i$, diğeri sol kenar üzerindeki $(-1 + \sqrt{-5})/2 \approx -0.5 + 1.118i$ noktasıdır.
:::

::: solution exr:cmul-sqrt-minus-three
(a) $\beta = \sqrt{-3}$ için @eq:cmul-disc eşitliği $(2\sqrt{-3})^2 = -12 = 2^2 \cdot (-3)$ verir, dolayısıyla kondüktör 2'dir. Gerçekten de $\mathbb{Z} + 2\mathbb{Z}[\omega] = \mathbb{Z} + \mathbb{Z}(-1 + \sqrt{-3}) = \mathbb{Z}[\sqrt{-3}]$ olur. (b) Bir tersinir elemanın normu $x^2 + 3y^2 = 1$ olur, dolayısıyla $y = 0$ ve $x = \pm1$ bulunur. $\mathbb{Z}[\omega]$'nın altı tersinir elemanından yalnızca $\pm1$ değeri $\mathcal{O}$ içinde yer alır, çünkü $\omega \notin \mathbb{Z}[\sqrt{-3}]$. (c) $[1, 0, 3]$ için $\tau_f = \sqrt{-12}/2 = \sqrt{-3}$ olur. $D = -12$ için $a \le 2$ ve $b$ çift sayıdır. $a = 1$ için $[1, 0, 3]$ bulunur. $a = 2$ için $b = 0$ iken $c = 12/8$ olur, $b = 2$ iken ilkel olmayan $[2, 2, 2]$ bulunur. Dolayısıyla $h(-12) = 1$ olur.
:::

::: solution exr:cmul-j-i
Terimler $1/q \approx 535.4917$, $744$, $c_1q \approx 367.6696$, $c_2q^2 \approx 74.9561$, $c_3q^3 \approx 5.6287$, $c_4q^4 \approx 0.2462$ ve $c_5q^5 \approx 0.0076$'dır. Kısmi toplamlar $535.492$, $1279.492$, $1647.161$, $1722.117$, $1727.746$, $1727.992$ ve $1728.000$'dır. $c_1q$ teriminden itibaren her terim bir öncekinin dörtte birinden küçüktür, dolayısıyla toplam çabuk oturur.
:::

::: solution exr:cmul-primary
$p = 5 = 1^2 + 2^2$ için çiftler $(\pm1, \pm2)$ ve $(\pm2, \pm1)$'dir. $B$ çift sayı olacağından $(\pm1, \pm2)$ çiftlerini tutarız. O zaman $A = 1$ için $A + B$ değeri $3$ ya da $-1$, $A = -1$ için $1$ ya da $-3$ olur. Dolayısıyla $A = -1$ ve $a_5 = -2$ bulunur. $x^3 - x$ değerleri $x = 0, \dots, 4$ için $0, 0, 1, 4, 0$'dır, dolayısıyla $3 + 2 + 2 = 7$ afin nokta vardır ve $\#E(\mathbb{F}_5) = 8 = 5 + 1 + 2$ olur.

$p = 17 = 1^2 + 4^2$ için $(\pm1, \pm4)$ çiftlerini tutarız. O zaman $A = 1$ için $A + B$ değeri $5$ ya da $-3$ olur ve ikisi de $\equiv 1 \pmod 4$'tür, $A = -1$ için $3$ ya da $-5$ olur. Dolayısıyla $A = 1$ ve $a_{17} = 2$ bulunur. $x^3 - x$ değeri $x = 0, 1, 16$ için 0'dır. $x = 4, 5, 7, 10, 12, 13$ için sıfırdan farklı bir karedir ve değerler $9, 1, 13, 4, 16, 8$'dir, diğer sekiz $x$ için kare değildir. Dolayısıyla $\#E(\mathbb{F}_{17}) = 1 + 3 + 12 = 16 = 17 + 1 - 2$ olur.
:::

::: solution exr:cmul-lean-i-four
$i^2 = -1$ olduğundan $i^4 = (i^2)^2 = 1$ ve $i^2 = -1 \neq 1$ olur. @eq:cmul-end-lattice izomorfizması, $[i]$'yi $i$'ye gönderen bir halka izomorfizmasıdır. Dolayısıyla $[i]^4 = 1$ ve $[i]^2 = [-1] \neq 1$ olur ve $[i]$'nin mertebesi 4'tür.

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.Tactic.NormNum.Eq

example : Complex.I ^ 4 = 1 ∧ Complex.I ^ 2 ≠ 1 := by
  refine ⟨?_, ?_⟩
  · rw [show (4 : ℕ) = 2 * 2 by norm_num, pow_mul, Complex.I_sq]
    norm_num
  · rw [Complex.I_sq]
    norm_num
```
:::

::: solution exr:cmul-h-twenty-three
(a) Burada $3a^2 \le 23$ olduğundan $a \le 2$ olur ve $b$ tek sayıdır. $a = 1$ için $b = 1$ ve $c = 24/4 = 6$ bulunur. $a = 2$ için $b = \pm1$ ve $c = 24/8 = 3$ bulunur. $|b| < a < c$ olduğundan iki işaret de kabul edilir. Dolayısıyla $h(-23) = 3$ olur. (b) Kökler $[2, 1, 3]$ için $\tau = (-1 + \sqrt{-23})/4$, $[2, -1, 3]$ için $(1 + \sqrt{-23})/4 = -\bar\tau$ değerleridir. O zaman $e^{2\pi i(-\bar\tau)}$ değeri $q = e^{2\pi i\tau}$ değerinin eşleniğidir ve $c_n$ katsayıları gerçektir, dolayısıyla $j$'nin iki değeri eşleniktir. $[1, 1, 6]$ için $b = a$ olur ve $q$ gerçektir. (c) Toplam $-3\,493\,225.69997 + 2 \cdot 737.84998 = -3\,491\,750.00001$ olur ve gösterilen basamaklara kadar $-3\,491\,750$ ile uyuşur.
:::

::: solution exr:cmul-omega
(a) $[\omega]^2[\omega] = [\omega]^3 = 1 = [\deg[\omega]]$ olduğundan @thm:isog-dual teoreminin 1. maddesi gereğince $[\omega]^2$ dualdir. @eq:cmul-omega-relation gereğince bu değer $-1 - [\omega]$'ya eşittir. (b) @thm:isog-dual teoreminin 1, 4 ve 5. maddeleri gereğince $\deg(a + b[\omega])$ değeri $(a + b[\omega])(a + b[\omega]^2) = a^2 + ab([\omega] + [\omega]^2) + b^2[\omega]^3 = a^2 - ab + b^2$ olur. (c) $a^2 - ab + b^2 = 3$ denkleminin çözümleri $\pm(1, -1)$, $\pm(2, 1)$ ve $\pm(1, 2)$'dir. Bunlar $\pm(1 - [\omega])$, $\pm(2 + [\omega])$ ve $\pm(1 + 2[\omega])$ değerlerini verir. Burada $[\omega](1 - [\omega]) = 1 + 2[\omega]$ ve $[\omega]^2(1 - [\omega]) = -2 - [\omega]$ olur, dolayısıyla her biri altı tersinir elemandan bir $u$ için $u(1 - [\omega])$ biçimindedir. Bir tersinir eleman otomorfizmadır, dolayısıyla Kısım 10.1 gereğince $\ker u(1 - [\omega]) = \ker(1 - [\omega]) = \{O, (0, \pm1)\}$ olur.
:::

::: solution exr:cmul-a-thirteen
Kısım 10.6'daki gibi $A = 3$, $a_{13} = 6$ ve $\#E(\mathbb{F}_{13}) = 8$ bulunur. $x^3 - x$ değeri $x = 0, 1, 12$ için 0'dır. $x = 5$ için 3, $x = 8$ için 10'dur ve ikisi de karedir, çünkü $4^2 = 16 \equiv 3$ ve $6^2 = 36 \equiv 10$. Diğer sekiz $x$ için kare değildir. Dolayısıyla $E(\mathbb{F}_{13})$ kümesi $O$, $(0, 0)$, $(1, 0)$, $(12, 0)$, $(5, \pm4)$ ve $(8, \pm6)$ olmak üzere sekiz noktadan oluşur. Burada $i = 5$ olur, çünkü $5^2 = 25 \equiv -1$. Dolayısıyla $(5, \pm4)$ noktaları $(i, \pm(1 - i))$, $(8, \pm6)$ noktaları $(-i, \pm(1 + i))$ olur. İspat gereğince bu dört noktada $2P = (0, 0)$ olur, diğerleri $E[2]$ içindedir.
:::

::: solution exr:cmul-lattice-x3-plus-1
(a) $y^2 = x^3 + ax + b$ için $c_4 = -48a$ ve $c_6 = -864b$ olur. $a = 0$ ve $b = 1$ ile @thm:ctor-j-agree gereğince $g_2 = 0$ ve $g_3 = -864/216 = -4$ bulunur. (b) @eq:ell-scaling gereğince $g_2(\omega\Lambda) = \omega^{-4} \cdot 0 = 0$ ve $g_3(\omega\Lambda) = \omega^{-6}g_3(\Lambda) = g_3(\Lambda)$ olur. @thm:ctor-j-agree gereğince bu değişmezlere sahip tek bir kafes vardır, dolayısıyla $\omega\Lambda = \Lambda$ olur. (c) $\omega c \in \Lambda$ olduğundan $c(\mathbb{Z} + \mathbb{Z}\omega)$ kafesi $\Lambda$ içinde yer alır. $\mu \in \Lambda$ olsun ve $|\mu/c - \nu| \le 1/\sqrt3$ olacak şekilde $\nu \in \mathbb{Z}[\omega]$ seçelim. O zaman $\mu - \nu c \in \Lambda$ ve $|\mu - \nu c| \le |c|/\sqrt3 < |c|$ olur. $c$'nin seçimi gereğince $\mu = \nu c$ bulunur.
:::

::: solution exr:cmul-seven-isogeny
(a) $x_0^2 = (49 - 14\sqrt{-7} - 7)/4 = (21 - 7\sqrt{-7})/2$ ve $7x_0 = (-49 + 7\sqrt{-7})/2$ olur. Dolayısıyla $x_0^2 + 7x_0 + 14 = -14 + 14 = 0$ bulunur. Sonra $A = -21/2 + (3/2)\sqrt{-7}$ ve $B = (63 - 21\sqrt{-7})/2 - 35 = -7/2 - (21/2)\sqrt{-7}$ olur. (b) $A' = 21 - 3\sqrt{-7}$ olur. $A^2 = (189 - 63\sqrt{-7})/2$ ve $4B = -14 - 42\sqrt{-7}$ olduğundan $B' = 217/2 + (21/2)\sqrt{-7} = (7/2)(31 + 3\sqrt{-7})$ bulunur. (c) $A'^2 = 378 - 126\sqrt{-7}$ olur, dolayısıyla
$$ A'^2 - 3B' = \tfrac{105}{2}(1 - 3\sqrt{-7}) , \qquad A'^2 - 4B' = 16B = -56(1 + 3\sqrt{-7}) . $$
Sonra $(1 - 3\sqrt{-7})^3 = -188 + 180\sqrt{-7}$ ve $(31 + 3\sqrt{-7})^2(1 + 3\sqrt{-7}) = (898 + 186\sqrt{-7})(1 + 3\sqrt{-7}) = 16(-188 + 180\sqrt{-7})$ olur. Dolayısıyla ispattaki $j = 256(A'^2 - 3B')^3/(B'^2(A'^2 - 4B'))$ formülü şunu verir:
$$ j = \frac{256 \cdot 105^3/8}{(49/4) \cdot 16 \cdot (-56)} = -\frac{37044000}{10976} = -3375 . $$
:::

::: solution exr:cmul-compute
(a) `J` değeri $-262\,537\,412\,640\,768\,000.000\ldots$ döndürür ve ilk 40 ondalık basamağı 0'dır. Bu değer $-640\,320^3$'e eşittir. Sanal kısım yaklaşık $10^{-61}$'dir ve bir yuvarlama hatasıdır, çünkü $b = a$ olduğundan $q$ gerçektir. (b) Aralıkta 50 diskriminant vardır ve 50 çağrının tamamı 200 bitte başarılı olur, çıktı 400 bitteki ile aynıdır. En büyük derece $h(-95) = 8$'dir. En büyük katsayı $H_{-95}$'in sabit terimidir ve $107\,789\,694\,576\,540\,010\,002\,976\,771\,996\,177\,148\,681\,640\,625 \approx 1.08 \cdot 10^{44}$ olup 147 bittir. (c) $D = -95$ için `Hilbert` 128 bitte başarısız olur, 160 bitte başarılı olur.
:::

::: solution exr:cmul-reduced-unique-proof
(a) $|x| \ge |y|$ ise $f(x, y) \ge ax^2 - |b||x||y| + cy^2 \ge (a - |b|)x^2 + cy^2 \ge (a - |b| + c)y^2$ olur, çünkü $a \ge |b|$. $|y| \ge |x|$ durumu, $c \ge |b|$ kullanılarak aynı biçimde gösterilir.

(b) Aralarında asal $(x, y)$ için: $y = 0$ ise $x = \pm1$ ve $f = a$ olur. $x = 0$ ise $f = c \ge a$ olur. $xy \ne 0$ ise (a) gereğince $f \ge a - |b| + c \ge c \ge a$ olur. Dolayısıyla $a$ en küçük değerdir.

(c) $g$'nin sütunları $(p, r)$ ve $(q, s)$ olsun. O zaman $a' = f(p, r)$ ve $c' = f(q, s)$ olur ve $g$ aralarında asal çiftleri permüte eder. Dolayısıyla $f$ ve $f'$ burada aynı değerleri alır ve (b) gereğince $a' = a$ olur. $a < c$ olsun. (b) gereğince $a$ değeri yalnızca $\pm(1, 0)$ noktasında alınır, dolayısıyla $(p, r) = \pm(1, 0)$ olur. O zaman $g = \pm\begin{pmatrix} 1 & q \\ 0 & 1 \end{pmatrix}$ olur ve $f'$ formunun orta katsayısı $b' = b + 2aq$ olur. $b$ ve $b'$ ikisi de $(-a, a]$ içinde yer alır, dolayısıyla $|2aq| < 2a$, $q = 0$ ve $f' = f$ bulunur. $a' < c'$ ise $f = f' \circ g^{-1}$ için aynı argüman $f = f'$ verir. Aksi hâlde $a = c$ ve $a' = c'$ olur. O zaman $b^2 = D + 4a^2 = b'^2$ olur ve @def:cmul-reduced gereğince $b, b' \ge 0$ olduğundan yine $f' = f$ bulunur.
:::

::: solution exr:cmul-orders-proof
$\alpha = x + y\sqrt{-d}$ olsun ve $\operatorname{Tr}\alpha = 2x \in \mathbb{Z}$, $N(\alpha) = x^2 + dy^2 \in \mathbb{Z}$ olsun. $u = 2x$ diyelim. O zaman $4dy^2 = 4N(\alpha) - u^2 \in \mathbb{Z}$ olur. $y = r/s$ en sade biçimde ise $s^2 \mid 4d$ olur ve $d$ karesiz olduğundan $s \mid 2$ bulunur. Dolayısıyla bir $v \in \mathbb{Z}$ için $y = v/2$ olur ve $u^2 + dv^2 \equiv 0 \pmod 4$ olur. Kareler $\pmod 4$ için 0 ya da 1'dir.

$d \equiv 1 \pmod 4$ ise $u^2 + v^2 \equiv 0$ olması $u$ ve $v$'nin çift sayı olmasını gerektirir. $d \equiv 2 \pmod 4$ ise $u$ çift sayıdır, sonra $2v^2 \equiv 0 \pmod 4$ olur, dolayısıyla $v$ çift sayıdır. İki durumda da $-d \equiv 2, 3 \pmod 4$ ve $\alpha \in \mathbb{Z}[\sqrt{-d}]$ olur. $d \equiv 3 \pmod 4$ ise $u^2 - v^2 \equiv 0$ olur, dolayısıyla $u \equiv v \pmod 2$ ve $\alpha = (u - v)/2 + v(1 + \sqrt{-d})/2$ olur. Tersine, $\sqrt{-d}$ elemanının izi 0, normu $d$'dir ve $d \equiv 3 \pmod 4$ iken $(1 + \sqrt{-d})/2$ elemanının izi 1, normu $(1 + d)/4 \in \mathbb{Z}$'dir. Her $\beta$ üreteci $\beta^2 = \operatorname{Tr}(\beta)\beta - N(\beta)$ eşitliğini sağlar, dolayısıyla $\mathbb{Z} + \mathbb{Z}\beta$ çarpma altında kapalıdır. Elemanlarının toplamları ve çarpımları yine tam sayı izine ve normuna sahiptir. Dolayısıyla $\mathcal{O}_K = \mathbb{Z} + \mathbb{Z}\beta$ bir düzendir. @eq:cmul-disc gereğince diskriminantı $(2\sqrt{-d})^2 = -4d$ ya da $(\sqrt{-d})^2 = -d$ olur.
:::

::: solution exr:cmul-gaussian-factor
(a) $(1 + [i])(0, 0) = (0, 0) + (0, 0) = O$ olur. $\deg(1 + [i]) = 2$ olduğundan @thm:isog-kernel-degree gereğince çekirdeğinde en çok 2 nokta vardır, dolayısıyla çekirdek $\{O, (0, 0)\}$ olur. (b) $P \in \ker(2 + 2[i])$ olur ancak ve ancak $2P \in \ker(1 + [i])$ ise; bu koşul $H$'yi tanımlar. $\#H = 8 = \deg(2 + 2[i])$ olduğundan dönüşüm @thm:isog-kernel-degree gereğince ayrılabilirdir. (c) $H \subseteq E(\mathbb{F}_p) = \ker(1 - \varphi)$ ve $1 - \varphi \neq 0$ olur. @lem:isog-factor gereğince $\lambda \in \operatorname{End}(E) = \mathbb{Z}[[i]]$ için $1 - \varphi = \lambda(2 + 2[i])$ olur. $\lambda = u + v[i]$ yazalım. O zaman $\varphi = 1 - (2u - 2v) - (2u + 2v)[i]$ olur, dolayısıyla $A = 1 - 2u + 2v$ tek sayıdır, $B = -2u - 2v$ çift sayıdır ve $A + B = 1 - 4u \equiv 1 \pmod 4$ olur.
:::

::: solution exr:cmul-real-boundary
(a) $\lambda \neq 0$ üzerinden alınan $g_2 = 60\sum\lambda^{-4}$ ve $g_3 = 140\sum\lambda^{-6}$ serileri, $\bar{\Lambda} = \{\bar\lambda : \lambda \in \Lambda\}$ üzerinde eşlenik değerler verir. Dolayısıyla @eq:ell-j gereğince $j(\bar\Lambda) = \overline{j(\Lambda)}$ olur. $\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\bar\tau = \Lambda_{-\bar\tau}$ olduğundan $j(-\bar\tau) = \overline{j(\tau)}$ bulunur. (b) $j(-\bar\tau) = j(\tau)$ olduğunu göstermek yeterlidir. Sanal eksen üzerinde $-\bar\tau = \tau$ olur. $\operatorname{Re}\tau = \mp1/2$ kenarlarında $-\bar\tau = \tau \pm 1$ olur. Yay üzerinde $\bar\tau = 1/\tau$ olur, dolayısıyla $-\bar\tau = -1/\tau = S\tau$ olur. Her durumda $-\bar\tau$, $\tau$'ya denktir. (c) $j(\tau)$ gerçekse $j(-\bar\tau) = j(\tau)$ olur, dolayısıyla @thm:ell-uniformization gereğince bir $g$ için $-\bar\tau = g\tau$ olur. İki nokta da $F$ içinde yer alır. Eşitlerse $\tau$ sanal eksen üzerindedir. Aksi hâlde @prop:ell-fundamental-domain önermesinin ikinci iddiası gereğince $\tau$, $F$'nin sınırı üzerindedir.
:::

::: solution exr:cmul-eisenstein-proof
(a) 12 nokta, $2P \in \ker(1 - [\omega])$ koşulunu sağlayan $P$ noktalarıdır, yani $\ker 2(1 - [\omega])$ kümesidir. Derecesi $4 \cdot 3 = 12$'dir ve çekirdek noktalarının sayısına eşittir, dolayısıyla @thm:isog-kernel-degree gereğince ayrılabilirdir. (b) Çekirdek $E(\mathbb{F}_p) = \ker(1 - \varphi)$ içinde yer alır. @lem:isog-factor gereğince $\lambda \in \operatorname{End}(E) = \mathbb{Z}[[\omega]]$ için $1 - \varphi = 2(1 - [\omega])\lambda$ olur. (c) O zaman $1 - \varphi = (1 - a) - b[\omega]$ ifadesi 2'ye bölünür, dolayısıyla $a$ tek sayı, $b$ çift sayıdır. İfade ayrıca $1 - \omega$'ya bölünür. $\omega \equiv 1 \pmod{1 - \omega}$ olduğundan $1 - a - b$ tam sayısı $1 - \omega$'ya bölünür. Normları alınca $3 \mid (1 - a - b)^2$ olur, dolayısıyla $a + b \equiv 1 \pmod 3$ bulunur.
:::

::: solution exr:cmul-gauss1801
(a) Gauss'un $ax^2 + 2bxy + cy^2$ formu bizim $[a, 2b, c]$ formumuzdur ve diskriminantı $4b^2 - 4ac = 4(b^2 - ac) = -4n$'dir. $\gcd(a, 2b, c) = 1$ koşulu bizim ilkellik koşulumuzdur. (b) $B^2 - 4ac = -4n$ ise $B^2 \equiv 0 \pmod 4$ olur, dolayısıyla $B$ çift sayıdır. Denklik her iki durumda da $\mathrm{SL}_2(\mathbb{Z})$ ile tanımlanır, dolayısıyla sınıf sayıları uyuşur. (c) @eq:cmul-class-one-list listesindeki $D = -4n$ değerleri $-4, -8, -12, -16, -28$'dir, dolayısıyla $n = 1, 2, 3, 4, 7$ ve formlar $x^2 + ny^2$ olur. Liste $|D| \le 400$ aralığını kapsar. Gauss ayrıca, kendi gösteriminde $\gcd(a, b, c) = 1$ olan ama $\gcd(a, 2b, c) = 2$ olan $2x^2 + 2xy + 2y^2$ gibi formları da saymıştır. Bizim sayımız bu formları dışarıda bırakır.
:::

::: solution exr:cmul-heegner1952
(a) $0 \le x \le k - 2$ için $m = x^2 + x + k$ bileşik olsun ve $\ell$ onun en küçük asal çarpanı olsun. O zaman $\ell^2 \le m \le k^2 - 2k + 2 < k^2$ olur, dolayısıyla $\ell \le k - 1$. $f = [\ell, 2x + 1, m/\ell]$ formunun diskriminantı $(2x + 1)^2 - 4m = 1 - 4k = -p$'dir. Üç katsayıyı da bölen bir asalın karesi $p$'yi bölerdi, dolayısıyla $f$ ilkeldir ve $f(1, 0) = \ell$ olur. $[1, 1, k]$ formu için $x^2 + xy + ky^2 = (x + y/2)^2 + (k - 1/4)y^2$ olur. Değerleri $y = 0$ iken karedir, aksi hâlde en az $k - 1/4$'tür. Dolayısıyla asal değer $\ell$'yi almaz. Denk formlar aynı değerleri alır, dolayısıyla $h(-p) \ge 2$ olur.

(b) $h(-p) > 1$ ise $a \ge 2$ olan indirgenmiş bir $[a, b, c]$ formu vardır, çünkü $a = 1$ olması $[1, 1, k]$ formunu gerektirir. Burada $b$ tek sayıdır, $x = (|b| - 1)/2$ alalım. O zaman $4(x^2 + x + k) = b^2 + p = 4ac$ olur ve $c \ge a \ge 2$ olduğundan $x^2 + x + k = ac$ bileşiktir. Ayrıca $3a^2 \le p$ olduğundan ve burada $p \ge 11$ olduğundan $x \le (a - 1)/2 \le k - 2$ bulunur.

(c) @thm:cmul-class-one ve @eq:cmul-class-one-list gereğince $h(-p) = 1$ yalnızca $p = 7, 11, 19, 43, 67, 163$ asalları için geçerlidir, dolayısıyla $k = 2, 3, 5, 11, 17, 41$ olur. $k = 41$ için $x = 0$'dan $39$'a kadar değerler $41, 43, 47, 53, \dots, 1601$ olarak gider ve hepsi asaldır. $x = 40$ için değer $41^2$'dir.
:::
