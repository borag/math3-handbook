---
title: Sonek dizileri
source: content/D12-algorithms/10-strings/06-str-suffix-array.md
source_hash: "754a4de2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Sonekleri sıralamak

Şimdiye kadarki eşleyiciler her örüntü için metnin tamamını okur. Bir genom ya da bir kitap kütüphanesi gibi tek bir metin çok kez aranıyorsa metni bir kez hazırlamak kazandırır. $s$ içindeki $p$'nin her geçişi, $s$'nin bir sonekinin önekidir. Sonekler sıralıysa $p$ ile başlayan sonekler yan yana durur ve bir ikili arama bunları bulur.

Sıra, bir sözlüğün sırasıdır. $u \ne v$ kelimeleri için, $u$ kelimesi $v$'nin bir öz önekiyse ya da farklı oldukları ilk $j$ konumunda $u_j < v_j$ ise $u < v$ olsun. Bu, sözlük sırasıdır. Kelimeler üzerinde bir tam sıralamadır ve Go'da dizgilerin `u < v` karşılaştırmasının sırasıdır.

::: definition def:str-suffix-array (Sonek dizisi)
$s$, uzunluğu $n$ olan bir kelime olsun. $s$'nin **sonek dizisi** (suffix array), şu koşulu sağlayan $\{0, \dots, n - 1\}$ permütasyonu $\mathrm{sa}$'dır:
$$ s[\mathrm{sa}[0]:] < s[\mathrm{sa}[1]:] < \dots < s[\mathrm{sa}[n-1]:] . $$
Tersine rank denir: $\mathrm{sa}[r] = i$ olduğunda $\mathrm{rank}[i] = r$.
:::

::: lean def:str-suffix-array
:::

Sonekler birbirinden farklıdır, çünkü uzunlukları farklıdır. Bu yüzden sıra kesindir ve dizi tektir. $s = \text{banana}$ için sıralı sonekler a, ana, anana, banana, na, nana'dır ve $\mathrm{sa} = (5, 3, 1, 0, 4, 2)$ olur. @fig:str-suffix-array içindeki resim bunları sonraki kısmın lcp dizisiyle birlikte listeler. Dizi $n$ kelimelik bellek tutar. Hiç harf saklamaz, çünkü her sonek başlangıcıyla verilir.

::: figure fig:str-suffix-array {fig=d12-str-suffix-array width=0.8}
banana'nın sonekleri sıralı olarak, $\mathrm{sa}[i]$ ve $\mathrm{lcp}[i]$ ile birlikte. Her sonekte gölgeli harfler, onun üstündeki sonekle ortak önekidir. lcp değerlerinin toplamı 6'dır ve banana'nın $21 - 6 = 15$ farklı boş olmayan alt dizgisi vardır.
:::

Bir karşılaştırmalı sıralama, sonekleri $O(n \log n)$ karşılaştırmayla sıralar. Ama iki sonekin bir karşılaştırması, $s = a^n$ örneğinde olduğu gibi, $n$ harf okuyabilir. Bu yüzden bu doğrudan yöntem en kötü durumda $O(n^2 \log n)$ adım sürer.

## Önek ikiye katlama

Önek ikiye katlama yöntemi, sonekleri ilk $k$ harfine göre, $k = 1, 2, 4, \dots$ için, bütün sonekler birbirinden ayrılana kadar sıralar. $r_k(i)$, $s[i:i+k]$ kelimesinin $s[j:j+k]$ kelimeleri arasındaki rankı olsun; en küçüğün rankı 1'dir ve eşit kelimeler eşit rank alır. Burada $i + k > n$ olduğunda $s[i:i+k]$, $k$'den kısa bir kelime olan $s[i:]$ anlamına gelir. $i \ge n$ için $r_k(i) = 0$ olsun; bu, boş kelimeyi öbür bütün kelimelerin altına yerleştirir.

::: theorem thm:str-prefix-doubling (Uzunluğu ikiye katlamak) {lean="none: this library has suffix arrays, but not the ranks of the factors whose length is a power of two"}
$s$'nin $i$ ve $j$ konumları ve $k \ge 1$ için, ancak ve ancak $(r_k(i), r_k(i+k))$ çifti sözlük sırasında $(r_k(j), r_k(j+k))$ çiftinden küçükse $s[i:i+2k] < s[j:j+2k]$ olur. Kelimeler ancak ve ancak çiftler eşitse eşittir.
:::

