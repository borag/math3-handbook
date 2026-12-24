---
title: Hesaplama
source: content/F9-forcing/06-independence-of-ch/09-cnch-computing.md
source_hash: "bee090f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün iki parçası sonludur ve bir program bunları kontrol edebilir: sonlu bir ailede bir Δ-sistemi aramak ve iki satır için yoğunluk argümanı. Programlar `examples/F9/cohen` içindedir. Sonsuz parçalar, yani ccc ve kardinallerin korunması, hiçbir sonlu kısmi sıralı kümede görünmez. Orada her antizincir sonludur.

## Bir Δ-sistemi bulun

Birçok küme arasında ortak bir kökü olan üç kümeyi nasıl buluruz? Bütün küme üçlülerini deneyebiliriz. Ama bir Δ-sistemi, iki üyesi bilinir bilinmez bilinir: bu üyelerin kesişimi köktür. Bu yüzden ikilileri tek tek ele alırız.

::: algorithm alg:cnch-delta (Bir Δ-sistemi bulma)
Girdi: farklı sonlu kümelerin sonlu bir $F$ listesi ve bir $k \ge 2$ sayısı. Çıktı: $F$'nin bir Δ-sistemi oluşturan $k$ üyesi ya da “yok” cevabı.

1. $F$'nin farklı üyelerinden oluşan her $A, B$ ikilisi için:
   1. $R = A \cap B$ olsun;
   2. $F_R$, $F$'nin $R$'yi içeren üyelerinin listesi olsun;
   3. $F_R$'nin, $X \setminus R$ kalanları ikişer ikişer ayrık olan $k$ üyesini arayın: üyeleri birbiri ardına seçin, kalanı kullanılmış noktalarla kesişen bir üyeyi atlayın ve hiç üye kalmayınca geri dönün;
   4. böyle üyeler varsa onları çıktı olarak verin ve durun.
2. “Yok” çıktısını verin.
:::

*Neden doğrudur.* Adım 1.4 çıktı olarak $k$ küme verirse hepsi $R$'yi içerir ve kalanları ikişer ikişer ayrıktır. Bu yüzden herhangi ikisinin kesişimi $R$'dir. Tersine, $F$'nin $k$ üyesi, kökü $S$ olan bir Δ-sistemi oluştursun. $A, B$ ikilisi bunların ikisinden oluştuğunda $R = S$ olur. $k$ kümenin hepsi $F_R$ içindedir ve kalanları ayrıktır. Adım 1.3'teki arama bütün seçimleri dener, bu yüzden bu kümeleri ya da başkalarını bulur.

Programda $0, \dots, 63$ arasındaki noktalardan oluşan bir küme, 64 bitlik bir kelimedir. Kesişim, tek bir `&` işlemidir. Aşağıda ilk döngü adım 1, `petals` fonksiyonu da adım 1.3'tür. Fonksiyonun `used` argümanı, kökü ve seçilen kümelerin bütün noktalarını tutar.

```go file=examples/F9/cohen/cohen.go region=delta
// Delta looks for k members of the family that form a Δ-system. The members of the family must be
// pairwise different, and k is at least 2. It returns the members and true, or nil and false.
func Delta(family []Set, k int) ([]Set, bool) {
    for i, a := range family {
        for _, b := range family[i+1:] {
            root := a & b
            var with []Set
            for _, s := range family {
                if s&root == root {
                    with = append(with, s)
                }
            }
            if found, ok := petals(with, root, root, k); ok {
                return found, true
            }
        }
    }
    return nil, false
}

// petals picks k sets from the list whose rests outside the root are pairwise disjoint.
// The set used contains the root and all points of the sets that are already picked.
func petals(list []Set, root, used Set, k int) ([]Set, bool) {
    if k == 0 {
        return nil, true
    }
    for i, s := range list {
        if s&used != root {
            continue
        }
        if rest, ok := petals(list[i+1:], root, used|s, k-1); ok {
            return append(rest, s), true
        }
    }
    return nil, false
}
```

İkişer ikişer ayrık kümeler bulmak genel olarak zor bir problemdir ve adım 1.3, $k$'ye göre üstel zaman alabilir. Bu kısımdaki küçük $k$ değerleri için bunun önemi yoktur.

## Bir aile ne kadar büyük olabilir?

Nokta ikilileri için Kısım 6.2'nin ilk sayfası cevabı elle verdi: altı ikili, üç üyeli bir Δ-sistemi içermeyebilir, yedi ikili ise mutlaka içerir. Program her ikisini de doğrular. İki üçgen için “yok” cevabını verir. Yedi ikili için, noktaların adları farkıyla bütün aileleri adım adım kurar ve üç üye bir Δ-sistemi oluşturduğunda durur. Hiçbir aile yedi ikiliye ulaşmaz.

