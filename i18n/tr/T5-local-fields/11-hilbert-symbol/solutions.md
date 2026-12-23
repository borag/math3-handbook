---
title: "Çözümler"
source: content/T5-local-fields/11-hilbert-symbol/solutions.md
source_hash: "1926b38a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lqfm-opening
1. Örneğin $(1, 3, 1)$, çünkü $1 + 9 = 10 \equiv 3 \pmod 7$'dir. $x$ ve $y$'nin ikisi de birimdir, dolayısıyla herhangi birini düzeltebiliriz. $y = 3$ ve $z = 1$'i olduğu gibi bırakırsak $x^2 = -6 \equiv 1 \pmod 7$'nin $\mathbb{Z}_7$'de bir kökü vardır.
2. $(x, y, z)$, $\mathbb{Z}_3$'te bir ilkel sıfır olsun. O zaman $x^2 + y^2 \equiv 0 \pmod 3$'tür, dolayısıyla $3$, $x$'i ve $y$'yi böler ve $9$, $3z^2$'yi böler. Demek ki $3 \mid z$'dir, bu ise bir çelişkidir. $p = 2$ için $y = 2$ ve $z = 1$ alın. O zaman $x^2 = -3 - 4 = -7$'nin bir çözümü vardır.
3. Metinde $p > 3$ için yapılan akıl yürütme, $p$, $2 \cdot 15$'i bölmüyorsa işler. Demek ki yalnızca $2$, $3$ ve $5$ kötü olabilir. $3$ asalı, $3z^2$ için olan ispatın aynısıyla, kötüdür. $5$ asalı kötü değildir, çünkü $-1$, $\mathbb{Q}_5$'te bir karedir ve bu, $z = 0$ olan bir sıfır verir. $\mathbb{R}$ üzerinde bir sıfır vardır. Kötü yerlerin sayısı çift sayıdır, dolayısıyla $2$ kötüdür.
:::

::: answer chk:lqfm-forms
1. $\langle 1, 1, -1 \rangle$ formu her cisim üzerinde $\langle 1, -1 \rangle \cong H$'yi içerir. Rankı $3$'tür, dolayısıyla iki durumda da indeks $1$'dir. $\langle 1, 2, 3 \rangle$ formu $\mathbb{R}$ üzerinde pozitiftir, dolayısıyla indeks $0$'dır. $\mathbb{Q}_5$ üzerinde $(1, 1, \sqrt{-1})$ sıfırı vardır ve indeks $1$'dir.
2. $n_0 \geq 0$, $Q_0$'ın rankı olmak üzere $Q \cong H^m \perp Q_0$'ın rankı $2m + n_0 = n$'dir. $d(H) = -1$ olduğundan $d(Q) = (-1)^m d(Q_0)$ elde ederiz.
3. İlk iki form denktir, çünkü $\langle 2, 3 \rangle$, $2 + 3 = 5$'i temsil eder ve diskriminantı kareler modülünde $6 = 5 \cdot 30$'dur. $\langle 2, 3 \rangle$ formu $1$'i temsil etmez: $2x^2 + 3y^2 = z^2$'nin $\mathbb{Z}_3$'teki bir ilkel sıfırı için $2x^2 \equiv z^2 \pmod 3$'tür. Demek ki $3$, $x$ ve $z$'yi, sonra $y$'yi de böler. Demek ki form $\langle 1, 6 \rangle$'ya denk değildir.
:::

::: answer chk:lqfm-unimodular
1. $-2$'nin bir kare olup olmadığını soruyoruz. $3$ modülünde $1$'dir: evet. $5$ modülünde $3$'tür: hayır. $7$ modülünde $5$'tir: hayır. $11$ modülünde $9$'dur: evet.
2. $\langle 1, 1, 5 \rangle$ izotroptur, çünkü $-1$, $5$ modülünde bir karedir. $\langle 1, 2, 5 \rangle$ için kısımlar $\langle 1, 2 \rangle$ ve $\langle 1 \rangle$'dir ve $-2 \equiv 3$ bir kare değildir. Demek ki anizotroptur. $\langle 1, 2, 5, 5 \rangle$ için ikinci kısım olan $\langle 1, 1 \rangle$ izotroptur, dolayısıyla form izotroptur.
3. Form ancak ve ancak $\langle 1, 1, -c \rangle$ izotropsa $c$'yi temsil eder. $-1$ sayısı $7$ modülünde bir kare değildir, dolayısıyla $\langle 1, 1 \rangle$, $\mathbb{F}_7$ üzerinde anizotroptur. $v_7(c)$ çift sayıysa, kare çarpanlar farkıyla, rankı $3$ olan bir birim formumuz vardır ve o izotroptur. $v_7(c)$ tek sayıysa kısımların rankları $2$ ve $1$'dir ve kısımlar anizotroptur. Demek ki cevap şudur: değerlemesi çift sayı olan bütün $c$'ler.
:::

