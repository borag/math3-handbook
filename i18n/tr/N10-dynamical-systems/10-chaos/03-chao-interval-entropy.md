---
title: Aralık dönüşümlerinin entropisi
source: content/N10-dynamical-systems/10-chaos/03-chao-interval-entropy.md
source_hash: "d0c93991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir aralık dönüşümü için entropi, yinelemelerin grafiklerinden okunabilir. $f$, $[0, 1]$ üzerinde sürekli olsun. $f$'nin her $[c_{i-1}, c_i]$ üzerinde kesin monoton olduğu $0 = c_0 < c_1 < \cdots < c_\ell = 1$ noktaları varsa $f$'ye parçalı monoton denir. Böyle $\ell$ sayılarının en küçüğüne **monoton parça sayısı** (lap number) denir ve $\ell(f)$ ile gösterilir. Bu aralıklar $f$'nin monoton parçalarıdır. @fig:chao-laps, $\mu = 3.83$ için lojistik dönüşümün yinelemelerini gösteriyor. Monoton parça sayıları $2, 4, 8, 14$'tür.

::: figure fig:chao-laps {fig=n10-chao-laps panels=4 width=1.0}
$[0, 1]$ üzerinde $f(x) = 3.83\, x(1 - x)$ için $f, f^2, f^3, f^4$ grafikleri (köşegen kesikli çizgiyle) ve monoton parça sayıları. $f^4$'ün tümseklerinin yükseklikleri eşit değildir. $f^3$'ün bazı parçalarının görüntüleri $\frac12$ dönüm noktasını içermez, bu yüzden $f^4$ onları katlamaz ve $16$ yerine $14$ parçası olur.
:::

