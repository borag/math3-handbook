---
title: "Bir mürekkep damlası"
source: content/N9-partial-differential-equations/05-heat-equation/01-pht-opening.md
source_hash: "7a40007e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ölçekleme

$u(x, t)$ mürekkebin yoğunluğu ya da bir cismin sıcaklığı olsun; o zaman şu geçerlidir:
$$ u_t = \Delta u . $$ {#eq:pht-heat}
$u$ bir çözüm, $\lambda > 0$ ve $v(x, t) = u(\lambda x, \lambda^2 t)$ olsun. O zaman $(\lambda x, \lambda^2 t)$ noktasında $v_t = \lambda^2 u_t$ ve $\Delta v = \lambda^2 \Delta u$'dur, dolayısıyla $v$ de bir çözümdür. $\frac{|x|^2}{t}$ sayısı değişmez ve cevabın ona bağlı olmasını bekleriz.

Mürekkebin toplam miktarı aynı kalır, diyelim ki $\int u(x, t) \, dx = 1$. $u(\lambda x, \lambda^2 t)$ fonksiyonunun integrali $\lambda^{-n}$'dir, dolayısıyla $\lambda^n u(\lambda x, \lambda^2 t)$ yine, toplam miktarı $1$ olan ve $0$'daki bir damladan başlayan bir çözümdür. Damlanın yalnızca bir geleceği varsa şu geçerlidir:
$$ \lambda^n u(\lambda x, \lambda^2 t) = u(x, t) \qquad \text{şunların her biri için: } \lambda > 0 . $$ {#eq:pht-scaling}
$\lambda = t^{-1/2}$ alın. O zaman $u(x, t) = t^{-n/2} \, u\big( t^{-1/2} x, 1 \big)$ olur.

::: definition def:pht-similarity (Benzerlik çözümü)
Isı denkleminin, bir $\alpha$ sayısı ve $\mathbb{R}^n$ üzerinde profil denen bir $v$ fonksiyonu ile
$$ u(x, t) = t^{-\alpha} \, v\Big( \frac{x}{\sqrt t} \Big) , \qquad t > 0 , $$ {#eq:pht-similarity}
biçiminde olan bir çözümüne **benzerlik çözümü** (similarity solution) denir.
:::

::: lean def:pht-similarity
:::

Grafiği, iki eksenin uzatılması farkıyla, her zaman aynı eğridir. $\alpha = \frac n2$ olsun ve yalnızca uzaklığa bağlı bir profil arayın: $v(y) = w(|y|)$. $r = \frac{|x|}{\sqrt t}$ ile şunu elde ederiz:
$$ u_t = -t^{-n/2 - 1} \Big( \frac n2 w + \frac r2 w' \Big) , \qquad \Delta u = t^{-n/2 - 1} \Big( w'' + \frac{n-1}{r} w' \Big) , $$
burada ikinci formül, $r = |x| t^{-1/2}$ için iki kez kullanılan zincir kuralından çıkar (aynı hesap @eq:plp-radial-laplacian eşitliğini verir). Demek ki $u$, $x \ne 0$ için @eq:pht-heat denklemini ancak ve ancak $w'' + \frac{n-1}{r} w' + \frac r2 w' + \frac n2 w = 0$ ise çözer. $r^{n-1}$ ile çarpın; sol taraf bir türevdir:
$$ \Big( r^{n-1} w' + \tfrac12 r^n w \Big)' = 0 . $$ {#eq:pht-profile}
Parantez içindeki fonksiyon sabittir. $r \to 0$ iken $w$ ve $w'$ sınırlı kalıyorsa ve $n \ge 2$ ise bu sabit $0$'dır. $n = 1$ için sabit $w'(0)$'dır; bu, çift fonksiyon olan pürüzsüz bir profil için $0$'dır. Demek ki $w' = -\frac r2 w$ ve $w(r) = b \, e^{-r^2/4}$'tür. $1$ olan toplam miktar $b$ sayısını belirler, çünkü @prop:cvar-gaussian ve $y = 2z$ değişken değiştirmesi gereğince $\int_{\mathbb{R}^n} e^{-|y|^2/4} \, dy = (4\pi)^{n/2}$'dir.

## Isı çekirdeği

$\mathbb{R}^n$ üzerindeki [[heat-kernel|ısı çekirdeği]] şu fonksiyondur:
$$ K_t(x) = \frac{1}{(4\pi t)^{n/2}} \, e^{-|x|^2/(4t)} , \qquad x \in \mathbb{R}^n , \; t > 0 . $$ {#eq:pht-kernel}
N8 onu Fourier dönüşümüyle bulur (@def:fpde-heat-kernel) ve onun çember üzerindeki akrabasını içerir (@def:fwrk-heat-kernel). @fig:pht-scaling, @fig:pht-opening içindeki eğrilerin nasıl tek bir eğri üzerine düştüğünü gösteriyor.

::: figure fig:pht-scaling {fig=n9-pht-scaling width=0.95}
(a) $n = 1$ ve $t = \frac14, 1, 4$ için $K_t(x)$ çekirdeği. (b) $\sqrt t \, K_t(x)$'in $\frac{x}{\sqrt t}$ üzerinde çizilmesiyle elde edilen aynı üç eğri. Bunlar tek bir eğridir: $(4\pi)^{-1/2} e^{-y^2/4}$ profili. İşaretler üç eğrinin değerleridir.
:::

::: proposition prop:pht-kernel (Isı çekirdeği) {lean="none: this library has only that the kernel is positive with integral `1`, not the heat equation or the rule for `K_s * K_t`"}
1. $K_t(x)$ pozitiftir ve $\mathbb{R}^n \times (0, \infty)$ üzerinde her mertebeden sürekli kısmi türevleri vardır. Orada $u_t = \Delta u$ denklemini çözer.
2. Her $t > 0$ için $\int_{\mathbb{R}^n} K_t(x) \, dx = 1$ ve $\int_{\mathbb{R}^n} |x|^2 K_t(x) \, dx = 2nt$'dir.
3. Her $\delta > 0$ için, $t \to 0$ iken $\int_{|x| > \delta} K_t(x) \, dx \to 0$ olur.
4. $s, t > 0$ için $K_s * K_t = K_{s+t}$'dir.
:::

::: proof
Madde 1. Formül, $K_t(x)$'in pozitif ve pürüzsüz olduğunu gösterir. Yukarıdaki hesap $x \ne 0$ için denklemi verir. İki taraf da süreklidir, dolayısıyla denklem $x = 0$'da da geçerlidir.

Madde 2. $x = \sqrt{4t} \, z$ değişken değiştirmesi, @prop:cvar-gaussian gereğince $\int K_t \, dx = \pi^{-n/2} \int e^{-|z|^2} \, dz = 1$ verir. Aynı yolla $\int |x|^2 K_t \, dx = 4t \, \pi^{-n/2} \int |z|^2 e^{-|z|^2} \, dz$ olur. Fubini teoremi (@thm:fub-fubini) gereğince son integral $n \pi^{(n-1)/2} \int_{\mathbb{R}} z^2 e^{-z^2} \, dz$'dir. Bir kısmi integrasyon $\int_{\mathbb{R}} z^2 e^{-z^2} \, dz = \frac12 \int_{\mathbb{R}} e^{-z^2} \, dz = \frac12 \sqrt\pi$ verir. Demek ki sonuç $4t \cdot \frac n2 = 2nt$'dir.

Madde 3. $|x| > \delta$ üzerinde $1 \le \frac{|x|^2}{\delta^2}$'dir, dolayısıyla 2. madde gereğince integral en çok $\frac{2nt}{\delta^2}$'dir.

Madde 4. @thm:ftr-gaussian ve ölçek değiştirme kuralı (@prop:ftr-rules) gereğince $K_t$'nin Fourier dönüşümü $e^{-4\pi^2 t |\xi|^2}$'dir. Dönüşüm evrişimleri çarpımlara çevirir (@thm:ftr-convolution), dolayısıyla iki tarafın da dönüşümü $e^{-4\pi^2 (s + t) |\xi|^2}$'dir. @cor:ftr-injective gereğince hemen her yerde eşittirler ve ikisi de süreklidir. @exr:pht-semigroup dönüşüm kullanmayan bir ispat verir.
:::

4\. madde gereğince, önce $s$ süresince, sonra $t$ süresince yayılan bir damla $s + t$ süresince yayılmıştır. 3\. madde gereğince küçük zamanlarda mürekkebin hemen hemen tamamı $0$'ın yakınındadır. Demek ki $K_t$, damlanın benzerlik çözümüdür.

::: example ex:pht-ink (Mürekkep ne kadar uzakta?)
2\. madde gereğince başlangıç noktasına uzaklığın karesinin ortalaması $2nt$'dir, difüzyon katsayısı $k$ iken $2nkt$'dir. Sudaki küçük moleküller için $k$ yaklaşık $10^{-9} \, \mathrm{m^2/s}$'dir. İnce bir boruda, $n = 1$ iken, bir gün sonra kareler ortalamasının karekökü $\sqrt{2 \cdot 10^{-9} \cdot 86400} \, \mathrm{m} = 0.0131 \, \mathrm{m}$'dir. $100$ gün sonra $13$ santimetredir. Bir hücrenin büyüklüğü olan $10^{-5} \, \mathrm{m}$ üzerinde difüzyon yaklaşık $0.05 \, \mathrm{s}$ sürer. Bir fincanda mürekkep çok daha hızlı yayılır, çünkü su hareket eder.

Borudaki mürekkebin yarısı $|x| \le 0.954 \sqrt{kt}$ içinde, $\%90$'ı $|x| \le 2.326 \sqrt{kt}$ içindedir. $kt = 1$ için bunlar, $\int_{-r}^r K_1 \, dx = 0.5$ ve $0.9$ olan $r$ sayılarıdır.
:::

Mürekkebin gerçek bir cephesi yoktur. $\sqrt{2kt}$ uzaklığı $\sqrt{k/(2t)}$ hızıyla büyür; bu hız başta büyüktür ve $0$'a yakınsar. Bölüm 2'nin taşıma denklemi için hız sabittir.

::: check chk:pht-opening
1. Mürekkebin yarısının başlangıç noktasından bir santimetreden daha uzakta olması için bir saat gerekiyor. Yarısı ne zaman üç santimetreden daha uzaktadır?
2. $u(x, t) = x$ ve $u(x, t) = x^2 + 2t$'nin $n = 1$ için çözüm olduğunu gösterin. Bunlar @eq:pht-similarity içindeki hangi $\alpha$ için benzerlik çözümüdür?
3. $n = 1$ ve $t = 1$ için $K_t(0)$'ı hesaplayın. $t$, $100$ katına çıkınca bu değer kaçta birine iner?
:::