::: answer chk:lqfm-symbol
1. $c \neq 0$ ile $a + b = c^2$ ise $(1, 1, c)$ bir çözümdür. Toplamlar $2 + 7 = 9$, $-3 + 7 = 4$ ve $5 - 1 = 4$'tür. Demek ki üç sembol de $1$'dir.
2. $N_3 = \{1, 5, 6, 14\}$, $3$'ü ve $7$'yi içermez. Demek ki $(3, 3) = -1$ ve $(3, 7) = -1$'dir. @eq:lqfm-rules gereğince $(6, 6) = (6, -1) = (6, 7) = (2, 7)(3, 7)$'dir. $7 \in N_2$ olduğundan bu $1 \cdot (-1) = -1$'dir.
3. $a = 1$ için bütün $b$ sınıfları, öteki her sınıf için bunların yarısı iyidir. $N = 4$ ile bu, $16$ çiftten $4 + 3 \cdot 2 = 10$'udur. $\mathbb{Q}_2$ için $64$ çiftten $8 + 7 \cdot 4 = 36$'sıdır.
:::

::: answer chk:lqfm-formulas
1. $\mathbb{Q}_2$ üzerinde: $(2, 5) = (-1)^{o(5)} = -1$'dir. $u = 3$ ve $w = 5$ ile $(6, 10)$ için üs $0 + o(5) + o(3) = 2$'dir, dolayısıyla sembol $1$'dir. Ayrıca $(-1, 15) = -1$'dir, çünkü iki birim de $4$ modülünde $3$'tür. $\mathbb{Q}_3$ üzerinde: $(2, 5) = 1$, $(6, 10) = \left(\frac{10}3\right) = 1$ ve $(-1, 15) = \left(\frac{-1}3\right) = -1$'dir. $\mathbb{Q}_5$ üzerinde: $(2, 5) = \left(\frac25\right) = -1$, $(6, 10) = \left(\frac65\right) = 1$ ve $(-1, 15) = \left(\frac{-1}5\right) = 1$'dir.
2. $(p, p)_p = (p, -1)_p = \left(\frac{-1}p\right)$, ancak ve ancak $p \equiv 1 \pmod 4$ için $1$'dir. Ayrıca $(p, p)_2 = (-1)^{e(p)}$'dir ve bu aynı işarettir.
3. $c = -5$ ile @eq:lqfm-ternary gereğince işaretler $(5, 10)_v$'dir. $\infty$ için $1$'dir. $2$'de, $5 = 5$ ve $10 = 2 \cdot 5$ ile, $(-1)^{o(5)} = -1$'dir. $5$'te $\left(\frac{-1}5\right)\left(\frac25\right) = -1$'dir. Demek ki kötü yerler $2$ ve $5$'tir.
:::

::: answer chk:lqfm-hasse
1. Diskriminant $105$'tir. $\mathbb{Q}_2$ üzerinde $105 \equiv 1 \pmod 8$'dir, dolayısıyla $d = 1$'dir. Semboller $(3, 7) = -1$ ve bunun dışında $1$'dir, dolayısıyla $\varepsilon = -1$'dir. $\mathbb{Q}_3$ üzerinde $35 \equiv -1$ ile $105 = 3 \cdot 35$'tir, dolayısıyla $d = -3$'tür. Burada $(3, 5) = -1$, $(3, 7) = 1$ ve $\varepsilon = -1$'dir. $\mathbb{Q}_5$ üzerinde $105 = 5 \cdot 21$'dir, dolayısıyla $d = 5$'tir. Burada $(3, 5) = -1$ ve $(5, 7) = -1$'dir, dolayısıyla $\varepsilon = 1$'dir.
2. $H^m = \langle 1, \dots, 1, -1, \dots, -1 \rangle$ için $\varepsilon = (-1, -1)^{m(m - 1)/2}$'dir. $\mathbb{Q}_2$ üzerinde bu $1, -1, -1, 1$'dir.
3. Tek sayı olan $n$ için kareler modülünde $d(cQ) = c^nd(Q) = c\,d(Q)$'dur. Bu, ancak ve ancak $c = d(Q)$ sınıfı için $1$'dir.
:::

