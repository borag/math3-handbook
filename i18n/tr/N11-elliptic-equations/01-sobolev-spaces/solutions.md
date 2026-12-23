---
title: "Çözümler"
source: content/N11-elliptic-equations/01-sobolev-spaces/solutions.md
source_hash: "d1d30090"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:esb-opening
1. Hayır. $L^2$'de $v_k \to 0$'dır, ama $v_k' = \cos kx$ için $\int_{-1}^1 \cos^2 kx \, dx \to 1$'dir. Demek ki olabilecek biricik limit $0$'dır ve normlar $0$'a yakınsamaz.
2. $a u'$ akısı iki yanda aynıdır, dolayısıyla birleşme yerindeki $T$ sıcaklığı için $3 T = 4 - T$'dir. Buradan $T = 1$'dir.
3. $\int_0^1 x \varphi' \, dx = -\int_0^1 \varphi \, dx$ olduğundan $g = \mathbf{1}_{(0, 1)}$'dir.
:::

::: answer chk:esb-weak
1. Birincinin vardır: $g = \frac12 |x|^{-1/2} \operatorname{sgn} x$ integrallenebilirdir ve $\pm\varepsilon$'daki sınır terimleri $0$'a yakınsar. İkincinin yoktur: $0$'dan uzakta türev $-\frac12 |x|^{-3/2} \operatorname{sgn} x$ olurdu ve bu, $0$'da yerel integrallenebilir değildir.
2. $\partial_2 u = 0$ vardır, $\partial_1 \partial_2 u = 0$ da vardır. $\partial_1 u$ türevi, sıçrama nedeniyle, yoktur.
3. $(0, 1)$ üzerinde hemen her yerde $g = 0$ elde etmek için. Cantor kümesinin ölçüsü pozitif olsaydı $g$ orada $0$'dan farklı olabilirdi.
:::

::: answer chk:esb-spaces
1. Gradyanın uzunluğu $1$ olduğundan bütün $p \le \infty$ için. Evet: $x \ne 0$ için ikinci türevler en çok $\frac{C}{|x|}$'dir; bu, $\mathbb{R}^3$'te integrallenebilirdir ve küçük küreler üzerindeki sınır terimleri $0$'a yakınsar.
2. İkinci türevlerin büyüklüğü $|x|^{-a - 2}$'dir ve bu, $\mathbb{R}^3$'te ancak ve ancak $a < 1$ ise integrallenebilirdir.
3. Zayıf kompaktlık gereğince $\nabla u_j$'nin bir alt dizisi $L^2(U)$'da bir $g$'ye zayıf yakınsar. @eq:esb-weak-derivative eşitliğinde limite geçin: $\nabla u = g$.
:::

::: answer chk:esb-density
1. $L^p(U)$ için evet. $W^{1,p}(0, 1)$ için hayır: bir test fonksiyonu için $|\varphi(x)| \le \lVert \varphi' \rVert_{L^1}$'dir. $W^{1,p}(0, 1)$'de $\varphi_j \to 1$ ise $\varphi_j' \to 0$'dır, dolayısıyla düzgün olarak $\varphi_j \to 0$'dır.
2. Yumuşatıcıların $L^p$'deki yakınsamasında (@prop:lsp-mollify).
3. Evet. $\zeta_j \ge 0$ ve $\rho_\varepsilon \ge 0$'dır, dolayısıyla her $w_j \ge 0$'dır.
:::

::: answer chk:esb-calculus
1. $2u \nabla u$. $u$ sınırlıysa $L^2(U)$'dadır. Genel olarak yalnızca $L^1(U)$'dadır.
2. $0 < x < \pi$ için $\cos x$ ve $-\pi < x < 0$ için $0$.
3. Hemen her yerde $\nabla u \cdot \nabla u_- = -|\nabla u_-|^2$'dir, dolayısıyla $\int_U |\nabla u_-|^2 \, dx \le 0$ ve $\nabla u_- = 0$'dır.
:::

::: answer chk:esb-domains
1. $y_1 = \frac{x_1 - x_2}{\sqrt2}$ ve $y_2 = \frac{x_1 + x_2}{\sqrt2}$ ile kare, $0$'ın yakınında $\{ y_2 > |y_1| \}$'dir. Demek ki $\psi(y_1) = |y_1|$'dir.
2. $y' \ne 0$ için $\nu = \frac{(m \operatorname{sgn} y', -1)}{\sqrt{1 + m^2}}$ ve $dS = \sqrt{1 + m^2} \, dy'$'dür.
3. $Rw(y) = |y_n|$'dir ve bu $C^1$ sınıfından değildir.
:::

