---
title: Ultraçarpımlar ve Łoś teoremi
source: content/F8-model-theory/03-ultraproducts/index.md
source_hash: "408a8331"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her asal modülünde bir kalan alın: 2 modülünde bir sayı, 3 modülünde bir sayı, 5 modülünde bir sayı ve böyle devam edin. Böyle iki listeyi asal asal toplayın ve çarpın. $1, 1, 1, \dots$ listesinin kendisiyle toplamı, @fig:ulpr-opening resminin her satırında 1'in iki katıdır. İlk satır dışındaki her satırda bunun bir tersi vardır. Kuralı 2'nin satırı bozar, çünkü orada $1 + 1 = 0$ olur.

::: figure fig:ulpr-opening {fig=f8-ulpr-opening width=0.95}
İlk sekiz asal için $p$ elemanlı cisimler, her satırda bir cisim. Her sütun, her asal için bir kalan içeren bir listedir. $h$ listesi, ilk satır dışındaki bütün satırlarda $h \cdot (1 + 1) = 1$ eşitliğini sağlar. $s$ listesi boyalı satırlarda $s^2 = -1$ eşitliğini sağlar; $-1$'in kare olmadığı öbür satırlarda ise 0'dır. Resim sonsuz sayıda satırın sekizini gösterir ve içindeki hiçbir şey, boyalı satırların kümesinin büyük olup olmadığına karar vermez.
:::

Öyleyse hangi satır kümelerinin *büyük* olduğu konusunda anlaşalım ve iki listeyi, satırların büyük bir kümesinde uyuştuklarında eşit sayalım. Büyük kümeler bir ultrafiltrenin elemanlarıysa, listelerin sınıfları bir cisim oluşturur. Bu, F2'deki ultraçarpımdır ve Łoś teoremi onda hangi cümlelerin doğru olduğunu söyler: satırların büyük bir kümesinde doğru olanlar. Satırların bütün sonlu kümeleri küçükse 2'nin satırı sayılmaz ve $1 + 1$'in bir tersi vardır. Aynı nedenle, her asal, satırlardan birinde sıfır olduğu hâlde, yeni cisimde hiçbir asal sıfır değildir.

Bu bölüm bu kuruluşu bir araç olarak kullanır. Kısım 3.1 ve 3.2, resimdeki cismi ele alır ve teoreme tanımlanabilir kümeleri ekler. Kısım 3.3 ve 3.4, bir ultraçarpımın büyük olduğunu ve her sonlu parçanın bir çözümü varsa sayılabilir sayıda koşulu birden çözdüğünü gösterir. Kısım 3.5 hangi yapı sınıflarının aksiyomları olduğunu söyler, Kısım 3.6 ise iki yapıyı ultrakuvvetleri aracılığıyla karşılaştırır. Son üç kısım, sonlu gibi görünen sonsuz yapılara, $p$-adik sayılara ve sonsuz küçük sayılara gider.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cümlenin bir ultraçarpımda doğru olup olmadığına Łoś teoremiyle karar vermek;
- bir cevabın ultrafiltreye bağlı olduğunu ispatlamak;
- sayılabilir yapıların bir ultraçarpımının eleman sayısını bulmak;
- bir ultraçarpımda sayılabilir sayıda koşulu aynı anda çözmek;
- bir yapı sınıfının birinci mertebeden aksiyomları olmadığını göstermek;
- süreklilik hipotezi geçerliyse iki ultrakuvvet arasında bir izomorfizma kurmak;
- bir yapının sözde sonlu olduğunu ya da olmadığını ispatlamak;
- Ax ve Kochen teoreminin $p$-adik sayılar üzerindeki formlar için ne verdiğini söylemek;
- analizin bir teoremini sonsuz küçük sayılarla ispatlamak.

## Ön koşullar

F2'den [[ultraproduct|ultraçarpımı]] (@def:lsk-ultraproduct), [[los-theorem|Łoś teoremini]] (@thm:lsk-los) ve [[compactness-theorem|kompaktlığı]] (@thm:lsk-compactness) bilmeniz gerekir. F3'ten bir küme üzerindeki [[set-ultrafilter|ultrafiltreleri]] (@def:club-ultrafilter) ve sonsuz kardinallerin aritmetiğini (@thm:crd-hessenberg) bilmeniz gerekir. Bölüm 1'den elemanların adlarını (@def:mstr-expansion) ve [[partial-elementary-map|kısmi elemanter dönüşümleri]] (@def:mstr-partial-elementary) bilmeniz gerekir. Örnekler sonlu cisimleri (@prop:ffld-generators, @thm:ffld-uniqueness), ilkel elemanı (@thm:sepn-primitive-element) ve [[algebraically-closed-field|cebirsel kapalı cisimleri]] (@prop:mstr-spectra) kullanır. Son kısım, N1'deki en küçük üst sınırları ve sürekliliği (@def:reals-complete-field, @def:continuous-at) kullanır.
