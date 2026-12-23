---
title: "Çözümler"
source: content/N13-harmonic-analysis/06-multipliers/solutions.md
source_hash: "e70ddcd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hml-opening
1. @eq:hml-chirp içindeki $\frac12 (\frac1p - \frac12)$ üssü pozitif olmamalıdır. Demek ki $p \ge 2$ için.
2. $f(x) \mapsto f(x + a)$ ötelemesi. Normu bütün $p$'ler için $1$'dir.
3. İkinci operatör, birincisi ve ardından $\frac{1}{2\pi}$ kadar ötelemedir. Demek ki görüntülerin normları eşittir.
:::

::: answer chk:hml-rules
1. $\overline f$'nin dönüşümü $\overline{\hat f(-\xi)}$'dir. Demek ki $\overline{T_m \overline f}$'nin sembolü $\overline{m(-\xi)}$'dir ve normu $m$'ninkidir. $\xi \mapsto -\xi$ yansıması kural 4 gereğince normu korur.
2. Evet. $\mathcal{M}_2$ bütün sınırlı fonksiyonlardan oluşur ve $|1/m| \le 1/c$'dir.
3. Yalnızca $b = 0$ için, çünkü $\mathcal{M}_1$'in elemanları sürekli bir fonksiyona hemen her yerde eşittir.
:::

::: answer chk:hml-half-spaces
1. $V(m) = 2 + 3 + 5 = 10$'dur ve iki limit de $0$'dır. Sınır $5 N_p$'dir.
2. Bir $\xi \mapsto r\xi + b$ dönüşümü bir aralığı ötekine taşır ve kural 4 normların eşit olduğunu söyler.
3. Bir üçgen üç yarı düzlemin kesişimidir, dolayısıyla sınırı $\big( \frac12 (1 + N_p) \big)^3$'tür. Tümleyenin sembolü $1$ eksi bu semboldür ve sınırı $1 + \big( \frac12 (1 + N_p) \big)^3$'tür.
:::

::: answer chk:hml-marcinkiewicz
1. Birincisi sağlar, çünkü $|\xi m'(\xi)| = |\cos(\log |\xi|)| \le 1$'dir. İkincisi sağlamaz: $[2^j, 2^{j+1}]$ üzerindeki değişimi yaklaşık $\frac2\pi 2^j$'dir.
2. $|\delta_{j,i}|$ ağırlıklarının toplamının en çok $2A$ olduğu @eq:hml-weights içinde ve sabiti aralıkların sayısına bağlı olmayan @lem:hlp-intervals lemmasında.
3. $a \ge 0$ için. O zaman $0 \le m \le 1$'dir ve $m$, $0$'ın her iki yanında monotondur. $a < 0$ için sınırlı değildir.
:::

::: answer chk:hml-mikhlin
1. $1$, $2$, $2$ ve $3$.
2. $m = 1 - (1 + |\xi|^2)^{-1}$'dir, dolayısıyla $\nabla m = 2\xi (1 + |\xi|^2)^{-2}$ ve $|\xi| \, |\nabla m| = 2|\xi|^2 (1 + |\xi|^2)^{-2} \le \frac12$'dir.
3. $2k = n$ için $\int_{|x| > r} |x|^{-2k} dx$ integrali sonsuzdur. $(2^j r)^{n/2 - k}$ çarpanı $1$'dir, dolayısıyla oktavlar üzerinden toplam da ıraksar.
:::

::: answer chk:hml-derivatives
1. Bütün $p$'ler için. $\delta_0$'ın dönüşümü $1$'dir, dolayısıyla @ex:hml-bessel-kernel gereğince $J_{-2} \delta_0 = G$'dir ve $G \in L^p$'dir.
2. $a(\xi) = \frac{2\pi i \xi_1}{1 + 4\pi^2 |\xi|^2}$ ile $\partial_1 u = T_a (u - \Delta u)$'dur. $\xi \mapsto \frac{\xi}{2\pi}$ genleşmesinden sonra bu, mertebesi $-1$ olan $i \xi_1 \langle \xi \rangle^{-2}$'dir. Demek ki $a \in \mathcal{M}_p$'dir.
3. İfade 2 ve 3'ün yalnızca $k$ tam sayıları için bir anlamı vardır. @eq:hml-split içinde $\xi_j^k$ fonksiyonu bir polinom olmalıdır, $D$ de öyle.
:::

