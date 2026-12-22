---
title: Köklü ağaçlar ve ikili ağaçlar
source: content/D1-discrete-mathematics/11-trees/05-rooted-trees.md
source_hash: "d5abd6b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10'daki arama ağaçlarının bir başlangıç köşesi vardır ve diğer her köşenin bir ebeveyni vardır. En üstte seçilmiş bir köşesi olan ağaç; soy ağacının, bir diskteki klasörlerin ve çoğu veri yapısının biçimidir. Bu kısım ağacın parçalarını adlandırır ve ikili ağaçları sayar.

## Kökler, ebeveynler ve çocuklar

::: definition def:rooted-tree (Köklü ağaç)
Kök adı verilen bir $r$ köşesi seçilmiş bir $T$ ağacına **köklü ağaç** (rooted tree) denir. $v \ne r$ olan bir köşe için $v$'nin [ebeveyn]{.idx}i, $v$'den $r$'ye giden yolda $v$'den sonra gelen köşedir ve $v$, ebeveyninin bir [çocuk]{.idx} köşesidir.
:::

::: lean def:rooted-tree
:::

Kökten başka her köşenin tek bir ebeveyni vardır, kökün ise yoktur. $v$'nin [derinliği]{.idx}, $v$'den $r$'ye giden yolun uzunluğudur ve ağacın [yüksekliği]{.idx} en büyük derinliktir. $v$'den $r$'ye giden yoldaki köşeler $v$'nin [ata]{.idx}larıdır ve $v$ bunların her birinin [torun]{.idx}udur. Her $v$ köşesi, torunlarından oluşan alt ağacın köküdür. Köklü bir ağaçta çocuğu olmayan köşeye çoğu zaman yaprak denir. Bu, @def:leaf tanımından yalnızca kökte ayrılır: derecesi 1 olan bir kökün bir çocuğu vardır.

Bir ağacın her köşesi kök olarak seçilebilir, bu yüzden $n$ köşeli bir ağaç $n$ köklü ağaç verir. Ebeveyn fonksiyonu ağacı belirler: ayrıtlar $\{v, \mathrm{parent}(v)\}$ ikilileridir. Programlar köklü bir ağacı, @alg:union-find algoritmasındaki birleştir-bul yapısında olduğu gibi, böyle saklar. Her köşenin çocukları soldan sağa bir sıraya konduğunda ağaç bir [sıralı ağaç]{.idx}tır.

## İkili ağaçlar

[İkili ağaç]{.idx} özyinelemeyle tanımlanır: ya boştur ya da bir kök ile bir sol alt ağaçtan ve bir sağ alt ağaçtan oluşur, bunların her biri de bir ikili ağaçtır. Boş olmayan bir alt ağacın kökü, kökün çocuğudur: sol çocuk ya da sağ çocuk. Yani her köşenin en çok iki çocuğu vardır ve tek bir çocuk ya sol ya da sağ çocuktur. İki köşeli iki ikili ağaç, sol çocuklu bir kök ile sağ çocuklu bir köktür.

::: proposition prop:tree-binary-count (İkili ağaçları saymak)
$b_n$, $n$ köşeli ikili ağaçların sayısı olsun. O zaman $b_0 = 1$ olur ve şu bağıntı geçerlidir:
$$ b_n = \sum_{k=0}^{n-1} b_k \, b_{n-1-k} \quad (n \ge 1) . $$ {#eq:tree-binary-recurrence}
Yani $b_n = \frac{1}{n+1} \binom{2n}{n}$ olur; bu, $C_n$ Catalan sayısıdır.
:::

::: proof
Köşesi olmayan tek ikili ağaç boş ağaçtır. $n \ge 1$ köşeli bir ikili ağaç; kökten, $0 \le k \le n - 1$ olmak üzere $k$ köşeli bir sol alt ağaçtan ve $n - 1 - k$ köşeli bir sağ alt ağaçtan oluşur. İki alt ağaç birbirinden bağımsız seçilebilir, bu yüzden çarpma ilkesi ve toplama ilkesi @eq:tree-binary-recurrence bağıntısını verir. Catalan sayıları, @thm:catalan-formula gereğince aynı başlangıçla aynı bağıntıyı sağlar, dolayısıyla tümevarım gereğince $b_n = C_n$ olur.
:::

::: lean prop:tree-binary-count
:::

İlk değerler $1, 1, 2, 5, 14, 42$'dir. Formülü doğrudan bir birebir eşleme açıklar. Boş ağacı boş kelimeye, sol alt ağacı $L$ ve sağ alt ağacı $R$ olan bir ağacı $U \, w(L) \, D \, w(R)$ kelimesine götürün. $n$ köşeli bir ağaç, $n$ tane $U$ ve $n$ tane $D$ harfinden oluşan bir kelime verir ve bu kelimenin hiçbir önekinde $D$ sayısı $U$ sayısından fazla değildir. Bunlar @cor:bin-paths-below sonucundaki yollardır ve sayıları $\frac{1}{n+1}\binom{2n}{n}$'dir. Ayrıntılar için @exr:tree-dyck alıştırmasına bakın.

## Yükseklik ve büyüklük

::: proposition prop:tree-binary-height (İkili ağacın yüksekliği)
Yüksekliği $h$ olan bir ikili ağacın en çok $2^{h+1} - 1$ köşesi vardır. Yani $n$ köşeli bir ikili ağacın yüksekliği en az $\log_2(n + 1) - 1$'dir.
:::

::: proof
Her köşenin en çok iki çocuğu olduğu için $d$ derinliğinde en çok $2^d$ köşe vardır. Bu yüzden en çok $1 + 2 + \dots + 2^h = 2^{h+1} - 1$ köşe vardır.
:::

::: lean prop:tree-binary-height
:::

Bu sınır arama ağaçlarının hızının ardındadır: $n$ anahtarı saklayan bir ikili ağacın yüksekliği $\log_2 n$'ye yakın olabilir ve bir arama kökten başlayan tek bir yolu izler. Aynı sınır, sıralama için de bir alt sınırın ardındadır. Her adımda iki anahtarı karşılaştıran bir sıralama yöntemi, yaprakları $n!$ olası sıralama olan bir ikili ağacı izler. Bu yüzden olası sıralamalardan biri en az $\log_2 n!$ karşılaştırma gerektirir ve bu sayı yaklaşık $n \log_2 n$'dir.

::: example ex:tree-full-binary (Tam ikili ağaçlar)
Her köşenin 0 ya da 2 çocuğu varsa ikili ağaç tamdır. $i$ iç köşesi olan tam bir ikili ağacın $i + 1$ yaprağı vardır. Ayrıtları iki yoldan sayın: her iç köşenin aşağı doğru iki ayrıtı vardır, bu yüzden $m = 2i$ ve $m = n - 1 = i + \ell - 1$. Yani $\ell = i + 1$. $\ell$ oyunculu bir eleme turnuvası, oyuncuların yaprak olduğu tam bir ikili ağaçtır ve $\ell - 1$ maçı vardır.
:::

::: check chk:tree-rooted
1. @fig:spanning-tree içinde $s$'den başlayan genişlik öncelikli aramanın ağacında hangi köşelerin derinliği 2'dir? Yükseklik kaçtır?
2. Üç köşeli beş ikili ağacı çizin.
3. Bir ikili ağacın 100 köşesi vardır. Sahip olabileceği en küçük yükseklik kaçtır?
:::
