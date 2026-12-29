---
title: "Hazırlık teoremi"
source: content/N15-several-complex-variables/07-weierstrass-preparation/03-wprp-preparation.md
source_hash: "2ad951cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, $z_n$'ye göre $k$. mertebeden düzenli olsun. $z' = 0$ için $z_n = 0$'da $k$. mertebeden bir sıfırı vardır. $z'$ hareket ederken bu sıfırı izleriz. Bunun için, sıfırların yan yüzeyden kaçamayacağı bir polidiske ihtiyacımız vardır.

::: definition def:wprp-good (İyi polidisk) {lean="none: rests on def:wprp-regular"}
$f$, $z_n$'ye göre $k$. mertebeden düzenli olsun. $D = D(0, \rho)$ ile bir $P = P' \times D$ polidiski, $f$, $\bar P$ yakınında holomorfsa ve şunlar sağlanıyorsa $f$ için *iyidir*:

1. $0 < |z_n| \le \rho$ için $f(0, z_n) \ne 0$;
2. bütün $z' \in \bar P'$ ve $|z_n| = \rho$ olan bütün $z_n$ için $f(z', z_n) \ne 0$.
:::

$n = 1$ için $z'$'lerin uzayı bir noktadır ve 2. koşul 1. koşuldan çıkar. Sınırın $\bar P' \times \partial D$ kısmı bu bölümün bütün integrallerini taşır. @fig:wprp-polydisc onu gösterir.

::: figure fig:wprp-polydisc {fig=n15-wprp-polydisc width=0.9}
$|z'|$ ve $|z_n|$ düzleminde iyi bir polidisk. Fonksiyonun $|z_n| = \rho$ olan kalın kenarda sıfırı yoktur. Boyalı kısımdaki sıfırlar polidiski yalnızca $|z'|$'nin en büyük olduğu kenardan terk edebilir.
:::

::: lemma lem:wprp-good (İyi polidiskler vardır) {lean="none: rests on def:wprp-good"}
$f_1, \dots, f_m$, $z_n$'ye göre düzenli filizler olsun.

1. Şu özelliği olan bir $\rho_0 > 0$ vardır: her $\rho \le \rho_0$ için öyle bir $\delta > 0$ vardır ki $z'$'ye göre yarıçapları en çok $\delta$ olan her $P' \times D(0, \rho)$ polidiski bütün $f_j$'ler için iyidir. Demek ki iyi polidiskler $0$'ın komşuluklarının bir tabanını oluşturur. $P' \times D$ iyiyse ve $Q' \subseteq P'$ daha küçük bir polidiskse $Q' \times D$ de iyidir.
2. $P' \times D$, $f$ için iyi olsun ve $k$, $f$'nin $z_n$'ye göre mertebesi olsun. Her $z' \in \bar P'$ için $f(z', \cdot)$ fonksiyonunun, mertebeleriyle sayıldığında, $D$'de tam olarak $k$ sıfırı vardır.
:::

