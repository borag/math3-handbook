---
title: Schreier-Sims algoritması
source: content/A3-groups/06-symmetric-alternating/07-alt-schreier-sims.md
source_hash: "9320ee4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:alt-puzzles kısmındaki küp grubu altı üreteçle verilir ve $4 \cdot 10^{19}$'dan fazla elemanı vardır. Hiçbir bilgisayar bunları listeleyemez. Yine de kısa bir program, grubun mertebesini bulur ve verilen bir permütasyonun grupta olup olmadığını yaklaşık bir saniyede test eder. Fikir, grubu bir sabitleyen zincirine bölmek ve her adımda Bölüm 4'teki yörünge algoritmasıyla her seferinde bir yörüngeyi saymaktır.

## Sabitleyen zincirleri

::: definition def:alt-stabilizer-chain (Sabitleyen zinciri)
$G$, sonlu bir $X$ kümesinin permütasyonlarından oluşan bir grup olsun. $G$'nin bir [taban]{.idx}ı, $X$'in $b_1, \dots, b_k$ noktalarından oluşan öyle bir listedir ki $G$'nin yalnızca birim elemanı bunların hepsini sabit bırakır. Bu tabanın **sabitleyen zinciri** (stabilizer chain) şudur:
$$ G = G_0 \geq G_1 \geq \cdots \geq G_k = \{e\} , $$
Burada $G_i$, $G$'nin $b_1, \dots, b_i$ noktalarını sabit bırakan elemanlarının kümesidir. Yani $G_i$, $b_i$'nin $G_{i-1}$ içindeki sabitleyenidir. $b_i$'nin $G_{i-1}$ altındaki yörüngesi $i$. [temel yörünge]{.idx} $O_i$'dir.
:::

::: lean def:alt-stabilizer-chain
:::

@fig:alt-stabilizer-chain, bir küpün 8 köşesi üzerinde etki eden 24 dönmesi için bir zincir gösteriyor. İlk taban noktası 1. köşedir ve yörüngesi 8 köşenin tamamıdır. $G_1$ sabitleyeni, 1. köşeden geçen köşegen etrafındaki üç dönmenin grubudur. İkinci taban noktası, 1. köşenin komşusu olan 2. köşedir ve $G_1$ altındaki yörüngesi, üç komşunun kümesi $\{2, 4, 5\}$'tir. 1. ve 2. köşeleri sabit bırakan bir dönme küpü sabit bırakır, bu yüzden $G_2 = \{e\}$ ve $24 = 8 \cdot 3$ olur.

::: figure fig:alt-stabilizer-chain {fig=a3-alt-stabilizer-chain width=0.85}
Küpün dönmeleri için bir sabitleyen zinciri. Solda: 1 ve 2 taban noktaları ile 2'nin 1'in sabitleyeni altındaki $\{2, 4, 5\}$ yörüngesi. Sağda: adımlarda 8 ve 3 yörünge büyüklükleriyle $G \geq G_1 \geq G_{12} = \{e\}$ zinciri.
:::

