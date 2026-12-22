---
title: İniş ile kongrüent sayılar
source: content/T4-elliptic-curves/05-two-descent/04-tdsc-examples.md
source_hash: "c2bbb6ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda, kongrüent sayıların $E_n : y^2 = x^3 - n^2x$ eğrileri üzerinde tam 2-iniş uygulanır. Burada $e_1 = 0$, $e_2 = n$, $e_3 = -n$ ve $n$ karesiz bir sayıdır. Mertebesi 2 olan noktaların görüntüleri şunlardır:
$$ \delta(T_1) = (-1, -n) , \qquad \delta(T_2) = (n, 2) , \qquad \delta(T_3) = (-n, -2n) , $$
bunlar $(-n^2, -n)$, $(n, 2n^2)$ ve $(-n, -2n)$ ikililerinden kareler atılarak bulunur. $n$ çift olduğunda $-2n$ ile onun karesiz kısmı olan $-n/2$ kastedilir. @sec:tdsc-local kısmındaki gerçek test, $d_1d_2 > 0$ olan ikilileri tutar.

## Üçgenler ve noktalar

Kenarları rasyonel $a$, $b$, $c$ ve alanı $n = ab/2$ olan bir dik üçgen, $E_n$ üzerinde
$$ (x, y) = \left( \frac{c^2}{4}, \; \frac{c(a^2 - b^2)}{8} \right) $$
noktasını verir. Gerçekten $x^2 - n^2 = (c^4 - 4a^2b^2)/16 = (a^2 - b^2)^2/16$ olur, dolayısıyla $x^3 - n^2x = y^2$ sağlanır. Burada $a \neq b$ olur, çünkü aksi hâlde $c = a\sqrt{2}$ irrasyonel olurdu. Bu yüzden $y \neq 0$ olur. 3, 4, 5 üçgeni, $E_6$ üzerinde $(25/4, -35/8)$ noktasını verir. Bu, girişteki $2P$ noktasıdır. Bölüm 11 karşıtını ispatlar: $y \neq 0$ olan bir nokta bir üçgen verir.

Demek ki $E_n(\mathbb{Q})$ yalnızca $O$, $T_1$, $T_2$, $T_3$ olmak üzere dört noktadan oluşuyorsa $n$ kongrüent değildir. $n = 1, 2, 3$ için burulma daha büyük değildir. $p = 7$ ve $p = 11$ asalları $2n$'yi bölmez ve $\#\tilde{E}_n(\mathbb{F}_7) = 8$, $\#\tilde{E}_n(\mathbb{F}_{11}) = 12$ olur. @thm:tors-reduction-injective gereğince burulmanın mertebesi 4'ü böler.

## Rank 0

::: proposition prop:tdsc-x3-minus-x ($y^2 = x^3 - x$ eğrisi)
$y^2 = x^3 - x$ eğrisinin rankı 0'dır ve $E(\mathbb{Q}) = \{O, (0, 0), (1, 0), (-1, 0)\}$ olur. Dolayısıyla 1 kongrüent bir sayı değildir.
:::

::: proof
Burada $(e_1 - e_2)(e_1 - e_3) = -1$ ve $(e_2 - e_1)(e_2 - e_3) = 2$ olur. Bu yüzden $d_1 \in \{\pm 1\}$ ve $d_2 \in \{\pm 1, \pm 2\}$ olur, yani sekiz aday vardır. Gerçek test $(1, 1)$, $(1, 2)$, $(-1, -1)$ ve $(-1, -2)$ ikililerini tutar. Bunlar $\delta(O)$, $\delta(T_2)$, $\delta(T_1)$ ve $\delta(T_3)$'tür. Böylece görüntü 4 elemanlıdır ve @thm:tdsc-rank-formula gereğince $r = 0$ olur. Burulmanın mertebesi 4'ü böler, bu yüzden $E(\mathbb{Q})$ sıralanan dört noktadan oluşur.
:::

Gerçek test $n = 1$ durumunu çözer. Bu, rasyonel kenarlı hiçbir dik üçgenin alanının 1 olamayacağını söyleyen Fermat teoremidir ve @thm:dio-right-triangle teoreminin bir durumudur. $n = 2$ ve $n = 3$ için 2-adik test de gerekir.

