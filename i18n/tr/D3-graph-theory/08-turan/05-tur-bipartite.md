---
title: Yasaklı iki parçalı çizgeler
source: content/D3-graph-theory/08-turan/05-tur-bipartite.md
source_hash: "56a0b87b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$H$ iki parçalı ise, Turán çizgesi $T_2(n)$ büyük $n$ için $H$'yi içerir ve önceki kısımların sınırları hiçbir şey söylemez. Bu kısım, $\operatorname{ex}(n, H)$ değerinin o zaman $n^2$'den çok daha küçük olduğunu gösteriyor. 4-döngü için, sonlu bir geometriden alınan bir çizgeyle kesin mertebeyi, yani $n^{3/2}$'yi bulur.

## Kővári-Sós-Turán sınırı

Her iki parçalı $H$ çizgesi, bir $K_{s,t}$ çizgesinin alt çizgesidir. Bu yüzden $K_{s,t}$'yi yasaklamak yeter. İspat, çizgenin $K_{1,s}$ yıldızlarını @fig:tur-kst içindeki gibi iki yolla sayar.

::: figure fig:tur-kst {fig=d3-tur-kst width=0.65}
$s = 2$ ve $t = 3$ için çifte sayım. (a) Derecesi 4 olan bir köşe, $\binom{4}{2} = 6$ tane $K_{1,2}$ yıldızının merkezidir. (b) $\{x, y\}$ kümesi, $x$ ve $y$'nin her ortak komşusu için bir yıldızın yapraklar kümesidir. $K_{2,3}$ yoksa en çok iki tane vardır.
:::

::: theorem thm:tur-kst (Kővári-Sós-Turán sınırı) {lean="none: Mathlib defines the Zarankiewicz numbers but does not have the Kővári-Sós-Turán bound; the proof is long"}
$1 \le s \le t$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ \operatorname{ex}(n, K_{s,t}) \le \frac{1}{2} (t - 1)^{1/s}\, n^{2 - 1/s} + \frac{(s - 1)\, n}{2} . $$
:::

