---
title: Adım başına en ucuz döngü
source: content/C7-combinatorial-optimization/03-paths-trees/04-spst-mean-cycle.md
source_hash: "1d2fed56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makine adım adım çalışıyor. Durumları bir yönlü çizgenin köşeleridir, her adım bir yaydır ve yayın maliyeti o adımda ödenir. Makine yıllarca çalışıyor. Adımları iyi seçersek uzun vadede bir adım kaça mal olur? Uzun bir yürüyüş döngülerin çevresinde dolanmak zorundadır. Demek ki soru, *adım başına* en ucuz döngünün hangisi olduğudur. @fig:spst-karp, elle hesaplayacağımız bir örneği gösterir.

::: figure fig:spst-karp {fig=c7-spst-karp width=0.95}
Küçük bir yönlü çizgede Karp formülü. Solda: maliyetleriyle birlikte yaylar. En iyi döngünün iki yayı kalındır. Sağda: $k$ satırında, $s$'den $v$'ye giden tam olarak $k$ yaylı bir yürüyüşün en küçük $d_k(v)$ maliyeti yazılıdır; $\infty$, böyle bir yürüyüş olmadığı anlamına gelir. Son satırda, 5 yaylı hiçbir yürüyüşün ulaşmadığı $s$ dışındaki her köşe için en büyük oran yazılıdır. Bu sayıların en küçüğü $3/2$'dir.
:::

## Bir yürüyüş tablosu

Şeklin solundaki yönlü çizgeyi alın. $s$'den çıkan yaylar, maliyeti 1 olan $s \to a$ ile maliyeti 4 olan $s \to c$'dir. Öbürleri maliyeti 2 olan $a \to b$, maliyeti 1 olan $b \to c$, maliyeti 2 olan $c \to a$, maliyeti 1 olan $c \to d$ ve maliyeti 2 olan $d \to c$'dir. İki döngü vardır. $a, b, c$ döngüsünün maliyeti 5'tir ve 3 yayı vardır, yani ortalaması $5/3$'tür. $c, d$ döngüsünün maliyeti 3'tür ve 2 yayı vardır, yani ortalaması $3/2$'dir. İkinci döngü daha iyidir.

::: definition def:spst-mean-cycle (En küçük ortalama)
$D$, $c$ gerçek maliyetleri olan bir yönlü çizge olsun. $\lvert C \rvert$ yaylı bir $C$ döngüsünün *ortalaması* $c(C) / \lvert C \rvert$'dir. $D$'nin bir döngüsü varsa $\mu^*$, bir döngünün en küçük ortalamasıdır. Ortalaması $\mu^*$ olan bir döngüye **en küçük ortalamalı döngü** (minimum mean cycle) denir.
:::

