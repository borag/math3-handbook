---
title: Paralel doğrular üzerindeki açılar
source: content/S12-geometry-and-transformations/01-angles-and-parallels/04-apl-parallel-angles.md
source_hash: "5b228370"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7'de bir düz sayfadaki iki doğru, ne kadar uzağa çizersek çizelim hiç kesişmiyorsa paraleldi (@fig:pla-meet-or-not). Şimdi bu cümleyi kesin hâle getiriyoruz, sonra iki paralel doğruyu kesen bir kesenin sekiz açısını buluyoruz.

## Paralel doğrular

::: definition def:apl-parallel (Paralel doğrular)
$l$ ve $m$ iki farklı doğruysa ve ortak hiçbir noktaları yoksa bu iki doğru paraleldir. Bunu $l \parallel m$ diye yazarız.
:::

Tanım iki farklı doğru ister. Bir doğrunun bütün noktaları kendisiyle ortaktır, bu yüzden bir doğru kendisine paralel değildir. İki farklı noktadan yalnızca bir doğru geçer, bu yüzden iki farklı doğru ya tam olarak bir noktada kesişir ya da paraleldir. $l \parallel m$ ise $m \parallel l$ olur.

Bir şekilde paralel doğrular küçük ok uçlarıyla gösterilir. İkinci bir paralel doğru çiftinin her doğrusuna iki ok ucu konur.

## Temel bilgi

S7'de paralel doğruları gönye ve cetvelle çizmiştiniz. @fig:apl-slide yöntemi yeniden gösteriyor. Gönye cetvel boyunca kayar ve dönmez. Bu yüzden kenarı, iki konumda da cetvelle aynı açıyı yapar ve kenar boyunca çizilen iki doğru paraleldir. Cetvel, iki doğrunun kesenidir ve eşit olan iki açı yöndeş açılardır.

::: figure fig:apl-slide {fig=s12-apl-slide width=0.75}
Gönye cetvel boyunca dönmeden kayar. Kenarı iki konumda da cetvelle $60^\circ$ yapar ve kenar boyunca çizilen iki doğru paraleldir.
:::

Bu kayma, her paralel doğru çifti için geçerli bir bilgiyi düşündürür. Onu ispatsız kabul ederiz.

::: proposition prop:apl-corresponding (Paralel doğruların temel bilgisi)
Bir kesen iki paralel doğruyu kestiğinde yöndeş açılar eşittir.
:::

Neden ispat yok? Şimdiye kadarki bilgilerimizin hiçbiri hiç kesişmeyen doğrulardan söz etmez, bu yüzden paralel doğrular hakkındaki ilk bilgi dışarıdan gelmek zorundadır. Öklid yaklaşık 2300 yıl önce aynı sorunla karşılaştı ve bu türden bir bilgiyi beşinci postülatı olarak aldı [@joyce1996c]. Postülat, başta ispatsız kabul ettiğimiz bir bilgidir. S16 Öklid Geometrisi aynı sonuçları tam bir aksiyom listesinden yeniden kurar. Bundan sonra paralel doğrular hakkındaki her bilgi temel bilgiden ispatlanır.

## İç ters açılar ve karşı durumlu açılar

::: theorem thm:apl-alternate (Paralel doğrularda iç ters açılar)
Bir kesen iki paralel doğruyu kestiğinde iç ters açılar eşittir.
:::

::: proof
$t$ keseni $l$ ve $m$ paralel doğrularını $A$ ve $B$ noktalarında kessin ve $x$, @fig:apl-proofs (a)'daki gibi $B$ noktasında doğruların arasında kalan bir açı olsun. $A$ noktasında aynı konumdaki açı $x$'in yöndeşidir, bu yüzden temel bilgiye göre $x$'tir. Ona ters olan, $A$ noktasındaki açı da @thm:apl-vertically-opposite gereği $x$'tir. Bu açı doğruların arasında, $t$'nin öbür tarafında durur, bu yüzden $x$'in iç ters açısıdır. Demek ki iç ters açılar eşittir. Öbür iç ters açı çifti bu ikisinin bütünleridir, bu yüzden onlar da eşittir.
:::

::: figure fig:apl-proofs {fig=s12-apl-proofs width=0.85}
(a) $B$ noktasındaki $x$ açısı $A$ noktasındaki yöndeş $x$ açısını verir ve ona ters olan açı da $x$'tir. (b) $A$ noktasında, $t$ doğrusu üzerinde $x$'in yanındaki açı $180^\circ - x$'tir ve $B$ noktasındaki $x$ ile karşı durumludur.
:::