::: answer chk:esb-traces
1. Sayma ölçüsüyle $\partial U = \{0, 1\}$'dir ve $u$'nun sınıfındaki sürekli fonksiyon için $Tu = (u(0), u(1))$'dir. Formül $\int_0^1 u v' \, dx = -\int_0^1 v u' \, dx + u(1) v(1) - u(0) v(0)$'dır.
2. $\partial U$'ya uzaklığı $\delta$'dan küçük olan noktalar için $u_\delta = 1$, başka yerlerde $0$ olsun. $L^p(U)$'daki norm $\delta$ ile birlikte $0$'a yakınsar, ama sınır değerleri $1$'dir.
3. Sol taraf $n \omega_n r^{n - 1}$, sağ taraf $C \omega_n r^n$'dir. Demek ki $C \ge \frac nr$'dir ve bu, $r \to 0$ iken $\infty$'a gider.
:::

::: answer chk:esb-energy-space
1. $1 - |x|$, @prop:esb-zero-boundary gereğince $H_0^1(B_1)$'dedir. $\sqrt{1 - |x|}$ için gradyanın karesi $\frac{1}{4(1 - |x|)}$'dir ve bu integrallenebilir değildir. Demek ki bu fonksiyon $H^1(B_1)$'de bile değildir.
2. $\psi_j \to u$ test fonksiyonları alın. O zaman @prop:esb-zero-rules önermesinin 1. maddesi gereğince $(\psi_j)_+ \to u_+ = u$'dur. Bu fonksiyonların destekleri kompakttır ve küçük bir yarıçapla yumuşatma $\varphi_j \ge 0$ verir.
3. Hayır. $1$ boyutta $H^1$'deki yakınsama, @exr:esb-product alıştırmasındaki gibi, düzgün yakınsamayı gerektirir. Demek ki $H_0^1(U)$'daki fonksiyonların $0$ noktasındaki limiti $0$'dır. $1 - |x|$ fonksiyonunun oradaki limiti $1$'dir.
:::

::: answer chk:esb-computing
1. $\cos^2 \theta = \frac12 + \frac12 \cos 2\theta$'dır, dolayısıyla $E = \pi \cdot 2 \cdot \frac14 = \frac\pi2$'dir.
2. $\sum_k k \cdot k^{-2} = \infty$ olduğundan hayır. İkincisi için $\sum_k \frac{1}{k \log^2(k + 1)} < \infty$'dur, dolayısıyla o bir izdir.
3. $0.40$ ve $0.20$ artışlarının oranı $\frac12$'dir. Geri kalanın toplamı $0.10 + 0.05 + \dots = 0.20$'dir, dolayısıyla limit yaklaşık $3.80$'dir.
:::

## Alıştırmalar

::: solution exr:esb-positive-part
Bir $\varphi$ test fonksiyonu için $\int_0^\infty x \varphi' \, dx = -\int_0^\infty \varphi \, dx$'tir. Demek ki zayıf türev $\mathbf{1}_{(0, \infty)}$'dur. $g$, basamak fonksiyonunun bir zayıf türevi olsaydı $\int g \varphi \, dx = -\int_0^\infty \varphi' \, dx = \varphi(0)$ olurdu. $0$'ın yakınında $0$ olan test fonksiyonları hemen her yerde $g = 0$ olduğunu gösterir, dolayısıyla bütün $\varphi$'ler için $\varphi(0) = 0$ olurdu. Bu yanlıştır.
:::

::: solution exr:esb-power-line
$a = 0$ için ve $a > \frac12$ için. $a \ne 0$ için biricik aday $a |x|^{a - 1} \operatorname{sgn} x$ klasik türevidir ve karesi $0$'da ancak ve ancak $2a - 2 > -1$ ise integrallenebilirdir. $a > \frac12$ için fonksiyon süreklidir ve $0$'daki değeri $0$'dır. $0$'ın iki yanında kısmi integrasyon, adayın zayıf türev olduğunu gösterir.
:::

