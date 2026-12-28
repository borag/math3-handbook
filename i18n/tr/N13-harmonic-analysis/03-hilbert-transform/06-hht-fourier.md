---
title: "Fourier integralleri ve Fourier serileri"
source: content/N13-harmonic-analysis/03-hilbert-transform/06-hht-fourier.md
source_hash: "ebf5439b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Fourier integralinin $S_R f$ kısmi integrali $(-R, R)$'deki frekansları tutar. Sembolü $1_{(-R, R)}(\xi) = \frac12 ( \operatorname{sgn}(\xi + R) - \operatorname{sgn}(\xi - R) )$'dir. Sembolü $a$ kadar kaydırmak, fonksiyonu $e^{2 \pi i a x}$ ile çarpmaktır. Demek ki $S_R$, $H$'nin iki kopyasından oluşur ve $H$'nin sınırlarını aynı anda bütün $R$ için taşır.

## Periyodik eşlenik fonksiyon

$\mathbb{T} = \mathbb{R} / \mathbb{Z}$, $[0, 1)$ üzerindeki Lebesgue ölçüsüyle alınsın, $e_k(x) = e^{2 \pi i k x}$ olsun ve $c_k(f) = \int_0^1 f \overline{e_k} \, dx$ olsun. $\theta = 2 \pi x$ değişken değiştirmesi N8'in sonuçlarını buraya taşır.

