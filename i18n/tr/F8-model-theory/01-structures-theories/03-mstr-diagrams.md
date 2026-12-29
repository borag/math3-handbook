---
title: Diyagramlar
source: content/F8-model-theory/01-structures-theories/03-mstr-diagrams.md
source_hash: "79c08eb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir grubun toplama tablosu, tablonun her hücresi için bir tane olmak üzere, sonlu bir denklem listesidir. Elemanlarına ad verilince her yapının böyle bir listesi olur. Bu kısım biri kısa, biri eksiksiz iki listeyi karşılaştırır ve her listenin bir modelinin neye benzediğini bulur.

## İki cümle listesi

Bir *atomik cümle*, $c_1 + c_2 = c_0$ ya da $c_1 < c_2$ gibi, değişkeni olmayan bir atomik formüldür.

::: definition def:mstr-diagrams (Diyagramlar)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı olsun.

1. $\mathcal{L}(M)$'nin, $\mathfrak{M}_M$ içinde doğru olan bütün atomik cümlelerinin ve atomik cümlelerinin değillemelerinin kümesine $\mathfrak{M}$'nin $\operatorname{Diag}(\mathfrak{M})$ **atomik diyagram**ı (atomic diagram) denir.
2. $\mathcal{L}(M)$'nin, $\mathfrak{M}_M$ içinde doğru olan bütün cümlelerinin $\operatorname{Th}(\mathfrak{M}_M)$ kümesine $\mathfrak{M}$'nin $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{M})$ **elemanter diyagram**ı (elementary diagram) denir.
:::

Eşitlik mantıksal bir semboldür, bu yüzden $c_a = c_b$ bir atomik cümledir. $a \neq b$ için atomik diyagram $\neg (c_a = c_b)$ cümlesini içerir.

::: example ex:mstr-cyclic-three (Üç elemanlı grup)
$\mathfrak{M} = (\mathbb{Z}/3, +)$ olsun; elemanları $0, 1, 2$'dir. @fig:mstr-diagram tabloyu ve cümleleri gösterir. Dokuz hücre dokuz denklem verir, örneğin $c_1 + c_2 = c_0$. Farklı elemanlardan oluşan üç ikili $c_0 \neq c_1$, $c_0 \neq c_2$ ve $c_1 \neq c_2$ eşitsizliklerini verir. Bu on iki cümle, atomik diyagramın bütün öbür cümlelerine karar verir. Gerçekten de dokuz denklemle, değişkensiz her terim $c_0, c_1, c_2$ sabitlerinden birine eşittir. O zaman iki terim arasındaki bir denklemin doğru mu yanlış mı olduğunu eşitsizlikler belirler. Örneğin $(c_1 + c_1) + c_2 = c_1$, $c_1 + c_1 = c_2$ ve $c_2 + c_2 = c_1$'den çıkar.
:::

::: figure fig:mstr-diagram {fig=f8-mstr-diagram width=0.95}
Solda: üç elemanlı grubun toplama tablosu. Sağda: tablonun verdiği dokuz denklem ve farklı elemanlar arasındaki üç eşitsizlik. Atomik diyagram, daha uzun terimlerle yazılan sonsuz sayıda cümle daha içerir ve bunların hepsi bu on ikisinden çıkar.
:::

Bu on iki cümlenin modelleri nelerdir? Mertebesi 3 olan bir eleman içeren her grup bir model verir. Ama cümleler yalnızca üç elemandan söz eder. Evreni on elemanlı olan ve işlemi, elemanların üçünde tabloya uyup başka yerlerde herhangi değerler alan bir yapı da bir modeldir. Bunun bir grup olması gerekmez. Elemanter diyagram çok daha güçlüdür. Grup aksiyomlarını da, “tam olarak üç eleman vardır” cümlesini de içerir. Demek ki modellerinin üç elemanı vardır ve bunlar $\mathbb{Z}/3$'ün kopyalarıdır.

## Bir diyagramın modelleri

$\mathfrak{M}$'nin $\mathfrak{N}$ içine bir *gömmesi*, $\mathfrak{M}$'den $\mathfrak{N}$'nin bir alt yapısı üzerine bir izomorfizmadır. Bir elemanter gömme bir gömmedir: tanımı $x = y$, $R(x)$, $f(x) = y$ ve $c = y$ formüllerine uygulayın.

::: proposition prop:mstr-diagram (Diyagramların modelleri)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı olsun. $\mathfrak{N}'$ bir $\mathcal{L}(M)$-yapısı, $\mathfrak{N}$ onun $\mathcal{L}$'ye indirgemesi olsun ve $h \colon M \to N$, $a$'yı $c_a$'nın $\mathfrak{N}'$ içindeki değerine götürsün.

