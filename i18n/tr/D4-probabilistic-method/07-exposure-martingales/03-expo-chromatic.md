---
title: "Kromatik sayı az sayıda değer alır"
source: content/D4-probabilistic-method/07-exposure-martingales/03-expo-chromatic.md
source_hash: "fba61188"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kromatik sayı köşe Lipschitz'dir, bu yüzden @cor:expo-graph-lipschitz sonucunun 2. maddesi onun beklenen değeri etrafında $\sqrt{n}$ büyüklüğünde bir pencere verir. Seyrek çizgeler için Shamir ve Spencer [@shamirspencer1987] çok daha küçük bir pencere buldu. Sonucu, az renkli bir boyamayı bozan köşelerin sayısına uyguladılar.

## Martingalin yolları

@fig:expo-paths, $\chi$'nin altı köşedeki köşe açığa çıkarma martingalini gösteriyor. Yollar beklenen değerde başlar ve her adım, yeni bir köşeden önceki köşelere giden ikilileri açığa çıkarır.

::: figure fig:expo-paths {fig=d4-expo-paths width=1}
$G(6, 1/2)$'nin kromatik sayısının $Y_1, \dots, Y_6$ köşe açığa çıkarma martingali, örneklenmiş 20 çizge boyunca (tohum 11). Beklenen değerler, $[6]$ üzerindeki $2^{15}$ çizgenin hepsi üzerinden kesindir. Her yol $\mathbb{E}\chi = 98\,513/32\,768 \approx 3.01$'de başlar ve her adımda en çok 1 değişir. Yollar 4 çizge için 2'de, 11 çizge için 3'te ve 5 çizge için 4'te biter.
:::

Bir arama, 60 köşeli bir çizgenin kromatik sayısını bulur.

::: algorithm alg:expo-chromatic-exact (Kesin kromatik sayı)
1. $n$ renk her zaman yettiğinden $b = n$ olsun ve hiçbir köşe boyanmamışken $\mathrm{place}(0)$'ı çağırın; burada $\mathrm{place}(u)$, $u$ renk kullanımdayken 2, 3 ve 4 numaralı adımları yapar
2. her köşenin bir rengi varsa $b = u$ olsun ve geri dönün
3. boyanmamış köşeler arasından, boyanmış komşularında en çok sayıda farklı renk görülen bir $v$ köşesi seçin
4. $v$'nin hiçbir komşusunda bulunmayan her $c = 1, \dots, \min(u + 1, b - 1)$ rengi için: $v$'ye $c$ rengini verin, $\mathrm{place}(\max(u, c))$'yi çağırın ve $v$'nin rengini kaldırın
5. $b$'yi döndürün
:::

Yeni bir renk her zaman $u + 1$ rengidir, bu yüzden arama, yalnızca renklerin adları farklı olan boyamaları denemez. Her dal, $b$ renk gerektireceği anda durur, dolayısıyla bulunan son boyama en az sayıda renk kullanır.

```go file=examples/D4/martingale/martingale.go region=chromatic
// ChromaticNumber gives the least number of colors of a proper coloring of g, for at most MaxChromatic vertices.
// It colors next the vertex that sees the most colors, tries the colors in order, and stops a branch that uses as
// many colors as the best coloring found so far.
func ChromaticNumber(g Graph) (int, error) {
    if g.N < 0 || g.N > MaxChromatic {
        return 0, ErrSize
    }
    color := make([]int, g.N) // 0 means not colored yet
    best := g.N
    var place func(done, used int)
    place = func(done, used int) {
        if done == g.N {
            best = used
            return
        }
        v, seen := -1, -1
        for w := 0; w < g.N; w++ {
            if color[w] != 0 {
                continue
            }
            var mask uint64
            for u := 0; u < g.N; u++ {
                if color[u] != 0 && g.HasEdge(u, w) {
                    mask |= 1 << uint(color[u])
                }
            }
            if s := bits.OnesCount64(mask); s > seen {
                v, seen = w, s
            }
        }
        for c := 1; c <= used+1 && c < best; c++ {
            free := true
            for u := 0; u < g.N; u++ {
                if color[u] == c && g.HasEdge(u, v) {
                    free = false
                    break
                }
            }
            if free {
                color[v] = c
                place(done+1, max(used, c))
                color[v] = 0
            }
        }
    }
    place(0, 0)
    return best, nil
}
```

