---
title: "Hareket eden grafikler: öteleme, uzatma ve yansıma"
source: content/S17-functions-and-graphs/02-moving-graphs/index.md
source_hash: "938a233f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir top yerden yukarı doğru atılıyor, ikinci bir top da aynı biçimde 15 m yüksekliğindeki bir balkondan atılıyor. Yüksekliğin iki grafiği aynı şekle sahiptir. İkinci grafik, birincinin 15 m yukarı taşınmış hâlidir. İki bisikletli aynı hızla gidiyor. İkincisi 3 saniye sonra ve 10 m geriden başlıyor. Onun yol üzerindeki konumunun grafiği, birinci grafiğin 3 birim sağa ve 10 birim aşağı taşınmış hâlidir. İki resim de @fig:tr-opening içinde.

::: figure fig:tr-opening {fig=s17-tr-opening width=1}
(a) Yerden atılan bir topun yüksekliği (düz çizgi) ve aynı biçimde 15 m yükseklikten atılan bir topun yüksekliği (kesikli çizgi). (b) Bir bisikletlinin konumu (düz çizgi) ve 3 saniye sonra, 10 m geriden başlayan arkadaşının konumu (kesikli çizgi). Her iki resimde de ikinci grafik, birincinin taşınmış bir kopyasıdır.
:::

Bir formüldeki küçük bir değişiklik çoğu zaman grafiğin basit bir hareketini verir. Çıktıya bir sayı ekleyin, grafik yukarı ya da aşağı hareket eder. Girdiye bir sayı ekleyin, grafik sola ya da sağa hareket eder. Çıktıyı ya da girdiyi çarpın, grafik uzar ya da sıkışır. Bir işareti değiştirin, grafik bir eksene göre yansır. Okul kitaplarında bu hareketlere fonksiyonların dönüşümleri denir. Bu hareketlerle, bildiğimiz bir grafikten yeni bir grafik çizebiliriz. $y = x^2$ için çizilmiş tek bir resim bize bütün parabollerin resimlerini, $y = \frac1x$ için çizilmiş tek bir resim de kesir biçimindeki birçok fonksiyonun resimlerini verir.

Girdi üzerindeki hareketlerde bir sürpriz vardır. $f(x - 3)$ grafiği 3 birim sağa hareket eder, $f(2x)$ grafiği ise daha dar olur. Bu bölümde her kuralı ispatlarız, böylece bu sürprizin açık bir nedeni olur. Birkaç hareketin sırasını da öğreniriz.

::: note {for=teachers}
Kısım 1, düşey ötelemeyi ispatlar ve bütün bölümün hareket ettirdiği kırık çizgili $f$ fonksiyonunu tanıtır. Kısım 2, yatay ötelemeyi ispatlar; işaretin nedenine zaman ayırın ve “yeni fonksiyon, $f$'nin 0'da yaptığını nerede yapıyor?” sorusunu kullanın. Kısım 3, iki uzatmayı ele alır ve kuvvetler için ikisinin aynı olduğunu gösterir. Kısım 4, iki yansımayı ve yarım dönüşü ele alır; bu, Bölüm 3'teki çift ve tek fonksiyonlara hazırlık yapar. Kısım 5, $a f(b(x - h)) + k$ için bir teorem ispatlar ve hareketlerin sırasını bundan çıkarır. $f(2x - 6)$ ifadesinin 6 birimlik bir öteleme olarak okunması, bölümün en sık görülen hatasıdır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $f$ grafiğinden $f(x) + k$ ve $f(x - h)$ grafiklerini çizmek ve her ötelemenin yönünü açıklamak;
2. $a f(x)$ ve $f(bx)$ grafiklerini çizmek, tanım kümelerini ve görüntü kümelerini bulmak;
3. bir grafiğin $x$ eksenine ve $y$ eksenine göre yansımalarını çizmek ve $-f(-x)$ yarım dönüşünü tanımak;
4. $a f(b(x - h)) + k$ grafiğini, $f$ grafiğinin hareketleri olarak, doğru sırayla anlatmak;
5. bu hareketleri parabolleri, karekökleri ve basit kesirleri çabuk çizmek için kullanmak.

## Başlamadan önce

Bölüm 1'den bir fonksiyonun grafiğini (@def:dom-graph), tanım kümesini ve görüntü kümesini, bir de aralık gösterimini bilmeniz gerekir. S15'ten bir parabolün tepe noktası biçimini (@def:par-vertex-form) ve grafiğini (@prop:par-vertex-form), $y = ax^2$ grafiğini (@prop:par-ax2) ve karekökü bilmeniz gerekir. S14, Bölüm 3'ten $y = mx + b$ grafiğini bilmeniz gerekir.
