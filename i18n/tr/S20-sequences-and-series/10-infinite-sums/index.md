---
title: "Sonsuz bir toplam sonlu olabilir mi?"
source: content/S20-sequences-and-series/10-infinite-sums/index.md
source_hash: "f749e546"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan, bir duvardan 1 m uzakta duruyor. Mesafenin yarısını, yani $\frac12$ m yürüyor. Sonra kalan mesafenin yarısını, yani $\frac14$ m yürüyor, sonra yine kalanın yarısını yürüyor ve bu böyle sürüp gidiyor. Her adımdan sonra bir boşluk kalıyor, bu yüzden adımların listesi hiç bitmiyor. Canan toplam ne kadar yürür? Her adım pozitif bir uzunluk ekler ve sonsuz sayıda adım vardır. Toplam sonlu bir sayı olabilir mi?

::: figure fig:inf-opening {fig=s20-inf-opening width=0.38}
Alanı 1 olan bir kare. Karenin yarısı koyu, sonra kalanın yarısı, sonra yine kalanın yarısı. $\frac12, \frac14, \frac18, \dots$ parçaları karenin gitgide daha büyük bir kısmını doldurur ve her seferinde daha küçük bir boşluk kalır.
:::

@fig:inf-opening içindeki resim, cevabın 1 olduğunu akla getiriyor. Ama sonsuz sayıda sayıyı birbiri ardına toplayamayız, çünkü iş hiç bitmez. Bu bölüm, bitmeyen bir toplama anlam verir. İlk $n$ terimi toplarız, sonra $n$ büyüdükçe bu sonlu toplamların nereye gittiğini sorarız. Bazı bitmeyen toplamların bir değeri vardır, bazıları her sayıyı aşacak kadar büyür, bazıları da sonu gelmeden değerler arasında sıçrar.

::: note {for=teachers}
@sec:inf-zeno, Zenon'un paradokslarından başlar ve bitmeyen bir toplamın ne anlama geldiğini sorar. @sec:inf-partial-sums sonsuz seriyi, kısmi toplamlarını ve toplamını, Bölüm 1'deki bir sayıya yaklaşan diziler gibi bir hata payıyla tanımlar. @sec:inf-without-bound, kısmi toplamları her sayıyı aşan serileri gösterir ve bunlar arasında harmonik seri vardır. @sec:inf-no-sum, kısmi toplamları sıçrayan bir seriyi gösterir ve toplamı olan bir serinin terimlerinin küçüldüğünü ispatlar. @sec:inf-compare, kısmi toplamları sınırlı olan pozitif terimlerin bir toplam verdiğini gösterir ve serileri karşılaştırır. Bu kitap limiti genel olarak tanımlamaz; bunu N1 Analiz yapar. Sık yapılan hata, küçülen terimlerin her zaman bir toplam verdiğine inanmaktır. Öğrencilerden her yeni serinin $S_1, S_2, S_3$ kısmi toplamlarını, tahmin yürütmeden önce yazmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir sonsuz serinin kısmi toplamlarını yazmak ve basit durumlarda bunlar için bir formül bulmak;
2. bir serinin toplamı olmasının ne anlama geldiğini söylemek ve bunu bir hata payıyla kontrol etmek;
3. kısmi toplamları her sayıyı aşan ya da iki değer arasında sıçrayan bir serinin toplamı olmadığını ispatlamak;
4. Oresme'nin gruplamasıyla harmonik serinin toplamı olmadığını ispatlamak;
5. terimlerin büyüklüğünü ve bilinen bir seriyle karşılaştırmayı kullanarak bir serinin toplamı olup olmadığına karar vermek.

## Başlamadan önce

Bölüm 1'den [[number-sequence|diziyi]], [[sequence-term|terimlerini]], [[increasing-sequence|artan diziyi]] ve bir sayıya yaklaşan terimler fikrini bilmeniz gerekir. Bölüm 3'ten [[sum-of-first-terms|ilk $n$ terimin toplamını]] bilmeniz gerekir. Bölüm 4'ten [[geometric-sequence|geometrik diziyi]] ve [[common-ratio|ortak oranını]], Bölüm 5'ten de @thm:gsm-sum teoremindeki [[geometric-sum|geometrik seriyi]] bilmeniz gerekir. Bölüm 6'dan [[sigma-notation|toplam sembolünü]] ve [[telescoping-sum|teleskopik toplamı]], Bölüm 8'den de [[mathematical-induction|tümevarımla ispatı]] bilmeniz gerekir. S10'dan uzaklık olarak [[absolute-value-as-distance|mutlak değeri]], S18'den de [[number-e|$e$ sayısını]] ve [[natural-log|doğal logaritmayı]] bilmeniz gerekir.
