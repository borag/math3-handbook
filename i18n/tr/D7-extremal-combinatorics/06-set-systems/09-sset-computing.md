---
title: Küme sistemleriyle hesaplama
source: content/D7-extremal-combinatorics/06-set-systems/09-sset-computing.md
source_hash: "33b99858"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n \le 63$ olmak üzere $[n]$'nin bir alt kümesi tek bir makine kelimesine sığar: $x$ kümedeyse $x - 1$ numaralı bit 1'dir. O zaman kesişim, birleşim ve fark tek birer işlemdir ve kolleksikografik sıralama sayıların sıralamasıdır. Bu kısmın kodu `setsystems` paketindedir.

## Sonraki küme

Bütün $2^n$ kelimeyi denemeden, bütün $k$-kümeleri kolleksikografik sıralamayla nasıl listelersiniz? Bir kümeden sonra, büyük elemanlarda olabildiğince az değişen küme gelir.

::: algorithm alg:sset-colex (Kolleksikografik sıralamada sonraki küme)
*Girdi:* pozitif tam sayıların boş olmayan sonlu bir $A$ kümesi.

1. $x$, $A$'nın en küçük elemanı olsun ve $y \ge x$, $x, x + 1, \dots, y$ sayılarının hepsi $A$'da olacak şekildeki en büyük sayı olsun.
2. $x, \dots, y$ sayılarını $A$'dan çıkarın ve $y + 1$'i ekleyin.
3. En küçük $y - x$ pozitif tam sayıyı ekleyin.

*Çıktı:* $\lvert A \rvert$ elemanlı kümeler arasında $A$'dan sonra gelen küme.
:::

*Bu neden doğrudur.* Çıktı $B$ olsun. $B$'nin büyüklüğü $A$'nınkiyle aynıdır ve $A < B$ olur, çünkü bu iki küme en son $y + 1 \in B$ elemanında ayrılır. Bu büyüklükteki bir $C$ kümesi için $A < C < B$ olduğunu varsayalım. $y + 1$'in üstünde $A$ ve $B$ kümeleri aynıdır, bu yüzden $C$'nin orada aynı elemanları vardır. $y + 1 \notin C$ ise $C$ öbür yerlerini $[y]$'den doldurmak zorundadır. Ama $A$'da orada zaten $[y]$'nin en büyük $y - x + 1$ sayısı vardır, bu yüzden $C \le A$ olur. $y + 1 \in C$ ise $C$'nin $[y]$ içinde $y - x$ elemanı vardır. $B$ kümesinde bunların en küçükleri vardır, bu yüzden $B \le C$ olur. Her iki durum da olanaksızdır.

Kelimeler üzerinde bu üç adım birkaç işlemdir. En düşük bit olan `low` kelimeye eklenince $x, \dots, y$ bloğu boyunca bir elde ilerler ve bu, Adım 2'dir. Değişen bitler `s ^ up`, $x$'ten $y + 1$'e kadar olan $y - x + 2$ yerdir. İki yerlik bir kaydırma ve `low` ile bir bölme, en altta $y - x$ tane bir bırakır ve bu, Adım 3'tür.

```go file=examples/D7/setsystems/setsystems.go region=next
low := s & -s               // the smallest member x
up := s + low               // the block x, ..., y goes away, and y+1 comes in
rest := (s ^ up) >> 2 / low // as many ones as the block has, less one, at the bottom
next := up | rest
```

::: example ex:sset-next (Üç adım)
$345$ kümesinden sonraki kümeyi bulmak için ilk kümenin bloğu olan $3, 4, 5$'i alırız, yani $x = 3$ ve $y = 5$ olur. Bloğu çıkarırız, 6'yı ekleriz ve $1, 2$ sayılarının ikisini de ekleriz. Sonuç $126$'dır. Sonraki blok $1, 2$'dir: $3$'ü ve bir küçük sayıyı elde ederiz, yani $136$. $136$ için blok yalnızca $1$'dir ve sonraki küme $236$'dır.
:::

Bir kümenin yeri @eq:sset-place içindeki toplamdır. Fonksiyon yerleri 0'dan başlayarak sayar, bu yüzden değer, önce gelen kümelerin sayısıdır.

```go file=examples/D7/setsystems/setsystems.go region=place
place := 0
for i, b := range s.Elems() {
    place += Binom(b-1, i+1)
}
```

