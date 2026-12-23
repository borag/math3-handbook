---
title: Özfonksiyon açılımları
source: content/N4-ordinary-differential-equations/08-sturm-liouville/06-strm-expansion.md
source_hash: "da108ce1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ boyutlu bir simetrik matrisin özvektörlerden oluşan bir ortonormal tabanı vardır ve her vektör, bu tabanın yönlerindeki bileşenlerinin toplamıdır. Düzgün bir Sturm-Liouville probleminde normalleştirilmiş $\varphi_1, \varphi_2, \dots$ özfonksiyonları, $\langle \cdot , \cdot \rangle_w$ için sonsuz bir ortonormal küme oluşturur. Bu kısım, bu kümenin tam olduğunu ispatlar: her sürekli fonksiyon, $\langle f, \varphi_k \rangle_w \varphi_k$ bileşenlerinin toplamıdır. Bu toplam ortalamada geçerlidir, $f$ yeterince pürüzsüzse düzgün olarak da geçerlidir. Araç, Bölüm 7'deki Green fonksiyonudur. Bu fonksiyon diferansiyel operatörü kompakt bir integral operatörüne dönüştürür. Bu kısımdaki bütün fonksiyonlar gerçek değerlidir.

## Green operatörü

$0$'ın bir özdeğer olmadığını, hatta $\lambda_1 > 0$ olduğunu varsayabiliriz. Gerçekten de $q$ yerine, bir $c$ sabitiyle $q + c w$ alınırsa denklem $L y + c w y = (\lambda + c) w y$ olur. Özfonksiyonlar korunur ve her özdeğer $c$ kadar kayar. $c > -\lambda_1$ için kaymış bütün özdeğerler pozitiftir. O zaman @eq:strm-conditions koşullarıyla $L y = g$ problemi, @thm:bvp-alternative gereğince her sürekli $g$ için tek bir çözüme sahiptir. @prop:bvp-green-symmetric, @eq:bvp-self-adjoint biçimindeki $-L = (p y')' - q y$ operatörüne uygulanırsa bu çözüm şudur:
$$ y(t) = \int_a^b G(t, s) \, g(s) \, ds $$
Buradaki çekirdek $[a, b]^2$ karesi üzerinde süreklidir ve $G(t, s) = G(s, t)$ sağlanır.

::: proposition prop:strm-green-compact (Green operatörü)
$\lambda_1 > 0$ olsun ve $[a, b]$ üzerinde sürekli bir $f$ için $K f$ şöyle tanımlansın:
$$ K f(t) = \int_a^b G(t, s) \, f(s) \, w(s) \, ds . $$ {#eq:strm-green-operator}
O zaman şunlar geçerlidir:

1. $y = K f$, @eq:strm-conditions koşullarıyla $L y = w f$ probleminin çözümüdür. Dolayısıyla $\mu \ne 0$ ve $\varphi \ne 0$ için $K \varphi = \mu \varphi$ eşitliği, ancak ve ancak $\varphi$, $1/\mu$ özdeğerine ait bir özfonksiyonsa geçerlidir ve $K f = 0$ yalnızca $f = 0$ için olur.
2. $K$ simetriktir: $\langle K f, g \rangle_w = \langle f, K g \rangle_w$.
3. $\max |K f| \le M \| f \|_w$ eşitsizliğini her $f$ için sağlayan bir $M$ sabiti vardır ve $\| f_n \|_w \le 1$ olan her $f_n$ dizisinin, $K f_n$ dizisi $[a, b]$ üzerinde düzgün yakınsayan bir alt dizisi vardır.
:::

::: proof
Madde 1, $g = w f$ için çözüm formülüdür. $K f = 0$ ise $w f = L(K f) = 0$ olur ve $w > 0$ olduğundan $f = 0$ bulunur. Madde 2, Fubini teoreminden ve $G(t, s) = G(s, t)$ eşitliğinden çıkar: iki taraf da $\int\!\!\int G(t, s) f(s) g(t) w(s) w(t) \, ds \, dt$ değerine eşittir.

Madde 3 için @thm:cip-cauchy-schwarz teoremi $G(t, \cdot)$ ile $f$'nin ağırlıklı iç çarpımına uygulanınca şu bulunur:
$$ \begin{gathered} |K f(t)| \le \Big( \int_a^b G(t, s)^2 \, w(s) \, ds \Big)^{1/2} \| f \|_w , \\[6pt] |K f(t) - K f(t')| \le \Big( \int_a^b \big( G(t, s) - G(t', s) \big)^2 w(s) \, ds \Big)^{1/2} \| f \|_w . \end{gathered} $$
İlk sınır $M$'yi verir. $G$ kare üzerinde düzgün sürekli olduğundan, $|t - t'|$ küçükken ikinci integral $s$'ye göre düzgün olarak küçüktür. Böylece $K f_n$ fonksiyonları sınırlıdır ve eş süreklidir, alt diziyi @thm:asc-arzela-ascoli verir.
:::

