---
title: Geriye bakış
source: content/N3-real-analysis/14-stone-weierstrass/08-sw-looking-back.md
source_hash: "b78fcbb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap iki nokta arasındaki bir uzaklıkla başladı ve kompakt bir metrik uzay üzerindeki sürekli fonksiyonların $C(K)$ uzayı hakkında bir teoremle bitti. Teoremlerinden ikisi, $C(K)$ uzayının alt kümelerini karşıt yönlerden anlatır.

## C(K) uzayında kompakt kümeler ve yoğun kümeler

Arzelà-Ascoli teoremi (@thm:asc-arzela-ascoli), $C(K)$ uzayının hangi alt kümelerinin küçük olduğunu söyler: kapalı bir küme, ancak ve ancak sınırlı ve eş sürekli ise kompakttır. $C(K)$ sonsuz boyutlu olduğu için $C(K)$ uzayının kompakt bir kümesinin iç noktası yoktur. Stone-Weierstrass teoremi hangi alt cebirlerin büyük olduğunu söyler: bir alt cebir, ancak ve ancak noktaları ayırıyorsa ve hiçbir noktada sıfır olmuyorsa yoğundur. İki teorem de sonsuz sayıda fonksiyon hakkındaki bir soruyu, sonlu sayıda noktayla ya da bütün fonksiyonlar için tek bir $\delta$ ile kontrol ettiğimiz bir koşula indirger.

İki teorem birlikte de çalışır. Peano teoremi (@sec:asc-peano) yaklaşık çözümlerden oluşan kompakt bir aileye ihtiyaç duydu. Sonraki kitaplardaki pek çok ispat, sürekli bir fonksiyona bir polinomla ya da bir trigonometrik polinomla yaklaşır, bir önermeyi bu yaklaşım için açık bir hesapla ispatlar ve düzgün bir sınırla limite geçer. @prop:sw-moments bu örüntünün ilk örneğidir.

## Kitabın kullandıkları

Bu bölümün ispatları kitabın çoğunu kullandı. Kompaktlık, @thm:sw-lattice içindeki sonlu örtüleri ve bir en iyi yaklaşımın varlığını verdi. Tamlık ve Dini teoremi, $\sqrt t$ için yinelemenin limitini verdi. $C(K)$ uzayının ayrılabilirliği, @ex:mtop-separable-spaces içindeki $C[a, b]$ örneğini bütün kompakt metrik uzaylara genişletir. Bunların her biri, gerçek doğrunun değil, bir metrik uzayın özelliğidir.

## Buradan nereye

N4 Adi Diferansiyel Denklemler, $y' = f(t, y)$ denklemini Bölüm 8'deki büzülme ilkesiyle ve Peano teoremiyle çözer, çözümlerin veriye nasıl bağlı olduğunu da Bölüm 11'deki türevlerle inceler. N5 Karmaşık Analiz, kompakt kümeler üzerinde düzgün uzaklıkla holomorf fonksiyon uzaylarında çalışır. Orada Montel teoremi Arzelà-Ascoli'nin bir biçimidir ve Runge teoremi Weierstrass teoreminin yerini alır. $z$ cinsinden polinomlar, tümleyeni bağlantılı olan kompakt kümeler üzerinde holomorf fonksiyonlara yaklaşır, ama @sec:sw-complex bunların bütün sürekli fonksiyonlara yaklaşamayacağını gösterir.

N6 Ölçü ve İntegral, Bölüm 13'ün başlattığı Lebesgue ölçüsünü ve integralini kurar. N7 Fonksiyonel Analiz, Banach uzaylarını genel olarak inceler. Açık dönüşüm ve kapalı grafik teoremleri için Bölüm 9'daki Baire teoremini kullanır ve $C(K)$ üzerindeki sınırlı doğrusal fonksiyonellerin ölçülere göre integraller olduğunu gösterir. G1 Topoloji, kompakt uzayları bir uzaklık olmadan tanımlar. @thm:sw-lattice ve @thm:sw-stone-weierstrass ispatları, $d(\cdot, x)$ fonksiyonunun yerine Urysohn'un bir lemması konarak, kompakt bir Hausdorff uzayında kelimesi kelimesine işler. N8 Fourier Analizi, bir Fourier serisinin Fejér ortalamalarının düzgün yakınsadığını ispatlar. Bu da @cor:sw-trigonometric sonucunun yapıcı bir biçimini verir.
