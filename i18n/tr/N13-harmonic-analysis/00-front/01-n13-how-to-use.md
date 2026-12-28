---
title: "Bu kitap nasıl kullanılır"
source: content/N13-harmonic-analysis/00-front/01-n13-how-to-use.md
source_hash: "9d5b1273"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sinyal, dalgaların bir toplamıdır. Dalgalarının her birini kendi periyodunun dörtte biri kadar kaydırın ve onları yeniden toplayın. Sonuç ne kadar büyük olabilir?

$[0, 1]$ aralığında 1, başka yerlerde 0 olan bloğu alın. Kaydırılmış dalgaların toplamı $\frac{1}{\pi}\log\left|\frac{x}{x - 1}\right|$ fonksiyonudur. Karenin integrali olan enerji hâlâ 1'dir, çünkü hiçbir dalganın büyüklüğü değişmemiştir. Ama bloğun sınırı 1'di, yeni fonksiyonun ise hiçbir sınırı yoktur. $x = 1$ kenarından $1/1000$ uzaklıkta değeri yaklaşık 2.2, $10^{-6}$ uzaklıkta ise yaklaşık 4.4'tür. Uzakta yalnızca $1/(\pi x)$ gibi düşer, dolayısıyla doğru üzerindeki integrali sonsuzdur.

Demek ki iki sınır kaybolmuştur: en büyük değer için olan ve integral için olan. İkisinin arasında ne kadarı kalmıştır? Her $\alpha > 0$ yüksekliği için, yeni fonksiyonun mutlak değerinin $\alpha$'nın üstünde olduğu kümenin uzunluğu $2/\sinh(\pi\alpha)$'dır. Bu, $\alpha = 1$ için 0.17'dir ve $\alpha = 2$ için 0.008'den küçüktür. Demek ki büyük değerler seyrektir ve $1 < p < \infty$ olan her $p$ için $|\,\cdot\,|^p$'nin integrali sonludur.

Bu kitabın dönüm noktası Calderón ve Zygmund teoremidir. Bunun her sinyal için, her $p$ için tek bir sabitle ve her boyutta geçerli olduğunu söyler. Bu, operatörlerin büyük bir sınıfı, tekil integraller için geçerlidir. Bunların çekirdekleri bir noktada öyle büyüktür ki integralleri yalnızca birbirini götürme sayesinde yakınsar.

Şimdi düzlemde bir resim alın. Frekansı 0'ın çevresindeki bir karede olan dalgaları tutun, ötekileri silin. 1 ile $\infty$ arasındaki her $p$ için $L^p$ normu en çok sabit bir çarpanla büyür. Sonra karenin yerine bir disk koyun. O zaman böyle bir sabit yalnızca $p = 2$ için vardır. İspat, her yönde uzunluğu 1 olan bir doğru parçası içeren, alanı 0 olan bir küme kullanır. Bu olguların birincisinden ikincisine giden yol, bu kitabın içinden geçen yoldur ve @fig:n13-chapter-graph onu gösterir.

