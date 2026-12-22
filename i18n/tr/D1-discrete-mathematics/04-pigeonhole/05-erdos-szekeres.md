---
title: Erdős-Szekeres teoremi
source: content/D1-discrete-mathematics/04-pigeonhole/05-erdos-szekeres.md
source_hash: "5b377183"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$4, 7, 2, 9, 5, 1, 8, 3, 10, 6$ dizisini alın. Bu dizinin uzunluğu 4 olan $4, 7, 9, 10$ artan alt dizisi vardır: terimler dizideki sıralarını korur ama bazı terimleri atlayabiliriz. Dizinin uzunluğu 3 olan $7, 5, 3$ azalan alt dizisi de vardır. Bu kısmın teoremi şunu söyler: birbirinden farklı sayılardan oluşan, uzunluğu 10 olan her dizide uzunluğu 4 olan artan bir alt dizi ya da uzunluğu 4 olan azalan bir alt dizi vardır. Genel olarak, uzun dizilerde sıra kendini dayatır.

$a_1, \dots, a_N$ dizisi, $a_1 < a_2 < \dots < a_N$ ise *artan*, $a_1 > a_2 > \dots > a_N$ ise *azalan* dizidir. Alt dizi, $i_1 < i_2 < \dots < i_k$ olmak üzere $a_{i_1}, a_{i_2}, \dots, a_{i_k}$ dizisidir; uzunluğu $k$'dir.

::: theorem thm:erdos-szekeres (Erdős-Szekeres teoremi)
$r, s \ge 1$ tam sayılar olsun. Birbirinden farklı $rs + 1$ gerçek sayıdan oluşan her dizide uzunluğu $r + 1$ olan artan bir alt dizi ya da uzunluğu $s + 1$ olan azalan bir alt dizi vardır.
:::

::: lean thm:erdos-szekeres
:::

Buna **Erdős-Szekeres teoremi** (Erdős-Szekeres theorem) denir. Aşağıdaki kısa ispat Seidenberg'e aittir [@seidenberg1959]. Her terime bir etiket verir ve güvercinler bu etiketlerdir.

::: proof
Dizi $a_1, \dots, a_N$ olsun ve $N = rs + 1$ olsun. Her $i$ yeri için $u_i$, $a_i$'de biten en uzun artan alt dizinin uzunluğu, $d_i$ de $a_i$'de biten en uzun azalan alt dizinin uzunluğu olsun. $i$ yerine $(u_i, d_i)$ etiketini verin.

İki yerin etiketi aynı olamaz. $i < j$ olan iki yer alın. $a_i < a_j$ ise $a_j$'yi, $a_i$'de biten en uzun artan alt dizinin sonuna ekleyin. Bu, $a_j$'de biten ve uzunluğu $u_i + 1$ olan artan bir alt dizi verir, dolayısıyla $u_j > u_i$ olur. $a_i > a_j$ ise aynı düşünce azalan alt dizi için $d_j > d_i$ verir. Sayılar birbirinden farklı olduğu için iki durumdan biri geçerlidir ve etiketler farklıdır.

Şimdi uzunluğu $r + 1$ olan hiçbir artan alt dizi ve uzunluğu $s + 1$ olan hiçbir azalan alt dizi olmadığını varsayın. O zaman her $i$ için $1 \le u_i \le r$ ve $1 \le d_i \le s$ olur, yani etiketler $rs$ ikiliden oluşan bir kümede yer alır. Etiketleri birbirinden farklı $rs + 1$ yer vardır. Bu, @thm:pigeonhole ile çelişir.
:::

@fig:erdos-szekeres-labels içindeki resim yukarıdaki dizinin etiketlerini $r = s = 3$ için gösterir. İspat teoremden fazlasını verir: her yerin $(u_i, d_i)$ etiketi solundaki etiketlerden hesaplanabilir, bu yüzden ispat aynı zamanda alt diziyi bulan bir algoritmadır.

::: figure fig:erdos-szekeres-labels {fig=d1-erdos-szekeres-labels width=0.85}
$4, 7, 2, 9, 5, 1, 8, 3, 10, 6$ dizisi $(i, a_i)$ noktaları olarak, her biri $(u_i, d_i)$ etiketiyle. On etiketin hepsi farklıdır. Bunlardan dokuzu $\{1, 2, 3\}^2$ içinde yer alır, bu yüzden onuncusu, 10 teriminin etiketi olan $(4, 1)$, bu kümenin dışında olmalıdır. İşaretli $4, 7, 9, 10$ artan alt dizisinin uzunluğu $u = 4$'tür.
:::

