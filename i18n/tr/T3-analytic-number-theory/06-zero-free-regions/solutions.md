---
title: "Çözümler"
source: content/T3-analytic-number-theory/06-zero-free-regions/solutions.md
source_hash: "070bac8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anzr-opening
1. $10^{12 (\beta - 1)} = 10^{-1}$, dolayısıyla $\beta = 1 - \frac{1}{12} = 0.9166\ldots$
2. Bütün dalgaların büyüklüğü en çok $x^{\beta - 1} \le x^{-0.01}$'dir. Demek ki göreli hata, $\log x$'in kuvvetleri dışında $x^{-0.01}$'dir ve bu, büyük $x$ için @eq:anzr-error-shape biçiminden çok daha iyidir.
3. Hayır. Bu sıfır $\frac12 \le 1 - \frac{c}{\log 14.1347}$ verir, dolayısıyla $c \le \frac12 \log 14.1347 = 1.324\ldots$'dür.
:::

::: answer chk:anzr-lemmas
1. $A = R = 1$ ve $r = \frac13$ ile sınır $\frac{2/3}{2/3} = 1$'dir. $\frac{2z}{1 + z}$ fonksiyonunun $-\frac13$'teki değeri $-1$'dir, dolayısıyla $1$'e ulaşılır.
2. Yarıçapı $R$ olan çember üzerinde $|s - \rho| \ge |s_0 - \rho|$ gerekir. Bu, $|s - \rho| \ge \frac R2 \ge |s_0 - \rho|$'dan çıkar. Çembere yakın bir sıfır, orada büyük olan bir $\frac{s_0 - \rho}{s - \rho}$ çarpanı oluştururdu.
3. Sıfırların terimlerinin işareti aynıdır. Bir sıfırı atarsak üstten sınır doğru kalır, ama alttan bir sınır doğru kalmaz. Bir $\rho$ sıfırının yakınında $-\operatorname{Re} \frac1{s - \rho}$ değeri, $s$ sağdan $\rho$'ya yaklaşırken $-\infty$'a gider.
:::

::: answer chk:anzr-classical
1. $\sigma = 1$ yakınındaki bir sıfır için, asalların çoğunda $\cos(\gamma \log p)$'nin $-1$'e yakın olması gerekirdi. $2\gamma$ yüksekliğindeki fonksiyon $\cos(2\gamma \log p)$'yi ölçer; bu da o zaman, kutupta olduğu gibi, $1$'e yakın olurdu. Bu terim olmadan yalnızca $1 + \cos\theta \ge 0$ vardır ve bu, her zaman doğru olan $\frac{1}{\delta + 1 - \beta} \le \frac1\delta + \dots$ eşitsizliğini verir.
2. $\frac{3}{\delta + 1 - \beta} < \frac3\delta + 32(\dots)$ der. Bu bütün $\beta < 1$ için doğrudur, dolayısıyla hiçbir şey öğrenmeyiz. $a_1 > a_0$ gerekir.
3. Şimdi $R = \frac12$ ile $M = O(\sqrt{\log|t|})$'dir. Demek ki genişlik bir sabit bölü $\sqrt{\log|t|}$'dir.
:::

::: answer chk:anzr-bounds
1. Yakın bir sıfır için $\beta = 1 - \eta$ veya buna çok yakın olabilir ve o zaman $\sigma - \beta$, $0$ olabilir. $\frac{|s' - \rho|}{|s - \rho|}$ oranının sınırı yoktur ve @eq:anzr-compare bozulur.
2. Aralık kısadır. Uzunluğu en çok $1.5 \eta = \frac{1.5 c}{\ell}$'dir ve integrand $O(\ell)$'dir.
:::

::: answer chk:anzr-characters
1. Sonuncusu. $5$ modülünde $\chi_0$'dan farklı yalnızca bir gerçek karakter vardır, o da Legendre sembolüdür.
2. $3q$ modülündeki $\chi'$, $\chi$ tarafından indüklenmiş olsun. @eq:anch-l-induced gereğince $L(s, \chi')$, $L(s, \chi)$ veya $L(s, \chi) (1 - \chi(3) 3^{-s})$'dir. Demek ki $\beta_1$ onun bir sıfırıdır. Ama sınır şimdi $1 - \frac{c}{\log 6q}$'dur ve bu, $1 - \frac{c}{\log 2q}$'dan büyüktür. Demek ki belki $\beta_1$, $3q$ modülü için istisnai değildir.
3. $s = \frac12$'deki bir sıfır için $\sigma = \frac12$'dir, dolayısıyla hipotezle çelişmez.
:::