::: solution exr:esb-hat
$\int u^2 \, dx = 2 \int_0^h (1 - \frac xh)^2 \, dx = \frac{2h}{3}$'tür ve $2h$ uzunluğundaki bir aralık üzerinde $|u'| = \frac1h$'dir, dolayısıyla $\int u'^2 \, dx = \frac2h$'dir. $h \to 0$ iken fonksiyon $L^2$'de $0$'a yakınsar, enerjisi ise $\infty$'a gider. Yüksekliği $1$ olan dar bir tepe, doğru üzerinde pahalıdır.
:::

::: solution exr:esb-direction
$r = |x|$ ile $\partial_i v_j = \frac{\delta_{ij}}{r} - \frac{x_i x_j}{r^3}$'tür. Karelerin toplamı $\frac{n}{r^2} - \frac{2}{r^2} + \frac{1}{r^2} = \frac{n - 1}{r^2}$'dir.

@prop:cvar-power-integrable gereğince $r^{-p}$, $B_1$ üzerinde ancak ve ancak $p < n$ ise integrallenebilirdir. Bütün bileşenler $W^{1,p}(B_1)$'deyse $0$'ın dışındaki klasik gradyan zayıf gradyandır, dolayısıyla $p < n$'dir. Bir döndürme gereğince, tek bir bileşen öyleyse de bu geçerlidir. Tersine $p < n$ olsun. @prop:esb-powers önermesindeki gibi, $|v| = 1$ olduğundan $|x| = \varepsilon$ küresi üzerindeki integral en çok $C \varepsilon^{n - 1}$'dir. $n \ge 2$ olduğundan $0$'a yakınsar.
:::

::: solution exr:esb-constant
Her $B \Subset U$ yuvarı üzerinde $u_\varepsilon$ sabitleri $L^1(B)$'de yakınsar, dolayısıyla limitleri $u$, $B$ üzerinde hemen her yerde sabittir. Bu sabite $c(B)$ deyin. İki yuvar kesişirse kesişimlerinin ölçüsü pozitiftir, dolayısıyla sabitleri aynıdır. Bir $B_0$ yuvarını sabit tutalım. $V$, $c(B) = c(B_0)$ olan bütün $B \Subset U$ yuvarlarının, $W$ ise ötekilerin birleşimi olsun. İkisi de açıktır, ayrıktırlar ve birleşimleri $U$'dur. $U$ bağlantılı olduğundan ve $V$ boş olmadığından $W$ boştur. Bu yuvarlardan sayılabilir çoklukta yuvar $U$'yu örter, dolayısıyla hemen her yerde $u = c(B_0)$'dır.
:::

::: solution exr:esb-product
*Madde 1.* Bir test fonksiyonu için $\varphi(x)^2 = 2 \int_{-\infty}^x \varphi \varphi' \, dy \le \int (\varphi^2 + \varphi'^2) \, dy$'dir. @prop:esb-local-approximation gereğince test fonksiyonları $H^1(\mathbb{R})$'de yoğundur. $\varphi_j \to u$ olsun. O zaman $(\varphi_j)$ düzgün yakınsar, limiti hemen her yerde $u$'dur ve sınır $u$ için geçerlidir. Demek ki $H^1(\mathbb{R})$'nin fonksiyonları sınırlıdır ve @prop:esb-chain çarpımı verir.

*Madde 2.* $s = \log \frac{e}{r}$ olsun, dolayısıyla $r \, \partial_r s = -1$'dir. $0 < b < 1$ ve $0$'ın yakınında $w = s^b$ için $B_{1/2}$'deki enerji şudur:
$$ 2\pi \int_0^{1/2} b^2 s^{2b - 2} \, \frac{dr}{r} = 2\pi b^2 \int_{\log 2e}^\infty s^{2b - 2} \, ds , $$
ve bu, ancak ve ancak $b < \frac12$ ise sonludur. $u$ için $b = \frac13$'tür ve $|x| = \varepsilon$ üzerindeki sınır terimi $0$'a yakınsar, dolayısıyla $u \in H^1(\mathbb{R}^2)$'dir. $u^2$ için $0$'ın yakınında $b = \frac23$'tür ve enerji sonsuzdur.
:::

