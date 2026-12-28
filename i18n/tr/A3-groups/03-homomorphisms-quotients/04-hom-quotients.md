---
title: Bölüm grupları
source: content/A3-groups/03-homomorphisms-quotients/04-hom-quotients.md
source_hash: "226555fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_3$ tablosunu, satırları ve sütunları $A_3$ alt grubunun yan kümelerine göre sıralayarak yazın ve her elemanı yan kümesine göre renklendirin. Tablo, her biri tek renkli dört bloğa ayrılır (@fig:hom-coset-blocks). Demek ki bir çarpımın yan kümesi yalnızca çarpanların yan kümelerine bağlıdır ve bloklar, iki elemanlı bir grubun tablosu gibi çarpılır. Bunun yerine $\langle (1\ 2) \rangle$ alt grubunun yan kümelerine göre sıralarsanız bloklarda karışık renkler görürsünüz. Aradaki fark normalliktir.

::: figure fig:hom-coset-blocks {fig=a3-hom-coset-blocks width=0.95}
$S_3$ tablosu, her eleman yan kümesine göre renklendirilmiş. Solda: normal alt grup $A_3$'ün yan kümelerine göre sıralanınca tablo, tek renkli $3 \times 3$ bloklara ayrılır. Sağda: normal olmayan $\langle (1\ 2) \rangle$ alt grubunun sol yan kümelerine göre sıralanınca birkaç $2 \times 2$ bloğun içinde iki ya da üç renk bulunur.
:::

## Yan kümeleri çarpmak

İki yan kümeyi $(aN)(bN) = abN$ kuralıyla çarpmak istiyoruz. Bu kural, @prop:cos-cosets-partition önermesindeki denklik bağıntısının $G/N$ bölüm kümesi üzerinde verilmiş bir kuraldır. @prop:well-defined-quotient-map gereğince bu kural, ancak ve ancak $a$ ve $b$ temsilcilerinin seçiminden bağımsızsa bir fonksiyondur.

::: proposition prop:hom-quotient-group (Bölüm grubu)
$N$, $G$'nin bir alt grubu olsun ve $G/N$ onun sol yan kümelerinin kümesi olsun.

1. $(aN)(bN) = abN$ kuralı, ancak ve ancak $N$ normalse iyi tanımlıdır.
2. $N$ normalse $G/N$, bu kuralla bir gruptur. Birim eleman $N = eN$'dir ve $(aN)^{-1} = a^{-1}N$'dir. $G$ sonluysa $|G/N| = [G : N] = |G|/|N|$ olur.
:::

::: proof
1. $N$ normal olsun ve $a' = an$ ile $b' = bm$ başka temsilciler olsun; burada $n$ ve $m$, $N$'dedir. O zaman
$$ a'b' = anbm = ab\,(b^{-1}nb)\,m . $$
$b^{-1}nb$ elemanı normallik gereğince $N$'dedir, dolayısıyla $a'b' \in abN$ ve $a'b'N = abN$ olur. Tersine, kuralın iyi tanımlı olduğunu varsayalım. $G$'den bir $g$ ve $N$'den bir $n$ alın. $nN$ ve $eN$ yan kümeleri eşittir, bu yüzden $(nN)(g^{-1}N) = (eN)(g^{-1}N)$ olur, yani $ng^{-1}N = g^{-1}N$. Buradan @prop:cos-cosets-partition önermesinin 3. maddesi gereğince $g n g^{-1} \in N$ bulunur ve @prop:hom-normal-test gereğince $N$ normaldir.
2. Aksiyomlar $G$'nin aksiyomlarından gelir: $(aN)\big((bN)(cN)\big) = a(bc)N = (ab)cN = \big((aN)(bN)\big)(cN)$, $(eN)(aN) = aN = (aN)(eN)$ ve $(aN)(a^{-1}N) = eN = (a^{-1}N)(aN)$. Mertebe yan kümelerin sayısıdır ve Lagrange teoremi (@thm:cos-lagrange) $|G|/|N|$ değerini verir.
:::

::: lean prop:hom-quotient-group
:::

::: definition def:hom-quotient-group (Bölüm grubu)
$N$, $G$'nin normal bir alt grubu olsun. @prop:hom-quotient-group içindeki $G/N$ grubuna $G$'nin $N$'ye göre **bölüm grubu** (quotient group) denir ve “$G$ modulo $N$” diye okunur. $\pi : G \to G/N$, $\pi(a) = aN$ dönüşümüne bölüm dönüşümü denir.
:::

::: lean def:hom-quotient-group
:::

Bölüm dönüşümü bir homomorfizmadır, çünkü $\pi(ab) = abN = (aN)(bN)$. Bu dönüşüm örtendir ve çekirdeği $aN = N$ olan $a$'ların kümesidir, yani $N$'dir. @prop:hom-kernel-normal ile birlikte bu, normal alt grupların ikinci bir betimlemesini verir: normal alt gruplar tam da homomorfizmaların çekirdekleridir.

$+$ ile yazılan bir grupta yan kümeler $a + N$ biçimindedir ve kural $(a + N) + (b + N) = (a + b) + N$ olarak okunur. Bir değişmeli grubun her alt grubu normaldir, dolayısıyla her alt grup bir bölüm verir.

## Örnekler