::: proposition prop:tdsc-n2-n3 ($y^2 = x^3 - 4x$ ve $y^2 = x^3 - 9x$ eğrileri)
$E_2$ ve $E_3$ eğrilerinin rankı 0'dır ve rasyonel noktaları $O$ ile mertebesi 2 olan üç noktadır. Dolayısıyla 2 ve 3 kongrüent sayı değildir.
:::

::: proof
Gerçek testi geçen ikililer bir $G$ grubu oluşturur ve $\delta$'nın görüntüsü $G$'nin bir alt grubudur. $H$, $O$, $T_1$, $T_2$, $T_3$ noktalarının dört görüntüsünden oluşan alt grup olsun. Bu görüntüler birbirinden farklıdır, çünkü her $\delta(T_i)$'nin 1'den farklı bir koordinatı vardır. Görüntü $H$'den büyükse, $H$'den farklı bir $gH$ yan kümesinin tamamını içerir ve özel olarak, istediğimiz bir temsilciyi de içerir.

$n = 2$ için adaylarda $d_1, d_2 \in \{\pm 1, \pm 2\}$ olur, dolayısıyla $G$ 8 elemanlıdır ve $H = \{(1, 1), (-1, -2), (2, 2), (-2, -1)\}$ olur. Diğer yan küme $(1, 2)$'yi içerir ve @sec:tdsc-local kısmı $C_{1,2}$'nin 2-adik noktası olmadığını göstermişti.

$n = 3$ için $d_1 \in \{\pm 1, \pm 3\}$ ve $d_2 \in \{\pm 1, \pm 2, \pm 3, \pm 6\}$ olur, dolayısıyla $G$ 16 elemanlıdır. Burada $H = \{(1, 1), (-1, -3), (3, 2), (-3, -6)\}$ olur ve diğer üç yan küme $(1, 2)$, $(1, 3)$ ve $(1, 6)$'yı içerir. $C_{1, k}$ örtüsünün denklemleri şunlardır:
$$ u^2 - kv^2 = 3t^2 , \qquad u^2 - kw^2 = -3t^2 . $$
$\mathbb{Z}_2$ üzerinde ilkel bir çözüm alın ve karelerin mod 8'de 0, 1 ya da 4 olduğunu hatırlayın.

- $k = 2$. 2 modülünde $u \equiv t$ olur. İkisi de çift olsaydı $2v^2 = u^2 - 3t^2 \equiv 0 \pmod 4$ eşitliği $v$'yi çift yapardı, aynı şekilde $w$'yi de. Demek ki $u$ ve $t$ tek sayıdır ve $2v^2 = u^2 - 3t^2 \equiv 6 \pmod 8$ olur. O zaman $v^2 \equiv 3 \pmod 4$ olur, bu imkânsızdır.
- $k = 3$. $u^2 - 3v^2$ değerleri mod 8'de 0, 1, 4, 5 ve 6'dır, bu yüzden $t$ çifttir. O zaman $u^2 - 3v^2 \equiv 0 \pmod 4$ eşitliği $u$ ve $v$'yi çift yapar, aynı şekilde $w$'yi de.
- $k = 6$. $u^2 - 6w^2$ değerleri mod 8'de 0, 1, 2, 3, 4 ve 6'dır, hiçbir zaman $-3 \equiv 5$ olmaz, bu yüzden $t$ çifttir. O zaman $u^2 \equiv 2v^2 \pmod 4$ eşitliği önce $u$'yu, sonra $v$'yi çift yapar, aynı şekilde $w$'yi de.

Demek ki $H$'den başka hiçbir yan küme görüntüyle kesişmez ve $r = 0$ olur. Burulmanın mertebesi 4'ü böler, bu da ispatı bitirir.
:::

## Rank 1

$n = 6$ için $P = (-3, 9)$ noktasının mertebesi 2 değildir ve bu nokta inişin bulması gereken sekiz ikiliyi verir.