::: definition def:hht-conjugate (Periyodik eşlenik fonksiyon)
$f \in L^2(\mathbb{T})$'nin **periyodik eşlenik fonksiyon**u (periodic conjugate function), şunu sağlayan $\tilde f \in L^2(\mathbb{T})$ fonksiyonudur:
$$ c_k(\tilde f) = -i \operatorname{sgn}(k) \, c_k(f) \qquad (k \in \mathbb{Z}) . $$ {#eq:hht-conjugate}
:::

::: lean def:hht-conjugate
:::

Demek ki $k \ge 1$ için $\cos 2 \pi k x$'in eşleniği $\sin 2 \pi k x$'tir ve bir sabitin eşleniği $0$'dır. $f$, $c_0(f) = 0$ olan ve $1$ periyoduyla sürdürülen bir trigonometrik polinomsa $\tilde f$, @exr:hht-sine alıştırmasındaki anlamda $Hf$'dir. @exr:hht-cotangent, $\cot \pi x$ çekirdeğini verir.

::: proposition prop:hht-conjugate (Eşlenik fonksiyonun sınırları) {lean="none: Mathlib has no conjugate function"}
$1 < p < \infty$ için öyle bir $B_p$ sabiti vardır ki bütün $f \in L^2(\mathbb{T}) \cap L^p(\mathbb{T})$ için $\lVert \tilde f \rVert_p \le B_p \lVert f \rVert_p$'dir. Demek ki $f \mapsto \tilde f$, $L^p(\mathbb{T})$ üzerinde sınırlı bir operatöre genişler.
:::

::: proof
*$c_0 = 0$ olan polinomlar.* $f = f_+ + f_-$ bir trigonometrik polinom olsun; burada $f_+$'nın yalnızca $k > 0$, $f_-$'nin yalnızca $k < 0$ frekansları vardır. O zaman $\tilde f = -i f_+ + i f_-$'dir. Demek ki $f \tilde f = -i f_+^2 + i f_-^2$'dir, bunun eşleniği $-f_+^2 - f_-^2$'dir ve
$$ \tilde f^{\,2} = -f_+^2 + 2 f_+ f_- - f_-^2 = f^2 + 2 (f \tilde f)^{\sim} . $$ {#eq:hht-square-circle}
$f \tilde f$ çarpımı yine $c_0 = 0$ olan bir polinomdur. Demek ki @eq:hht-doubling geçerlidir ve @thm:hht-riesz teoreminin Adım 1'indeki gibi $p = 2, 4, 8, \dots$ için $\lVert \tilde f \rVert_p \le \cot \frac{\pi}{2p} \lVert f \rVert_p$'dir.

*$p = 2^k$ için bütün $f$'ler.* Bir $f$ polinomu için bunu, normu en çok $2 \lVert f \rVert_p$ olan ve eşleniği aynı olan $f - c_0(f)$'ye uygularız. $f \in L^p$ için $\sigma_N f$ Fejér ortalamaları $L^p$'de ve $L^2$'de $f$'ye yakınsar (@thm:fejr-fejer). Eşleniklerinin bir alt dizisi hemen her yerde $\tilde f$'ye yakınsar ve Fatou lemması $B_p = 2 \cot \frac{\pi}{2p}$ verir.

*Öteki $p$'ler.* $p > 2$ için $2$'nin iki kuvveti arasında @thm:hip-riesz-thorin teoremini kullanırız. Parseval formülü gereğince $f, g \in L^2$ için $\int \tilde f g = - \int f \tilde g$'dir. Demek ki @lem:hip-converse, önceki gibi, $p < 2$ durumunu $B_p = B_{p'}$ ile verir.
:::

## $L^p$'de yakınsaklık

$1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R})$ ve $R > 0$ için $S_R f$ şöyle tanımlansın:
$$ S_R f(x) = \int_{\mathbb{R}} f(x - y) \, \frac{\sin 2 \pi R y}{\pi y} \, dy . $$ {#eq:hht-partial-integral}
Çekirdek $L^{p'}$'dedir. $f \in L^1 \cap L^2$ için bu, $\int_{-R}^R \hat f(\xi) e^{2 \pi i x \xi} \, d\xi$'dir. Çember üzerinde $S_N f = \sum_{|k| \le N} c_k(f) e_k$ olsun (@def:fser-partial-sum).

::: theorem thm:hht-partial-sums ($L^p$'de yakınsaklık) {lean="none: Mathlib has convergence of Fourier series in L2 only"}
$1 < p < \infty$ olsun.

1. $f \in L^p(\mathbb{R})$ ve $R > 0$ için $\lVert S_R f \rVert_p \le N_p \lVert f \rVert_p$'dir ve $R \to \infty$ iken $\lVert S_R f - f \rVert_p \to 0$'dır.
2. $f \in L^p(\mathbb{T})$ ve $N \ge 0$ için $\lVert S_N f \rVert_p \le (B_p + 1) \lVert f \rVert_p$'dir ve $N \to \infty$ iken $\lVert S_N f - f \rVert_p \to 0$'dır.
3. $p = 1$ için ikisi de geçersizdir. $f \in L^1(\mathbb{R})$ ve $\hat f(R) \ne 0$ ise $S_R f \notin L^1(\mathbb{R})$'dir. $S_N f$'nin $L^1(\mathbb{T})$'de yakınsamadığı bir $f \in L^1(\mathbb{T})$ vardır.
:::

::: proof
*Madde 1.* $M_a f(x) = e^{2 \pi i a x} f(x)$ olsun. $M_a f$'nin dönüşümü $\hat f(\xi - a)$'dır. Demek ki $M_{-R} H M_R$'nin sembolü $-i \operatorname{sgn}(\xi + R)$'dir ve $L^1 \cap L^2$ üzerinde
$$ S_R = \frac{i}{2} \big( M_{-R} H M_R - M_R H M_{-R} \big) $$ {#eq:hht-modulation}
$M_a$ çarpanları normları değiştirmez, dolayısıyla $f \in L^1 \cap L^2 \cap L^p$ için $\lVert S_R f \rVert_p \le N_p \lVert f \rVert_p$'dir. $f \in L^p$ için, $L^p$'de $f_n \to f$ olan böyle $f_n$'ler alın. O zaman Hölder eşitsizliği gereğince her $x$ için $S_R f_n(x) \to S_R f(x)$'tir ve Fatou lemması sınırı verir.

Yakınsaklık için $F_\lambda(x) = \lambda \big( \frac{\sin \pi \lambda x}{\pi \lambda x} \big)^2$, doğrunun Fejér çekirdeği olsun. Dönüşümü $\max(0, 1 - \frac{|\xi|}{\lambda})$'dır. $g \in L^1 \cap L^2 \cap L^p$ için $g_\lambda = g * F_\lambda$ fonksiyonunun $[-\lambda, \lambda]$ dışında frekansı yoktur, dolayısıyla $R > \lambda$ için $S_R g_\lambda = g_\lambda$'dır. $\int F_1 = 1$ ve $F_\lambda(x) = \lambda F_1(\lambda x)$ olduğundan, @prop:lsp-translation ve baskın yakınsaklık $\lambda \to \infty$ iken $\lVert g_\lambda - g \rVert_p \le \int F_1(y) \lVert g(\cdot - \tfrac{y}{\lambda}) - g \rVert_p \, dy \to 0$ verir. Demek ki bütün büyük $R$'ler için $S_R h = h$ olan $h$ fonksiyonları yoğundur ve böyle $h$ için
$$ \limsup_{R \to \infty} \lVert S_R f - f \rVert_p \le \limsup_{R \to \infty} \lVert S_R (f - h) \rVert_p + \lVert h - f \rVert_p \le (N_p + 1) \lVert f - h \rVert_p . $$

*Madde 2.* $N = 0$ için $S_0 f = c_0(f)$'dir. $f \in L^2(\mathbb{T})$ ve $N \ge 1$ için katsayıların karşılaştırılması şunu verir:
$$ S_N f = \frac{i}{2} \big( e_{-N} \, (e_N f)^{\sim} - e_N \, (e_{-N} f)^{\sim} \big) + \frac12 \big( c_{-N}(f) e_{-N} + c_N(f) e_N \big) . $$ {#eq:hht-modulation-circle}
Birinci parça $\pm N$ frekanslarını $\frac12$ çarpanıyla tutar ve ikinci parça bunu düzeltir. $|c_k(f)| \le \lVert f \rVert_p$ olduğundan sınır $f \in L^2 \cap L^p$ için, sonra bütün $f \in L^p$ için çıkar. Trigonometrik polinomlar @thm:fejr-fejer gereğince yoğundur ve onlar için büyük $N$'de $S_N h = h$'dir.

*Madde 3.* $f \in L^1(\mathbb{R})$ için $S_R f$ fonksiyonu $L^2$'dedir, çünkü çekirdek $L^2$'dedir, ve dönüşümü $1_{(-R, R)} \hat f$'dir. $S_R f$, $L^1$'de olsaydı dönüşümü hemen her yerde sürekli bir fonksiyona eşit olurdu. Ama $R$'de bir sıçraması vardır. Çember için olan iddia @exr:hht-l1-divergence alıştırmasıdır.
:::

@fig:hht-partial-sums, tekil bir noktası olan bir fonksiyonun kısmi toplamlarını gösteriyor.

::: figure fig:hht-partial-sums {fig=n13-hht-partial-sums width=0.95}
Solda: $(-\frac12, \frac12)$ üzerinde, $1$ periyoduyla sürdürülen $|x|^{-1/2}$ fonksiyonu ve $N = 4$ ve $N = 16$ için kısmi toplamları. Sağda: $N = 1, 2, 4, \dots, 64$ için $\lVert S_N f - f \rVert_{3/2}$ uzaklığı. Kesikli eğri $N^{-1/6}$'nın bir katıdır. Fonksiyon $p < 2$ için $L^p$'dedir, $L^2$'de değildir.
:::

::: example ex:hht-cos-log ($L^1$'de olup eşlenik serisi $L^1$'den gelmeyen bir fonksiyon)
$k \ge 2$ için $a_k = \frac{1}{\log k}$ olsun. $a_1$ ve $a_0$'ı, bütün $k \ge 0$ için $a_k - 2 a_{k+1} + a_{k+2} \ge 0$ olacak biçimde seçeriz. Bu olanaklıdır, çünkü $\frac{1}{\log x}$, $x > 1$ için konvekstir. $F_n$, katsayıları $\max(0, 1 - \frac{|k|}{n})$ olan periyodik Fejér çekirdeği olsun. Pozitiftir ve integrali $1$'dir. İki kez kısmi toplama şunu verir:
$$ f = \sum_{n \ge 1} n (a_{n-1} - 2 a_n + a_{n+1}) F_n , \qquad \sum_{n \ge 1} n (a_{n-1} - 2 a_n + a_{n+1}) = a_0 , \qquad c_k(f) = a_{|k|} . $$
Demek ki $f \in L^1(\mathbb{T})$'dir ve $\sum_{k \ge 2} \frac{\cos 2 \pi k x}{\log k}$, $L^1$'deki $\frac12 (f - a_0) - a_1 \cos 2 \pi x$ fonksiyonunun Fourier serisidir.

Şimdi $\sum_{k \ge 2} \frac{\sin 2 \pi k x}{\log k}$'nin bir $g \in L^1(\mathbb{T})$'nin Fourier serisi olduğunu varsayalım. $G(x) = \int_0^x g \, dy$ olsun. $c_0(g) = 0$ olduğundan $G$, $\mathbb{T}$ üzerinde süreklidir ve $|k| \ge 2$ için $c_k(G) = \frac{c_k(g)}{2 \pi i k} = - \frac{1}{4 \pi |k| \log |k|}$'dir. $G$'nin $0$'daki Fejér ortalamaları @thm:fejr-fejer gereğince yakınsar. Bu katsayıların hepsi aynı işaretlidir, dolayısıyla $\sum \frac{1}{k \log k}$ yakınsardı. Ama ıraksar, dolayısıyla böyle bir $g$ yoktur.

@prop:hht-conjugate önermesinin sınırı $p = 1$ için geçerli olsaydı, $f$'nin Fejér ortalamalarının eşlenikleri $L^1(\mathbb{T})$'de bir Cauchy dizisi olurdu. Limitlerinin katsayıları $-i \operatorname{sgn}(k) \, a_{|k|}$ olurdu. Bunlar $2 g + 2 a_1 \sin 2 \pi x$'in katsayılarıdır ve böyle bir $g$'nin bulunmadığını gördük. Demek ki sınır $p = 1$'de geçersizdir.
:::

## Ortogonal seriler

Bir noktadaki yakınsaklık hakkında ne söyleyebiliriz? Önce yalnızca fonksiyonların ortogonal olduğunu kullanırız. $\mu$ bir ölçü olsun ve $u_1, u_2, \dots$, $L^2(\mu)$'de ortogonal olsun. $u_1 + \dots + u_j$ kısmi toplamı $j$'ye bağlıdır ve birçok $j$ vardır. Ama bunların her biri, kısa bir listeden alınan az sayıda bloğun toplamıdır.

::: lemma lem:hht-dyadic-max (Kısmi toplamların maksimumu) {lean="none: new; Mathlib has no maximal inequality for orthogonal functions"}
$u_1, \dots, u_n$, $L^2(\mu)$'de ortogonal ve $n \le 2^m$ olsun. O zaman
$$ \Big\lVert \max_{1 \le j \le n} |u_1 + \dots + u_j| \Big\rVert_2 \le (m + 1) \Big( \sum_{k=1}^n \lVert u_k \rVert_2^2 \Big)^{1/2} . $$ {#eq:hht-dyadic-max}
:::

::: proof
Sıfır fonksiyonları ekleyebiliriz, dolayısıyla $n = 2^m$ olsun. $0 \le i \le m$ için $\{1, \dots, 2^m\}$'yi uzunluğu $2^i$ olan $2^{m-i}$ bloğa ayırın ve $v_{i,1}, v_{i,2}, \dots$, $u_k$'lerin bu bloklar üzerindeki toplamları olsun (@fig:hht-dyadic-sums). $j$'nin ikili basamakları gereğince $\{1, \dots, j\}$ kümesi, her uzunluktan en çok bir blok içeren ayrık bir blok birleşimidir. Demek ki
$$ \max_j |u_1 + \dots + u_j| \le \sum_{i=0}^m \max_l |v_{i,l}| \le \sum_{i=0}^m \Big( \sum_l |v_{i,l}|^2 \Big)^{1/2} . $$
Her $i$ için son kökün $L^2(\mu)$'deki normu, ortogonallik gereğince $\big( \sum_l \lVert v_{i,l} \rVert_2^2 \big)^{1/2} = \big( \sum_k \lVert u_k \rVert_2^2 \big)^{1/2}$'dir. $i$'nin $m + 1$ değeri vardır.
:::

::: figure fig:hht-dyadic-sums {fig=n13-hht-dyadic-sums width=0.85}
$1$'den $16$'ya kadar olan indislerin blokları. $\{1, \dots, 13\}$ kümesi üç koyu bloğun birleşimidir, çünkü $13 = 8 + 4 + 1$'dir. Her satır en çok bir blok katar.
:::

::: theorem thm:hht-rademacher-menshov (Rademacher-Menshov) {lean="none: new; Mathlib has no theorem on almost everywhere convergence of orthogonal series"}
$\varphi_1, \varphi_2, \dots$, $L^2(\mu)$'de ortonormal olsun ve $a_k$'ler şunu sağlayan karmaşık sayılar olsun:
$$ A^2 = \sum_{k \ge 1} |a_k|^2 (1 + \log_2 k)^2 < \infty . $$
O zaman $\sum_k a_k \varphi_k$ hemen her yerde yakınsar ve $\big\lVert \sup_n \big| \sum_{k \le n} a_k \varphi_k \big| \big\rVert_2 \le 3 A$'dır.
:::

Bu, **Rademacher-Menshov teoremi**dir (Rademacher-Menshov theorem). Logaritma, kısmi toplamların sayısı için ödenen bedeldir.

::: proof
$m \ge 0$ için $P_m$, $a_k \varphi_k$'nin $2^m \le k < 2^{m+1}$ üzerindeki toplamı ve $Q_m$, bu bloğun kısmi toplamlarının modüllerinin maksimumu olsun. Blokta $1 + \log_2 k \ge m + 1$'dir. Demek ki $A_m^2 = \sum |a_k|^2 (1 + \log_2 k)^2$ toplamı blok üzerinden alınmak üzere, @lem:hht-dyadic-max şunu verir:
$$ \lVert P_m \rVert_2 \le \frac{A_m}{m + 1} , \qquad \lVert Q_m \rVert_2 \le (m + 1) \cdot \frac{A_m}{m + 1} = A_m , \qquad \sum_m A_m^2 = A^2 . $$
Cauchy-Schwarz eşitsizliği gereğince $\sum_m \lVert P_m \rVert_2 \le \big( \sum_m \frac{1}{(m+1)^2} \big)^{1/2} A = \frac{\pi}{\sqrt6} A$'dır. Demek ki $\sum_m |P_m|$, $L^2$'dedir ve hemen her yerde sonludur. Buna göre $k = 2^m - 1$'e kadar olan kısmi toplamlar hemen her yerde yakınsar. Ayrıca $\int \sum_m Q_m^2 \, d\mu \le A^2$'dir, dolayısıyla hemen her yerde $Q_m \to 0$'dır. $2^m$ ile $2^{m+1}$ arasında kısmi toplamlar en çok $Q_m$ kadar değişir, dolayısıyla dizinin tümü yakınsar. Son olarak $\sup_n | \cdot | \le \sum_m |P_m| + \big( \sum_m Q_m^2 \big)^{1/2}$ ve $\frac{\pi}{\sqrt6} + 1 < 3$'tür.
:::

Menshov, genel ortonormal sistemler için $\log^2 k$ çarpanının yerine daha küçüğünün konamayacağını gösterdi [@menshov1923]. Üstel fonksiyonlar için teorem gerçeğin çok uzağındadır.

## Carleson teoremi

$f \in L^1(\mathbb{T})$ için **Carleson operatörü** (Carleson operator), maksimal kısmi toplamdır:
$$ \mathcal{C} f(x) = \sup_{N \ge 0} |S_N f(x)| . $$ {#eq:hht-carleson-operator}

::: proposition prop:hht-maximal-principle (Maksimal bir sınır yakınsaklık verir) {lean="none: Mathlib has no general form of this principle"}
$1 \le p < \infty$ olsun ve $T_1, T_2, \dots$, $L^p(\mu)$'den, değerleri $\mathbb{C}$'de olan ölçülebilir fonksiyonlara giden doğrusal operatörler olsun. Şunu sağlayan bir $C$'nin bulunduğunu
$$ \mu\Big\{ \sup_N |T_N f| > \alpha \Big\} \le \frac{C}{\alpha^p} \lVert f \rVert_p^p \qquad (f \in L^p(\mu), \ \alpha > 0) , $$
ve $L^p(\mu)$'nün yoğun bir alt kümesindeki her $h$ için hemen her yerde $T_N h \to h$ olduğunu varsayalım. O zaman her $f \in L^p(\mu)$ için hemen her yerde $T_N f \to f$'dir.
:::

::: proof
$\Lambda f = \limsup_N |T_N f - f|$ olsun. Yoğun kümedeki $h$ için hemen her yerde $\Lambda f \le \sup_N |T_N(f - h)| + |f - h|$'dir. Demek ki $\mu\{ \Lambda f > 2 \alpha \} \le \frac{C + 1}{\alpha^p} \lVert f - h \rVert_p^p$'dir ve sağ taraf istediğimiz kadar küçük yapılabilir. Demek ki hemen her yerde $\Lambda f = 0$'dır.
:::

Fourier serileri için yoğun küme trigonometrik polinomların kümesidir. Demek ki bütün $f \in L^p(\mathbb{T})$ için hemen her yerde yakınsaklık, $\mathcal{C}$ için bir zayıf sınırdan çıkar.

::: remark rem:hht-carleson (Carleson ve Hunt teoremleri)
**Carleson teoremi** (Carleson's theorem), her $f \in L^2(\mathbb{T})$'nin Fourier serisinin hemen her yerde $f$'ye yakınsadığını söyler [@carleson1966]. Hunt, $1 < p < \infty$ için $\lVert \mathcal{C} f \rVert_p \le C_p \lVert f \rVert_p$'yi ispatladı, dolayısıyla seri $p > 1$ olmak üzere her $f \in L^p(\mathbb{T})$ için hemen her yerde yakınsar [@hunt1968]. $p = 1$ için bu yanlıştır: Kolmogorov, $L^1(\mathbb{T})$'de, Fourier serisi hemen her yerde ıraksayan bir fonksiyon kurdu [@kolmogorov1923]. Bu teoremleri ifade ediyoruz ve ispatlamıyoruz. @eq:hht-modulation-circle gereğince $\mathcal{C}$ için olan sınır, modüle edilmiş eşlenik fonksiyonların bütün $N$'ler üzerinden bir supremumu için bir sınırdır. @thm:hht-cotlar kesilmeler üzerinden supremumu denetler, ama bunu denetlemez.
:::

## Carleson teoreminin ispatı {#sec:hht-n37-link}

Daha sonraki N37 cildi, $\mathcal{C}$ için olan sınırı zaman-frekans analiziyle ispatlar. İspat, operatörü konum ve frekans düzlemindeki dikdörtgenler üzerinde yaşayan parçalara ayırır. @lem:hht-dyadic-max, bir blok listesinden elde edilen kazancın ilk örneğidir.

::: check chk:hht-fourier
1. $f \mapsto \frac12 (f + i \tilde f) + \frac12 c_0(f)$, $L^2(\mathbb{T})$ üzerindeki hangi operatördür? $1 < p < \infty$ için $L^p(\mathbb{T})$ üzerinde sınırlı mıdır?
2. $\hat f \ge 0$ ve $\hat f(0) = 1$ olmak üzere $f \in L^1(\mathbb{R})$ olsun. $S_R f$ her $R > 0$ için integrallenebilir midir?
3. @thm:hht-rademacher-menshov, $\sum_{k \ge 2} \frac{1}{\sqrt k \log^2 k} \varphi_k$'ye uygulanır mı?
:::
