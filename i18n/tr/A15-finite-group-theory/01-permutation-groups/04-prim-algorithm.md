---
title: Blokları bulmak
source: content/A15-finite-group-theory/01-permutation-groups/04-prim-algorithm.md
source_hash: "78ce6482"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayarda geçişli bir grup, on iki kartın iki kusursuz karıştırması gibi birkaç üreteçle verilir. Bilgisayar grubun ilkel olup olmadığına karar vermelidir. Büyük bir grupta, bir sabitleyeni içeren bütün alt grupların listesine ulaşılamaz. Ama noktaların bir bölünüşünü test etmek kolaydır, çünkü üreteçlere bakmak yeter. Algoritmanın fikri, bir arada olması gereken iki noktayla başlamak ve bunun sonuçlarını toplamaktır.

## Bir bloktaki iki nokta

$x$ ve $y$ iki farklı nokta olsun. $x$'i içeren iki bloğun kesişimi bir bloktur. (@thm:prim-blocks gereğince bu kesişim, iki alt grubun kesişimine karşılık gelir.) Demek ki $x$ ile $y$'yi içeren en küçük bir blok vardır: ikisini de içeren bütün blokların kesişimi.

$u$ ve $v$ aynı bloktaysa her $g \in G$ için $gu$ ve $gv$ de aynı bloktadır. Bize gereken tek kural budur. $\{x, y\}$ çiftiyle başlayın, üreteçleri bildiğiniz her çifte uygulayın ve iki noktanın sınıfları farklı olduğu her seferde bu sınıfları birleştirin.

::: algorithm alg:prim-minimal-block (İki noktayı içeren en küçük blok) {lean="none: checked by the Go tests"}
Girdi: $X$ noktaları üzerinde geçişli bir $G$ grubunun $s_1, \dots, s_k$ üreteçleri ve iki nokta $x \ne y$. Çıktı: $x$ ile $y$'yi içeren en küçük bloğun bulunduğu blok sistemi.

1. Her noktayı kendi başına bir sınıfa koyun. $x$ ile $y$'nin sınıflarını birleştirin ve $(x, y)$ çiftini boş bir kuyruğa koyun.
2. Kuyruk boşsa durun. Cevap sınıflardır. Değilse kuyruktan ilk $(u, v)$ çiftini alın.
3. Her $s_i$ üreteci için $s_iu$ ve $s_iv$'nin sınıflarını bulun. Bunlar farklıysa sınıfları birleştirin ve $(s_iu, s_iv)$ çiftini kuyruğun sonuna koyun.
4. Adım 2'ye dönün.
:::

::: theorem thm:prim-minimal-block (Algoritma doğrudur) {lean="none: checked by the Go tests"}
@alg:prim-minimal-block, $x$ ile $y$'yi içeren en küçük bloğun blok sistemiyle durur. $|X| = n$ ise ve $k$ üreteç varsa kuyruğa en çok $n - 1$ çift girer ve algoritma iki sınıfı en çok $k(n - 1)$ kez karşılaştırır.
:::

::: proof
Bir çift kuyruğa yalnızca iki sınıf birleştirildiğinde girer. Başlangıçta $n$ sınıf vardır, bu yüzden bu en çok $n - 1$ kez olur. Her çift kuyruktan bir kez çıkar ve $k$ karşılaştırmaya yol açar. Demek ki algoritma bu sınır içinde durur.

$u$ ile $v$ sonunda aynı sınıftaysa $u \sim v$ yazın. Her $s$ üretecinin bu bağıntıyı koruduğunu gösterelim. $u \sim v$ olsun. Sınıflar, kuyruktaki çiftlerin iki noktası birleştirilerek büyümüştür. Demek ki öyle bir $u = w_0, w_1, \dots, w_m = v$ zinciri vardır ki her $(w_{j-1}, w_j)$ ya da $(w_j, w_{j-1})$, bir zamanlar kuyrukta olan bir çifttir. Bu çift kuyruktan çıktığında 3. adım $sw_{j-1}$ ile $sw_j$'nin aynı sınıfta olmasını sağlamıştır ve sınıflar hiçbir zaman bölünmez. Dolayısıyla $su \sim sv$ olur. Böylece $s$ her sınıfı bir sınıfın içine gönderir. Üreteçlerin bir çarpımı da aynısını yapar. $G$ sonlu olduğundan $s^{-1}$, $s$'nin bir kuvvetidir ve o da her sınıfı bir sınıfın içine gönderir. Demek ki $G$ sınıfları permüte eder ve sınıflar bir blok sistemi oluşturur. $x$'in sınıfı, $x$ ile $y$'yi içeren bir bloktur.