Madde 3, @thm:asc-integral-operator teoreminin daha güçlü bir biçimidir. Orada operatör, sup normuyla $C[a, b]$ üzerinde etki eder. Burada ise $f$ tarafında daha zayıf olan $\| \cdot \|_w$ normu yeter. Bu önemlidir, çünkü genel bir sürekli $f$ için özfonksiyon açılımı sup normunda değil, $\| \cdot \|_w$ normunda yakınsar.

## Tamlık

Sonlu simetrik durumda özvektörler, birim küre üzerinde $\langle K f, f \rangle$ ifadesinin maksimize edicileri olarak bulunur. Aynısı $K$ için de işler. Burada kompakt kürenin yerini kompaktlık alır.

::: theorem thm:strm-expansion (Özfonksiyonlara açılım)
$\varphi_1, \varphi_2, \dots$, düzgün bir Sturm-Liouville probleminin $\| \varphi_k \|_w = 1$ olacak biçimde normalleştirilmiş özfonksiyonları olsun ve $[a, b]$ üzerinde sürekli bir $f$ için $c_k = \langle f, \varphi_k \rangle_w$ olsun.

1. Bütün $k$ için $c_k = 0$ ise $f = 0$ olur.
2. $S_N f = \sum_{k \le N} c_k \varphi_k$ kısmi toplamları, $\| \cdot \|_w$ normunda $f$'ye yakınsar ve $\sum_k c_k^2 = \| f \|_w^2$ olur.
3. $f$, $C^2$ sınıfındaysa ve @eq:strm-conditions koşullarını sağlıyorsa, $\sum_k c_k \varphi_k$ serisi $[a, b]$ üzerinde $f$'ye mutlak ve düzgün olarak yakınsar.
:::

::: proof
$q$'yu, $\lambda_1 > 0$ olacak biçimde kaydırın. Bu $\varphi_k$'leri değiştirmez ve @prop:strm-green-compact gereğince $K \varphi_k = \varphi_k / \lambda_k$ olur.

Madde 1. $V$, bütün $k$ için $\langle f, \varphi_k \rangle_w = 0$ olan sürekli $f$ fonksiyonlarının kümesi olsun. $f \in V$ için $\langle K f, \varphi_k \rangle_w = \langle f, K \varphi_k \rangle_w = \langle f, \varphi_k \rangle_w / \lambda_k = 0$ olur, yani $K$, $V$'yi $V$'ye götürür. Şunu tanımlayın:
$$ m = \sup \big\{ |\langle K f, f \rangle_w| : f \in V , \ \| f \|_w = 1 \big\} , $$
$M$ sınırı gereğince bu değer sonludur. Normu $1$ olan $f, g \in V$ için $K$'nın simetrisi $4 \langle K f, g \rangle_w = \langle K(f + g), f + g \rangle_w - \langle K(f - g), f - g \rangle_w \le m \big( \| f + g \|_w^2 + \| f - g \|_w^2 \big) = 4 m$ verir. $g = K f / \| K f \|_w$ alınırsa bu, $V$ üzerinde $\| K f \|_w \le m \| f \|_w$ olduğunu gösterir. $m = 0$ ise her $f \in V$ için $K f = 0$ olur, dolayısıyla $f = 0$ bulunur ve madde 1 geçerlidir.

