---
title: "C6'nın önceki ciltlerden hatırlattıkları"
source: content/C6-signal-processing/00-front/03-c6-recall.md
source_hash: "408939c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitap N8'in, C3'ün, P1'in, C4'ün ve kapanışının geri kalanının tanımladıklarını yeniden tanımlamaz. Bu sayfa, kitabın hatırlattığı ana sonuçları, her fikir grubu için kısa bir paragrafla ve bölümlerin onları ilk kullanış sırasıyla listeler. Her paragraf önceki ciltlerin etiketlerini belirtir, böylece tanımın ya da teoremin kendisini açabilirsiniz. Sayfa, bütün kitap boyunca geri gelen dört sinyalle ve filtreyle biter. Bunların sayılarını kısa bir Python programı kontrol etti.

## Bölüm 1'den başlayarak kullanılanlar

**Doğru üzerinde Fourier dönüşümü.** $f \in L^1(\mathbb{R})$ için bu, $\hat f(\xi) = \int f(x)\, e^{-2\pi i x\xi}\, dx$'tir (@def:ftr-fourier-transform). $f$'yi $h$ kadar ötelemek $\hat f(\xi)$'yi $e^{-2\pi i h\xi}$ ile çarpar, bir $e^{2\pi i x\eta}$ çarpanı ise $\hat f$'yi $\eta$ kadar öteler (@prop:ftr-rules). İntegrallenebilir iki fonksiyonun evrişiminin dönüşümü, dönüşümlerinin çarpımıdır (@thm:ftr-convolution). $e^{-\pi x^2}$ Gauss fonksiyonu kendi dönüşümüdür (@thm:ftr-gaussian). $f$ ve $\hat f$'nin ikisi de integrallenebilirse hemen her $x$ için $f(x) = \int \hat f(\xi)\, e^{2\pi i x\xi}\, d\xi$ olur (@thm:ftr-inversion). Bunların hepsi, $x\xi$ yerine $x \cdot \xi$ ile, $\mathbb{R}^n$ üzerinde de geçerlidir ve Bölüm 6-8 bunu düzlemde kullanır.

**$L^2$'de dönüşüm.** Schwartz uzayı (@def:ftr-schwartz) üzerindeki dönüşümün $L^2(\mathbb{R})$'ye yalnız bir sürekli genişlemesi vardır (@def:plch-transform-l2). Bu genişleme doğrusal ve örtendir ve iç çarpımları korur, dolayısıyla $\|\mathcal{F}f\|_2 = \|f\|_2$'dir (@thm:plch-plancherel). $f \in L^2(\mathbb{R})$ için $x$'teki otokorelasyon $\int |\mathcal{F}f(\xi)|^2 e^{2\pi i x\xi}\, d\xi$'dir (@prop:plch-autocorrelation).

**$L^2$'de Fourier serileri.** Karesi toplanabilir her $(c_n)$ dizisi, $L^2(\mathbb{T})$'deki yalnız bir fonksiyonun Fourier katsayıları dizisidir ve iki uzay arasındaki dönüşüm normu korur (@thm:ltwo-riesz-fischer). Demek ki sonlu enerjili bir $x$ sinyali, bir periyodun $L^2$'sinde bir $\hat x(\omega) = \sum_n x[n]\, e^{-in\omega}$ fonksiyonu verir. $x[n]$ sayısı, onun indisi $-n$ olan Fourier katsayısıdır.

**Hilbert uzayları.** Bir Hilbert uzayı üzerindeki sınırlı bir doğrusal fonksiyonel, sabit tutulan bir vektörle iç çarpımdır (@thm:hilb-riesz-frechet). Ortonormal bir ailenin tamamına yalnızca $0$ ortogonalse bu aile bir tam ortonormal sistemdir (@def:hilb-complete-system). O zaman her vektör, aile boyunca parçalarının toplamıdır ve katsayılarının karelerinin toplamı normunun karesidir (@thm:hilb-parseval).

**Evrişim.** $\mathbb{R}^n$ üzerinde integrallenebilir fonksiyonlar için evrişim $(f * g)(x) = \int f(x - y)\, g(y)\, dy$'dir (@def:fub-convolution). Young eşitsizliği; $f \in L^1$, $g \in L^p$ ve $1 \le p \le \infty$ için $\|f * g\|_p \le \|f\|_1\, \|g\|_p$ olduğunu söyler (@prop:lsp-young-convolution). Bölüm 1 aynı eşitsizliği diziler için ispatlar.