::: answer chk:anzr-rare
1. Evet. $f$ modülündeki $\chi^*$'ın bu sıfırı varsa, onun indüklediği karakterlerin de vardır ve bunların modülleri $f, 2f, 3f, \dots$'dir. İlk katlar için $\beta_1$ yine bölgede olabilir.
2. @thm:anzr-landau içinde $\log(q_1 q_2)$ vardır ve $q_1 q_2$ neredeyse $Q^2$ olabilir. Bu, paydada $2 \log Q$ verir.
:::

::: answer chk:anzr-siegel-zero
1. $1 - \beta \ge \frac{1}{355 \cdot 1000 \cdot 13.8155^3} = 1.07 \cdot 10^{-9}$'dur; buna karşılık $\frac{1}{\log q} = 0.0724$'tür. Sınır, bunun yaklaşık $7 \cdot 10^7$'de biridir.
2. $L(1, \chi) > 0$'dır, çünkü $\sigma$ sağdan $1$'e yaklaşırken pozitif $L(\sigma, \chi)$ sayılarının limitidir ve $0$ değildir. $L(\beta, \chi) = 0$ olduğundan fonksiyonun $\beta$ ile $1$ arasındaki ortalama eğimi pozitiftir.
:::

::: answer chk:anzr-general
1. $\varphi(t) = \log\log t + C'$ alın. O zaman genişlik $\frac{c \theta}{\log\log t}$'dir. Bu, bilinenden çok daha fazlası olurdu.
2. İspat $\zeta$'yı $2\gamma$ yüksekliğindeki bir diskte de kullanır. Orada $\varphi$ daha büyük, $\theta$ daha küçüktür. Her iki diskin noktaları $2\gamma + 1$'in altındadır.
:::

::: answer chk:anzr-computing
1. $|\zeta(m)| > Dr + 3\varepsilon$ testi, sıfırı içeren her parça için başarısız olur, çünkü $\zeta$ orada $0$'a istediğimiz kadar yaklaşır. Algoritma bu parçaları tekrar tekrar ikiye böler. Program $2 \cdot 10^{-9}$ uzunluğunda durur ve sonuç vermez.
2. $n = 1, \dots, 8$ için değerler $1, 0, 1, 0, -1, 0, -1, 0$, toplamlar da $1, 1, 2, 2, 1, 1, 0, 0$'dır. Hiçbiri negatif değildir ve ilki pozitiftir. Demek ki @eq:anzr-l-integral integrali $\sigma > 0$ için pozitiftir.
3. Yuvarlama hataları dışında, evet. $q \le 10^4$ modülündeki gerçek bir $\chi \neq \chi_0$ karakteri, $1 < |D| \le q$ olan bir $\chi_D$ tarafından indüklenir (@thm:anch-real-characters) ve ek sıfırlar için $\sigma = 0$'dır. $c \le \frac{1}{4100}$ olduğundan bir istisnai sıfır $\frac12$'den büyüktür.
:::

## Alıştırmalar

::: solution exr:anzr-borel-shift
$g = f - f(a)$ olsun. O zaman $g(a) = 0$'dır ve çember üzerinde $\operatorname{Re} g \le A + |f(a)|$'dır. 1\. madde gereğince $|z - a| \le r$ için
$$ |f(z)| \le |f(a)| + \frac{2r (A + |f(a)|)}{R - r} = \frac{2r A}{R - r} + \frac{R + r}{R - r} |f(a)| . $$
$g$ için 1. madde, sınırı negatif olsaydı yanlış olurdu. Bu olmaz: $\operatorname{Re} f(a)$, $\operatorname{Re} f$'nin çember üzerindeki ortalamasıdır, dolayısıyla $\operatorname{Re} f(a) \le A$ ve $A + |f(a)| \ge 0$'dır. 1\. maddenin ispatında bu, $A - \operatorname{Re} f$'nin integrali için $2\pi A \ge 0$ adımıdır.
:::

