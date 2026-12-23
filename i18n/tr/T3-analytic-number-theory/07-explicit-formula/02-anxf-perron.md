---
title: "Perron formülü"
source: content/T3-analytic-number-theory/07-explicit-formula/02-anxf-perron.md
source_hash: "83e44797"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n < x$ için $1$, $n > x$ için $0$ olan bir integral arıyoruz. $y = \frac xn$ ile, $y$'nin $y = 1$'de sıçrayan bir fonksiyonu gerekir. $\frac{y^s}{s}$'nin, $1 - iT$'den $1 + iT$'ye giden düşey doğru parçası üzerindeki integrali, $2\pi i$'ye bölündüğünde, büyük $T$ için bu özelliği taşır. Birkaç değer şöyledir.

| $T$ | $y = 0.5$ | $y = 0.9$ | $y = 1$ | $y = 1.1$ | $y = 2$ |
| --- | --- | --- | --- | --- | --- |
| $5$ | $-0.0402$ | $0.2804$ | $0.4372$ | $0.5943$ | $1.1671$ |
| $20$ | $0.0044$ | $-0.0183$ | $0.4841$ | $1.0027$ | $0.9867$ |
| $80$ | $0.0012$ | $-0.0145$ | $0.4960$ | $0.9850$ | $0.9948$ |