**Banach limitleri.** Banach limiti, sınırlı $x_1, x_2, \dots$ dizileri üzerinde, birinci terim atıldığında değişmeyen bir doğrusal fonksiyoneldir. Negatif olmayan dizilerde negatif değildir ve $1$ sabitinde $1$ verir (@def:hahn-banach-limit). Banach limitleri vardır ve her biri yakınsak dizilerde limitle çakışır (@thm:hahn-banach-limit-exists). Bölüm 1 bunlardan birini, hiçbir evrişimin betimlemediği bir sistem kurmak için kullanır.

**Beklenen değer, varyans ve kovaryans.** P1 beklenen değeri ayrık değişkenler için (@def:expectation-discrete), yoğunluklar için (@def:expectation-density) ve genel olarak (@def:expectation-general) tanımladı. Ayrıca varyansı (@def:variance), bağımsızlığı (@def:independent-random-variables) ve korelasyonsuz sözcüğüyle birlikte kovaryansı (@def:covariance) tanımladı. Değişkenler ikişer ikişer korelasyonsuzsa toplamın varyansı varyansların toplamıdır (@thm:variance-of-sum). Varyansları sonlu ve pozitif olan iki rastgele değişkenin korelasyonu, kovaryanslarının standart sapmalarının çarpımına bölümüdür (@def:correlation). Bölüm 1'deki iki sinyalin korelasyonu başka bir kavramdır ve metin her seferinde hangisini kastettiğini söyler.

**Desibel.** Bir $P_1$ gücü, bir $P_2$ gücünün $10 \log_{10}(P_1/P_2)$ desibel üstündedir (@def:lsc-decibel). Bir tonun büyüklüğünü $g$ ile çarpan bir filtre, onun gücünü $g^2$ ile çarpar. Demek ki kazancı $20 \log_{10} g$ desibeldir.

## Bölüm 2'den başlayarak kullanılanlar

**Örnekleme teoremi.** $L^2(\mathbb{R})$'deki bir fonksiyonun dönüşümü, $[-\frac W2, \frac W2]$ aralığının dışındaki hemen her $\xi$ için $0$ ise fonksiyon bu aralığa bant sınırlıdır ve böyle en küçük $W$ onun Nyquist hızıdır (@def:psum-band-limited). $f$ ayrıca sürekliyse her $x$ için $f(x) = \sum_n f(\frac nW) \operatorname{sinc}(Wx - n)$ olur (@thm:psum-sampling). Bir program bu serinin sonlu sayıda terimini, bilinen bir hatayla toplar (@alg:psum-sampling).

**Poisson toplaması ve katlanma.** $f$ sürekli olsun ve bir $C, \delta > 0$ ve bütün gerçek $x$'ler için $|f(x)|$ ve $|\hat f(x)|$'in her ikisi de en çok $C(1 + |x|)^{-1-\delta}$ olsun. O zaman her $x$ için $\sum_n f(x + n) = \sum_k \hat f(k)\, e^{2\pi i kx}$ olur (@thm:psum-poisson). Aynı varsayımlar altında, $W$ hızındaki örnekleme serisi $f$'den en çok $2 \int_{|\xi| > W/2} |\hat f(\xi)|\, d\xi$ kadar farklıdır (@cor:psum-aliasing).

**Trigonometrik sistem.** $n \in \mathbb{Z}$ olmak üzere $e^{inx}$ fonksiyonları, iç çarpım $2\pi$'ye bölündüğünde, $L^2[-\pi, \pi]$'nin bir tam ortonormal sistemini oluşturur (@thm:hilb-trig-complete). Bölüm 2 bunu frekans bandına taşır ve bant sınırlı fonksiyonların bir tabanını elde eder.

**Wirtinger eşitsizliği.** $g$, uzunluğu $\ell$ olan bir aralıkta sürekli ve parçalı $C^1$ olsun ve iki uçta da $0$ değerini alsın. O zaman $\int |g|^2 \le (\ell/\pi)^2 \int |g'|^2$ olur (@prop:fwrk-wirtinger-interval). Çember için olan teorem, sıfırların yerine ortalamanın $0$ olmasını ister (@thm:fwrk-wirtinger). Bölüm 2 birinci biçimi, eşit aralıklı olmayan anlardaki örnekler arasında kullanır.