::: solution exr:esb-interval
$w(x) = \int_a^x u' \, dy$ olsun. $u' \in L^p(a, b) \subseteq L^1(a, b)$ olduğundan $w$ mutlak süreklidir ve hemen her yerde $w' = u'$'dür (@thm:ldiff-ftc). Bir $\varphi$ test fonksiyonu için Fubini teoremi şunu verir:
$$ \int_a^b w \varphi' \, dx = \int_a^b u'(y) \int_y^b \varphi'(x) \, dx \, dy = -\int_a^b u' \varphi \, dy . $$
Demek ki $u - w$'nin zayıf türevi $0$'dır ve hemen her yerde $u - w = c$'dir (@prop:esb-constant). $\tilde u = w + c$ olsun. Hölder eşitsizliği $y < x$ için $|\tilde u(x) - \tilde u(y)| \le \int_y^x |u'| \, dz \le |x - y|^{1 - 1/p} \lVert u' \rVert_{L^p(a, b)}$ verir.

Karşıtı için, @thm:ldiff-ftc gereğince $w(x) = w(a) + \int_a^x w' \, dy$'dir ve aynı hesap $w'$'nün zayıf türev olduğunu gösterir.
:::

::: solution exr:esb-indicator
$g$, $B_2$ üzerinde bir $\partial_i \mathbf{1}_{B_1}$ zayıf türevi olsun. $B_1$ üzerinde ve $B_2 \setminus \bar B_1$ üzerinde fonksiyon sabittir, dolayısıyla orada $g = 0$'dır. Küre sıfır ölçülü bir kümedir, dolayısıyla her $i$ için $B_2$ üzerinde hemen her yerde $g = 0$'dır. @prop:esb-constant gereğince $\mathbf{1}_{B_1}$, $B_2$ üzerinde hemen her yerde sabittir; bu yanlıştır. $U = B_2 \setminus \partial B_1$ üzerinde fonksiyon her bileşende sabittir, dolayısıyla $0$ gradyanıyla $W^{1,p}(U)$'dadır.
:::

::: solution exr:esb-one
$U$ üzerindeki $\varphi_j$ test fonksiyonlarının $W^{1,p}(U)$'da $1$'e yakınsadığını varsayalım. $0$ ile genişletildiklerinde $W^{1,p}(\mathbb{R}^n)$'de $\mathbf{1}_U$'ya yakınsarlar ve gradyanları $0$'a yakınsar. Demek ki $\mathbb{R}^n$ üzerinde $\nabla \mathbf{1}_U = 0$'dır. @prop:esb-constant gereğince $\mathbf{1}_U$ hemen her yerde sabittir. Ama $U$ üzerinde $1$, sınırlı bir kümenin dışında $0$'dır.
:::

::: solution exr:esb-lines
*Doğrulardan zayıf türevlere.* $\varphi$ bir test fonksiyonu olsun. $e_i$'ye paralel hemen her doğru üzerinde $\tilde u \varphi$ fonksiyonu, $U$'daki kompakt aralıklarda mutlak süreklidir. Böyle sonlu sayıda aralık, $\varphi$'nin doğru üzerindeki desteğini örter ve $\varphi$ bunların uçlarının yakınında $0$'dır. Demek ki $\int \tilde u \, \partial_i \varphi \, dx_i = -\int \partial_i \tilde u \, \varphi \, dx_i$'dir. Fubini teoremiyle doğrular üzerinden integral alın.

*Zayıf türevlerden doğrulara.* @thm:esb-meyers-serrin gereğince $W^{1,p}(U)$'da $u_j \to u$ olan ve $\lVert u_{j+1} - u_j \rVert_{W^{1,p}(U)} \le 2^{-j}$'yi sağlayan pürüzsüz $u_j$'ler vardır. $v_j = u_{j+1} - u_j$ olsun ve $Q$, $U$'da kapalı bir kutu olsun. Hölder eşitsizliği gereğince $\sum_j \int_Q (|v_j| + |\partial_i v_j|) \, dx < \infty$'dur. Demek ki $e_i$'ye paralel hemen her $\ell$ doğrusu üzerinde $\sum_j \int_{\ell \cap Q} (|v_j| + |\partial_i v_j|) \, dx_i < \infty$'dur. Bir $I$ aralığı üzerinde $C^1$ sınıfından bir $v$ fonksiyonu $\max |v| \le \frac{1}{|I|} \int_I |v| + \int_I |v'|$'yü sağlar. Buradan, böyle bir doğru üzerinde $u_j$, $\ell \cap Q$ üzerinde düzgün yakınsar, $\partial_i u_j$ ise $L^1(\ell \cap Q)$'da yakınsar. Limit mutlak süreklidir ve türevi $\partial_i u_j$'nin limitidir.