::: answer chk:lqfm-classification
1. $\langle 1, 1, 7 \rangle$ için $d = -1$ ve $\varepsilon = 1 = (-1, 1)$'dir: evet. $\langle 3, 3, 3 \rangle$ için $d = 3$, $\varepsilon = (3, 3)^3 = -1$ ve $(-1, -3) = (7, 5) = 1$'dir: hayır. $\langle 1, 1, 1, 5 \rangle$ için $d = 5 \neq 1$'dir: evet. $\langle 1, 1, 2, 2 \rangle$ için $d = 1$ ve $\varepsilon = (2, 2) = 1 \neq (-1, -1)$'dir: hayır.
2. İkisinin de $d$'si $6$'dır. Değişmezler $\varepsilon = (2, 3)$ ve $\varepsilon = 1$'dir. $(2, 3)_2 = (2, 3)_3 = -1$ ve $(2, 3)_5 = 1$ olduğundan formlar yalnızca $\mathbb{Q}_5$ üzerinde denktir.
3. Burada $d = 1$ ve $\varepsilon = (3, 3) = -1$'dir, ama $(-1, -1) = 1$'dir. Demek ki form anizotroptur ve eksik olan sınıf $-d = -1$'dir.
:::

::: answer chk:lqfm-quaternion
1. @ex:lqfm-three-minus-one gereğince $v = 2$ ve $v = 3$ için.
2. $N(2 + i + 3j) = 4 - 5 - 18 = -19$'dur, dolayısıyla düzey $0$'dır. $N(3 + i + 2j) = 9 - 5 - 8 = -4$'tür, dolayısıyla düzey $2$'dir.
3. Norm, rankı $4$ olan bir formdur. @cor:lqfm-values gereğince her $c \in K^\times$'i temsil eder.
:::

::: answer chk:lqfm-computing
1. $p = 3$'te $\alpha = 4$ ve $\beta = 2$'dir. İkisi de çift sayıdır, dolayısıyla hiçbir Legendre sembolü gerekmez ve değer $1$'dir. $p = 5$'te $\alpha = 0$ ve $\beta = 1$'dir. Bir sembol gerekir: $\left(\frac{1134}5\right) = \left(\frac45\right) = 1$. $p = 7$'de $\alpha = 1$ ve $\beta = 0$'dır. Bir sembol gerekir: $\left(\frac{45}7\right) = \left(\frac37\right) = -1$.
2. $y = 0$ ve $z = 1$ ile $x^2 = -3 \equiv 4 \pmod 7$ gerekir. $x = 2$ ile başlıyor ve $x = 2 + 7t$ koyuyoruz. $49$ modülünde bu $4 + 28t \equiv -3$ verir, dolayısıyla $4t \equiv -1 \pmod 7$ ve $t = 5$'tir. Sıfır, $49$ modülünde $(37, 0, 1)$'dir. Gerçekten $37^2 + 3 = 1372 = 28 \cdot 49$'dur.
3. $(1, 1)$ vektörü için $2 + 6 = 8 \equiv 0 \pmod 8$'dir ve iki koordinat da birimdir. Ama $\langle 2, 6 \rangle$ anizotroptur, çünkü $-12$, kare çarpanlar farkıyla $-3$'tür ve $-3 \equiv 5 \pmod 8$, $\mathbb{Q}_2$'de bir kare değildir.
:::

## Alıştırmalar

::: solution exr:lqfm-six-fifteen
Yalnızca $2$, $3$, $5$ ve $\infty$, $-1$ verebilir. İki sayı da pozitiftir, dolayısıyla $(6, 15)_\infty = 1$'dir. $2$'de $6 = 2 \cdot 3$'tür ve $15$ bir birimdir. Üs $e(3)e(15) + o(15) = 1 + 0$'dır, dolayısıyla işaret $-1$'dir. $3$'te $6 = 3 \cdot 2$ ve $15 = 3 \cdot 5$'tir. İşaret $(-1)^1\left(\frac23\right)\left(\frac53\right) = -(-1)(-1) = -1$'dir. $5$'te işaret $\left(\frac65\right) = 1$'dir. Demek ki iki işaret, $2$'deki ve $3$'teki, $-1$'dir.
:::

::: solution exr:lqfm-two-three-five
Birinci denklemin $(1, 1, 1)$ rasyonel sıfırı vardır. Demek ki her cisim üzerinde bir sıfırı vardır.

