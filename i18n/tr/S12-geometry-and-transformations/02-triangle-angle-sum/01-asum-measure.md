---
title: Ölç, yırt ve kuşkulan
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/01-asum-measure.md
source_hash: "78d410ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7'de bir üçgenin açılarının toplamının $180^\circ$ olduğunu öğrendiniz (@prop:prot-triangle-sum). Bunu üç yolla buldunuz. Bu kısımda her yolun bize ne kadar şey söylediğini soruyoruz.

## S7'den üç yol

Birincisi, ölçtünüz. Canan, Eren ve Kim üç üçgenin açılarını ölçtü ve $178^\circ$, $181^\circ$ ve $180^\circ$ toplamlarını buldu. İkincisi, kâğıttan bir üçgenin üç köşesini yırtıp yan yana koydunuz. Köşeler bir doğru açıyı doldurdu (@fig:prot-tear). Üçüncüsü, bir köşeden karşı kenara paralel bir doğru çizdiniz ve iki Z şekli gördünüz (@fig:prot-parallel).

İlk iki yol birer denemedir. Bir deneme, bir ifadenin yanlış olduğunu gösterebilir ama bir ifadenin her üçgen için doğru olduğunu gösteremez.

- Açıölçer yaklaşık bir dereceye kadar okur. Bu yüzden ölçülen üç açı birlikte üç derece şaşabilir. $181^\circ$'lik bir toplam, gerçek toplamın $180^\circ$ mi yoksa $181^\circ$ mi olduğunu söylemez.
- Üçgenler, kimsenin çizebileceğinden çoktur. Her yeni deneme bir üçgen daha verir, hiçbir zaman hepsini vermez.
- Yırtılan köşeler hiçbir zaman tam oturmaz ve göz, yarım derecelik bir boşluğu göremez.

::: example ex:asum-measure-error (Hiçbir şey söylemeyen bir ölçüm)
Eren bir üçgen çizer ve $47^\circ$, $71^\circ$ ve $63^\circ$ ölçer. Toplam $181^\circ$ olur. Üçgeninin açılarının toplamının $181^\circ$ olduğunu söyleyebilir mi?

Hayır. Her okuma, iki yönde de bir dereceye kadar şaşabilir. Bu yüzden gerçek toplam $178^\circ$ ile $184^\circ$ arasında bir yerdedir. Ölçümü $180^\circ$ ile de uyuşur, $181^\circ$ ile de. Bir ölçüm, birbirine bu kadar yakın iki sayı arasında hiçbir zaman karar veremez.
:::

## Üç dik açılı bir üçgen

Bir resim ispat mıdır? Buna kuşkuyla bakmak için bir neden var. Dünya'nın yüzeyi bir topa çok benzer. Bir top üzerinde iki nokta arasındaki en kısa yol, ekvator ya da bir boylam doğrusu gibi bir büyük çember boyunca gider. Bu büyük çemberler topun doğrularıdır.

Bir uçak Kuzey Kutbu'ndaki $N$ noktasından yola çıkar ve @fig:asum-ball içindeki gibi bir boylam doğrusu boyunca güneye uçarak ekvator üzerindeki $A$ noktasına gelir. Orada dik açıyla döner ve ekvator boyunca, Dünya'nın çevresinin dörtte biri kadar doğuya uçarak $B$'ye gelir. $B$'de yine dik açıyla döner ve kuzeye uçarak $N$'ye geri döner. Bu yol, üç düz kenarı olan bir üçgendir. $A$ ve $B$ köşelerindeki açıları dik açıdır. İki boylam doğrusu $N$'de çeyrek dönüşle kesişir, bu yüzden $N$'deki açı da $90^\circ$'dir.

::: figure fig:asum-ball {fig=s12-asum-ball width=0.45}
Bir top üzerinde bir üçgen. Kenarları iki boylam doğrusu ve ekvatorun dörtte biridir. Üç açısı da dik açıdır, bu yüzden açılarının toplamı $270^\circ$'dir.
:::

Bu üçgenin açılarının toplamı $3 \times 90^\circ = 270^\circ$ eder. Bir futbol sahasına çizilen üçgen gibi topun üzerindeki küçük bir üçgenin açı toplamı ise $180^\circ$'den yalnızca biraz fazladır. Sahadaki hiçbir ölçüm farkı göremez. Demek ki $180^\circ$'lik açı toplamı her yüzey için geçerli bir bilgi değildir. Bu, düzlem için geçerli bir bilgidir ve ispatı, düzlemde doğru olan ama bir top üzerinde yanlış olan bir bilgiyi kullanmalıdır.

Bölüm 1 böyle bir bilgi verdi. Bir top üzerinde her iki büyük çember kesişir, bu yüzden hiçbir iki doğru paralel değildir. Düzlemde, bir noktadan bir doğruya tam olarak bir paralel çizilir (@thm:apl-one-parallel) ve paralel doğrular eşit iç ters açılar oluşturur (@thm:apl-alternate). Sonraki kısımdaki ispat bu iki bilgiyi kullanır.

## S7'deki gerekçenin kabul ettiği şeyler

S7'deki üçüncü yol bir deneme değil, bir gerekçeydi. Ama üç bilgiyi ispatsız kabul etmişti.

1. $C$'den geçen ve $AB$'ye paralel bir doğru vardır.
2. Paralel doğrular üzerindeki bir Z'nin köşelerindeki iki açı eşittir. S7'de bunu kâğıttan bir Z'yi yarım dönüş çevirdiğinizde görmüştünüz.
3. $C$'de üç açı yan yana durur ve bir doğru açıyı doldurur.

Bölüm 1, birinci bilgiyi @thm:apl-one-parallel olarak, ikinci bilgiyi @thm:apl-alternate olarak ispatladı. İkisi de paralel doğruların temel bilgisinden çıkar. Üçüncü bilgi, noktaların konumlarıyla ilgili bir bilgidir ve biz onu şekilden okuruz. Bu kitapta konumla ilgili böyle bilgileri, şekil gösterdiği sürece kabul ederiz. S16 Öklid Geometrisi bunları aksiyomlardan ispatlar.

::: check chk:asum-measure
1. Canan bir üçgenin açılarını $62^\circ$, $59^\circ$ ve $61^\circ$ ölçüyor. Şöyle diyor: “Toplam $182^\circ$, yani bu üçgen bir istisna.” Ona ne dersiniz?
2. Kim 50 kâğıt üçgenin köşelerini yırtıyor ve köşeler her seferinde bir doğru üzerine oturuyor. Bu, bir üçgenin açı toplamını ispatlar mı? Nedenini söyleyin.
3. Bir top üzerindeki bir üçgenin iki dik açısı var. Üçüncü açısı $0^\circ$ mi? @fig:asum-ball ile cevaplayın.
:::