::: answer chk:hml-product
1. @thm:hml-product teoreminin kapsamındadır, çünkü $\xi_1, \xi_2 \ne 0$ olan yerde bütün türevler $0$'dır. @thm:hml-mikhlin teoreminin kapsamında değildir, çünkü $m$ eksenler üzerinde sürekli değildir.
2. Hayır, çünkü $m$'nin köşegen üzerinde bir sıçraması vardır. Bir çarpandır: kural 4 gereğince normu en çok, $\operatorname{sgn}$'nin doğru üzerindeki normu olan $N_p$'dir.
3. $(1, 0)$ için $\lambda = 1$. $(0, 4)$ için $(4\lambda^2)^2 = 1$ gerekir, dolayısıyla $\lambda = \frac12$'dir.
:::

::: answer chk:hml-transference
1. Bu $m$ hemen her yerde $0$'dır, dolayısıyla $T_m = 0$'dır, oysa $\tilde T_m P = P$'dir. $m$ fonksiyonu tam sayılarda sürekli değildir.
2. Hayır. $p < 2$ olsun ve normların en çok $C$ olduğunu varsayalım. $\lVert \sum_k \varepsilon_k c_k e_k \rVert_p^p$'nin bütün işaretler üzerinden ortalamasını alın. Her $x$'te @thm:hlp-khinchin gereğince bütün $P$ polinomları için $A_p \lVert P \rVert_2 \le C \lVert P \rVert_p$ elde ederiz ve bu yanlıştır. $p > 2$ için dualiteyi kullanın.
3. $|\xi| \le \frac12$ için $m(\xi) = 2\xi$, başka yerde $m(\xi) = \operatorname{sgn} \xi$ olsun. O zaman $V(m) = 2$ ve $m(-\infty) + m(\infty) = 0$'dır. @eq:hml-bounded-variation gereğince sınır $N_p$'dir.
:::

::: answer chk:hml-computing
1. Başka $p$'ler için $|P|^p$ fonksiyonu genel olarak bir trigonometrik polinom değildir ve ızgara üzerindeki ortalaması integrali değildir. $pD < M$ koşulu, $|P|^p$'nin $0$ dışında hiçbir frekansının $M$'ye bölünmediğini söyler.
2. Sabit çarpanlar farkıyla adımlar $T^* T$'yi uygular. Oran, başlangıçta $c_k \ne 0$ olan $k$'ler arasındaki en büyük $|m(k)|$'ye yakınsar. $|m(k)|$'nin en büyük olduğu bütün $k$'lerde başlangıcın katsayısı $0$ ise bu, $\sup |m(k)|$'den küçüktür.
3. Her adımda $M^n$ nokta üzerinde dört dönüşüm vardır. İşlem sayısı en çok $C_n M^n \log M$'dir.
:::

## Çözümler

::: solution exr:hml-symbols
Birinci, ikinci ve sonuncu sağlar. Birincisi $0$ dereceden homojendir, ikincisinin @sec:hml-derivatives kısmındaki anlamda mertebesi $-2$'dir ve $\cos(\log|\xi|) = \frac12 (|\xi|^i + |\xi|^{-i})$, @ex:hml-mikhlin örneğinin kapsamındadır. $\sin \xi_1$ fonksiyonunun azalmayan türevleri vardır ve $\operatorname{sgn} \xi_1$ sürekli değildir. Ama beşi de çarpandır: $\sin \xi_1$ iki ötelemenin doğrusal bir bileşimini verir ve $\operatorname{sgn} \xi_1$ için doğrunun $N_p$ normu bir sınırdır.
:::

::: solution exr:hml-translation
Bütün normlar $1$'dir. Semboller $\delta_{-a}$, $\frac12 (\delta_{-a} + \delta_a)$ ve $\frac{1}{2i} (\delta_{-a} - \delta_a)$ ölçülerinin dönüşümleridir. Her birinin toplam değişimi $1$'dir, dolayısıyla @prop:hml-one gereğince normlar en çok $1$'dir. Her sembol için $\sup |m| = 1$'dir, dolayısıyla kural 3 gereğince normlar en az $1$'dir.
:::

::: solution exr:hml-fejer
$S_N$ için $(-N - \frac12, N + \frac12)$'nin gösterge fonksiyonunu alın; bu, $1 < p < \infty$ için $N_p$ sınırını verir (@ex:hml-partial-sums). $\sigma_N$ için, $\hat f(k)$ katsayısı $|k| \le j \le N - 1$ olan $S_j$'lerde görünür. Demek ki çarpanı $|k| < N$ için $1 - \frac{|k|}{N}$, başka durumda $0$'dır ve $m(\xi) = \max \big( 0, 1 - \frac{|\xi|}{N} \big)$ süreklidir. Bu fonksiyon $\frac{\sin^2 \pi N x}{N \pi^2 x^2} \ge 0$'ın dönüşümüdür. @ex:hml-positive gereğince normu bütün $p$'ler için $m(0) = 1$'dir. Demek ki $1 \le p \le \infty$ ve $f$ trigonometrik polinomları için, $1$ sabitiyle, $p = 1$ ve $p = \infty$ için de, $\lVert \sigma_N f \rVert_p \le \lVert f \rVert_p$'dir.
:::