::: example ex:hom-quotients (Bölüm grupları)
1. $\mathbb{Z}$'nin $n\mathbb{Z}$'ye göre $\mathbb{Z}/n\mathbb{Z}$ bölümünün yan kümeleri $a + n\mathbb{Z}$'dir. Bunlar F1'deki kalan sınıflarıdır ve toplam, @ex:rel-addition-mod-n örneğindeki $(a + n\mathbb{Z}) + (b + n\mathbb{Z}) = (a + b) + n\mathbb{Z}$ toplamıdır. Bu yüzden $n$ modülünde tam sayılar için $\mathbb{Z}/n$ yazarız.
2. $R = \langle r \rangle$ dönmeleri, $D_n$'in iki yan kümeli normal bir alt grubunu oluşturur: dönmeler ve yansımalar. $D_n/R$ içinde yansımaların yan kümesinin kendisiyle çarpımı $R$'dir: iki yansıma bir dönme yapar. Demek ki $D_n/R$ mertebesi 2 olan bir gruptur.
3. $D_4$'te $Z = \{e, r^2\}$ merkezinin dört yan kümesi vardır: $Z$, $rZ$, $sZ$ ve $rsZ$. Her birinin karesi $Z$'dir, çünkü $r^2$, $s^2$ ve $(rs)^2$ elemanları $Z$'dedir. Demek ki $D_4/Z$, her elemanın kendi tersi olduğu mertebesi 4 olan bir gruptur: Klein dörtlü grubu. @fig:hom-opening içindeki resim bu grubun tablosunu $D_4$ tablosunun blokları olarak gösterir.
4. $\mathbb{R}/\mathbb{Z}$ bölümünün, $[0, 1)$ aralığındaki her $x$ için bir tane olmak üzere $x + \mathbb{Z}$ yan kümeleri vardır. Toplam, iki sayıyı toplar ve tam kısmı atar: $(0.7 + \mathbb{Z}) + (0.6 + \mathbb{Z}) = 0.3 + \mathbb{Z}$. @fig:hom-circle-quotient içindeki resimde doğru, uzunluğu 1 olan bir çembere sarılır, böylece her yan küme tek bir nokta olur.
5. $\mathbb{Z}/12$ grubunun $\{0, 4, 8\}$ alt grubuna göre bölümünün, @fig:hom-fibres içindeki dört yan kümesi vardır ve 1'in yan kümesi bu grubu üretir. Demek ki bu, mertebesi 4 olan bir devirli gruptur.
:::

::: figure fig:hom-circle-quotient {fig=a3-hom-circle-quotient width=0.7}
Uzunluğu 1 olan bir çembere sarılmış gerçek doğru. $\mathbb{Z}$'nin bir yan kümesine ait $0.25$, $1.25$ ve $2.25$ noktaları çemberin tek bir noktasına gider. Başka bir yan kümeye ait $0.6$, $1.6$ ve $2.6$ noktaları da öyle. Bu çember $\mathbb{R}/\mathbb{Z}$'dir.
:::

::: pitfall pit:hom-quotient-not-subgroup (Bölüm bir alt grup değildir)
$G/N$'nin elemanları $G$'nin alt kümeleridir, $G$'nin elemanları değil. Bu yüzden $G/N$, $G$'nin bir alt grubu değildir. Bir bölüm, $G$'de bulunmayan özelliklere de sahip olabilir. $S_3/A_3$ değişmelidir, $S_3$ ise değildir. $\mathbb{Z}/n$ bölümü sonludur ve her elemanının mertebesi sonludur; oysa $\mathbb{Z}$'de $0$ dışında mertebesi sonlu olan eleman yoktur.
:::

## Bir bölümün tablosu

Bir program, $G/N$ tablosunu $G$ tablosundan kurar. $N$'nin yan kümelerini listeler, numaralandırır ve ilk elemanları çarpar.

::: algorithm alg:hom-quotient-table (Bir bölümün tablosu)
Girdi: sonlu bir $G$ grubunun tablosu ve normal bir $N$ alt grubu. Çıktı: $N$'nin yan kümeleri ve $G/N$ tablosu.

1. $C_0 = N, C_1, \dots, C_{m-1}$ sol yan kümelerini listeleyin ve her $x$ elemanının yan kümesinin $\mathrm{class}(x)$ numarasını kaydedin.
2. Her $i$, $j$ çifti için $a$, $C_i$'nin ilk elemanı ve $b$, $C_j$'nin ilk elemanı olsun.
3. | Tablonun $(i, j)$ elemanını $\mathrm{class}(ab)$ olarak belirleyin.
:::

```go file=examples/A3/quotient/quotient.go region=quotient
q = make([][]int, len(cosets))
for i, c := range cosets {
    q[i] = make([]int, len(cosets))
    for j, d := range cosets {
        q[i][j] = class[t[c[0]][d[0]]] // (aN)(bN) = abN
    }
}
```

@prop:hom-quotient-group gereğince, $N$ normal olduğu için ilk elemanlar, diğer elemanlarla aynı cevabı verir. Paketin `WellDefined` fonksiyonu bunu her seçim için denetler ve $S_3$, $D_4$, $A_4$ ve $S_4$'ün bütün alt gruplarında normallik testiyle aynı sonucu verir. $D_4$ ve merkezi için program, @fig:hom-opening içindeki resimdeki gibi Klein dörtlü grubunun tablosunu döndürür.

::: check chk:hom-quotients
1. $\mathbb{Z}/12$ grubunun $\{0, 4, 8\}$ alt grubuna göre bölümünün tablosunu yazın.
2. $\mathbb{R}/\mathbb{Z}$ içinde $0.75 + \mathbb{Z}$ elemanının mertebesi nedir? Mertebesi sonsuz olan bir eleman var mı?
3. $Q_8/\{1, -1\}$ içinde $(i\{1, -1\})(j\{1, -1\})$ çarpımını ve her yan kümenin karesini hesaplayın.
:::
