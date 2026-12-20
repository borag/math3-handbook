---
title: Notlar
source: content/N3-real-analysis/12-bounded-variation/notes.md
source_hash: "88abdd20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Camille Jordan, sınırlı değişimli fonksiyonları 1881'de Fourier serileri üzerine yazdığı bir notta tanıttı [@jordan1881]. Dirichlet, parçalı monoton bir fonksiyonun Fourier serisinin yakınsadığını ispatlamıştı. Jordan, @def:bv-variation anlamında sınırlı salınımı olan bir fonksiyonun iki artan fonksiyonun farkı olduğunu gösterdi. Bu, @thm:bv-jordan ile verilen sonuçtur ve böylece Dirichlet'nin ispatı bu fonksiyonlara da genişler. Aynı kavram, düzlemdeki eğrilerin uzunluğunu da ölçer.

Georg Cantor, her orta üçte birde sabit olan fonksiyonu 1884'te, Acta Mathematica'da yayımlanan ve mükemmel kümeler üzerine yazdığı bir mektupta anlattı [@cantor1884]. Bu fonksiyonu, analizin temel teoreminin önerilen bir genişletmesine karşı kullandı: artan sürekli bir fonksiyonun türevi, toplam uzunluğu $0$ olan bir kümenin dışında $0$ olabilir ve fonksiyon yine de sabit olmayabilir.

Thomas Joannes Stieltjes, integralini 1894 ve 1895'te yayımlanan, sürekli kesirler üzerine uzun bir makalede tanıttı [@stieltjes1894]. Yakınsayanları, yarı doğru üzerindeki bir kütle dağılımına göre $1/(z + u)$ fonksiyonunun bir integraline giden sürekli kesirleri inceledi. Bu integrali $\sum f(t_i)(\alpha(x_i) - \alpha(x_{i-1}))$ toplamlarının limiti olarak yazdı. Burada $\alpha(x)$, $[0, x]$ içindeki kütledir. Aynı makale moment problemini de çözer: hangi $c_k$ dizileri, bir kütle dağılımının $\int u^k \, d\alpha$ momentleridir? Stieltjes 1894'ün sonunda, makalenin ikinci kısmı yayımlanmadan önce öldü.

Frigyes Riesz, 1909'da yazdığı bir notta $C[a, b]$ üzerindeki her sürekli doğrusal fonksiyonelin, sınırlı değişimli bir fonksiyona göre alınan bir Stieltjes integrali olduğunu ispatladı. Bu, @thm:bv-riesz ile verilen sonuçtur [@riesz1909]. Jeremy Gray, teoreme götüren çalışmaların ve teoremin ölçüler için sonraki biçimlerinin izini sürer [@gray1984]. Laurence Chisholm Young 1936'da, sınırlı değişimi olmayan bazı fonksiyon çiftleri için integralin, salınımlarına konan @exr:bv-young türünden bir koşul altında var olduğunu gösterdi [@young1936].

## Buradan nereye

N6, artan bir $\alpha$ fonksiyonunu bir ölçüye, yani $(x, y]$ aralığına $\alpha(y) - \alpha(x)$ kütlesini veren Lebesgue-Stieltjes ölçüsüne dönüştürür. Orada $\alpha$'ya göre integral bütün ölçülebilir fonksiyonlara uygulanır ve Lebesgue teoremi, sınırlı değişimli bir fonksiyonun hemen her noktada türevi olduğunu gösterir. Cantor fonksiyonu, türevi hemen her yerde $0$ olan bir fonksiyonun standart örneğidir. N7, kompakt uzaylar için Riesz temsil teoremini ölçüler diliyle ifade eder ve $C(K)$'nın dual uzayını belirler. Olasılıkta P1, her rastgele değişkeni dağılım fonksiyonuyla tanımlar ve @eq:bv-mean içindeki ortalama onun beklenen değeridir. Fourier analizi ciltleri, sınırlı değişimli fonksiyonların Fourier serilerinin yakınsaklığı üzerine Dirichlet ve Jordan teoremini ispatlar. Young integrali, stokastik süreçler için kaba yollar teorisinin başlangıcıdır.

## Başka kitaplar

[@rudin1976, Bölüm 6], artan integratörler için Riemann-Stieltjes integralini alt ve üst toplamlarla ve inceltmeyle tanımlar. Sürekli integrandlar için varlığı, değişken değiştirmeyi ve basamak ile pürüzsüz integratörlerle bağlantıyı ispatlar. Eğriler için sınırlı değişimi ele alır. [@apostol1974, Bölüm 7], inceltmeyle çalışır ve bu bölüme yakın biçimde kısmi integrasyonu, Euler toplama formülünü, ikinci ortalama değer teoremini ve ortak süreksizliklerin rolünü ispatlar. Bölüm 6'sı sınırlı değişimli fonksiyonları ve doğrultulabilir eğrileri ele alır. Mathlib'de bir fonksiyonun bir küme üzerindeki değişimi `eVariationOn`, sınırlı değişimli bir fonksiyon `BoundedVariationOn` özelliğini sağlar ve değişim fonksiyonu `variationOnFromTo` ile gösterilir. @prop:bv-additive içindeki toplamsallık `eVariationOn.Icc_add_Icc`'dir. @thm:bv-jordan, `LocallyBoundedVariationOn.exists_monotoneOn_sub_monotoneOn`'dir. Monoton ve Lipschitz fonksiyonlar, `MonotoneOn.locallyBoundedVariationOn` ve `LipschitzOnWith.locallyBoundedVariationOn` ile sınırlı değişimlidir. `LocallyBoundedVariationOn.ae_differentiableWithinAt` yukarıdaki Lebesgue teoremidir. Cantor kümesi `cantorSet`'tir. Mathlib'de Riemann-Stieltjes integrali yoktur: bunun yerine sağdan sürekli artan bir fonksiyon olan `StieltjesFunction` ve onun ölçüsü kullanılır; $(x, y]$ aralığının kütlesi için `StieltjesFunction.measure_Ioc` vardır [@mathlib2026].