## Bölüm 3'ten başlayarak kullanılanlar

**Ayrık Fourier dönüşümü.** A2 onu $1/\sqrt N$ çarpanıyla tanımladı (@def:cip-dft). O biçimde üniter bir matristir (@prop:cip-dft-unitary), dolayısıyla büyüklüklerin karelerinin toplamını korur. N8, sonlu değişmeli bir $G$ grubu üzerindeki dönüşümüne $1/|G|$ çarpanını koyar ve orada $\frac{1}{|G|} \sum_x |f(x)|^2 = \sum_\chi |\hat f(\chi)|^2$ olur (@thm:fagr-plancherel). Bu kitap dönüşümü çarpansız yazar, dolayısıyla $\sum_k |X[k]|^2 = N \sum_n |x[n]|^2$'dir.

**Hızlı dönüşüm.** Çift sayı olan bir $N$ için $N$ uzunluğundaki bir dönüşüm, indisi çift sayı olan ve indisi tek sayı olan terimler için $N/2$ uzunluğundaki iki dönüşümden elde edilir (@thm:fagr-fft, @alg:fagr-fft). $N = 2^p$ için bu, her biri bir karmaşık çarpma ve iki karmaşık toplama içeren $\frac N2 \log_2 N$ kelebek gerektirir (@def:tgi-butterfly, @thm:tgi-fft-count).

**Dairesel evrişim.** $N$ uzunluğundaki iki listenin dairesel evrişiminin (@def:tgi-circular-convolution) dönüşümü, dönüşümlerinin eleman eleman çarpımıdır (@thm:tgi-convolution). Listelerin uzunlukları $L$ ve $M$ ise ve ikisi de sıfırlarla bir $N \ge L + M - 1$ uzunluğuna uzatılırsa, dairesel evrişim bilinen evrişimi içerir (@prop:tgi-zero-padding). Sonlu değişmeli bir grup üzerindeki fonksiyonların bir doğrusal dönüşümü, ancak ve ancak bir evrişimse bütün ötelemelerle değişmelidir; o zaman her karakter bir özvektördür (@prop:fagr-circulant).

**Katsayılarda örtüşme.** $|c_k|$'lerin toplamı sonlu olmak üzere $f(x) = \sum_k c_k e^{ikx}$ olsun. $f$'nin $2\pi j/N$ noktalarındaki $N$ örneğini alın ve $X[k]$ bunların ayrık dönüşümü olsun. O zaman $\frac1N X[k] = \sum_m c_{k + mN}$ olur (@thm:tgi-aliasing).

**Dirichlet çekirdeği.** Bu, $D_N(t) = \sum_{n=-N}^{N} e^{int}$'dir (@def:fejr-dirichlet-kernel). Bölüm 3, pencerelerin dönüşümlerinde böyle toplamların ötelenmiş kopyalarıyla karşılaşır.

**Eşlenik gradyanlar.** Tersinir bir matrisin koşul sayısı $\kappa = \|A\|_2\, \|A^{-1}\|_2$'dir (@def:condition-number). $\kappa > 1$ olan simetrik pozitif tanımlı bir matris için $k$ adım sonra enerji normundaki hata, $\sigma = (\sqrt\kappa - 1)/(\sqrt\kappa + 1)$ olmak üzere, ilk hatanın en çok $2\sigma^k$ katıdır (@alg:cgm-cg, @cor:cgm-kappa-bound). Kümelenmeler yardımcı olur. $0 < \delta < 1$ olmak üzere, her $\lambda$ özdeğerinin $m$ tane $c_i > 0$ merkezinden biri için $|\lambda - c_i| \le \delta c_i$ koşulunu sağladığını varsayalım. O zaman $m$ adım sonra hata, ilk hatanın en çok $C\delta$ katıdır ve $C$ özdeğerlere ve merkezlere bağlıdır (@prop:cgm-cluster). Bir $M$ ön koşullandırıcısı, $A$'nın özdeğerlerinin yerine $M^{-1}A$'nınkileri koyar (@def:itm-preconditioner, @alg:pcd-pcg). $0 < c_1 \le c_2$ ve $A$, $M$ simetrik pozitif tanımlı olmak üzere bütün $x$'ler için $c_1\, x^{\mathsf T}Mx \le x^{\mathsf T}Ax \le c_2\, x^{\mathsf T}Mx$ ise bu özdeğerler $[c_1, c_2]$ içindedir (@thm:pcd-equivalence).

