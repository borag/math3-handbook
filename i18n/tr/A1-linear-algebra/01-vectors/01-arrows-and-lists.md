---
title: Oklar ve listeler
source: content/A1-linear-algebra/01-vectors/01-arrows-and-lists.md
source_hash: "61a322f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gemi limandan çıkar ve 3 kilometre doğuya, 2 kilometre kuzeye gider. Limanı, her kilometre için bir kare olan bir ızgaranın orijinine çizin. Yolculuk, @fig:vectors-opening içinde $(0, 0)$ noktasından $(3, 2)$ noktasına giden oktur. Başka bir gemi limanın 4 kilometre doğusundaki bir noktadan çıkar ve aynı yolculuğu yapar. Onun oku $(4, 0)$ noktasında başlar ve $(7, 2)$ noktasında biter. Başlangıcı farklıdır ama uzunluğu ve yönü aynıdır, aynı iki sayı da onu anlatır: 3 doğu, 2 kuzey.

Demek ki bir yolculuğu iki sayı belirler ve bir ok, bu sayıların resmidir. Onları bir sütun olarak yazarız:

$$ \mathbf{v} = \begin{bmatrix} 3 \\ 2 \end{bmatrix}. $$

Sütun, hesap yaptığımız nesnedir. Ok, baktığımız nesnedir. Bu bölümün geri kalanı ikisi arasında gidip gelir.

::: definition def:vector (Vektör)
$n$ pozitif bir tam sayı olsun. $n$ elemanlı bir **vektör** (vector), bir sütun olarak yazılan $n$ tane $v_1, \dots, v_n$ gerçek sayısından oluşan bir listedir. $v_i$ sayısı, vektörün $i$. elemanıdır. $n$ elemanlı iki vektör, elemanları her konumda eşit olduğunda eşittir. $n$ elemanlı bütün vektörlerin kümesi $\mathbb{R}^n$'dir.
:::

Bu kitabın Lean kütüphanesinde $n$ elemanlı bir vektör, $0, 1, \dots, n - 1$ biçimindeki $n$ yerden gerçek sayılara giden bir fonksiyondur. Lean yerleri 0'dan saymaya başlar, kitap ise 1'den.

::: lean def:vector
:::

Bu bölümde vektörler kalın harflerle, $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, sayılar ise düz harflerle gösterilir. Akan metinde yer kazanmak için yukarıdaki $\mathbf{v}$ sütununu $\mathbf{v} = (3, 2)$ diye yazarız. Yuvarlak parantezler yine bir sütun anlamına gelir.

## İki bakış

$n = 2$ için $\mathbf{v} = (v_1, v_2)$ vektörünün bir resmi vardır: orijinden koordinatları $(v_1, v_2)$ olan noktaya giden ok. Birinci eleman okun $x$ ekseni boyunca ne kadar gittiğini, ikinci eleman $y$ ekseni boyunca ne kadar gittiğini söyler. Düzlemin her noktası, böyle tek bir okun ucudur. Bu yüzden $\mathbb{R}^2$'nin vektörleriyle düzlemin noktaları bire bir eşleşir. $n = 3$ için aynısı üç eksenli uzayda geçerlidir ve @sec:dot-length-angle kısmındaki @fig:arrow-in-space, $(1, 2, 2)$ okunu gösterir.

Bir ok, orijinden başka bir noktada da başlayabilir. $P = (p_1, p_2)$ noktasından $Q = (q_1, q_2)$ noktasına giden ok, $x$ ekseni boyunca $q_1 - p_1$, $y$ ekseni boyunca $q_2 - p_2$ gider. Bu yüzden $(q_1 - p_1, q_2 - p_2)$ vektörünün resmidir. Uzunluğu ve yönü aynı olan iki ok aynı iki farkı verir, dolayısıyla aynı vektörün resimleridir. @fig:vectors-opening içindeki gri okların hepsi bu yüzden $\mathbf{v}$'yi gösterir.

::: example ex:arrow-between-points (İki nokta arasındaki ok)
$P = (1, 2)$ noktasından $Q = (4, 4)$ noktasına giden ok, $4 - 1 = 3$ doğuya ve $4 - 2 = 2$ kuzeye gider. Orijinden $(3, 2)$ noktasına giden okla aynı vektörü, yani $(3, 2)$ vektörünü gösterir. $Q$'dan $P$'ye geri dönen ok $(-3, -2)$ vektörünü gösterir. Bu farklı bir vektördür: uzunluğu aynıdır ama yönü zıttır.
:::

::: example ex:vectors-in-space (Üç elemanlı vektörler)
$\mathbb{R}^3$ içindeki $\mathbf{a} = (1, 2, 2)$ vektörü, orijinden $x$ ekseni boyunca 1, $y$ ekseni boyunca 2 birim ve 2 birim yukarıdaki noktaya giden oktur. $(1, 2, 2)$ ve $(2, 1, 2)$ vektörlerinin elemanları aynıdır ama sıraları farklıdır ve bu vektörler eşit değildir: okları farklı noktaları gösterir.
:::

$(3, 2)$ ve $(3, 2, 0)$ vektörleri de eşit değildir ve hiç karşılaştırılmazlar bile: birincisi $\mathbb{R}^2$'de, ikincisi $\mathbb{R}^3$'te durur. Bir vektör her zaman eleman sayısıyla birlikte gelir. Aynı biçimde “elma 4, ekmek 1” tablo satırı, hangi elemanın hangisi olduğunu belirleyene kadar bir vektör değildir. “1. eleman elmaları, 2. eleman ekmekleri sayar” kuralıyla birlikte $(4, 1)$ listesi bir vektördür. @sec:r-n, bu tür vektörleri veri için kullanır.

::: pitfall
Her $\mathbb{R}^2$ vektörü bir noktayla eşleşse de bir nokta ile bir vektör aynı şey değildir. $(3, 2)$ noktası bir yerdir, $(3, 2)$ vektörü ise her yerde başlayabilen bir harekettir. Bir vektörü orijinden uzakta çizdiğinizde, ucundan kuyruğunu çıkarınca elemanlarını bulduğunuzu kontrol edin.
:::

::: pitfall
Elemanların sırası önemlidir. $(2, 1)$, 2 doğu ve 1 kuzeydir. $(1, 2)$ ise 1 doğu ve 2 kuzeydir. Bir sütunun elemanlarını yukarıdan aşağıya okuyun ve onları eksenlerle $x$, $y$, $z$ sırasıyla eşleştirin.
:::

::: check chk:arrows-and-lists
1. $(2, -1)$ noktasından $(5, 3)$ noktasına giden ok hangi vektörü gösterir?
2. Bir ok $(4, -2)$ vektörünü gösteriyor ve $(1, 1)$ noktasında başlıyor. Nerede biter?
3. $(0, 0)$ ve $(0, 0, 0)$ vektörleri eşit midir?
:::
