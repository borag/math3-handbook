---
title: Varifoldlar ve Allard düzgünlük teoremi
source: content/N20-geometric-measure-theory/10-varifolds-allard/index.md
source_hash: "f92280ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tel çerçeveyi sabunlu suya daldırıp çıkarın. Çerçeveyi geren zar çoğu zaman birkaç pürüzsüz tabakadan oluşur ve bunların üçü bir ayrıt boyunca buluşur. Böyle bir zar her yönde eşit kuvvetle çeker, bu yüzden durağandır. @fig:vrfd-opening aynı şeyi bir boyut aşağıda gösterir. Bu bölüm, durağan yüzeyleri ayrıtlara, katlılıklara ve limitlere izin veren bir biçimde inceler.

::: figure fig:vrfd-opening {fig=n20-vrfd-opening width=0.95}
(a) Bir noktadan çıkan ve aralarında $120°$ açılar olan üç doğru parçası. (b) Birim karenin köşegenleri, yani dik açılarla buluşan dört doğru parçası. Doğru parçaları boyunca alınan birim vektörlerin toplamı her iki resimde de $0$ olur. (c) Aynı dört uç noktaya sahip daha kısa bir ağ.
:::

İncelenen nesne *varifold*dur: yüzeyin nerede olduğunu, orada kaç kez bulunduğunu ve teğet düzlemlerinin hangi yönleri gösterdiğini kaydeden bir ölçü. Bölümün ilk kesimi, dengeden ya da eğrilik üzerindeki bir sınırdan ne çıktığını bulur. İkinci kesim Allard'ın teoremini ispatlar. Böyle bir yüzey bir yuvarda yaklaşık olarak bir düzlem gibi görünüyorsa, daha küçük bir yuvarda $C^{1,\alpha}$ sınıfından bir grafiktir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- katlılıkları olan bir yüzeyin varifoldunu ve bir varifold dizisinin limitini bulmak;
- doğru parçalarının, ağların, pürüzsüz yüzeylerin ve konilerin birinci varyasyonunu hesaplamak;
- bir ağın ya da bir koninin durağan olup olmadığına karar vermek;
- monotonluk formülünü ispatlamak ve onu yoğunlukları ve alan için alt sınırları bulmakta kullanmak;
- varifoldlardan yakınsak bir dizi seçmek ve limitinin neyi koruduğunu söylemek;
- teğet düzlemlerin eğimini yüzeyin yüksekliğiyle sınırlamak;
- düze yakın bir varifolda önce bir Lipschitz fonksiyonunun grafiğiyle, sonra bir harmonik fonksiyonla yaklaşmak;
- Allard düzgünlük teoremini fazlalığın azalmasından ispatlamak;
- örneklerin regüler ve tekil noktalarını bulmak;
- ağlar ve üçgenlenmiş yüzeyler için bir iniş yöntemi çalıştırmak ve sonucunu test etmek.

## Ön koşullar

N6'dan: yakınsaklık teoremleri (@thm:mct-fatou, @thm:mct-dominated) ve Vitali örtü lemması (@thm:ldiff-vitali-lemma). N11'den: Rellich ve Kondrachov teoremi (@thm:esm-rellich-kondrachov) ve Poincaré eşitsizliği (@cor:esm-sobolev-poincare). N9'dan: harmonik fonksiyonlar, ortalama değerleri (@thm:plp-mean-value), türevleri için sınırlar (@prop:plp-gradient) ve Weyl lemması (@thm:plp-weyl) ile birlikte.

Bölüm 1'den: Radon ölçüleri, zayıf yıldız limitler ve kompaktlık (@prop:hcov-weak-limits, @thm:hcov-weak-compactness), vektör ölçüleri için Riesz temsil teoremi (@thm:hcov-vector-riesz), Lebesgue noktaları (@cor:hcov-lebesgue-points) ve yoğunluklar (@def:hcov-density, @thm:hcov-density-comparison). Bölüm 2'den: Lipschitz dönüşümlerinin genişlemesi (@thm:lipf-kirszbraun) ve türevleri (@thm:lipf-rademacher). Bölüm 3'ten: alan formülü (@thm:arco-area) ve bir grafiğin alanı (@prop:arco-surfaces). Bölüm 4'ten: doğrultulabilir kümeler (@def:rcfb-rectifiable), bunların teğet düzlemleri (@thm:rcfb-tangent, @cor:rcfb-locality) ve üzerlerindeki alan formülü (@thm:rcfb-area).

Metin varifoldları sonlu çevreli kümelerle (Bölüm 6) ve akımlarla (Bölüm 8) karşılaştırır, ama hiçbir ispat bu bölümleri kullanmaz.

“Kısım 10.3” ve benzerleri bu bölüme gönderme yapar. $U$ her zaman $\mathbb{R}^n$'nin açık bir alt kümesidir ve $m$, $1 \le m \le n$ koşulunu sağlayan bir tam sayıdır. Kısım 10.6-10.8'de $m < n$ alırız. $B(x, r)$ yuvarı açıktır, $\overline{B}(x, r)$ ise kapalıdır. $\mathbb{R}^m$'nin birim yuvarının hacmi $\omega_m$'dir ve $\mu \llcorner A$, bir $\mu$ ölçüsünün bir $A$ kümesine kısıtlamasıdır. $C$ harfi, satırdan satıra değişebilen bir sabiti gösterir; neye bağlı olduğunu söyleriz.