1. $\mathfrak{N}'$, ancak ve ancak $h$ $\mathfrak{M}$'nin $\mathfrak{N}$ içine bir gömmesi ise $\operatorname{Diag}(\mathfrak{M})$'nin bir modelidir.
2. $\mathfrak{N}'$, ancak ve ancak $h$ $\mathfrak{M}$'nin $\mathfrak{N}$ içine bir elemanter gömmesi ise $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{M})$'nin bir modelidir.
3. $h$ bir gömme olsun. O zaman $\mathfrak{M}$'nin bir $\mathfrak{N}^*$ genişlemesi ve bütün $a \in M$ için $k(h(a)) = a$ olan bir $k \colon \mathfrak{N} \to \mathfrak{N}^*$ izomorfizması vardır. $h$ elemanter ise $\mathfrak{M} \preccurlyeq \mathfrak{N}^*$ olur.
:::

::: proof
Her $\varphi(x)$ $\mathcal{L}$-formülü ve $M$ içindeki her $a$ sıralısı için @thm:fol-substitution şunu verir:
$$ \mathfrak{N}' \models \varphi(c_a) \iff \mathfrak{N} \models \varphi(h(a)) . $$

Buna adlar kuralı diyelim.

*Madde 2.* $\mathcal{L}(M)$'nin her cümlesi, bir $\varphi$ $\mathcal{L}$-formülü için $\varphi(c_a)$ biçimindedir. Elemanter diyagram, $\mathfrak{M} \models \varphi(a)$ ise $\varphi(c_a)$'yı, değilse $\neg \varphi(c_a)$'yı içerir. Demek ki adlar kuralı gereğince $\mathfrak{N}'$, ancak ve ancak bütün $\varphi$ ve $a$ için $\mathfrak{M} \models \varphi(a)$ ile $\mathfrak{N} \models \varphi(h(a))$ denk ise onun bir modelidir.

*Madde 1.* Aynı biçimde $\mathfrak{N}'$, ancak ve ancak bu denklik bütün atomik $\varphi$ için geçerliyse atomik diyagramın bir modelidir. $h$ bir gömmeyse, @prop:fol-substructure-qf ve @thm:fol-isomorphism-invariance gereğince denklik atomik $\varphi$ için geçerlidir. Tersine, denklik atomik $\varphi$ için geçerli olsun. $x = y$ formülü $h$'nin birebir olduğunu gösterir. $f(x) = y$ formülü her $f$ fonksiyon sembolü için $h(f(a)) = f(h(a))$ olduğunu, $c = y$ formülü de $h$'nin her $c$ sabitinin değerini yine $c$'nin değerine gönderdiğini gösterir. Demek ki $h(M)$, $\mathfrak{N}$'nin bir alt yapısının evrenidir. $R(x)$ formülleri $h$'nin her bağıntıyı iki yönde koruduğunu gösterir. Demek ki $h$ bu alt yapı üzerine bir izomorfizmadır.

*Madde 3.* $M$'yi içeren bir $N^*$ kümesi ve $a \in M$ için $k(h(a)) = a$ olan bir $k \colon N \to N^*$ birebir örten dönüşümü seçin. Örneğin $N^*$, $M$ ile $N \setminus h(M)$'nin $M$'den ayrık bir kopyasının birleşimi olsun. Her sembole $N^*$ üzerinde, $k$'yi bir izomorfizma yapan anlamı verin. O zaman $M$'nin $N^*$ içine içerme dönüşümü $k \circ h$'dir. Bu bir gömmedir ve $h$ elemanter ise elemanterdir.
:::

Madde 2, @lem:lsk-diagram lemmasını içerir. Madde 3 “izomorfizma farkıyla” sözünün anlamıdır. Elemanter diyagramın bir modeli $M$'nin kendisini içermez, ama bir kopyasını içerir; yeniden adlandırmadan sonra bu kopya $M$'dir.

::: example ex:mstr-diagram-order (Bir sıralamanın iki diyagramı)
$(\mathbb{Z}, <)$'nin atomik diyagramı, herhangi iki tam sayı için hangisinin daha küçük olduğunu söyler. $c_a$'nın değeri $a$ olduğunda $(\mathbb{Q}, <)$ sıralaması onun bir modelidir, çünkü içerme dönüşümü bir gömmedir. Elemanter diyagramın bir modeli ise değildir, çünkü o diyagram @ex:mstr-even-integers örneğindeki formülle yazılan $\nu(c_0, c_1)$ cümlesini içerir.
:::

Demek ki atomik diyagram genişlemeler, elemanter diyagram ise elemanter genişlemeler üretir. Belli bir özelliği olan bir genişleme bulmak için bir diyagrama cümleler ekler ve hepsinin bir modelini ararız.

::: check chk:mstr-diagrams
1. $0 < 1$ olan iki elemanlı sıralamayı alın. $c_i < c_j$, $c_i = c_j$ biçimindeki cümlelerden ve bunların değillemelerinden hangileri onun atomik diyagramındadır?
2. $\mathfrak{M}$ sonlu olsun. $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{M})$'nin modelleri nelerdir?
3. $\mathbb{Q}$ cisminin hangi diyagramının bir modeli $\mathbb{R}$ cismidir?
:::
