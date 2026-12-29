---
title: Kümeler, uzaylar, sıralı gruplar
source: content/F8-model-theory/04-quantifier-elimination/05-qelm-examples.md
source_hash: "1babe362"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir modelin bir elemanının ortak bir alt yapıyla nasıl ilişkili olduğunu bildiğimizde test iyi çalışır. Bu kısımda böyle ilişkilerden yalnızca birkaçı vardır: bir eleman alt yapının bir noktasıdır ya da ondan uzaktır ya da bir aralığın içindedir.

## Kümeler ve vektör uzayları

Sembolsüz dilde sonsuz kümelerin $T_\infty$ teorisini ve bir $K$ cismi üzerindeki sonsuz vektör uzaylarının $T_K$ teorisini hatırlayın. $T_K$'nin $\mathcal{L}_K$ dilinde $+$, $0$ ve her $\lambda \in K$ için bir $v \mapsto \lambda v$ fonksiyonu vardır. Sonlu bir $K$ cismi için aksiyomlar her $n$ için en az $n$ eleman bulunduğunu söylemelidir. Sonsuz bir cisim için en az bir elemanın $0$ olmadığını söylemek yeter.

::: theorem thm:qelm-examples (Sonsuz kümeler ve vektör uzayları)
1. $T_\infty$'da niceleyici eleme vardır ve $T_\infty$ tamdır.
2. Her $K$ cismi için $T_K$'de niceleyici eleme vardır ve $T_K$ tamdır.
3. $\mathfrak{M}$, $T_\infty$'un ya da $T_K$'nin bir modeli olsun. $M$'nin parametrelerle tanımlanabilen her alt kümesi sonludur ya da tümleyeni sonludur.
:::

::: proof
1. F2 bunu @exr:dfn-infinite-sets-qe alıştırmasında ispatlar. Bu, @ex:qelm-test-dlo örneğindeki gibi, sıralama olmadan, testten de çıkar. Teori @prop:qelm-complete önermesinin 2. maddesi gereğince tamdır.
2. $V$ ve $W$, $A$ ortak alt yapısı olan sonsuz uzaylar olsun. $A$, $0$'ı içerir ve $+$ ile bütün skalerler altında kapalıdır, dolayısıyla $A$ bir ortak alt uzaydır. $\varphi(x, a)$, $A$ içindeki parametrelerle literallerin bir tümel evetlemesi olsun ve $d \in V$ bir çözüm olsun. Her atomik formül, terimleri bir yanda toplayabildiğimiz için, $\lambda \in K$ ve $b \in A$ olan bir $\lambda x = b$ denklemine denktir. $\lambda = 0$ ise $x$ geçmez ve denklemin doğruluğu $V$ ve $W$'de aynıdır. $\varphi$, $\lambda \neq 0$ olan bir denklem içeriyorsa $d = \lambda^{-1} b \in A$ olur, dolayısıyla $d$, $W$'nin bir elemanıdır ve orada bir çözümdür. Aksi hâlde $x$ içeren literaller, $\lambda \neq 0$ olan sonlu sayıda $\lambda x \neq b$ koşuludur. Her biri $W$'nin bir elemanını dışlar. $W$ sonsuz olduğundan bir çözüm vardır. @thm:qelm-test gereğince $T_K$'de niceleyici eleme vardır. $0$ uzayı $\mathcal{L}_K$ için bir yapıdır ve her modele gömülebilir, dolayısıyla @prop:qelm-complete gereğince $T_K$ tamdır.
3. Küme, niceleyicisiz bir $\theta(x, a)$ formülüyle tanımlanır. Bu ispatın 2. maddesi gereğince, $T_\infty$'da ise yalnızca $x = b$ mümkün olduğundan, içindeki her atomik formül boş kümeyi, bir noktayı ya da $M$'nin tamamını tanımlar. Sonlu olan ya da tümleyeni sonlu olan kümeler tümleyenler, birleşimler ve kesişimler altında kapalıdır. Dolayısıyla $\theta(x, a)$ böyle bir küme tanımlar.
:::

Bölüm 1, modelleri sayarak teorilerin tam olduğunu gösterdi. Şimdi daha çoğunu biliyoruz: $W$'nin sonsuz bir $V$ alt uzayı bir elemanter alt yapıdır. $\mathbb{Q}^2$ içindeki bir doğru, kendi vektörleri hakkında düzlemin sağladığı formüllerin aynılarını sağlar.

