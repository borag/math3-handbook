---
title: Açı çiftleri
source: content/S12-geometry-and-transformations/01-angles-and-parallels/01-apl-angle-pairs.md
source_hash: "f15664a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir açının bir köşesi ve iki kolu vardır. Köşe $B$ ve kollar $A$ ile $C$ noktalarından geçiyorsa açıyı $\angle ABC$ diye yazarız. Köşenin harfi her zaman ortadadır. Yani $\angle ABC$ ile $\angle CBA$ aynı açıdır ama $\angle BAC$, köşesi $A$ olan bir açıdır. $\angle ABC$ yazımını açının ölçüsü için de kullanırız, örneğin $\angle ABC = 65^\circ$. Bir açının içindeki $x$ gibi küçük bir harf, açının derece cinsinden ölçüsüdür.

## S7'den iki bilgi

S7'de açıları ölçtünüz ve iki bilgi buldunuz. Bunları her kısımda kullanırız.

- Bir doğru üzerinde, bir noktadaki açıların toplamı $180^\circ$'dir (@prop:prot-on-a-line).
- Bir noktanın çevresindeki açıların toplamı $360^\circ$'dir (@prop:prot-around-point).

Doğru açı yarım dönüştür, tam dönüş de iki yarım dönüştür.

## Bütünler ve tümler açılar

Birlikte doğru açı oluşturan iki açının bir adı vardır. Açılar bir kolu paylaşabilir ya da farklı yerlerde olabilir.

::: definition def:apl-supplementary (Bütünler açılar)
Ölçülerinin toplamı $180^\circ$ olan iki açıya **bütünler açılar** denir. Her biri ötekinin bütünleridir.
:::

::: definition def:apl-complementary (Tümler açılar)
Ölçülerinin toplamı $90^\circ$ olan iki açıya **tümler açılar** denir. Her biri ötekinin tümleridir.
:::

@fig:apl-pairs üç çifti gösteriyor. (a)'da iki açı bir kolu paylaşır ve öteki kolları bir doğru oluşturur, bu yüzden S7'nin ilk bilgisine göre bütünlerdir. (b)'de $120^\circ$ ve $60^\circ$'lik açılar farklı yerlerdedir ama onlar da bütünlerdir, çünkü $120 + 60 = 180$. (c)'de bir ışın bir dik açıyı $35^\circ$ ve $55^\circ$'ye ayırır, bunlar tümler iki açıdır.

::: figure fig:apl-pairs {fig=s12-apl-pairs width=0.95}
(a) Bir doğru üzerindeki iki açı: $50^\circ$ ve $130^\circ$ bütünlerdir. (b) Farklı yerlerdeki bütünler açılar. (c) $35^\circ$ ve $55^\circ$ bir dik açıyı doldurur, bu yüzden tümlerdir.
:::

Bir açının bütünlerini bulmak için açının ölçüsünü $180^\circ$'den çıkarın. $70^\circ$'lik açının bütünleri $180^\circ - 70^\circ = 110^\circ$'dir. Tümlerini bulmak için açının ölçüsünü $90^\circ$'den çıkarın. $70^\circ$'lik açının tümleri $20^\circ$'dir.

::: pitfall pit:apl-no-complement (Her açının tümleri yoktur)
$120^\circ$'lik açının tümleri $90^\circ - 120^\circ = -30^\circ$ olurdu. Bir açının ölçüsü negatif olmaz, bu yüzden $120^\circ$'lik bir açının tümleri yoktur. Yalnızca $90^\circ$'den küçük bir açının tümleri vardır. Aynı biçimde yalnızca $180^\circ$'den küçük bir açının bütünleri vardır.
:::

## Bilinmeyen açılar ve denklemler

Bir açı bilinmiyorsa ölçüsüne $x$ deyin. Açılarla ilgili bir bilgi size bir denklem verir ve denklemi S11'deki adımlarla çözersiniz. Sonunda cevabı şekle geri koyun ve bilgiyi kontrol edin.

::: example ex:apl-on-a-line (Bir doğru üzerindeki bilinmeyen açı)
Bir doğrunun bir noktasından bir ışın çıkar ve doğruyla $(2x + 30)^\circ$ ve $x^\circ$'lik açılar oluşturur. İki açıyı da bulun.

İki açı bir doğru üzerindedir, bu yüzden bütünlerdir:
$$(2x + 30) + x = 180.$$
O zaman $3x + 30 = 180$. İki taraftan $30$ çıkarın: $3x = 150$. İki tarafı $\frac{1}{3}$ ile çarpın: $x = 50$. Açılar $2 \cdot 50 + 30 = 130$ derece ve $50$ derecedir. Kontrol: $130 + 50 = 180$.
:::

::: example ex:apl-round-point (Bir noktanın çevresindeki bilinmeyen açılar)
Bir noktadan çıkan dört ışın $x^\circ$, $(x + 20)^\circ$, $2x^\circ$ ve $100^\circ$'lik açıları oluşturur. $x$'i bulun.

Dört açı noktanın çevresini bir kez dolaşır, bu yüzden toplamları $360^\circ$'dir:
$$x + (x + 20) + 2x + 100 = 360.$$
Benzer terimleri toplayın: $4x + 120 = 360$. O zaman $4x = 240$ ve $x = 60$. Dört açı $60^\circ$, $80^\circ$, $120^\circ$ ve $100^\circ$'dir. Kontrol: $60 + 80 + 120 + 100 = 360$.
:::

Her örnekteki denklem şeklin görünüşünden değil, bir bilgiden gelir.

::: check chk:apl-pairs
1. $34^\circ$'lik açının bütünlerini ve tümlerini bulun.
2. $95^\circ$ ve $85^\circ$'lik açılar bütünler midir? Bir kolu paylaşmak zorunda mıdırlar?
3. Bir doğru üzerindeki iki açı $x^\circ$ ve $(3x - 20)^\circ$'dir. İki açıyı da bulun.
4. Bir açı, bütünlerinden $30^\circ$ büyüktür. Açıyı bulun.
:::