Limitin var olduğu yerde $\tilde u(x) = \lim u_j(x)$, başka yerlerde $\tilde u(x) = 0$ olsun. O zaman hemen her yerde $\tilde u = u$'dur. Köşeleri rasyonel olan sayılabilir çoklukta $Q$ kutusunun içleri $U$'yu örter ve $U$'da bir doğru üzerindeki her kompakt aralığı bunlardan sonlu sayıda kutu örter. Demek ki hemen her doğru üzerinde $\tilde u$, $U$'daki her kompakt aralıkta mutlak süreklidir. Hemen her $x$ için kısmi türevi, $\partial_i u_j(x)$'in bir alt dizi boyunca limitidir; bu, $\partial_i u(x)$'tir ve $L^p(U)$'dadır.
:::

::: solution exr:esb-max
*Madde 1.* $\max(u, v) = v + (u - v)_+$ ve $\min(u, v) = u - (u - v)_+$'dır. @lem:esb-truncation gereğince $\nabla \max(u, v)$, $\{ u > v \}$ üzerinde $\nabla u$ ve $\{ u \le v \}$ üzerinde $\nabla v$'dir; $\nabla \min(u, v)$ ise bu kümeler üzerinde sırasıyla $\nabla v$ ve $\nabla u$'dur. $\{ u = v \}$ üzerinde iki gradyan hemen her yerde aynıdır.

*Madde 2.* $u \in C_c^\infty(\mathbb{R}^n)$ için $u_+$ fonksiyonu $\bar U$ üzerinde süreklidir, dolayısıyla izi $(u|_{\partial U})_+$'dır. Böyle $u_j$'lerle $W^{1,p}(U)$'da $u_j \to u$ olsun. O zaman @prop:esb-zero-rules gereğince $(u_j)_+ \to u_+$'dır, dolayısıyla $T((u_j)_+) \to T(u_+)$'dır. Ayrıca $|s_+ - t_+| \le |s - t|$ olduğundan $L^p(\partial U)$'da $(Tu_j)_+ \to (Tu)_+$'dır. Demek ki $T(u_+) = (Tu)_+$'dır. $u$'nun yerine $u - v$ ile ve @thm:esb-trace-kernel ile: $(u - v)_+ \in W_0^{1,p}(U)$ olması, ancak ve ancak $(Tu - Tv)_+ = 0$ ise geçerlidir.
:::

::: solution exr:esb-second-reflection
$u$, $C_c^\infty(\mathbb{R}^n)$'deki bir fonksiyonun kısıtlaması olsun. $x_n = 0$'da, $3 - 2 = 1$ olduğundan değerler, $-3 + 2 \cdot 2 = 1$ olduğundan $x_n$'ye göre türevler aynıdır. Öteki yönlerdeki türevler de aynıdır. Demek ki $Eu$, $C^1$ sınıfındandır. Birinci türevleri Lipschitz'dir ve $\{ x_n = 0 \}$'ın dışında klasik türevleri vardır. @prop:esb-lipschitz gereğince bunlar zayıf ikinci türevlerdir. $x_n \to -x_n$ ve $x_n \to -2x_n$ değişken değiştirmeleriyle, $2$ mertebesine kadar her türevin alt yarı uzaydaki normu en çok $C \lVert u \rVert_{W^{2,p}(\mathbb{R}^n_+)}$'dır. Büyük $|x|$ için bir kesme fonksiyonuyla ve @thm:esb-density-boundary teoremindeki gibi bir kaydırmayla, kısıtlamalar $W^{2,p}(\mathbb{R}^n_+)$'da yoğundur. Demek ki $E$ uzayın tamamında sınırlıdır.

Basit yansıtmanın düzlemin altında $x_n$'ye göre türevi $-\partial_n u$'dur. Düzlem üzerinde $\partial_n u = 0$ olmadıkça bu türev sıçrar, dolayısıyla $x_n$'ye göre zayıf ikinci türev yoktur.
:::