$m > 0$ olsun ve $\| f_n \|_w = 1$ ile $\langle K f_n, f_n \rangle_w \to \mu$ olacak biçimde $f_n \in V$ seçin; burada $|\mu| = m$. @prop:strm-green-compact gereğince $K f_n \to g$ düzgün yakınsamasını varsayabiliriz. Şimdi şu eşitsizlik geçerlidir:
$$ \| K f_n - \mu f_n \|_w^2 = \| K f_n \|_w^2 - 2 \mu \langle K f_n, f_n \rangle_w + \mu^2 \le 2 m^2 - 2 \mu \langle K f_n, f_n \rangle_w \to 0 . $$
Böylece $\| \cdot \|_w$ normunda $\mu f_n \to g$ olur ve $\| g \|_w = |\mu| = m > 0$ bulunur. $M$ sınırı $K(\mu f_n) \to K g$ düzgün yakınsamasını verir, oysa $K(\mu f_n) = \mu K f_n \to \mu g$. Dolayısıyla $g \ne 0$ ile $K g = \mu g$ olur ve $g$, $1/\mu$ özdeğerine ait bir özfonksiyondur. Ayrıca bütün $k$ için $\langle g, \varphi_k \rangle_w = \lim \mu \langle f_n, \varphi_k \rangle_w = 0$ olur. Ama @thm:strm-oscillation ve @prop:strm-simple gereğince $g$, bir $\varphi_j$'nin katıdır ve $\langle g, \varphi_j \rangle_w = 0$ olması $g = 0$ olmasını gerektirir. Bu çelişki $m = 0$ olduğunu gösterir.

Madde 3. $h = L f / w$ olsun; bu fonksiyon süreklidir. @prop:strm-green-compact önermesinin 1. maddesi gereğince $f = K h$ olur ve $c_k = \langle K h, \varphi_k \rangle_w = \langle h, \varphi_k \rangle_w / \lambda_k = d_k / \lambda_k$ bulunur. @prop:cip-bessel gereğince $\sum_k d_k^2 \le \| h \|_w^2$ olur. Sabit bir $t$ için $G(t, \cdot)$ fonksiyonunun katsayıları $\langle G(t, \cdot), \varphi_k \rangle_w = K \varphi_k(t) = \varphi_k(t) / \lambda_k$ olur ve Bessel eşitsizliği bir kez daha şunu verir:
$$ \sum_k \frac{\varphi_k(t)^2}{\lambda_k^2} \le \int_a^b G(t, s)^2 \, w(s) \, ds \le M^2 . $$
Toplamlar için Cauchy-Schwarz eşitsizliği gereğince $\sum_{k \ge N} |c_k \varphi_k(t)| \le \big( \sum_{k \ge N} d_k^2 \big)^{1/2} M$ olur ve bu değer $t$'ye göre düzgün olarak $0$'a yakınsar. Böylece seri, sürekli bir $u$ fonksiyonuna mutlak ve düzgün olarak yakınsar. Terim terim integral alma $\langle u, \varphi_k \rangle_w = c_k$ verir, yani $u - f$ fonksiyonu $V$'dedir ve madde 1 gereğince $u = f$ olur.

Madde 2. $S_N f$ toplamı, $f$'nin $\varphi_1, \dots, \varphi_N$ fonksiyonlarının germesi üzerine ortogonal izdüşümüdür. Dolayısıyla bu germe içinde $f$'ye en yakın noktadır (@thm:best-approximation) ve $\| f - S_N f \|_w^2 = \| f \|_w^2 - \sum_{k \le N} c_k^2$ olur. $\varepsilon > 0$ olsun. $a$ ve $b$ yakınında sıfır olan ve $\| f - u \|_w < \varepsilon$ sağlayan $C^2$ sınıfından bir $u$ fonksiyonu vardır: @thm:sw-weierstrass teoremi gereğince sup normunda $f$'ye yakın bir polinom alın. Sonra bunu, uçların yakınında $0$ olan ve uçlardaki iki kısa aralığın dışında $1$ olan, değerleri $[0, 1]$ içinde kalan bir $C^2$ fonksiyonuyla çarpın. Böyle bir $u$, @eq:strm-conditions koşullarının hepsini sağlar, dolayısıyla madde 3 gereğince $S_N u \to u$ düzgün yakınsar. Yeterince büyük $N$ için
$$ \| f - S_N f \|_w \le \| f - S_N u \|_w \le \| f - u \|_w + \| u - S_N u \|_w < 2 \varepsilon . $$
Böylece $\| f - S_N f \|_w \to 0$ olur ve yukarıdaki formül $\sum_k c_k^2 = \| f \|_w^2$ eşitliğini verir.
:::

