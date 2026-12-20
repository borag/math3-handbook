---
title: Küme bölüntüleri, tam sayı bölüntüleri ve Stirling sayıları
source: content/D1-discrete-mathematics/08-partitions-stirling/index.md
source_hash: "2d62687d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1, 2, 3 ve 4 numaralı dört arkadaş bir restorana gidip masalara oturuyor. Hangi masada değil, yalnızca kimin kimle oturduğu önemli ve kullanılan her masada bu arkadaşlardan en az biri var. Kaç farklı biçimde oturabilirler? Dördü aynı masayı paylaşabilir ya da 13 ve 24 gibi, ya da 1 ve 234 gibi iki gruba ayrılabilirler. Resim, grup sayısına göre sıralanmış 15 biçimin hepsini listeler: sırasıyla 1, 7, 6 ve 1 tane.

::: figure fig:ptn-set-partitions {fig=d1-set-partitions width=0.95}
$\{1, 2, 3, 4\}$ kümesinin 15 bölüntüsü. Her karede noktalar 1 (sol üst), 2 (sağ üst), 3 (sağ alt) ve 4 (sol alt) numaralıdır. Aynı bloktaki noktalar birleştirilmiştir ve üç ya da dört noktalı bir blok gölgelidir. $k$. satır, $k$ bloklu bölüntüleri içerir: bunların 1, 7, 6 ve 1 tanesi vardır.
:::

Oturmanın her biçimi, F1 Bölüm 6'daki gibi, $\{1, 2, 3, 4\}$ kümesinin bloklara bir bölüntüsüdür. Bir $n$ elemanlı kümenin $k$ bloklu bölüntülerinin sayısı, Bölüm 5'te içerme ve dışlama ilkesiyle, Bölüm 7'de bir seriyle bulunan $S(n, k)$ Stirling sayısıdır. Bu bölüm bu bölüntüleri doğrudan sayar. Bir indirgeme bağıntısı, sayıların tablosunu yalnızca toplamalarla verir ve satır toplamları Bell sayılarıdır. Bir permütasyon bir kümeyi devirlere ayırır ve permütasyonları devir sayılarına göre saymak birinci tür Stirling sayılarını verir. Sonra bölüm, bir tam sayının bölüntülerini parça sayısına göre sayar ve bir Ferrers diyagramını yan çevirir. Son kısım, Bölüm 2'deki on iki katlı yolun hâlâ açık olan dört hücresini doldurur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ikinci tür $S(n, k)$ Stirling sayılarını indirgeme bağıntısıyla hesaplamak ve bir $x^n$ kuvvetini azalan faktöriyellerin toplamı olarak yazmak;
- Bell sayılarını Bell üçgeniyle ve bir indirgeme bağıntısıyla hesaplamak ve iki kuralı da ispatlamak;
- bir permütasyonu devirlerin çarpımı olarak yazmak, bu biçimin tek olduğunu ispatlamak ve permütasyonları devir sayılarına göre birinci tür Stirling sayılarıyla saymak;
- bir tam sayının $k$ parçalı bölüntülerini bir indirgeme bağıntısıyla saymak ve iki sayımın eşit olduğunu göstermek için bir bölüntünün eşleniğini kullanmak;
- on iki katlı yoldaki on iki problemin her birini çözmek;
- Stirling ve Bell sayılarını Go'da büyük tam sayılarla hesaplamak.

## Ön koşullar

F1 Bölüm 6'daki bir kümenin [[partition|bölüntülerini]] ve [[equivalence-relation|denklik bağıntılarını]] (@def:partition, @thm:equivalence-partition) ve tümevarımla ispatları bilmeniz gerekir. Bölüm 2'den tek satırlı gösterimle [[permutation|permütasyonları]] (@def:permutation), [[falling-factorial|azalan faktöriyelleri]] ve on iki katlı yolu (@fig:twelvefold-way) bilmeniz gerekir. Bölüm 5, $S(n, k)$ için bir formül buldu (@prop:ie-stirling-formula) ve Bölüm 7, Ferrers diyagramlarıyla [[integer-partition|tam sayı bölüntülerini]] tanımladı (@def:integer-partition). İki alıştırma, üstel üreteç fonksiyonları ya da N1'deki $e$ serisini kullanır; onları atlayabilirsiniz.