$2x^2 + 3y^2 = z^2$ için işaret $(2, 3)_v$'dir. $2$'de $(-1)^{o(3)} = -1$'dir. $3$'te $\left(\frac23\right) = -1$'dir. $5$'te iki sayı da birimdir ve işaret $1$'dir. Demek ki bu denklemin $\mathbb{Q}_5$ üzerinde bir sıfırı vardır, $\mathbb{Q}_2$ ve $\mathbb{Q}_3$ üzerinde ise hiç yoktur.
:::

::: solution exr:lqfm-invariants-three
$d = 6$ ve $\varepsilon = (1, 2)(1, 3)(2, 3) = \left(\frac23\right) = -1$'dir. Bir sıfır için koşul $\varepsilon = (-1, -6)$'dır. Bu sembol $\left(\frac{-1}3\right) = -1$'dir. Demek ki form izotroptur. Bunu doğrudan da görebiliriz: $-2 \equiv 1 \pmod 3$ bir karedir ve $(\sqrt{-2}, 1, 0)$ bir sıfırdır.
:::

::: solution exr:lqfm-steinberg
$z^2 = ax^2 - ay^2$ için $(x, y, z) = (1, 1, 0)$ alıyoruz. $z^2 = ax^2 + (1 - a)y^2$ için $(1, 1, 1)$ alıyoruz.

$s = a + b \neq 0$ olsun. O zaman $\frac as + \frac bs = 1$'dir, dolayısıyla $1 = \left( \frac as, \frac bs \right)$'dir. Kareler modülünde $\frac1s$, $s$'dir. Demek ki $(s, s) = (s, -1)$ olduğundan $1 = (as, bs) = (a, b)(s, ab)(s, s) = (a, b)(s, -ab)$'dir. Bu, iddiadır.
:::

::: solution exr:lqfm-forms-five
@prop:lqfm-finite gereğince $d = 1$ ve $d = 2$ olan iki sınıf vardır. Bunlar $\langle 1, 1 \rangle$ ve $\langle 1, 2 \rangle$'dir.

$-1 = 2^2$ olduğundan birinci form $H = xy$'ye denktir. $xy = 0$ denkleminin $9$ çözümü, her $c \neq 0$ için $xy = c$'nin $4$ çözümü vardır. Kontrol: $9 + 4 \cdot 4 = 25$.

İkinci form için $-2 = 3$ bir kare değildir, dolayısıyla form yalnızca $(0, 0)$'da $0$'dır. Form $x^2 - 3y^2$, yani $25$ elemanlı cisimden normdur. Norm, @prop:lqfm-finite gereğince, sıfırdan farklı $24$ elemandan $\mathbb{F}_5^\times$'in üzerine bir homomorfizmadır. Demek ki her $c \neq 0$ için $6$ çözüm vardır. Kontrol: $1 + 4 \cdot 6 = 25$.
:::

::: solution exr:lqfm-two-squares
$\langle 1, 1 \rangle$, $a$ sayısını ancak ve ancak $\langle a, a \rangle$, $1$'i temsil ediyorsa, yani $(a, a) = (a, -1) = 1$ ise temsil eder.

- $p \equiv 1 \pmod 4$: $-1$ sayısı bir karedir, dolayısıyla bütün $a \in \mathbb{Q}_p^\times$ iki karenin toplamıdır.
- $p \equiv 3 \pmod 4$: $(a, -1) = (-1)^{v_p(a)}$'dır. Demek ki $a$, ancak ve ancak $v_p(a)$ çift sayıysa iki karenin toplamıdır.
- $p = 2$: $a = 2^mu$ için $(a, -1) = (-1)^{e(u) + m\,o(-1)} = (-1)^{e(u)}$'dur. Demek ki koşul $u \equiv 1 \pmod 4$'tür.
:::

::: solution exr:lqfm-real
1. $\mathbb{C}$ üzerinde her $b$ bir karedir, dolayısıyla her zaman $(a, b) = 1$'dir. Teorem geçerlidir, çünkü her $a$ bir karedir. $\mathbb{R}$ üzerinde $a > 0$ ya da $b > 0$ ise $z^2 = ax^2 + by^2$ denkleminin bir sıfırı vardır: $(1, 0, \sqrt a)$ ya da $(0, 1, \sqrt b)$ alın. İkisi de negatifse hiç yoktur. Demek ki ancak ve ancak $a, b < 0$ için $(a, b) = -1$'dir. Bu çift çarpımsaldır. $a < 0$ için pozitif sayıların $N_a$ grubunun indeksi $2$'dir. Demek ki teorem $\mathbb{R}$ için de geçerlidir.
2. Önemli olan, iki negatif elemandan oluşan çiftlerdir, dolayısıyla $\varepsilon = (-1)^{s(s - 1)/2}$'dir. Ayrıca $d = (-1)^s$'dir. $s \equiv 0, 1, 2, 3 \pmod 4$ için $(d, \varepsilon)$ çifti $(1, 1)$, $(-1, 1)$, $(1, -1)$, $(-1, -1)$'dir. Demek ki bu çift, $s$'yi $4$ modülünde belirler. $0 \leq s \leq n$ olduğundan üç değişmez, ancak ve ancak $n \leq 3$ için sınıfı belirler. $n = 4$ için $s = 0$ ve $s = 4$ değerlerinin değişmezleri aynıdır.
:::

