---
title: "Küre teoremleri"
source: content/G8-riemannian-geometry/09-comparison-theorems/07-rtop-sphere.md
source_hash: "94fed35d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küre üzerinde her $p$ noktasının tek bir en uzak $q$ noktası vardır ve meridyenler boyunca akış $p$'den $q$'ya gider. Bu kısım, $K \ge 1$ olan ve çapı $\frac{\pi}{2}$'den büyük olan her tam manifold üzerinde böyle bir akış bulur.

## Bir uzaklık fonksiyonunun kritik noktaları

$M$ tam ve bağlantılı, $p \in M$ ve $x \ne p$ olsun. $d(p, \cdot)$ fonksiyonu kesim noktaları kümesi üzerinde pürüzsüz değildir. Ama hangi yönlerde azaldığını biliyoruz: $p$'ye giden en kısa jeodezikler boyunca. $\Gamma_x \subset T_xM$, $x$'ten $p$'ye giden bütün birim hızlı en kısa jeodeziklerin başlangıç vektörlerinin kümesi olsun. Kompakttır ve boş değildir.

::: definition def:rtop-critical (Kritik nokta)
Her $v \in T_xM$ için $\langle u, v \rangle \ge 0$ olan bir $u \in \Gamma_x$ varsa $x$ noktasına, $d(p, \cdot)$ için, **uzaklık fonksiyonunun kritik noktası** (critical point of a distance function) denir. $p$'nin kendisine de kritik denir. Öbür noktalar *düzenli*dir.
:::

Demek ki $x$ ancak ve ancak, $\langle u, v \rangle < 0$ koşulunu bütün $u \in \Gamma_x$ ile birden sağlayan bir $v$ varsa düzenlidir (@fig:rtop-critical). O zaman $v$ yönünde $p$'den uzaklaşabiliriz.

::: lemma lem:rtop-berger-max (Berger)
$d(p, \cdot)$'nin bir $q \ne p$ noktasında yerel maksimumu varsa $q$, $p$ için kritiktir.
:::

