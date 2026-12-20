---
title: Büyük projeler ve blueprint'ler
source: content/F4-formal-mathematics/10-large-projects/index.md
source_hash: "ffc6d085"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 9 bir kitabın bir bölümünü biçimselleştirdi. Bunu bir kişi birkaç haftada yapabilir. İspatı uzun bir makaleyi ya da birkaç makaleyi dolduran bir teorem ise daha fazlasını ister: çok sayıda insan, aylar ya da yıllar ve herkesin birbirinin yoluna çıkmadan aynı anda çalışmasını sağlayan bir plan. Bu bölüm böyle projeler hakkındadır. @fig:blue-opening içindeki resim, bu projelerden birinin planını, çalışmasının bir gününde gösterir: her nokta bir tanım ya da bir lemmadır ve rengi, o noktadaki işin ne kadar ilerlediğini söyler.

::: figure fig:blue-opening {fig=f4-blue-opening width=1.0}
Kısım 10.4'teki PFR projesinin bağımlılık çizgesi, başlangıçtan dokuz gün sonra, 21 Kasım 2023 akşamında. Çizge son hâlidir ve 94 düğümü vardır; o gün blueprint'te bunlardan 84 tanesi vardı. Her düğüm, onu kullanan her düğüme soldan sağa bir çizgiyle bağlanır. Turkuaz noktalar Lean'de ispatlanmıştır, içi boş turkuaz noktalar Lean'de ifade edilmiştir, mavi noktalar başlamaya hazırdır, gri noktalar ise başka düğümleri bekler. Veriler projenin geçmişinden gelir.
:::

Kısım 10.1, Automath'tan Kepler sanısına kadar büyük biçimsel ispatların tarihini anlatır. Kısım 10.2 bir blueprint'i ve onun bağımlılık çizgesini tanımlar ve bir blueprint üzerindeki işin her şey bitene kadar her zaman sürdürülebileceğini ispatlar. Kısım 10.3, 10.4 ve 10.5 Lean'deki üç projeye bakar: Liquid Tensor Experiment, PFR sanısının ispatı ve Fermat'nın son teoremi üzerine proje. Kısım 10.6, böyle bir projeye nasıl katılabileceğinizi gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- 1967'den bugüne büyük biçimsel ispatları, sistemleriyle ve her birinin öğrettiğiyle birlikte sıralamak;
- bir blueprint'i okumak: düğümlerini, bağımlılık çizgesini ve düğümlerin renklerini;
- matematiğin bir bölümü için bir blueprint yazmak ve düğümlerini, her biri kullandığı düğümlerden sonra gelecek biçimde sıralamak;
- şu anda hazır olan düğümleri bulmak ve birkaç kişinin bir blueprint üzerindeki işini planlamak;
- Liquid Tensor Experiment'in, PFR projesinin ve FLT projesinin nasıl örgütlendiğini ve neyi değiştirdiğini anlatmak;
- bir projeden bir düğüm almak, onu bir dalda ispatlamak ve incelemeden geçirmek.

## Ön koşullar

Bu kitabın Bölüm 1 ile 9 arasına, özellikle `sorry` ve `#print axioms` konusuna (@def:ide-sorry) ve Kısım 9.1'deki bir biçimselleştirmenin planına ihtiyacınız var. Matematikten, D3'teki yönlü çizgelere (@def:kcon-directed-graph) ve topolojik sıralara (@def:dig-topological-order) ya da bunların Kısım 10.2'deki kısa özetine ihtiyacınız var. Kısım 10.3 ile 10.5 arası araştırma matematiğinden söz eder. Bunu anlamanız gerekmez: bölüm, gerekeni açıklar ve asıl konu işin nasıl örgütlendiğidir.