::: solution exr:anzr-borel-equality
1. $|2A - f|^2 - |f|^2 = 4A (A - \operatorname{Re} f) \ge 0$'dır ve $\operatorname{Re} f \le A < 2A$ olduğundan $2A - f$'nin sıfırı yoktur. Demek ki $|F| \le 1$'dir ve $F(0) = 0$'dır. $z \mapsto F(Rz)$ için Schwarz lemması gereğince $|F(z)| \le \frac{|z|}{R}$'dir. (Bir noktada $|F| = 1$ olsaydı maksimum ilkesi gereğince $F$ sabit olurdu, ama $F(0) = 0$'dır.) $f = \frac{2A F}{1 + F}$ eşitliğinden şunu elde ederiz:
$$ |f(z)| \le \frac{2A |F|}{1 - |F|} \le \frac{2A |z|}{R - |z|} . $$
2. Burada $2A - f = \frac{2AR}{R + z}$'dir, dolayısıyla $F(z) = \frac zR$ ve $\operatorname{Re} f \le A$'dır. $z = -r$'de $f = -\frac{2Ar}{R - r}$'dir. Türev $\frac{2AR}{(R + z)^2}$'dir ve $-r$'de $\frac{2AR}{(R - r)^2}$'dir. Fonksiyonun yarıçapı $R$ olan çember üzerinde bir kutbu vardır, ama daha küçük her çember için olan sınırlar ve bir limit bu durumu da kapsar.
:::

::: solution exr:anzr-polynomials
1. $\cos 2\theta = 2x^2 - 1$ ve $\cos 3\theta = 4x^3 - 3x$'tir. Toplam $5 + 8x + 8x^2 - 4 + 4x^3 - 3x = 1 + 5x + 8x^2 + 4x^3 = (1 + x)(1 + 4x + 4x^2)$'dir. Burada $1 + x \ge 0$'dır.
2. @eq:anzr-choice içindeki çarpan şimdi $0.07179\ldots$ yerine $(\sqrt8 - \sqrt5)^2 = 0.35088\ldots$'dir. Hataların ağırlıkları $4 + 1 = 5$ yerine $8 + 4 + 1 = 13$'tür. Demek ki oran $\frac{0.35088}{13} : \frac{0.07179}{5} = 1.88$'dir ve büyük yükseklikler için sabit $\frac{975}{1.88} = 519$'dur. (Yerel formüle, bütün sıfırlar atılmış olarak, $3\gamma$ yüksekliğinde de ihtiyacımız var.)
:::