**Yuvarlama hataları.** $u$ birim yuvarlaması bir işlemin bağıl hatasını sınırlar (@def:flp-unit-roundoff). $|\delta_i| \le u$ ve $nu < 1$ olmak üzere $n$ tane $(1 + \delta_i)^{\pm 1}$ çarpanının çarpımı, $|\theta| \le nu/(1 - nu)$ olan bir $1 + \theta$'dır (@lem:bks-gamma-rules). Bir algoritmanın çıktısı, küçük bir bağıl değişiklik yapılmış veri için kesin cevapsa algoritma geriye doğru kararlıdır (@def:nla-backward-stable).

**Normal ve üstel dağılımlar.** $X$, beklenen değeri $\mu$ ve varyansı $\sigma^2$ olan normal dağılıma sahipse ve $a \ne 0$ ise $aX + b$, beklenen değeri $a\mu + b$ ve varyansı $a^2\sigma^2$ olan normal dağılıma sahiptir (@def:normal-law, @thm:normal-affine). Hızı $\lambda$ olan üstel dağılımın $x \ge 0$ için yoğunluğu $\lambda e^{-\lambda x}$'tir (@def:exponential-law). Bölüm 3 onu, normal değerli beyaz gürültünün spektrumunda bulur.

**Wiener cebiri.** Bu, $\sum_n |c_n| < \infty$ olan $\sum_n c_n e^{int}$ fonksiyonlarının kümesidir (N7, Kısım 11.1). Böyle bir fonksiyonun hiç sıfırı yoksa $1/f$ de bu kümededir (@thm:gelf-wiener). Bölüm 3 bu kümeyi Toeplitz sistemleri için kullanır.

## Bölüm 4'ten başlayarak kullanılanlar

**Gibbs olayı.** Kare dalga $-1$'den $1$'e sıçrar. Kısmi Fourier toplamlarının en büyük değeri, terim sayısı büyürken $1$'e değil, $1.17898$'e yakınsar (@thm:fejr-gibbs). Demek ki aşma, sıçramanın yaklaşık $\%9$'unda kalır. Bölüm 4 onu, keskin biçimde kesilen her filtrede bulur.