::: theorem thm:apl-co-interior (Paralel doğrularda karşı durumlu açılar)
Bir kesen iki paralel doğruyu kestiğinde karşı durumlu açıların toplamı $180^\circ$'dir.
:::

::: proof
$x$, @fig:apl-proofs (b)'de $B$ noktasındaki açı olsun. $A$ noktasındaki yöndeş açı temel bilgiye göre $x$'tir. $A$ noktasında onun altındaki açı ile $x$ bir kolu paylaşır ve iki açı $t$ doğrusu üzerindedir, bu yüzden bu açı $180^\circ - x$'tir. Bu açı doğruların arasında, $t$'nin $x$ ile aynı tarafında durur, bu yüzden $x$ ile karşı durumludur. İki karşı durumlu açının toplamı $(180^\circ - x) + x = 180^\circ$'dir. Öbür karşı durumlu açı çifti de aynıdır: $B$ noktasında $180^\circ - x$, $A$ noktasında $x$.
:::

## Bir açıdan sekizinin hepsi

İki paralel doğru üzerinde, bir kesenin sekiz açısının yalnızca iki farklı ölçüsü vardır. Dördü $x$, dördü $180^\circ - x$'tir.

::: example ex:apl-opening-solved (İkinci kesişimdeki açı)
@fig:apl-opening içinde Göl Sokak ile Nehir Sokak paraleldir ve $A$ noktasındaki $1$ açısı $65^\circ$'dir. Sekiz açıyı, her biri için bir gerekçeyle bulun.

$A$ noktasında: $3$ açısı $1$ açısına ters olduğu için $65^\circ$'dir. $2$ ve $4$ açıları $65^\circ$'lik açının bütünleridir, bu yüzden $115^\circ$'dir. $B$ noktasında: her açı, temel bilgiye göre $A$ noktasında aynı konumdaki açıya yöndeştir. Bu yüzden $5$ ve $7$ açıları $65^\circ$, $6$ ve $8$ açıları $115^\circ$'dir. $B$ noktasındaki soru işareti $6$ açısı üzerindedir, bu yüzden $115^\circ$'dir. Mai evde kalabilir.
:::

::: example ex:apl-parallel-equations (Paralel doğrularda denklemler)
Bir kesen iki paralel doğruyu kesiyor. Her durumda $x$'i bulun.

(a) İki yöndeş açı $(2x + 15)^\circ$ ve $(3x - 20)^\circ$'dir. Temel bilgiye göre eşittirler: $2x + 15 = 3x - 20$. İki taraftan $2x$ çıkarın ve $20$ ekleyin: $35 = x$. İki açı da $85^\circ$'dir.

(b) İki karşı durumlu açı $(x + 40)^\circ$ ve $(2x + 20)^\circ$'dir. @thm:apl-co-interior gereği toplamları $180^\circ$'dir: $(x + 40) + (2x + 20) = 180$. O zaman $3x + 60 = 180$, $3x = 120$ ve $x = 40$ olur. Açılar $80^\circ$ ve $100^\circ$'dir.
:::

::: pitfall pit:apl-co-interior-equal (Karşı durumlu açılar eşit değildir)
@ex:apl-parallel-equations (b)'de bir öğrenci $x + 40 = 2x + 20$ yazıp $x = 20$ buluyor. O zaman iki açı da $60^\circ$ olur ve toplamları $180^\circ$ değil, $120^\circ$ olur. Karşı durumlu açılar yalnızca ikisi de dik açı olduğunda eşittir. Önce çifti adlandırın, sonra bilgiyi seçin: yöndeş ve iç ters açılar için eşitlik, karşı durumlu açılar için $180^\circ$'lik toplam.
:::

::: check chk:apl-parallel-angles
1. Bir kesen iki paralel doğruyu kesiyor ve sekiz açıdan biri $112^\circ$. Öbür yedi açının ölçüleri kaçtır?
2. Paralel doğrular üzerindeki iki iç ters açı $(5x - 12)^\circ$ ve $(3x + 20)^\circ$'dir. $x$'i ve açıyı bulun.
3. Paralel doğrular üzerindeki iki karşı durumlu açı $x^\circ$ ve $(x + 30)^\circ$'dir. İki açıyı da bulun.
4. Eren, temel bilginin @thm:apl-alternate ile verilen teoremden de çıktığını söylüyor. Nasıl olduğunu gösterin: paralel doğrular üzerindeki yöndeş açıların eşit olduğunu @thm:apl-alternate ve @thm:apl-vertically-opposite kullanarak ispatlayın.
:::