Geriye, $x$ ile $y$'yi içeren en küçük $B$ bloğuyla karşılaştırmak kalır. $x$'in sınıfı $B$'yi içerir, çünkü iki noktayı da içeren bir bloktur. Öbür yön için $B$'nin blok sistemine bakın. İlk çiftin noktaları bu sistemin bir bloğundadır. $u$ ve $v$ noktaları sistemin bir bloğundaysa $s_iu$ ve $s_iv$ de sistemin bir bloğundadır. Demek ki kuyruktaki her çift bu sistemin bir bloğundadır ve her sınıf bir bloğun içindedir. Dolayısıyla $x$'in sınıfı $B$'nin içindedir ve ikisi eşittir.
:::

::: example ex:prim-shuffle-blocks (Kusursuz karıştırmalar bir kez daha)
@eq:prim-perfect-shuffles içindeki $o$ ve $i$ kusursuz karıştırmalarını ve 0 ile 11 noktalarını alın. Kuyruk $(0, 11)$ ile başlar. $o$ karıştırması iki noktayı da sabit bırakır, bu yüzden hiçbir şey olmaz. $i$ karıştırması bunları 1'e ve 10'a gönderir ve bu iki sınıf birleştirilir. $(1, 10)$'dan $o$ ile $(2, 9)$'u ve $i$ ile $(3, 8)$'i elde ederiz. $(2, 9)$'dan $(4, 7)$'yi ve $(5, 6)$'yı elde ederiz. Öbür bütün karşılaştırmalar aynı sınıfın iki noktasını bulur. Çalışmada 6 çift ve 12 karşılaştırma vardır ve çalışma altı $\{t, 11 - t\}$ bloğuyla biter. @fig:prim-minimal-block bunu gösterir.

Bunun yerine 0 ve 1 ile başlayın. O zaman $(0, 2)$, $(1, 3)$, $(0, 4)$ ve benzeri çiftler gelir ve 11 birleştirmeden sonra bütün noktalar aynı sınıftadır. Program 0 ile 1'den 10'a kadar her $y$ için aynısını bulur. Demek ki bir sonraki açıklama gereğince bu grubun aşikâr olmayan blokları yalnızca $\{t, 11 - t\}$ bloklarıdır.
:::

::: figure fig:prim-minimal-block {fig=a15-prim-minimal-block width=0.95}
İki kusursuz karıştırma için on iki nokta üzerinde, ilk çifti 0 ve 11 olan @alg:prim-minimal-block. Her satır, bir ya da iki birleştirmeden sonraki sınıfları gösterir. O ana kadar kuyruğa girmiş her çiftin iki noktasını bir yay birleştirir; yeni çiftler kalın çizilmiştir.
:::

::: remark rem:prim-all-blocks (Bütün bloklar ve ilkellik testi)
$x$'i içeren bir $B \ne \{x\}$ bloğu, öbür her $y \in B$ noktası için $x$ ile $y$'nin en küçük bloğunu da içerir. Demek ki geçişli bir grup ancak ve ancak algoritma, sabit bir $x$ ve her $y \ne x$ için bütün $X$ kümesini döndürüyorsa ilkeldir. Bu, $n - 1$ çalıştırma ister. $G_x$'in üreteçlerini biliyorsanız $G_x$'in her yörüngesinden bir $y$ yeter. $G_x$'in $y$'yi $y'$'ye gönderen bir elemanı, $x$ ile $y$'nin en küçük bloğunu $x$ ile $y'$'ninkine götürür. Bölümün kütüphanesinde bu test `Primitive` fonksiyonudur.
:::

Algoritmanın Go dilindeki döngüsü şöyledir. `find` fonksiyonu bir noktanın sınıfı için bir ad döndürür ve sınıflar, kökleri bu adlar olan nokta ağaçlarıdır.

```go file=examples/A15/permgroup/blocks.go region=minimalblock
queue := [][2]int{{x, y}}
class[find(y)] = find(x)
for len(queue) > 0 {
    u, v := queue[0][0], queue[0][1]
    queue = queue[1:]
    for _, s := range gens {
        if a, b := find(s[u]), find(s[v]); a != b {
            class[b] = a // join the classes of s(u) and s(v)
            queue = append(queue, [2]int{s[u], s[v]})
        }
    }
}
```

`TestRandomImprimitive` testi, gizli blokları olan rastgele gruplar kurar ve algoritmanın bunların içinde bloklar bulduğunu kontrol eder.

## İlkel olmayan gruplar daha küçük gruplardan kurulur