::: proof
$G$ çizgesinin $n$ köşesi ve $m$ ayrıtı olsun ve $K_{s,t}$ içermesin. $S$, $v$'nin $s$ komşusundan oluşan bir küme olmak üzere $(v, S)$ ikililerini sayın. Bir $v$ köşesi $\binom{\deg v}{s}$ ikilide bulunur. $s$ köşeli bir $S$ kümesi en çok $t - 1$ ikilide bulunur, çünkü $S$'nin $t$ ortak komşusu bir $K_{s,t}$ verirdi. Böylece şu eşitsizlik elde edilir:
$$ \sum_v \binom{\deg v}{s} \le (t - 1) \binom{n}{s} \le \frac{(t - 1)\, n^s}{s!} . $$ {#eq:tur-kst-count}
$y_v = \max(\deg v - s + 1, 0)$ olsun. O zaman $\binom{\deg v}{s} \ge y_v^s / s!$ olur: $\deg v < s$ iken iki taraf da 0'dır, aksi durumda $\deg v (\deg v - 1) \cdots (\deg v - s + 1)$ çarpımının $s$ çarpanının her biri en az $y_v$'dir. $\bar y$, $y_v$ değerlerinin aritmetik ortalaması olsun. $\bar y = 0$ ise bütün dereceler $s$'den küçüktür ve sınır geçerlidir. Değilse, $h \ge -1$ için Bernoulli eşitsizliği $(1 + h)^s \ge 1 + sh$ şunu verir: $y_v^s \ge \bar y^s + s \bar y^{s-1} (y_v - \bar y)$. Bunun $v$ üzerinden toplamı $\sum_v y_v^s \ge n \bar y^s$ verir. @eq:tur-kst-count ile şunu elde ederiz:
$$ n \bar y^s \le (t - 1)\, n^s , \qquad \text{yani} \qquad \bar y \le (t - 1)^{1/s}\, n^{1 - 1/s} . $$
Her $\deg v \le y_v + s - 1$ olduğundan $2m/n \le \bar y + s - 1$ olur ve sınır çıkar.
:::

Demek ki sabit $s$ ve $t$ için $\operatorname{ex}(n, K_{s,t}) = O(n^{2 - 1/s})$ ve her iki parçalı $H$ için $\operatorname{ex}(n, H) = o(n^2)$ olur. $s = t = 2$ için sınır $\operatorname{ex}(n, C_4) \le \frac{1}{2} n^{3/2} + \frac{n}{2}$ biçimini alır, çünkü $K_{2,2} = C_4$.

## 4-döngüsü olmayan bir geometri

İyi bir alt sınır için, iki köşenin hiçbir zaman iki ortak komşusu olmayan ama çoğu ikilinin bir ortak komşusu olan bir çizge gerekir. Sonlu geometri böyle bir çizge verir. Bir $p$ asalı için $p$ modülündeki tam sayılar bir $\mathbb{F}_p$ cismi oluşturur (@def:field). Kontrol edilecek tek nokta terslerdir: $a \not\equiv 0$ ise $x \mapsto ax$ dönüşümü $p$ sınıf üzerinde birebirdir, çünkü $p \mid a(x - y)$ ise $p \mid x - y$ olur. Bu yüzden bir $x$ için $ax \equiv 1$ olur.

$\mathbb{F}_p$ üzerindeki [projektif düzlem]{.idx}in noktaları, $\mathbb{F}_p^3$ içinde 0'dan geçen doğrulardır. Her nokta, sıfırdan farklı tek bir $x$ vektörünün sıfırdan farklı katlarından oluşan kümedir. Sıfırdan farklı $p^3 - 1$ vektör vardır ve her nokta bunlardan $p - 1$ tanesini içerir, yani $p^2 + p + 1$ nokta vardır. $(1, y, z)$, $(0, 1, z)$ ve $(0, 0, 1)$ vektörleri her noktayı bir kez adlandırır. $x \cdot y = x_1 y_1 + x_2 y_2 + x_3 y_3 = 0$ koşulu, $x$ ya da $y$ sıfırdan farklı bir skalerle çarpılınca değişmez, bu yüzden noktalar arasında bir bağıntıdır.

::: definition def:tur-polarity-graph (Kutupluluk çizgesi)
$p$ bir asal olsun. Köşeleri $\mathbb{F}_p$ üzerindeki projektif düzlemin $p^2 + p + 1$ noktası olan ve iki farklı $x$ ile $y$ noktasının $x \cdot y = 0$ olduğunda komşu olduğu çizgeye **kutupluluk çizgesi** (polarity graph) denir ve $\operatorname{ER}_p$ ile gösterilir.
:::

::: lean def:tur-polarity-graph
:::

$x \cdot x = 0$ olan bir $x$ noktası kendisine komşu olurdu ve bu ilmekleri dışarıda bırakırız. Bu noktalara [mutlak nokta]{.idx} denir. @fig:tur-polarity, $\operatorname{ER}_3$'ü gösteriyor.

::: figure fig:tur-polarity {fig=d3-tur-polarity width=0.48}
Her noktası koordinatlarıyla adlandırılmış $\operatorname{ER}_3$ kutupluluk çizgesi. 13 köşesi ve 24 ayrıtı vardır. İçi boş dört köşe mutlak noktalardır ve dereceleri 3'tür. Diğerlerinin derecesi 4'tür. Hiçbir iki köşenin iki ortak komşusu yoktur.
:::

::: theorem thm:tur-polarity (Kutupluluk çizgesi) {lean="none: needs the projective plane over ZMod p and counts of its points; the proof is long"}
$p$ bir asal olsun.

1. $\operatorname{ER}_p$'nin derecesi $p$ olan $p + 1$ köşesi ve derecesi $p + 1$ olan $p^2$ köşesi vardır, dolayısıyla $\frac{1}{2} p (p + 1)^2$ ayrıtı vardır.
2. $\operatorname{ER}_p$ içinde $C_4$ yoktur.
:::

::: proof
Madde 2'yi ispatlıyoruz; madde 1, @exr:tur-polarity alıştırmasıdır. Bir 4-döngüsünde, iki ortak komşusu olan iki karşıt köşe vardır. $x$ ve $y$ farklı noktalar olsun. Bir ortak komşu $z$, $x \cdot z = 0$ ve $y \cdot z = 0$ koşullarını sağlar. $x$ ve $y$ vektörleri doğrusal bağımsızdır, bu yüzden bu iki doğrusal denklemin çözüm uzayının boyutu $3 - 2 = 1$'dir. Bu uzay tek bir noktadır. Demek ki $x$ ve $y$'nin en çok bir ortak komşusu vardır.
:::

`examples/D3/extremal` içinde `Polarity` fonksiyonu, nokta listesinden $\operatorname{ER}_p$'yi kurar:

```go file=examples/D3/extremal/extremal.go region=polarity
for i, x := range pts {
    for j := i + 1; j < len(pts); j++ {
        y := pts[j]
        if (x[0]*y[0]+x[1]*y[1]+x[2]*y[2])%p == 0 {
            mustAdd(g, i, j)
        }
    }
}
```

Test, @thm:tur-polarity teoreminin iki maddesini de $p = 2, 3, 5, 7, 11, 13$ için, bütün köşe ikilileri üzerinde ortak komşu sayarak kontrol eder.

::: theorem thm:tur-c4 ($\operatorname{ex}(n, C_4)$ değerinin mertebesi) {lean="none: an asymptotic result that needs the polarity graphs and primes in short intervals"}
$n \to \infty$ iken $\operatorname{ex}(n, C_4) = \left(\frac{1}{2} + o(1)\right) n^{3/2}$ olur.
:::

::: proof
Üst sınır, $s = t = 2$ için @thm:tur-kst teoremidir. Alt sınır için, $p^2 + p + 1 \le n$ olacak şekilde en büyük asal $p$ olsun. $\operatorname{ER}_p$ çizgesine $n - p^2 - p - 1$ yalıtılmış köşe eklenerek elde edilen çizge $C_4$ içermez ve $\frac{1}{2} p (p+1)^2 > \frac{1}{2} p^3$ ayrıtı vardır. Sayı teorisinden bir olguyu ispatsız kullanıyoruz: her $\varepsilon > 0$ ve bütün büyük $x$ için $(1 - \varepsilon) x$ ile $x$ arasında bir asal vardır. Böylece $p \ge (1 - o(1)) \sqrt{n}$ olur ve çizgenin en az $(\frac{1}{2} - o(1))\, n^{3/2}$ ayrıtı vardır.
:::

Brown, $\mathbb{F}_p^3$ içindeki kürelerden, $K_{3,3}$ içermeyen ve yaklaşık $\frac{1}{2} n^{5/3}$ ayrıtlı çizgeler kurdu [@brown1966]. Demek ki @thm:tur-kst teoremindeki üs, $s = 2$ ve $s = 3$ için doğrudur. $K_{4,4}$ ve $C_8$ döngüsü için ekstremal sayının mertebesi bilinmiyor.

::: check chk:tur-bipartite
1. @thm:tur-kst teoremi $s = 1$ için ne verir? Bunu $K_{1,t}$ içermeyen çizgelerle kontrol edin.
2. $\mathbb{F}_2$ üzerindeki projektif düzlemin noktalarını listeleyin ve $\operatorname{ER}_2$'yi çizin.
3. İki farklı noktanın vektörlerinin neden doğrusal bağımsız olduğunu açıklayın.
:::