Bir yönlü çizgenin çok büyük sayıda döngüsü olabilir. Ama bir sertifika vardır. Her yayın maliyetini bir $\mu$ sayısı kadar düşürün. O zaman bir $C$ döngüsünün maliyeti $c(C) - \mu \lvert C \rvert$ olur ve bu, ancak ve ancak döngünün ortalaması $\mu$'den küçükse negatiftir. @sec:spst-potentials kısmından şunu elde ederiz:
$$ \mu^* = \max \{ \mu : \text{maliyetler } c - \mu \text{ iken bir olurlu potansiyel var} \} . $$ {#eq:spst-mean-dual}
Örnekte $\mu = 3/2$ için $\pi(s) = 0$, $\pi(a) = -\tfrac12$, $\pi(b) = 0$, $\pi(c) = -\tfrac12$, $\pi(d) = -1$ potansiyeli $c - \tfrac32$ maliyetleri için olurludur. Bu, hiçbir döngünün ortalamasının $\tfrac32$'nin altında olmadığını ispatlar. Sağ taraf, bilinmeyenleri $\mu$ ve $\pi(v)$ olan bir doğrusal programdır.

$\mu$ için ikili arama işe yarardı; her değer için Bellman ve Ford'un algoritması bir kez çalıştırılırdı. Karp, yalnızca bir tablo gerektiren bir formül buldu [@karp1978]. $k \ge 0$ için $d_k(v)$, $s$'den $v$'ye giden *tam olarak* $k$ yaylı bir yürüyüşün en küçük maliyeti olsun; böyle bir yürüyüş yoksa $\infty$ olsun. Tablonun satırları şöyle bulunur:
$$ d_0(s) = 0, \quad d_0(v) = \infty \ (v \ne s), \quad d_k(w) = \min_{a = (v, w)} \bigl( d_{k-1}(v) + c(a) \bigr) . $$ {#eq:spst-karp-rows}

::: theorem thm:spst-karp (Karp) {lean="none: Mathlib has no minimum mean cycle; checked by the Go tests"}
$D$'nin $n$ köşesi ve $m$ yayı olsun, bütün köşelere $s$'den ulaşılabilsin ve $D$'nin bir döngüsü olsun. O zaman
$$ \mu^* = \min_{v : \, d_n(v) < \infty} \ \max_{0 \le k < n, \ d_k(v) < \infty} \ \frac{d_n(v) - d_k(v)}{n - k} . $$ {#eq:spst-karp}
Minimuma $v$'de ulaşılsın ve $W$, $s$'den $v$'ye giden, $n$ yaylı ve maliyeti $d_n(v)$ olan bir yürüyüş olsun. O zaman $W$ bir döngü içerir ve $W$ üzerindeki *her* döngünün, yani $W$'nin başka bir köşe tekrarı olmadan kapanan her parçasının, ortalaması $\mu^*$'dır. Tablo ve minimum $O(nm)$ adım sürer.
:::

::: proof
$c$'nin yerine $c - \mu^*$ koyun. O zaman $d_k(v)$, $k \mu^*$ kadar düşer, dolayısıyla her oran $\mu^*$ kadar düşer ve döngülerin ortalamaları da $\mu^*$ kadar düşer. Demek ki $\mu^* = 0$ olduğunu varsayabiliriz. Şimdi negatif döngü yoktur ve maliyeti 0 olan bir $C$ döngüsü vardır. @eq:spst-karp içindeki maksimum için $M(v)$ yazarız.

*$d_n(v) < \infty$ olan her $v$ için $M(v) \ge 0$'dır.* Negatif döngü olmadığından $s$'den $v$'ye giden en kısa yollardan birinde köşe tekrarı yoktur. Bu yolun $k \le n - 1$ yayı vardır, dolayısıyla $d_k(v) = \delta(s, v)$ olur. $n$ yaylı bir yürüyüş daha ucuz değildir, dolayısıyla $d_n(v) - d_k(v) \ge 0$ olur.

*Bir $v$ için $M(v) = 0$'dır.* $u$, $C$'nin bir köşesi olsun. $s$'den $u$'ya bir en kısa yolla gidin, sonra $C$'nin çevresinde tekrar tekrar dolanın. Bu sonsuz yürüyüşün baştan alınan her parçası, $s$'den parçanın bittiği köşeye giden bir en kısa yoldur. Çünkü $C$ üzerindeki $x$'e kadar olan parçanın maliyetinin $\delta(s, x)$'ten büyük olduğunu varsayın. O zaman $x$'e giden bir en ucuz yürüyüş, $C$ üzerinde $u$'ya bir sonraki uğrayışa kadar sürdürülürse, oraya kadar olan parçadan daha ucuz olur. Ama o parçanın maliyeti $\delta(s, u) + 0$'dır; bu bir çelişkidir. $u$'dan önce yürüyüş bir en kısa yoldur ve bunun $s$'den başlayan parçaları da en kısadır. $v$, $n$ yaydan sonraki köşe olsun. O zaman $d_n(v) = \delta(s, v)$ olur. Bütün $d_k(v)$ sayıları en az $\delta(s, v)$'dir, dolayısıyla $M(v) \le 0$ olur.

*Döngü.* $M(v) = 0$ olsun ve $W$, $n$ yaylı ve maliyeti $d_n(v)$ olan bir yürüyüş olsun. $M(v) \le 0$ olduğundan her $k \le n - 1$ için $d_n(v) \le d_k(v)$ olur ve bu sayılardan biri $\delta(s, v)$'dir. Demek ki $W$'nin maliyeti $\delta(s, v)$'dir. $W$, tekrarlarla birlikte $n + 1$ köşeye uğrar, dolayısıyla bir döngü içerir. $W$'den bir $C'$ döngüsünü çıkarın. Geri kalan, $s$'den $v$'ye giden bir yürüyüştür ve maliyeti en az $\delta(s, v)$'dir. Demek ki $c(C') \le 0$, dolayısıyla $c(C') = 0$ olur.

*Zaman.* Tablonun her satırı her yaya bir kez bakar. İlkinden sonra $n$ satır vardır. Oranlar $O(n^2)$ adım sürer ve bütün köşelere ulaşılabildiğinden $n - 1 \le m$ olur.
:::

Örnekte $n = 5$'tir ve 5. satırda $a$, $b$, $c$ ve $d$ için sonlu değerler vardır. $c$ için $d_5(c) = 7$'dir ve daha önceki sonlu değerler $d_1 = 4$, $d_3 = 4$, $d_4 = 9$'dur. Oranlar şunlardır:
$$ \frac{7 - 4}{5 - 1} = \frac34, \quad \frac{7 - 4}{5 - 3} = \frac32, \quad \frac{7 - 9}{5 - 4} = -2 . $$
En büyüğü $3/2$'dir. Öbür köşelerde 5, $5/3$ ve 5 bulunur. Minimum, $c$'deki $3/2$'dir. 5 yaylı ve maliyeti 7 olan yürüyüş $s, a, b, c, d, c$'dir ve $c, d$ döngüsünü içerir.

::: pitfall pit:spst-karp-infinite (Var olmayan değerler)
Maksimum yalnızca sonlu $d_k(v)$ değerleri üzerinden, minimum ise $d_n(v)$ değeri sonlu olan köşeler üzerinden alınır. Bir program $\infty$ yerine büyük bir sayı saklarsa bir oran, mutlak değeri büyük bir negatif sayı ya da büyük bir pozitif sayı olabilir ve cevap yanlış olur. Her $v$ için $d_n(v) = \infty$ ise hiçbir yürüyüşün $n$ yayı yoktur ve yönlü çizgede döngü yoktur.
:::

Her köşeye bir köşeden ulaşılamıyorsa ne yapmalı? O zaman yeni bir $q$ köşesi ve $q$'dan her köşeye maliyeti 0 olan bir yay ekleyin. Bu, yeni bir döngü oluşturmaz. $n + 1$ köşeli yeni yönlü çizgede, $q$'dan başlayan $k + 1$ yaylı yürüyüşler, $D$'nin herhangi bir yerden başlayan $k$ yaylı yürüyüşleridir. $v \ne q$ için yeni tabloda $d_0(v) = \infty$ olur. Demek ki @eq:spst-karp, *her* $v$ köşesi için $d_0(v) = 0$ alınarak $D$ için yine geçerlidir. Program bunu böyle yapar ve oranları kesir kullanmadan karşılaştırır.

```go file=examples/C7/paths/karp.go region=karp
end, num, den := -1, 0, 1 // the best quotient so far is num/den, at the vertex end
for v := range n {
    if cost[n][v] == None {
        continue
    }
    p, q := cost[n][v]-cost[0][v], n // the largest quotient at v, over k from 0 to n−1
    for k := 1; k < n; k++ {
        if cost[k][v] != None && (cost[n][v]-cost[k][v])*q > p*(n-k) {
            p, q = cost[n][v]-cost[k][v], n-k
        }
    }
    if end < 0 || p*den < num*q {
        end, num, den = v, p, q
    }
}
```

::: check chk:spst-mean-cycle
1. Örnekte $c \to d$ yayının maliyeti 1 yerine 2 olsun. Şimdi $\mu^*$ nedir?
2. Bir çizgenin her ayrıtının yerine, maliyeti ayrıtınkine eşit olan iki yay koyun. $\mu^*$ nedir?
3. Ortalaması *en büyük* olan bir döngüyü nasıl bulursunuz?
:::
