---
title: Alıştırmalar
source: content/F8-model-theory/02-compactness-uses/exercises.md
source_hash: "a1e8a95b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cpct-coprime {level=1}
Farklı iki pozitif tam sayıyı, ortak bir asal çarpanları yoksa birleştirin.

1. Bütün ikilileri birleştirilmiş sonsuz bir küme bulun. Çizgenin sonlu sayıda renkle bir boyaması olmadığı sonucunu çıkarın.
2. $k + 1$ renk gerektiren sonlu bir alt çizge bulun.
3. Bu türden sonsuz bir kümesi olmayan ve sonlu sayıda renkle boyaması da olmayan bir çizge bulun.
:::

::: exercise exr:cpct-five-cycle {level=1}
Köşeleri $1, \dots, 5$ olan döngüyü alın.

1. @thm:cpct-de-bruijn-erdos ispatının cümlelerini $k = 3$ için yazın. Kaç tanedir?
2. Döngünün 3 renkle kaç boyaması vardır?
3. $k = 2$ için olan cümlelerin modeli olmadığını gösterin.
:::

::: exercise exr:cpct-two-orders {level=1}
$\mathbb{Z}^2$'nin sözlük sıralamasını ve @ex:cpct-orders-z2 örneğindeki $\alpha = \sqrt{2}$ sıralamasını alın.

1. İkisi için de $(0, 0)$, $(1, -1)$, $(0, 1)$, $(1, 0)$, $(-1, 2)$'yi artan sıraya koyun.
2. İkisinden hangisinin en küçük pozitif elemanı vardır?
3. $\mathbb{Z}^2$'nin sayılamaz sayıda değişmez sıralaması olduğunu gösterin.
:::

::: exercise exr:cpct-universal-axioms {level=1}
Kısmi sıralamalar için, üçgensiz çizgeler için ve 2 renkle bir boyaması olan çizgeler için evrensel aksiyomlar verin. Üç durumun hangisinde sonlu bir liste yetmez?
:::

::: exercise exr:cpct-marriage {level=2}
Sonsuz bir $B$ kümesindeki her erkek sonlu sayıda kız tanıyor. Her $k$ için, herhangi $k$ erkek birlikte en az $k$ kız tanıyor.

1. Sonlu durumu tümevarımla ispatlayın (bu, @thm:hall teoremidir). Sonra kompaktlıkla bütün erkekleri tanıdıkları farklı kızlarla evlendirin.
2. $b_0$ bütün $g_1, g_2, \dots$ kızlarını tanısın, $i \geq 1$ için $b_i$ de yalnızca $g_i$'yi tanısın. Ne ters gider?
:::

::: exercise exr:cpct-tiles {level=2}
Bir karo, her kenarında bir renk olan bir birim karedir. Karolar döndürülmez ve birbirine değen kenarların rengi aynı olmalıdır.

1. Karolardan oluşan sonlu bir küme $n \times n$ hücrelik her kareyi kaplıyor. Düzlemi kapladığını yüklemlerle gösterin.
2. Düzlemin bir çeyreğini kaplıyor. Düzlemi kaplar mı?
3. Her kareyi kaplayan, ama düzlemi kaplamayan sonsuz bir karo kümesi bulun.
:::

::: exercise exr:cpct-tree-path {level=2}
Sonsuz bir ağacın bir kökü var ve her $n$ için yalnızca sonlu sayıda köşenin köke uzaklığı $n$. Kökten sonsuz bir yol başladığını kompaktlıkla ispatlayın. Sonsuz yolu olmayan sonsuz bir ağaç verin.
:::

::: exercise exr:cpct-free-orderable {level=2}
$n \geq 1$ için $F_n$, $n$ üreteçli serbest grup olsun. $F_1, F_2, \dots$ listesindeki bütün grupların sıralanabilir olduğunu varsayalım. Her serbest grubun sıralanabilir olduğunu gösterin.
:::

::: exercise exr:cpct-finite-degree {level=2}
Çizgelerin dilinde, modelleri tam olarak her köşesinin sonlu sayıda komşusu olan çizgeler olan hiçbir teori bulunmadığını gösterin. Sabit bir $d$ için her köşenin en çok $d$ komşusu olursa ne değişir?
:::

::: exercise exr:cpct-left-order {level=2}
$K$, elemanları $(m, n)$ olan, @ex:cpct-klein örneğindeki grup olsun. $m > 0$ ise ya da $m = 0$ ve $n > 0$ ise $P$, $(m, n)$'yi içersin. $x < y$, $x^{-1}y \in P$ anlamına gelsin. Bunun bir doğrusal sıralama olduğunu ve $x < y$ olmasının $ux < uy$ olmasını gerektirdiğini gösterin. $yu < xu$ olan $x < y$ ve $u$ bulun.
:::

::: exercise exr:cpct-divisible {level=2}
Değişmeli bir grupta her $n \geq 1$ için her eleman $ny$ biçimindeyse gruba *bölünebilir* denir.

