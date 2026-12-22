---
title: İnversiyonlar ve Lehmer kodu
source: content/D2-combinatorics/03-permutation-statistics/02-pst-inversions.md
source_hash: "bb26a9df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir inversiyon, yanlış sırada duran bir eleman çiftidir. A1, bir permütasyonun işaretini inversiyonlarının sayısının paritesiyle tanımlar; D1 ise eklemeli sıralamanın işini ölçmek için onları sayar. Bu kısım inversiyonların dağılımını bulur. Her yer için bir basamağı olan bir kod, sayımı bir çarpıma çevirir ve bu çarpım üreteç polinomudur.

## İnversiyonlar

::: definition def:pst-inversion (İnversiyon)
$i < j$ ve $w_i > w_j$ olan bir $(i, j)$ yer çiftine $w = w_1 \cdots w_n$ permütasyonunun bir **inversiyon**u (inversion) denir. $w$'nin inversiyon sayısını $\operatorname{inv}(w)$ ile yazarız.
:::

::: lean def:pst-inversion
:::

Birim permütasyonun hiç inversiyonu yoktur. $n (n - 1) \cdots 1$ permütasyonunda $\binom{n}{2}$ çiftin hepsi inversiyondur ve bu kadar çok inversiyonu olan tek permütasyon budur. @fig:pst-inversion-diagram içindeki resim, $w = 35142$ permütasyonunun inversiyonlarını iki biçimde gösterir. $w$'nin grafiğinde her inversiyon, soldaki noktası daha yüksekte olan bir nokta çiftidir. Yerlerden değerlere giden iplerde ise her inversiyon, A1'deki gibi (@def:permutation-sign) bir kesişmedir.

::: figure fig:pst-inversion-diagram {fig=d2-pst-inversion-diagram width=1.0}
$w = 35142$ permütasyonunun altı inversiyonu, renkli. Solda: $(i, w_i)$ noktaları; her inversiyon soldan sağa inen bir doğru parçasıdır. Sağda: $i$ yerinden $w_i$ değerine giden ip; iki ip ancak ve ancak yerleri bir inversiyon oluşturuyorsa kesişir.
:::

A1, $\operatorname{sgn} w = (-1)^{\operatorname{inv}(w)}$ diye tanımlar. D1 Bölüm 8, $w$'yi devirlerin çarpımı olarak yazar. Sonraki önerme iki bakışı birleştirir.

