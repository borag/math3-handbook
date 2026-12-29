---
title: Wiener-Hopf denklemleri
source: content/N24-integral-equations/09-wiener-hopf/index.md
source_hash: "b53775eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir parçacık bir doğrunun $x > 0$ olan bir noktasından yola çıkıyor. Ziyaret ettiği her noktada $\frac14$ olasılıkla duruyor, aksi hâlde $\frac12 e^{-|t|}$ yoğunluklu rastgele bir uzaklık kadar sola ya da sağa sıçrıyor. 0'ın altındaki bir noktaya düşerse kayboluyor. Ziyaret ettiği $\ge 0$ noktalarının, başlangıçla birlikte, ortalama sayısı şunu sağlar:
$$ u(x) = 1 + \frac38 \int_0^\infty e^{-|x - y|} \, u(y) \, dy , \qquad x > 0 . $$
0'daki kenar olmasaydı cevap 4 sabiti olurdu. Kenarla cevap $u(x) = 4 - 2e^{-x/2}$'dir. Bu fonksiyonu nasıl buluruz? Kenardaki değer neden uzaktaki değerin tam olarak kareköküdür?

::: figure fig:whop-edge {fig=n24-whop-edge width=0.8}
$\lambda = \frac38$ olan denklemin $u(x) = 4 - 2e^{-x/2}$ çözümü ve 4 limiti (kesikli). Kenarda değer 2'dir. Fark, 2 uzunluğu boyunca $e$'de birine iner.
:::

Bütün doğru üzerinde, çekirdeği $k(x - y)$ olan bir denklem kolaydır: Fourier dönüşümü onu tek bir fonksiyona, yani sembole bölmeye dönüştürür. Bir yarı doğru üzerinde bu işe yaramaz, çünkü denklem $x < 0$ için hiçbir şey söylemez. Norbert Wiener ve Eberhard Hopf 1931'de bunun çevresinden dolaşan bir yol buldu. Sembolü iki fonksiyonun çarpımı olarak yazdılar; biri gerçek doğrunun üstünde, öteki altında holomorftur. Bu, bir çember yerine bir doğru için, Bölüm 8'in Riemann-Hilbert problemidir.

Bölüm 8'deki gibi, bir dolanım sayısı belirleyicidir. Sembolün eğrisi 0'ın çevresini dolanmıyorsa denklemin, her $L^p$ uzayında, her sağ taraf için tam olarak bir çözümü vardır. 0'ın çevresini dolanıyorsa ya sıfır uzayında 0'dan farklı fonksiyonlar vardır ya da koşullar vardır ve bunların sayısı tur sayısıdır.

Aynı fikir, ilk bakışta integral denklemi gibi görünmeyen problemleri de çözer. İki sınır koşulunun buluştuğu bir noktadaki ısı akısını ve bir yıldızın kenarındaki ışığı hesaplıyoruz. @sec:whop-finite-section kısmında yarı doğruyu, bir bilgisayarın yapmak zorunda olduğu gibi, bir $T$ noktasında kesiyor ve bunun ne zaman güvenli olduğunu soruyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çekirdeğin sembolünü bulmak ve bütün doğru üzerindeki denklemin her sağ taraf için bir çözümü olup olmadığını söylemek;
- bir sembolü sıfırları ve kutuplarıyla, bir logaritmayla ya da hızlı Fourier dönüşümüyle çarpanlara ayırmak;
- bir Wiener-Hopf denkleminin kaç çözümü olduğunu ve sağ tarafın hangi koşulları sağlaması gerektiğini söylemek;
- rezolvent çekirdeğini ve çözümün kenardaki ve kenardan uzaktaki değerlerini yazmak;
- sembolü rasyonel olan bir denklemi, bir diferansiyel denklem için bir sınır değer problemine dönüştürmek;
- iki tür sınır koşulu olan bir sınır değer problemini Wiener ve Hopf'un tekniğiyle çözmek;
- Milne denklemini çözmek ve Hopf sabitini iki yolla hesaplamak;
- $(0, T)$ üzerindeki denklemlerin limitte yarı doğru üzerindeki çözümü ne zaman verdiğini söylemek.

## Ön koşullar

Bu ciltten, bir nokta kütlesi ile $L^1(0, \infty)$'un cebirini içeren @sec:volt-paley-wiener (@lem:volt-half-plane, @lem:volt-characters) ve bir fonksiyonun bir kapalı eğri üzerindeki dolanım sayısı (@def:rhpr-index, @prop:rhpr-index) gerekir.

N7'den değişmeli Banach cebirleri teorisi (@thm:gelf-transform, @prop:gelf-maximal, @thm:gelf-wiener) ve açık dönüşüm teoremi (@thm:omap-open-mapping) gerekir. Ayrıca kompakt operatörler ve Fredholm operatörleri (@prop:fred-ideal, @def:fred-operator, @def:fred-index, @prop:fred-open) ve $L^p$ normu üzerine bir olgu (@prop:refl-holder-norm) gerekir. N8'den $L^1$ ve $L^2$ üzerinde Fourier dönüşümü (@thm:ftr-riemann-lebesgue, @thm:ftr-convolution, @prop:ftr-derivative, @thm:ftr-inversion, @cor:ftr-injective, @thm:plch-plancherel) ve Sobolev uzayları üzerine bir sonuç (@prop:tdis-sobolev-integer) gerekir. Orada dönüşümün normlaması başkadır ve değişken değiştirmesini @rem:whop-transform verir.

N6'dan Young eşitsizliği (@prop:lsp-young-convolution), $L^p$'de yoğun kümeler ve ötelemeler (@thm:lsp-dense, @prop:lsp-translation) gerekir. N5'ten Morera ve Liouville teoremleri (@thm:cif-morera, @thm:cif-liouville, @prop:cif-polynomial-growth) gerekir. Daha küçük araçlar N3'teki Weierstrass teoremi (@thm:sw-weierstrass) ve N2'deki diverjans teoremidir (@prop:green-flux-form). Bazı alıştırmalar N5'in yansıma ilkesini ve özdeşlik teoremini, ayrıca Bölüm 1'in Volterra denklemleri üzerine sonuçlarını da kullanır.