::: solution exr:esb-point-capacity
$B_1$ üzerinde $f = \log \log \frac{e}{|x|}$, dışarıda $f = 0$ olsun. $s = \log \frac er$ ile $f$'nin enerjisi $n \omega_n \int_0^1 r^{n - 3} s^{-2} \, dr$'dir; bu, $n \ge 2$ için sonludur ve @ex:esb-loglog örneğindeki gibi $f \in H^1(\mathbb{R}^n)$'dir. $\xi_k = \min((f - k)_+, 1)$ fonksiyonunun değerleri $[0, 1]$'dedir, $0$'ın yakınında $1$'dir ve $f > k$ olan yuvarın dışında $0$'dır. Bu yuvarın yarıçapı $k \to \infty$ iken $0$'a yakınsar. @lem:esb-truncation gereğince şu geçerlidir:
$$ \int |\nabla \xi_k|^2 \, dx \le \int_{\{f > k\}} |\nabla f|^2 \, dx \to 0 . $$
$\varphi$, $U$ üzerinde bir test fonksiyonu ve $\psi_k = (1 - \xi_k) \varphi$ olsun. O zaman $\varphi - \psi_k = \xi_k \varphi$ ve $\nabla (\xi_k \varphi) = \xi_k \nabla \varphi + \varphi \nabla \xi_k$'nin ikisi de $L^2(U)$'da $0$'a yakınsar. $\psi_k$ fonksiyonu $0$'ın yakınında $0$'dır ve desteği kompakttır, dolayısıyla küçük yarıçaplı bir yumuşatıcı, $U \setminus \{0\}$ üzerinde $\psi_k$'ye yakın bir test fonksiyonu verir. Buradan $U$ üzerindeki her test fonksiyonu $C_c^\infty(U \setminus \{0\})$'ın kapanışındadır ve iki kapanış eşittir.

$n = 1$ için bu yanlıştır. @exr:esb-product gereğince $H^1$'deki yakınsama düzgün yakınsamayı gerektirir, dolayısıyla $0$'da sıfır olan fonksiyonların bir limiti $0$'da sıfırdır.
:::

::: solution exr:esb-half-cutoff
*Madde 1.* $u$'nun, integral altında hesaplayabileceğimiz birinci türevleri vardır ve $\hat u(\xi, 0) = \hat g(\xi)$'dir. $s = t m$ ile ve $1 + 4\pi^2 |\xi|^2 \le 4\pi^2 m^2$ olduğundan şunlar geçerlidir:
$$ \int_0^\infty (1 + 4\pi^2 |\xi|^2) \, \chi(tm)^2 \, dt \le 4\pi^2 m A , \qquad \int_0^\infty m^2 \chi'(tm)^2 \, dt = m B . $$
$|\hat g|^2$ ile çarpın ve $\xi$ üzerinden integral alın. Plancherel teoremi iddiayı verir.

*Madde 2.* $\chi$ ve $\chi'$, $L^2$'de olduğundan $\chi^2$ fonksiyonunun integrallenebilir bir türevi vardır ve $\chi^2$, $0$'a yakınsar. Demek ki şu geçerlidir:
$$ 4\pi^2 A + B \ge -2 \int_0^\infty 2\pi \chi \chi' \, ds = 2\pi \, \chi(0)^2 = 2\pi . $$
Eşitlik $\chi' = -2\pi \chi$ için, yani $\chi(s) = e^{-2\pi s}$ için sağlanır. Demek ki @prop:esb-half-trace önermesindeki $5$ sabitinin yerine $\sqrt{2\pi} = 2.51$ konabilir.
:::

::: solution exr:esb-gagliardo
*Madde 1.* $h > 0$ olsun. $h$ yüksekliğinden geçen yol şunu verir:
$$ |g(x + h) - g(x)| \le \int_0^h |\partial_t u(x, s)| \, ds + \int_0^h |\partial_x u(x + s, h)| \, ds + \int_0^h |\partial_t u(x + h, s)| \, ds . $$
$F(s)$ ve $G(s)$, $\partial_t u(\cdot, s)$ ve $\partial_x u(\cdot, s)$'nin $L^p(\mathbb{R})$'deki normları olsun. İntegraller için Minkowski eşitsizliği gereğince şu geçerlidir:
$$ \frac1h \lVert g(\cdot + h) - g \rVert_{L^p} \le \frac2h \int_0^h F(s) \, ds + G(h) = 2 \int_0^1 F(h\sigma) \, d\sigma + G(h) . $$
$h$ değişkenine göre $L^p(0, \infty)$'daki normu alın. Yine Minkowski eşitsizliği gereğince birinci terim en çok $2 \int_0^1 \sigma^{-1/p} \, d\sigma \, \lVert F \rVert_{L^p} = \frac{2p}{p - 1} \lVert F \rVert_{L^p}$ verir. Bu, genel $p$ için, @exr:bop-hardy alıştırmasındaki Hardy eşitsizliğidir. Çift katlı integral $2 \int_0^\infty h^{-p} \lVert g(\cdot + h) - g \rVert_{L^p}^p \, dh$'dir, dolayısıyla iddia çıkar.