::: figure fig:n13-chapter-graph {fig=n13-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla ve beş kesim için çizilmiş çerçeveler içinde. Boyalı Bölüm 1-4 dönüm noktasına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine bir ok yoluyla ulaşan bölümleri de kullanır ve Bölüm 12, kendisinden önceki bölümlerin altısını kullanır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okunmalı

Analizdeki birçok soru bir operatörün büyüklüğünü sorar. Veriler küçükse bir denklemin çözümü küçük kalır mı? Bir Fourier serisinin kısmi toplamları fonksiyona yakın kalır mı? Bir dalga ne kadar hızlı yayılır? Cevap, iki norm arasında bir eşitsizliktir.

$L^2$'de Plancherel teoremi bu eşitsizliği çoğu zaman tek satırda verir. Başka normlar için Fourier dönüşümü bir fonksiyonun büyüklüğünü göstermez ve ispatlar başka araçlar gerektirir. Bu kitap onları kurar. Bir fonksiyonu bir yükseklikte, küplere ya da frekans bantlarına keser. Her parçayı ona uyan normda kestirir, sonra parçaları yeniden toplar. Aynı birkaç kesim, kitabın teoremlerinin çoğunu ispatlar.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir fonksiyonu, yuvarlar üzerinde, küpler üzerinde ve genel bir ölçü için, maksimal fonksiyonuyla denetlemek;
- iki uç noktada bir sınır ispatlamak ve Riesz ve Thorin, Marcinkiewicz ve Stein teoremleriyle bunların arasındaki sınırları elde etmek;
- bir fonksiyonu iyi bir parçaya ve kötü bir parçaya kesmek ve Calderón ve Zygmund teoremini ispatlamak;
- bir fonksiyonu frekansa göre parçalara kesmek ve büyüklüğünü ve pürüzsüzlüğünü parçalardan okumak;
- birçok sembol için, $L^p$ üzerinde sınırlı bir operatör verip vermediklerini belirlemek;
- $L^\infty$'un yerine BMO uzayını, $L^1$'in yerine $H^1$ Hardy uzayını kullanmak;
- bir ağırlığı test etmek ve bir kestirimi ağırlıklı bir uzaya taşımak;
- salınımlı bir integralin ana terimini bulmak ve hatayı sınırlamak;
- Stein ve Tomas teoremini ispatlamak ve onu Schrödinger denklemi için kullanmak;
- her yönde bir birim doğru parçası içeren, alanı 0 olan bir küme kurmak ve onun neyi yasakladığını söylemek.

## Bu kitap kimler için

Kitap, N8 Fourier Analizi'ni bitirmiş, lisansüstü programın birinci yılındaki öğrenciler içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. N19 Mikrolokal Analiz, N22 Evrim Denklemleri ve T19 Çember Yöntemi ondan başlar. Dört araştırma cildi de ondan başlar: geometrik fonksiyon teorisi üzerine N29, doğrusal olmayan denklemler üzerine N32, Kakeya kümeleri üzerine N36 ve noktasal yakınsaklık üzerine N37.

Kısmi diferansiyel denklemlere, olasılık teorisine ya da manifoldlara ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- N8'den: onun bu kitaba giden yolu. Bu, çekirdek, Kısım 4.1, 4.5, 4.6, 7.1-7.3 ve 7.6, Bölüm 8, Kısım 9.1-9.3 ile Bölüm 10 ve 11'dir. Yarı düzlem, çarpanlar ve serbest Schrödinger denklemi üzerine olan Kısım 12.4-12.6 da gerekir. O yol bunları belirtmez. En çok Plancherel teoremi, ılımlı distribüsyonlar ve $L^2$ üzerinde Hilbert dönüşümü kullanılır.
- N7'den: onun N8'e giden yolu. En çok $L^p$ uzaylarının dualleri, Banach-Steinhaus teoremi ve zayıf kompaktlık kullanılır.
- N6'dan: çekirdek (Bölüm 1-6) ve Bölüm 7, 8, 10, 11 ve 12. Bunlar $L^p$ uzaylarını, evrişimi, maksimal fonksiyonu, Vitali örtme lemmasını, kutupsal koordinatları ve Radon ölçülerini verir. Bu kitapta Bölüm 12 ayrıca N6, Kısım 13.3-13.6'daki Hausdorff ölçüsünü ve boyutunu gerektirir.
- N5'ten: maksimum modül ilkesi, Poisson formülü ve Dirichlet ile Fresnel integralleri.
- N3'ten: Arzelà ve Ascoli teoremi ve sınırlı değişimli fonksiyonlar.
- N2'den: ters fonksiyon teoremi ve diverjans teoremi.

Bu kitabın kapanışında A1, A2, F1, F3, G1 ve N1 ile okul ciltleri de vardır. Önce @sec:n13-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem. Kural olarak problem, bir aralığın gösterge fonksiyonu gibi tek bir fonksiyon üzerinde hesaplanan bir operatördür.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Bunlarda tanımlar, tam ispatlı teoremler ve çözülmüş örnekler vardır. Bir teorem bir uç noktada yanlışsa aynı kısımdaki bir örnek bunu gösterir. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılabilecek bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler, bir tablonun maksimal fonksiyonunun doğrusal zamanda hesaplanması, bir matrisin $\ell^p$'den $\ell^q$'ya normu ve ince üçgenlerin bir birleşiminin kesin alanıdır. Programlar, kitabın kaynağındaki `examples/N13` klasöründedir ve sayılarını kesin değerlerle karşılaştıran testler içerir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de Plancherel teoremi, Bölüm 2'nin üç doğru teoremi ve Bölüm 1'in Besicovitch örtü teoremi vardır. İnterpolasyon teoremi ve $L^p$ üzerinde tekil integral yoktur, dolayısıyla bu kitabın teoremlerinin çoğu hâlâ formal bir ispat beklemektedir. Her bölümde Lean ile tek bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Fourier serileri üzerine Carleson teoremi ve bir $A_2$ ağırlığının karakteristiğinin birinci kuvvetiyle olan sınır bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Dört bölüm, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün kapanışın dışındaki bir kitapla nerede buluştuğunu gösterir. Bu kitaplar N11 Eliptik Denklemler, N36 ve N37'dir. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okunmalı

İspatlar bu kitabın ana içeriğidir ve çoğu bir eşitsizliği ispatlar. Her ispatı elinizde bir kalemle okuyun ve her eşitsizliğe üç soru sorun.

Birincisi, ölçeklemeye uyuyor mu? $f(x)$ yerine $f(rx)$ koyun ve iki tarafın nasıl değiştiğine bakın. Bütün uzay üzerindeki bir eşitsizlik, ancak iki taraf da aynı çarpanla değişiyorsa bütün $f$'ler için geçerli olabilir. Bu test bir dakika sürer ve olanaklı olan biricik üsleri bulur.

İkincisi, uç noktalarda ne olur? $1 < p < \infty$ için bir teoremin $p$'ye bağlı bir sabiti vardır. $p$, 1'e ve $\infty$'a giderken bu sabitin nasıl büyüdüğünü ve $p = 1$'de neyin doğru olduğunu sorun. Zayıf sınır, BMO uzayı ve Hardy uzayı bu soruya üç cevaptır.

Üçüncüsü, operatör hangi fonksiyonlar için tanımlandı? Çoğu zaman formülün yalnızca pürüzsüz fonksiyonlar için bir anlamı vardır. Eşitsizlik o zaman operatörü $L^p$'nin tümüne genişletir ve formülün orada geçerli olduğunu söylemez. Bu, bir maksimal fonksiyon için bir sınır gerektirir ve kendi başına bir teoremdir.

Birkaç fonksiyon birçok bölümde geri gelir. Her yeni teoremi onların üzerinde test edin.

- $[0, 1]$'in gösterge fonksiyonu: maksimal fonksiyon, Hilbert dönüşümü ve frekans parçaları için.
- $\mathbb{R}^n$ üzerinde $|x|^{-a}$ kuvveti. $ap = n$ için zayıf $L^p$'dedir, hiçbir $L^p$'de değildir ve bir ağırlıktır.
- $\log|x|$ fonksiyonu. Hiçbir sınırı yoktur ve bir yuvar üzerindeki ortalamasından uzaklığı, o yuvar üzerinde ortalama olarak sınırlıdır.
- Kendi Fourier dönüşümü olan $e^{-\pi|x|^2}$ Gauss fonksiyonu. Bazı eşitsizliklerde eşitlik verir.
- Uzun ve ince bir dikdörtgenin gösterge fonksiyonu, çarpı onun boyunca giden bir dalga. Bölüm 11 ve 12, böyle fonksiyonlar ve onların alabileceği birçok yön hakkındadır.

## Gösterim

$|E|$, $\mathbb{R}^n$'deki bir $E$ kümesinin Lebesgue ölçüsüdür. $B_r(x)$, merkezi $x$ ve yarıçapı $r$ olan açık yuvardır. $Q$ kenarları eksenlere paralel bir küp, $\ell(Q)$ onun kenar uzunluğu, $2Q$ ise merkezi aynı ve kenarı iki katı olan küptür. $f_Q$, $f$'nin $Q$ üzerindeki ortalamasıdır. $1_E$, $E$'nin gösterge fonksiyonudur ve $\sigma$, bir küre ya da başka bir yüzey üzerindeki yüzey ölçüsüdür.

$\lVert f \rVert_p$, $L^p(\mathbb{R}^n)$'nin normudur ve $p'$, $1/p + 1/p' = 1$ olan eşlenik üstür. $d_f(\alpha)$, $|f| > \alpha$ olan kümenin ölçüsüdür ve $\lVert f \rVert_{p,\infty}$, $\alpha > 0$ üzerinden $\alpha\,d_f(\alpha)^{1/p}$'nin supremumudur. $Mf$, N6'nın maksimal fonksiyonudur: $Mf(x)$, $|f|$'nin $x$ merkezli yuvarlar üzerindeki en büyük ortalamasıdır. $M_d f$ yuvarların yerine dyadik küpleri alır.

Fourier dönüşümü N8'dekidir:
$$ \hat{f}(\xi) = \int_{\mathbb{R}^n} f(x)\,e^{-2\pi i x \cdot \xi} \, dx . $$
$H$, çarpanı $-i\operatorname{sign}\xi$ olan Hilbert dönüşümü, $R_j$ ise çarpanı $-i\xi_j/|\xi|$ olan Riesz dönüşümüdür. $T_m$, çarpanı $m$ olan operatördür, dolayısıyla $T_m f$'nin dönüşümü $m\hat{f}$'dir. $\Delta_j f$, $f$'nin frekansları $2^j$'ye yakın olan parçasıdır; indisi olmayan $\Delta$ ise Laplasyendir.

$H^1(\mathbb{R}^n)$ Hardy uzayıdır. N8'de aynı sembol, burada $W^{1,2}(\mathbb{R}^n)$ diye yazılan bir Sobolev uzayıdır. $\lambda$ harfi salınımlı bir integralin büyük parametresidir ve bir yükseklik $\alpha$'dır. $C$ harfi, satırdan satıra değişebilen bir sabittir ve metin onun neye bağlı olduğunu söyler. “N8, Kısım 6.6” gibi bir gönderme N8'in bir kısmını gösterir.

$\mathbb{T}$ çemberi $\mathbb{R}/\mathbb{Z}$'dir, dolayısıyla fonksiyonlarının periyodu 1, dalgaları ise $k$ tam sayıları için $e^{2\pi ikx}$'tir. N8'de periyot $2\pi$'dir. $\theta = 2\pi x$ değişken değiştirmesi birinden ötekine götürür.

## Beş kesim

Bölüm 1 ve 2'den oluşan Kesim I'de, sonraki her bölümün kullandığı iki araç vardır. Bölüm 1 maksimal fonksiyonu küpler üzerinde, genel ölçüler için ve $p = 1$ uç noktasında inceler. Bölüm 2, Riesz ve Thorin teoremini ve Marcinkiewicz teoremini ispatlar. Bunlar iki sınırı, aralarındaki bütün sınırlara çevirir. Bölüm 3 ve 4'ten oluşan Kesim II tekil integraller hakkındadır. Bölüm 3, Hilbert dönüşümü üzerine M. Riesz teoremini doğru ve çember üzerinde ispatlar. Bölüm 4 bir fonksiyonu iyi ve kötü bir parçaya keser ve dönüm noktasını ispatlar.

Bölüm 5 ve 6'dan oluşan Kesim III bir fonksiyonu frekansa göre keser. Bölüm 5, parçaların kare fonksiyonunun $L^p$'de fonksiyonla aynı büyüklükte olduğunu ispatlar. Bölüm 6, hangi sembollerin sınırlı bir operatör verdiğini Mikhlin ve Marcinkiewicz teoremleriyle belirler.

Bölüm 7-9'dan oluşan Kesim IV uç noktalara ve ağırlıklara gider. Bölüm 7, BMO uzayını tanımlar ve John ve Nirenberg eşitsizliğini ispatlar. Bölüm 8, Hardy uzayının bir fonksiyonunu atomlara keser ve BMO'nun bu uzayın duali olduğunu ispatlar. Bölüm 9, maksimal fonksiyonun sınırlı olduğu bütün ağırlıkları bulur.

Bölüm 10-12'den oluşan Kesim V eğriliği kullanır. Bölüm 10, salınımlı bir integralin büyüklüğünü ve onunla bir yüzeyin Fourier dönüşümünün azalmasını bulur. Bölüm 11, Stein ve Tomas teoremini ispatlar: $L^p$'deki bir fonksiyonun Fourier dönüşümünün, bir $p > 1$ için, bir küreye kısıtlaması vardır. Bölüm 12, Besicovitch'in alanı 0 olan kümesini kurar ve bu sayfanın başındaki, disk üzerine Fefferman teoremini ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:n13-chapter-graph resminin programı bunu kısım kısım kontrol eder.

- Dönüm noktası: Kısım 1.1-1.4, 2.1-2.5, 3.1-3.3 ve 4.1-4.6.
- N22 Evrim Denklemleri'ne giden yol: Bölüm 1 ve 2, Kısım 3.1-3.6 ile Bölüm 4 ve 5. Sonra Kısım 6.1-6.6, 10.1-10.6 ve 11.1-11.5'i okuyun.
- N19 Mikrolokal Analiz'e giden yol: Bölüm 1 ve 2, Kısım 3.1-3.6 ile Bölüm 4 ve 5. Sonra Kısım 6.1-6.6, 7.1-7.4 ve 10.1-10.8'i okuyun.
- N29, N32 ve N37'ye giden yol: Bölüm 1-5 ve 7-9.
- N36'ya ve T19 Çember Yöntemi'ne giden yol: Bölüm 1 ve 2 ile Kısım 3.1, 3.2, 4.1-4.4 ve 4.8. Sonra Kısım 5.1-5.5 ve 6.1-6.3 ile Bölüm 10-12'yi okuyun.
- Bir yarıyıllık ders: Bölüm 1-4 ile Kısım 5.1-5.4, 6.1-6.6 ve 7.1-7.5. Bölüm 12 proje olarak kullanılabilir.
