---
title: Sıralaması olan gruplar
source: content/F8-model-theory/02-compactness-uses/03-cpct-ordered-groups.md
source_hash: "1f4df621"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Toplama, tam sayıların sıralamasına uyar: $x < y$ olmasından $u + x < u + y$ çıkar. Hangi grupların böyle bir sıralaması vardır? Kompaktlık bu soruyu sonlu üreteçli alt gruplara indirger.

## Sıralamalar ve pozitif elemanlar

::: definition def:cpct-orderable-group (Sıralanabilir grup)
Bir $G$ grubu üzerindeki bir $<$ doğrusal sıralaması için $x < y$ olması bütün $x, y, u, v \in G$ için $uxv < uyv$ olmasını gerektiriyorsa sıralama *değişmezdir*. Değişmez bir doğrusal sıralaması olan bir gruba **sıralanabilir grup** (orderable group) denir.
:::

Demek ki soldan ve sağdan çarpma sıralamayı korumalıdır. Değişmeli bir grup için iki koşul aynıdır. Değişmez bir sıralama, $1$'den büyük elemanlar biliniyorsa bilinir, çünkü $x < y$ ile $1 < x^{-1}y$ aynıdır.

::: lemma lem:cpct-cone (Pozitif elemanlar)
$< \; \mapsto P = \{x \in G : 1 < x\}$ dönüşümü, $G$ üzerindeki değişmez doğrusal sıralamalar ile $G$'nin şu özellikleri taşıyan $P$ alt kümeleri arasında birebir örten bir dönüşümdür:

1. $x, y \in P$ ise $xy \in P$;
2. her $x \in G$ için $x \in P$, $x = 1$, $x^{-1} \in P$ ifadelerinden tam olarak biri doğrudur;
3. $x \in P$ ve $g \in G$ ise $g^{-1}xg \in P$.
:::

::: proof
$<$ değişmez olsun. $1 < x$ ve $1 < y$ olmasından $1 < x = x \cdot 1 < xy$ çıkar. $x < 1$'i $x^{-1}$ ile çarpmak $1 < x^{-1}$ verir, tersi de geçerlidir; demek ki 2 sağlanır. $1 < x$'i soldan $g^{-1}$ ve sağdan $g$ ile çarpmak 3'ü verir. Tersine, $P$ bu üç özelliği taşısın ve $x < y$, $x^{-1}y \in P$ anlamına gelsin. Özellik 2, farklı iki elemanın tam olarak bir biçimde karşılaştırılabilir olduğunu söyler. Özellik 1 geçişliliği verir, çünkü $x^{-1}z = (x^{-1}y)(y^{-1}z)$. Değişmezlik için: $(uxv)^{-1}(uyv) = v^{-1}(x^{-1}y)v$, 3 gereğince $P$ içindedir. İki kurma birbirinin tersidir.
:::

::: example ex:cpct-orders-z2 ($\mathbb{Z}^2$ üzerinde iki çeşit sıralama)

1. *Sözlük sıralamasında* birinci koordinat karar verir; birinci koordinatlar eşitse ikincisi karar verir. Burada $P$, $m > 0$ olan $(m, n)$ ikililerinden ve $n > 0$ olan $(0, n)$ ikililerinden oluşur. $(0, 1)$'in bütün katları $(1, 0)$'dan küçüktür.
2. $\alpha$ irrasyonel bir sayı olsun ve $P$, $m \alpha + n > 0$ olan ikililerin kümesi olsun. $m \alpha + n = 0$ ise $m = n = 0$ olur, çünkü $\alpha$ irrasyoneldir. Demek ki özellik 2 sağlanır. Özellik 1 de sağlanır, 3 ise grup değişmeli olduğu için sağlanır. @fig:cpct-slope $\alpha = \sqrt{2}$ için $P$'yi gösterir. Burada her pozitif $x$ ve her $y$ için $x$'in en az bir katı $y$'den büyüktür.