## Gölgeler, kaydırmalar ve zincirler

Gölge, her üyenin her elemanını bir kez çıkarır. Sonra listeyi sıralar ve tekrarlanan kümeleri atar. $k$ büyüklüğünde $m$ küme için bu, $O(km)$ adım ve $km$ kelimenin bir kez sıralanmasını gerektirir.

```go file=examples/D7/setsystems/setsystems.go region=shadow
var out []Set
for _, s := range family {
    for t := s; t != 0; t &= t - 1 {
        out = append(out, s&^(t&-t))
    }
}
slices.Sort(out)
out = slices.Compact(out)
```

$S_{ij}$ kaydırması için üyelerin bir `in` tablosu gerekir. Bir `s` üyesi için kural, @def:sset-shift tanımının bir satırıdır.

```go file=examples/D7/setsystems/setsystems.go region=shift
if t := s&^Of(j) | Of(i); s&Of(j) != 0 && s&Of(i) == 0 && !in[t] {
    s = t
}
```

::: pitfall pit:sset-shift-code (Eski aileye göre test edin)
`in` tablosu, kaydırmadan önceki aileyi tutar. Üyeler üzerindeki döngü sırasında tabloyu değiştirebilirsiniz de. Bir kaydırma için bu bir fark yaratmaz, çünkü iki üye hiçbir zaman aynı kümeye taşınmaz. Ama birkaç $(i, j)$ ikilisi üzerindeki bir döngüde tablo her kaydırmadan sonra yeniden yapılmalıdır. Eski bir tabloyla iki üye eşit hâle gelebilir ve aile bir küme kaybeder.
:::

@thm:sset-symmetric-chains teoreminin tümevarımı, elemanlar üzerinde bir döngüdür. $n = 12$ için 4096 alt kümenin 924 zincirini oluşturur.

## Bütün kesişen aileler

Küçük $n$ için bir bilgisayar, $k$-kümelerin her maksimal kesişen ailesini bulabilir. Burada *maksimal*, başka hiçbir $k$-kümenin eklenemeyeceği anlamına gelir. İki $k$-kümeyi, kesişiyorlarsa birleştirin. O zaman bu çizgenin bütün maksimal tam alt çizgelerine ihtiyacımız vardır. `MaximalIntersecting` fonksiyonu bu iş için Bron ve Kerbosch'un algoritmasını kullanır. Algoritma, seçilmiş kümelerin bir listesini genişletir. Hâlâ eklenebilecek kümeleri ve daha önce denenmiş kümeleri tutar. Sonraki tablo, her $n$ ve $k$ için $[n]$ içindeki $k$-kümelerin kesişen bir ailesinin en büyük büyüklüğünü gösterir.

| $n$ | $k$ | en büyük büyüklük | bu büyüklükteki ailelerin sayısı | aralarındaki yıldızlar |
|---|---|---|---|---|
| 4 | 2 | 3 | 8 | 4 |
| 5 | 2 | 4 | 5 | 5 |
| 6 | 2 | 5 | 6 | 6 |
| 6 | 3 | 10 | 1024 | 6 |
| 7 | 3 | 15 | 7 | 7 |

$n > 2k$ olan satırlar, @thm:sset-ekr teoremindeki eşitlik durumuyla uyuşur. $n = 7$ ve $k = 3$ için program, ortak elemanı olmayan maksimal aileleri de listeler. En büyüklerinin, @thm:sset-hilton-milner teoreminin söylediği gibi, 13 üyesi vardır ve bunlardan 175 tane vardır. Bunların 140'ı $\mathcal{M}$ biçimindedir, 35'i ise @ex:sset-hm-numbers örneğindeki ikinci biçimdedir. En küçük maksimal ailelerin 7 üyesi vardır. Bunlardan 30 tane vardır ve her biri bir Fano düzleminin doğrularından oluşur.

::: check chk:sset-computing
1. @alg:sset-colex algoritmasını $\{1, 2, 5, 6\}$ kümesine uygulayın.
2. İlk $m$ kümeyi listelemek için program neden bir $n$ sınırına ihtiyaç duymaz, ama 64 bitlik bir kelime neden bir sınır getirir?
3. $n = 7$ ve $k = 3$ için neden $\mathcal{M}$ biçiminde $7 \cdot \binom{6}{3} = 140$ aile vardır?
:::