::: solution exr:anzr-low-heights
1. $|t| \le 14$ için bölge $\sigma \ge 1 - \frac{c}{\log 2} > 0$ içindedir. $\sigma > 0$ olan sıfırlar aşikâr olmayan sıfırlardır ve @prop:anzf-no-low-zero gereğince onlar için $|\gamma| > 14$'tür.
2. $\frac{17}{16} + i\gamma$ merkezli disk $1$'deki kutbu içerir, dolayısıyla @lem:anzr-local, $\zeta$'ya uygulanamaz. Ayrıca $-\operatorname{Re} \frac{\zeta'}{\zeta}(\sigma + 2i\gamma)$ yaklaşık $\frac1\delta$ olabilir, böylece sağ taraf $\frac4\delta + \dots$ olur ve eşitsizlik hiçbir şey söylemez.
3. $(s - 1) \zeta(s)$ fonksiyonu süreklidir ve $\sigma = 1$, $|t| \le 14$ doğru parçası üzerinde sıfırı yoktur (@thm:gz-no-zeros-line). Doğru parçası kompakttır, dolayısıyla bir $\varepsilon > 0$ için fonksiyonun $1 - \varepsilon \le \sigma \le 1$, $|t| \le 14$ olan sıfırı yoktur. $c = \varepsilon \log 2$ koyun. Bu ispat $c$ için bir sayı vermez.
:::

::: solution exr:anzr-product
$1 < \sigma \le 2$ ve $t \ge 14$ ile $s = \sigma + it$ olsun. @eq:anzf-log-derivative eşitliğinin gerçek kısmını alın. @eq:anzf-b-sum gereğince $B$ sabiti ile $\operatorname{Re} \frac1\rho$'nun toplamı birbirini götürür. @eq:anzf-digamma gereğince $\operatorname{Re} \frac{\Gamma'}{\Gamma}(\frac s2 + 1) \le \log t + O(1)$'dir. Demek ki bir $C$ mutlak sabitiyle
$$ -\operatorname{Re} \frac{\zeta'}{\zeta}(s) \le \tfrac12 \log t + C - \sum_\rho \operatorname{Re} \frac{1}{s - \rho} , $$
ve $\beta \le 1 < \sigma$ olduğundan toplamın bütün terimleri pozitiftir. $\beta + i\gamma$, $\gamma > 14$ olan bir sıfır olsun. @eq:anzr-three-four-one eşitsizliğini $\sigma = 1 + \delta$ ve $t = \gamma$ ile kullanın. $\gamma$ yüksekliğinde yalnızca bir sıfırı tutun, $2\gamma$ yüksekliğinde hiçbirini tutmayın:
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 4 \cdot \tfrac12 \log\gamma + \tfrac12 \log 2\gamma + 5C = \frac3\delta + \tfrac52 \log\gamma + C' . $$
@eq:anzr-choice seçimi, $288U$ yerine $E = \frac52 \log\gamma + C'$ ile, $1 - \beta > \frac{(2 - \sqrt3)^2}{E}$ verir. Büyük $\gamma$ için bu, her $c < \frac{(2 - \sqrt3)^2}{5/2}$ için $\frac{c}{\log(\gamma + 2)}$'den büyüktür. Sabit tutulan herhangi bir yüksekliğin altında sonlu sayıda sıfır vardır ve hepsi için $\beta < 1$'dir. Demek ki daha küçük bir $c$ bütün yükseklikler için işler.
:::

::: solution exr:anzr-log-zeta
$\ell$, $\eta$ ve $s'$, @prop:anzr-bounds önermesinin ispatındaki gibi olsun. $\sigma \ge 1 + \eta$ için Euler çarpımı $|\log \zeta(s)| \le \log \zeta(\sigma) \le \log(1 + \frac1\eta) = O(\log \ell)$ verir, çünkü $\ell \ge \log 4 > 1$ olduğundan $\log \ell \ge 0.32$'dir. $1 - \frac\eta2 \le \sigma \le 1 + \eta$ için
$$ |\log \zeta(s) - \log \zeta(s')| = \Big| \int_\sigma^{1 + \eta} \frac{\zeta'}{\zeta}(x + it) \, dx \Big| \le 1.5 \, \eta \cdot O(\ell) = O(1) . $$
Birlikte $\log \zeta(s) = O(\log \ell)$ bulunur. Doğru parçası sıfır ve kutup içermez, dolayısıyla dal iyi tanımlıdır.
:::

::: solution exr:anzr-complex
1. Önce $\chi$ ilkel, dolayısıyla $q \ge 3$ olsun. $s = \sigma$'da @eq:anch-log-derivative-real içindeki $\frac{\sigma + a}{2}$ sayısı en çok $1.1$'dir. $R(x)$ azalan olduğundan, @thm:anzf-stirling gereğince $x > 0$ için $\frac{\Gamma'}{\Gamma}(x) < \log x - \frac{1}{2x}$'tir. Sağ taraf $x$ ile büyür ve $1.1$'de $-0.35\ldots$'dir. Demek ki bu terim yardım eder ve
$$ -\operatorname{Re} \frac{L'}{L}(\sigma, \chi) \le \tfrac12 \log \frac q\pi - \sum_\rho \operatorname{Re} \frac{1}{\sigma - \rho} . $$
Şimdi $f > 1$ modülündeki $\chi^*$, $q$ modülündeki $\chi$'yi indüklesin ve $r$, $p \mid q$ ve $p \nmid f$ olan $p$ asallarının çarpımı olsun. $p \ge 3$ için $\frac{1}{p - 1} \le \frac12$ olduğundan, $1 - \chi^*(p) p^{-s}$ çarpanları en çok $\sum_{p \mid r} \frac{\log p}{p - 1} \le \frac12 \log r + \frac12 \log 2$ ekler. $fr \le q$ ve $2 < \pi$'dir. Demek ki $\frac12 \log q$ sınırı geçerlidir. $0 < \sigma < 1$ olan sıfırlar $\chi$ ve $\chi^*$ için aynıdır.
2. $\beta$, $L(s, \chi)$'nin bir gerçek sıfırı olsun. $\beta > 0$ olduğunu varsayabiliriz. $\sigma = 1 + \delta$, $\delta \le 0.2$ ile, $t = 0$'da @eq:anzr-three-characters eşitsizliğini kullanın. Birinci terim $\frac3\delta$'dan küçüktür ve $\chi^2 \neq \chi_0$, üçüncü terim için 1. maddeye izin verir:
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 4 \cdot \tfrac12 \log q + \tfrac12 \log q = \frac3\delta + \tfrac52 \log q . $$
$u = \sqrt{12} - 3$ ile $\delta = \frac{u}{2.5 \log q}$ koyun. Karmaşık bir karakter için $q \ge 5$'tir, dolayısıyla $\delta < 0.12$'dir. @eq:anzr-choice içindeki gibi $1 - \beta > \frac{(2 - \sqrt3)^2}{2.5 \log q} > \frac{1}{35 \log q}$'dur.
:::

::: solution exr:anzr-entire
$f$'nin sıfırı olmadığından, bir $g$ tam fonksiyonuyla $f = e^g$'dir. Mertebenin $1$ olması, bütün büyük $|z|$'ler için $\operatorname{Re} g(z) = \log|f(z)| \le |z|^{3/2}$ demektir. @lem:anzr-borel-caratheodory lemmasının 2. maddesini $r$ ve $2r$ yarıçaplarıyla ve $A = (2r)^{3/2}$ ile kullanın. Büyük $r$ için bu, $|z| \le r$ üzerinde $|g(z)| \le 2 (2r)^{3/2} + 3 |g(0)|$ verir. @eq:cif-estimates gereğince $g$'de $z^n$'nin katsayısı bütün büyük $r$'ler için $O(r^{3/2 - n})$'dir. $n \ge 2$ için bu, $r \to \infty$ iken $0$'a gider. Demek ki $g(z) = a + bz$'dir. Bu, @thm:ent-hadamard teoreminin sıfırsız durumudur.
:::

::: solution exr:anzr-powers
$q_2 > q_1$ olduğundan her iki sıfır da $1 - \frac{c'}{\log q_1}$'den büyüktür. @thm:anzr-landau gereğince bunlardan biri en çok $1 - \frac{c}{\log(q_1 q_2)}$'dir. Demek ki $\frac{c}{\log(q_1 q_2)} < \frac{c'}{\log q_1}$'dir ve bu, $\log q_1 + \log q_2 > (A + 1) \log q_1$ demektir. Buradan $q_2 > q_1^A$ bulunur. $A = 2$ için böyle modüllerin üçüncüsü $q_1^4$'ten, sonraki $q_1^8$'den büyüktür ve böyle sürer.
:::

::: solution exr:anzr-coefficients
1. Yöntem, bir $E \ge 0$ ile $\frac{a_1}{\delta + 1 - \beta} \le \frac{a_0}{\delta} + E$ verir. $a_1 \le a_0$ ise bu, her $\beta < 1$ ve her $\delta > 0$ için doğrudur.
2. $T(\theta)(1 - \cos\theta)$'nın $[0, 2\pi]$ üzerindeki integrali $2\pi a_0 - \pi a_1$'dir. İntegrand süreklidir ve negatif değildir. İntegral $0$ ise $0 < \theta < 2\pi$ için $T(\theta) = 0$'dır, dolayısıyla $T = 0$ ve $a_0 = 0$'dır. Demek ki $a_1 < 2a_0$'dır.
3. $T(\theta) = 1 + 2 \sum_{k = 1}^n \big( 1 - \frac{k}{n + 1} \big) \cos k\theta = \frac{1}{n + 1} \big| \sum_{j = 0}^n e^{ij\theta} \big|^2 \ge 0$ Fejér toplamlarını alın. Burada $\frac{a_1}{a_0} = 2 - \frac{2}{n + 1}$'dir. Ama o zaman öbür katsayılar da büyüktür ve hatayı çarparlar.
:::

::: solution exr:anzr-partial-sums
1. Hiçbir $S(n)$ negatif değilse, @eq:anzr-l-integral integralinin integrandı negatif değildir ve $1 \le x < 2$ için pozitiftir. Demek ki bütün $\sigma > 0$ için $L(\sigma, \chi_D) > 0$'dır ve $\beta > 0$ olan gerçek sıfır yoktur.
2. $D > 0$ için karakter çift karakterdir, yani $\chi_D(D - m) = \chi_D(m)$'dir ve $S(D - 1) = 0$'dır. Demek ki $S(D - 2) = -\chi_D(D - 1) = -1$'dir.
3. Terimleri beşli bloklar hâlinde toplayın. $n = 5k + 1, \dots, 5k + 4$ olan blok $\big( (5k + 1)^{-\sigma} - (5k + 2)^{-\sigma} \big) - \big( (5k + 3)^{-\sigma} - (5k + 4)^{-\sigma} \big)$ verir. $x^{-\sigma}$ fonksiyonu azalandır ve kesin dışbükeydir, dolayısıyla birinci fark ikincisinden büyüktür. Terimler $0$'a gider, dolayısıyla blokların toplamı $L(\sigma, \chi_5)$'tir ve pozitiftir. Ama $S(3) = -1$'dir.
:::

::: solution exr:anzr-small-l-one
$r(n) = \sum_{d \mid n} \chi(d)$ olsun. Bu fonksiyon çarpımsaldır ve $p \le y$ için $r(p^k) = 1 - 1 + 1 - \dots$'dir; bu, $k$ çift sayı ise $1$, tek sayı ise $0$'dır. Demek ki $n \le y$ için, $n$ bir kare ise $r(n) = 1$, aksi hâlde $r(n) = 0$'dır. Buradan $\sum_{n \le y} r(n) \le \sqrt y$ bulunur.

Şimdi ikinci yolla sayın. $P = 2 \sqrt q \log q$ olsun. @thm:anch-polya-vinogradov gereğince $\chi$'nin bir aralık üzerinden her toplamının mutlak değeri en çok $P$'dir. $U > 0$ olsun ve $n = dm$ yazın. $d \le U$ olan terimler şunu verir:
$$ \sum_{d \le U} \chi(d) \Big\lfloor \frac yd \Big\rfloor = y L(1, \chi) - y \sum_{d > U} \frac{\chi(d)}{d} + E , \qquad |E| \le U , $$
ve kısmi toplamayla $d > U$ üzerinden toplamın mutlak değeri en çok $\frac PU$'dur. $d > U$ olan terimlerde $m < \frac yU$'dur ve her $m$ için $d$ üzerinden toplam en çok $P$'dir. Demek ki $\big| \sum_{n \le y} r(n) - y L(1, \chi) \big| \le U + \frac{2yP}{U}$'dur ve $U = \sqrt{2yP}$, $2 \sqrt{2yP}$ hatasını verir. Birlikte
$$ L(1, \chi) \le \frac{1 + 2 \sqrt{2P}}{\sqrt y} = \frac{1 + 4 \sqrt{\sqrt q \log q}}{\sqrt y} \le \frac{5}{A} , $$
çünkü $\sqrt y \ge A \sqrt{\sqrt q \log q}$ ve $\sqrt q \log q \ge 1$'dir.

$q = 163$ için $\sqrt q \log q = 65.03$'tür ve işareti $-1$ olan asallar $37$'de durur. Demek ki iddia ona uygulanamaz.
:::

::: solution exr:anzr-littlewood
$C \ge 1$ olduğunu varsayabiliriz. $v = \log\log t$ yazın; o zaman $\theta = v^2 e^{-v}$'dir. $\varphi = 5v + \log C$ koyun. $t_0 = e^{e^3}$ olsun; o zaman $t \ge t_0$ için $v \ge 3$'tür.

- $\varphi$ artandır ve en az $15$'tir.
- $v^2 e^{-v}$'nin türevi $v (2 - v) e^{-v} < 0$'dır, dolayısıyla $\theta$ azalandır. $v = 3$'te $0.448\ldots$'dir, dolayısıyla $\theta \le \frac12$'dir.
- $\log\frac1\theta = v - 2 \log v \le \varphi$'dir.
- @eq:anzr-growth sınırı varsayımın kendisidir.

Demek ki $t \ge t_0 + 1$ için $\zeta$'nın @eq:anzr-general-region bölgesinde sıfırı yoktur. Bölgenin genişliği, $w = \log\log(2t + 1)$ ile $\frac{1}{5600} \cdot \frac{w^2 e^{-w}}{5w + \log C}$'dir. Bu en az $\frac{1}{5600 (5 + \log C)} \, w e^{-w}$'dir. Şimdi $w \ge v$ ve $e^w = \log(2t + 1) \le 2 \log t$'dir. Demek ki $c = \frac{1}{11200 (5 + \log C)}$ ile genişlik en az $\frac{c \log\log t}{\log t}$'dir. $3 \le t \le t_0 + 1$ için sonlu sayıda sıfır vardır ve hepsi için $\beta < 1$'dir. Demek ki daha küçük bir $c > 0$, $t \ge 3$ için işler.
:::

::: solution exr:anzr-l-one-lower
1. $s = 1$'de @prop:anzr-bounds-l önermesinin 1. maddesi gereğince $\frac{1}{L(1, \chi)} = O(\log 2q) = O(\log q)$'dur. Ayrıca $L(1, \chi) > 0$'dır.
2. $s = 1$'de @eq:anzr-bounds-l gereğince $\frac{1}{L(1, \chi)} = O\big( \log 2q + \frac{1}{1 - \beta_1} \big)$'dir. $1 - \beta_1 \le \frac{c}{\log 2q}$ olduğundan birinci terim en çok bir sabit çarpı ikinci terimdir. Bu, alt sınırdır. Üst sınır, @prop:anzr-effective önermesinin ispatındaki gibi, @eq:anzr-derivative-l ile $L(1, \chi) = (1 - \beta_1) L'(\xi, \chi)$'dir. $\frac{c}{\log 2q} < \frac{1}{\log q}$ olduğundan $\xi > \beta_1$ noktasına izin vardır.
3. Varsa, @thm:anzr-page teoremindeki o tek karakteri dışarıda bırakın. $L(s, \chi)$'nin istisnai sıfırı yoksa 1. madde $L(1, \chi) \ge \frac{c'}{\log q} \ge \frac{c'}{\log Q}$ verir. İstisnai sıfırı varsa $1 - \beta_1 \ge \frac{c}{2 \log Q}$'dur ve 2. maddenin alt sınırı iddiayı verir. O alt sınır $q \ge 8$ olmasını gerektirmedi.
:::

::: solution exr:anzr-vallee-poussin
Davenport'un biçiminde akıl yürütme, @exr:anzr-product alıştırmasınınkidir. Bu, $(s - 1) \zeta(s)$'nin mertebesi $1$ olan bir tam fonksiyon olmasını, onun bütün sıfırları üzerinden çarpımını, fonksiyonel denklemi ve $\frac{\Gamma'}{\Gamma}$'nın büyüklüğünü gerektirir. Bizim ispatımız yalnızca $\sigma = 1$ yakınındaki disklerde $\zeta(s)$ için bir sınırı ve Euler çarpımını gerektirir. Çarpım daha iyi sabiti verir, çünkü bir yükseklikteki hatası $\frac12 \log t$'dir, bizim hatamız ise $32 \cdot \frac{7}{16} \log t = 14 \log t$'dir. Yerel formülü taşımak daha kolaydır: @thm:anzr-general-region bir sınırdan başka hiçbir şey gerektirmez ve her daha iyi sınırdan kazanç sağlar. Çarpım bu yolla kazanamaz, çünkü $\frac12 \log t$ terimi gama çarpanından gelir.
:::

::: solution exr:anzr-page-paper
1. $\beta_1$ bu sıfır olsun. @thm:anzr-page ve @prop:anzr-effective gereğince
$$ \frac{c_1}{\sqrt{q_1} \, \log^3 q_1} \le 1 - \beta_1 < \frac{c}{2 \log Q} , \qquad \text{dolayısıyla} \qquad \sqrt{q_1} \, \log^3 q_1 > \frac{2 c_1}{c} \log Q . $$
$q_1 \ge \log^2 Q = \log x$ ise iddia geçerlidir. Aksi hâlde $\log q_1 < 2 \log\log Q$ ve $q_1 \ge \big( \frac{c_1}{4c} \big)^2 \frac{\log^2 Q}{(\log\log Q)^6}$'dır. Burada $\log^2 Q = \log x$ ve $\log\log Q = \frac12 \log\log x$'tir.
2. Davenport'un 20. bölümündeki ve Kısım 8.2'deki biçimde: bütün $q \le e^{c' \sqrt{\log x}}$ ve $\gcd(a, q) = 1$ için $\psi(x; q, a)$, bir $O(x e^{-c'' \sqrt{\log x}})$ hatasıyla $\frac{x}{\varphi(q)}$'dur. @eq:anzr-two-terms içindeki ikinci terimi yalnızca $q_1$'in katları alır. Bütün sabitler etkindir. $q \le Q$ üzerinden bir toplamda $q_1$'in katları dışarıda bırakılır veya ayrıca sınırlanır. 1\. madde gereğince onlardan az sayıda, en çok $\frac{Q}{q_1}$ tane vardır.
:::

::: solution exr:anzr-compute
`examples/` klasöründe `go test ./T3/regions -run RealZeros -timeout 5h -v -args -limit 10000` komutunu çalıştırın. Üç süreçle yaklaşık on bir dakika sürdü. Hiçbir durum başarısız olmaz.

| $\lvert D \rvert \le$ | diskriminantlar | 1. adım yeter | $L$'nin değerleri | bir $D$ için en çok | $L$'nin en küçük değeri |
|---|---|---|---|---|---|
| $200$ | $122$ | $42$ | $346$ | $30$, $-163$'te | $0.0671$, $-163$'te |
| $1000$ | $607$ | $158$ | $2074$ | $30$, $-163$'te | $0.0671$, $-163$'te |
| $2000$ | $1218$ | $287$ | $4660$ | $67$, $-1411$'de | $0.0237$, $-1411$'de |
| $10000$ | $6086$ | $1157$ | $27299$ | $80$, $7213$'te | $0.0223$, $-2787$'de |

En küçük değer yavaşça azalır. Küçük bir değer, @ex:anzr-minus-163 örneğindeki gibi, $L(\frac12 + it, \chi_D)$'nin gerçek eksene yakın bir sıfırı ve küçük adımlar demektir. Metindeki sınırlar ispatlanmıştır. Yuvarlama hatalarını, ispatlanmamış olan $10^{-10}$ payı karşılar.
:::

::: solution exr:anzr-lean
Mathlib'de sınır, $r$ yerine $\|z\|$ ile vardır. $\frac{x}{R - x}$ ifadesi $[0, R)$ üzerinde $x$ ile büyür ve bu adımı `gcongr` taktiği ispatlar.

```lean
import Mathlib

open Metric

theorem real_part_bounds {f : ℂ → ℂ} {r R A : ℝ} {z : ℂ} (hr : 0 < r) (hrR : r < R)
    (hA : 0 < A) (hf : DifferentiableOn ℂ f (ball 0 R)) (hf0 : f 0 = 0)
    (hre : ∀ w ∈ ball (0 : ℂ) R, (f w).re ≤ A) (hz : ‖z‖ ≤ r) :
    ‖f z‖ ≤ 2 * r * A / (R - r) := by
  have hzR : z ∈ ball (0 : ℂ) R := mem_ball_zero_iff.mpr (hz.trans_lt hrR)
  have h : ‖f z‖ ≤ 2 * A * ‖z‖ / (R - ‖z‖) :=
    Complex.borelCaratheodory_zero hA hf hre (hr.trans hrR) hzR hf0
  calc ‖f z‖ ≤ 2 * A * ‖z‖ / (R - ‖z‖) := h
    _ ≤ 2 * A * r / (R - r) := by
      have : 0 < R - r := sub_pos.mpr hrR
      gcongr
    _ = 2 * r * A / (R - r) := by ring
```
:::