$f_\mu$ gibi tek tepeli bir dönüşümün iki monoton parçası vardır. $f^n$, bir $J$ parçasını bir $I$ aralığı üzerine gönderiyorsa, $f$'nin $c$ dönüm noktası $I$ içinde olmadıkça $f^{n+1} = f \circ f^n$ dönüşümü $J$ üzerinde monotondur. $c$ içindeyse $J$, $f^{n+1}$'in iki parçasına ayrılır. Yani monoton parça sayıları ancak bütün parçaların görüntüleri $c$'yi içerdiği sürece ikiye katlanır. Aynı akıl yürütme $f \circ g$ için uygulanırsa şu bulunur:
$$ \ell(f \circ g) \le \ell(f) \, \ell(g) , \qquad \ell(f^{m + n}) \le \ell(f^m) \, \ell(f^n) . $$ {#eq:chao-laps-sub}
Böylece $a_n = \log \ell(f^n)$ için $a_{m+n} \le a_m + a_n$ olur ve @exr:chao-entropy-power içindeki alt toplamsal diziler lemması gereğince $a_n / n$, $\inf_n a_n/n$ değerine yakınsar.

::: theorem thm:chao-misiurewicz-szlenk (Misiurewicz ve Szlenk)
$f$, $[0, 1]$ üzerinde sürekli ve parçalı monoton bir dönüşüm olsun. O zaman şu eşitlik geçerlidir:
$$ h(f) = \lim_{n \to \infty} \frac1n \log \ell(f^n) . $$ {#eq:chao-misiurewicz-szlenk}
:::

::: proof
$h(f)$'nin limitten büyük olmadığını ispatlayalım. Öbür eşitsizlik [@misiurewicz1980] kaynağındadır. $E$ bir $(n, \varepsilon)$-ayrılmış küme olsun ve $J$, $f^n$'in bir monoton parçası olsun. $i \le n$ olan her $f^i$, $J$ üzerinde monotondur: $f^i$ $J$ içindeki bir noktada dönseydi, $f^n = f^{n-i} \circ f^i$ bu noktanın iki yanında aynı değeri alırdı. $E \cap J$ noktalarını $x_1 < \cdots < x_m$ diye sıralayın. Her $i < n$ için $f^i([x_k, x_{k+1}])$ aralıkları üst üste binmez, bu yüzden şu eşitsizlik geçerlidir:
$$ \sum_{k=1}^{m-1} \bigl| f^i(x_{k+1}) - f^i(x_k) \bigr| \le 1 . $$
$i < n$ üzerinden toplayınca en fazla $n$ bulunur. $E$ ayrılmış olduğundan her $k$ için $i < n$ olan bir terim en az $\varepsilon$'dur. Yani $(m - 1) \varepsilon \le n$ olur ve şu bulunur:
$$ s(n, \varepsilon) \le \ell(f^n) \Bigl( \frac{n}{\varepsilon} + 1 \Bigr) . $$
Logaritma alın, $n$'ye bölün ve $n \to \infty$ yapın: $n/\varepsilon + 1$ çarpanı bir katkı vermez.
:::

Çadır dönüşümünde $\ell(T^n) = 2^n$ olur, bu yüzden $h(T) = \log 2$ ve @thm:chao-entropy-conjugacy ile $h(L) = \log 2$ bulunur. Lojistik aile için monoton parça sayıları, yukarıdaki gibi her parçanın görüntüsü izlenerek hesaplanır. Görüntüler, uçları $c$'nin yörüngesinde ve $[0, 1]$'in uçlarının yörüngelerinde bulunan aralıklardır. Bu yüzden birbirinden farklı az sayıda aralık ortaya çıkar ve her biri taşıdığı parça sayısıyla birlikte bir kez saklanır.

::: algorithm alg:chao-laps (Tek tepeli bir dönüşümün monoton parça sayıları)
1. girdi: $[0, 1]$ üzerinde $c$ dönüm noktalı tek tepeli bir $f$ dönüşümü ve bir adım sayısı $n$
2. $C \leftarrow \{ [0, 1] \mapsto 1 \}$, aralıklardan sayılara giden bir tablo
3. $k = 1, \ldots, n$ için: $C'$ boş bir tablo olsun. $C$'nin her $[a, b] \mapsto m$ elemanı için: $a < c < b$ ise $m$'yi $C'$ içinde $f([a, c])$ ve $f([c, b])$ elemanlarına ekleyin, değilse $f([a, b])$ elemanına ekleyin. $\ell_k$, $C'$ sayılarının toplamı olsun ve $C \leftarrow C'$ yapın
4. $\ell_1, \ldots, \ell_n$ değerlerini döndürün
:::

Go paketi `chaos` içindeki `Laps` fonksiyonu algoritmayı izler ve `Entropy` fonksiyonu $\log(\ell_n/\ell_{n-1})$ tahminini döndürür. Sayılar en çok $2^n$ olur ve `Laps` fonksiyonu, sayıların $64$ bite sığması için $n > 62$ değerini reddeder.

```go file=examples/N10/chaos/chaos.go region=laps
type iv struct{ lo, hi float64 }
mk := func(a, b float64) iv { return iv{math.Min(a, b), math.Max(a, b)} }
count := map[iv]int64{{0, 1}: 1}
out := make([]int64, n)
for k := 0; k < n; k++ {
    next := map[iv]int64{}
    var total int64
    for j, m := range count {
        if j.lo < c && c < j.hi {
            next[mk(f(j.lo), f(c))] += m
            next[mk(f(j.hi), f(c))] += m
            total += 2 * m
        } else {
            next[mk(f(j.lo), f(j.hi))] += m
            total += m
        }
    }
    count, out[k] = next, total
}
return out, nil
```

$\mu = 3.83$ için $2, 4, 8, 14, 24, 40, 66, 108$ değerlerini, $\mu = 3.9$ için $2, 4, 8, 16, 30, 54, 96, 168$ değerlerini verir. Oranlar $1.618$ ve $1.716$ değerlerine yaklaşır. Çekicinin bir $2$-çevrim olduğu $\mu = 3.2$ için $\ell(f^n) = 2n$ verir. Bu da pozitif entropi için fazla yavaş büyür.

Lojistik aile için daha hızlı bir yöntem, @def:logi-kneading içindeki yoğurma dizisini kullanır. $\theta_0 = 1$ ve $\theta_i = \epsilon_1 \cdots \epsilon_i$ olsun. Burada $f^i(c) < c$ ise $\epsilon_i = 1$, $f^i(c) > c$ ise $\epsilon_i = -1$ olur. Milnor ve Thurston, $h(f) = -\log t_*$ olduğunu ispatladı. Burada $t_*$, $\sum_{i \ge 0} \theta_i t^i$ ifadesinin $(0, 1)$ içindeki en küçük sıfırıdır ve böyle bir sıfır yoksa $h(f) = 0$ olur [@milnor1988]. @fig:chao-entropy-logistic bu yöntemi kullanır.

::: figure fig:chao-entropy-logistic {fig=n10-chao-entropy-logistic panels=1 width=0.8}
$3.4 \le \mu \le 4$ için $h(f_\mu)$ topolojik entropisi, $301$ parametrede yoğurma serisinin $400$ teriminden hesaplanmıştır. Çağlayanın limiti olan $\mu_\infty = 3.5699$ değerine kadar $0$'dır, sonra $\mu = 4$ için $\log 2$ değerine kadar büyür. $1 + \sqrt8$ noktasında açılan üç periyotlu pencere boyunca $\log \frac{1 + \sqrt5}{2}$ değerinde sabittir. $\mu = 3.7, 3.83, 3.9$ ve $4$ için monoton parça sayıları onunla $10^{-3}$ hassasiyetinde uyuşur.
:::

$\mu$ büyüdükçe entropi hiçbir zaman azalmaz. Yoğurma dizisi azalmaz (@thm:logi-monotone-kneading) ve entropi onun monoton bir fonksiyonudur [@milnor1988]. Entropi tam olarak $\mu_\infty$ değerine kadar $0$'dır; oraya kadar periyotlar $2$'nin kuvvetleridir. Bu, burada ispatsız verilen genel bir teoremin bir durumudur. Bir aralığın sürekli bir dönüşümünün entropisi, ancak ve ancak asal periyodu $2$'nin kuvveti olmayan bir periyodik noktası varsa pozitiftir [@demelo1993]. @thm:logi-sharkovskii gereğince böyle bir dönüşümün, yeterince büyük her $k$ için $2^k \cdot 3$ periyotlu noktaları vardır.

::: check chk:chao-interval-entropy
1. $[0, 1]$ üzerinde $f(x) = x^2$ ve $f(x) = 1 - x$ için $\ell(f^n)$ değerlerini ve her birinin entropisini bulun.
2. $\ell(f) = 3$ olsun. @eq:chao-laps-sub eşitsizliğinin izin verdiği en büyük entropi nedir?
3. $\mu = 3.83$ için çekici bir $3$-çevrimdir. Entropi buna rağmen neden pozitiftir?
:::