::: solution exr:lqfm-infinitely-many
$n = 2$ için @prop:lqfm-isotropic gereğince $Q \cong H$'dir. $xy$'nin sıfırları $(1, 0)$'ın ve $(0, 1)$'in katlarıdır.

$n \geq 3$ için $Q \cong H \perp Q'$'dür; burada $Q'$'nün rankı $n - 2 \geq 1$'dir ve $Q'$ dejenere değildir. Demek ki $c = Q'(w) \neq 0$ olan bir $w$ vardır. $t \in K^\times$ için $\left( t, -\frac ct, w \right)$ vektörü bir sıfırdır. Bu vektörlerden $t$'leri farklı olan ikisi birbirinin katı değildir, çünkü son kısımları aynı $w \neq 0$'dır. $K$ sonsuz olduğundan bunlardan sonsuz sayıda vardır.
:::

::: solution exr:lqfm-ones-threes
İki formun da rankı $2$'dir ve $d = 1$'dir. Hasse değişmezleri $1$ ve $(3, 3) = (3, -1)$'dir. @ex:lqfm-three-minus-one gereğince ikincisi $p = 2$ ve $p = 3$ için $-1$, öteki bütün $p$'ler için $1$'dir. Demek ki formlar ancak ve ancak $p \neq 2, 3$ için denktir.
:::

::: solution exr:lqfm-quaternary-three
$Q = \langle 1, 1, 3, 3 \rangle$ alın. $\mathbb{Z}_3^4$'te ilkel bir vektör ile $x^2 + y^2 + 3(z^2 + w^2) = 0$ olsun. O zaman $x^2 + y^2 \equiv 0 \pmod 3$'tür. $-1$, $3$ modülünde bir kare olmadığından $x$ ve $y$'nin ikisi de $3$'e bölünür. Demek ki $z^2 + w^2 \equiv 0 \pmod 3$'tür ve $z$ ve $w$ da $3$'e bölünür, bu ise bir çelişkidir.

Burada $d = 9 = 1$'dir. Yalnızca $(3, 3) = -1$ sembolü $1$ değildir, dolayısıyla $\varepsilon = -1$'dir. Ama $\mathbb{Q}_3$ üzerinde $(-1, -1) = 1$'dir. Demek ki, teoremin istediği gibi, $\varepsilon \neq (-1, -1)$'dir.
:::

::: solution exr:lqfm-cancellation-integers
1. $Q = x^2 + y^2 - z^2$ ve çift doğrusal formu $B$ olsun. $e = (1, 0, 1)$, $f = (0, 1, -1)$ ve $g = (1, -1, 1)$ alın. O zaman $Q(e) = Q(f) = 0$ ve $Q(g) = 1$'dir. Ayrıca $B(e, f) = 1$ ve $B(e, g) = B(f, g) = 0$'dır. Demek ki $Q(xe + yf + zg) = 2xy + z^2$'dir. Satırları $e, f, g$ olan matrisin determinantı $-1$'dir.
2. $2xy$'nin tam sayılardaki bütün değerleri çift sayıdır, ama $x^2 - y^2$'nin $(1, 0)$'daki değeri $1$'dir. $\mathbb{Z}$ üzerinde denk formların değerleri aynıdır.
3. Değişkenlerin yerini değiştirerek $x^2 + y^2 - z^2 \cong (x^2 - y^2) \perp z^2$ elde ederiz. Demek ki $2xy \perp \langle 1 \rangle$ ve $(x^2 - y^2) \perp \langle 1 \rangle$ denktir, ama $\langle 1 \rangle$'i sadeleştiremeyiz.
:::

