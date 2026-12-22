---
title: Fonksiyonlar, alt kümeler ve kelimeler
source: content/D1-discrete-mathematics/01-counting/04-functions-subsets-words.md
source_hash: "7589f558"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bisiklet kilidinin üç çarkı vardır ve her çarkta 0'dan 9'a kadar basamaklar bulunur. Kilidin bir ayarı, 0 4 7 gibi üç basamaklık bir listedir ve çarpma ilkesi $10^3 = 1000$ ayar olduğunu söyler. Basamaklar tekrarlanabilir ve sıra önemlidir: 0 4 7 ile 7 4 0 farklı kilitleri açar. Bu türden listeler sayma işinde her yerde karşımıza çıkar, bu yüzden onlara bir ad veririz.

::: definition def:word (Kelime)
$A$, [alfabe]{.idx} adı verilen sonlu bir küme ve $k \ge 0$ bir tam sayı olsun. $A$ üzerinde uzunluğu $k$ olan bir **kelime** (word), $A$'nın elemanlarından oluşan ve $a_1a_2 \cdots a_k$ biçiminde yazılan $(a_1, a_2, \dots, a_k)$ listesidir. Bu kelimelerin kümesi $A^k$'dir. $k = 0$ için tek bir kelime, [boş kelime]{.idx} vardır.
:::

::: lean def:word
:::

Kilidin ayarları, $\{0, 1, \dots, 9\}$ üzerinde uzunluğu 3 olan kelimelerdir. Uzunluğu 3 olan [ikili kelime]{.idx}ler, $\{0, 1\}$ üzerindeki kelimelerdir: 000, 001, 010, 011, 100, 101, 110, 111. Bir DNA zinciri, $\{\mathrm{A}, \mathrm{C}, \mathrm{G}, \mathrm{T}\}$ üzerinde bir kelimedir. Örnek olmayan bir durum: $\{0, 4, 7\}$ kümesi bir kelime değildir, çünkü sırası yoktur ve $\{0, 4, 7\} = \{7, 4, 0\}$.

$a_1 \cdots a_k$ kelimesi, $[k]$ kümesinden $A$ kümesine giden $i \mapsto a_i$ fonksiyonuyla aynı şeydir. F1 Bölüm 5 bir diziyi böyle okur. Yani kelimeleri saymak, fonksiyonları saymanın bir durumudur.

## Fonksiyonları saymak

@fig:function-arrows, $\{1, 2\}$ kümesinden $\{a, b, c\}$ kümesine giden bütün fonksiyonları gösterir. Her biri 1'i bir yere, 2'yi de bir yere gönderir. Fonksiyonu $f(1)f(2)$ kelimesi olarak yazın. $aa, ab, \dots, cc$ olan dokuz kelime, $\{a, b, c\}$ üzerinde uzunluğu 2 olan bütün kelimelerdir ve bunlardan $3 \cdot 3 = 9$ tane vardır.

::: figure fig:function-arrows {fig=d1-function-arrows width=0.95}
$\{1, 2\}$ kümesinden $\{a, b, c\}$ kümesine giden dokuz fonksiyon, her biri $f(1)f(2)$ kelimesiyle adlandırılmıştır. 1 elemanının gidebileceği üç yer vardır ve bunların her biri için 2 elemanının da gidebileceği üç yer vardır.
:::

::: theorem thm:count-functions (Fonksiyonları saymak)
$A$ ve $B$ sonlu kümeler olsun ve $\lvert A \rvert = m$, $\lvert B \rvert = n$ olsun. $A$'dan $B$'ye giden bütün fonksiyonların kümesi $B^A$'nın $n^m$ elemanı vardır. Özel olarak $\lvert A^k \rvert = \lvert A \rvert^k$ olur.
:::

::: proof
$A$'nın elemanlarını $a_1, \dots, a_m$ diye sıralayın. Bir $f \colon A \to B$ fonksiyonu $(f(a_1), \dots, f(a_m))$ listesini verir ve $B$'nin elemanlarından oluşan her $(b_1, \dots, b_m)$ listesi tek bir fonksiyondan gelir: $f(a_i) = b_i$ olan fonksiyondan. Yani $f \mapsto (f(a_1), \dots, f(a_m))$, $B^A$ kümesinden $B$ üzerinde uzunluğu $m$ olan listelerin kümesine birebir örten bir fonksiyondur. Böyle bir listenin her yerinde, diğer yerlerde ne olursa olsun, $n$ seçenek vardır. Bu yüzden çarpma ilkesi (@thm:product-rule) $n^m$ liste sayar. @prop:cnt-same-size gereğince $\lvert B^A \rvert = n^m$ bulunur. $A$ üzerinde uzunluğu $k$ olan kelimeler $[k]$'den $A$'ya giden fonksiyonlardır, dolayısıyla $\lvert A^k \rvert = \lvert A \rvert^k$.
:::