$\mathbb{Z}^2$'nin bir otomorfizması bir sıralamayı öbürüne götüremez. Birinci sıralamada, $x$'in bütün katları $y$'den küçük olacak biçimde pozitif $x, y$ elemanları vardır, ikincisinde ise yoktur.
:::

::: figure fig:cpct-slope {fig=f8-cpct-slope width=0.7}
$\mathbb{Z}^2$'nin orijin yakınındaki noktaları. Dolu noktalar, $m\sqrt{2} + n > 0$ olan pozitif $(m, n)$ elemanlarıdır. Orijinden geçen doğrunun bir yanındadırlar ve doğru $\mathbb{Z}^2$'nin başka hiçbir noktasını içermez. $(2, -3)$ ve $(-2, 3)$ noktaları doğruya yakındır, ama üzerinde değildir. Resim, sonsuz grubun 63 noktasını gösterir.
:::

Sıralanabilir bir grup *burulmasızdır*: yalnızca $1$'in mertebesi sonludur. Gerçekten de $1 < x$ ise $1 < x < x^2 < x^3 < \cdots$ olur, dolayısıyla $n \geq 1$ olan hiçbir $x^n$ kuvveti $1$ değildir. $x < 1$ ise $x^{-1}$'i kullanın. Sıralanabilir bir grubun bir alt grubu, aynı sıralamanın alt gruba kısıtlanmasıyla, sıralanabilirdir.

## Sonlu üreteçli alt gruplar yeter

::: proposition prop:cpct-order-local (Yerel bir test)
Bir $G$ grubu ancak ve ancak $G$'nin her sonlu üreteçli alt grubu sıralanabilirse sıralanabilirdir.
:::

::: proof
Bir yön yukarıda söylendi. Her sonlu üreteçli alt grup sıralanabilir olsun.

*Adım 1, yeni semboller.* Bir $\prec$ bağıntı sembolü ve her $g \in G$ için bir $c_g$ sabiti alın.

*Adım 2, cümleler.* $\Sigma$; $\prec$ için doğrusal sıralama aksiyomlarını, $g \neq h$ için $c_g \neq c_h$ cümlelerini ve şu cümleleri içersin:
$$ c_g \prec c_h \to c_{ugv} \prec c_{uhv} \qquad \text{şu elemanların hepsi için: } g, h, u, v \in G . $$

*Adım 3, sonlu bir parça.* $g, h, u, v$'nin sonlu sayıda seçimi için cümleler içerir. $H$, bu elemanların ürettiği alt grup olsun. $H$ sonlu üreteçlidir ve $ugv$ ile $uhv$ çarpımlarını da içerir.

*Adım 4, sonlu parçanın bir modeli.* $H$'yi değişmez bir sıralamayla alın. $g \in H$ için $c_g$'nin değeri $g$, öbürlerininki herhangi bir değer olsun. Sonlu parça doğrudur.

Kompaktlık gereğince $\Sigma$'nın bir $\mathfrak{M}$ modeli vardır. $g, h \in G$ için, $\mathfrak{M} \models c_g \prec c_h$ ise $g < h$ olsun. @thm:cpct-order-extension ispatındaki gibi bu, $G$ üzerinde bir doğrusal sıralamadır ve son cümleler onu değişmez kılar.
:::

::: theorem thm:cpct-levi (Levi)
Değişmeli bir grup ancak ve ancak burulmasızsa sıralanabilirdir.
:::

::: proof
Her sıralanabilir grup burulmasızdır. $G$ değişmeli ve burulmasız olsun. @prop:cpct-order-local gereğince sonlu üreteçli bir $H$ alt grubunu sıralamak yeter. @cor:fab-torsion-free gereğince $H$, bir $n$ için $\mathbb{Z}^n$'ye izomorftur. $P$, $\mathbb{Z}^n$'nin $0$ olmayan ve $0$'dan farklı ilk koordinatı pozitif olan elemanlarının kümesi olsun. Bu, sözlük sıralamasıdır. $P$'nin iki elemanının toplamı $P$ içindedir: ikisinden en az birinin $0$ olmadığı ilk yere bakın. @lem:cpct-cone lemmasının 2. özelliği sağlanır, çünkü $x$ ile $-x$'in koordinatları ters işaretlidir; 3. özellik de grup değişmeli olduğu için sağlanır.
:::