Üçlüler için en büyük sayı $20$'dir ve bu büyüklükte bir aile şöyledir. $0, \dots, 5$ noktaları üzerinde şu on üçlüyü alın:
$$ 012,\ 013,\ 024,\ 035,\ 045,\ 125,\ 134,\ 145,\ 234,\ 235 . $$ {#eq:cnch-ten}

::: example ex:cnch-twenty (Yirmi üçlü)
Bu on üçlüden herhangi üçünün hiçbir zaman bir Δ-sistemi oluşturmadığını elle kontrol ederiz.

- *Boş kök.* On üçlünün herhangi ikisi kesişir: $012$'nin tümleyeni $345$'tir ve bu, listede yoktur. Aynısı öbür dokuzu için de doğrudur.
- *Tek noktalı kök.* $0$'ı içeren üçlülerin kalanları $12, 13, 24, 35, 45$'tir. Bunlar $1 - 2 - 4 - 5 - 3 - 1$ döngüsünün ayrıtlarıdır. Beş noktalı bir döngünün herhangi üç ayrıtı arasında kesişen iki ayrıt vardır. Öbür noktaların her birinde de aynı şey olur.
- *İki noktalı kök.* Her nokta ikilisi, on üçlünün tam ikisinde bulunur: $10 \cdot 3 = 30 = 2 \cdot 15$.

Şimdi on üçlünün altı yeni nokta üzerinde ikinci bir kopyasını alın. Bu $20$ üçlüden üçünü alırsak ikisi aynı kopyadadır ve bu ikisi kesişir. Bu yüzden kök boş değildir ve o zaman üçü de aynı kopyadadır. Demek ki $20$ üçlüden oluşan ailenin üç üyeli bir Δ-sistemi yoktur ve program da aynı sonucu verir. Başka herhangi bir üçlü eklersek böyle bir Δ-sistemi vardır.
:::

En büyük sayının $20$ olduğunu Abbott ve Gardner ispatladı [@abbottgardner1969]. Genel $k$ ve büyüklüğü $w$ olan kümeler için Paul Erdős ve Richard Rado'nun bir sınırı vardır: büyüklüğü $w$ olan $w!\,(k - 1)^w$ taneden fazla küme, $k$ üyeli bir Δ-sistemi içerir [@erdosrado1960]. Bunun ispatı, bizim Durum 1 ve Durum 2'mizin sonlu biçimidir. $w = 2$ ve $k = 3$ için sınır $8$'dir, $w = 3$ için ise $48$'dir. Kesin sayılar olan $6$ ve $20$ daha küçüktür.

## Bir fark gören koşullar

$n$ satır ve $m$ sütun üzerindeki koşulların $\operatorname{Fn}(n \times m, 2)$ kısmi sıralı kümesini ele alalım; burada $n \ge 2$ olsun. Her yerde üç olanak vardır: $0$, $1$ ya da hiçbir şey. Bu yüzden $3^{nm}$ koşul vardır. Bunların kaçı, $0$ ve $1$ numaralı satırların farklı olduğuna karar verir?

Öbürlerini sayarız. Bir sütunda iki satırın $3 \cdot 3 = 9$ olası durumu vardır. Yalnızca $(0, 1)$ ve $(1, 0)$ durumları bir fark gösterir. $m$ sütunun her biri öbür $7$ durumdan birindeyse koşul hiçbir fark göstermez. Öbür satırlar serbesttir. Buna göre istediğimiz sayı şudur:
$$ (9^m - 7^m) \cdot 3^{(n - 2) m} , $$ {#eq:cnch-count}
ve bu sayı, bütün koşulların $1 - (7 / 9)^m$ kadarıdır.

| sütun sayısı $m$ | $n = 2$ için koşullar | $g_0 \ne g_1$ olduğuna karar verenler | pay |
|---:|---:|---:|---:|
| 1 | 9 | 2 | 0.222 |
| 2 | 81 | 32 | 0.395 |
| 10 | 3 486 784 401 | 3 204 309 152 | 0.919 |

Program, küçük $n$ ve $m$ için formülü bütün koşulların sayımıyla karşılaştırır. $m$ büyüdükçe pay $1$'e gider. Ama hiçbir zaman $1$ olmaz: her $m$ için boş koşul hiçbir şeye karar vermez.

::: pitfall
“Koşulların çoğu satırların farklı olduğuna karar verir” ve “buna karar veren koşullar yoğundur” iki farklı önermedir. İkincisi, *her* koşulun bu türden bir genişlemesi olduğunu söyler. Sonlu sayıda sütun için bu yanlıştır: bir koşul iki satırı aynı değerlerle tümüyle doldurabilir. Yalnızca sonsuz sayıda sütun olduğunda her zaman boş bir sütun vardır.
:::

::: check chk:cnch-computing
1. @alg:cnch-delta ile verilen algoritmayı $k = 3$ ve $\{1, 2\}, \{1, 3\}, \{2, 3\}, \{1, 4\}$ listesi için elle çalıştırın. Hangi ikilide durur?
2. @eq:cnch-ten içindeki üçlülerden $5$ noktasını içerenlerin kalanlarını bir döngü olarak yazın.
3. $\operatorname{Fn}(3 \times 2, 2)$ kümesinin kaç koşulu $g_0 \ne g_1$ olduğuna karar verir?
4. $\operatorname{Fn}(2 \times m, 2)$ kümesinin kaç koşulunun, aynı kısmi sıralı kümede $g_0 \ne g_1$ olduğuna karar veren hiçbir genişlemesi yoktur?
:::