*Madde 2.* $L^1(\mathbb{R})$'de $g = \sum_j g_j$ ve $j \ge 2$ için $\lVert g_j \rVert_{L^1} \le 2^{-j}$ olan $g_j \in C_c^\infty(\mathbb{R})$'ler seçin. $h_j \lVert g_j' \rVert_{L^1} \le 2^{-j}$ olan $h_j \in (0, 1]$ seçin ve $u_j(x, t) = g_j(x) (1 - t/h_j)_+$ olsun. O zaman şunlar geçerlidir:
$$ \lVert u_j \rVert_{L^1} = \tfrac{h_j}{2} \lVert g_j \rVert_{L^1} , \qquad \lVert \partial_x u_j \rVert_{L^1} = \tfrac{h_j}{2} \lVert g_j' \rVert_{L^1} , \qquad \lVert \partial_t u_j \rVert_{L^1} = \lVert g_j \rVert_{L^1} . $$
Demek ki $\sum_j u_j$, $W^{1,1}(\mathbb{R}^2_+)$'da yakınsar ve toplamın izi $\sum_j g_j = g$'dir. $p = 1$ için $L^1$'deki her fonksiyon bir izdir; $p > 1$ için bu böyle değildir.
:::

::: solution exr:esb-h-equals-w
*Madde 1.* $w_j - \zeta_j u$ fonksiyonu $U$'nun kompakt bir alt kümesinin dışında $0$'dır, dolayısıyla @prop:esb-local-approximation gereğince $W_0^{k,p}(U)$'dadır. Bu fonksiyonların normlarının toplamı en çok $\delta$'dır, dolayısıyla serileri $W^{k,p}(U)$'da yakınsar. Toplam $v - u$'dur ve $W_0^{k,p}(U)$ kapalıdır.

*Madde 2.* $u$ sürekliyse $\zeta_j u$ kompakt destekli ve süreklidir. Demek ki $\varepsilon_j$, ayrıca her yerde $|w_j - \zeta_j u| \le 2^{-j} \delta$ olacak biçimde seçilebilir. $\bar U_m$'nin dışında $V_j \subseteq U_m$ olan bütün terimler, yani $j \le m - 1$ olan bütün terimler $0$'dır. Buradan $\bar U_m$'nin dışında $|v - u| \le \sum_{j \ge m} 2^{-j} \delta = 2^{1 - m} \delta$'dır. Her $m$ için, $U$'nun $\partial U$'ya yeterince yakın olan noktaları ve $|x|$'i büyük olan noktaları $\bar U_m$'nin dışındadır. Demek ki orada $|v - u| \to 0$'dır.

*Madde 3.* $v$, $k = 1$ ile 2. maddenin fonksiyonu olsun ve $\partial U$ üzerinde $v = u$ olsun. 2\. madde gereğince $v - u$, $\bar U$ üzerinde süreklidir, dolayısıyla $v$ de süreklidir.
:::

::: solution exr:esb-compute-powers
`examples/N11/sobolev` içindeki `PowerEnergy` ile:

| $a$ | $\varepsilon = 10^{-2}$ | $\varepsilon = 10^{-4}$ | $\varepsilon = 10^{-6}$ |
| --- | --- | --- | --- |
| $0.4$ | $6.05$ | $8.46$ | $9.42$ |
| $0.5$ | $14.47$ | $28.94$ | $43.40$ |
| $0.6$ | $34.20$ | $120.10$ | $335.87$ |

$a = 0.4$ için enerji $\frac{4\pi a^2}{1 - 2a} = 10.05$'e yakınsar. $a = 0.5$ için $\pi \log \frac1\varepsilon$'dur ve her adımda aynı miktarda büyür. $a = 0.6$ için $\varepsilon^{-0.2}$ gibi büyür; sonunda $10^{0.4} = 2.51$ çarpanıyla. $a = 0.4$ için eksik parça bütünün $\varepsilon^{0.2}$ katıdır, dolayısıyla $\%1$ için $\varepsilon = 10^{-10}$ gerekir.
:::