**Çember üzerinde evrişim.** Çember üzerinde integrallenebilir $f$ ve $g$ için $(f * g)(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(x - y)\, g(y)\, dy$ olsun. O zaman $f * g$'nin Fourier katsayıları, $f$'ninkilerle $g$'ninkilerin çarpımlarıdır (@def:fser-convolution, @thm:fser-convolution).

**Özdeşlik teoremi.** Bir bölgedeki iki holomorf fonksiyon, bölgede yığılma noktası olan bir küme üzerinde çakışıyorsa eşittir (@thm:cif-identity). Bölüm 4 bunu, bütün bir bandı gideren nedensel ve kararlı bir filtrenin sıfır filtresi olduğunu göstermek için kullanır.

**En iyi polinom.** $f$, $[a, b]$ üzerinde sürekli olsun ve $p$, derecesi en çok $n$ olan bir polinom olsun. En büyük $|f - p|$ hatası, ancak ve ancak $f - p$ en büyük büyüklüğünü aralığın $n + 2$ noktasında dönüşümlü işaretlerle alıyorsa olabildiğince küçüktür ve bu $p$ biriciktir (@thm:bap-equioscillation). $n + 2$ noktada dönüşümlü işaretleri olan bir hata, o dereceden her polinom için bir alt sınır verir (@prop:bap-de-la-vallee-poussin). Remez algoritması bu noktaları adım adım bulur (C1, Kısım 4.4). Bölüm 4 üçünü de aralıkların birleşimlerine ve ağırlıklara genişletir.

**En küçük kareler.** Bir $x$ vektörü, ancak ve ancak $A^{\mathsf T}Ax = A^{\mathsf T}b$ normal denklemlerini çözüyorsa $\|Ax - b\|_2$'yi minimum yapar (@def:normal-equations, @thm:normal-equations). $A$'nın sütunları bağımsızsa yalnız bir minimum noktası vardır. C3 onu, $A^{\mathsf T}A$'yı oluşturmadan, bir QR ayrışımıyla hesaplar (@alg:qrl-lsq).

**Gürültülü bir gradyan boyunca adımlar.** Stokastik gradyan inişi her adımı, bir toplamın rastgele çekilen bir teriminin gradyanı boyunca atar (@def:sgd-method). Bölüm 4'ün öğrenen filtresi aynı şeyi her seferinde bir örnekle yapar.

## Bölüm 5'ten başlayarak kullanılanlar

**Laurent serileri.** Bir dairesel halkada holomorf olan bir fonksiyon orada bir Laurent serisinin toplamıdır (@def:laur-laurent-series, @thm:laur-laurent) ve katsayılar biriciktir (@prop:laur-uniqueness). Ortak sıfırı olmayan iki polinomun oranı, bir polinom ile sonlu sayıda $A/(z - a)^n$ teriminin toplamıdır; burada $a$ paydanın bir sıfırıdır (@cor:laur-partial-fractions). Kutup, Laurent serisinde sonlu sayıda, ama en az bir tane, negatif kuvvet bulunan bir yalıtılmış tekilliktir (@def:laur-pole). Açık bir küme üzerindeki meromorf bir fonksiyonun orada kutuplardan başka tekilliği yoktur (@def:laur-meromorphic).

**Rezidüler ve sıfırlar.** $f$, kapalı bir diski içeren açık bir küme üzerinde, diskin içindeki sonlu sayıda nokta dışında, holomorf olsun. Saat yönünün tersine bir kez dolaşılan sınır çemberi boyunca integrali, bu noktalardaki rezidülerin toplamının $2\pi i$ katıdır (@thm:res-residue-theorem). $f$ ve $g$, kapalı diski içeren açık bir küme üzerinde holomorf olsun ve çember üzerinde $|f - g| < |f|$ olsun. O zaman $f$ ile $g$'nin içerideki sıfırlarının sayısı, mertebeleriyle sayıldığında, aynıdır (@thm:argp-rouche). Bölüm 5 birinci sonuçla z dönüşümünün tersini alır, ikincisiyle bir kararlılık testini ispatlar.

**Fark denklemleri.** C1, Kısım 11.4 sabit katsayılı doğrusal fark denklemlerini çözdü. Çözümler bir polinomun köklerinin kuvvetlerini birleştirir; çok katlı kökler için $n$'nin polinomları olan çarpanlar da vardır. Bölüm 5 denkleme bir girdi ekler ve kökleri kutuplar olarak okur.

## Bölüm 6'dan başlayarak kullanılanlar

**İntegrallerin sırasını değiştirmek.** $f$, σ-sonlu iki ölçünün çarpımı için integrallenebilirse integrali iki sıradan herhangi biriyle hesaplanabilir (@thm:fub-fubini). Bölüm 6 bunu, kısa zamanlı Fourier dönüşümünün tersini almak için kullanır.

**Hilbert dönüşümü.** $L^2(\mathbb{R})$ üzerinde Fourier dönüşümünü $-i \operatorname{sgn}(\xi)$ ile çarpar (@def:plch-hilbert). Üniterdir ve gerçek fonksiyonları gerçek fonksiyonlara gönderir (@thm:plch-hilbert-unitary). Bölüm 6, gerçek bir sinyale Hilbert dönüşümünün $i$ katını ekler ve toplamdan her andaki frekansı okur.

**Belirsizlik.** $L^2(\mathbb{R})$'deki bir $f \ne 0$ fonksiyonunun $\Delta(f)$ yayılımı, $|f|^2/\|f\|^2$ yoğunluğunun standart sapmasıdır (@def:uncp-spread). Heisenberg eşitsizliği $\Delta(f)\, \Delta(\hat f) \ge \frac{1}{4\pi}$ olduğunu söyler (@thm:uncp-heisenberg). Eşitlik ancak ve ancak ötelenmiş ve modüle edilmiş Gauss fonksiyonları için sağlanır (@prop:uncp-equality).

**Zaman ve frekans aynı anda.** $f$'nin $g$ penceresiyle kısa zamanlı Fourier dönüşümü $V_g f(x, \xi) = \int f(t)\, \overline{g(t - x)}\, e^{-2\pi i t\xi}\, dt$'dir (@def:uncp-stft). $f, g \in L^2(\mathbb{R})$ için $|V_g f|^2$'nin düzlem üzerindeki integrali $\|f\|^2 \|g\|^2$'dir (@prop:uncp-stft-inversion). N8 çoğunlukla bir Gauss penceresiyle çalışır, Bölüm 6 ise genel bir pencere alır.

## Bölüm 7'den başlayarak kullanılanlar

**İntegral işareti altında limitler.** Fatou lemması, ölçülebilir $f_n \ge 0$ fonksiyonları için $\liminf f_n$'nin integralinin, integrallerin liminf'inden büyük olmadığını söyler (@thm:mct-fatou). Hemen her yerde $f_n \to f$ ise ve integrallenebilir ortak bir fonksiyon bütün $|f_n|$'leri sınırlıyorsa $\int f_n \to \int f$ olur (@thm:mct-dominated). Bölüm 7, bir çarpımın limiti olarak bir filtreden bir fonksiyon kurarken ikisini de kullanır.

**Türevler ve momentler.** $f$ ve $x f$ doğru üzerinde integrallenebilirse $\hat f$'nin, $g(x) = -2\pi i x f(x)$ olmak üzere sürekli $\widehat{g}$ türevi vardır (@prop:ftr-derivative). Çember üzerinde integrallenebilir bir fonksiyon, Fourier katsayılarıyla hemen her yerde belirlenir (@thm:fser-uniqueness).

**Haar sistemi.** Haar fonksiyonları $L^2[0, 1]$'in bir tam ortonormal sistemini oluşturur ve ince bir ölçeğe kadar alınan bir kısmi toplam, kısa aralıklar üzerindeki ortalamaları verir (@prop:hilb-haar-complete). Bölüm 7 onları bütün doğruya taşır.

**Hölder sürekliliği.** Bir $C$ sabiti ve bütün $x, y$ için $|f(x) - f(y)| \le C|x - y|^\alpha$ ise fonksiyon $\alpha \in (0, 1]$ üssüyle Hölder süreklidir (@def:mcont-holder). Bölüm 7, böyle bir fonksiyonun dalgacık katsayılarının $\alpha$'ya bağlı bir hızla azaldığını ispatlar ve kısmi bir karşıt ifade eder.

## Bölüm 8'den başlayarak kullanılanlar

**Laplasyen ve ısı.** $C^2$ sınıfından bir fonksiyonun Laplasyeni, eksenlerin yönlerindeki ikinci türevlerinin toplamıdır (@def:laplacian). Isı denkleminde zamandaki değişim hızı, uzaydaki Laplasyenin bir sabit katıdır (N2, Kısım 15.6). Bölüm 8 bununla bir resmi yumuşatır.

**Histogram ve ortanca.** Bir histogram her sınıfın sıklığını bir sütun olarak çizer (@def:dph-histogram). Bir rastgele değişkenin bir ortancasının iki yanından her birinin olasılığı, ortancanın kendisi iki yanda da sayıldığında, en az $\frac12$'dir (@def:quantile-function). Bölüm 8 ikisini de bir resmin gri değerlerinden hesaplar.

**Kosinüsler.** C1'in ayrık kosinüs dönüşümü $jk\pi/n$ noktalarını kullanır ve iki uç terimi yarıya indirir (@def:tgi-dct). Bölüm 8, noktaları yarım adım kaydırılmış başka bir tip kullanır.

**Tikhonov düzenlileştirmesi.** $\lambda > 0$ ile $\|Ax - b\|_2^2 + \lambda^2 \|x\|_2^2$ ifadesini minimize eder (@def:svdc-tikhonov). Tekil değer ayrışımında çözümün $i$-inci parçasını $\sigma_i^2/(\sigma_i^2 + \lambda^2)$ ile çarpar, dolayısıyla bir filtre gibi davranır (@thm:svdc-filter). Veri ayrık Picard koşulunu sağladığında yardımcı olur (@def:svdc-picard).

**Dualite.** $\mathbb{R}^n$ üzerindeki $f$ ile $\mathbb{R}^m$ üzerindeki $g$ gerçek değerli ve dışbükey olsun ve $A$, $m \times n$ bir matris olsun. $f$'nin eşleniği $f^*(y) = \sup_x (\langle y, x\rangle - f(x))$'tir (@def:cvxf-conjugate). $f(x) + g(Ax)$'in infimumu sonluysa bu, $-f^*(A^{\mathsf T}y) - g^*(-y)$'nin maksimumuna eşittir (@thm:ldual-fenchel). C4, Slater koşulu altında da güçlü dualiteyi ispatlar (@thm:ldual-strong-duality).

**Proksimal yöntemler.** $\lambda f$'nin proksimal operatörü $v$'yi, $f(x) + \frac{1}{2\lambda}\|x - v\|^2$'nin minimum noktasına gönderir (@def:prox-operator). Has, dışbükey ve kapalı bir $f$ için $v$ vektörü, $f$'nin ve $f^*$'ın proksimal operatörlerinin $v$'deki değerlerinin toplamıdır (@prop:prox-moreau-decomposition). Proksimal gradyan yöntemi, pürüzsüz parça için bir gradyan adımı, öteki parça için bir proksimal adım atar (@def:prox-gradient-method, @alg:prox-ista). FISTA momentum ekler (@def:prox-fista) ve C4'ün programı ayrıca değer yükseldiğinde momentumu yeniden başlatır (@alg:prox-fista). $f$ dışbükey ve $L$-pürüzsüz, $g$ has, dışbükey ve kapalı olsun ve $f + g$'nin bir $x^*$ minimum noktası olsun. O zaman bu yeniden başlatmalar olmadan FISTA'nın değerindeki hata, $k \ge 1$ adımdan sonra, en çok $2L\|x_0 - x^*\|^2/(k + 1)^2$'dir (@thm:prox-fista-rate). Çarpanların alternatif yön yöntemi bir problemi daha kolay iki probleme ayırır (@def:prox-admm, @thm:prox-admm-convergence).

**Toplam değişim.** Bir aralık üzerindeki bir fonksiyonun toplam değişimi, $|f(x_{i+1}) - f(x_i)|$ değişimlerinin toplamlarının bütün bölüntüler üzerinden supremumudur (@def:bv-variation). Bölüm 8 resimler için ayrık bir biçim tanımlar.

## Bölüm 9'dan başlayarak kullanılanlar

**Alt gradyanlar.** Bütün $y$'ler için $f(y) \ge f(x) + \langle g, y - x\rangle$ ise $g$ vektörü $f$'nin $x$'teki bir alt gradyanıdır (@def:cvxf-subgradient). Bir nokta, ancak ve ancak $0$ orada bir alt gradyansa $f$'nin bir minimum noktasıdır (@prop:cvxf-optimality-subgradient).

**Optimizasyonda 1-normu.** $\lambda$ eşiğindeki yumuşak eşikleme bir sayıyı $0$'a doğru $\lambda$ kadar kaydırır ve büyüklüğü en çok $\lambda$ olduğunda $0$ verir (@def:prox-soft-thresholding). Bu, eleman eleman, $\lambda\|x\|_1$'in proksimal operatörüdür (@prop:prox-soft-thresholding). Lasso, $\frac12\|Ax - b\|^2 + \lambda\|x\|_1$ ifadesini minimize eder (@def:prox-lasso).

**Doğrusal programlar.** Bir doğrusal program, doğrusal bir fonksiyonu sonlu sayıda doğrusal denklem ve eşitsizlik altında minimize eder (@def:lpsx-linear-program). $Ax = b$, $x \ge 0$ kısıtları için olurlu kümenin bir noktası, ancak ve ancak $A$'nın, noktanın pozitif elemanlarına karşılık gelen sütunları doğrusal bağımsızsa bir uç noktadır (@prop:lpsx-bfs-extreme). Bölüm 9, en küçük 1-normu arayışını bir doğrusal program olarak yazar.

**Rastgele değişkenler için sınırlar.** Bir birleşimin olasılığı, olasılıkların toplamından büyük değildir (@thm:union-bound). Negatif olmayan bir değişken, en çok $\mathbb{E}[X]/a$ olasılıkla en az $a > 0$'dır (@thm:markov-inequality). Varyansı sonlu olan bir değişken, beklenen değerinden en çok $\operatorname{Var}(X)/t^2$ olasılıkla $t > 0$ ya da daha fazla farklıdır (@thm:chebyshev-inequality).

**Sıfır uzayları.** Bir matrisin sıfır uzayı, $Ax = 0$ olan $x$'leri içerir (@def:null-space). Bölüm 9 onun hangi seyrek vektörleri içerdiğini sorar.

## Bölüm 10'da kullanılanlar

**Üstel sınırlar.** $X$'in moment üreten fonksiyonu, bunun sonlu olduğu her $t$ için $M(t) = \mathbb{E}[e^{tX}]$'tir (@def:mgf). Bağımsız değişkenler için toplamın fonksiyonu, fonksiyonların çarpımıdır (@thm:mgf-sum-independent), çünkü bağımsız integrallenebilir değişkenlerin çarpımının beklenen değeri, beklenen değerlerin çarpımıdır (@thm:expectation-product-independent). Normal dağılım için bu fonksiyon $e^{\mu t + \sigma^2t^2/2}$'dir (@prop:mgf-normal). Chernoff sınırı, $M(t) < \infty$ olan her $t \ge 0$ için $\mathbb{P}(X \ge a) \le e^{-ta}M(t)$'dir (@thm:chernoff-bound). Beklenen değeri $0$ olan $a \le X \le b$ için $M(t) \le e^{t^2(b - a)^2/8}$ olur (@lem:lln-hoeffding-lemma). Hoeffding eşitsizliği bağımsız sınırlı değişkenlerin toplamlarını sınırlar (@thm:hoeffding).

**Ki-kare dağılımı.** Bu, parametreleri $\frac k2$ ve $\frac12$ olan gama dağılımıdır (@def:cl-chi-squared) ve bağımsız $k$ standart normal değişkenin karelerinin toplamı bu dağılıma sahiptir. Bölüm 10 onun kuyrukları için bir sınıra ihtiyaç duyar.

**Ağlar.** Bir kümenin ε-ağı, ilk kümenin her noktasının içlerinden birine $\varepsilon$'dan daha yakın olduğu bir noktalar kümesidir (@def:cpt-epsilon-net). Bölüm 10 rastgele bir matrisi bir ağ üzerinde kontrol eder ve sınırı bütün küreye taşır.

**Vandermonde matrisleri.** Elemanları $x_i^j$ olan matris, ancak ve ancak düğümleri birbirinden farklıysa tersinirdir (@def:itp-vandermonde, @prop:itp-vandermonde-det). Kısım 10.7'deki Prony yöntemi buna dayanır.

## Kitap boyunca geri gelen sinyaller

Dört küçük sinyal ve bir filtre bütün kitap boyunca geri gelir.

- Saniyede 8000 kez örneklenen, 440 Hz'lik **ton**. Örnekleri 200 sayıdan sonra yinelenir; bu, 11 periyottur. 1024 örneklik bir kayıtta ayrık dönüşümün $440 \cdot 1024/8000 = 56.32$ adımında, dönüşümün iki frekansının arasında durur. Bölüm 3 onu dönüşümden okur.
- $y[n] = 0.9\, y[n-1] + 0.1\, x[n]$ **özyinelemeli filtresi**. Bir sabiti olduğu gibi bırakır, yavaş sinyalleri 9 örnek geciktirir ve $\omega = \pi$'deki kazancı $1/19$, yani $-25.575$ desibeldir. Bölüm 1 onunla gürültülü bir kaydı yumuşatır.
- $(3, 5, 4, 8, 13, 11, 7, 5)$ **blok sinyali**. Ortalaması 7, enerjisi, yani karelerinin toplamı 478'dir. Komşuların ortalamaları $(4, 6, 12, 6)$, yarı farkları $(-1, -2, 1, 1)$'dir. Bölüm 7 onu dalgacıklarla betimler.
- **Gürültülü kayıt**. Sinyalin, aralarında $k$ adım olan örnekler arasındaki kovaryansı $0.9^{|k|}$'dır ve ona varyansı 1 olan beyaz gürültü eklenir. Bölüm 4 onun için en iyi filtreyi bulur.
- Uzunluğu 256 olan ve sıfırdan farklı 8 elemanı bulunan **seyrek vektör**. Bu elemanların yerleri için $\binom{256}{8} = 409\,663\,695\,276\,000$ seçim vardır. Bölüm 10 onu 64 rastgele ölçümden geri kazanır.