Satırlar $0, 0, \frac12, 1, 1$'e yakınsar ve yakınsama $y = 1$ yakınında daha yavaştır (@fig:anxf-perron-kernel). Bu yüzden şöyle tanımlayalım:
$$ \delta(y) = 0 \ \text{ şu değerler için: } 0 < y < 1 , \qquad \delta(1) = \tfrac12 , \qquad \delta(y) = 1 \ \text{ şu değerler için: } y > 1 . $$ {#eq:anxf-step}

::: figure fig:anxf-perron-kernel {fig=t3-anxf-perron-kernel width=0.95}
@eq:anxf-kernel ile verilen $I(y, T)$ integrali, $b = 1$ ile, $\log y$'ye karşı: $T = 5$ (noktalı), $T = 20$ (kesikli) ve $T = 80$ (düz). Gri çizgi $\delta(y)$ basamağıdır. Dalgalar kısalır, ama sıçramanın yakınında alçalmaz.
:::

::: lemma lem:anxf-perron-kernel (Perron formülünün çekirdeği)
$b > 0$, $T > 0$ ve $y > 0$ olsun ve şunu tanımlayalım:
$$ I(y, T) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{y^s}{s} \, ds . $$ {#eq:anxf-kernel}

1. $y \neq 1$ için $|I(y, T) - \delta(y)| \le y^b \min\big( 1, \frac{1}{\pi T |\log y|} \big)$'dir.
2. $y = 1$ için $I(1, T) = \frac1\pi \arctan \frac Tb$ ve $|I(1, T) - \frac12| \le \frac{b}{\pi T}$'dir.
:::

::: proof
*Madde 2.* Doğru parçası üzerinde $s = b + it$ ve $\frac1s = \frac{b - it}{b^2 + t^2}$'dir. Tek fonksiyon olan kısım götürülür ve $\frac{1}{2\pi} \int_{-T}^T \frac{b}{b^2 + t^2} \, dt = \frac1\pi \arctan \frac Tb$ olur. Ayrıca $\frac\pi2 - \arctan \frac Tb = \arctan \frac bT \le \frac bT$'dir.

*Madde 1, $T$'li sınır.* $y > 1$ olsun. Sağ kenarı $\sigma = b$ üzerinde, sol kenarı $\sigma = -U$ üzerinde ve yatay kenarları $\pm T$ yüksekliklerinde olan dikdörtgeni alın. Bu dikdörtgen, rezidüsü $1 = \delta(y)$ olan $s = 0$ kutbunu içerir. Sol kenarda integrandın mutlak değeri en çok $\frac{y^{-U}}{U}$'dur, dolayısıyla bu kenarın katkısı $U \to \infty$ için $0$'a yakınsar. Her yatay kenar en çok şunu verir:
$$ \frac{1}{2\pi} \int_{-\infty}^b \frac{y^\sigma}{T} \, d\sigma = \frac{y^b}{2\pi T \log y} . $$
İki kenar birlikte iddiayı verir. $0 < y < 1$ için doğru parçasının sağında bir dikdörtgen alırız. İçinde kutup yoktur, $\delta(y) = 0$'dır ve $y^\sigma$, $\sigma \to \infty$ için azalır. Kestirim aynıdır.

*Madde 1, $y^b$ sınırı.* Doğru parçasının uçları, $R = \sqrt{b^2 + T^2}$ olmak üzere $|s| = R$ çemberi üzerindedir. $y > 1$ olsun. Doğru parçasının yerine bu çemberin $\sigma = b$'nin solundaki yayını koyun. İki yol arasında $s = 0$ kutbu vardır ve $1$ verir. Yay üzerinde $|y^s| \le y^b$ ve $\frac{1}{|s|} = \frac1R$'dir, yayın uzunluğu ise en çok $2\pi R$'dir. Demek ki yay üzerindeki integral, $2\pi$'ye bölündükten sonra en çok $y^b$'dir. $0 < y < 1$ için sağdaki yayı alın. Orada yine $|y^s| \le y^b$'dir ve kutup yoktur.
:::

::: pitfall pit:anxf-principal-value (Bütün doğru üzerindeki integral)
$\frac{y^s}{s}$'nin $\sigma = b$ doğrusu üzerindeki integrali mutlak yakınsamaz, çünkü $\int \frac{dt}{|b + it|}$ ıraksar. İntegralin yalnızca, $b - iT$'den $b + iT$'ye giden simetrik doğru parçaları üzerindeki limit olarak bir değeri vardır. Bu bölümde $\int_{b - i\infty}^{b + i\infty}$ bu limit demektir.
:::

## Hatayla birlikte formül

Bir $a_n$ dizisi ve gerçek bir $x > 0$ için şunu tanımlayalım:
$$ A_0(x) = \sum_{n < x} a_n + \tfrac12 a_x , $$ {#eq:anxf-half-sum}
burada $x$ bir tam sayı değilse $a_x = 0$'dır. Demek ki $x$'teki bir sıçrama yarım sayılır. $a_n = \Lambda(n)$ ise bu toplam için $\psi_0(x)$ yazarız.

::: theorem thm:anxf-perron (Hatayla birlikte Perron formülü)
$F(s) = \sum a_n n^{-s}$, $s = b > 0$'da mutlak yakınsasın. $x > 0$ ve $T > 0$ için şunlar geçerlidir:
$$ A_0(x) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} F(s) \, \frac{x^s}{s} \, ds + R , $$ {#eq:anxf-perron}
$$ |R| \le \sum_{n \neq x} |a_n| \Big( \frac xn \Big)^b \min\Big( 1, \frac{1}{\pi T |\log\frac xn|} \Big) + \frac{b \, |a_x|}{\pi T} . $$ {#eq:anxf-perron-error}
Ayrıca $b \le 3$ ise, mutlak bir sabitle şu geçerlidir:
$$ R = O\Big( \frac{x^b}{T} \sum_{n = 1}^\infty \frac{|a_n|}{n^b} + \sum_{\substack{x/2 < n < 2x \\ n \neq x}} |a_n| \min\Big( 1, \frac{x}{T|x - n|} \Big) + \frac{|a_x|}{T} \Big) . $$ {#eq:anxf-perron-clean}
:::

::: proof
Doğru parçası üzerinde $|a_n n^{-s}| = |a_n| n^{-b}$'dir, dolayısıyla seri orada düzgün yakınsar ve terim terim integral alabiliriz. @eq:anxf-perron içindeki integral $\sum_n a_n I(\frac xn, T)$'dir. Tanım gereği $A_0(x) = \sum_n a_n \delta(\frac xn)$'dir. Şimdi $y = \frac xn$ ile @lem:anxf-perron-kernel, @eq:anxf-perron-error eşitsizliğini verir.

İkinci sınır için önce $n \le \frac x2$ ya da $n \ge 2x$ olsun. O zaman $|\log\frac xn| \ge \log 2$'dir ve bu terimler en çok $\frac{x^b}{\pi T \log 2} \cdot \frac{|a_n|}{n^b}$'dir. Şimdi $\frac x2 < n < 2x$ ve $n \neq x$ olsun. O zaman $(\frac xn)^b \le 2^b \le 8$'dir. Ortalama değer teoremi gereğince, $x$ ile $n$ arasındaki bir $u$ sayısıyla $|\log x - \log n| = \frac{|x - n|}{u}$'dur, dolayısıyla $u < 2x$'tir. Minimum en çok $\min\big( 1, \frac{2x}{\pi T |x - n|} \big)$'dir ve $\frac2\pi < 1$'dir. Son terim en çok $\frac{3 |a_x|}{\pi T}$'dir.
:::

$x$ sabit tutulup $T \to \infty$ alındığında @eq:anxf-perron-error içindeki her terim $0$'a yakınsar ve en çok $|a_n| (\frac xn)^b$'dir. Bu sınırların toplamı yakınsar, dolayısıyla $R \to 0$ olur. Bu, **Perron formülü**nü (Perron's formula) verir:
$$ A_0(x) = \frac{1}{2\pi i} \int_{b - i\infty}^{b + i\infty} F(s) \, \frac{x^s}{s} \, ds . $$ {#eq:anxf-perron-limit}

Hatanın doğal bir okunuşu vardır. $T$ yüksekliğinde bir doğru parçası, $x$'in yakınındaki $n$ sayılarını yalnızca $\frac xT$ keskinliğiyle görür. $n$, $x$'e bundan daha yakınsa integral onun hangi yanda olduğunu söyleyemez.

::: example ex:anxf-psi-perron (Λ'nın toplamı için hata)
$a_n = \Lambda(n)$, $x \ge 2$ ve $T > 0$ olsun. $\langle x \rangle$, $x$'in, $x$'in kendisinden farklı en yakın asal kuvvetine uzaklığı olsun. Örneğin $101$ asalı nedeniyle $\langle 97 \rangle = 4$'tür ve $\langle 100.5 \rangle = 0.5$'tir. $b = 1 + \frac{1}{\log x}$ seçeriz, dolayısıyla $b < 3$ ve $x^b = ex$ olur. Şunu ileri sürüyoruz:
$$ \psi_0(x) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} -\frac{\zeta'}{\zeta}(s) \, \frac{x^s}{s} \, ds + O\Big( \frac{x \log^2 x}{T} + \log x \, \min\Big( 1, \frac{x}{T \langle x \rangle} \Big) \Big) $$ {#eq:anxf-psi-perron}
burada sabit mutlaktır. @eq:anxf-perron-clean içindeki ilk toplam $-\frac{\zeta'}{\zeta}(b) = O\big( \frac{1}{b - 1} \big) = O(\log x)$'tir, çünkü $\frac{\zeta'}{\zeta}$'nın $1$'de basit bir kutbu vardır. Demek ki ilk terim $O\big( \frac{x \log x}{T} \big)$'dir.

İkinci toplamda $\Lambda(n) \le \log 2x \le 2 \log x$'tir. $n_1$, $x$'in altındaki en büyük asal kuvveti olsun. Onun terimi en çok $2 \log x \min\big( 1, \frac{x}{T \langle x \rangle} \big)$'dir. $x$'in altındaki öteki asal kuvvetlerinin $x$'e uzaklıkları en az $1, 2, 3, \dots$'tür, çünkü $x - n > n_1 - n$'dir. Bunlar en çok $2 \log x \cdot \frac xT \sum_{j \le x} \frac1j = O\big( \frac{x \log^2 x}{T} \big)$ verir. $x$'in üstündeki sayılar aynı yolla ele alınır.
:::

## Pürüzsüz bir ağırlık

Perron formülü kötü yakınsar, çünkü $\sum_{n \le x} a_n$ toplamı bir sıçramayla durur. Şimdi sıçramanın yerine pürüzsüz bir $w(n)$ ağırlığı koyun.

::: proposition prop:anxf-mellin-inversion (Pürüzsüz bir ağırlık için Mellin ters dönüşümü)
$0 < A < B$ olsun ve $w \colon (0, \infty) \to \mathbb{C}$, $C^2$ sınıfından olsun ve $[A, B]$ dışında $w(u) = 0$ olsun. Şunları tanımlayalım:
$$ W(s) = \int_0^\infty w(u) \, u^{s - 1} \, du , \qquad C(\sigma) = \int_A^B |w''(u)| \, u^{\sigma + 1} \, du . $$ {#eq:anxf-mellin}

1. $W$ bir tam fonksiyondur ve $s \neq 0, -1$ için $|W(s)| \le \frac{C(\sigma)}{|s (s + 1)|}$'dir.
2. Her gerçek $c$ ve her $u > 0$ için
$$ w(u) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} W(s) \, u^{-s} \, ds , $$ {#eq:anxf-mellin-inversion}
olur ve integral mutlak yakınsar.
3. $F(s) = \sum a_n n^{-s}$, $s = c$'de mutlak yakınsıyorsa şu geçerlidir:
$$ \sum_{n = 1}^\infty a_n w(n) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} F(s) \, W(s) \, ds . $$ {#eq:anxf-smooth-perron}
:::

::: proof
*Madde 1.* $(u, s)$'de sürekli ve $s$'ye göre tam olan bir fonksiyonun $[A, B]$ üzerindeki integrali bir tam fonksiyondur (@prop:cif-integral-holomorphic). $w$ fonksiyonu ve türevleri $A$'da ve $B$'de $0$'dır. İki kısmi integrasyon şunu verir:
$$ s \, W(s) = - \int_A^B w'(u) \, u^s \, du , \qquad s (s + 1) \, W(s) = \int_A^B w''(u) \, u^{s + 1} \, du . $$ {#eq:anxf-mellin-parts}

*$c > 0$ için madde 2.* @eq:anxf-mellin-parts içindeki ilk formülü, $c - iT$'den $c + iT$'ye giden doğru parçası üzerindeki integrale koyarız. İntegrand bir dikdörtgen üzerinde süreklidir, dolayısıyla iki integralin sırasını değiştirebiliriz:
$$ \frac{1}{2\pi i} \int_{c - iT}^{c + iT} W(s) \, u^{-s} \, ds = - \int_A^B w'(v) \, I\Big( \frac vu, T \Big) \, dv \qquad \text{burada } b = c . $$
$T \to \infty$ olsun. Küçük bir $|v - u| < \varepsilon$ aralığının dışında çekirdek düzgün olarak $\delta(\frac vu)$'ya yakınsar. Aralığın içinde çekirdek @lem:anxf-perron-kernel gereğince sınırlıdır, dolayısıyla bu kısım $O(\varepsilon)$'dur. Demek ki limit $-\int w'(v) \, \delta(\frac vu) \, dv$'dir. Bu, $-w'$'nün, $[A, B]$'nin $u$'nun sağındaki kısmı üzerindeki integralidir ve değeri $w(u)$'dur.

*Bütün $c$'ler için madde 2.* $W(s) u^{-s}$ fonksiyonu bir tam fonksiyondur. $\sigma = c$ ve $\sigma = c'$ doğruları üzerindeki integrallerin farkı, $\pm T$ yüksekliklerindeki iki yatay doğru parçasının limitidir. Madde 1 gereğince bunlar $O(T^{-2})$'dir. Madde 1 mutlak yakınsaklığı da verir, çünkü $W$, $t = 0$ yakınında süreklidir.

*Madde 3.* Soldaki toplam sonludur. İçine $u = n$ ile @eq:anxf-mellin-inversion formülünü koyun. $\sigma = c$ doğrusu üzerinde $F(s)$'nin kısmi toplamları $F(s)$'ye düzgün yakınsar ve $\int |W(c + it)| \, dt < \infty$'dur. Demek ki toplam ile integralin sırası değiştirilebilir.
:::

$W(s)$ fonksiyonu $w$'nin *Mellin dönüşümü*dür ve @eq:anxf-mellin-inversion, **Mellin ters dönüşümü** (Mellin inversion) formülüdür. $(0, x]$ üzerindeki $w(u) = 1$ sıçraması için dönüşüm $\frac{x^s}{s}$'dir. O, yalnızca $\frac{1}{|s|}$ gibi azalır; $C^2$ sınıfından bir ağırlık için ise $\frac{1}{|s|^2}$ elde ederiz.

::: check chk:anxf-perron
1. $b = 1$ için $|I(2, 80) - 1|$'i sınırlamak üzere @lem:anxf-perron-kernel lemmasını kullanın. Tabloyla karşılaştırın.
2. $F(s) = \zeta(s)$, $b = 2$ ve $x = 7$ için @eq:anxf-perron-limit hangi toplamı verir?
3. $w$, @prop:anxf-mellin-inversion önermesindeki gibi bir ağırlık olsun. $x > 0$ için $w_x(u) = w(\frac ux)$'in Mellin dönüşümünü bulun.
:::
