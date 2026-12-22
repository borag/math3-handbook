---
title: İnişler ve majör indeks
source: content/D2-combinatorics/03-permutation-statistics/03-pst-major-index.md
source_hash: "d99adbf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir iniş, permütasyonun aşağı indiği bir yerdir. İniş sayısının dağılımı yenidir ve sonraki kısmın konusudur. İniş yerlerinin toplamı olan majör indeksin dağılımı ise inversiyonlarınkiyle aynıdır. MacMahon bunu 1913'te buldu; Foata da 1968'de bunu açıklayan bir eşleme verdi.

## İnişler

::: definition def:pst-descent (İniş)
$w_i > w_{i+1}$ olan bir $i \in [n - 1]$ yerine $w \in S_n$ permütasyonunun bir **iniş**i (descent) denir. $\operatorname{Des}(w)$ [iniş kümesi]{.idx} inişlerin kümesidir ve $\operatorname{des}(w) = |\operatorname{Des}(w)|$ olur. $w_i < w_{i+1}$ olan bir $i \in [n - 1]$ yeri bir [çıkış]{.idx}tır.
:::

::: lean def:pst-descent
:::

::: definition def:pst-major-index (Majör indeks)
$w$ permütasyonunun inişlerinin toplamına $w$'nin **majör indeks**i (major index) denir:
$$ \operatorname{maj}(w) = \sum_{i \in \operatorname{Des}(w)} i . $$
:::

::: lean def:pst-major-index
:::

$w$ permütasyonunu, @fig:pst-major-index içindeki resimdeki gibi $(i, w_i)$ noktalarından geçen bir yol olarak çizin. İnişler inen adımlardır ve majör indeks onların yerlerini toplar. $w = 25317846$ için iniş kümesi $\{2, 3, 6\}$ olur, yani $\operatorname{des}(w) = 3$ ve $\operatorname{maj}(w) = 11$ bulunur. Burada $\operatorname{inv}(w) = 9$ olduğundan iki istatistik $w$ üzerinde farklıdır.

::: figure fig:pst-major-index {fig=d2-pst-major-index width=0.9}
$w = 25317846$ permütasyonunun sıradağı, renkli: çıkan adımlar düz, inen adımlar kesik çizgiyle çizilmiştir. İnişler 2, 3 ve 6 yerleridir ve $\operatorname{maj}(w) = 2 + 3 + 6 = 11$ olur.
:::

Bir iniş, iki komşunun inversiyonudur, bu yüzden $\operatorname{des}(w) \le \operatorname{inv}(w)$ olur. En büyük majör indeks, $n (n - 1) \cdots 1$ permütasyonunda alınan $1 + 2 + \dots + (n - 1) = \binom{n}{2}$ değeridir; bu, en büyük inversiyon sayısıyla aynıdır. İniş kümesi bir permütasyonu belirlemekten çok uzaktır. Örneğin $\operatorname{Des}(w) \subseteq \{k\}$ olan permütasyonlar, $k$ yerine kadar artan ve $k + 1$ yerinden itibaren yine artan permütasyonlardır. Bunları ilk $k$ değerlerinin kümesi belirler, bu yüzden $\binom{n}{k}$ tanedirler.

## MacMahon teoremi