::: proof
$s[i:i+2k] = xy$ yazın, burada $x = s[i:i+k]$ ve $y = s[i+k:i+2k]$ olsun. $s[j:j+2k] = x'y'$ de aynı biçimde yazılsın. $x$ ve $x'$ bir konumda farklıysa $xy$ ile $x'y'$'nin ilk farkı oradadır ve $r_k(i)$ ile $r_k(j)$ arasındaki sıra $x$ ile $x'$ arasındaki sırayla aynıdır. $x$, $x'$'in bir öz önekiyse $|x| < k$ olur, yani $x$, $s$'nin sonuna ulaşır. O zaman $y$ boştur ve $xy = x$, $x'y'$'nin bir öz önekidir; yine $r_k(i) < r_k(j)$ olur. $x'$'in $x$'in bir öz öneki olduğu durum da aynıdır. $x = x'$ ise $xy$ ile $x'y'$'nin sırası $y$ ile $y'$'nin sırasıdır, o da $r_k(i+k)$ ile $r_k(j+k)$'nin sırasıdır. Son iddia için: $|x| < k$ olduğunda $y$ boş olduğundan, ancak ve ancak $x = x'$ ve $y = y'$ ise $xy = x'y'$ olur.
:::

Böylece bir tur, çiftleri sıralayarak $r_k$'yı $r_{2k}$'ye çevirir. Çiftlerin bileşenleri $\{0, \dots, n\}$ içindedir. Bu yüzden sayarak sıralamanın iki geçişiyle yapılan taban sıralaması bunları $O(n)$ adımda sıralar (@alg:srt-radix-sort, @prop:srt-radix-correct). Önce ikinci bileşene göre, sonra kararlı biçimde birinci bileşene göre sıralar. Sonra sıralı çiftler üzerinde bir tarama yeni rankları verir.

::: algorithm alg:str-suffix-array (Önek ikiye katlama ile sonek dizisi)
Girdi: uzunluğu $n \ge 1$ olan bir $s$ kelimesi.

1. her $i$ için $r(i)$, $s_i$ harfinin $s$'nin harfleri arasındaki rankı olsun ve $k = 1$ olsun
2. tekrarlayın:
3. $\quad$ konumları $(r(i), r(i+k))$ çiftlerine göre, $i + k \ge n$ için $r(i+k) = 0$ alarak, taban sıralamasıyla sıralayın; bu sıra $\mathrm{sa}$ olsun
4. $\quad$ $\mathrm{sa}$ sırasında, 1'den başlayarak, eşit çiftlere eşit yeni ranklar verin ve $r$ yerine yeni rankları koyun
5. $\quad$ eğer ranklar $1, \dots, n$ ise: $\mathrm{sa}$'yı döndürün; değilse $k = 2k$ olsun
:::

```go file=examples/D12/strings/suffix.go region=suffix-array
for k := 1; ; k *= 2 {
    maxr := max(n, 256) + 1
    second := func(i int) int { // the rank of the second half, 0 if it is empty
        if i+k < n {
            return rank[i+k]
        }
        return 0
    }
    // radix sort as in Chapter 2: by the second key, then stably by the first
    sa = countingSort(sa, second, maxr)
    sa = countingSort(sa, func(i int) int { return rank[i] }, maxr)
    tmp[sa[0]] = 1
    for j := 1; j < n; j++ { // new ranks: equal pairs get equal ranks
        a, b := sa[j-1], sa[j]
        tmp[b] = tmp[a]
        if rank[a] != rank[b] || second(a) != second(b) {
            tmp[b]++
        }
    }
    copy(rank, tmp)
    if rank[sa[n-1]] == n { // all ranks distinct: done
        break
    }
}
```

Go fonksiyonu harflere rank olarak bayt değerlerinin 1 fazlasını verir; bu, sıkışık ranklarla aynı sırayı verir. Bu yüzden sayarak sıralamasının $\max(n, 256) + 1$ anahtarı vardır. @fig:str-doubling içindeki resim banana için turları gösterir.

::: figure fig:str-doubling {fig=d12-str-doubling width=0.85}
banana için önek ikiye katlama turları. Her satır, başlangıcı $i$ ile verilen bir sonektir. Her sütun grubu sonekin ilk 1, 2 ya da 4 harfini ve o kelimenin rankını gösterir. 4 harflik turdan sonra altı rank birbirinden farklıdır ve $\mathrm{sa} = (5, 3, 1, 0, 4, 2)$ dizisini verir.
:::

$2k$ harfli turdan sonra, @thm:str-prefix-doubling ve turlar üzerinden tümevarımla, ranklar sonekleri ilk $2k$ harflerine göre sıralar. $2k \ge n$ olduğunda bir sonekin ilk $2k$ harfi sonekin tamamıdır, yani bütün ranklar farklıdır. Böylece en çok $\lceil \log_2 n \rceil$ tur yapılır, her biri $O(n)$ adım sürer ve yöntem $O(n \log n)$ adım sürer. Döngü çoğu zaman daha erken durur: en uzun tekrarlanan faktör $2k$'dan kısa olduğunda durur.

