---
title: "Bağlantı: spektral teorem ve ters problemler"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/10-hske-link-n12.md
source_hash: "89d3a16a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün tekil değerlerinin yeniden ortaya çıktığı üç yer şunlardır. Sonraki hiçbir şey bunlara bağlı değildir.

## İz idealleri {#sec:hske-link-ideals link=N12}

$L^2$'deki bir çekirdek için $\sum s_n^2 < \infty$'dur. N12 bu koşulu bir aileye yerleştirir: $p \ge 1$ için $\mathcal{S}_p$ Schatten sınıfı, $\sum s_n^p < \infty$ olan kompakt operatörlerin kümesidir (@def:trid-schatten). Demek ki $\mathcal{S}_2$, Hilbert-Schmidt operatörlerinin kümesi, $\mathcal{S}_1$ ise iz sınıfıdır. Pürüzsüz bir çekirdeğin hangi sınıflarda olduğunu @thm:hske-smooth söyler. $\frac{\partial^r k}{\partial x^r}$, $L^2$'deyse $s_n \le C n^{-r - 1/2}$'dir ve her $p > \frac{2}{2r + 1}$ için $\sum s_n^p$ sonludur. $r \ge 1$ için bu, N12'nin ele almadığı bazı $p < 1$ değerleri için de geçerlidir. İz sınıfı için $L^2$'deki bir türev yeter. $V$ integral alma operatörü ancak ve ancak $p > 1$ ise $\mathcal{S}_p$'dedir (@ex:trid-volterra).

@cor:hske-weyl-sums içindeki çarpımlardan toplamlara geçiş adımı, $x_j = \ln |\mu_j|$, $y_j = \ln s_j$ ve $e^{pt}$ dışbükey fonksiyonuyla, @lem:trid-majorization lemmasının özel bir durumudur. $p = 1$ ile bu, iz sınıfından bir $T$ operatörünün özdeğerlerinin toplamının mutlak yakınsadığını gösterir. Lidskii teoremi daha fazlasını söyler: bu toplam $T$'nin izidir (@thm:trid-lidskii). Bir Mercer çekirdeği için iz $\int k(x, x) \, dx$'tir (@ex:trid-mercer). Bunu $e^{xy}$ üzerinde kontrol edebiliriz. En büyük altı özdeğerin toplamı $1.462652$'dir ve $\int_0^1 e^{x^2} \, dx = 1.462652$'dir.

## İntegral denklemlerinden gelen sistemler {#sec:hske-link-matrices link=C3}

Bir kuadratür kuralı $K f = g$'yi bir $A \mathbf{f} = \mathbf{g}$ sistemine dönüştürür. Böyle sistemleri C3 ele alır. Oradaki, bir matrisin resmi olan @fig:svdc-picard, buradaki @fig:hske-picard resmine benzer: verinin katsayıları, hataların düzeyine ulaşana kadar tekil değerlerle birlikte azalır. Ayrık Picard koşulu (@def:svdc-picard) bu azalmayı ister. Sonlu bir toplam her zaman yakınsadığından koşulda “ortalama olarak” ve “gürültü düzeyinin üstünde” sözleri vardır. Demek ki Picard ölçütünün tek bir matris için kesin bir biçimi yoktur.

@def:svdc-tikhonov içindeki minimum problemi, $\alpha = \lambda^2$ ile, bizimkidir ve @thm:svdc-filter, matrisler için @eq:hske-tikhonov formülüdür. @alg:svdc-tikhonov, $\lambda$ için $\delta$'yı gerektirmeyen bir kural ekler.

Bir sorunun cevabı C3'te değil, buradadır. $A$ matrisinin tersi olabilir. Öyleyse daha ince bir ızgara sonucu neden kötüleştirir? Sürekli bir çekirdek ve orta nokta kuralını, @alg:hske-singular algoritmasındaki ağırlıklarla alın. @lem:hske-approximation-numbers lemmasının 4. maddesi gereğince $A$'nın tekil değerleri $K$'ninkilere yakınsar, onlar da 0'a yakınsar. Demek ki ızgara inceldikçe $A^{-1}$'in normu sınırsız büyür. $K$'nin daha iyi bir yaklaşımı daha kötü bir matristir.

## Veri analizinde çekirdekler {#sec:hske-link-kernels link=C5}

C5, pozitif tanımlı bir $k$ çekirdeğinden (@def:krn-kernel) başlar ve ondan, $f(x) = \langle f, k(\cdot, x) \rangle$ olan fonksiyonların bir $\mathcal{H}_k$ Hilbert uzayını kurar (@thm:krn-moore-aronszajn). $[a, b]$ üzerinde sürekli bir çekirdek için bu uzayı özfonksiyonlarla betimleyebiliriz. $k = \sum \mu_n e_n(x) e_n(y)$, $\mu_n > 0$ ile, Mercer serisi olsun (@thm:krn-mercer). $\mathcal{H}$ şu fonksiyonların hepsinin kümesi olsun:
$$ f = \sum_n c_n \sqrt{\mu_n} \, e_n , \qquad \sum_n c_n^2 < \infty , \qquad \text{ve norm şudur:} \quad \lVert f \rVert_{\mathcal{H}}^2 = \sum_n c_n^2 = \sum_n \frac{\langle e_n, f \rangle^2}{\mu_n} . $$ {#eq:hske-native-space}
$\sum \mu_n e_n(x)^2 = k(x, x)$ sonlu olduğundan seri her $x$'te yakınsar. Sabit bir $x$ için $k(\cdot, x)$ fonksiyonunun katsayıları $\sqrt{\mu_n} \, e_n(x)$'tir, dolayısıyla $\langle f, k(\cdot, x) \rangle_{\mathcal{H}} = \sum c_n \sqrt{\mu_n} \, e_n(x) = f(x)$'tir. @thm:krn-moore-aronszajn teoremindeki teklik gereğince $\mathcal{H} = \mathcal{H}_k$'dir.

@eq:hske-native-space ifadesindeki toplam, $s_n^2$'nin yerinde $\mu_n$ ile, Picard ölçütündekine benzer. $k = \min(x, y)$ için $\mu_n = s_n(V)^2$'dir ve özfonksiyonlar $V$'nin $\tilde e_n$'leridir. Demek ki $f \in \mathcal{H}_k$, $V h = f$'nin bir $h \in L^2[0, 1]$ çözümü olduğu anlamına gelir ve $\lVert f \rVert_{\mathcal{H}} = \lVert h \rVert = \lVert f' \rVert$'dir.

Çekirdek ridge regresyonu (@prop:krn-ridge), $K f$'nin yerinde $f(x_1), \dots, f(x_n)$ değerleri ve $\mathcal{H}_k$'nin normu ile, @sec:hske-tikhonov kısmının yöntemidir. $\mu_n$'ler, Gauss çekirdeğindeki gibi, hızlı azalıyorsa $f$'nin yalnızca az sayıda terimi veriyi izleyebilir. Ötekiler, $\lambda \lVert f \rVert_{\mathcal{H}}^2$ bedeli yüzünden küçük kalır.