::: solution exr:lqfm-gaussian
1. Uzayın boyutu $2 + 2 = 4$'tür, dolayısıyla dört sınıfın bağımsız olduğunu göstermek yeterlidir. Üsleri $0$ ya da $1$ olan $s = 5^ai^b\eta^c\pi^d$'nin bir kare olduğunu varsayın. Bir karenin değerlemesi çift sayıdır, dolayısıyla $d = 0$'dır. Bir karenin normu $\mathbb{Q}_2$'de bir karedir. $5$, $i$ ve $\eta$'nın normları $25$, $1$ ve $9 + 4 = 13$'tür. $13 \equiv 5 \pmod 8$ bir kare olmadığından $c = 0$'dır. Şimdi $x, y \in \mathbb{Q}_2$ ile $(x + yi)^2 = x^2 - y^2 + 2xyi$ olsun. Bu $5$ ise $xy = 0$'dır ve $5$ ya da $-5$, $\mathbb{Q}_2$'de bir karedir, bu ise yanlıştır. Bu $i$ ya da $5i$ ise $x = \pm y$ ve $2x^2 = \pm1$ ya da $2x^2 = \pm5$'tir. Sol tarafın değerlemesi tek sayıdır ve sağ taraf bir birimdir. Demek ki $a = b = 0$'dır.
2. $K/\mathbb{Q}_2$ dallanmış olduğundan $K$'nin kalan sınıfı cismi $\mathbb{F}_2$'dir. $\mathbb{Q}_2(\sqrt5)$ cismi, $\mathbb{F}_2$'de hiçbir kökü olmayan $x^2 + x + 1$'in bir $\zeta$ kökünü içerir. Demek ki $K(\sqrt5) = K(\zeta)$, $K$'nin dallanmamış kuadratik genişlemesidir. @prop:lunr-norm-units gereğince normları, değerlemesi çift sayı olan elemanlardır ve $(5, b) = (-1)^{v_K(b)}$'dir. Sonra, $-1 = i^2$ bir kare olduğundan $(a, a) = (a, -1) = 1$'dir.
3. Bir $x, y$ için $ax^2 + by^2 = 1$ ise $(a, b) = 1$ olduğunu kullanıyoruz. $\pi = 1 - i^3$'ten $i \cdot i^2 + \pi \cdot 1^2 = 1$ elde ederiz, dolayısıyla $(i, \pi) = 1$'dir. $\pi^2 = 2i$'den $i\pi^3 = -2\pi = -2 - 2i$ elde ederiz, dolayısıyla gerçekten $\eta = 1 - i\pi^3$'tür. O zaman $i\pi \cdot \pi^2 + \eta \cdot 1^2 = 1$ ve $(i\pi, \eta) = 1$'dir. Dolayısıyla $(i, \eta) = (\pi, \eta)$'dır. Şimdi $i$ bir kare değildir, dolayısıyla $(i, b) = -1$ olan bir $b$ sınıfı vardır. Ama $(i, 5) = (i, i) = (i, \pi) = 1$'dir. Demek ki $(i, \eta) = -1$'dir ve $(\pi, \eta) = -1$ de geçerlidir.

| Sembol | $5$ ile | $i$ ile | $\eta$ ile | $\pi$ ile |
| --- | --- | --- | --- | --- |
| $5$'in satırı | $1$ | $1$ | $1$ | $-1$ |
| $i$'nin satırı | $1$ | $1$ | $-1$ | $1$ |
| $\eta$'nın satırı | $1$ | $-1$ | $1$ | $-1$ |
| $\pi$'nin satırı | $-1$ | $1$ | $-1$ | $1$ |
:::

::: solution exr:lqfm-nine-variables
$Q_1$ ve $Q_2$'yi $t$'nin bir kuvvetiyle, bütün katsayılar $\mathcal{O} = \mathbb{F}_q[[t]]$'de olacak biçimde çarpıyoruz. @prop:lhen-compactness önermesinin 2. maddesi gereğince her $r \geq 1$ için $t^r$ modülünde ilkel bir ortak sıfır bulmak yeterlidir.

$r$'yi sabit tutun. $t^r$ modülünde katsayıları, derecesi en çok $r - 1$ olan polinomlar olarak alabiliriz. $x_i = \sum_{j < m}x_{ij}t^j$ ve $x_{ij} \in \mathbb{F}_q$ olan bir sıfır arıyoruz. Bunlar $9m$ bilinmeyendir. $Q_1(x)$ değeri, $t$'nin derecesi en çok $2(m - 1) + r - 1$ olan bir polinomudur. Onun $2m + r - 2$ katsayısı, $x_{ij}$'lerin kuadratik formlarıdır ya da sıfırdır. Aynısı $Q_2$ için de geçerlidir. Bütün derecelerin toplamı en çok $2 \cdot 2 \cdot (2m + r - 2) = 8m + 4r - 8$'dir. $m > 4r - 8$ ise bu, $9m$'den küçüktür. Böyle bir $m \geq 1$ için teorem, koordinatları polinomlar olan ortak bir $x \neq 0$ sıfırı verir.