::: lean thm:count-functions
:::

Teorem, $B^A$ gösterimini açıklar: büyüklüğü $\lvert B \rvert^{\lvert A \rvert}$'dır. Yöne dikkat edin: taban, hedef kümenin büyüklüğüdür. 3 elemanlı bir kümeden 4 elemanlı bir kümeye giden bir fonksiyon, her biri 4 seçenekli 3 seçim yapar. Dolayısıyla böyle $4^3 = 64$ fonksiyon vardır. Ters yönde ise $3^4 = 81$ fonksiyon vardır.

Küçük durumlar da aynı kuralı izler. $A = \varnothing$ ise $A$'dan $B$'ye giden tek bir fonksiyon, boş fonksiyon vardır ve $n^0 = 1$ olur. $A$ boş değilse ve $B = \varnothing$ ise hiç fonksiyon yoktur ve $m \ge 1$ için $0^m = 0$ olur. $A = B = \varnothing$ durumunda bir fonksiyon vardır. Sayma işinde $0^0 = 1$ alınmasının nedeni budur.

## Alt kümeleri saymak

Bir $A$ kümesinin her $S$ alt kümesi, her eleman için evet ya da hayır cevaplı bir soruyu yanıtlar: bu eleman $S$'de mi? Evet için 1, hayır için 0 yazın. $A = [3]$ için $\{1, 3\}$ alt kümesi 101 kelimesi olur ve boş küme 000 olur. @fig:subsets-bits, $[3]$ kümesinin sekiz alt kümesinin hepsini kelimeleriyle birlikte gösterir.

::: figure fig:subsets-bits {fig=d1-subsets-bits width=0.7}
$\{1, 2, 3\}$ kümesinin sekiz alt kümesi ve ikili kelimeleri. Kelimenin $i$. konumu ancak ve ancak $i$ alt kümedeyse 1'dir (dolu hücre). Satırlar, sağdan sola okunan 0'dan 7'ye kadar ikili sayıları izler, yani @alg:enumerate-subsets sırasını.
:::

“$S$'de ise 1, değilse 0” kuralı, $S$'nin [gösterge fonksiyonu]{.idx}dur: $x \in S$ için $\chi_S(x) = 1$ ve $x \notin S$ için $\chi_S(x) = 0$ olan $\chi_S \colon A \to \{0, 1\}$ fonksiyonu.

::: theorem thm:count-subsets (Alt kümeleri saymak)
$A$, $n$ elemanlı sonlu bir küme olsun. Onun [[power-set|kuvvet kümesi]] $\mathcal{P}(A)$'nın $2^n$ elemanı vardır.
:::

::: proof
$S \mapsto \chi_S$ dönüşümü, $A$'nın her alt kümesini $A$'dan $\{0, 1\}$'e giden bir fonksiyona gönderir. Bu fonksiyon birebir örtendir. Tersi, bir $g \colon A \to \{0, 1\}$ fonksiyonunu $\{x \in A : g(x) = 1\}$ alt kümesine gönderir ve iki dönüşüm birbirini geri alır: $\chi_S$'nin alt kümesi $S$'dir ve $\{x : g(x) = 1\}$ kümesinin göstergesi $g$'dir. @thm:count-functions gereğince $A$'dan $\{0, 1\}$'e giden $2^n$ fonksiyon vardır, dolayısıyla @prop:cnt-same-size gereğince $\lvert \mathcal{P}(A) \rvert = 2^n$.
:::

::: lean thm:count-subsets
:::

Alt kümeler üzerindeki koşullar çoğu zaman kelimenin sabit yerlerine dönüşür. $[10]$ kümesinin 1'i içeren ve 2'yi içermeyen alt kümelerinin kelimeleri 10 ile başlar. Diğer 8 yer serbesttir, dolayısıyla böyle $2^8 = 256$ alt küme vardır.

## Bir programla listelemek