3\. maddede bir uzayın birçok alt uzayı olması önemli değildir. $\mathbb{Q}^2$ düzlemindeki bir doğru sonsuzdur ve tümleyeni de sonsuzdur. Demek ki $\mathcal{L}_{\mathbb{Q}}$'nun hiçbir parametreli formülü düzlemde bir doğru tanımlamaz. $\exists \lambda \, (x = \lambda a)$ formülüne izin verilmez, çünkü $\lambda$ bir vektör değildir.

## Sıralı gruplar

Bir *sıralı değişmeli grup*, $x < y$ olduğunda $x + z < y + z$ olan bir doğrusal sıralaması bulunan bir $G$ değişmeli grubudur. Dil $\{+, -, 0, <\}$ dilidir. $g > 0$ olan bir $g$ elemanına *pozitif* denir. Pozitif elemanların bir toplamı pozitiftir. Dolayısıyla $g \neq 0$ ve $n \geq 1$ için $ng \neq 0$ olur ve $x < y$, ancak ve ancak $nx < ny$ ise geçerlidir.

::: definition def:qelm-doag (Sıralı bölünebilir değişmeli grup)
Bir **sıralı bölünebilir değişmeli grup** (ordered divisible abelian group), her $g \in G$ ve her $n \geq 1$ için $nh = g$ olan bir $h \in G$ bulunan bir $G \neq 0$ sıralı değişmeli grubudur. Bu grupların teorisi $\operatorname{DOAG}$'dir.
:::

$h$ elemanı tektir, çünkü $nh = nh'$, $n(h - h') = 0$ verir. Onun için $g / n$ yazarız. $\mathbb{Q}$, $\mathbb{R}$ ve $\{a + b \sqrt{2} : a, b \in \mathbb{Q}\}$ grupları örneklerdir. Bir başkası, $(0, 1)$'in her $n$ için $(1, 0) / n$'den küçük olduğu, sözlük sıralamasıyla $\mathbb{Q}^2$'dir. Bir sıralı bölünebilir değişmeli grubun sıralaması uç noktasız ve yoğundur: $g < h$ arasında $(g + h) / 2$ bulunur ve pozitif bir $p$ için $g - p < g < g + p$'dir.

::: theorem thm:qelm-doag (Sıralı bölünebilir değişmeli gruplar)
$\operatorname{DOAG}$'de niceleyici eleme vardır ve $\operatorname{DOAG}$ tamdır.
:::

::: proof
$\mathfrak{M}$ ve $\mathfrak{N}$, $A$ ortak alt yapısı olan modeller olsun. $A$, ikisinde de aynı sıralamayı taşıyan bir ortak alt gruptur. $d \in M$, $\varphi(x, a)$'yı çözsün. Her atomik formül, $n \in \mathbb{Z}$ ve $b \in A$ olmak üzere $nx + b = 0$'a ya da $nx + b > 0$'a denktir. $t > 0$'ın değillemesi $t = 0 \vee -t > 0$, $t = 0$'ın değillemesi $t > 0 \vee -t > 0$'dır. $d$ değeri için iki yandan biri doğrudur ve değillemenin yerine bu yanı koyarız. Dolayısıyla $\varphi$'nin $nx + b = 0$ ve $nx + b > 0$ formüllerinin bir tümel evetlemesi olduğunu varsayabiliriz. $n = 0$ ise doğruluk $\mathfrak{M}$ ve $\mathfrak{N}$'de aynıdır.

