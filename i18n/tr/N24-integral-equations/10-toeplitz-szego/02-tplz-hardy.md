---
title: Hardy uzayı
source: content/N24-integral-equations/10-toeplitz-szego/02-tplz-hardy.md
source_hash: "b36b2c77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T_n(a)$ matrisi, derecesi $n$'den küçük polinomlar üzerinde etki eder. Bütün polinomların içinde bulunduğu ve tam olan uzay, $L^2(\mathbb{T})$'nin bir alt uzayıdır. Bu kısım onu tanımlar ve birinci limit teoreminin gerektirdiği tek özelliği ispatlar: bu uzayın bir fonksiyonu büyük bir küme üzerinde küçük olamaz.

$L^2(\mathbb{T})$'nin iç çarpımı, ikinci yerde doğrusal olan $\langle f, g \rangle = \int \overline{f} g \, dm$'dir. $k \in \mathbb{Z}$ ile $z^k$ fonksiyonları ortonormal bir tabandır ve $f_k = \langle z^k, f \rangle$'dir (@thm:ltwo-riesz-fischer, @thm:ltwo-parseval-fejer).

::: definition def:tplz-hardy (Çemberin Hardy uzayı)
Aşağıdaki uzaya **çemberin Hardy uzayı** (Hardy space of the circle) denir:
$$ H^2 = \{ f \in L^2(\mathbb{T}) : f_k = 0 \text{, her indis için: } k < 0 \} . $$
$P$ harfi, $L^2(\mathbb{T})$'nin $H^2$ üzerine ortogonal izdüşümünü gösterir. $H^2$'deki sınırlı fonksiyonlar için $H^\infty = H^2 \cap L^\infty(\mathbb{T})$ yazarız.
:::