`TestChromaticEdgeLipschitz` testi, 100 tane $G(20, 1/2)$ çizgesinin (tohum 7) her birinde rastgele bir ikiliyi değiştirir ve $\chi$'nin en çok 1 değiştiğini kontrol eder. `TestChromaticKnown` boş çizgeyi, bir yolu, $C_7$ döngüsünü, $K_7$ tam çizgesini ve Petersen çizgesini kontrol eder.

## Küçük kümeler 3-boyanabilirdir

Seyrek bir rastgele çizgede küçük köşe kümelerinin içinde az ayrıt vardır. Dört renk gerektiren bir çizgenin çok ayrıtlı bir parçası vardır, bu yüzden küçük kümeler için en çok üç renk gerekir.

::: lemma lem:expo-three-colorable (Küçük kümeler 3-boyanabilirdir) {lean="none: a first moment bound on dense small subgraphs of `G(n, p)`; the proof is long"}
$\alpha > 5/6$ ve $c > 0$ sabit ve $p = n^{-\alpha}$ olsun. O zaman yüksek olasılıkla, $G(n, p)$'nin en çok $c \sqrt{n}$ köşeli her kümesinin ürettiği çizge 3-boyanabilirdir.
:::

::: proof
$|S| \le c \sqrt{n}$ olan bir $S$ kümesinin ürettiği çizgenin 3-boyanabilir olmadığını varsayın. $G[T]$ 3-boyanabilir olmayacak biçimde minimal bir $T \subseteq S$ seçin ve $t = |T|$ olsun. $T$'nin her $v$ köşesinin $T$'de en az 3 komşusu vardır. Aksi hâlde $G[T \setminus \{v\}]$'yi 3 renkle boyayın (bu, $T$'nin minimalliği gereğince mümkündür) ve $v$'ye, sayısı en çok 2 olan komşularının kullanmadığı bir renk verin. Demek ki $G[T]$'nin en az $3t/2$ ayrıtı vardır. Ayrıca $t \ge 4$'tür, çünkü en çok 3 köşeli her çizge 3-boyanabilirdir.

$m = \lceil 3t/2 \rceil$ olsun. $t$ köşeli bir kümenin içinde en az $m$ ayrıt bulunması olasılığı en çok $\binom{\binom{t}{2}}{m} p^m$'dir. $\binom{a}{m} \le (ea/m)^m$ ve $\binom{t}{2} \le t^2/2$ ile bu, en çok $(e t^2 p/(2m))^m \le (etp/3)^m$'dir. $t \le c\sqrt{n}$ için, büyük $n$'de $etp/3 \le ec n^{1/2 - \alpha}/3 < 1$ olur, dolayısıyla $(etp/3)^m \le (etp/3)^{3t/2}$. Birleşim sınırı (P1, @thm:union-bound) gereğince
$$ \mathbb{P}(\text{koşulu bozan bir } S \text{ vardır}) \le \sum_{t=4}^{\lfloor c\sqrt{n} \rfloor} \binom{n}{t} \Big( \frac{etp}{3} \Big)^{3t/2} \le \sum_{t=4}^{\lfloor c\sqrt{n} \rfloor} \Big( \frac{en}{t} \Big)^t \Big( \frac{etp}{3} \Big)^{3t/2} . $$
Üssü $t$ olan kuvvetin tabanı şudur:
$$ \frac{e^{5/2}}{3^{3/2}} \, n \, t^{1/2} \, p^{3/2} \le \frac{e^{5/2} c^{1/2}}{3^{3/2}} \, n^{5/4 - 3\alpha/2} = q . $$
$\alpha > 5/6$ olduğundan $5/4 - 3\alpha/2$ üssü negatiftir ve $q \to 0$. Toplam en çok $\sum_{t \ge 4} q^t = q^4/(1 - q)$'dur ve bu 0'a yakınsar.
:::

## Shamir ve Spencer teoremi

::: theorem thm:expo-shamir-spencer (Seyrek çizgeler için dört değer) {lean="none: rests on lem:expo-three-colorable and martingale concentration"}
$\alpha > 5/6$ sabit ve $p = n^{-\alpha}$ olsun. O zaman şu koşulu sağlayan $u = u(n)$ tam sayıları vardır:
$$ \mathbb{P}\big( u \le \chi(G(n, p)) \le u + 3 \big) \to 1 \qquad \text{şu limitte: } n \to \infty . $$
:::