::: proposition prop:tdsc-n6 ($y^2 = x^3 - 36x$ eğrisi)
$E_6 : y^2 = x^3 - 36x$ eğrisinin rankı 1'dir ve $\delta(E_6(\mathbb{Q}))$ kümesi şudur:
$$ \{(1, 1), (-1, -6), (6, 2), (-6, -3), (-3, -1), (3, 6), (-2, -2), (2, 3)\} . $$
:::

::: proof
İlk dört ikili $O$ ile $T_i$ noktalarının görüntüleridir ve $H$'yi oluşturur. $P$'nin görüntüsü $(-3, -1) \notin H$ olur. Bu yüzden görüntü, $H$ ile $(-3, -1)$'in ürettiği 8 elemanlı $H'$ alt grubunu içerir. Bu alt grup, sıralanan kümedir.

Adaylarda $d_1, d_2 \in \{\pm 1, \pm 2, \pm 3, \pm 6\}$ olur ve gerçek test 32 ikiliden oluşan bir $G$ grubu bırakır. Böylece $G/H'$ dört elemanlıdır ve $H'$'den farklı üç yan küme $(1, 2)$, $(1, 3)$ ve $(1, 6)$'yı içerir. $n = 3$ için yaptığımız gibi $C_{1, k}$ örtülerini eleriz, bu kez denklemler $u^2 - kv^2 = 6t^2$ ve $u^2 - kw^2 = -6t^2$ olur.

- $k = 2$. Burada $u$ çifttir. $u = 2u_1$ alınırsa denklemler $2u_1^2 - v^2 = 3t^2$ ve $2u_1^2 - w^2 = -3t^2$ olur. Demek ki $v \equiv t \equiv w \pmod 2$ olur ve $u$ çift olduğundan üçü de tek sayıdır. O zaman $2u_1^2 = v^2 + 3t^2 \equiv 4 \pmod 8$ ve $u_1^2 \equiv 2 \pmod 4$ olur, bu imkânsızdır.
- $k = 3$. 2 modülünde $u \equiv v \equiv w$ olur. Çift olsalardı $6t^2 \equiv 0 \pmod 4$ eşitliği $t$'yi çift yapardı. Demek ki $u$, $v$, $w$ tek sayıdır. Denklemleri birbirinden çıkarmak $3(w^2 - v^2) = 12t^2$ verir ve $w^2 - v^2 \equiv 0 \pmod 8$ olduğundan $t$ çifttir. O zaman $u^2 - 3v^2 \equiv 6 \pmod 8$ olurken $6t^2 \equiv 0 \pmod 8$ olur.
- $k = 6$. Burada $u = 2u_1$ çifttir ve $2u_1^2 = 3(v^2 + t^2) = 3(w^2 - t^2)$ olur. Demek ki $v$, $w$, $t$ ya hepsi tek sayı ya hepsi çift sayıdır ve tek sayı olmaları gerekir. O zaman $v^2 + t^2 \equiv 2 \pmod 8$ eşitliği $2u_1^2 \equiv 6 \pmod 8$ verir ve $u_1^2 \equiv 3 \pmod 4$ olur.

Böylece görüntü $8 = 2^{1+2}$ elemanlı $H'$'dür ve @thm:tdsc-rank-formula gereğince $r = 1$ olur.
:::

@fig:tdsc-grid içindeki resim, $E_6$'nın 64 adayını bir arada gösteriyor. Izgara algoritması, görüntünün dışındaki her adayın 2'de zaten elendiğini bulur ve arama, görüntüdeki sekiz ikilinin her biri için bir nokta bulur. Örneğin $(2, 3)$ ikilisine $x = 18$, $(1, 1)$ ikilisine $2P$ karşılık gelir.

::: figure fig:tdsc-grid {fig=t4-tdsc-grid width=0.85}
$y^2 = x^3 - 36x$ eğrisinin 64 adayı $(d_1, d_2)$; $d_1$ yatay, $d_2$ düşey. R ile işaretli hücreler gerçek testte, 2 ile işaretli hücreler 2'deki testte elenir. Dolu sekiz hücreye rasyonel noktalar karşılık gelir ve bunlar $x$-koordinatlarıyla etiketlenmiştir.
:::