$rs + 1$ sınırı keskindir. $rs$ sayıyı, her biri $s$ sayılık $r$ bloğa yazın, her bloğu azalan yapın ve her bloğu kendinden önceki bloğun üstünde tutun. $r = 3$ ve $s = 2$ için bu şunu verir:
$$ 2, 1, \ 4, 3, \ 6, 5 . $$
Artan bir alt dizi her bloktan en çok bir terim alır, bu yüzden uzunluğu en çok $r$'dir. Azalan bir alt dizi tek bir blokta kalır, bu yüzden uzunluğu en çok $s$'dir. `examples/D1/lis` içindeki `Extremal` fonksiyonu bu diziyi kurar ve test onu $r, s \le 3$ olan her durum için kontrol eder.

::: corollary cor:pig-monotone-sqrt (Karekök kadar uzunlukta monoton alt diziler)
Birbirinden farklı $N$ gerçek sayıdan oluşan her dizide uzunluğu en az $\lceil \sqrt{N} \rceil$ olan monoton bir alt dizi vardır.
:::

::: proof
$r = \lceil \sqrt{N} \rceil - 1$ olsun. O zaman $r < \sqrt{N}$ olur, yani $r^2 + 1 \le N$. @thm:erdos-szekeres teoremini $s = r$ alarak ilk $r^2 + 1$ terime uygulayın: uzunluğu $r + 1 = \lceil \sqrt{N} \rceil$ olan monoton bir alt dizi vardır.
:::

::: lean cor:pig-monotone-sqrt
:::

## Sabır sıralaması

Bir dizinin, uzunluğu mümkün olan en büyük değerde olan artan alt dizisine **en uzun artan alt dizi** (longest increasing subsequence) denir. Birkaç tane olabilir ama hepsinin uzunluğu aynıdır. Seidenberg'in etiketleri birini $O(N^2)$ sürede bulur: her $u_i$ için solundaki bütün yerlere bakmak gerekir. Bir kart oyunu daha iyisini yapar.

Terimleri soldan sağa, yan yana duran destelere dağıtın. Her terim, en üstteki terimi kendisinden küçük olmayan en soldaki desteye gider. Böyle bir deste yoksa terim sağda yeni bir deste başlatır. $x$ terimi $j > 0$ numaralı desteye gittiğinde, $j - 1$ numaralı destenin o andaki en üst terimini de *geri bağlantısı* olarak kaydeder.

::: algorithm alg:patience-sorting (Sabır sıralaması)
Girdi: $a_1, \dots, a_N$ sayı dizisi.

1. hiç deste olmadan başlayın
2. 1'den $N$'ye kadar her $i$ için:
3. $\quad$ en üstteki terimi $a_i$'den küçük olmayan en soldaki $j$ destesini, üst terimler üzerinde ikili arama ile bulun
4. $\quad$ böyle bir deste yoksa sağda yeni bir $j$ destesi başlatın
5. $\quad$ $a_i$'yi $j$ destesine koyun; $j > 0$ ise $a_i$'yi $j - 1$ destesinin en üst terimine geri bağlayın
6. son destenin en üst teriminden başlayarak geri bağlantıları izleyin ve terimleri ters sırada yazdırın
:::

::: lean alg:patience-sorting
:::

$3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8, 9, 7$ dizisi için oyun, soldan sağa üst terimleri $1, 2, 3, 5, 7, 9$ olan altı deste ile biter ve geri bağlantılar $1, 2, 3, 5, 8, 9$ dizisini verir.

::: proposition prop:patience-sorting (Sabır sıralaması doğrudur)
@alg:patience-sorting bir artan alt dizi yazdırır ve bu alt dizinin uzunluğu, yani deste sayısı, en uzun artan alt dizinin uzunluğudur. Algoritma $O(N \log N)$ zamanda çalışır.
:::

::: proof
İlk olarak, üst terimler her adımda soldan sağa artar, bu yüzden ikili aramaya izin vardır. Bu başlangıçta doğrudur. $a_i$ terimi $j$ destesine giderse, $j - 1$ destesinin üst terimi $a_i$'den küçüktür ve $j$ destesinin eski üst terimi $a_i$'den küçük değildir, böylece sıra korunur. Sağdaki yeni bir deste, bütün üst terimlerden büyük bir terim alır.

$L$, sondaki deste sayısı olsun. Her deste alttan yukarı okunduğunda artmayan bir alt dizidir, çünkü bir deste üzerindeki her yeni terim eski üst terimden büyük değildir. Bu yüzden artan bir alt dizi her destede en çok bir terim içerir ve uzunluğu en çok $L$'dir.

$a_i$ terimi $j > 0$ destesine gittiğinde, geri bağlantısı $j - 1$ destesindeki, $a_i$'den küçük ve daha önceki bir terimi gösterir. Son destenin en üst teriminden başlayıp bağlantıları izleyin. Bağlantılar $L - 1, L - 2, \dots, 0$ numaralı desteleri gezer ve her adım daha önceki ve daha küçük bir terime gider. Böylece terimler ters sırada okunduğunda uzunluğu $L$ olan artan bir alt dizi oluşturur.

