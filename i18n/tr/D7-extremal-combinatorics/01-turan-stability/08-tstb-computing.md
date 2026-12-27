---
title: Hesaplama
source: content/D7-extremal-combinatorics/01-turan-stability/08-tstb-computing.md
source_hash: "86a2c219"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi @sec:tstb-majorization kısmındaki kurulumu bir programa dönüştürüyor ve sonucunu kesin silme sayısıyla karşılaştırıyoruz. Kod `examples/D7/stability` içindedir. En çok 32 köşeli bir çizge bir sayı dizilimidir ve $v$ için tutulan sayının bitleri $N(v)$ kümesini verir.

## Algoritma olarak bölüntü

::: algorithm alg:tstb-partition (En büyük dereceli köşelerle bölüntü)
Girdi: sonlu bir $V$ köşe kümesi üzerinde bir $G$ çizgesi.

1. $U = V$ ve $i = 0$ olsun
2. $U \ne \emptyset$ olduğu sürece: $i \leftarrow i + 1$ olsun ve $U$ içinde en çok komşusu olan bir $x_i \in U$ seçin
3. $V_i = U \setminus N(x_i)$ olsun, $U \leftarrow U \cap N(x_i)$ olsun ve adım 2'ye dönün
4. $V_1, \dots, V_i$ parçalarını döndürün
:::

$G$ çizgesi $K_{r+1}$ içermiyorsa döngü en çok $r$ kez çalışır. @eq:tstb-inner gereğince $G$'nin en çok $t_r(n) - e(G)$ ayrıtı parçaların içinde kalır. Bir komşuluk matrisiyle bir tur, $U$ içindeki dereceleri bulmak için en çok $n^2$ erişim gerektirir, bu yüzden algoritmanın tamamı bunlardan en çok $r n^2$ tane gerektirir. Go dilinde döngü kısadır, çünkü `&` işlemi iki kümenin kesişimidir.

```go file=examples/D7/stability/stability.go region=partition
for u := g.all(); u != 0; {
    best, x := -1, 0
    for t := u; t != 0; t &= t - 1 {
        v := bits.TrailingZeros32(t)
        if d := bits.OnesCount32(g[v] & u); d > best {
            best, x = d, v
        }
    }
    parts = append(parts, u&^g[x])
    u &= g[x]
}
```

::: example ex:tstb-run (8 köşe üzerinde bir çalıştırma)
$G$'nin köşeleri $0, \dots, 7$ olsun ve $i$, 8 modunda $i - 1$, $i + 1$ ve $i + 4$ ile komşu olsun. Her köşenin derecesi 3'tür, dolayısıyla $m = 12$. Üçgen yoktur: $\pm 1, 4$ sayılarından, tekrara izin verilerek alınan hiçbir üç sayının toplamı 8'e bölünmez. Birden fazla köşe seçilebildiğinde en küçük köşeyi alırız.

1. $U = V$. Bütün dereceler 3'tür, bu yüzden $x_1 = 0$ ve $N(0) = \{1, 4, 7\}$. O hâlde $V_1 = \{0, 2, 3, 5, 6\}$ ve $U = \{1, 4, 7\}$.
2. $\{1, 4, 7\}$ içinde ayrıt yoktur, bu yüzden $U$ içindeki bütün dereceler 0'dır ve $x_2 = 1$. O hâlde $V_2 = \{1, 4, 7\}$ ve $U = \emptyset$. Algoritma durur.

$V_1$ içindeki ayrıtlar $23$, $56$ ve $26$'dır, $V_2$ içinde ise ayrıt yoktur. Demek ki 3 silme yeterlidir. @thm:tstb-furedi ile verilen sınır $16 - 12 = 4$'tür ve @eq:tstb-inner burada $12 + 3 \le 5 \cdot 3 \le 16$ biçimini alır. @thm:tstb-efps ile verilen sınır $\min(6, 12 - \frac{4 \cdot 144}{64}) = 3$'tür.