Bir grubun aşikâr olmayan bir blok sistemi olduğunu varsayalım. O zaman grup daha küçük iki grupla betimlenebilir: bir bloğun içinde etki eden grup ve blokları permüte eden grup. A3'ün çelenk çarpımı (@def:sdp-wreath) bunları bir araya getirir. $P \le S_k$ olan $K \wr P$ grubunun elemanlarının, $g_j \in K$ ve $\sigma \in P$ olmak üzere $((g_1, \dots, g_k), \sigma)$ olduğunu hatırlayın. $K$ bir $B$ kümesi üzerinde etki ediyorsa $K \wr P$, $B$'nin $k$ kopyası üzerinde, yani $1 \le i \le k$ ve $b \in B$ olan $(i, b)$ ikilileri üzerinde etki eder. Önce $\sigma$ kopyaları taşır, sonra $g_j$, $j$ numaralı kopya üzerinde etki eder:

$$
((g_1, \dots, g_k), \sigma) \, (i, b) = (\sigma(i), \, g_{\sigma(i)} b) .
$$ {#eq:prim-wreath-action}

::: theorem thm:prim-imprimitive (İlkel olmayan gruplar ve çelenk çarpımlar) {lean="none: not in Mathlib in this form"}
$G \le \operatorname{Sym}(X)$, $B_1, \dots, B_k$ blok sistemi olan geçişli bir grup olsun. $B = B_1$ olsun, $K \le \operatorname{Sym}(B)$, $G_{\{B\}}$'nin $B$ üzerinde indüklediği permütasyonların grubu ve $P \le S_k$, $G$'nin bloklar üzerinde indüklediği grup olsun. O zaman $\{1, \dots, k\} \times B$'den $X$'e, $G$'yi @eq:prim-wreath-action etkisiyle $K \wr P$'nin bir alt grubuna çeviren birebir örten bir fonksiyon vardır. Özellikle $|G|$, $|K|^k |P|$'yi böler.
:::

::: proof
$B_i$ bloğunu $B$ ile karşılaştırmak için $t_iB = B_i$ olan bir $t_i \in G$ elemanı kullanırız. $f(i, b) = t_ib$ dönüşümü $\{1, \dots, k\} \times B$'den $X$'e birebir örtendir, çünkü $t_i$, $B$'den $B_i$'ye birebir örtendir ve bloklar bir bölüntü oluşturur.

$g \in G$ olsun ve $\sigma \in P$, onun blokları permüte edişi olsun: $gB_i = B_{\sigma(i)}$. O zaman $t_{\sigma(i)}^{-1} g t_i$, $B$'yi $B$'ye gönderir. Demek ki $G_{\{B\}}$'nin elemanıdır ve $B$'nin, $K$'ye ait olan bir permütasyonunu indükler. Buna $g_{\sigma(i)}$ deyin. $b \in B$ için bu şunu söyler:
$$
g \, f(i, b) = g t_i b = t_{\sigma(i)} (t_{\sigma(i)}^{-1} g t_i) b = t_{\sigma(i)} (g_{\sigma(i)}b) = f(\sigma(i), g_{\sigma(i)}b) .
$$
Demek ki noktalar $f$ ile yeniden adlandırılınca $g$ permütasyonu, $((g_1, \dots, g_k), \sigma)$'nın @eq:prim-wreath-action ile indüklediği permütasyondur. $K \wr P$'nin etkisi sadıktır: her $(i, b)$ ikilisini sabit bırakan bir elemanda $\sigma = 1$ ve her $g_j = 1$'dir. Demek ki $K \wr P$, ikililerin permütasyonlarından oluşan bir gruptur ve $G$'nin görüntüsünü içerir. Mertebesi $|K|^k |P|$'dir ve son ifade Lagrange teoremidir.
:::

Kusursuz karıştırmalar için $k = 6$ ve $|B| = 2$'dir, bu yüzden $K = S_2$ olur. Program altı blok üzerindeki grubu hesaplar. Zinciri boyunca yörüngelerinin uzunlukları $6, 5, 4$, mertebesi ise 120'dir. Demek ki karıştırma grubunun mertebesi $2^6 \cdot 120 = 7680$'i böler. Bu, programın bulduğu mertebedir, dolayısıyla grup $S_2 \wr P$ çelenk çarpımının tamamıdır. Kısım 1.7, $P$'nin hangi grup olduğunu belirler. İki kusursuz karıştırmanın grupları bütün deste büyüklükleri için bilinmektedir [@diaconis1983].

Teorem, ilkel sözünü açıklar. İlkel olmayan bir grup, daha küçük dereceli grupların bir çelenk çarpımının içindedir.

::: check chk:prim-algorithm
1. @alg:prim-minimal-block algoritmasını, $\mathbb{Z}/12$ üzerinde $t \mapsto t + 1$ tarafından üretilen grup için 0 ve 8 noktalarıyla çalıştırın. Kuyruğa kaç çift girer?
2. @thm:prim-imprimitive, $D_6$ ve üç karşılıklı köşe çifti için ne söyler? Mertebeleri karşılaştırın.
3. 15 nokta üzerindeki geçişli bir grubun 3 noktalı bir bloğu vardır. Bu grubun mertebesi en çok kaç olabilir?
:::