::: proof
$G = G(n, p)$ olsun ve $0 < \varepsilon < 1$ olan bir $\varepsilon$ sabitleyin. $u = u(n, \varepsilon)$, $\mathbb{P}(\chi(G) \le u) > \varepsilon$ olan en küçük tam sayı olsun. O zaman $\mathbb{P}(\chi(G) \le u - 1) \le \varepsilon$, dolayısıyla $\mathbb{P}(\chi(G) \ge u) \ge 1 - \varepsilon$.

$Y(H)$, $H - S$'nin $u$ renkle bir boyaması olacak biçimde $H$'nin köşelerinden oluşan bir $S$ kümesinin en küçük büyüklüğü olsun. O zaman $Y$ köşe Lipschitz'dir. $H$ ile $H'$, $v$ köşesi dışında aynıysa ve $S$, $H$ için işe yarıyorsa $H' - (S \cup \{v\})$, $H - S$'nin bir alt çizgesidir; dolayısıyla $S \cup \{v\}$, $H'$ için işe yarar ve $Y(H') \le Y(H) + 1$ olur.

$e^{-2\lambda^2} = \varepsilon$ olacak biçimde $\lambda = \sqrt{\ln(1/\varepsilon)/2}$ ve $w = \lambda \sqrt{n - 1}$ olsun. $\mathbb{E}Y \ge w$ olduğunu varsayın. O zaman @cor:expo-graph-lipschitz sonucunun 2. maddesinin alt kuyruğu
$$ \mathbb{P}(\chi(G) \le u) = \mathbb{P}(Y = 0) \le \mathbb{P}(Y - \mathbb{E}Y \le -w) \le \varepsilon , $$
verir ve bu $u$'nun seçimiyle çelişir. Demek ki $\mathbb{E}Y < w$ ve üst kuyruk $\mathbb{P}(Y \ge 2w) \le \mathbb{P}(Y - \mathbb{E}Y \ge w) \le \varepsilon$ verir.

Demek ki en az $1 - \varepsilon$ olasılıkla, $2w \le 2\lambda \sqrt{n}$ sayısından az köşesi olan ve $G - S$'nin $u$ renkle bir boyaması olmasını sağlayan bir $S$ kümesi vardır. $c = 2\lambda$ ile @lem:expo-three-colorable gereğince, yüksek olasılıkla böyle her $S$'nin ürettiği çizge 3-boyanabilirdir. O zaman $S$ üzerinde üç yeni renk, $G$'nin $u + 3$ renkle bir boyamasını verir. Dolayısıyla
$$ \mathbb{P}\big( u(n, \varepsilon) \le \chi(G) \le u(n, \varepsilon) + 3 \big) \ge 1 - 2\varepsilon - o(1) . $$

Geriye $\varepsilon$'u kaldırmak kalır. $j \ge 2$ için, yukarıdaki olasılık $\varepsilon = 1/j$ ile her $n \ge n_j$ için en az $1 - 3/j$ olacak biçimde $n_j$ seçin; $n_2 < n_3 < \cdots$ olsun. $n_j \le n < n_{j+1}$ için $u(n) = u(n, 1/j)$, $n < n_2$ için $u(n) = 1$ olsun. $n \ge n_j$ için olasılık en az $1 - 3/j$'dir, dolayısıyla 1'e yakınsar.
:::

İspat $u$'yu hiçbir zaman bulmaz. Yalnızca, $\chi$'nin dağılımının kütlesinin çoğunun ardışık dört tam sayı üzerinde olduğunu gösterir. Shamir ve Spencer bu aralıkta beş değer olduğunu ispatladı; dört değerli biçim [@alon2016] içindedir. T. Łuczak $\alpha > 5/6$ için ardışık iki değer olduğunu ispatladı [@luczak1991], N. Alon ve M. Krivelevich de bunu her $\alpha > 1/2$'ye genişletti [@alonkrivelevich1997]. Shamir ve Spencer ayrıca her $\alpha > 1/2$ için değerlerin sayısının sınırlı olduğunu gösterdi (@exr:expo-bounded-values).

::: check chk:expo-chromatic
1. @thm:expo-shamir-spencer teoreminin ispatında neden $\mathbb{P}(Y = 0) = \mathbb{P}(\chi(G) \le u)$'dur?
2. $\varepsilon = 0.01$ için $\lambda$'yı ve ispatın kullandığı, @lem:expo-three-colorable lemmasındaki $c$ sabitini bulun.
3. @lem:expo-three-colorable, $p = 1/2$ için neden geçersizdir?
:::