## Diziyi aramak

$p$'nin uzunluğu $m$ olsun. $p$ ile başlayan sonekler, $\mathrm{sa}$'nın ardışık elemanlarından oluşan bir blok oluşturur. Gerçekten, $u < v < w$ ise ve hem $u$ hem de $w$, $p$ ile başlıyorsa $v$ de $p$ ile başlar. İki ikili arama bloğun uçlarını bulur. Birincisi, sonekler $m$ harfe kesildiğinde $s[\mathrm{sa}[i]:] \ge p$ olan en küçük $i$'yi bulur. İkincisi, soneki $p$ ile başlamayan en küçük $i$'yi bulur.

::: algorithm alg:str-sa-search (Sonek dizisinde arama)
Girdi: bir $s$ kelimesi, sonek dizisi $\mathrm{sa}$ ve uzunluğu $m$ olan bir $p$ örüntüsü.

1. ikili aramayla, $s[\mathrm{sa}[\ell]:]$'nin ilk $m$ harfi $p$'den küçük olmayacak biçimdeki en küçük $\ell$'yi bulun
2. $\ell$'den başlayan ikili aramayla, $s[\mathrm{sa}[h]:]$ soneki $p$ ile başlamayan ya da $h = n$ olan en küçük $h \ge \ell$'yi bulun
3. $[\ell, h)$ bloğunu döndürün: $p$'nin geçişleri $\mathrm{sa}[\ell], \dots, \mathrm{sa}[h - 1]$'dir
:::

```go file=examples/D12/strings/suffix.go region=sa-search
less := func(i int) bool { // is the suffix at sa[i], cut to len(p), smaller than p?
    suf := s[sa[i]:]
    if len(suf) > len(p) {
        suf = suf[:len(p)]
    }
    return suf < p
}
lo, hi := 0, len(sa)
for lo < hi { // the first suffix that is not smaller than p
    mid := (lo + hi) / 2
    if less(mid) {
        lo = mid + 1
    } else {
        hi = mid
    }
}
first := lo
hi = len(sa)
for lo < hi { // the first suffix that does not start with p
    mid := (lo + hi) / 2
    suf := s[sa[mid]:]
    if len(suf) >= len(p) && suf[:len(p)] == p {
        lo = mid + 1
    } else {
        hi = mid
    }
}
```

::: proposition prop:str-sa-search (Aramanın maliyeti) {lean="none: the statement counts the comparisons of a binary search in a suffix array, and this library has not stated this search yet"}
@alg:str-sa-search algoritması, $p$'nin $s$ içindeki $k$ geçişini $O(m \log n)$ harf karşılaştırmasıyla bulur ve bunları $O(m \log n + k)$ adımda listeler.
:::

::: proof
$p$ ile başlayan sonekler bir blok oluşturur ve bloktan önceki kesilmiş sonekler $p$'den küçüktür. Bu yüzden 1. satırdaki test dizi boyunca önce yanlış, sonra doğrudur ve ikili arama değişimin yerini bulur. 2. satırdaki “$p$ ile başlar” testi $\ell$'den itibaren önce doğru, sonra yanlıştır. Her ikili arama $O(\log n)$ yoklama yapar ve her yoklama en çok $m$ harf karşılaştırır.
:::

Manber ve Myers, her arama aralığının uçlarının $p$ ile lcp değerini tutar ve bir aramanın süresini $O(m + \log n)$'ye indirir [@manber1993]. Önek ikiye katlama en hızlı kurma yöntemi değildir. Sonek dizisi, $\{1, \dots, n\}$ tam sayıları üzerindeki bir kelime için $O(n)$ adımda kurulabilir [@karkkainen2006]. Bu yöntem, $i \not\equiv 0 \pmod 3$ konumlarındaki sonekleri, uzunluğunun üçte ikisi kadar olan bir kelime üzerinde özyinelemeyle sıralar, sonra öbürlerini araya katarak birleştirir. Go standart kütüphanesi `index/suffixarray` paketinde aynı türden bir dizin sunar.

::: check chk:str-suffix-array
1. abaab kelimesinin sonek dizisini yazın.
2. @alg:str-suffix-array algoritmasının turlarını aaaa üzerinde çalıştırın. Kaç tur gerekir?
3. banana içinde an örüntüsünü @alg:str-sa-search algoritmasıyla arayın. İki arama hangi bloğu döndürür?
:::