*Durum 1: $\varphi$, $n \neq 0$ olan bir $nx + b = 0$ denklemi içerir.* $n \geq 1$ olduğunu varsayabiliriz. O zaman $nd = -b$ olur. $e$, $N$'nin $ne = -b$ olan elemanı olsun. Başka herhangi bir $mx + b'$ terimi için şu eşitlik vardır:
$$ n (md + b') = nb' - mb = n (me + b') . $$
Ortadaki, $A$'nın bir elemanıdır. İşareti $\mathfrak{M}$ ve $\mathfrak{N}$'de aynıdır ve $n$ ile çarpma bir işareti değiştirmez. Demek ki $e$, $\varphi$'yi çözer.

*Durum 2: böyle bir denklem yoktur.* $x$ içeren bütün literaller kesin eşitsizliklerdir. Pozitif tam sayılarla çarptıktan sonra $x$'in önünde ortak bir $n \geq 1$ çarpanları olur:
$$ b_1 < nx, \; \dots, \; b_k < nx, \; nx < c_1, \; \dots, \; nx < c_l \qquad (b_i, c_j \in A) . $$
$nd$ sınırların arasında olduğundan her $b_i$ her $c_j$'den küçüktür. $\mathfrak{N}$'nin sıralaması uç noktasız ve yoğundur. Dolayısıyla, alt sınır ya da üst sınır bulunmasa bile, bütün $b_i$'lerin üstünde ve bütün $c_j$'lerin altında bir $e' \in N$ vardır. O zaman $e = e' / n$, $\mathfrak{N}$'de $\varphi$'yi çözer.

@thm:qelm-test gereğince $\operatorname{DOAG}$'de niceleyici eleme vardır. $0$ grubu her modelin bir alt yapısıdır, dolayısıyla @prop:qelm-complete gereğince teori tamdır.
:::

@fig:qelm-interval, $x$ üzerindeki üç koşul için Durum 2'yi gösterir. İspat aynı zamanda bir algoritmadır: çarpın, sonra her alt sınırın her üst sınırın altında olduğunu yazın.

::: figure fig:qelm-interval {fig=f8-qelm-interval width=0.95}
Bir sıralı bölünebilir grupta $a < 2x$, $b < 3x$ ve $x < c$ koşulları. $3$, $2$ ve $6$ ile çarptıktan sonra, $6x$'in $3a$ ve $2b$'nin üstünde ve $6c$'nin altında olduğunu söylerler. Demek ki bir çözüm, ancak ve ancak $3a < 6c$ ve $2b < 6c$ ise vardır. Resim, $\mathbb{Q}$ içinde $a = 1$, $b = 3$ ve $c = 2$ değerleri için çizilmiştir; orada $x$, $1$ ile $2$ arasındadır.
:::

Demek ki bütün sıralı bölünebilir değişmeli gruplar aynı cümleleri sağlar. Özel olarak $(\mathbb{Q}, +, -, 0, <) \preccurlyeq (\mathbb{R}, +, -, 0, <)$ olur. Rasyonel katsayılı doğrusal eşitsizliklerden oluşan bir sistemin gerçek bir çözümü varsa rasyonel bir çözümü de vardır.

## Doğru

::: corollary cor:qelm-doag-line (Bir sıralı grubun tanımlanabilir alt kümeleri)
$G$ bir sıralı bölünebilir değişmeli grup olsun. $G$'nin bir alt kümesi, ancak ve ancak noktaların ve $c, d \in G \cup \{-\infty, \infty\}$ olan $(c, d) = \{x : c < x < d\}$ aralıklarının sonlu bir birleşimiyse parametrelerle tanımlanabilir.
:::

::: proof
Noktalar ve aralıklar, uçları parametre alınarak tanımlanabilir. Tersine, küme niceleyicisiz bir $\theta(x, a)$ formülüyle tanımlansın. $n \neq 0$ olan bir $nx + b = 0$ ya da $nx + b > 0$ atomik formülü, bir $\{-b / n\}$ noktasını ya da bir ucu $-b / n$, öbür ucu sonsuz olan bir aralığı tanımlar. $n = 0$ için $\emptyset$'i ya da $G$'yi tanımlar. $g_1 < \dots < g_k$, geçen bütün sonlu uçlar olsun. Bunlar $G$'yi $k$ noktaya ve $k + 1$ aralığa böler. Bu parçaların her birinde $\theta$'nın her atomik formülünün doğruluk değeri sabittir. Dolayısıyla küme, parçalardan bazılarının birleşimidir.
:::

Demek ki $\mathbb{Z}$, $(\mathbb{R}, +, -, 0, <)$ içinde, parametrelerle bile, tanımlanabilir değildir. Sonsuzdur ve boş olmayan hiçbir aralık içermez. Sıralaması yoğun olan ve doğrunun bütün tanımlanabilir alt kümeleri noktaların ve aralıkların sonlu birleşimleri olan bir yapıya o-minimal denir. Bölüm 13 bu yapıları inceler ve $\operatorname{DOAG}$, yoğun sıralamalardan sonraki ilk örnektir. $G^2$'nin alt kümelerinin daha çok biçimi olabilir, ama sınırları $mx + ny + b = 0$ doğrularının parçalarıdır. @exr:qelm-no-product, $\mathbb{R}$'nin çarpmasının toplamadan ve sıralamadan tanımlanamadığını göstermek için bunu kullanır.

::: check chk:qelm-examples

1. $\operatorname{DOAG}$'de $\exists x \, (a < 2x \wedge 3x < b)$ formülünden niceleyiciyi eleyin.
2. $\operatorname{DOAG}$ neden $0$ grubunu dışlamak zorundadır?
3. Sözlük sıralamasıyla bir sıralı grup olarak $\mathbb{Q}^2$ düzleminin, sonsuz ve tümleyeni sonsuz olan tanımlanabilir bir alt kümesini verin. Bu yapıda bir doğru tanımlanabilir mi?
:::
