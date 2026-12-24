---
title: Her parçayı yeniden kesin
source: content/S5-fractions/03-equivalent/02-multiply-top-and-bottom.md
source_hash: "b756799c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Verilen bir kesre denk kesirleri çizim yapmadan nasıl bulabiliriz? @fig:equiv-cut-again içindeki resme bakın. Üstteki şerit $\frac{3}{4}$'ü gösteriyor. Ortadaki şeritte her dörtte bir 2 eşit parçaya kesilmiş. Alttaki şeritte her dörtte bir 3 eşit parçaya kesilmiş.

::: figure fig:equiv-cut-again {fig=s5-equiv-cut-again width=0.95}
Aynı uzunlukta üç şerit. Üstteki şerit $\frac{3}{4}$'ü gösterir. Ortadaki şeritte her dörtte bir 2 parçaya kesilmiştir, bu yüzden $\frac{6}{8}$'yı gösterir. Alttaki şeritte her dörtte bir 3 parçaya kesilmiştir, bu yüzden $\frac{9}{12}$'u gösterir. Kalın çizgiler dörtte birlerin kesim yerleridir.
:::

Boyalı kısım değişmez. Onu yalnızca daha küçük parçalara kestik. Her dörtte bir 2 parçaya kesildiğinde:

- bütünde $4 \times 2 = 8$ parça olur, yani payda 2 ile çarpılır;
- boyalı kısımda $3 \times 2 = 6$ parça olur, yani pay 2 ile çarpılır.

Böylece $\frac{3}{4} = \frac{6}{8}$ olur. Aynı şekilde her dörtte bir 3 parçaya kesildiğinde $\frac{3 \times 3}{4 \times 3} = \frac{9}{12}$ elde ederiz.

::: proposition prop:equiv-multiply (Payı ve paydayı aynı sayıyla çarpın)
Bir kesrin payını ve paydasını 0 olmayan aynı doğal sayıyla çarparsanız denk bir kesir elde edersiniz. Buna kesri “genişletmek” denir. Örneğin $\frac{2}{3} = \frac{2 \times 4}{3 \times 4} = \frac{8}{12}$.
:::

::: proof (Neden işe yarar)
@fig:equiv-area-cut içindeki resme bakın. (a)'da bir kare 3 eşit parçaya kesilmiş ve 2 parçası boyanmıştır. Bu $\frac{2}{3}$ eder. (b)'de 3 parçanın her birini 4 eşit parçaya kesiyoruz. Artık karede $3 \times 4 = 12$ eşit parça vardır ve boyalı kısımda bunlardan $2 \times 4 = 8$ tanesi bulunur. Boyalı kısım öncekiyle aynıdır, çünkü kesmek hiçbir şey eklemez ya da almaz. Bu yüzden $\frac{2}{3} = \frac{8}{12}$ olur. Kesimler her kesir için aynı biçimde işler. Her parça $k$ eşit parçaya kesildiğinde, tüm parçaların sayısı da boyalı parçaların sayısı da $k$ ile çarpılır.
:::

::: figure fig:equiv-area-cut {fig=s5-equiv-area-cut width=0.85}
(a) 3 eşit parçaya kesilmiş ve 2 parçası boyalı bir kare: $\frac{2}{3}$. (b) Aynı kare, her parçası 4 eşit parçaya kesilmiş. Aynı kısım boyalıdır ve bu, 12 parçanın 8'idir: $\frac{8}{12}$.
:::

::: example ex:equiv-family (Bir kesir ailesi)
$\frac{2}{5}$ kesrine denk dört kesir bulun. Payı ve paydayı 2 ile, 3 ile, 4 ile ve 5 ile çarpın:
$$\frac{2}{5} = \frac{4}{10} = \frac{6}{15} = \frac{8}{20} = \frac{10}{25}.$$
:::

::: example ex:equiv-missing (Eksik sayıyı bulun)
Kutuyu doldurun: $\frac{3}{4} = \frac{\square}{20}$. Payda 4, 20 oldu. Şunu sorun: 4 çarpı kaç 20 eder? 5 eder, çünkü $4 \times 5 = 20$. O hâlde payı da 5 ile çarparız: $3 \times 5 = 15$. Cevap $\frac{3}{4} = \frac{15}{20}$ olur.
:::

::: pitfall pit:equiv-add-same (Aynı sayıyı eklemeyin)
Canan, $\frac{1}{2}$ kesrinin payına ve paydasına 1 ekliyor ve $\frac{2}{3}$ buluyor. Ama $\frac{2}{3}$, $\frac{1}{2}$ kesrinden büyüktür. Üçte birlere bölünmüş bir doğruya bakın: $\frac{2}{3}$ ortanın sağındadır. Aynı sayıyı eklemek miktarı korumaz. Aynı sayıyla çarpmak korur, çünkü bu, her parçayı eşit parçalara kesmekle aynı şeydir.
:::

::: check chk:equiv-multiply
1. $\frac{1}{3}$ kesrinin payını ve paydasını 5 ile çarpın. Hangi kesri elde edersiniz?
2. Kutuyu doldurun: $\frac{2}{7} = \frac{\square}{21}$.
3. $\frac{3}{5} = \frac{4}{6}$ midir? Açıklayın.
:::