::: theorem thm:pst-macmahon (MacMahon teoremi) {lean="none: needs Foata or a second insertion argument"}
$\operatorname{maj}$ ve $\operatorname{inv}$ istatistikleri $S_n$ üzerinde aynı dağılımlıdır:
$$ \sum_{w \in S_n} q^{\operatorname{maj}(w)} = \sum_{w \in S_n} q^{\operatorname{inv}(w)} = \prod_{k=1}^{n} \bigl(1 + q + \dots + q^{k-1}\bigr) . $$ {#eq:pst-macmahon}
:::

::: proof
$n$ harfini bir $v \in S_{n-1}$ permütasyonuna ekleriz. $n$ boşluk vardır: $v_1$'den önce, $1 \le i \le n - 2$ için $v_i$ ile $v_{i+1}$ arasında ve $v_{n-1}$'den sonra. Her $w \in S_n$, $n$'yi silince kalan $v$'den tek bir kez elde edilir. $n$ araya eklemenin majör indeksi her biri bir kez olmak üzere $0, 1, \dots, n - 1$ kadar artırdığını göstereceğiz. O zaman $\operatorname{maj}$'ın $S_n$ üzerindeki üreteç polinomu, $S_{n-1}$ üzerindekinin $1 + q + \dots + q^{n-1}$ ile çarpımıdır ve $S_1$'den başlayan tümevarım @eq:pst-macmahon eşitliğini verir.

$d = \operatorname{des}(v)$ olsun ve $w$, $v$'nin bir boşluğuna $n$ konarak elde edilen permütasyon olsun. $v$'nin boşluktan önceki her inişi, $w$'nin aynı yerde bir inişi olarak kalır. Boşluktan sonraki her iniş bir yer sağa kayar. Boşlukların dört türü vardır.

1. $v_{n-1}$'den sonraki boşluk: $v_{n-1} < n$ bir çıkıştır ve hiçbir şey kaymaz. Majör indeks 0 artar.
2. $v_1$'den önceki boşluk: $n > v_1$, 1 yerinde yeni bir iniştir ve $d$ inişin hepsi kayar. Majör indeks $d + 1$ artar.
3. $v$'nin bir $i$ inişinden sonraki boşluk: $i$'deki iniş $v_i < n$ çıkışına dönüşür ve $n > v_{i+1}$, $i + 1$ yerinde yeni bir iniştir. $v$'nin $i$'den sonra $m$ inişi varsa artış $(i + 1) - i + m = 1 + m$ olur. Sağdan sola alınınca $d$ iniş için $m = 0, 1, \dots, d - 1$ olur, bu yüzden bu inişler $1, 2, \dots, d$ artışlarını verir.
4. $v$'nin $i \le n - 2$ olan bir $i$ çıkışından sonraki boşluk: yeni iniş $i + 1$ yerindedir ve artış $i + 1 + m$ olur, $m$ yukarıdaki gibidir. $v$'nin $i$'den önce $a$ çıkışı varsa $i - 1 = a + (d - m)$ olur, yani artış $d + 2 + a$ bulunur. Soldan sağa alınınca $n - 2 - d$ çıkış $d + 2, d + 3, \dots, n - 1$ artışlarını verir.

Artışlar birlikte $0$, sonra $1, \dots, d$, sonra $d + 1$, sonra $d + 2, \dots, n - 1$ olur: $0, 1, \dots, n - 1$ değerlerinin her biri bir kez.
:::

$n = 3$ ve $d = 1$ olan $v = 21$ için boşluklar $213$ (artış 0), $321$ (artış 2), $231$ (artış 1) sonuçlarını verir. Gerçekten de $\operatorname{maj}(21) = 1$ ve üç sonucun majör indeksi 1, 3 ve 2'dir.

::: definition def:pst-mahonian (Mahonian istatistik)
Her $n$ için $S_n$ üzerinde $\operatorname{inv}$ ile aynı dağılımlı olan bir permütasyon istatistiğine **Mahonian istatistik** (Mahonian statistic) denir.
:::

::: lean def:pst-mahonian
:::

::: corollary cor:pst-mahonian (Mahonian sayıları) {lean="none: rests on MacMahon"}
$\operatorname{maj}$ istatistiği Mahonian'dır. $I(n, k)$, $\operatorname{inv}(w) = k$ olan $w \in S_n$ permütasyonlarının sayısı olsun. O zaman $I(n, k)$ aynı zamanda $\operatorname{maj}(w) = k$ olan $w \in S_n$ permütasyonlarının sayısıdır ve şu eşitlikler vardır:
$$ I(n, k) = I\bigl(n, \tbinom{n}{2} - k\bigr), \qquad I(n, k) = \sum_{j=0}^{\min(k, n-1)} I(n - 1, k - j) . $$ {#eq:pst-mahonian-rec}
:::

::: proof
İlk iddia @thm:pst-macmahon teoremidir. Simetri @thm:pst-inversion-gf teoreminden sonra gösterildi. İndirgeme bağıntısı, $\sum_k I(n, k) q^k = (1 + q + \dots + q^{n-1}) \sum_k I(n - 1, k) q^k$ eşitliğinde $q^k$ katsayılarını karşılaştırır.
:::

$I(n, k)$ sayılarına [Mahonian sayıları]{.idx} denir. @exr:pst-inverse-inversions alıştırmasına göre $\operatorname{inv}(w^{-1}) = \operatorname{inv}(w)$ olur, bu yüzden $w \mapsto \operatorname{maj}(w^{-1})$ da Mahonian'dır.

## Foata eşlemesi

Araya ekleme ile yapılan ispat iki çarpımı karşılaştırır. Foata, $S_n$'nin $\operatorname{inv}(F(w)) = \operatorname{maj}(w)$ koşulunu sağlayan bir $F$ eşlemesini buldu [@foata1968]. Bu eşleme $w$'yi soldan sağa okur ve her adımdan sonra $\operatorname{inv}(u) = \operatorname{maj}(w_1 \cdots w_i)$ olan bir $u$ kelimesi kurar.

::: algorithm alg:pst-foata (Foata eşlemesi)
1. girdi: bir $w = w_1 \cdots w_n$ permütasyonu
2. $u \leftarrow w_1$
3. $i = 2, 3, \dots, n$ için:
4. | $x \leftarrow w_i$
5. | $u$'nun son harfi $x$'ten büyükse: $u$'yu $x$'ten büyük her harften sonra kesin
6. | değilse: $u$'yu $x$'ten küçük her harften sonra kesin
7. | her blokta son harfi başa taşıyın
8. | $x$'i $u$'nun sonuna ekleyin
9. $u$'yu döndürün
:::

```go file=examples/D2/permstat/foata.go region=foata
for _, x := range w {
    if len(u) > 0 {
        big := u[len(u)-1] > x // the side of x of the last letter of u
        var out []int
        start := 0
        for i, y := range u {
            if (y > x) == big { // y ends a block: move it to the front
                out = append(out, y)
                out = append(out, u[start:i]...)
                start = i + 1
            }
        }
        u = out
    }
    u = append(u, x)
}
```

@fig:pst-foata içindeki resim, algoritmayı $\operatorname{maj}(w) = 1 + 3 + 4 = 8$ olan $w = 315426$ üzerinde çalıştırır.

::: figure fig:pst-foata {fig=d2-pst-foata width=1.0}
$w = 315426$ üzerinde Foata eşlemesi. Her satır $u$ kelimesini bir sonraki $x$ harfi için bloklara keser, her bloğun son harfini bloğun başına taşır (renkli) ve $x$'i sona ekler. Sonuç olan $534126$ kelimesinin 8 inversiyonu vardır ve $\operatorname{maj}(w) = 8$ olur.
:::

::: theorem thm:pst-foata (Foata teoremi) {lean="none: a long bijection"}
@alg:pst-foata algoritmasının $F$ dönüşümü, $S_n$'den $S_n$'ye bir eşlemedir; $\operatorname{inv}(F(w)) = \operatorname{maj}(w)$ olur ve $F(w)$'nin son harfi $w$'ninkiyle aynıdır.
:::

::: proof
$u$ kelimesi her zaman $w_1, \dots, w_{i-1}$ harflerini içerir, bu yüzden $F(w) \in S_n$ permütasyonu $w_n$ ile biter. Bir adımın $\operatorname{inv}(u)$ değerini, $w_1 \cdots w_{i-1}$'den $w_1 \cdots w_i$'ye geçerken majör indeksin artışı kadar artırdığını gösteririz. Bu artış, $w_{i-1} > x$ ise $i - 1$, $w_{i-1} < x$ ise 0'dır ve $w_{i-1}$, $u$'nun son harfidir.

$u$'nun son harfi $x$'ten büyük olsun. Her blok, $x$'ten küçük harflerden oluşan bir dizi ve onu izleyen, $x$'ten büyük tek bir harftir. Büyük harfi başa taşımak onu bloğunun küçük harflerinin önüne koyar ve her küçük harf için bir inversiyon ekler. Farklı bloklardaki çiftler sıralarını korur. Sonra $x$, her blokta bir tane olan büyük harflerin arkasına gelir ve her büyük harf için bir inversiyon ekler. Böylece $\operatorname{inv}$, $u$'nun harf sayısı kadar, yani $i - 1$ artar.

$u$'nun son harfi $x$'ten küçük olsun. Her blok, $x$'ten büyük harflerden oluşan bir dizi ve onu izleyen, $x$'ten küçük tek bir harftir. Küçük harfi başa taşımak, bloğunun her büyük harfi için bir inversiyonu kaldırır. Sonra $x$ büyük harflerin arkasına gelir ve her biri için bir inversiyon ekler. Böylece $\operatorname{inv}$ değişmez.

Demek ki $\operatorname{inv}(F(w)) = \operatorname{maj}(w)$ olur. $F$'nin tersini bulmak için $x = w_n$'nin $F(w)$'nin son harfi olduğuna dikkat edin. Onu çıkarın. Kalan kelimenin ilk harfi, ilk bloğun taşınmış harfi olduğundan birinci durumda $x$'ten büyük, ikinci durumda küçüktür. Böylece durumu ve blokları biliriz: her blok, ilk harfle $x$'e göre aynı tarafta olan bir harfle başlar ve ardından öbür taraftaki harfler gelir. Her ilk harfi bloğunun sonuna geri taşımak, önceki adımın kelimesini verir. Bir harf kalana kadar bunu yineleyin. Böylece $F$'nin bir tersi vardır.
:::

`TestFoata` testi, $n \le 8$ için teoremi ve ters dönüşümü kontrol eder. $F$ son harfi koruduğu için $\operatorname{inv}$ ve $\operatorname{maj}$, verilen bir harfle biten permütasyonlar üzerinde de aynı dağılımlıdır (@exr:pst-last-letter).

::: check chk:pst-major-index
1. $w = 41532$ için $\operatorname{Des}(w)$, $\operatorname{des}(w)$, $\operatorname{maj}(w)$ ve $\operatorname{inv}(w)$ değerlerini bulun.
2. @alg:pst-foata algoritmasını $w = 2431$ üzerinde çalıştırın ve $\operatorname{inv}(F(w)) = \operatorname{maj}(w)$ olduğunu kontrol edin.
:::
