---
title: "Bağlantı: tekil integraller"
source: content/N24-integral-equations/06-cauchy-plemelj/09-plem-link-n13.md
source_hash: "4a054098"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümü N13'ün harmonik analiziyle birleştirir. Sonraki hiçbir şey buna bağlı değildir.

## $L^p$'de yoğunluklar {#sec:plem-link-lp link=N13}

@prop:plem-line gereğince doğru üzerindeki $S$ operatörü, $i$ çarpı Hilbert dönüşümüdür. Demek ki M. Riesz'in olan @thm:hht-riesz, $S$ üzerine bir ifadedir: $1 < p < \infty$ için $S$ operatörünün $L^p(\mathbb{R})$'ye sınırlı bir genişlemesi vardır ve orada $S^2 = i^2 H^2 = I$'dır.

Çember üzerinde N13'te, çarpanları $-i \operatorname{sgn} k$ olan $\tilde f$ [[periodic-conjugate-function|periyodik eşlenik fonksiyon]]u vardır (@def:hht-conjugate). @eq:plem-circle gereğince
$$ S\varphi = i \tilde \varphi + \hat \varphi(0) . $$ {#eq:plem-conjugate}
Buradan @prop:hht-conjugate, $1 < p < \infty$ için $S$'nin $L^p(\mathbb{T})$'ye sınırlı bir genişlemesini verir.

$C^2$ sınıfından bir kapalı eğri için @eq:plem-compare eşitliğini kullanırız. Kalan integral operatörünün çekirdeği sınırlı bir küme üzerinde süreklidir, dolayısıyla $L^1$'i sürekli fonksiyonlara gönderir. Bu yüzden $S$'nin, $1 < p < \infty$ için $L^p(\Gamma)$'ya sınırlı bir genişlemesi vardır. Yoğunluk gereğince yine $S^2 = I$'dır, dolayısıyla $P_+$ ve $P_-$, $L^p(\Gamma)$ üzerinde sınırlı izdüşümlerdir ve $\varphi = P_+ \varphi + P_- \varphi$'dir. Bu, @sec:plem-circle kısmının son parçasındaki birinci ifadedir, şimdi bir ispatla.

## Köşeleri olan eğriler {#sec:plem-link-lipschitz link=N13}

$g \colon \mathbb{R} \to \mathbb{R}$, $|g(x) - g(y)| \le N |x - y|$'yi sağlasın ve $\Gamma$ onun grafiği olsun. $x$ parametresiyle $S$'nin çekirdeği $\frac{1}{\pi i}(1 + i g'(y)) \, K(x, y)$'dir; burada
$$ K(x, y) = \frac{1}{y - x + i (g(y) - g(x))} . $$ {#eq:plem-graph-kernel}
$1 + i g'(y)$ çarpanı, hemen hemen her yerde var olan, $y$'nin sınırlı bir fonksiyonudur. Demek ki soru, çekirdeği $K$ olan operatörün sınırlı olup olmadığıdır.

$K$, $\delta = 1$ ile bir [[calderon-zygmund-kernel|Calderón-Zygmund çekirdeği]]dir (@def:hcz-kernel). Birincisi, paydanın gerçek kısmı $y - x$ olduğundan $|K(x, y)| \le \frac{1}{|x - y|}$'dir. İkincisi, $|x - z| > 2|y - z|$ olsun. O zaman $|x - y| \ge \frac12 |x - z|$'dir ve
$$ |K(x, y) - K(x, z)| = \frac{|z - y + i(g(z) - g(y))|}{|x - y + i(g(x) - g(y))| \, |x - z + i(g(x) - g(z))|} \le \frac{2 (1 + N) |y - z|}{|x - z|^2} . $$
$K(y, x) = -K(x, y)$ olduğundan üçüncü koşul ikincisinden çıkar.

Demek ki N13'ün yöntemleri uygulanır. Operatör $L^2(\mathbb{R})$ üzerinde sınırlıysa @thm:hcz-weak, $1 < p < \infty$ için $L^p$ üzerindeki sınırları ve $p = 1$ için zayıf sınırı verir. Ama burada zor olan, $L^2$ üzerindeki sınırdır. $K$, $x - y$'nin bir fonksiyonu değildir, dolayısıyla çarpan yoktur ve @thm:hcz-main yardımcı olmaz. Bu sınır, Coifman, McIntosh ve Meyer'in teoremidir.

## Hemen hemen her noktada limitler {#sec:plem-link-pointwise link=N13}

$\varphi \in L^p(\Gamma)$ için $S$ operatörü bir genişlemeyle tanımlandı. Esas değer var mıdır? Doğru üzerinde N13 bunu maksimal Hilbert dönüşümüyle cevaplar: $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R})$ için $|x - y| \le \varepsilon$ boşluklu integraller hemen hemen her $x$ için yakınsar (@cor:hht-pointwise).

Bu, $C^2$ sınıfından bir $\Gamma$ kapalı eğrisi üzerinde aynısını verir. @lem:plem-comparison gereğince $|\sigma - s| \le \pi$ için $\frac{\gamma'(\sigma)}{\gamma(\sigma) - \gamma(s)}$ çekirdeğinin $\frac{1}{\sigma - s}$'den farkı sınırlı bir fonksiyondur. Demek ki parametrede bir boşlukla alınan esas değer hemen hemen her $s$ için vardır. $|\tau - t| \le \varepsilon$ boşluğu, uçlarının $s \pm \frac{\varepsilon}{|\gamma'(s)|}$'den farkı en çok $B \varepsilon^2$ olan bir $\sigma$ aralığıdır. Bu iki kısa parça üzerinde çekirdek en çok $\frac{B}{\varepsilon}$'dur. $f(\sigma) = \varphi(\gamma(\sigma))$ olsun. $s$, $f$'nin bir Lebesgue noktasıysa $|f(\sigma) - f(s)|$'nin iki parça üzerindeki integrali $o(\varepsilon)$, $|f(s)|$'nin integrali $O(\varepsilon^2)$'dir. Demek ki boşluğun değiştirilmesi, 0'a yakınsayan bir hata verir.

$p > 1$ için bu esas değerin $\pi i$'ye bölümü, hemen hemen her noktada $S\varphi$'dir. Gerçekten de @cor:hht-pointwise içindeki maksimal fonksiyonun sınırı ve çekirdeklerin sınırlı farkı, bunun $L^p(\Gamma)$ üzerinde sınırlı bir operatör tanımladığını gösterir. Bu operatör Hölder fonksiyonları üzerinde $S$ ile uyuşur ve bunlar $L^p(\Gamma)$'da yoğundur.