::: proposition prop:alt-chain-order (Zincirden mertebe)
@def:alt-stabilizer-chain içindeki gibi bir sabitleyen zinciri için
$$ |G| = |O_1| \cdot |O_2| \cdots |O_k| . $$ {#eq:alt-chain-order}
:::

::: proof
$G_{i-1}$'in $X$ üzerindeki etkisi için @thm:act-orbit-stabilizer gereğince $b_i$'nin $G_{i-1}$ içindeki sabitleyeni $G_i$'nin indeksi $|O_i|$'dir. Yani her $i$ için $|G_{i-1}| = |O_i| \cdot |G_i|$ olur. Bu eşitlikleri $i = 1, \dots, k$ için çarpıp $|G_k| = 1$ kullanınca @eq:alt-chain-order elde edilir.
:::

::: lean prop:alt-chain-order
:::

Her $i$ düzeyi ve her $y \in O_i$ noktası için $u^{(i)}_y(b_i) = y$ olacak biçimde $u^{(i)}_y \in G_{i-1}$ elemanı seçin ve $u^{(i)}_{b_i} = e$ alın. Bu elemanlar $i$. düzeyde bir [transversal]{.idx} oluşturur. @alg:act-orbit içindeki Schreier vektörü bunları verir: Bölüm 4'teki `Transversal` fonksiyonu vektörü $y$'den $b_i$'ye kadar geri izler ve yoldaki üreteçleri çarpar.

## Eleme

Transversalleriyle birlikte bir sabitleyen zinciri, $X$'in bir $g$ permütasyonunun $G$'de olup olmadığını test eder. $g \in G$ ise $g(b_1)$, $O_1$'in bir noktasıdır ve $(u^{(1)}_{g(b_1)})^{-1} g$, $b_1$'i sabit bırakır, yani $G_1$'dedir. Bunu zincir boyunca aşağı doğru yineleyin.

::: algorithm alg:alt-sift (Eleme)
Girdi: transversalleriyle birlikte $G$'nin bir sabitleyen zinciri ve $X$'in bir $g$ permütasyonu. Çıktı: $g \in G$ olup olmadığı.

1. $h = g$ alın.
2. $i = 1, \dots, k$ için:
   | $y = h(b_i)$ olsun. $y \notin O_i$ ise durun: $g \notin G$. Aksi hâlde $h$ yerine $(u^{(i)}_y)^{-1} h$ yazın.
3. Ancak ve ancak $h = e$ ise $g \in G$ sonucunu döndürün.
:::

`schreiersims` paketinde düzeyler 0'dan numaralanır ve döngü şöyle okunur.

```go file=examples/A3/schreiersims/schreiersims.go region=sift
for i := start; i < len(c.Base); i++ {
    y := h[c.Base[i]]
    if !c.inOrbit(i, y) {
        return h, i // h is not in G_i
    }
    u := c.transversal(i, y)
    h = perm.Mul(u.Inv(), h) // now h fixes Base[i]
}
```

$g \in G$ ise $i$. adımdan önce $h$, $G_{i-1}$'dedir, bu yüzden $h(b_i) \in O_i$ olur. Adımdan sonra $h$, $b_i$'yi sabit bırakır ve $G_i$'dedir. Sonunda $h \in G_k = \{e\}$ olur. Tersine, eleme bütün düzeylerden geçer ve $h = e$ ile biterse şu eşitlik geçerlidir:
$$ g = u^{(1)} u^{(2)} \cdots u^{(k)} $$ {#eq:alt-sift-product}
Burada $u^{(i)}$, $i$. düzeyde kullanılan transversal elemanıdır, dolayısıyla $g \in G$'dir. @eq:alt-sift-product içindeki çarpanları $g$ belirler: $u^{(1)}$, $g(b_1)$ noktasına ait elemandır ve zincirde aşağı doğru böyle sürer. Yani $G$'nin her elemanının böyle tek bir yazılışı vardır. Bu, @prop:alt-chain-order için ikinci bir ispattır. $G$ ne kadar büyük olursa olsun, eleme $k$ adım sürer ve her adımda bir permütasyon çarpımı vardır.

## Schreier lemması

Bir zincir kurmak için her $G_i$ sabitleyeninin üreteçlerine ihtiyacımız var, ama bize yalnızca $G$'nin üreteçleri verilmiştir. Schreier lemması, grubun üreteçlerinden ve bir transversalden bir sabitleyenin üreteçlerini verir.

::: lemma lem:alt-schreier (Schreier lemması)
$H = \langle S \rangle$, $X$'in permütasyonlarından oluşan sonlu bir grup olsun, $b \in X$ olsun ve $O = H \cdot b$ olsun. Her $y \in O$ için $u_y \in H$, $u_y(b) = y$ koşulunu sağlasın ve $u_b = e$ olsun. O zaman $H_b$ sabitleyeni, şu [Schreier üreteçleri]{.idx} tarafından üretilir:
$$ u_{s(y)}^{-1}\, s\, u_y \qquad (s \in S,\ y \in O) . $$
:::

::: proof
Her Schreier üreteci $b$'yi sabit bırakır: $u_y$, $b$'yi $y$'ye götürür, sonra $s$, $y$'yi $s(y)$'ye götürür ve $u_{s(y)}^{-1}$, $s(y)$'yi $b$'ye geri götürür. Yani bunlar $H_b$'dedir.

Tersine, $h \in H_b$ olsun. $H$ sonlu olduğundan bir üretecin tersi onun bir kuvvetidir, bu yüzden $h = s_m \cdots s_2 s_1$ biçiminde yazılır; burada her $s_j$, $S$'nin bir elemanıdır. $y_0 = b$ ve $y_j = s_j(y_{j-1})$ olsun, böylece $y_m = h(b) = b$ olur. O zaman şu eşitlik geçerlidir:
$$ h = \bigl(u_{y_m}^{-1} s_m u_{y_{m-1}}\bigr) \cdots \bigl(u_{y_2}^{-1} s_2 u_{y_1}\bigr) \bigl(u_{y_1}^{-1} s_1 u_{y_0}\bigr) , $$
çünkü içteki $u_{y_j} u_{y_j}^{-1}$ çarpanları sadeleşir ve dıştaki çarpanlar $u_{y_m}^{-1} = u_b^{-1} = e$ ve $u_{y_0} = u_b = e$'dir. $y_j = s_j(y_{j-1})$ olduğundan her parantez bir Schreier üretecidir.
:::

::: lean lem:alt-schreier
:::

@fig:alt-stabilizer-chain içindeki küp için $b = 1$ alınırsa 8 tane $y$ noktası ve birkaç $s$ üreteci vardır, bu yüzden lemma mertebesi 3 olan $G_1$ grubunun birkaç düzine Schreier üretecini verir. Bunların çoğu $e$'dir ve diğerlerinin birçoğu tekrar eder. Schreier-Sims algoritması, gereksiz olanları eleme ile ayıklar.

## Algoritma

Algoritma $b_1, \dots, b_k$ taban noktalarının bir listesini ve her $i$ düzeyi için $G$'nin $b_1, \dots, b_{i-1}$ noktalarını sabit bırakan elemanlarından oluşan bir $S_i$ kümesini tutar. $H_i = \langle S_i \rangle$ olsun; yörüngesi $O_i = H_i \cdot b_i$, transversali de @alg:act-orbit algoritmasından gelir. Amaç, her $i$ için $H_i = G_{i-1}$ olmasıdır. $i$ düzeyinin her Schreier üreteci, $i + 1, \dots, k$ düzeylerinden elenince $e$ ile bitiyorsa, $i$ düzeyine tam deyin.

::: algorithm alg:alt-schreier-sims (Schreier-Sims)
Girdi: $X$'in permütasyonlarından oluşan bir $G$ grubunun üreteçleri. Çıktı: $G$'nin bir tabanı ve bir sabitleyen zinciri.

1. Her üretecin bir taban noktasını yerinden oynatması için taban noktalarını seçin. $S_1$ üreteçler olsun ve $S_i$, $b_1, \dots, b_{i-1}$ noktalarını sabit bırakan üreteçleri içersin.
2. Son düzey olan $i = k$ alın.
3. $i \geq 1$ iken:
   | $i$ düzeyi tamsa $i$'yi 1 azaltın. Değilse, elemesi $e$ ile bitmeyen, $i$ düzeyine ait bir Schreier üreteci alın. Elemenin $j > i$ düzeyinde durduğu $h$ elemanı, yani artık eleman, $r \neq e$ olsun. $j = k + 1$ ise, yani eleme her düzeyden geçtiyse, $r$'nin yerinden oynattığı bir noktayı yeni taban noktası $b_{k+1}$ olarak ekleyin. $r$'yi $S_{i+1}, \dots, S_j$ kümelerine ekleyin ve $i = j$ yapın.
4. Tabanı ve $S_i$ kümelerini döndürün.
:::

```go file=examples/A3/schreiersims/schreiersims.go region=schreiersims
i := len(c.Base) - 1
for i >= 0 {
    r, j, ok := c.schreier(i)
    if ok {
        i-- // level i is complete
        continue
    }
    if j == len(c.Base) {
        c.addLevel(moved(r)) // r fixes every base point
    }
    for l := i + 1; l <= j; l++ {
        c.Gens[l] = append(c.Gens[l], r)
        c.update(l)
    }
    i = j
}
```

*Neden çalışır.* $r$ artık elemanı $b_1, \dots, b_{j-1}$ noktalarını sabit bırakır, bu yüzden $S_{i+1}, \dots, S_j$ kümelerine katılabilir. Döngü $i$ düzeyinden çıktığında $i, \dots, k$ düzeyleri tamdır. Alttan başlayan tümevarımla, $i + 1, \dots, k$ düzeyleri o zaman $H_{i+1}$'in bir sabitleyen zincirini oluşturur, bu yüzden bunlardan eleme $H_{i+1}$'e üyeliği test eder. $i$ düzeyinin tam olması her Schreier üretecinin $H_{i+1}$'de olduğunu söyler, bu yüzden @lem:alt-schreier gereğince $b_i$'nin $H_i$ içindeki sabitleyeni $H_{i+1}$'in içindedir. Öbür kapsama doğrudur, çünkü $S_{i+1}$'in elemanları $b_i$'yi sabit bırakır ve $H_i$'dedir. Döngü bittiğinde $H_1 = G$ olur ve her düzey tamdır, yani $G$'nin bir sabitleyen zincirine sahibiz.

*Neden durur.* Eklenen bir $r$, elemesinin durduğu $j$ düzeyinde $H_j$'de değildir; ya da $j = k + 1$ olur ve $H_{k+1}$, $\{e\}$ idi. Yani her adım $H_j$ gruplarından birini kesin olarak büyütür ve hiçbirini küçültmez. Taban noktaları farklı olduğu için en çok $|X|$ düzey vardır ve her $|H_j|$, $|G|$'yi böler. Yani döngü durur.

`schreiersims` paketinin `New` fonksiyonu algoritmayı çalıştırır, `Order` ise @prop:alt-chain-order gereğince yörünge büyüklüklerinin çarpımını döndürür. `Contains` bir permütasyonu eler.

## Bulmacalar, hesaplanmış

`TestRubik` testi, @fig:alt-rubik-net içindeki altı yüz çevirmesi için zinciri kurar. Tabanda 18 yüzeycik vardır ve temel yörüngelerin büyüklükleri şunlardır:
$$ 24,\ 21,\ 18,\ 15,\ 24,\ 12,\ 9,\ 6,\ 22,\ 20,\ 18,\ 16,\ 14,\ 12,\ 10,\ 8,\ 6,\ 2 . $$
Çarpımları $43\,252\,003\,274\,489\,856\,000$ eder, yani @sec:alt-puzzles kısmındaki sınır küp grubunun mertebesidir. Test ayrıca $(1\ 9\ 35)$ bükülmesini ve $(2\ 34)$ çevirmesini eler ve değişmezlerin söylediği gibi bunların grupta olmadığını bulur. Kontrol olarak, $U$ ile sağ yüz çevirmesinin komütatörünün $e$'ye elendiğini doğrular. Küçük bir bilgisayarda test yaklaşık bir saniyede çalışır.

`TestFifteen` testi, boşluğun dokuz tane 2'ye 2'lik blok çevresindeki dokuz döngüsünü alır; her biri boşluğun başlangıç yerinden oraya yürünüp geri dönülerek elde edilir, tıpkı @sec:alt-puzzles kısmındaki gibi. Her döngü, taşların bir 3-devridir. Zincir $15!/2 = 653\,837\,184\,000$ mertebesini verir. Yani döngüler, @prop:alt-fifteen-puzzle gereğince 15 taş hücresinin çift permütasyonlarından oluşan ve mertebesi $|A_{15}|$ olan bir grup üretir ve bu grup $A_{15}$'tir. Boşluk başlangıç yerindeyken her çift dizilişe ulaşılabilir, tek olanlara ulaşılamaz.

Aynı paket bu bölümün daha küçük olgularını da kontrol eder: $n \leq 9$ için $\langle (1\ 2), (1\ 2\ \dots\ n) \rangle$ grubunun mertebesi $n!$'dir, $(1\ 2\ k)$ 3-devirleri mertebesi $n!/2$ olan bir grup üretir ve dihedral grubun mertebesi $2n$'dir. Algoritmanın rastgele elemanlı ve işin miktarı için daha iyi sınırlı modern biçimleri, Seress'in kitabının [@seress2003] konusudur.

::: check chk:alt-schreier-sims
1. Bir permütasyon grubunun yörünge büyüklükleri 5, 4, 3 olan bir sabitleyen zinciri var. Mertebesi kaçtır? 5 noktanın permütasyonlarından oluşan hangi grup olabilir?
2. @fig:alt-stabilizer-chain içindeki küpte, 2. köşenin $G_1$ altındaki yörüngesi neden $\{2, \dots, 8\}$'in tamamı değildir?
3. @lem:alt-schreier içinde $H = \langle (1\ 2\ 3) \rangle$ ve $b = 1$ olsun; $u_1 = e$, $u_2 = (1\ 2\ 3)$ ve $u_3 = (1\ 3\ 2)$ alın. Üç Schreier üretecini hesaplayın.
:::