::: solution exr:esb-lean-abs
$(-1, 0)$ üzerinde $|x| = -x$, $(0, 1)$ üzerinde $|x| = x$'tir. Her yarıda kısmi integrasyon yapın. Sınır terimleri $0$'dır.

```lean
import Mathlib

open MeasureTheory

theorem abs_weak_deriv {φ : ℝ → ℝ} (hd : Differentiable ℝ φ)
    (hc : Continuous (deriv φ)) (hl : φ (-1) = 0) (hr : φ 1 = 0) :
    ∫ x in (-1 : ℝ)..1, |x| * deriv φ x
      = -∫ x in (-1 : ℝ)..1, (SignType.sign x : ℝ) * φ x := by
  have parts : ∀ a b : ℝ, ∫ x in a..b, x * deriv φ x
      = b * φ b - a * φ a - ∫ x in a..b, φ x := fun a b => by
    simpa using intervalIntegral.integral_mul_deriv_eq_deriv_mul
      (u := fun x => x) (u' := fun _ => 1) (fun x _ => hasDerivAt_id' x)
      (fun x _ => (hd x).hasDerivAt) (by simp) (hc.intervalIntegrable a b)
  have h0 : ∀ᵐ x : ℝ, x ≠ 0 := by simp [ae_iff]
  have hL : ∀ᵐ x : ℝ, x ∈ Set.uIoc (-1 : ℝ) 0 → x < 0 := by
    filter_upwards [h0] with x hx hm
    rw [Set.uIoc_of_le (by norm_num)] at hm
    exact lt_of_le_of_ne hm.2 hx
  have hR : ∀ x : ℝ, x ∈ Set.uIoc (0 : ℝ) 1 → 0 < x := fun x hm => by
    rw [Set.uIoc_of_le (by norm_num)] at hm
    exact hm.1
  have a1 : ∫ x in (-1 : ℝ)..0, |x| * deriv φ x = ∫ x in (-1 : ℝ)..0, φ x := by
    rw [intervalIntegral.integral_congr_ae (g := fun x => -(x * deriv φ x))
      (by filter_upwards [hL] with x hx hm; simp [abs_of_neg (hx hm)]),
      intervalIntegral.integral_neg, parts]
    simp [hl]
  have a2 : ∫ x in (0 : ℝ)..1, |x| * deriv φ x = -∫ x in (0 : ℝ)..1, φ x := by
    rw [intervalIntegral.integral_congr_ae (g := fun x => x * deriv φ x)
      (.of_forall fun x hm => by simp [abs_of_pos (hR x hm)]), parts]
    simp [hr]
  have b1 : ∀ᵐ x : ℝ, x ∈ Set.uIoc (-1 : ℝ) 0 →
      (SignType.sign x : ℝ) * φ x = -φ x := by
    filter_upwards [hL] with x hx hm
    simp [sign_neg (hx hm)]
  have b2 : ∀ᵐ x : ℝ, x ∈ Set.uIoc (0 : ℝ) 1 →
      (SignType.sign x : ℝ) * φ x = φ x :=
    .of_forall fun x hm => by simp [sign_pos (hR x hm)]
  have hφ : ∀ a b : ℝ, IntervalIntegrable φ volume a b :=
    hd.continuous.intervalIntegrable
  have hs : ∀ a b : ℝ, IntervalIntegrable
      (fun x => (SignType.sign x : ℝ) * φ x) volume a b := fun a b => by
    refine (hφ a b).mono_fun ?_ (.of_forall fun x => ?_)
    · exact ((measurable_from_top (f := fun s : SignType => (s : ℝ))).comp
        measurable_sign).aestronglyMeasurable.mul
        hd.continuous.aestronglyMeasurable
    · rcases lt_trichotomy x 0 with h | h | h <;> simp [h]
  have ha : ∀ a b : ℝ, IntervalIntegrable
      (fun x => |x| * deriv φ x) volume a b := fun a b =>
    (continuous_abs.mul hc).intervalIntegrable a b
  rw [← intervalIntegral.integral_add_adjacent_intervals
      (ha (-1) 0) (ha 0 1),
    ← intervalIntegral.integral_add_adjacent_intervals
      (hs (-1) 0) (hs 0 1),
    a1, a2, intervalIntegral.integral_congr_ae b1,
    intervalIntegral.integral_congr_ae b2, intervalIntegral.integral_neg]
  ring
```
:::