Gerçek sayı 2'dir. $\{0, 2, 5, 7\}$ ve $\{1, 3, 4, 6\}$ taraflarıyla yalnızca $07$ ve $34$ ayrıtları bir tarafın içinde kalır. Bir silme yeterli değildir. Her $i$ için $i, i + 1, i + 2, i + 3, i + 4$ köşeleri bir 5-döngü oluşturur. Bir $\{i, i + 1\}$ ayrıtı bu 8 döngünün 4'ünde, bir $\{i, i + 4\}$ ayrıtı ise 2'sinde bulunur, bu yüzden tek bir ayrıtın her silinişinden sonra geriye bir 5-döngü kalır.
:::

Demek ki algoritma hızlıdır ve bir güvencesi vardır, ama en iyi bölüntüyü bulmaz. Örnekteki çizge her köşeden aynı görünür, bu yüzden $x_1$ için başka bir seçim işe yaramazdı.

## Kesin silme sayısı

En küçük silme sayısını bulmak için $V$'nin iki tarafa ayrıldığı bütün bölüntüleri karşılaştırmamız gerekir. Bu bir [[max-cut|en büyük kesim]] problemidir ve bütün çizgeler için hızlı bir yöntem bilinmemektedir. Yaklaşık olarak $n \le 20$ için bütün $2^{n-1}$ bölüntüyü deneyebiliriz. Program bunları, her adımda bir köşenin taraf değiştirdiği bir sırayla dolaşır. $v$ taraf değiştirirse, $v$'den eski tarafına giden ayrıtlar artık bir tarafın içinde kalmaz, yeni tarafına giden ayrıtlar ise bir tarafın içinde kalmaya başlar. Bu yüzden yeniden saymamız gerekmez.

```go file=examples/D7/stability/stability.go region=distance
inner, s := g.Edges(), uint32(0)
least, side = inner, s
for i := uint32(1); i < 1<<(len(g)-1); i++ {
    v := bits.TrailingZeros32(i)
    same := g[v] & s
    if s>>v&1 == 0 {
        same = g[v] &^ s
    }
    inner += bits.OnesCount32(g[v]) - 2*bits.OnesCount32(same)
    s ^= 1 << v
    if inner < least {
        least, side = inner, s
    }
}
```

Burada `s` taraflardan biridir, `inner` iki tarafın içindeki ayrıtların sayısıdır ve `same`, $v$'nin eski taraftaki komşularının kümesidir.

## Bütün küçük üçgen içermeyen çizgeler

`TriangleFree` fonksiyonu $n$ köşeli üçgen içermeyen çizgeleri, her izomorfizma sınıfından bir tane olmak üzere listeler. Köşeleri birbiri ardına ekler ve yeni bir köşenin komşuluğu bağımsız bir küme olmalıdır. Tablo bu listelerden ne elde ettiğimizi gösteriyor.

| $n$ | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| üçgen içermeyen çizgeler | 14 | 38 | 107 | 410 | 1897 | 12 172 |
| iki parçalı çizgeler | 13 | 35 | 88 | 303 | 1119 | 5479 |

$n = 5$ için üçgen içermeyen çizgelerden yalnızca beşgen iki parçalı değildir. $n = 10$ için çizgelerin yarısından fazlası iki parçalı değildir, ama bunların çoğu iki parçalı bir çizgeye yakındır. `Table(10)`, @fig:tstb-landscape içindeki noktaları verir: her ayrıt sayısı için bir maksimum. En büyük değer 4'tür ve yalnızca $m = 20$ için ortaya çıkar. Erdős'ün sanısı değerin en çok $\frac{100}{25} = 4$ olduğunu söyler, dolayısıyla $n = 10$ için arama sanıyı ispatlar. @exr:tstb-compute-distance aynısını daha küçük $n$ değerleri için yapar.

::: check chk:tstb-computing
1. @alg:tstb-partition ile verilen algoritmayı, beşgene bir köşe daha eklenip bu köşenin beşgenin bir köşesiyle birleştirildiği çizge üzerinde elle çalıştırın. Parçaların içinde kaç ayrıt kalır?
2. Algoritma her çizge üzerinde çalışabilir. $x_1, x_2, \dots$ köşeleri ne oluşturur ve sayıları $G$ hakkında ne söyler?
3. `Distance` neden $2^n$ değil de yalnızca $2^{n-1}$ adım gerektirir?
:::