$x$'i, $t$'nin bütün koordinatları bölen en büyük kuvvetine bölüyoruz. Sonuç, $Q_1$ ve $Q_2$'nin $t^r$ modülünde ilkel bir ortak sıfırıdır.
:::

::: solution exr:lqfm-class-count
@cor:lcdv-square-classes gereğince $N = 2^{d + 2}$ kare sınıfı vardır. @prop:lqfm-existence, rankı $1$ olan $2^{d + 2}$ sınıf, rankı $2$ olan $2^{d + 3} - 1$ sınıf ve her $n \geq 3$ rankı için $2^{d + 3}$ sınıf verir.

@cor:lqfm-anisotropic gereğince anizotrop sınıfların sayısı $N + 2(N - 1) + N + 1 = 4N - 1 = 2^{d + 4} - 1$'dir. $\mathbb{Q}_2$ için bu $8 + 14 + 8 + 1 = 31$'dir.
:::

::: solution exr:lqfm-other-convention
Yeni çarpanlar $(a_i, a_i) = (a_i, -1)$'dir ve çarpımları $(-1, a_1 \cdots a_n) = (-1, d)$'dir.

*Toplamlar.* $(-1, d(Q \perp Q')) = (-1, d(Q))(-1, d(Q'))$'dür. Demek ki $\tilde\varepsilon(Q \perp Q') = \tilde\varepsilon(Q)\,\tilde\varepsilon(Q')\,(d(Q), d(Q'))$'dür, yani öncekiyle aynı kuraldır.

*Sıfırlar.* $n = 2$ için koşul, önceki gibi, $d = -1$'dir ve o zaman $\tilde\varepsilon = (-1, -1)$'dir. $n = 3$ için $\varepsilon = (-1, -d)$ koşulu $\tilde\varepsilon = (-1, -d)(-1, d) = (-1, -1)$ olur. $n = 4$ için koşul $d \neq 1$ ya da $\tilde\varepsilon = (-1, -1)$'dir, çünkü $d = 1$ için $\tilde\varepsilon = \varepsilon$'dur.
:::

::: solution exr:lqfm-even-clifford
$e_1, e_2, e_3$ ortogonal tabanıyla $Q \cong \langle a, b, c \rangle$ olsun. $abc$ çarpımı bir karedir, dolayısıyla $e_3$'ü bir çarpanla değiştirdikten sonra $abc = 1$ alabiliriz. Clifford cebirinde $e_1^2 = a$, $e_2^2 = b$, $e_3^2 = c$'dir ve farklı $e_i$'ler ters değişmelidir. Çift kısmın tabanı $1, e_1e_2, e_2e_3, e_1e_3$'tür.

$u = e_1e_2$ ve $w = e_2e_3$ koyun. O zaman $u^2 = -ab$ ve $w^2 = -bc$'dir. Ayrıca $uw = e_1e_2^2e_3 = b\,e_1e_3$ ve $wu = e_2e_3e_1e_2 = e_3e_1e_2^2 = -b\,e_1e_3$'tür. Demek ki $wu = -uw$'dir. @lem:csa-quaternion-maps gereğince bir $\mathsf A_{-ab, -bc} \to \operatorname{Cl}^0(Q)$ homomorfizması vardır. Soldaki cebir basittir ve iki tarafın da boyutu $4$'tür. Demek ki $\operatorname{Cl}^0(Q) \cong \mathsf A_{-ab, -bc}$'dir.

@eq:lqfm-quaternion-norm gereğince saf kuaterniyonlar üzerindeki normu $\langle ab, bc, ab^2c \rangle \cong \langle ab, bc, ac \rangle$'dir. $abc = 1$ olduğundan bu, kare çarpanlar farkıyla $\langle c, a, b \rangle \cong Q$'dur ve normun tamamı $\langle 1 \rangle \perp Q$'dur.

@lem:lqfm-quaternion-norm gereğince ancak ve ancak $\langle 1 \rangle \perp Q \cong \langle 1 \rangle \perp Q'$ ise $\operatorname{Cl}^0(Q) \cong \operatorname{Cl}^0(Q')$'dür. @thm:lqfm-cancellation gereğince bu, $Q \cong Q'$ ile aynıdır.
:::