$N$ adımın her biri en çok $N$ üst terim arasında bir ikili aramadır ve $O(\log N)$ zaman alır.
:::

::: lean prop:patience-sorting
:::

Program desteleri aynı biçimde dağıtır. `tops` dilimi üst terimlerin yerlerini tutar ve `sort.Search` ikili aramadır.

```go file=examples/D1/lis/lis.go region=patience
tops := []int{}             // tops[j] is the index of the top entry of pile j
back := make([]int, len(a)) // back[i] is the top of the pile to the left when a[i] was placed
for i, x := range a {
    j := sort.Search(len(tops), func(j int) bool { return a[tops[j]] >= x })
    if j == len(tops) {
        tops = append(tops, i) // x is larger than every top: a new pile
    } else {
        tops[j] = i // x goes on pile j
    }
    back[i] = -1
    if j > 0 {
        back[i] = tops[j-1]
    }
}
out := make([]int, len(tops))
if len(tops) == 0 {
    return out
}
i := tops[len(tops)-1] // the top of the last pile ends a longest subsequence
for k := len(tops) - 1; k >= 0; k-- {
    out[k] = a[i]
    i = back[i]
}
return out
```

Desteler @thm:erdos-szekeres için ikinci bir ispat verir. Birbirinden farklı $rs + 1$ sayı alın ve onları dağıtın. En az $r + 1$ deste varsa uzunluğu $r + 1$ olan artan bir alt dizi vardır. Aksi hâlde $rs + 1$ terim en çok $r$ destede yer alır ve @thm:pigeonhole-general gereğince bir deste en az $\lceil (rs + 1)/r \rceil = s + 1$ terim içerir. Terimler birbirinden farklı olduğu için bu deste, alttan yukarı okunduğunda, uzunluğu $s + 1$ olan azalan bir alt dizidir.

## Rastgele permütasyonlar

@cor:pig-monotone-sqrt, uzunluğu $\sqrt{N}$ olan bir monoton alt dizinin varlığını garanti eder ve blok örneği, bütün diziler için geçerli daha iyi bir sınır olmadığını gösterir. Tipik bir dizi ne yapar? Ulam bunu 1961'de, $1, \dots, N$ sayılarının, $N!$ sıranın hepsi eş olasılıklı olan rastgele bir permütasyonu için sordu. $L_N$, bu permütasyonun en uzun artan alt dizisinin uzunluğu olsun.

@fig:monotone-subsequence içindeki resim 60 sayının bir rastgele permütasyonunu gösterir. En uzun artan alt dizisinin uzunluğu 15'tir, yani teoremin garanti ettiği 8'in neredeyse iki katıdır. Bu tipik bir durumdur. 1977'de Logan ve Shepp [@logan1977] ile Vershik ve Kerov [@vershik1977], $L_N$'nin beklenen değerinin yaklaşık $2\sqrt{N}$ olduğunu ispatladılar: $N$ büyüdükçe beklenen değerin $\sqrt{N}$'ye oranı 2'ye yakınsar. `examples/D1/lis` içindeki `MeanLongest` fonksiyonu rastgele permütasyonları destelere dağıtır. Oran 2'ye aşağıdan ve yavaş yaklaştığı için testi $N = 100$, $1000$ ve $10\,000$ için 1.5 ile 2 arasında bir oran bulur. @exr:pig-random-lis bunun kolay yarısını, iki yönden de $c\sqrt{N}$ biçiminde birer sınırı ispatlar.

::: figure fig:monotone-subsequence {fig=d1-monotone-subsequence width=0.75}
$1, \dots, 60$ sayılarının, $(i, \pi(i))$ noktaları olarak çizilmiş bir rastgele permütasyonu. Uzunluğu 15 olan en uzun artan alt dizi düz çizgiyle, uzunluğu 13 olan en uzun azalan alt dizi kesikli çizgiyle birleştirilmiştir. @cor:pig-monotone-sqrt yalnızca 8'i garanti eder, oysa $2\sqrt{60} \approx 15.5$.
:::

::: check chk:pig-monotone
1. $3, 1, 4, 5, 9, 2, 6$ dizisinin $(u_i, d_i)$ etiketlerini hesaplayın ve bunlardan bir en uzun artan alt dizi bulun.
2. Aynı diziyi destelere dağıtın. Sonunda desteler nelerdir?
3. Uzunluğu 4 olan hiçbir monoton alt dizisi bulunmayan, birbirinden farklı 9 sayılık bir dizi yazın.
:::