::: proposition prop:pst-sign-inversions (İnversiyonlarla ve devirlerle işaret)
Her $w \in S_n$ için,
$$ \operatorname{sgn} w = (-1)^{\operatorname{inv}(w)} = (-1)^{n - \operatorname{cyc}(w)} . $$ {#eq:pst-sign}
:::

::: proof
İlk eşitlik A1'deki tanımdır. İkincisi için $w'$, $w$'nin $a$ ve $b$ yerlerindeki elemanlarının yer değiştirmesiyle elde edilen permütasyon olsun, yani $w' = w \circ (a \; b)$. @lem:sign-exchange gereğince $(-1)^{\operatorname{inv}(w')} = -(-1)^{\operatorname{inv}(w)}$. $\operatorname{cyc}(w') = \operatorname{cyc}(w) \pm 1$ olduğunu gösteririz.

$a$ ve $b$, $w$'nin aynı devrinde yer alıyorsa bu devri $(a \; x_1 \cdots x_r \; b \; y_1 \cdots y_s)$ diye yazın. O zaman $w'(a) = w(b) = y_1$ ve $w'(b) = w(a) = x_1$ olur ve $w'$ başka her yerde $w$ ile aynıdır. Böylece $w'$'nin bir devir yerine $(a \; y_1 \cdots y_s)$ ve $(b \; x_1 \cdots x_r)$ olmak üzere iki devri vardır. $a$ ve $b$ farklı devirlerde yer alıyorsa aynı hesap tersten okunduğunda onları tek bir devirde birleştirir. Her iki durumda da $(-1)^{n - \operatorname{cyc}}$ işaret değiştirir.

Her $w$, birim permütasyondan iki elemanın yer değiştirmeleriyle, örneğin bir sıralamayla elde edilir. İkinci eşitliğin iki tarafı da birim permütasyonda 1'dir ve her yer değiştirmede ikisi de işaret değiştirir. Dolayısıyla her $w$ için eşittirler.
:::

::: lean prop:pst-sign-inversions
:::

Önerme, $w$'nin işaretinin $n$ eksi devir sayısının paritesi olduğunu söyler; yani uzunluğu $\ell$ olan bir devir $(-1)^{\ell - 1}$ katkısı yapar. $w = 35142$ için devirler $(1 \; 3)(2 \; 5)(4)$'tür ve $5 - 3 = 2$ ile $\operatorname{inv}(w) = 6$ sayılarının ikisi de çifttir.

## Lehmer kodu

::: definition def:pst-lehmer-code (Lehmer kodu)
$c_i$, $w_j < w_i$ olan $j > i$ yerlerinin sayısı olmak üzere, $L(w) = (c_1, \dots, c_n)$ dizisine $w \in S_n$ permütasyonunun **Lehmer kodu** (Lehmer code) denir.
:::

::: lean def:pst-lehmer-code
:::

Yani $c_i$, sol ucu $i$ yerinde olan inversiyonları sayar ve şu eşitlik vardır:
$$ \operatorname{inv}(w) = c_1 + c_2 + \dots + c_n . $$ {#eq:pst-inv-code}
$i$'den sonra $n - i$ yer vardır, bu yüzden $0 \le c_i \le n - i$ olur. $w = 35142$ için kod $(2, 3, 0, 1, 0)$'dır: 3'ten sonra ondan küçük 1 ve 2 elemanları gelir, 5'ten sonra 1, 4 ve 2 gelir ve böyle devam eder.

::: proposition prop:pst-lehmer-bijection (Lehmer kodu bir eşlemedir) {lean="none: no Lehmer code in Mathlib; injectivity is a long proof"}
$w \mapsto L(w)$ dönüşümü, $S_n$ kümesinden $0 \le c_i \le n - i$ koşulunu sağlayan $(c_1, \dots, c_n)$ tam sayı dizilerinin kümesine bir eşlemedir.
:::

::: proof
Her iki kümenin de $n!$ elemanı vardır, çünkü $c_i$ için $n - i + 1$ seçenek vardır. Bu yüzden $c = L(w)$ kodundan $w$'yi geri bulmak yeter. $w_i, w_{i+1}, \dots, w_n$ elemanları, $w_1, \dots, w_{i-1}$ tarafından kullanılmamış değerlerdir. Bunların tam olarak $c_i$ tanesi, yani $i$ yerinden sonra gelenler, $w_i$'den küçüktür. Dolayısıyla $w_i$, kendisinden küçük kullanılmamış değerlerin sayısı tam olarak $c_i$ olan değerdir ve $c$ önce $w_1$'i, sonra $w_2$'yi ve böyle devam ederek $w$'yi belirler.
:::

İspat bir algoritmadır. @fig:pst-lehmer onu $c = (2, 3, 0, 1, 0)$ üzerinde çalıştırır.

::: algorithm alg:pst-lehmer (Lehmer kodundan bir permütasyon)
1. girdi: $0 \le c_i \le n - i$ olan bir $(c_1, \dots, c_n)$ dizisi
2. $F \leftarrow (1, 2, \dots, n)$, artan sırada serbest değerler
3. $i = 1, 2, \dots, n$ için:
4. | $w_i \leftarrow$ $F$'nin $c_i + 1$ konumundaki elemanı
5. | $w_i$'yi $F$'den çıkarın
6. $w_1 \cdots w_n$'yi döndürün
:::

```go file=examples/D2/permstat/permstat.go region=lehmer
free := make([]int, n) // the values not used yet, in increasing order
for i := range free {
    free[i] = i + 1
}
w := make([]int, n)
for i, ci := range c {
    w[i] = free[ci] // the value with ci smaller free values
    free = append(free[:ci], free[ci+1:]...)
}
```

::: figure fig:pst-lehmer {fig=d2-pst-lehmer width=0.95}
$(2, 3, 0, 1, 0)$ Lehmer kodunun çözülmesi. $i$ satırı serbest değerleri gösterir; renkli kutunun solunda $c_i$ serbest değer vardır ve bu kutu $w_i$ olur. Sonuç $w = 35142$'dir.
:::

Kod sırayı da korur: sözlük sırasında $w$, $v$'den önce geliyorsa $L(w)$ de $L(v)$'den önce gelir. Gerçekten, $w$ ile $v$'nin farklı olduğu ilk yer, kodlarının farklı olduğu ilk yerdir ve orada küçük olan elemanın kendinden küçük serbest değerleri daha azdır. Dolayısıyla $w$'nin $S_n$'nin sözlük sıralı listesindeki, 0'dan başlayarak sayılan sıra numarası şudur:
$$ c_1 (n - 1)! + c_2 (n - 2)! + \dots + c_{n-1} 1! , $$
bu, sıra numarasını [faktöriyel sayı sistemi]{.idx}nde yazar. `TestLehmer` testi, $n \le 7$ için eşlemeyi, @eq:pst-inv-code eşitliğini ve sırayı kontrol eder.

## Üreteç polinomu

::: theorem thm:pst-inversion-gf (İnversiyon polinomu) {lean="none: needs the insertion bijection on `Perm (Fin n)`"}
Her $n \ge 1$ için,
$$ \sum_{w \in S_n} q^{\operatorname{inv}(w)} = (1)(1 + q)(1 + q + q^2) \cdots (1 + q + \dots + q^{n-1}) . $$ {#eq:pst-inversion-gf}
:::

::: proof
@eq:pst-inv-code ve @prop:pst-lehmer-bijection gereğince şu eşitlik vardır:
$$ \sum_{w \in S_n} q^{\operatorname{inv}(w)} = \sum_{c_1 = 0}^{n-1} \sum_{c_2 = 0}^{n-2} \cdots \sum_{c_n = 0}^{0} q^{c_1 + c_2 + \dots + c_n} = \prod_{i=1}^{n} \bigl(1 + q + \dots + q^{n-i}\bigr) . $$
$i$ için olan çarpanın $n - i + 1$ terimi vardır. $i = n$'den $i = 1$'e doğru okununca çarpanlar @eq:pst-inversion-gf içindeki çarpanlardır.
:::

$n = 4$ için çarpım $(1 + q)(1 + q + q^2)(1 + q + q^2 + q^3) = 1 + 3q + 5q^2 + 6q^3 + 5q^4 + 3q^5 + q^6$ olur; bunlar @fig:pst-opening içindeki resmin satır büyüklükleridir. Polinom simetriktir: $q^k$ ile $q^{\binom{n}{2} - k}$ terimlerinin katsayıları aynıdır. Bunu $w \mapsto w_n \cdots w_1$ dönüşümü gösterir, çünkü bu dönüşüm doğru sıradaki her çifti yanlış sıradaki bir çifte çevirir. `TestInversionAndMajor` testi, $n \le 9$ için çarpımı $S_n$ üzerindeki sayımla karşılaştırır.

## Kabarcık sıralaması

[Kabarcık sıralaması]{.idx} listeyi tekrar tekrar baştan sona geçer ve yanlış sırada olan iki komşunun her seferinde yerini değiştirir. @fig:pst-bubble-sort içindeki resim bunu $4132$ üzerinde gösterir.

```go file=examples/D2/permstat/permstat.go region=bubble
for pass := len(a) - 1; pass > 0; pass-- {
    for i := 0; i < pass; i++ {
        if a[i] > a[i+1] { // an inversion of neighbours
            a[i], a[i+1] = a[i+1], a[i]
            swaps++
        }
    }
}
```

::: figure fig:pst-bubble-sort {fig=d2-pst-bubble-sort width=1.0}
$4132$ üzerinde kabarcık sıralaması, yükseklikleri $w_i$ olan çubuklarla çizilmiştir. Renkli çubuklar bir sonraki adımda yer değiştirir. Her yer değiştirme bir inversiyonu ortadan kaldırır, bu yüzden $\operatorname{inv}(4132) = 4$ yer değiştirme vardır.
:::

$w_i > w_{i+1}$ olan iki komşunun yer değiştirmesi, @lem:sign-exchange ispatındaki gibi $(i, i + 1)$ inversiyonunu ortadan kaldırır ve başka hiçbir çifti değiştirmez. Yani kabarcık sıralaması tam olarak $\operatorname{inv}(w)$ yer değiştirme yapar; bu, @prop:asy-insertion-cost önermesindeki eklemeli sıralamanın kaydırma sayısıyla aynıdır. Yalnızca komşuların yerini değiştiren hiçbir yöntem daha iyisini yapamaz, çünkü böyle her yer değiştirme $\operatorname{inv}$ değerini 1 değiştirir. Dolayısıyla $\operatorname{inv}(w)$, $w$'yi sıralayan komşu yer değiştirmelerinin en küçük sayısıdır. Grup diliyle bu, $w$'nin $(i \; i + 1)$ transpozisyonlarının bir çarpımı olarak uzunluğudur.

::: check chk:pst-inversions
1. $w = 2413$ permütasyonunun Lehmer kodunu bulun ve @eq:pst-inv-code eşitliğini kontrol edin.
2. $[5]$ kümesinin hangi permütasyonunun Lehmer kodu $(4, 0, 2, 0, 0)$'dır? Kaç inversiyonu vardır?
3. @eq:pst-sign eşitliğini $w = 2413$ için kontrol edin: devirlerini sayın.
:::
