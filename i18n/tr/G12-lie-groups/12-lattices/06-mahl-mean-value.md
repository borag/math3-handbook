---
title: "Siegel ortalama değer teoremi"
source: content/G12-lie-groups/12-lattices/06-mahl-mean-value.md
source_hash: "19174cd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılıştaki soruya dönüyoruz. $X_n$ üzerindeki $\lambda_1$ dağılımı @thm:mahl-finite-volume gereğince vardır ve onunla açma yoluyla hesap yapabiliriz.

::: theorem thm:mahl-siegel-formula (Siegel ortalama değer teoremi) {lean="none: not in Mathlib"}
$n \ge 2$ olsun ve $f \ge 0$, $\mathbb{R}^n$ üzerinde bir Borel fonksiyonu olsun. O zaman
$$ \int_{X_n} \sum_{v \in \Lambda, \, v \ne 0} f(v) \, d\lambda_1(\Lambda) = \int_{\mathbb{R}^n} f(x) \, dx . $$ {#eq:mahl-siegel-formula}
Toplam yalnızca $\Lambda$'nın ilkel vektörleri üzerindense sağ taraf $\frac{1}{\zeta(n)}\int f(x) \, dx$'tir; burada $\zeta(n) = \sum_{m \ge 1} m^{-n}$'dir.
:::

::: proof
Teoremi $n = 2$ için ispatlıyoruz. Siegel'in bütün $n$'ler için ispatı [@siegel1945b] içindedir; ayrıca bkz. [@macbeathrogers1958].

$G = SL(2, \mathbb{R})$ ve $\Gamma = SL(2, \mathbb{Z})$ olsun ve $U \subset \Gamma$, $m \in \mathbb{Z}$ olan $u_m = \begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$ matrislerinin grubu olsun. $\mathbb{Z}^2$'nin her ilkel vektörü, bir $\gamma \in \Gamma$'nın birinci sütunu olan $\gamma e_1$'dir ve $\gamma e_1 = \gamma'e_1$ ancak ve ancak $\gamma' \in \gamma U$ ise geçerlidir.

$x = n_{12}$ olmak üzere $g = kan$ koordinatlarında, $0 \le x < 1$ ise $\varphi(g) = f(ge_1)$, değilse $\varphi(g) = 0$ olsun. $gu_m$ matrisinin $k$'si ve $a$'sı $g$'ninkilerle aynıdır ve $x$'in yerinde $x + m$ vardır. Demek ki her $g$ için $gu_m$'lerden tam olarak birinde $0 \le x + m < 1$'dir. $\Gamma$'nın elemanlarını $\gamma U$ sınıflarına koyarız ve şunu elde ederiz:
$$ \sum_{\gamma \in \Gamma} \varphi(g\gamma) = \sum_{\gamma U \in \Gamma/U} \sum_{m \in \mathbb{Z}} \varphi(g\gamma u_m) = \sum_{\gamma U \in \Gamma/U} f(g\gamma e_1) = \sum_{v \in g\mathbb{Z}^2 \text{ ilkel}} f(v) . $$ {#eq:mahl-primitive-sum}
Şimdi @eq:mahl-unfold eşitliğini, @eq:mahl-hyperbolic ölçüsüyle, $\varphi$'ye uygulayın. $a_1 = r$, $y = r^{-2}$ ve, yönlendirme farkıyla, $dy/y^2 = 2r \, dr$ olmak üzere $ge_1 = a_1k_1$'dir. Dolayısıyla
$$ \int_{G/\Gamma} \sum_{v \text{ ilkel}} f(v) \, d\lambda = \int_K \int_0^\infty \int_0^1 f(rk_1) \, dx \, 2r \, dr \, dk = \frac1\pi \int_{\mathbb{R}^2} f(x) \, dx . $$ {#eq:mahl-polar}
Son adım, $dk = d\theta/2\pi$ olan kutupsal koordinatlarda integral almaktır. @thm:mahl-modular gereğince $\lambda$'nın toplam kütlesi $\frac\pi6$'dır. Ona böleriz ve $6/\pi^2$ çarpanını elde ederiz; bu, @prop:hilb-basel gereğince $1/\zeta(2)$'dir.

Sıfırdan farklı her $v \in \Lambda$, tek bir $m \ge 1$ ve tek bir ilkel $w$ ile $mw$'dir. Sonucu, integrali $m^{-2}\int f$ olan $x \mapsto f(mx)$'e uyguluyoruz. $m$ üzerinden toplam $\frac{1}{\zeta(2)}\sum_m m^{-2}\int f = \int f$'yi verir. Bütün terimler $\ge 0$'dır, dolayısıyla @thm:fub-tonelli gereğince toplamların ve integrallerin sırası önemli değildir.
:::

$f = \mathbf{1}_B$ ile teorem, açılışın söz verdiği şeyi söyler. Bir $B$ Borel kümesindeki sıfırdan farklı kafes noktalarının ortalama sayısı, $B$'nin her biçimi için, $B$'nin hacmidir.

::: example ex:mahl-count-five (Beş birim alan)
$B$'nin alanı $5$ olsun. $B$'deki sıfırdan farklı noktaların ortalama sayısı $5$, ilkel noktaların ortalama sayısı $30/\pi^2 \approx 3.0396$'dır. Kısım 12.9'un yöntemini kullanan bir program $20\,000$ rastgele kafes çeker ve alanı $5$ olan üç bölgede sayar (@fig:mahl-count). Ortalamalar uyuşur. Üç histogram farklıdır, demek ki sayının dağılımı $B$'nin biçimine bağlıdır. $B = -B$ olan bir bölge için bu sayılar çift sayıdır.
:::

::: figure fig:mahl-count {fig=g12-mahl-count width=1.0}
Rastgele bir kafesin, alanı $5$ olan üç bölgedeki ilkel noktalarının sayısı; her biri $20\,000$ kafesten. Dağılımlar farklıdır, ama ortalama üçü için de $30/\pi^2 \approx 3.04$'tür (kesikli çizgi).
:::

Teorem sivri ucun ölçüsünü de verir ve burada dağılım tam olarak bilinir.

::: example ex:mahl-short-probability (Kısa bir vektör ne sıklıkta vardır?)
$n = 2$ ve $0 < r \le 1$ olsun ve $B$, $r$ yarıçaplı açık disk olsun. Eş hacmi $1$ olan bir kafesin doğrusal bağımsız iki $v, w$ vektörü $|v||w| \ge |\det(v, w)| \ge 1$'i sağlar. Demek ki $\Lambda$'nın $B$'deki ilkel vektörleri ya yalnız bir $\pm v$ çiftidir ya da hiç yoktur. Ortalama sayıları $2\lambda_1(\ell < r)$'dir ve
$$ \lambda_1(\ell < r) = \frac12 \cdot \frac{6}{\pi^2} \cdot \pi r^2 = \frac{3r^2}{\pi} \qquad (0 < r \le 1) . $$ {#eq:mahl-short}
Bu, $r = \frac12$ için $0.2387$, $r = 1$ için $0.9549$'dur. Demek ki bütün düzlem kafeslerinin yalnızca $\%4.5$'inde $\ell \ge 1$'dir. $r > 1$ için formül geçerli değildir, çünkü bir kafesin $B$'de birkaç çifti olabilir.
:::

::: pitfall pit:mahl-variance
Sonlu bir ortalama, sonlu bir varyans vermez. Düzlemde $\ell(\Lambda) = s$ olan bir kafesin, küçük $s$ için, birim diskte sıfırdan farklı yaklaşık $2/s$ noktası vardır ve bunların hepsi aynı vektörün katlarıdır. @eq:mahl-short gereğince $s$'nin yoğunluğu $6s/\pi$'dir ve $\int_0 s^{-2} \cdot s \, ds$ ıraksar. Demek ki $n = 2$ için, sıfırdan farklı bütün noktaların sayısında, bir örneklem üzerinden ortalama yavaş yakınsar. Bir diskteki ilkel noktaların sayısında bu sorun yoktur.
:::

Teorem, varlık ispatlarının bir kaynağıdır. $B$'nin hacmi $1$'den küçükse $B$'deki sıfırdan farklı noktaların ortalama sayısı $1$'den küçüktür, dolayısıyla $B$'de sıfırdan farklı hiçbir noktası olmayan bir kafes vardır. @exr:mahl-density bunu, $\mathbb{R}^n$'de en iyi kafes paketlemesinin yoğunluğu için bir alt sınıra çevirir.

::: check chk:mahl-mean-value
1. @eq:mahl-siegel-formula neden $v = 0$'ı dışarıda bırakır?
2. Teoremin $n = 1$ için yanlış olduğunu gösterin. İspatın hangi adımının benzeri yoktur?
3. Bir bölgenin alanı $1$'dir ve $B = -B$'dir. Eş hacmi $1$ olan ve $B$'de sıfırdan farklı hiçbir noktası bulunmayan bir kafesin var olduğunu gösterin.
:::