::: solution exr:lqfm-compute-random
`examples/T5/hilbert` içindeki `Invariants` fonksiyonu sınıfı verir. Test dosyasındaki `TestRandomForms`'un rastgele sayılarıyla şu tabloyu elde ettik:

| $d$'nin değeri | $1$ | $3$ | $5$ | $7$ | $2$ | $6$ | $10$ | $14$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\varepsilon = 1$ olan formlar | $47$ | $84$ | $31$ | $80$ | $55$ | $63$ | $49$ | $61$ |
| $\varepsilon = -1$ olan formlar | $79$ | $61$ | $92$ | $52$ | $54$ | $63$ | $70$ | $59$ |

$16$ sınıfın hepsi ortaya çıkar ve $1000$ formdan $583$'ü izotroptur.

*Beklenen paylar.* Rastgele bir tam sayının $2$-adik değerlemesinin çift sayı olma olasılığı $\frac12 + \frac18 + \dots = \frac23$'tür. Birimlerin dört sınıfı eşit sıklıktadır. Demek ki $1, 3, 5, 7$ sınıflarının her birinin olasılığı $\frac16$, $2, 6, 10, 14$ sınıflarının her birininki $\frac1{12}$'dir. Sınıfların $8^3$ üçlüsü üzerinden toplam, formların her sınıfının payını verir. $1, 3, 5, 7$ içindeki $d$ için izotrop sınıfın payı $\frac1{12}$, anizotrop olanınki $\frac5{108}$'dir. $2, 6, 10, 14$ içindeki $d$ için paylar $\frac1{16}$ ve $\frac{25}{432}$'dir. Demek ki izotrop formların payı $4 \cdot \frac1{12} + 4 \cdot \frac1{16} = \frac7{12}$'dir, bu ise $1000$ formdan yaklaşık $583$ demektir.
:::

::: solution exr:lqfm-lean-three-squares
```lean
import Mathlib.NumberTheory.Padics.RingHoms

theorem one_add_ne (b c : ℤ_[2]) : 1 + b ^ 2 + c ^ 2 ≠ 0 := by
  intro h
  have h' := congrArg (PadicInt.toZModPow 2) h
  simp only [map_add, map_one, map_pow, map_zero] at h'
  revert h'
  generalize PadicInt.toZModPow 2 b = u
  generalize PadicInt.toZModPow 2 c = v
  revert u v
  decide

theorem all_zero (x y z : ℚ_[2]) (hy : ‖y‖ ≤ ‖x‖) (hz : ‖z‖ ≤ ‖x‖)
    (h : x ^ 2 + y ^ 2 + z ^ 2 = 0) : x = 0 ∧ y = 0 ∧ z = 0 := by
  by_cases hx : x = 0
  · subst hx
    simp only [norm_zero, norm_le_zero_iff] at hy hz
    exact ⟨rfl, hy, hz⟩
  · have h1 : ‖y / x‖ ≤ 1 := by
      rw [norm_div]; exact div_le_one_of_le₀ hy (norm_nonneg x)
    have h2 : ‖z / x‖ ≤ 1 := by
      rw [norm_div]; exact div_le_one_of_le₀ hz (norm_nonneg x)
    have e : 1 + (y / x) ^ 2 + (z / x) ^ 2 = 0 := by
      field_simp
      linear_combination h
    exact absurd (Subtype.ext e) (one_add_ne ⟨y / x, h1⟩ ⟨z / x, h2⟩)

example (x y z : ℚ_[2]) (h : x ^ 2 + y ^ 2 + z ^ 2 = 0) :
    x = 0 ∧ y = 0 ∧ z = 0 := by
  rcases le_total ‖y‖ ‖x‖ with a | a
  · rcases le_total ‖z‖ ‖x‖ with b | b
    · exact all_zero x y z a b h
    · obtain ⟨hz, hx, hy⟩ := all_zero z x y b (a.trans b) (by linear_combination h)
      exact ⟨hx, hy, hz⟩
  · rcases le_total ‖z‖ ‖y‖ with b | b
    · obtain ⟨hy, hx, hz⟩ := all_zero y x z a b (by linear_combination h)
      exact ⟨hx, hy, hz⟩
    · obtain ⟨hz, hx, hy⟩ := all_zero z x y (a.trans b) b (by linear_combination h)
      exact ⟨hx, hy, hz⟩
```
Birinci lemma, $4$ modülündeki $16$ kalan çiftini kontrol eder. İkinci lemma en büyük koordinat olan $x$'e böler. Geri kalanı bu koordinatın seçimidir.
:::