1. Bölünebilir grupların teorisinin tümevarımsal olduğunu, ama $\{+, -, 0\}$ dilinde evrensel olmadığını gösterin.
2. Burulma gruplarından oluşan bir zincirin birleşimi bir burulma grubudur. Modelleri değişmeli burulma grupları olan bir teori var mıdır?
:::

::: exercise exr:cpct-many-colors {level=2}
Doğal sayı ikililerini, üç elemanlı hiçbir küme homojen olmayacak biçimde sonsuz sayıda renkle renklendirin. @cor:cpct-finite-ramsey ispatındaki hangi adım sonsuz sayıda renk için başarısız olur?
:::

::: exercise exr:cpct-integers {level=2}
1. $(\mathbb{Z}, +)$ içindeki her sonsuz ayırt edilemez dizinin sabit olduğunu gösterin.
2. En az bir elemanter genişlemede, üyeleri farklı olan sonsuz bir ayırt edilemez dizi olduğunu gösterin. Üyelerinin farklarını hangi tam sayılara bölebilirsiniz?
:::

::: exercise exr:cpct-no-universal {level=3}
$\sigma$, $\forall x \, R(x, f(x))$ ve $\tau$, $\forall x \, \exists y \, R(x, y)$ olsun. $\sigma \models \tau$ olduğunu ve hiçbir evrensel cümlenin bir ara formül olmadığını gösterin.
:::

::: exercise exr:cpct-positive {level=3}
*Pozitif* bir formül, atomik formüllerden yalnızca $\wedge$, $\vee$, $\forall$ ve $\exists$ ile kurulur. Bir homomorfizma fonksiyonları, sabitleri ve atomik formüllerin doğruluğunu korur.

1. Örten homomorfizmaların pozitif cümlelerin doğruluğunu koruduğunu gösterin.
2. Burulmasız değişmeli grupların teorisinin pozitif aksiyomları olmadığını gösterin.
3. $\mathfrak{M}$ içinde doğru olan her pozitif cümle $\mathfrak{N}$ içinde de doğru olsun. $\mathfrak{M}$'den $\mathfrak{N}$'nin bir elemanter genişlemesine bir homomorfizma bulun.
:::

::: exercise exr:cpct-upward {level=3}
$\mathfrak{M}$ sonsuz ve $\kappa \geq \lvert \mathcal{L} \rvert + \lvert M \rvert$ olsun. $\mathfrak{M}$'nin, $M$ dışında, $M$ üzerinde bir ayırt edilemez dizi oluşturan $\kappa$ tane farklı elemanı olan, $\kappa$ büyüklüğünde bir elemanter genişlemesi olduğunu gösterin.
:::

::: exercise exr:cpct-lyndon {level=4}
$P$ tekli bir yüklem olmak üzere $\mathcal{L}_1 \cap \mathcal{L}_2 = \{P\}$ olsun. $\neg, \wedge, \vee, \forall, \exists$ ile yazılmış bir cümlede her $P$ çift sayıda değillemenin altında duruyorsa cümle *$P$-pozitiftir*. $\sigma$ $P$-pozitif bir $\mathcal{L}_1$-cümlesi, $\tau$ bir $\mathcal{L}_2$-cümlesi ve $\sigma \models \tau$ olsun. $P$-pozitif bir ara formül olduğunu ispatlayın.

1. $P$ kümesi büyürse $P$-pozitif bir cümlenin doğru kaldığını gösterin.
2. $\theta$ herhangi bir ara formül olsun ve $P$-pozitif bir ara formül olmadığını varsayalım. $\neg \theta$'nın bir $\mathfrak{N}$ modelini ve $\sigma$'nın bir $\mathfrak{M}$ modelini, $\mathfrak{N}$, $\{P\}$ dilinin $\mathfrak{M}$ içinde doğru olan her $P$-pozitif cümlesini sağlayacak biçimde bulun. İkisini de sayılabilir yapın.
3. İkisinde de $P$'nin ve tümleyeninin büyüklüklerini karşılaştırın. $P^{\mathfrak{M}}$'yi $P^{\mathfrak{N}}$ içine götüren, birebir örten bir $M \to N$ dönüşümü bulun.
4. Bir çelişki bulun.
:::

::: exercise exr:cpct-lean-coloring {level=2 lean=true}
@thm:cpct-de-bruijn-erdos teoremini Mathlib'in kompaktlık teoremiyle Lean'de ispatlayın: her `s : Finset V` için `(G.induce (s : Set V)).Colorable k` ise `G.Colorable k`. Her köşe için bir sabiti ve $k$ tekli bağıntısı olan bir dil kullanın.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “Doğal sayıların her sonlu kümesinin bir en büyük elemanı vardır, öyleyse $\mathbb{N}$'nin de vardır.” Kompaktlık burada ne verir, ne vermez?
- *Öğretin.* $X_i$ kümelerinin seçimini on iki kart ve iki renkle gösterin.
- Proje: Başka ciltlerde kompaktlıkla yapılan ispatlar bulun. Bunların hangileri bir sınır verir?
