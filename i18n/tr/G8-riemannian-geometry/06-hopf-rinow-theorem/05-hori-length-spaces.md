---
title: "Uzunluk uzayları"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/05-hori-length-spaces.md
source_hash: "2f89df70"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hori-hopf-rinow içindeki (c)'den (b)'ye adım yalnızca uzaklıklardan ve kompakt kümelerden söz eder. Bu kısımda $(X, d)$ bir metrik uzaydır ve bir eğri, sürekli bir $c \colon [a, b] \to X$ dönüşümüdür.

::: definition def:hori-length-space (Uzunluk uzayı)
Bir $c \colon [a, b] \to X$ eğrisinin uzunluğu, bütün $a = t_0 \le t_1 \le \dots \le t_m = b$ bölüntüleri üzerinden şudur:
$$ L(c) = \sup \sum_{i = 1}^{m} d(c(t_{i-1}), c(t_i)) \in [0, \infty] , $$ {#eq:hori-length}
Bir $X$ metrik uzayında bütün $x, y \in X$ için $d(x, y)$ uzaklığı, $x$'ten $y$'ye giden eğrilerin uzunluklarının infimumu ise $X$'e **uzunluk uzayı** (length space) denir.
:::

Her metrik uzayda, tek adımlı bölüntü gereğince $L(c) \ge d(c(a), c(b))$'dir. $\mathbb{R}^2$'deki çember, $\mathbb{R}^2$'nin uzaklığıyla bir uzunluk uzayı değildir: antipodal noktaların uzaklığı $2$'dir, ama aralarındaki eğrilerin uzunluğu en az $\pi$'dir. Bir küpün yüzeyi, uzaklığı uzunlukların infimumu olmak üzere, bir uzunluk uzayıdır.

Bağlantılı bir $M$ Riemann manifoldu bir uzunluk uzayıdır ve parçalı pürüzsüz bir eğri için yeni uzunluk eskisidir. Gerçekten, $\ell(t)$, $c$'nin $[a, t]$ üzerindeki yeni uzunluğu olsun. $h > 0$ için $d(c(t), c(t + h)) \le \ell(t + h) - \ell(t) \le \int_t^{t + h} |c'|$'dür. $h$'ye bölün ve $h \to 0$ alın. @exr:rgeo-distance gereğince iki taraf da $|c'(t)|$'ye gider. Demek ki sonlu sayıdaki köşeler dışında $\ell' = |c'|$'dür.

::: lemma lem:hori-semicontinuous (Limitte uzunluklar)
$c_k \colon [a, b] \to X$ eğrileri, $[a, b]$'nin her noktasında $c$ eğrisine yakınsasın. O zaman $L(c) \le \liminf_k L(c_k)$'dir.
:::

::: proof
Sabit tutulan bir bölüntü için, @eq:hori-length içindeki $c$ toplamı $c_k$ toplamlarının limitidir, dolayısıyla en çok $\liminf_k L(c_k)$'dir. Bütün bölüntüler üzerinden supremum alın.
:::

Uzunluk limitte düşebilir. $[0, 1]$ üzerinde, $k$ dişi olan ve eğimi $\pm 1$ olan zikzak eğrilerin uzunluğu $\sqrt{2}$'dir ve bunlar uzunluğu $1$ olan bir doğru parçasına yakınsar.

::: theorem thm:hori-cohn-vossen (Cohn-Vossen)
$X$, metrik uzay olarak tam ve yerel kompakt olan bir uzunluk uzayı olsun.

1. $X$'in her kapalı ve sınırlı alt kümesi kompakttır.
2. Bütün $x, y \in X$ için, $x$'ten $y$'ye giden ve bütün $s, t$ için $d(c(s), c(t)) = |s - t| \, d(x, y)$ olan bir $c \colon [0, 1] \to X$ eğrisi vardır. Özel olarak $L(c) = d(x, y)$'dir.
:::

::: proof
Bir adımı birkaç kez kullanıyoruz. (*) $d(p, x) > r > 0$ ve $\eta > 0$ olsun. O zaman $d(p, y) = r$ ve $d(y, x) < d(p, x) - r + \eta$ olan bir $y$ vardır. Bunu görmek için $p$'den $x$'e giden, uzunluğu $d(p, x) + \eta$'dan küçük olan bir eğri alın. Bu eğri üzerinde $p$'den uzaklık bir $y$ noktasında $r$ değerini alır. $y$'den önceki parçanın uzunluğu en az $r$'dir, dolayısıyla geri kalanı $d(p, x) - r + \eta$'dan kısadır.

*Madde 1.* $p \in X$'i sabit tutun. Bütün $\bar{B}_r(p)$'lerin kompakt olduğunu göstermek yeter. $R$, bunun geçerli olduğu $r > 0$ sayılarının supremumu olsun. $X$ yerel kompakt olduğundan $R > 0$'dır. $R < \infty$ olduğunu varsayalım.

*$R$ yarıçaplı yuvar kompakttır.* Tam bir uzayın kapalı bir alt kümesidir, dolayısıyla tamdır. $0 < \varepsilon < R$ olan her $\varepsilon$ için onu $2\varepsilon$ yarıçaplı sonlu sayıda yuvarın örttüğünü gösteriyoruz. $\bar{B}_{R - \varepsilon/2}(p)$ yuvarı kompakttır, dolayısıyla onun sonlu sayıda $y_1, \dots, y_m$ noktası vardır ki her noktası bunlardan birine $\varepsilon$'dan yakındır. $x \in \bar{B}_R(p)$ olsun. $r = R - \frac{\varepsilon}{2}$ ve $\eta = \frac{\varepsilon}{2}$ ile (*) gereğince, küçük yuvarın $d(y, x) < \varepsilon$ olan bir $y$ noktası vardır ya da $x$'in kendisi küçük yuvardadır. Dolayısıyla bir $i$ için $d(x, y_i) < 2\varepsilon$'dur. Her $\varepsilon$ için böyle sonlu örtüleri olan tam bir metrik uzay kompakttır.

*Daha büyük bir yuvar kompakttır.* $\bar{B}_R(p)$'nin her noktasının kompakt bir komşuluğu vardır. Bunların sonlu sayıda tanesinin içleri $\bar{B}_R(p)$'yi örter. $V$ bu içlerin birleşimi olsun. $V$ açıktır ve kompakt bir $U$ kümesinin içindedir. Kompakt $\bar{B}_R(p)$ kümesinin noktalarından $X \setminus V$'ye uzaklığın pozitif bir $2\eta$ alt sınırı vardır. ($V = X$ ise $\eta = 1$ alın.) $d(p, x) \le R + \eta$ olsun. $r = R$ ile (*) gereğince $d(y, x) < 2\eta$ olan bir $y \in \bar{B}_R(p)$ noktası vardır, dolayısıyla $x \in V$'dir. Demek ki $\bar{B}_{R + \eta}(p)$, $U$'nun kapalı bir alt kümesidir, dolayısıyla kompakttır. Bu, $R$'nin seçimiyle çelişir.

*Madde 2.* $x \ne y$ ve $\ell = d(x, y)$ olsun. Önce bir *orta nokta*, yani $d(x, z) = d(z, y) = \frac{\ell}{2}$ olan bir $z$ noktası buluyoruz. $p = x$ ile (*) gereğince $d(x, z_k) = \frac{\ell}{2}$ ve $d(z_k, y) < \frac{\ell}{2} + \frac1k$ olan $z_k$ noktaları vardır. 1\. madde gereğince bir alt dizinin bir $z$ limiti vardır. O zaman $d(x, z) = \frac{\ell}{2}$ ve $d(z, y) \le \frac{\ell}{2}$'dir ve üçgen eşitsizliği eşitliği verir.

Şimdi $c(0) = x$, $c(1) = y$ olsun, $c(\frac12)$, $x$ ile $y$'nin bir orta noktası olsun ve komşularının arasındaki $c(\frac14)$ ve $c(\frac34)$ ile böyle devam edin (@fig:hori-length-space). Bu, $c$'yi $[0, 1]$'deki bütün $j/2^n$ sayılarının $D$ kümesi üzerinde tanımlar. $n$ düzeyindeki komşuların uzaklığı $\ell/2^n$'dir. Dolayısıyla $s, t \in D$ için $d(c(s), c(t)) \le |s - t| \, \ell$'dir. Bu, bir $s < t$ için bir eşitlik olmasaydı $d(x, y)$, $s\ell + (t - s)\ell + (1 - t)\ell = \ell$'den küçük olurdu. Demek ki bir eşitliktir. $X$ tam ve $D$, $[0, 1]$'de yoğun olduğundan $c$, $[0, 1]$ üzerinde aynı eşitliği sağlayan sürekli bir dönüşüme genişler. @eq:hori-length içindeki her toplam $\ell$'dir, dolayısıyla $L(c) = \ell$'dir.
:::

::: figure fig:hori-length-space {fig=g8-hori-length-space width=1.0}
Orta noktalar, kenarı $1$ olan bir küpün yüzeyi üzerinde, bir yüzün $x$ ortasından karşı yüzün bir $y$ köşesine bir en kısa yol kurar. Uzaklık $\frac{\sqrt{10}}{2} = 1.581$'dir. (a) Bir orta nokta. (b) Üç nokta. (c) Yedi nokta ve limit yol.
:::

Yerel kompaktlıktan da tamlıktan da vazgeçilemez. Delinmiş düzlem yerel kompakttır ve tam değildir. Tam bir uzunluk uzayı olan sonsuz boyutlu bir Hilbert uzayında kapalı yuvarlar kompakt değildir.

Bir Riemann manifoldu için teorem, (c)'den (b)'ye adımı ve en kısa eğrileri yeniden verir. Bütün zamanlar için tanımlı jeodeziklerden söz eden (a)'yı ve (d)'yi içermez. Yerel kompakt uzunluk uzayları için, tek bir noktadan çıkan en kısa eğriler üzerinde bir koşul içeren bir biçim de vardır [@bishop2013, Kısım 8].

Bir manifold üzerinde, bir türev varsaymadığımız hâlde, bu anlamda uzaklıkları koruyan eğriler jeodeziktir.

::: lemma lem:hori-metric-geodesic (Uzaklıkları koruyan eğriler)
$M$ bağlantılı bir Riemann manifoldu, $I$ bir aralık ve $\sigma \ge 0$ olsun. $c \colon I \to M$ öyle bir dönüşüm olsun ki her $t_0 \in I$'nın $I$ içinde, kendisindeki bütün $s, t$ noktaları için $d(c(s), c(t)) = \sigma |s - t|$ olan bir komşuluğu olsun. O zaman $c$, hızı $\sigma$ olan bir jeodeziktir.
:::

::: proof
$\sigma = 0$ için $c$ dönüşümü sabittir. $\sigma > 0$ ve $t_0 \in I$ olsun ve $W \ni c(t_0)$'ı ve $\varepsilon$'u @lem:rgeo-uniformly-normal lemmasından alın. $s < u$, $t_0$'a yakın olsun ve $c([s, u]) \subset W$ olsun. $\gamma \colon [s, u] \to M$, $c(s)$'den $c(u)$'ya en kısa jeodezik olsun. @thm:rgeo-locally-shortest gereğince $\gamma$, bunlar arasındaki biricik sabit hızlı, parçalı pürüzsüz en kısa eğridir. $s < t < u$ için $c(s)$'den $c(t)$'ye ve $c(t)$'den $c(u)$'ya giden en kısa jeodezikleri birleştirin. Toplam uzunluk $\sigma(t - s) + \sigma(u - t) = d(c(s), c(u))$'dur. Demek ki bu eğri, parametresi farkıyla, $\gamma$'dır ve $c(t)$, $\gamma$'nın $c(s)$'ye $\sigma(t - s)$ uzaklığındaki noktasıdır. Dolayısıyla $c(t) = \gamma(t)$'dir. Bu bütün $t \in [s, u]$ için geçerlidir ve $[s, u]$, $I$ içinde $t_0$ çevresindeki herhangi bir küçük aralık olabilir.
:::

::: check chk:hori-length-spaces
1. $\mathbb{R}^2$, $|x_1 - y_1| + |x_2 - y_2|$ uzaklığıyla bir uzunluk uzayı mıdır? İki nokta arasındaki en kısa eğri biricik midir?
2. $\mathbb{Q}$ kümesi olağan uzaklıkla bir uzunluk uzayı mıdır?
3. 1\. maddenin ispatı, $X$'in tam olduğunu nerede kullanır?
:::