5 sayısında da durum aynıdır. $E_5$ üzerinde $(-4, 6)$ noktası için $\delta = (-4, -9) = (-1, -1)$ olur ve bu, $O$ ile $T_i$ noktalarının dört görüntüsünün dışındadır. Gerçek test 32 adaydan 16'sını bırakır, yani bir yan küme kalır: $(1, 2)$'nin yan kümesi. $C_{1,2}$ üzerinde $u^2 - 2v^2 = 5t^2$ denklemi, $n = 3$'teki gibi $u$ ve $t$'nin tek sayı olmasını gerektirir, sonra $2v^2 \equiv -4 \pmod 8$ olur, yani $v^2 \equiv 2 \pmod 4$ çıkar. Demek ki $E_5$'in rankı 1'dir ve kenarları $3/2$, $20/3$ ve $41/6$ olan üçgen sayesinde 5 kongrüent bir sayıdır.

## Program

Adımlar tek bir algoritmada birleşir. Çıktısı rankı iki yandan sınırlar.

::: algorithm alg:tdsc-rank (Tam 2-iniş ile rank)
Girdi: birbirinden farklı $e_1$, $e_2$, $e_3$ tam sayıları ve bir arama sınırı $B$.

1. @alg:tdsc-grid algoritmasını çalıştırın. $\Sigma$ onun tuttuğu ikililerin kümesi olsun ve $\Sigma$'nın $2^{s+2}$ elemanı olsun.
2. $\Sigma$'nın her ikilisi için @alg:tdsc-search algoritmasını $B$ sınırıyla çalıştırın.
3. $F$, $\delta(E(\mathbb{Q})_{\mathrm{tors}})$ ile bir noktanın bulunduğu ikililerin ürettiği grup olsun ve $F$'nin $2^{f+2}$ elemanı olsun. Mertebesi 4 olan bir nokta yoksa $\delta(E(\mathbb{Q})_{\mathrm{tors}})$, $O$, $T_1$, $T_2$, $T_3$ noktalarının görüntülerinin kümesidir.
4. $f \leq r \leq s$ eşitsizliğini ve $\Sigma$'nın $F$ dışındaki ikililerini döndürün.
:::

Sınırlar geçerlidir, çünkü $F \subseteq \delta(E(\mathbb{Q})) \subseteq \Sigma$ olur ve hem $F$ hem $\Sigma$ birer gruptur. $f = s$ olduğunda rank bilinir.

```go file=examples/T4/descent/search.go region=rank
// Rank runs a complete 2-descent. The image of E(Q) contains the group
// generated by the pairs where Search finds a point, and lies in the set
// of locally soluble candidates, so the rank r has Lower <= r <= Upper.
func (c Curve) Rank(bound int64) Result {
    sel := c.Selmer()
    res := Result{Selmer: sel, Points: map[Pair]Point{}}
    gens := c.Torsion()
    for _, d := range sel {
        if p, ok := c.Search(d, bound); ok {
            res.Points[d] = p
            gens = append(gens, d)
        }
    }
    found := Generate(gens)
    for _, d := range sel {
        if !found[d] {
            res.Missing = append(res.Missing, d)
        }
    }
    res.Lower = log2(len(found)) - 2
    res.Upper = log2(len(sel)) - 2
    return res
}

```

$n = 1, 2, 3$ için program $0 \leq r \leq 0$, $n = 5, 6, 7$ için $1 \leq r \leq 1$ döndürür. $n = 7$ için nokta $(25, 120)$'dir ve $\delta = (1, 2)$ olur.

::: check chk:tdsc-examples
1. $E_{10} : y^2 = x^3 - 100x$ üzerinde $\delta(T_1)$, $\delta(T_2)$, $\delta(T_3)$ değerlerini hesaplayın.
2. $E_5$ üzerinde $(-4, 6)$'nın bir nokta olduğunu ve $2(-4, 6)$ noktasının $x$-koordinatının $1681/144$ olduğunu kontrol edin. Bu noktayı hangi üçgen verir?
3. $E_6$ üzerinde $x = 18$'in bir nokta verdiğini kontrol edin ve $\delta$ altındaki görüntüsünü hesaplayın.
:::