Örneğin $\mathbb{C}$'nin toplamsal grubu sıralanabilirdir, $\mathbb{Q}$ üzerindeki her vektör uzayı da öyledir. Ama $\mathbb{C}$ cisminin iki işlemin de uyduğu bir sıralaması yoktur, çünkü $-1$ bir karedir.

## Sıralaması olmayan burulmasız bir grup

Değişmeli olmayan gruplar için “burulmasız” olmak yetmez. Şu grubu alalım:
$$ K = \langle a, b : a^{-1} b a = b^{-1} \rangle . $$

::: example ex:cpct-klein ($a^{-1}ba = b^{-1}$ olan grup)
*Bir model.* $\mathbb{Z}^2$ üzerinde şu çarpımı tanımlayın:
$$ (m, n) \cdot (p, q) = (m + p, \; (-1)^p n + q) . $$
Bu çarpım birleşmelidir: $(m, n)$, $(p, q)$, $(r, s)$'yi çarpmanın iki yolu da $(m + p + r, \; (-1)^{p + r} n + (-1)^r q + s)$ verir. Birim eleman $(0, 0)$'dır, $(m, n)$'nin tersi de $(-m, -(-1)^m n)$'dir. Demek ki bir $W$ grubumuz var. $a' = (1, 0)$ ve $b' = (0, 1)$ ile şunu elde ederiz:
$$ a'^{-1} b' a' = (-1, 1) \cdot (1, 0) = (0, -1) = b'^{-1} . $$

*Model $K$'dir.* @thm:pres-dyck gereğince $K$'den $W$'ye $a \mapsto a'$ ve $b \mapsto b'$ olan bir homomorfizma vardır. $K$ içinde bağıntı $b a = a b^{-1}$ ve ayrıca $b a^{-1} = a^{-1} b^{-1}$ verir; bunlardan da $b^{-1} a = a b$ ve $b^{-1} a^{-1} = a^{-1} b$ çıkar. Demek ki bütün $a^{\pm 1}$ harflerini sola taşıyabiliriz ve $K$'nin her elemanı $a^m b^n$ biçimindedir. Görüntüsü $a'^m b'^n = (m, n)$'dir. Farklı ikililerin görüntüleri farklıdır, dolayısıyla homomorfizma bir izomorfizmadır.

*$K$ burulmasızdır.* $(m, n)^k$'nin birinci koordinatı $km$'dir. $m \neq 0$ için, $k \geq 1$ ise bu $0$ değildir. $m = 0$ için kuvvet $(0, kn)$'dir ve bu yalnızca $n = 0$ ise $(0, 0)$'dır.

*$K$ sıralanabilir değildir.* $<$'nin değişmez bir sıralama olduğunu varsayalım. $b \neq 1$'dir. $1 < b$ ise $1 < a^{-1} b a = b^{-1}$, dolayısıyla $b < 1$ olur; bu bir çelişkidir. $b < 1$ ise aynı adım $b^{-1} < 1$, dolayısıyla $1 < b$ verir; bu da bir çelişkidir.
:::

Son parçanın ispatı çarpmanın iki yanına da ihtiyaç duyar. $K$ üzerinde yalnızca soldan çarpmanın koruduğu bir sıralama vardır (@exr:cpct-left-order). Serbest gruplar için @exr:cpct-free-orderable alıştırmasına bakın.

::: check chk:cpct-ordered-groups

1. $\mathbb{Z} \times \mathbb{Z}/2$ sıralanabilir midir?
2. $\mathbb{Z}$'nin kaç değişmez sıralaması vardır?
3. $n > 0$ ise ya da $n = 0$ ve $m > 0$ ise $(m, n) > 0$ olan sıralamada $\mathbb{Z}^2$'nin pozitif elemanları hangileridir? @fig:cpct-slope içindeki doğru burada var mıdır?
:::