$\sum_k c_k \varphi_k$ serisine $f$'nin **özfonksiyon açılımı** (eigenfunction expansion) denir ve madde 2, bu açılım için Parseval özdeşliğidir. $[0, 1]$ üzerinde Dirichlet koşullarıyla $-y'' = \lambda y$ için $\varphi_k = \sqrt2 \sin k\pi t$ olur ve teorem, Bölüm 7'nin @ex:bvp-sine-series örneğinde varsaydığı Fourier sinüs serisinin yakınsamasını verir. Neumann koşullarıyla kosinüs serisini verir. Periyodik koşullar ayrık değildir ve özdeğerleri basit olmayabilir, ama benzer bir ispat onlar için de işler. N8, Fourier serilerini kendi başına ele alır.

## Değişken telin açılımı

@ex:strm-euler örneğindeki tel için $y_k = \sqrt{1 + t} \sin\big( k\pi \ln(1 + t) / \ln 2 \big)$ özfonksiyonlarında, $s = \ln(1 + t)/\ln 2$ değişken değiştirmesiyle $\| y_k \|_w^2 = \frac{\ln 2}{2}$ bulunur. @fig:strm-expansion içindeki resim, $c_k = \langle f, y_k \rangle_w / \| y_k \|_w^2$ katsayılarıyla $f(t) = \min(t, 1 - t)$ çadır fonksiyonunun açılımını gösteriyor. İlk dördü $0.3279$, $-0.0436$, $-0.0266$ ve $0.0188$'dir. Çadırın sinüs serisinin tersine, çift katsayılar $0$ değildir, çünkü özfonksiyonlar $t = \frac12$ noktasına göre simetrik değildir. Kısmi toplamların en büyük hatası $N = 1$ için $0.113$, $N = 3$ için $0.063$ ve $N = 15$ için $0.014$'tür ve hep köşededir. Çadırın bir köşesi vardır, yani $C^2$ sınıfında değildir ve madde 3 uygulanmaz. Yine de yakınsama, @exr:bvp-fourier-tent alıştırmasındaki çadırın sinüs serisinde olduğu gibi düzgündür.

::: figure fig:strm-expansion {fig=n4-strm-expansion width=1.0}
$f(t) = \min(t, 1 - t)$ çadırı (gri) ve $y(0) = y(1) = 0$ ile $-y'' = \lambda y / (1 + t)^2$ telinin özfonksiyonlarına açılımının kısmi toplamları: $N = 1$ (noktalı çizgi), $3$ (kesikli çizgi) ve $15$ (sürekli çizgi). En büyük hatalar $0.113$, $0.063$ ve $0.014$'tür ve $N = 15$ için $\| \cdot \|_w$ normundaki hata $0.003$'ün altındadır.
:::

## Denklemleri açılımla çözmek

Açılım, özvektörlerden oluşan bir tabanın simetrik bir matrisi köşegenleştirmesi gibi $L$'yi köşegenleştirir. $\lambda$ bir özdeğer olmasın ve $g$ sürekli olsun. $y$, koşullarla $L y - \lambda w y = w g$ probleminin çözümüyse Lagrange özdeşliği $\langle y, \varphi_k \rangle_w (\lambda_k - \lambda) = \langle g, \varphi_k \rangle_w$ verir; dolayısıyla çözüm şudur:
$$ y = \sum_k \frac{\langle g, \varphi_k \rangle_w}{\lambda_k - \lambda} \, \varphi_k . $$ {#eq:strm-resolvent}
Aynı biçimde, uç koşulları @eq:strm-conditions olan bir çubuğun $c(t) u_\tau = (k(t) u_t)_t$ ısı denkleminin çözümü $u(t, \tau) = \sum_k a_k e^{-\lambda_k \tau} \varphi_k(t)$ olur; burada $a_k$, başlangıç sıcaklığının $c$ ağırlığına göre katsayılarıdır. Her mod kendi hızıyla söner ve büyük zamanlarda sıfırı olmayan ilk mod, diğerlerine baskın gelir. Bu, değişkenlerine ayırma yöntemidir ve N9 bunun üzerine kurulur.

::: check chk:strm-expansion
1. Özfonksiyonları değiştirmeden $q$ neden $q + c w$ olarak kaydırılabilir?
2. $f = \sin \pi t + 3 \sin 2\pi t$ fonksiyonunun, Dirichlet telinin $\sqrt2 \sin k\pi t$ özfonksiyonlarındaki katsayılarını bulun.
3. $\lambda_1 > 0$ olan problem için $K$ operatörünün özdeğerleri nelerdir?
:::