@thm:count-subsets ispatı, alt kümeleri listelemenin de bir yöntemidir. 0'dan $2^n - 1$'e kadar olan sayıları gezin ve her birini ikili olarak okuyun: $i$. bit, $i + 1$ elemanının alt kümede olup olmadığını söyler.

::: algorithm alg:enumerate-subsets ($[n]$ kümesinin bütün alt kümeleri)
1. 0'dan $2^n - 1$'e kadar her $\mathit{mask}$ tam sayısı için:
2. $\quad S \gets \varnothing$
3. $\quad$ 0'dan $n - 1$'e kadar her $i$ için: $\mathit{mask}$'in $i$. biti 1 ise $S$'ye $i + 1$ ekleyin
4. $\quad$ $S$'yi yazdırın
:::

::: lean alg:enumerate-subsets
:::

```go file=examples/D1/enumerate/enumerate.go region=subsets
for mask := 0; mask < 1<<n; mask++ {
    s := []int{}
    for i := 0; i < n; i++ {
        if mask&(1<<i) != 0 { // bit i stands for the element i + 1
            s = append(s, i+1)
        }
    }
    all = append(all, s)
}
```

$m$ harfli bir alfabe üzerindeki kelimeler için, $k$ çarklı bir kilometre sayacını düşünün. Her adım son çarkı bir harf çevirir. Bir çark son harfi geçince ilk harfe döner ve solundaki çark bir harf ilerler. Liste, her çark aynı anda başa döndüğünde biter.

::: algorithm alg:cnt-enumerate-words (Uzunluğu $k$ olan bütün kelimeler)
1. $k$ çarkın her birini ilk harfe ayarlayın
2. tekrarlayın:
3. $\quad$ çarklardaki kelimeyi yazdırın
4. $\quad$ sağdan başlayarak, son harfi gösteren her çarkı ilk harfe geri çevirin
5. $\quad$ hiç çark kalmadıysa durun; yoksa sıradaki çarkı bir harf ilerletin
:::

::: lean alg:cnt-enumerate-words
:::

```go file=examples/D1/enumerate/enumerate.go region=words
for {
    for i, j := range idx {
        w[i] = alphabet[j]
    }
    all = append(all, string(w))
    i := k - 1
    for i >= 0 && idx[i] == m-1 {
        idx[i] = 0 // this wheel turns over to the first letter
        i--
    }
    if i < 0 {
        return all // every wheel turned over: the list is complete
    }
    idx[i]++
}
```

`examples/D1/enumerate/` içindeki testler, küçük durumlar için $2^n$ ve $m^k$ sayılarını kontrol eder ve hiçbir alt kümenin ve hiçbir kelimenin iki kez çıkmadığını kontrol eder. Bütün alt kümelerin listesi yalnızca küçük $n$ için kullanışlıdır: $n = 30$ için $10^9$'dan fazla alt küme vardır ve $n = 300$ için $2^{300}$ sayısı $10^{90}$'dan büyüktür. Sayma, liste yapmadan kaç nesne olduğunu bilmenin yoludur.

::: pitfall pit:cnt-direction (Taban ve üs)
$A$'dan $B$'ye giden fonksiyonların sayısı $\lvert B \rvert^{\lvert A \rvert}$'dır. Hızlı bir test yer değiştirmeyi yakalar: $\lvert A \rvert = 1$ ise bir fonksiyon, $B$'nin bir elemanının seçilmesidir, dolayısıyla sayı $\lvert B \rvert$ olmalıdır.
:::

::: pitfall pit:cnt-set-or-word (Kümeler ve kelimeler)
$\{1, 2\}$ alt kümesi ile $\{2, 1\}$ alt kümesi eşittir ama 12 ve 21 kelimeleri farklıdır. $[3]$ üzerinde uzunluğu 2 olan kelimeler 9 tanedir, $[3]$ kümesinin 2 elemanlı alt kümeleri ise 3 tanedir. Saymadan önce sıranın ve tekrarın önemli olup olmadığına karar verin.
:::

::: check chk:cnt-functions
1. 3 elemanlı bir kümeden 4 elemanlı bir kümeye kaç fonksiyon gider? Ters yönde kaç fonksiyon gider?
2. $[6]$ kümesinin kaç alt kümesi ne 1'i ne de 6'yı içerir?
3. $\{a, b, c\}$ üzerinde uzunluğu 5 olan kaç kelime $a$ ile başlar ve $a$ ile biter?
:::