::: proof
$v \in T_qM$ bir birim vektör ve $c(t) = \exp_q(tv)$ olsun. $t_j > 0$ olan $t_j \to 0$ için $u_j$, $c(t_j)$'den $p$'ye bir $\sigma_j$ en kısa jeodeziğinin başlangıç vektörü olsun ve bir alt dizi için $u_j \to u$ olsun. O zaman $u \in \Gamma_q$'dur. $\theta_j$, $u_j$ ile, $q$'ya geri dönüş yönü olan $-c'(t_j)$ arasındaki açı olsun. Küçük bir $s > 0$'ı sabitleyin. $\sigma_j(s)$'den uzaklık $q$'nun yakınında pürüzsüzdür ve sınırları $j$'ye bağlı değildir. Dolayısıyla
$$ d(p, q) \le d(p, c(t_j)) - s + d(\sigma_j(s), q) \le d(p, c(t_j)) - t_j \cos\theta_j + C t_j^2 . $$ {#eq:rtop-berger-max}
Büyük $j$ için $d(p, c(t_j)) \le d(p, q)$'dur, dolayısıyla $\cos\theta_j \le Ct_j$'dir. Limitte $\langle u, -v \rangle \le 0$'dır.
:::

::: example ex:rtop-torus-critical (Kare simit)
$\mathbb{R}^2/\mathbb{Z}^2$ üzerinde $p = 0$ olsun. Kesim noktaları kümesinin dışındaki bir noktanın yalnızca tek bir $u$'su vardır, dolayısıyla düzenlidir. Kesim noktaları kümesi üzerinde (@ex:svar-cut-examples), $0 < |y| < \frac12$ olan bir $(\frac12, y)$ noktasının iki $u$ vektörü vardır ve ikisinin de $-y$ yönünde bir bileşeni vardır. Dolayısıyla düzenlidir. $y = 0$ için iki vektör zıttır ve nokta kritiktir. Dört vektörü olan $(\frac12, \frac12)$ noktası da kritiktir. Demek ki dört kritik nokta vardır: $0$, $(\frac12, 0)$, $(0, \frac12)$ ve $(\frac12, \frac12)$.
:::

::: figure fig:rtop-critical {fig=g8-rtop-critical width=1.0}
$p$ hücrenin köşelerinde olmak üzere kare simit. Oklar $\Gamma_x$'in vektörleri, doğru parçaları ise $p$'ye giden en kısa jeodeziklerdir. (a) $(\frac12, 0)$ noktası ve $(\frac12, \frac12)$ orta noktası kritiktir: hiçbir yarı düzlemin iç bölgesi bütün okları içermez. (b) Kesim noktaları kümesi üzerindeki $(\frac12, 0.3)$ noktası ve $(0.3, 0.7)$ noktası düzenlidir. Bütün oklar kesikli doğrunun aynı tarafındadır.
:::

## Grove ve Shiohama teoremi

Bir **küre teoremi** (sphere theorem), eğrilik ve büyüklük üzerindeki sınırlardan bir manifoldun küre olduğu sonucunu çıkarır.

::: theorem thm:rtop-grove-shiohama (Grove ve Shiohama)
$M$, boyutu $n \ge 2$ olan, $K \ge 1$ ve $\operatorname{diam} M > \frac{\pi}{2}$ olan tam ve bağlantılı bir Riemann manifoldu olsun. O zaman $M$, $S^n$'ye homeomorftur.
:::

::: proof
*Plan: uzaklığı en büyük olan iki $p$ ve $q$ noktası alın. Toponogov teoremi gereğince başka hiçbir nokta kritik değildir. Demek ki $M \setminus \{p, q\}$ üzerinde, akışı $p$'den $q$'ya giden bir vektör alanı vardır (@fig:rtop-sphere).*

@thm:svar-bonnet-myers gereğince $M$ kompakttır. $D = \operatorname{diam} M = d(p, q) > \frac{\pi}{2}$ olsun.

*Adım 1. Üçüncü bir noktadaki açı.* $a = d(x, p)$ ve $b = d(x, q)$ ile $x \ne p, q$ olsun. $u \in \Gamma_x$ olsun, $u'$, $x$'ten $q$'ya bir en kısa jeodeziğin başlangıç vektörü olsun ve $\alpha$ aralarındaki açı olsun. $\alpha > \frac{\pi}{2}$ olduğunu iddia ediyoruz. @thm:rtop-toponogov ve $k = 1$ için @eq:rtop-cosines gereğince
$$ \cos D \ge \cos a \cos b + \sin a \sin b \cos\alpha . $$ {#eq:rtop-angle}
Burada $0 < a, b \le D$ ve $\cos D < 0$'dır. $\cos\alpha \ge 0$ olduğunu varsayalım. O zaman $\cos a \cos b \le \cos D < 0$'dır. Dolayısıyla $a$ ve $b$'den biri, bu $a$ olsun, $\frac{\pi}{2}$'den küçük, öbürü ise büyüktür. $b \le D$ olduğundan $\cos b \ge \cos D$'dir, ama $a > 0$ olduğu için $|\cos b| \cos a < |\cos b| \le |\cos D|$'dir. Dolayısıyla $\cos a \cos b > \cos D$'dir; bu bir çelişkidir.

Buradan $q$'nun, $p$'ye uzaklığı $D$ olan biricik nokta olduğu çıkar: böyle bir başka $x$ noktası @lem:rtop-berger-max gereğince kritik olurdu. O zaman $v = u'$ için $\langle u, u' \rangle \ge 0$ olan bir $u \in \Gamma_x$ olurdu. Aynı biçimde hiçbir $x \ne p, q$, $p$ için ya da $q$ için kritik değildir.

*Adım 2. Bir vektör alanı.* $2\varepsilon < \operatorname{inj}(M)$ ve $4\varepsilon < D$ olan bir $\varepsilon > 0$ alın. $M \setminus \{p, q\}$ üzerinde, şunu sağlayan pürüzsüz bir $X$ alanına ihtiyacımız var:
$$ \langle X(x), u \rangle < 0 \qquad \text{bütün noktalar için: } x \ne p, q \text{ ve bütün vektörler için: } u \in \Gamma_x , $$ {#eq:rtop-field}
ve bu alan $0 < d(p, x) \le \varepsilon$ için $\operatorname{grad} d(p, \cdot)$, $0 < d(q, x) \le \varepsilon$ için $-\operatorname{grad} d(q, \cdot)$ olmalıdır.

$x_0 \ne p, q$ için $Y$, $x_0$'ın yakınında, $u'$ adım 1'deki gibi olmak üzere, $Y(x_0) = u'$ olan pürüzsüz bir alan olsun. O zaman $x$, $x_0$'ın küçük bir $N$ komşuluğundaysa bütün $u \in \Gamma_x$ için $\langle Y, u \rangle < 0$'dır. Değilse $\langle Y, u_j \rangle \ge 0$ olan $x_j \to x_0$ ve $u_j \in \Gamma_{x_j}$ vardır. $u_j$'lerin bir limiti $\Gamma_{x_0}$'dadır; bu, adım 1 ile çelişir. $d(p, x_0) > \varepsilon$ ve $d(q, x_0) > \varepsilon$ ise $N$'yi iki kapalı yuvarın dışında seçin. Bu $N$'ler, $0 < d(p, x) < 2\varepsilon$ ve $0 < d(q, x) < 2\varepsilon$ kümeleri ve onların radyal alanlarıyla birlikte, $M \setminus \{p, q\}$'yu örter. Birinci küme üzerinde $\Gamma_x = \{-\operatorname{grad} d(p, \cdot)\}$, ikincisi üzerinde ise $-\operatorname{grad} d(q, \cdot) = u'$'dür. Dolayısıyla radyal alanlar da @eq:rtop-field koşulunu sağlar. @eq:rtop-field koşulu $X$'e göre dışbükeydir. Birimin bir ayrışımıyla yapıştırın (@thm:pou-partition-exists). $\varepsilon$ yarıçaplı kapalı yuvarlar üzerinde örtünün yalnızca tek bir kümesi hesaba katılır, dolayısıyla $X$ orada radyal alandır.

*Adım 3. Akış $p$'den uzaklaşır.* $M_\varepsilon$, $d(p, x) \ge \varepsilon$ ve $d(q, x) \ge \varepsilon$ olan bütün $x$'lerin kompakt kümesi olsun. $x \in M_\varepsilon$ olan bütün $u \in \Gamma_x$'lerin kümesi kompakttır, dolayısıyla öyle bir $\mu > 0$ vardır ki bu küme üzerinde $\langle X, u \rangle \le -\mu$'dür. $\varphi(t)$, $X$'in $M_\varepsilon$ içindeki bir akış çizgisi ve $h(t) = d(p, \varphi(t))$ olsun. Şunu iddia ediyoruz:
$$ h(t) - h(t_1) \ge \mu (t - t_1) \qquad \text{şu değerler için: } t \ge t_1 . $$ {#eq:rtop-growth}
$t$'yi sabitleyin, $u \in \Gamma_{\varphi(t)}$ olsun ve $\sigma$, $\sigma'(0) = u$ ile $p$'ye giden en kısa jeodezik olsun. Küçük bir $s > 0$ için $\eta = d(\sigma(s), \cdot)$ fonksiyonu $\varphi(t)$'nin yakınında pürüzsüzdür ve oradaki gradyanı $-u$'dur. Dolayısıyla küçük $\tau > 0$ için
$$ h(t - \tau) \le h(t) - s + \eta(\varphi(t - \tau)) = h(t) + \tau \langle X, u \rangle + O(\tau^2) \le h(t) - \mu\tau + O(\tau^2) . $$
Demek ki her $\mu_1 < \mu$ için $h(t) - \mu_1 t$ fonksiyonu $t$'de, küçük $\tau > 0$ olan bütün $t - \tau$'lardakinden büyüktür. $[t_1, t_2]$ üzerinde sürekli olan ve bu özelliği her $t > t_1$'de taşıyan bir fonksiyonun, $t_1$'deki değerin altında değeri yoktur. Çünkü $[t_1, t_2]$ üzerindeki minimum $m$'de olsun. $m > t_1$ ise $m$'den az önce daha küçük değerler vardır. Bu, @eq:rtop-growth eşitsizliğini $\mu_1$ için, sonra da $\mu$ için ispatlar.

*Adım 4. Homeomorfizma.* Bir $\omega \in T_pM$ birim vektörü için $\varphi_\omega$, $0 < t \le \varepsilon$ için $\varphi_\omega(t) = \exp_p(t\omega)$ olan akış çizgisi olsun. $\varepsilon$'dan sonra $p$'ye uzaklık bir daha $\varepsilon$'un altına inmez, çünkü alan orada radyaldir. @eq:rtop-growth gereğince çizgi $M_\varepsilon$'u $\varepsilon + \frac{D}{\mu}$ anından önce terk eder. Demek ki $q$ çevresindeki $\varepsilon$ yarıçaplı yuvara girer ve orada bir yarıçap boyunca $q$'ya gider. $q$'ya sonlu bir $T(\omega)$ anında ulaşır. Tersine, $x \ne p, q$ olsun. Yine @eq:rtop-growth gereğince, $x$'ten geçen akış çizgisi zamanda geriye doğru $M_\varepsilon$'u terk eder. Bunu yalnızca $p$ çevresindeki yuvarın içine doğru yapabilir, dolayısıyla $p$'den gelir. Demek ki her $x \ne p, q$, tam olarak bir $\omega$ ve bir $t \in (0, T(\omega))$ için $\varphi_\omega(t)$'dir.

$\varphi_\omega$'nın $q$ çevresindeki yuvara girdiği an $\omega$'ya sürekli olarak bağlıdır, çünkü akış süreklidir ve $X$, yuvarın sınırına ortogonaldir. Demek ki $T$ süreklidir. $S$, $T_pM$'nin birim küresi olsun. Şöyle tanımlayın:
$$ \Psi \colon S \times [0, 1] \to M , \qquad \Psi(\omega, s) = \varphi_\omega(s \, T(\omega)) , \quad \Psi(\omega, 0) = p , \ \Psi(\omega, 1) = q . $$ {#eq:rtop-homeo}
Süreklidir: $s = 0$'ın yakınında $d(p, \Psi(\omega, s)) = s \, T(\omega)$, $s = 1$'in yakınında ise $d(q, \Psi(\omega, s)) = (1 - s) T(\omega)$'dır. Örtendir. Yalnızca $s = 0$ olan noktaları birbirine ve $s = 1$ olan noktaları birbirine yapıştırır. $S \times [0, 1]$'den $T_pM \times \mathbb{R}$'nin birim küresine giden $(\omega, s) \mapsto (\sin(\pi s) \, \omega, \cos(\pi s))$ dönüşümü örtendir ve aynı noktaları yapıştırır. Demek ki dönüşümlerden birini öbürüne götüren birebir örten bir $S^n \to M$ dönüşümü vardır. İki dönüşüm de kompakt bir uzaydan bir Hausdorff uzayı üzerine süreklidir, dolayısıyla ikisi de bölüm dönüşümüdür. Bu nedenle birebir örten dönüşüm iki yönde de süreklidir.
:::

::: figure fig:rtop-sphere {fig=g8-rtop-sphere width=1.0}
$K \ge 1.0754$ olan, yarı eksenleri $0.7$, $0.75$, $0.9$ olan elipsoit. (a) $p$ ve $q$ kutuplarının uzaklığı $2.5231$'dir. Kalın çizgiler, @eq:rtop-field koşulunu sağlayan $X = -\operatorname{grad} z$ alanının akış çizgileridir. (b) Bu çizgilerin üçü boyunca, $s$ yay uzunluğuyla, $X$ ile $p$'ye giden en kısa jeodezik arasındaki açı $\frac{\pi}{2}$'nin üstünde kalır.
:::

::: example ex:rtop-half-pi ($\frac{\pi}{2}$ sınır değeri)
$n \ge 2$ için, $1 \le K \le 4$ olan $\mathbb{C}P^n$ uzayının çapı $\frac{\pi}{2}$'dir (@ex:svar-cut-examples) ve bu uzay $S^{2n}$'ye homeomorf değildir, çünkü $2$ derecesindeki homolojisi $0$ değildir. $K = 1$ olan $\mathbb{R}P^n$'nin çapı da $\frac{\pi}{2}$'dir. Demek ki çap $\frac{\pi}{2}$'ye eşitse teorem geçersizdir (@exr:rtop-diameter-limit).
:::

## Kıstırılmış eğrilik

Eğriliği pozitif olan bir Riemann manifoldunda bütün $\sigma$ ve $\sigma'$ düzlemleri için, farklı noktalarda da, $K(\sigma) \ge \delta \, K(\sigma')$ ise manifoldun eğriliğine $\delta$ ile **kıstırılmış eğrilik** (pinched curvature) denir. Eşitsizlik kesinse manifold *kesin* $\delta$-kıstırılmıştır. Metriğin bir sabitle çarpılmasından sonra bu, $\delta \le K \le 1$ demektir.

::: theorem thm:rtop-sphere (Rauch, Berger ve Klingenberg küre teoremi)
$M$, boyutu $n \ge 2$ olan, $\frac14 < K \le 1$ olan kompakt ve basit bağlantılı bir Riemann manifoldu olsun. O zaman $M$, $S^n$'ye homeomorftur.
:::

::: proof
Kompakt bir manifoldun düzlemlerinin kümesi kompakttır, dolayısıyla $K$'nin bir en küçük değeri $\delta > \frac14$ vardır. Basit bağlantılı bir manifold yönlendirilebilirdir: yönlendirme çift örtüsü (@prop:stk-double-cover) bağlantılı olamaz. $n$ çift sayı ise @thm:rtop-klingenberg gereğince $\operatorname{inj}(M) \ge \pi$'dir. $n$ tek sayı ise Klingenberg'in @sec:rtop-klingenberg kısmındaki, ispatlamadığımız ifadesini kullanıyoruz. Bir nokta ile onun bir kesim noktası arasındaki uzaklık en az $\operatorname{inj}(M)$'dir, dolayısıyla $\operatorname{diam} M \ge \pi$'dir. Metriği $\delta$ ile çarpın. Şimdi $K \ge 1$ ve $\operatorname{diam} M \ge \pi\sqrt{\delta} > \frac{\pi}{2}$'dir. İddia @thm:rtop-grove-shiohama teoremidir.
:::

$\mathbb{C}P^n$'nin $\frac14 \le K \le 1$ olan metriği, $\frac14$'ün dahil edilemeyeceğini gösterir. $\mathbb{R}P^n$ üzerinde $K = 1$'dir, dolayısıyla “basit bağlantılı” gereklidir.

::: example ex:rtop-spheroid-pinching (Sferoitler)
$c \ge 1$ olmak üzere, yarı eksenleri $1, 1, c$ olan sferoit üzerinde eğrilik, $1 \le w \le c$ ile, $\frac{c^2}{w^4}$'tür (@ex:rcur-spheroid). Demek ki $c^{-2}$'den $c^2$'ye gider ve kıstırma $c^{-4}$'tür. $c < \sqrt2$ için $\frac14$'ten büyüktür.
:::

::: check chk:rtop-sphere
1. $S^n$'nin hangi noktaları $p$ için kritiktir? $\mathbb{R}P^2$ üzerinde hangileri kritiktir?
2. @thm:rtop-grove-shiohama ispatı, çapın $\frac{\pi}{2}$'den büyük olmasını nerede kullanır?
3. Boyutu $4$ olan kompakt ve basit bağlantılı bir $M$ için $1 \le K \le 3.9$'dur. $M$ nedir?
:::
