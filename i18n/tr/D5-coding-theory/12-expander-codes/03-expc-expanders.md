---
title: "İki parçalı genişleticiler"
source: content/D5-coding-theory/12-expander-codes/03-expc-expanders.md
source_hash: "0df26c66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $S$ konum kümesi için, $S$'nin en az bir konumuna bağlı olan denetimlerin kümesi $N(S)$ olsun. Bütün konumların derecesi $c$ ise $|N(S)| \le c|S|$'dir. Bütün küçük kümeler için bu sınıra yaklaşan çizgeler istiyoruz.

::: definition def:expc-expander (İki parçalı genişletici)
$c \ge 1$, $0 < \gamma \le 1$ ve $0 < \alpha < 1$ olsun. Her birinin derecesi $c$ olan $n$ konumlu iki parçalı bir çizgeye, aşağıdaki koşul sağlanıyorsa, $(c, \gamma, \alpha)$ **iki parçalı genişletici** (bipartite expander) denir:
$$ |N(S)| > \alpha c |S| \quad \text{boş olmayan her } S \text{ kümesi için, yeter ki en çok } \gamma n \text{ konumu olsun.} $$ {#eq:expc-expansion}
:::

::: lean def:expc-expander
:::

Bir tek konum için bu geçerlidir, çünkü $|N(S)| = c$'dir. $\gamma n < 1$ için koşul boştur. Büyük kümeler için geçerli olamaz, çünkü $|N(S)| \le m$'dir. $\alpha$ 1'e yakınsa, küçük bir kümeden çıkan ayrıtların neredeyse hiçbir ikisi buluşmaz.

## Biricik komşular

::: definition def:expc-unique-neighbour (Biricik komşu)
$S$ bir konum kümesi olsun. $S$'nin tek bir konumuna bağlı olan bir denetime $S$'nin bir **biricik komşu**su (unique neighbour) denir.
:::

::: lean def:expc-unique-neighbour
:::

::: theorem thm:expc-unique (Genişleme biricik komşular verir)
$G$, $\alpha \ge 1/2$ olan bir $(c, \gamma, \alpha)$ iki parçalı genişletici olsun. O zaman en çok $\gamma n$ konumdan oluşan, boş olmayan her $S$ kümesinin $(2\alpha - 1)c|S|$'den çok biricik komşusu vardır. Özel olarak, en az bir tane vardır.
:::

::: proof
$u$, $S$'nin biricik komşularının sayısı olsun (@fig:expc-expansion, $u = 6$ olan bir küme gösterir). $N(S)$'nin öteki $|N(S)| - u$ denetiminin $S$'ye en az iki ayrıtı vardır. $S$'de $c|S|$ ayrıt vardır, dolayısıyla
$$ c|S| \ge u + 2(|N(S)| - u) = 2|N(S)| - u . $$
Demek ki @eq:expc-expansion gereğince $u \ge 2|N(S)| - c|S| > (2\alpha - 1)c|S|$'dir. $\alpha \ge 1/2$ için bu en az 0'dır, dolayısıyla $u > 0$'dır.
:::

::: lean thm:expc-unique
:::

::: figure fig:expc-expansion {fig=d5-expc-expansion width=0.72}
Derecesi 3 olan dört konum (dolu) ve denetimler arasındaki dokuz komşuları. Altı komşu biriciktir (çift daireler), üçünün ikişer ayrıtı vardır. İspat 12 ayrıtı sayar: $6 + 2 \cdot 3 = 12$.
:::

::: example ex:expc-lines (Noktalardan ve doğrulardan bir çizge)
Konumlar, $\mathbb{F}_{13}^2$ düzleminin 169 $(x, y)$ noktasıdır. Denetimler, $0 \le i \le 10$ ve $b \in \mathbb{F}_{13}$ olmak üzere 143 $y + ix = b$ doğrusudur. Bir noktayı, onu içeren doğrulara bağlayın. Her nokta, her $i$ için tek bir doğrunun üzerindedir, dolayısıyla $c = 11$'dir ve her doğrunun 13 noktası vardır.

İki nokta en çok bir ortak doğrunun üzerindedir. Bir $S$ kümesinin noktalarını birbiri ardına ekleyin. $r$. nokta en az $11 - (r - 1)$ yeni doğru getirir, dolayısıyla $s = |S|$ ile
$$ |N(S)| \ge 11s - \frac{s(s - 1)}{2} . $$
Bu, ancak ve ancak $s - 1 < 11/2$ ise, yani $s \le 6$ için $\frac{3}{4} \cdot 11s$'den büyüktür. Demek ki çizge bir $(11, 6/169, 3/4)$ iki parçalı genişleticidir. Bir program 143 denetimin rankını 133 bulur, dolayısıyla kodun boyutu 36'dır.
:::

## Az komşusu olan kümeleri arama

Bir $S$ kümesinin kaybı $c|S| - |N(S)|$'dir. Genişlemeyi kesin olarak bulmak için, büyüklüğü $s$ olan ve kaybı büyük olan bütün kümeler gerekir. $\binom{n}{s}$ küme vardır, ama hepsine uğramamız gerekmez. @exr:expc-peel gereğince, $r \ge 2$ konumlu ve kaybı $\ell$ olan bir kümenin öyle bir konumu vardır ki, o çıkarılınca kalan kayıp en az $\ell - \lfloor 2\ell/r \rfloor$ olur. Demek ki kümeleri her seferinde bir konum ekleyerek kurabiliriz.

::: algorithm alg:expc-expansion (Kaybı büyük olan bütün kümeler)
1. girdi: bütün konumlarının derecesi $c$ olan bir çizge, bir $s \ge 1$ büyüklüğü ve bir $\ell_s \ge 0$ kaybı
2. $r = s, \dots, 2$ için: $\ell_{r-1} = \ell_r - \lfloor 2\ell_r/r \rfloor$
3. liste, $\ell_1 \le 0$ ise bütün $\{i\}$ kümelerinden oluşur, $\ell_1 > 0$ ise boştur
4. $r = 2, \dots, s$ için: listenin yerine, $S$ listede, $i \notin S$ ve kaybı en az $\ell_r$ olan bütün $S \cup \{i\}$ kümelerini koyun
5. çıktı: liste
:::

Programda `shared[i]`, $i$'nin denetimlerinden $N(S)$'de olanların sayısı, `need[r]` ise $\ell_r$'dir.

```go file=examples/D5/expander/expander.go region=search
for r := 2; r <= s; r++ {
    var larger [][]int
    seen := map[string]bool{}
    for _, set := range sets {
        near := neighbours(g, set)
        shared := make([]int, len(g.Left)) // how many checks of i are in near
        for j := range near {
            for _, i := range g.Right[j] {
                shared[i]++
            }
        }
        for i := range g.Left {
            if c*(r-1)-len(near)+shared[i] < need[r] || slices.Contains(set, i) {
                continue
            }
            t := append(slices.Clone(set), i)
            slices.Sort(t)
            if k := key(t); !seen[k] {
                seen[k] = true
                larger = append(larger, t)
            }
        }
    }
    sets = larger
}
```

$G_{1000}$ için bu arama, $|S| = 1, \dots, 6$ için $|N(S)|$'nin kesin en küçük değerlerini verir. Bunlar $5, 7, 10, 13, 16$ ve $19$'dur. 7 değeri, üç ortak denetimi olan tek bir konum ikilisinden gelir. Bu ikili için $|N(S)|/(5|S|)$ oranı $0.7$'dir, dolayısıyla $G_{1000}$, $\alpha = 3/4$ ve $\gamma n \ge 2$ ile bir genişletici değildir. Daha büyük kümeler için arama çok uzun sürer. O zaman açgözlü bir arama az komşusu olan kümeler verir, dolayısıyla en küçük oran için yalnızca üst sınırlar verir (@fig:expc-random).

::: figure fig:expc-random {fig=d5-expc-random width=0.9}
$n = 1000$ olan üç rastgele $(c, 2c)$-düzenli çizgede, aynı büyüklükteki kümeler arasında en küçük $|N(S)|/(c|S|)$ oranı için üst sınırlar. Kümeler, 1000 başlangıcın hepsiyle yapılan açgözlü bir aramadan gelir. $c = 5$ ve $|S| \le 6$ için değerler kesindir.
:::

## Rastgele çizgeler genişler

$G_{1000}$'deki ikilinin gösterdiği gibi, küçük kümelerin şansı kötü olabilir. Büyük $n$ ve $c \ge 5$ için bu, $\alpha = 3/4$ iken bile küçük bir olasılıkla olur.

::: theorem thm:expc-random (Rastgele çizgeler genişleticidir) {lean="none: a union bound over all sets of positions in a random bipartite graph with limits; the proof is long"}
$c \ge 2$, $\beta > 0$ ve $0 < \alpha < 1 - 1/c$ olsun. Şu özelliği taşıyan bir $\gamma \in (0, 1]$ vardır. $m = \lceil \beta n \rceil$ olsun ve $n$ konumun her birini, $m$ denetim arasından düzgün dağılımla ve bağımsız olarak seçilen $c$ farklı denetime bağlayın. $n \to \infty$ iken bu çizgenin bir $(c, \gamma, \alpha)$ iki parçalı genişletici olması olasılığı 1'e yakınsar.
:::

::: proof
$\delta = (1 - \alpha)c - 1$ olsun; böylece $\delta > 0$'dır. $n$, $m \ge c$ olacak kadar büyük olsun. $\gamma$'yı daha sonra, $\alpha c \gamma \le \beta$ olacak biçimde seçiyoruz.

*Bir büyüklük.* $1 \le s \le \gamma n$ ve $t = \lfloor \alpha c s \rfloor$ olsun; böylece $t \le \beta n \le m$'dir. $p_s$, büyüklüğü $s$ olan en az bir $S$ kümesi için $|N(S)| \le \alpha c s$ olması olasılığı olsun. O zaman $N(S)$, $t$ denetimden oluşan bir $T$ kümesinin içindedir. $t < c$ için bu olanaksızdır. $t \ge c$ için $S$ ve $T$'yi sabitleyin. Bir konumun bütün denetimleri $\binom{t}{c}/\binom{m}{c} \le (t/m)^c$ olasılıkla $T$'dedir. Demek ki bu, $s$ konumun hepsi için en çok $(t/m)^{cs}$ olasılıkla olur. Bunun en az bir $(S, T)$ ikilisi için olması olasılığı, en çok böyle ikililerin beklenen sayısıdır (@eq:dp-count-mean), dolayısıyla
$$ p_s \le \binom{n}{s} \binom{m}{t} \Bigl( \frac{t}{m} \Bigr)^{cs} . $$ {#eq:expc-union}
$b^b/b! \le e^b$ olduğu için $\binom{a}{b} \le (ea/b)^b$'dir. O zaman sağ taraf en çok şudur:
$$ \Bigl( \frac{en}{s} \Bigr)^{s} e^{t} \Bigl( \frac{t}{m} \Bigr)^{cs - t} . $$
Burada $t \le \alpha c s$'dir, dolayısıyla $cs - t \ge (1 - \alpha)cs$'dir. Ayrıca $t/m \le \alpha c s/(\beta n) \le 1$'dir. Demek ki
$$ p_s \le \Bigl[ K \Bigl( \frac{s}{n} \Bigr)^{\delta} \Bigr]^{s} , \qquad K = e^{1 + \alpha c} \Bigl( \frac{\alpha c}{\beta} \Bigr)^{(1 - \alpha)c} . $$ {#eq:expc-term}

*Bütün büyüklükler.* $\gamma$'yı, $K \gamma^{\delta} \le 1/2$ de olacak kadar küçük seçin. $s \le \sqrt{n}$ için köşeli parantez en çok $\varepsilon_n = K n^{-\delta/2}$'dir. $\varepsilon_n \le 1/2$ olduğunda bu $p_s$'lerin toplamı en çok $\varepsilon_n + \varepsilon_n^2 + \dots \le 2\varepsilon_n$'dir. $\sqrt{n} < s \le \gamma n$ için $p_s \le 2^{-s}$'dir ve bu $p_s$'lerin toplamı en çok $2 \cdot 2^{-\sqrt{n}}$'dir. İki sınır da 0'a yakınsar.
:::

$\alpha < 1 - 1/c$ koşulu, en azından düzenli çizgeler için gereklidir (@exr:expc-cycles). Demek ki $\alpha \ge 3/4$ için $c \ge 5$, $\alpha \ge 1/2$ için $c \ge 3$ gerekir. İspattaki $\gamma$ küçüktür. $\beta = 1/2$ ve $\alpha = 3/4$ için $\gamma$, $c = 10$ iken yaklaşık $2.4 \cdot 10^{-5}$, $c = 20$ iken yaklaşık $2.2 \cdot 10^{-4}$'tür.

Teorem belirli bir çizge vermez ve @eq:expc-expansion özelliği için hızlı bir test içermez. Açık olarak verilen çizgeler bilinir. Sonraki ifade, M. Capalbo, O. Reingold, S. Vadhan ve A. Wigderson'ın, ispatlamadığımız bir teoremidir.

::: proposition prop:expc-capalbo (Açık genişleticiler, ispatsız) {lean="none: the construction of Capalbo, Reingold, Vadhan and Wigderson is not in Mathlib; the book gives no proof"}
$0 < \varepsilon < 1$ ve $0 < \beta \le 1$ olsun. Öyle bir $c$, bir $\gamma > 0$ ve bir algoritma vardır ki, algoritma sonsuz çoklukta $n$ için, $n$ konumlu ve en çok $\beta n$ denetimli bir $(c, \gamma, 1 - \varepsilon)$ iki parçalı genişletici kurar. Algoritmanın çalışma zamanı $n$'ye göre polinomdur.
:::

Bu, sabit bir $n/m$ oranı ve sabit bir $\varepsilon$ için [@capalbo2002, Teorem 7.1] sonucundan çıkar. $\alpha$'sı 1'e yakın olan çizgelere kayıpsız genişleticiler denir.

::: check chk:expc-expanders
1. @ex:expc-lines örneğinde $S$'nin 3 noktası olsun. Örnekteki sınır ve $\alpha \ge 1/2$ gerektiren @thm:expc-unique, biricik komşuların sayısı hakkında ne söyler?
2. Bir çizgede $c = 3$'tür ve iki konumun aynı üç denetimi vardır. Bu çizge hangi $\alpha$'lar için, $\gamma n \ge 2$ olan bir $(3, \gamma, \alpha)$ iki parçalı genişletici olabilir?
3. $\alpha < 1 - 1/c$ gerektiren @thm:expc-random, hangi $c$'ler için $\alpha = 0.9$ olan genişleticiler verir?
:::