::: proof
1. $f_j(0, \cdot)$ fonksiyonları özdeş olarak $0$ değildir, dolayısıyla sıfırları yalıtılmıştır (@prop:cif-zeros-isolated). $\rho_0$'ı o kadar küçük seçin ki bütün $f_j$'ler $|z_n| \le \rho_0$ olan $(0, z_n)$ noktalarının yakınında holomorf olsun ve orada $z_n = 0$ dışında sıfırları olmasın. $\rho \le \rho_0$ olsun. Bütün $f_j$'lerin holomorf olduğu küme, kompakt $\{0\} \times \bar D(0, \rho)$ kümesinin açık bir komşuluğudur. Hiçbir $f_j$'nin $0$ olmadığı küme, $\{0\} \times \partial D(0, \rho)$'nun açık bir komşuluğudur. $K$ kompakt olmak üzere $\{0\} \times K$'yi içeren bir açık küme, bir $\delta > 0$ için $\{|z_j| \le \delta \text{, her indis için: } j < n\} \times K$'yi içerir. Son ifade tanımdan açıktır.
2. Sıfırların sayısı şudur:
$$ N(z') = \frac{1}{2\pi i} \oint_{|\zeta| = \rho} \frac{\partial_n f(z', \zeta)}{f(z', \zeta)} \, d\zeta , $$ {#eq:wprp-number}
Bu, @thm:argp-power-sums gereğince çıkar. İntegrali alınan fonksiyon kompakt $\bar P' \times \partial D$ kümesi üzerinde süreklidir, dolayısıyla $N$, $\bar P'$ üzerinde süreklidir. Yalnızca tam sayı değerleri alır ve $\bar P'$ bağlantılıdır. Demek ki $N(z') = N(0) = k$'dir.
:::

::: definition def:wprp-weierstrass (Weierstrass polinomu) {lean="none: the polynomial version over a local ring is Polynomial.IsDistinguishedAt in Mathlib"}
$z_n$'ye göre derecesi $k \ge 0$ olan bir **Weierstrass polinomu** (Weierstrass polynomial) şu biçimde bir polinomdur:
$$ W = z_n^k + a_1(z') \, z_n^{k - 1} + \dots + a_k(z') $$ {#eq:wprp-polynomial}
burada $a_j \in \mathcal{O}_{n - 1}$ ve bütün $j$'ler için $a_j(0) = 0$'dır. $k = 0$ için $W = 1$'dir.
:::

Demek ki $W(0, z_n) = z_n^k$'dir ve $W$, $k$. mertebeden düzenlidir. Derecesi $k \ge 1$ olan bir Weierstrass polinomu orijinde $0$'dır ve tersinir değildir.

::: theorem thm:wprp-preparation (Weierstrass hazırlık teoremi) {lean="none: Mathlib has the formal version as PowerSeries.IsWeierstrassFactorization"}
$f \in \mathcal{O}_n$, $z_n$'ye göre $k$. mertebeden düzenli olsun.

1. $f = uW$ olan tam olarak bir tersinir $u \in \mathcal{O}_n$ ve $z_n$'ye göre tam olarak bir $W$ Weierstrass polinomu vardır. $W$'nin derecesi $k$'dir.
2. $P = P' \times D$, $f$ için iyi olsun. O zaman $W$'nin $a_j$ katsayıları $\bar P'$ yakınında holomorftur, tersinir $u$ çarpanı $\bar P$ yakınında holomorftur ve orada sıfırı yoktur, $f = uW$ de orada geçerlidir. Her $z' \in \bar P'$ için $W(z', \cdot)$'nin $k$ sıfırı $D$'dedir ve bunlar, aynı mertebelerle, $f(z', \cdot)$'nin $D$'deki sıfırlarıdır. Özel olarak $P$, $W$ için iyidir.
:::

Bu, **Weierstrass hazırlık teoremi**dir (Weierstrass preparation theorem). İspat, $W$'yi $f$'nin her $z'$ noktası üzerindeki sıfırlarından kurar. Sıfırların kuvvet toplamları integrallerdir, dolayısıyla $z'$'ye göre holomorftur; katsayılar da kuvvet toplamlarının polinomlarıdır. Sonra bir integral daha $f/W$'nin holomorf olduğunu gösterir.

::: proof
*Polinom.* $P$, $f$ için iyi olsun. @def:wprp-good içindeki koşullar kompakt bir küme üzerinde geçerlidir, dolayısıyla $f$, $\bar V' \times \bar D$ yakınında holomorf olacak ve $\bar V' \times \partial D$ üzerinde sıfırı olmayacak biçimde açık bir $V' \supseteq \bar P'$ kümesi vardır. $V'$ için biraz daha büyük bir polidisk alırız. O zaman $V' \times D$, $f$ için iyidir. $z' \in V'$ için $w_1(z'), \dots, w_k(z')$, $f(z', \cdot)$'nin $D$'deki, mertebeleri kadar yinelenen sıfırları olsun. @lem:wprp-good gereğince bunların sayısı $k$'dir. Kuvvet toplamları şudur:
$$ s_m(z') = \sum_{i = 1}^{k} w_i(z')^m = \frac{1}{2\pi i} \oint_{|\zeta| = \rho} \zeta^m \, \frac{\partial_n f(z', \zeta)}{f(z', \zeta)} \, d\zeta , $$ {#eq:wprp-power-sums}
Bu da @thm:argp-power-sums gereğince çıkar. İntegrali alınan fonksiyon $(z', \zeta)$'ya göre sürekli ve her $z_j$'ye göre holomorftur. Demek ki $s_m$ süreklidir ve @prop:cif-integral-holomorphic gereğince her $z_j$'ye göre holomorftur. @thm:hsev-equivalent gereğince $V'$ üzerinde holomorftur.

$W(z) = \prod_{i = 1}^{k} (z_n - w_i(z')) = z_n^k + a_1(z') \, z_n^{k - 1} + \dots + a_k(z')$ koyun. O zaman $a_m$, $w_i(z')$'lerin temel simetrik fonksiyonunun $(-1)^m$ katıdır ve Newton formülleri (@prop:splf-newton-identities) şunu söyler:
$$ m \, a_m = - \left( s_m + a_1 s_{m - 1} + \dots + a_{m - 1} s_1 \right) , \qquad 1 \le m \le k . $$ {#eq:wprp-newton-formulas}
$m$'ye bölebiliriz, dolayısıyla tümevarımla her $a_m$, $s_1, \dots, s_m$'nin bir polinomudur ve $V'$ üzerinde holomorftur. $z' = 0$ için bütün $w_i$'ler $0$'dır, dolayısıyla $a_m(0) = 0$'dır.

*Tersinir çarpan.* Sabit $z' \in V'$ için $f(z', \cdot)$ ve $W(z', \cdot)$ fonksiyonlarının $D$'de aynı mertebelerle aynı sıfırları vardır. Demek ki oranları, $z_n \in D$'nin holomorf ve sıfırı olmayan bir fonksiyonuna genişler. Ona $u(z', \cdot)$ deyin. $W$'nin $0$ olmadığı çember üzerinde @thm:cif-integral-formula gereğince şu geçerlidir:
$$ u(z', z_n) = \frac{1}{2\pi i} \oint_{|\zeta| = \rho} \frac{f(z', \zeta)}{W(z', \zeta)} \, \frac{d\zeta}{\zeta - z_n} , \qquad |z_n| < \rho . $$ {#eq:wprp-unit}
Sağ taraf $(z', z_n)$'ye göre sürekli ve her değişkene göre holomorftur, dolayısıyla $u$, $V' \times D$ üzerinde holomorftur. $|z_n| = \rho$ olan noktaların yakınında $f/W$ oranı holomorftur ve sıfırı yoktur. İkisinin de tanımlı olduğu yerde $u$ ile uyuşur. Demek ki $u$, $\bar P$ yakınında holomorftur ve sıfırı yoktur, ayrıca $f = uW$'dir. Bu, bu $W$ için 2. maddeyi ve 1. maddedeki varlığı ispatlar.

*Teklik.* Başka bir tersinir $u_1$ ve derecesi $k_1$ olan başka bir $W_1$ Weierstrass polinomu ile $f = u_1W_1$ olsun. O zaman $f(0, z_n) = u_1(0, z_n) \, z_n^{k_1}$'dir, dolayısıyla $k_1 = k$'dir. $f$ için iyi olan ve şunları sağlayacak kadar küçük bir $P$ polidiski seçin: $u, W, u_1, W_1$, $\bar P$ yakınında holomorftur, $f = uW = u_1W_1$'dir ve $u$ ile $u_1$'in orada sıfırı yoktur. $z' \in P'$ için $W_1(z', \cdot)$'nin $D$'deki sıfırları, aynı mertebelerle, $f(z', \cdot)$'nin sıfırlarıdır ve sayıları $k$'dir. Demek ki $k$. dereceden $W_1(z', \cdot)$ polinomunun bütün sıfırları $D$'dedir. Aynısı $W$ için de geçerlidir. O hâlde $W_1(z', \cdot)$ ve $W(z', \cdot)$, aynı mertebelerle aynı sıfırları olan monik polinomlardır ve eşittirler. Demek ki $W_1 = W$'dir. O zaman $W(u - u_1) = 0$'dır ve $\mathcal{O}_n$ bir tamlık bölgesidir, dolayısıyla $u_1 = u$'dur.
:::

$f(z', z_n)$ 1. mertebeden düzenliyse $W = z_n - h(z')$'dir ve $f = 0$, holomorf $h$ fonksiyonunun grafiğidir. Bu, bir denklem için kapalı fonksiyon teoremidir ve @exr:wprp-implicit onu bu yolla ispatlar.

::: example ex:wprp-exponential ($e^w - 1 - w + z$'nin polinomu)
@eq:wprp-coefficients içindeki katsayıları hesaplarız. $2(e^w - 1 - w)/w^2 = 1 + \frac{w}{3} + \cdots$ fonksiyonunun $w = 0$'daki değeri 1'dir. Demek ki $0$ yakınında, oradaki değeri 1 olan holomorf bir karekökü vardır ve $s = w \sqrt{2(e^w - 1 - w)/w^2}$, $w$'nin, $0$'daki türevi 1 olan holomorf bir fonksiyonudur. $e^w - 1 - w + z = 0$ denklemi şunu söyler:
$$ \frac{s^2}{2} = -z . $$
$w = \omega(s)$ ters fonksiyonu $s = 0$ yakınında holomorftur. $s$, $s^2 = -2z$'nin bir çözümü ise iki sıfır $\omega(s)$ ve $\omega(-s)$'dir. $\omega$'yı $\omega' (e^{\omega} - 1) = s$ eşitliğinden terim terim buluruz:
$$ \omega(s) = s - \frac{s^2}{6} + \frac{s^3}{36} - \frac{s^4}{270} + \frac{s^5}{4320} + \frac{s^6}{17010} + \cdots . $$ {#eq:wprp-omega}
$\omega(s) + \omega(-s)$ toplamında $s$'nin üssü tek sayı olan kuvvetleri birbirini götürür. $s^2 = -2z$ ile şunu elde ederiz:
$$ -a_1 = 2\left( -\frac{s^2}{6} - \frac{s^4}{270} + \frac{s^6}{17010} \right) + \cdots = \frac{2}{3} z - \frac{4}{135} z^2 - \frac{8}{8505} z^3 + \cdots . $$
Çift kısım $E$ ve tek kısım $O$ olmak üzere $\omega = E + O$ yazın. O zaman $a_2 = \omega(s)\omega(-s) = E^2 - O^2$'dir ve bu şuna eşittir:
$$ -s^2 + \left( \frac{1}{36} - \frac{1}{18} \right) s^4 + \left( \frac{1}{810} - \frac{1}{1296} - \frac{1}{2160} \right) s^6 + \cdots = 2z - \frac{1}{9} z^2 + 0 \cdot z^3 + \cdots . $$
:::

$\omega(\pm s)$ sıfırları $\sqrt{z}$'nin kuvvet serileridir. @sec:wprp-puiseux, iki değişkenli her indirgenemez Weierstrass polinomu için böyle olduğunu gösterir.

::: check chk:wprp-preparation
1. $f(z, w) = w^3$'e hangi Weierstrass polinomu, $f(z, w) = (1 + z + w)(w^2 - z)$'ye hangisi aittir?
2. $\{|z| < 0.28\} \times \{|w| < 1\}$ polidiski neden $e^w - 1 - w + z$ için iyidir?
:::