::: solution exr:hml-resolvent
$I - \Delta$'nın sembolü $1 + 4\pi^2 |\xi|^2$'dir. Demek ki sembol $m(\xi) = - \frac{4\pi^2 \xi_1 \xi_2}{1 + 4\pi^2 |\xi|^2}$'dir. $|\xi_1 \xi_2| \le \frac12 |\xi|^2$'dir; $\xi_1 = \xi_2$ ve bütün öteki koordinatlar $0$ iken eşitlik vardır. Demek ki $\sup |m| = \frac12$'dir ve bu, $p = 2$ için normdur. Bir genleşmeden sonra $m$, mertebesi $0$ olan $-\xi_1 \xi_2 \langle \xi \rangle^{-2}$'dir, dolayısıyla $1 < p < \infty$ için bir çarpandır. $p = 1$ ve $p = \infty$ için değildir. Çarpan olsaydı, kural 4 ve 5 gereğince $m(t\xi)$'nin $t \to \infty$ iken limiti olan $-\xi_1 \xi_2 |\xi|^{-2}$ de $\mathcal{M}_1$'de olurdu, oysa o, sürekli bir fonksiyona hemen her yerde eşit değildir.
:::

::: solution exr:hml-rules
*Kural 1.* $f \in L^2 \cap L^p$ olsun. O zaman $T_{m_2} f \in L^2 \cap L^p$'dir, $T_{m_1} T_{m_2} f$'nin dönüşümü $m_1 m_2 \hat f$'dir ve $\lVert T_{m_1} T_{m_2} f \rVert_p \le \lVert m_1 \rVert_{\mathcal{M}_p} \lVert m_2 \rVert_{\mathcal{M}_p} \lVert f \rVert_p$'dir. Üçgen eşitsizliği açıktır. Tamlık için $(m_k)$, $\mathcal{M}_p$'de bir Cauchy dizisi olsun. Kural 3 gereğince $L^\infty$'da da bir Cauchy dizisidir, dolayısıyla orada bir $m$ limiti vardır. $\varepsilon > 0$ ve büyük $k$ için, bütün $l \ge k$'lerde $\lVert m_l - m_k \rVert_{\mathcal{M}_p} \le \varepsilon$'dur. $l \to \infty$ için kural 5 gereğince $\lVert m - m_k \rVert_{\mathcal{M}_p} \le \varepsilon$ elde ederiz.