$H^2$ uzayı kapalıdır, çünkü $k < 0$ olan bütün $z^k$'lere ortogonal olan fonksiyonların kümesidir. $1, z, z^2, \dots$ kuvvetleri onun ortonormal bir tabanıdır. Demek ki $H^2$, polinomların $L^2(\mathbb{T})$'deki kapanışıdır ve
$$ P f = \sum_{k \ge 0} f_k z^k , \qquad \lVert f \rVert_2^2 = \sum_{k \ge 0} |f_k|^2 \quad (f \in H^2) . $$ {#eq:tplz-projection}

## Diskteki fonksiyonlar

Bir $f \in H^2$ fonksiyonunda yalnızca $k \ge 0$ olan kuvvetler vardır. Demek ki serisi çemberin içinde de anlamlıdır:
$$ f(z) = \sum_{k=0}^{\infty} f_k z^k , \qquad |z| < 1 . $$ {#eq:tplz-disc}
Katsayılar sınırlıdır, dolayısıyla seri yakınsar ve $f$, açık $\mathbb{D}$ diskinde holomorftur. Çember üzerindeki fonksiyon ile diskteki fonksiyon için aynı harfi kullanırız. $0 < r < 1$ için çember üzerinde $f_r(z) = f(rz)$ olsun.

::: proposition prop:tplz-boundary (Sınır değerleri) {lean="none: the library has no Hardy space of the circle"}
1. $f \in H^2$ ise $r \to 1$ iken $\lVert f_r - f \rVert_2 \to 0$'dır.
2. $F$, $\mathbb{D}$'de holomorf olsun ve her $r < 1$ için $\int |F_r|^2 \, dm \le C$ olsun. O zaman @eq:tplz-disc serisi $F$ olan tam olarak bir $f \in H^2$ vardır.
:::

::: proof
1. $f_r$ fonksiyonunun katsayıları $r^k f_k$'dir. Demek ki $\lVert f_r - f \rVert_2^2 = \sum_{k \ge 0} (1 - r^k)^2 |f_k|^2$'dir. Her terim 0'a yakınsar ve en çok $|f_k|^2$'dir; ayrıca $\sum_k |f_k|^2 < \infty$'dur. Toplamlar için @thm:mct-dominated gereğince toplam 0'a yakınsar.

2. $F(z) = \sum_{k \ge 0} c_k z^k$ olsun. Seri $|z| = r$ üzerinde düzgün yakınsar, dolayısıyla $F_r$'nin katsayıları $r^k c_k$'dir ve her $K$ için $\sum_{k \le K} r^{2k} |c_k|^2 \le C$'dir. Önce $r \to 1$, sonra $K \to \infty$ alın. Bu, $\sum_k |c_k|^2 \le C$ verir, dolayısıyla $f = \sum_k c_k z^k$, $H^2$'dedir. Katsayılar $f$'yi belirler.
:::

Demek ki çember üzerindeki fonksiyon, $f_r$ fonksiyonlarının $L^2$ anlamında limitidir. Kullandığımız tek “sınır değeri” anlamı budur. Hemen hemen her nokta için yarıçap boyunca limit de vardır, ama buna ihtiyacımız yok.

::: lemma lem:tplz-products (Çarpımlar) {lean="none: the library has no Hardy space of the circle"}
$f, g \in H^2$ olsun. O zaman $h = fg \in L^1(\mathbb{T})$'nin katsayıları şunlardır:
$$ h_n = \sum_{i=0}^{n} f_i g_{n-i} \quad (n \ge 0) , \qquad h_n = 0 \quad (n < 0) . $$
Özel olarak $h_0 = f_0 g_0$'dır. $g \in H^\infty$ ise $fg \in H^2$'dir.
:::

::: proof
$\overline{f}$ fonksiyonunun $i$'deki katsayısı $\overline{f_{-i}}$, $z^{-n} g$'ninki $g_{i+n}$'dir. Parseval eşitliği gereğince
$$ h_n = \int f \cdot z^{-n} g \, dm = \big\langle \overline{f}, z^{-n} g \big\rangle = \sum_{i \in \mathbb{Z}} f_{-i} \, g_{i+n} = \sum_{i \in \mathbb{Z}} f_i \, g_{n-i} . $$
Yalnızca $i \ge 0$ ve $n - i \ge 0$ olan terimler 0'dan farklıdır. $g$ sınırlıysa $fg \in L^2(\mathbb{T})$'dir ve $n < 0$ olan katsayıları 0'dır.
:::

İki kuvvet serisinin çarpımı kuralı gereğince, $fg$'ye ait olan diskteki fonksiyon, $f$'ye ve $g$'ye ait fonksiyonların çarpımıdır.

## Logaritma integrallenebilirdir

$L^2(\mathbb{T})$'deki bir fonksiyon bir yay üzerinde 0 olabilir. $H^2$'de, 0 fonksiyonu dışında, bu olanaksızdır.

::: theorem thm:tplz-log-integrable (Hardy uzayındaki bir fonksiyonun logaritması) {lean="none: the library has no Hardy space of the circle and does not have this theorem"}
$f \in H^2$ ve $f \ne 0$ olsun. O zaman $\log |f| \in L^1(\mathbb{T})$'dir. Özel olarak hemen hemen her yerde $f \ne 0$'dır. $f(0) \ne 0$ ise
$$ \log |f(0)| \le \int \log |f| \, dm . $$ {#eq:tplz-jensen-hardy}
:::

::: proof
Önce, $f(0) \ne 0$ olması için $z$'nin bir kuvvetine böleriz. O zaman Jensen formülü yarıçapı $r < 1$ olan çemberler üzerinde geçerlidir. Fatou lemması sınırı çemberin kendisine taşır. Lemma tek işaretli fonksiyonlar gerektirir, bu yüzden logaritmanın pozitif ve negatif kısımlarını farklı yollarla ele alırız.

*İndirgeme.* $f_m$, 0 olmayan ilk katsayı olsun. $z^{-m} f$ fonksiyonu $H^2$'dedir, çember üzerinde mutlak değeri $f$'ninkiyle aynıdır ve 0'daki değeri $f_m \ne 0$'dır. Bu yüzden bundan sonra $f(0) \ne 0$ olduğunu varsayarız.

*Diskin içindeki çemberler.* $f$'nin $\mathbb{D}$'deki sıfırları sayılabilir çokluktadır. Demek ki limiti 1 olan öyle $r_1 < r_2 < \dots$ yarıçapları vardır ki $f$'nin $|z| = r_n$ üzerinde sıfırı yoktur. @prop:tplz-boundary gereğince $L^2(\mathbb{T})$'de $f_{r_n} \to f$'dir ve @prop:lsp-riesz-subsequence gereğince hemen hemen her yerde $f_{r_n} \to f$ olduğunu varsayabiliriz. Jensen formülünde (@thm:ent-jensen) sıfırların terimleri negatif değildir. Demek ki
$$ \log |f(0)| \le \int \log |f_{r_n}| \, dm . $$ {#eq:tplz-jensen-inside}

*Pozitif kısım.* $x \ge 0$ için $\log^+ x = \max(\log x, 0)$ ve, $\log^- 0 = \infty$ ile, $\log^- x = \max(-\log x, 0)$ olsun. $x, y \ge 0$ için $\log^+ x \le x$ ve $|\log^+ x - \log^+ y| \le |x - y|$'dir, çünkü $\log$'un türevi $[1, \infty)$ üzerinde en çok 1'dir. Demek ki $\log^+ |f|$ integrallenebilirdir ve
$$ \int \log^+ |f_{r_n}| \, dm \longrightarrow \int \log^+ |f| \, dm , $$
çünkü fark en çok $\int |f_{r_n} - f| \, dm \le \lVert f_{r_n} - f \rVert_2$'dir.

*Negatif kısım.* @eq:tplz-jensen-inside içine $\log = \log^+ - \log^-$ koyun. Bu şunu verir:
$$ \int \log^- |f_{r_n}| \, dm \le \int \log^+ |f_{r_n}| \, dm - \log |f(0)| . $$
Hemen hemen her yerde, $f = 0$ olan noktalarda da, $\log^- |f_{r_n}| \to \log^- |f|$'dir. Fatou lemması (@thm:mct-fatou) gereğince
$$ \int \log^- |f| \, dm \le \int \log^+ |f| \, dm - \log |f(0)| < \infty . $$
Demek ki $\log |f|$ integrallenebilirdir. Son satır aynı zamanda @eq:tplz-jensen-hardy eşitsizliğidir.
:::

::: example ex:tplz-one-minus-z (1 - z fonksiyonu)
$f(z) = 1 - z$ olsun. Çemberin 1 noktasında 0'dır ve $\log |f|$ orada sınırlı değildir. Teorem, $\log |f|$'nin integrallenebilir olduğunu ve ortalamasının en az $\log |f(0)| = 0$ olduğunu söyler. Ortalamanın tam olarak 0 olduğunu gösteriyoruz.

$0 < r < 1$ ve $|z| = 1$ olsun. O zaman, çarpıp açınca görüldüğü gibi, $|1 - rz|^2 = (1 - r)^2 + r |1 - z|^2$'dir. $|1 - z|^2 \le 4$ olduğundan birinci terim en az $\frac{(1-r)^2}{4} |1 - z|^2$'dir. Bu şunu verir:
$$ |1 - rz| \ge \tfrac{1+r}{2} \, |1 - z| . $$
$\log |1 - rz| = - \operatorname{Re} \sum_{k \ge 1} \frac{r^k z^k}{k}$'nin ortalaması 0'dır. Demek ki $\log |1 - z|$'nin ortalaması en çok $\log \frac{2}{1+r}$'dir ve bu, $r \to 1$ için 0'a yakınsar.

$|c| < 1$ olan $c \in \mathbb{C}$ için $\log |1 - cz|$'nin ortalaması aynı seri gereğince yine 0'dır. $|c| > 1$ için çember üzerinde $|1 - cz| = |c| \, |1 - z^{-1} c^{-1}|$'dir ve ortalama $\log |c|$'dir. Demek ki her $c \in \mathbb{C}$ için $\int \log |1 - cz| \, dm = \log \max(1, |c|)$'dir. $|c| = 1$ durumu, $c = 1$'den bir dönmeyle çıkar.
:::

## Dış fonksiyonlar

Örneğin $1 - z$ için gösterdiği gibi, @eq:tplz-jensen-hardy içinde eşitlik olabilir. $1 - 2z$ için sol taraf 0, sağ taraf $\log 2$'dir. $1 - 2z$ fonksiyonunun diskte $\frac12$ sıfırı vardır, $1 - z$'nin ise orada sıfırı yoktur.

::: definition def:tplz-outer (Dış fonksiyon)
$f(0) \ne 0$ olan bir $f \in H^2$ fonksiyonuna, $\log |f(0)| = \int \log |f| \, dm$ ise, Hardy uzayında bir **dış fonksiyon** (outer function) denir.
:::

Bir dış fonksiyonun diskte sıfırı yoktur. $0 < |w| < 1$ ile $f(w) = 0$ olduğunu varsayın. $\beta(z) = \frac{z - w}{1 - \overline{w} z}$ olsun. Çember üzerinde mutlak değeri 1'dir. $\frac{f}{\beta}$ fonksiyonu $\mathbb{D}$'de holomorftur ve çemberin yakınında $|\beta| \ge \frac12$'dir. Demek ki @prop:tplz-boundary gereğince $\frac f\beta \in H^2$'dir ve çember üzerinde mutlak değeri $f$'ninkiyle aynıdır. 0'daki değerinin mutlak değeri $\frac{|f(0)|}{|w|}$'dir. Şimdi $\frac f\beta$ için @eq:tplz-jensen-hardy, $\log |f(0)| < \int \log |f| \, dm$ verir ve $f$ bir dış fonksiyon değildir.

Sıradaki sonuç, mutlak değeri verilmiş bir dış fonksiyon kurar. Birinci limit teoremi onu kullanır.

::: proposition prop:tplz-outer (Mutlak değeri verilmiş dış fonksiyonlar) {lean="none: the library has no outer functions"}
$u \in L^1(\mathbb{T})$, $e^u \in L^2(\mathbb{T})$ olan gerçek değerli bir fonksiyon olsun. $z \in \mathbb{D}$ için şöyle olsun:
$$ F(z) = \exp \Big( \int \frac{w + z}{w - z} \, u(w) \, dm(w) \Big) . $$ {#eq:tplz-outer}
O zaman $F$, çember üzerinde hemen hemen her yerde $|F| = e^u$ ve $F(0) = e^{\int u \, dm} > 0$ olan, $H^2$'deki bir dış fonksiyona aittir. $u \le C$ ise $|F| \le e^C$ ve $F \in H^\infty$'dur.
:::

::: proof
$|w| = 1$ için $\frac{w + z}{w - z} = 1 + 2 \sum_{k \ge 1} w^{-k} z^k$'dir ve seri $w$'ye göre düzgün yakınsar. Demek ki integral, $z$'nin bir kuvvet serisidir ve $F$, $\mathbb{D}$'de holomorftur. $\frac{w+z}{w-z}$'nin gerçek kısmı $\frac{1 - |z|^2}{|w - z|^2}$'dir. $|\zeta| = 1$ ile $z = r\zeta$ için bu, @prop:fejr-poisson-good içindeki $P_r$ Poisson çekirdeğinin $\zeta$ ile $w$ arasındaki açıda aldığı değerdir. Demek ki
$$ \log |F_r| = P_r * u . $$ {#eq:tplz-outer-poisson}
$P_r$ çekirdeği pozitiftir ve ortalaması 1'dir. Dışbükey $e^{2x}$ fonksiyonu için Jensen eşitsizliği (@prop:lsp-jensen) gereğince
$$ |F_r|^2 = e^{2 P_r * u} \le P_r * e^{2u} , \qquad \int |F_r|^2 \, dm \le \int e^{2u} \, dm . $$
@prop:tplz-boundary gereğince $F$ fonksiyonu $H^2$'nin bir elemanından gelir ve $L^2(\mathbb{T})$'de $F_r \to F$'dir. @thm:fejr-good-kernel gereğince $L^1(\mathbb{T})$'de $P_r * u \to u$'dur. İkisinin de hemen hemen her yerde yakınsadığı, limiti 1 olan bir yarıçap dizisi alırız. O zaman @eq:tplz-outer-poisson hemen hemen her yerde $|F| = e^u$ verir. $z = 0$ için @eq:tplz-outer içindeki integral $\int u \, dm = \int \log |F| \, dm$'dir, dolayısıyla $F$ bir dış fonksiyondur. $u \le C$ ise $P_r * u \le C$'dir, dolayısıyla $|F_r| \le e^C$'dir ve limitin sınırı aynıdır.
:::

$u = \frac12 \log a$ ile önerme ve teorem birlikte, hangi fonksiyonların mutlak değerlerin karesi olduğunu söyler. $L^1(\mathbb{T})$'deki bir $a \ge 0$ fonksiyonu, ancak ve ancak $\log a \in L^1(\mathbb{T})$ ise bir $f \in H^2$, $f \ne 0$ ile $|f|^2$'ye eşittir. $f$'yi dış fonksiyon alırsak $|f(0)|^2 = \exp \int \log a \, dm = G(a)$'dır. Bu, birinci limit teoreminin sabitidir.

Hemen hemen her yerde $|u| = 1$ olan bir $u \in H^\infty$ fonksiyonuna iç fonksiyon denir. Bir teoremi ispatsız ifade ediyoruz. Bu teorem [@douglas1998, Bölüm 6]'dadır.

::: theorem thm:tplz-inner-outer (İç ve dış çarpan) {lean="none: the library has no Hardy space, and the book states the theorem without a proof"}
$f \ne 0$ olan her $f \in H^2$, bir $u$ iç fonksiyonu ile bir $F$ dış fonksiyonunun $f = uF$ çarpımıdır. İki çarpan da mutlak değeri 1 olan bir sabit farkıyla tek türlü belirlidir.
:::

$f(z) = 1 - 2z$ için çarpanlar $u(z) = \frac{1 - 2z}{2 - z}$ ve $F(z) = 2 - z$'dir. Dış çarpanın çember üzerindeki mutlak değeri $f$'ninkiyle aynıdır ve 0'daki değeri olabilecek en büyük değerdir. İç fonksiyonlar N7'de, kaydırmanın kendi içine gönderdiği alt uzaylarla birlikte ortaya çıkmıştı (@thm:sptr-beurling).

::: check chk:tplz-hardy
1. $z^2$, $\overline{z}$, $2\cos\theta$ ve $\frac{1}{1 - z/2}$ fonksiyonlarından hangileri $H^2$'dedir?
2. Bir yayın gösterge fonksiyonu neden $H^2$'de değildir? $H^2$'de, mutlak değeri çemberin bir yarısında 1, öteki yarısında $\frac12$ olan bir fonksiyon var mıdır?
3. $f(z) = z + 3$ bir dış fonksiyon mudur? $z + \frac13$ bir dış fonksiyon mudur?
:::