*Kural 2.* $g \in L^2 \cap L^{p'}$ olsun ve $h$, sonlu ölçülü bir kümenin dışında $0$ olan bir basit fonksiyon olsun. Plancherel teoremi gereğince
$$ \int T_{\overline m} g \; \overline h \, dx = \int \overline m \, \hat g \, \overline{\hat h} \, d\xi = \int g \, \overline{T_m h} \, dx . $$
Demek ki mutlak değeri en çok $\lVert g \rVert_{p'} \lVert m \rVert_{\mathcal{M}_p} \lVert h \rVert_p$'dir. @lem:hip-converse gereğince $\lVert T_{\overline m} g \rVert_{p'} \le \lVert m \rVert_{\mathcal{M}_p} \lVert g \rVert_{p'}$'dür. @chk:hml-rules sorularının birincisi gereğince $m$ ve $\overline m$'nin normu aynıdır. Öteki eşitsizlik için $p$ ile $p'$'nün yerlerini değiştirin.

*Kural 4.* $Vf(x) = f(L^T x)$ olsun. $Vf$'nin dönüşümü $|\det L|^{-1} \hat f(L^{-1} \xi)$'dir. Demek ki $V^{-1} T_m V$, $\hat f(\xi)$'yi $m(L\xi)$ ile çarpar. $f$ ile $Vf$'nin normları arasındaki $|\det L|^{-1/p}$ çarpanı sadeleşir. Aynı biçimde $M_{-b} T_m M_b$'nin sembolü $m(\xi + b)$'dir ve $M_b$ bütün normları korur. $e^{2\pi i a \cdot \xi}$ çarpanı bir öteleme ekler. Şimdi $m(\xi) = m_1(\xi_1)$ ve $f \in \mathcal{S}(\mathbb{R}^n)$ olsun. $x_1$'e göre kısmi dönüşüm, her $x' \in \mathbb{R}^{n-1}$ için $T_m f(\cdot, x') = T_{m_1} f(\cdot, x')$ olduğunu gösterir. $p < \infty$ için $\int |T_{m_1} f(x_1, x')|^p dx_1 \le \lVert m_1 \rVert_{\mathcal{M}_p}^p \int |f(x_1, x')|^p dx_1$ eşitsizliğinin $x'$ üzerinden integralini alırız. $p = \infty$ için supremum alırız.

*Kural 5.* Kural 3 gereğince hemen her yerde $|m_k| \le C$'dir. $f \in L^2 \cap L^p$ olsun. Baskın yakınsaklık gereğince $L^2$'de $m_k \hat f \to m \hat f$'dir, dolayısıyla $L^2$'de, bir alt dizi için de hemen her yerde, $T_{m_k} f \to T_m f$'dir. Fatou lemması $p < \infty$ için $\lVert T_m f \rVert_p \le C \lVert f \rVert_p$ verir. $p = \infty$ için sınır hemen her noktada geçerlidir.
:::

::: solution exr:hml-between
Kural 2 gereğince, $K = \lVert m \rVert_{\mathcal{M}_p}$ ile $\lVert T_m f \rVert_r \le K \lVert f \rVert_r$ sınırı $r = p$ ve $r = p'$ için $L^2 \cap L^r$ üzerinde geçerlidir. Demek ki sonlu ölçülü bir kümenin dışında $0$ olan basit fonksiyonlar için geçerlidir. @rem:hip-extension gereğince bu, @thm:hip-riesz-thorin için, $p$ ya da $p'$ sonsuz olduğunda da, yeter. Sınırlar $L^2 \cap L^q$'ya geçer, çünkü basit fonksiyonlar iki normda da yaklaşır.

$\frac12$ noktası $\frac1p$ ile $\frac{1}{p'}$'nün tam ortasındadır. Demek ki teorem $\lVert m \rVert_\infty = \lVert m \rVert_{\mathcal{M}_2} \le K$ verir. $q = 2$ ve $q = p$ için iddianın iki tarafı eşittir. $q$, $p$ ile $2$'nin kesin olarak arasındaysa verilen $\theta$ ile $\frac1q = \frac{1 - \theta}{2} + \frac\theta p$'dir. $L^2$ ve $L^p$ için aynı teorem iddiayı verir. İddianın sağ tarafı en çok $K$'dir ve $\lVert m \rVert_\infty \le \lVert m \rVert_{\mathcal{M}_q}$, $p$ yerine $q$ ile ilk adımdır. Bu, kural 3'tür.
:::

::: solution exr:hml-one
*Bir ölçü bir çarpan verir.* $m = \hat\mu$ olsun. $f \in L^1 \cap L^2$ için $f * \mu(x) = \int f(x - y) \, d\mu(y)$ fonksiyonunun dönüşümü Fubini teoremi gereğince $\hat f \hat\mu$'dür, dolayısıyla $T_m f = f * \mu$ ve $\lVert f * \mu \rVert_1 \le |\mu|(\mathbb{R}^n) \lVert f \rVert_1$'dir.

*Bir çarpan bir ölçü verir.* $K = \lVert m \rVert_{\mathcal{M}_1}$ ve $G_\varepsilon = T_m \varphi_\varepsilon$ olsun; böylece $\lVert G_\varepsilon \rVert_1 \le K$ ve $\hat G_\varepsilon = m e^{-\pi \varepsilon^2 |\xi|^2}$'dir. $C_0(\mathbb{R}^n)$ üzerindeki $h \mapsto \int G_\varepsilon h \, dx$ fonksiyonellerinin normları en çok $K$'dir. Bu uzay ayrılabilirdir, dolayısıyla @prop:wtop-sequential gereğince öyle $\varepsilon_k \to 0$ vardır ki bunlar her $h$'de, normu en çok $K$ olan bir $\Lambda$ fonksiyoneline yakınsar. Gerçek ve sanal kısımlar için @thm:rmk-dual gereğince $\Lambda(h) = \int h \, d\mu$ olan bir karmaşık $\mu$ ölçüsü vardır. Kompakt destekli sürekli fonksiyonlar $L^1(|\mu|)$'de yoğundur, dolayısıyla $|\mu|(\mathbb{R}^n) = \lVert \Lambda \rVert \le K$'dir.

$h \in \mathcal{S}$ olsun. @thm:ftr-multiplication ve baskın yakınsaklık gereğince
$$ \int G_{\varepsilon_k} \hat h \, dx = \int m \, e^{-\pi \varepsilon_k^2 |\xi|^2} h \, d\xi \to \int m h \, d\xi , \qquad \int G_{\varepsilon_k} \hat h \, dx \to \int \hat h \, d\mu = \int \hat\mu \, h \, d\xi . $$
Demek ki hemen her yerde $m = \hat\mu$'dür. İspatın birinci parçası gereğince $K \le |\mu|(\mathbb{R}^n)$'dir, dolayısıyla ikisi eşittir.
:::

::: solution exr:hml-mixed
$\mathbb{R}^2$ üzerinde $m(\eta) = \frac{\eta_1 \eta_2}{\eta_1^2 + \eta_2^2}$ olsun. $0$ dereceden homojen ve $0$'ın dışında pürüzsüzdür, dolayısıyla @ex:hml-mikhlin gereğince $m \in \mathcal{M}_p(\mathbb{R}^2)$'dir. Kural 4'teki gibi, öteki değişkenler üzerinden integral alınarak, $\mathbb{R}^n$ üzerindeki $m(\xi_1, \xi_2)$ sembolünün normu en çok $C_p = \lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^2)}$'dir. Hemen her yerde
$$ -4\pi^2 \xi_1 \xi_2 \, \hat u = m(\xi_1, \xi_2) \big( -4\pi^2 \xi_1^2 \hat u - 4\pi^2 \xi_2^2 \hat u \big) . $$
Demek ki $\partial_1 \partial_2 u = T_m (\partial_1^2 u + \partial_2^2 u)$'dur ve üçgen eşitsizliği iddiayı verir.
:::

::: solution exr:hml-homogeneous
Birinci iddia @ex:hml-mikhlin örneğinin 1. maddesidir. $m \in \mathcal{M}_1$ ise @prop:hml-one gereğince $m$, $\mathbb{R}^n$ üzerinde sürekli olan bir $h$ fonksiyonuna hemen her yerde eşittir. İkisi de $0$'ın dışında süreklidir, dolayısıyla orada eşittirler. $\xi \ne 0$ için, $t \to 0$ iken $m(\xi) = m(t\xi) \to h(0)$'dır. Demek ki $m$ sabittir.
:::

::: solution exr:hml-chirp
Böyle bir $C$ sabiti olduğunu varsayalım. O zaman $m \in \mathcal{M}_p$'dir, çünkü Schwartz fonksiyonları yeter. Kural 2 gereğince $1 \le p < 2$ olduğunu varsayabiliriz. $q(L\xi) = \sum_j \sigma_j \xi_j^2$ olan tersinir bir $L$ matrisi ve $\sigma_j \in \{1, -1, 0\}$ sayıları vardır. $q \ne 0$ olduğundan $\sigma_1 \ne 0$ alabiliriz. Kural 4 ve @chk:hml-rules sorularının birincisi gereğince $q$'nun, $\sigma_1 = 1$ ile, bu biçimde olduğunu varsayabiliriz.

$f(x) = e^{-\pi a x_1^2} \prod_{j \ge 2} e^{-\pi x_j^2}$ olsun. Sembol, birer koordinata bağlı fonksiyonların çarpımıdır, dolayısıyla $T_m f$ de bir çarpımdır. $j \ge 2$ için çarpanlar $a$'ya bağlı değildir ve $0$ değildir. @eq:hml-chirp gereğince
$$ \frac{\lVert T_m f \rVert_p}{\lVert f \rVert_p} = c_0 \Big( 1 + \frac{a^2}{\pi^2} \Big)^{\frac12 (\frac1p - \frac12)} $$
burada $c_0 > 0$, $a$'dan bağımsızdır. $a \to \infty$ iken bu sonsuza gider, bu da bir çelişkidir.
:::

::: solution exr:hml-imaginary
1. Tümevarımla, @ex:hml-mikhlin içindeki gibi, $\partial^\beta |\xi|^{is} = |\xi|^{is - 2|\beta|} P_\beta(s, \xi)$ olduğunu gösteririz. $\beta = 0$ için $P_0 = 1$ olsun. $j = |\beta|$ ile bir türev daha şunu verir:
$$ \partial_l \big( |\xi|^{is - 2j} P_\beta \big) = |\xi|^{is - 2(j + 1)} \big( (is - 2j) \, \xi_l P_\beta + |\xi|^2 \partial_l P_\beta \big) . $$
Parantez $\xi$'ye göre $j + 1$ dereceden homojendir ve katsayılarının $s$'ye göre derecesi en çok $j + 1$'dir. Buradan $|P_\beta| \le C (1 + |s|)^{|\beta|} |\xi|^{|\beta|}$'dır ve @eq:hml-mikhlin, $A = C(1 + |s|)^k$ ile sağlanır. @thm:hml-mikhlin, @eq:hml-imaginary eşitsizliğini verir.
2. Kural 2 gereğince $1 < p < 2$ olsun; $p = 2$ için norm $1$'dir. $1 < r < p$ için, $\lVert m \rVert_\infty = 1$ ile @exr:hml-between, $\theta = \big( \frac1p - \frac12 \big) \big( \frac1r - \frac12 \big)^{-1}$ olmak üzere $\big( C_r (1 + |s|)^k \big)^\theta$ sınırını verir. $r \to 1$ iken $\theta \to 2 \big( \frac1p - \frac12 \big)$'dir. $r$'yi $k\theta \le 2k \big( \frac1p - \frac12 \big) + \varepsilon$ olacak biçimde seçin.
:::

::: solution exr:hml-l1
Böyle bir $C$ olduğunu varsayalım ve $m(\xi) = \xi_1^2 / |\xi|^2$ olsun. $m \in \mathcal{M}_1$ olduğunu gösteririz.

$\varphi \in \mathcal{S}$ olsun ve önce $0$'ın yakınında $\hat\varphi = 0$ olduğunu varsayalım. O zaman $-\hat\varphi / (4\pi^2 |\xi|^2)$, bir $u \in \mathcal{S}$'nin dönüşümüdür. $\Delta u = \varphi$ ve $\partial_1^2 u = T_m \varphi$'dir, dolayısıyla $\lVert T_m \varphi \rVert_1 \le C \lVert \varphi \rVert_1$'dir. Genel $\varphi \in \mathcal{S}$ için $\hat\chi$ kompakt destekli, pürüzsüz ve $0$'ın yakınında $1$'e eşit olsun. $\varphi_\delta$'nın dönüşümü $(1 - \hat\chi(\xi / \delta)) \hat\varphi(\xi)$ olsun. O zaman $\chi_\delta(x) = \delta^n \chi(\delta x)$ ile $\varphi_\delta = \varphi - \varphi * \chi_\delta$'dır. Demek ki $\lVert \varphi_\delta \rVert_1 \le (1 + \lVert \chi \rVert_1) \lVert \varphi \rVert_1$'dir. $\delta \to 0$ iken $L^2$'de, bir alt dizi için de hemen her yerde, $T_m \varphi_\delta \to T_m \varphi$'dir. Fatou lemması gereğince $\lVert T_m \varphi \rVert_1 \le C (1 + \lVert \chi \rVert_1) \lVert \varphi \rVert_1$'dir.

Demek ki $m \in \mathcal{M}_1$'dir. $m$, $0$ dereceden homojen olduğundan ve sabit olmadığından bu, @exr:hml-homogeneous ile çelişir.
:::

::: solution exr:hml-heat
Önce $\kappa = 1$ olsun ve $\xi \in \mathbb{R}^n$ ile $\tau$, $x$ ile $t$'nin frekansları olsun. $f = \partial_t u - \Delta u$ ile, $f \mapsto \partial_t u$ ve $f \mapsto \partial_i \partial_j u$ operatörlerinin sembolleri şunlardır:
$$ \frac{2\pi i \tau}{2\pi i \tau + 4\pi^2 |\xi|^2} , \qquad \frac{-4\pi^2 \xi_i \xi_j}{2\pi i \tau + 4\pi^2 |\xi|^2} . $$
$m$ bunlardan biri olsun. Payda yalnızca $0$'da $0$'dır, dolayısıyla $m$, $0$'ın dışında pürüzsüzdür ve $\lambda > 0$ için $m(\lambda \xi, \lambda^2 \tau) = m(\xi, \tau)$'dur. $\beta \in \{0, 1\}^{n+1}$ ve $\eta = (\xi, \tau)$ için $\eta^\beta \partial^\beta m(\eta)$ fonksiyonu aynı değişmezliği taşır: $\xi_l$'ye göre her türev, $\xi_l$'nin götürdüğü bir $\lambda^{-1}$ çarpanı verir ve $\tau$ için de aynısı olur. Demek ki değerleri, fonksiyonun sürekli olduğu kompakt $|\xi|^4 + \tau^2 = 1$ kümesi üzerindeki değerleridir. @thm:hml-product teoreminin son koşulu sağlanır ve iki operatör de sınırlıdır.

Genel $\kappa$ için $v(x, t) = u(\sqrt\kappa \, x, t)$ olsun. O zaman $\Delta v = \kappa (\Delta u)(\sqrt\kappa \, x, t)$'dir ve $\partial_i \partial_j$ için de aynısı olur. Değişken değiştirme bütün normları aynı sayıyla çarpar. Demek ki $v$ ve $\kappa = 1$ için iddia, $u$ ve $\kappa$ için iddiadır.
:::

::: solution exr:hml-boxes
1. @cor:hml-square-sums sonucunun ispatı, $|\xi_i| < N_i + \frac12$ kutusuyla işler. Bir $P$ trigonometrik polinomu için $\min_i N_i$ büyük olduğunda $S_N P = P$'dir.
2. $P$'nin $l$ kenarı olsun. $R > 0$ için $RP$ kümesi $l$ yarı düzlemin kesişimidir. $R$'ye yakın $R' > R$ için $R'P$ ve $RP$ kümeleri $\mathbb{Z}^2$'nin aynı noktalarını içerir ve bunların hiçbiri $R'P$'nin sınır noktası değildir. Demek ki $k \in RP$ üzerinden toplam, $R'P$'nin, tam sayı noktalarında sürekli olan gösterge fonksiyonuna aittir ve $L^p$ üzerindeki normu en çok $\big( \frac12 (1 + N_p) \big)^l$'dir. $0$ bir iç nokta olduğundan her $k \in \mathbb{Z}^2$ büyük $R$ için $RP$'dedir. Trigonometrik polinomların yoğunluğu yine iddiayı verir.
:::

::: solution exr:hml-sharp
1. Kural 2 gereğince $1 \le p \le 2$ olsun. $K_t$, $m_t$'nin ters dönüşümü olsun. $e^{it|\xi|^2}$'nin distribüsyonlar anlamındaki ters dönüşümü, @ex:hml-chirp içindeki Gauss formülü gereğince, modülü $(\pi / t)^{n/2}$ olan bir fonksiyondur. Demek ki $K_t$, bu fonksiyonun $\chi$'nin ters dönüşümü olan $\check\chi$ ile evrişimidir ve $\lVert K_t \rVert_\infty \le (\pi / t)^{n/2} \lVert \check\chi \rVert_1$'dir. Ayrıca $\lVert K_t \rVert_2 = \lVert \chi \rVert_2$'dir. $\int |K_t|^2 \le \lVert K_t \rVert_\infty^{2 - p} \int |K_t|^p$'den şunu elde ederiz:
$$ \lVert K_t \rVert_p \ge c \, t^{\frac n2 (2 - p) \frac1p} = c \, t^{n (\frac1p - \frac12)} . $$
$f \in \mathcal{S}$, $\chi$'nin desteği üzerinde $\hat f = 1$ olan bir fonksiyon olsun. O zaman $T_{m_t} f = K_t$'dir ve $\lVert f \rVert_p$, $t$'ye bağlı değildir.
2. $\chi$'nin desteği üzerinde $m_t$'nin $|\beta|$ mertebeli türevleri en çok $C t^{|\beta|}$'dır. Demek ki $|\beta| \le k$ için @eq:hml-mikhlin, $A = C t^k$ ile sağlanır. Varsayım bütün $t \ge 1$ için $c \, t^{n(\frac1p - \frac12)} \le C t^k$ verir, buradan bütün $p > 1$ için $k \ge n \big( \frac1p - \frac12 \big)$'dir. $p \to 1$ iken $k \ge \frac n2$ elde ederiz. $n$ tek sayıysa böyle en küçük tam sayı $[\frac n2] + 1$'dir, dolayısıyla bu sayı olabilecek en iyi sayıdır. $n$ çift sayıysa böyle en küçük tam sayı $\frac n2 = [\frac n2]$'dir ve örnek, bu mertebenin yetip yetmediğini belirlemez.
:::

::: solution exr:hml-subspace
1. $f, g \in \mathcal{S}(\mathbb{R}^n)$ olsun ve $\varepsilon > 0$ için $F(x, y) = f(x) e^{-\pi \varepsilon |y|^2 / p}$ ve $G(x, y) = g(x) e^{-\pi \varepsilon |y|^2 / p'}$ olsun. @eq:hml-transfer-integral içindeki gibi, $p p' = p + p'$ ile,
$$ \varepsilon^{\frac l2} \int T_m F \; \overline G \, dx \, dy = \int_{\mathbb{R}^n} \hat f(\xi) \, \overline{\hat g(\xi)} \, \Big( \frac{p + p'}{\varepsilon} \Big)^{\frac l2} \int_{\mathbb{R}^l} m(\xi, \eta) \, e^{-\pi (p + p') |\eta|^2 / \varepsilon} \, d\eta \, d\xi . $$
Hemen her $\xi$ için içteki ortalama $m(\xi, 0)$'a yakınsar ve $\sup |m|$ ile sınırlıdır. Demek ki sağ taraf $\int m_0 \hat f \, \overline{\hat g} \, d\xi = \int T_{m_0} f \; \overline g \, dx$'e yakınsar. Hölder eşitsizliği gereğince sol taraf en çok $\lVert m \rVert_{\mathcal{M}_p} \lVert f \rVert_p \lVert g \rVert_{p'}$'dür, çünkü $\varepsilon^{l/2} \int e^{-\pi \varepsilon |y|^2} dy = 1$'dir. $g$ fonksiyonları $L^{p'}$'de yoğundur ve bu iddiayı verir.
2. $\mathbb{R}^n = \mathbb{R}^2 \times \mathbb{R}^{n-2}$'nin birim yuvarının gösterge fonksiyonu kürenin dışında süreklidir. Demek ki $|\xi| \ne 1$ olan bütün $\xi \in \mathbb{R}^2$'ler için $(\xi, 0)$'da süreklidir ve orada $m_0$, birim diskin gösterge fonksiyonudur. 1\. madde gereğince yuvar da $\mathcal{M}_p(\mathbb{R}^n)$'de değildir.
:::

::: solution exr:hml-compute
Paketin `Room` fonksiyonu $M$ için $2$'nin $2pN$'nin üstündeki en küçük kuvvetini, $D$ için $pD < M$ olan en büyük tam sayıyı alır. `Lower` ve `Torus` şu sonuçları verir.

| $N$ | kare, $p = 4$ | $p = 6$ | $p = 8$ | disk, $p = 4$ | $p = 6$ | $p = 8$ |
| --- | --- | --- | --- | --- | --- | --- |
| $2$ | $1.2009$ | $1.3795$ | $1.4714$ | $1.1971$ | $1.3745$ | $1.5111$ |
| $4$ | $1.3062$ | $1.5374$ | $1.8317$ | $1.3336$ | $1.6396$ | $1.9092$ |
| $8$ | $1.3889$ | $1.7306$ | $2.1060$ | $1.4790$ | $1.9568$ | $2.4091$ |

Kare için $N_p^2$ bütün $N$'ler için bir üst sınırdır. $p = 4$ için $5.83$, $p = 8$ için $\cot^2 \frac{\pi}{16} = 25.27$'dir. Kural 3 gereğince ikinci sayı $p = 6$ için de bir sınırdır. Disk için bütün sonuçlar, @prop:hml-lower-bound ve kural 4 gereğince, yuvarlama hataları bir yana, birim diskin $\mathcal{M}_p(\mathbb{R}^2)$'deki normu için alt sınırlardır. Demek ki her sütundaki en büyük sonuç en iyisidir. Kısım 12.7 gereğince gerçek norm bütün bu $p$'ler için sonsuzdur.
:::

::: solution exr:hml-lean
`fourierMultiplierCLM_apply` operatörü, dönüşüm, sembolle çarpma ve ters dönüşüm olarak yazar. İki çarpma arasında bir dönüşüm ile tersi birbirini götürür ve `smulLeftCLM_smulLeftCLM_apply` çarpmaları birleştirir. Bu lemma yavaş artmayı gerektirir.

```lean
import Mathlib.Analysis.Distribution.FourierMultiplier

open SchwartzMap FourierTransform

variable {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] [FiniteDimensional ℝ E]
  [MeasurableSpace E] [BorelSpace E] {g h : E → ℂ}

/-- The operator of `g` after the operator of `h` has the symbol `g * h`. -/
theorem multiplier_comp (hg : g.HasTemperateGrowth) (hh : h.HasTemperateGrowth) (f : 𝓢(E, ℂ)) :
    fourierMultiplierCLM ℂ g (fourierMultiplierCLM ℂ h f) = fourierMultiplierCLM ℂ (g * h) f := by
  simp only [fourierMultiplierCLM_apply, FourierTransform.fourier_fourierInv_eq]
  rw [smulLeftCLM_smulLeftCLM_apply hg hh]

/-- So two operators of this kind commute. -/
theorem multiplier_comm (hg : g.HasTemperateGrowth) (hh : h.HasTemperateGrowth) (f : 𝓢(E, ℂ)) :
    fourierMultiplierCLM ℂ g (fourierMultiplierCLM ℂ h f) =
      fourierMultiplierCLM ℂ h (fourierMultiplierCLM ℂ g f) := by
  rw [multiplier_comp hg hh, multiplier_comp hh hg, mul_comm]
```
:::
