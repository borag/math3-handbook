---
title: "G(n, 1/2)'nin kromatik sayısı"
source: content/D4-probabilistic-method/09-janson/05-jsn-chromatic.md
source_hash: "00b3301a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin uygun bir boyaması köşelerini bağımsız kümelere ayırır (@def:chromatic-number). Dolayısıyla $n$ köşeli bir $G$ çizgesi için $\chi(G) \ge n / \alpha(G)$'dir ve bu, $G(n, 1/2)$'de yaklaşık $n / (2 \log_2 n)$ renk verir. Bollobás [@bollobas1988], bu alt sınırın doğru değer olduğunu gösterdi. Aşağıdaki ispat, @thm:jsn-clique-tail teoremindeki kuyruk sınırını $n / \log_2^2 n$ köşeli her kümede kullanır.

## Bollobás teoremi

::: theorem thm:jsn-chromatic (G(n, 1/2)'nin kromatik sayısı) {lean="none: rests on thm:jsn-clique-tail; the proof is long"}
Her $\varepsilon > 0$ için
$$ \mathbb{P}\Big( (1 - \varepsilon) \frac{n}{2 \log_2 n} \le \chi(G(n, 1/2)) \le (1 + \varepsilon) \frac{n}{2 \log_2 n} \Big) \to 1 . $$
:::

::: proof
$G = G(n, 1/2)$ ve $L = \log_2 n$ olsun.

Alt sınır. @cor:jsn-independence-number gereğince yüksek olasılıkla $\alpha(G) < 2L + 2$'dir. O zaman $\chi(G) \ge n / \alpha(G) > n / (2L + 2)$ olur ve bu, büyük $n$ için en az $(1 - \varepsilon) \, n / (2L)$'dir.

Üst sınır. $m = \lfloor n / L^2 \rfloor$ olsun; böylece büyük $n$ için $m \ge n / (2L^2)$'dir. $k = k_0(m) - 3$ olsun; burada $k_0(m)$, $G(m, 1/2)$'nin $k_0$'ıdır. Köşelerden oluşan bir $W$ $m$-kümesi için üretilmiş $G[W]$ çizgesinin dağılımı $G(m, 1/2)$'ninkidir. Tümleyenine uygulanan @thm:jsn-clique-tail gereğince, büyük $n$ için
$$ \mathbb{P}\big( \alpha(G[W]) < k \big) \le \exp\Big( -\frac{m^2}{6 (2 \log_2 m + 1)^8} \Big) \le \exp\Big( -\frac{n^2}{24 L^4 (2L + 1)^8} \Big) , $$
çünkü $m^2 \ge n^2 / (4L^4)$ ve $\log_2 m \le L$'dir. En çok $2^n$ tane $W$ kümesi vardır. @thm:union-bound gereğince, $\alpha(G[W]) < k$ olan bir $W$ $m$-kümesinin bulunması olasılığı en çok $2^n \exp\big( -n^2 / (24 L^4 (2L + 1)^8) \big)$'dir ve bu $0$'a yakınsar.

Şimdi her $m$-kümenin $k$ büyüklüğünde bir bağımsız kümesi olsun. O zaman en az $m$ köşeli her kümenin de vardır. $G$'yi şöyle boyayın. En az $m$ köşenin rengi olmadığı sürece, bunlardan $k$ tanesinden oluşan bir bağımsız küme seçin ve ona yeni bir renk verin. Her adım $k$ köşeyi boyar, dolayısıyla en çok $n/k$ adım vardır. Kalan, sayısı $m$'den az olan köşelerin her birine kendine ait bir renk verin. Bu, en çok $n/k + m$ renkli uygun bir boyamadır.

Geriye $k$'yi alttan sınırlamak kalır. @prop:smm-clique-k0 gereğince $k_0(m) > 2 \log_2 m - 2 \log_2 \log_2 m - 2$'dir. Burada $\log_2 m \ge L - 1 - 2 \log_2 L$ ve $\log_2 \log_2 m \le \log_2 L$'dir. Dolayısıyla $k > 2L - 6 \log_2 L - 7$ olur ve yüksek olasılıkla, büyük $n$ için
$$ \chi(G) \le \frac{n}{2L - 6 \log_2 L - 7} + \frac{n}{L^2} \le (1 + \varepsilon) \frac{n}{2L} $$
olur.
:::

Birleşim sınırı $2^n$ küme üzerinden alınır, dolayısıyla ispat $2^{-n}$'den çok daha küçük bir kuyruk sınırı gerektirir. Bölüm 3'ün sınırı $n$'nin bir kuvvetidir ve bunun için fazla zayıftır. Bollobás kuyruk sınırını, $k$ büyüklüğündeki ayrıt ayrık kliklerin en büyük sayısı olan $Y$'nin açığa çıkarma martingaliyle ispatladı. Bir ayrıt değiştiğinde $Y$ en çok $1$ değişir, dolayısıyla @cor:expo-graph-lipschitz uygulanır ve $\mathbb{E} Y$ üzerine bir alt sınır, $e^{-n^{2 - o(1)}}$ biçiminde bir sınır verir. Bunun için gerekenleri Bölüm 7 verir (@thm:expo-bounded-differences, @prop:expo-independence).

## Büyük bağımsız kümelerle boyama

İspat bir boyama algoritması önerir: büyük bir bağımsız kümeyi çıkarın, ona bir renk verin ve tekrarlayın. Program her adımda bir en büyük bağımsız küme alır. Kümeyi, tümleyenin bir en büyük kliği olarak, @alg:smm-clique-number içindeki aramayla bulur.

::: algorithm alg:jsn-greedy-coloring (Tekrar tekrar büyük bağımsız kümelerle boyama)
1. $U$ bütün köşelerin kümesi ve $c = 0$ olsun
2. $U$ boş olmadığı sürece bir en büyük $I \subseteq U$ bağımsız kümesi bulun
3. $I$'nın köşelerine $c$ rengini verin, $I$'yı $U$'dan çıkarın ve $c$'ye $1$ ekleyin
4. renkleri ve renk sayısı $c$'yi döndürün
:::

```go file=examples/D4/janson/janson.go region=greedy-coloring
k := 0
for count(left) > 0 {
    for _, v := range h.MaxClique(left) {
        color[v] = k
        left[v/64] &^= 1 << (v % 64)
    }
    k++
}
```

Burada `h` çizgenin tümleyenidir ve `left`, $U$'nun köşelerini bitler olarak tutar. Boyama uygundur, çünkü her sınıf bağımsızdır. İlk sınıfın büyüklüğü $\alpha(G)$'dir, dolayısıyla renk sayısı en az $n / \alpha(G)$'dir. Test bu iki olguyu ve sınıf büyüklüklerinin artmadığını kontrol eder. Her adım zor bir problem çözer, bu yüzden program büyük $n$ için yavaştır. Grimmett ve McDiarmid [@grimmettmcdiarmid1975], sırayla her köşeye komşularının kullanmadığı en küçük rengi veren açgözlü boyamanın yüksek olasılıkla yaklaşık $n / \log_2 n$ renk kullandığını gösterdi. @fig:jsn-coloring, programın bir örnek için bulduğu sınıfları gösteriyor.

::: figure fig:jsn-coloring {fig=d4-jsn-coloring width=1}
@alg:jsn-greedy-coloring algoritmasının $G(200, 1/2)$'nin bir örneği (tohum 3) için bulduğu $28$ renk sınıfının büyüklükleri, sırayla: $11, 11, 11, 10, 10, 10$, sonra büyüklüğü $9$ olan yedi sınıf ve böylece $3, 2, 1, 1$'e kadar. Noktalar, her adımdan önce kalan köşelerin sayısı $m$ için $k_0(m)$'yi verir ve her noktanın sütununa uzaklığı en çok $1$'dir. İlk $16$ sınıf $150$ köşeyi kaplar. $\alpha = 11$ olduğundan en az $\lceil 200/11 \rceil = 19$ renk gereklidir.
:::

Sınıf büyüklükleri, ispattaki gibi, kalan köşelerin $k_0$'ını izler. Son $12$ sınıf son $50$ köşeyi boyar ve bunlar küçüktür, çünkü az köşe kalmıştır. İspat, kalan az sayıdaki köşenin her birine bir renk verir ve $m = n / \log_2^2 n$ bedeli yalnızca büyük $n$ için küçüktür. @fig:jsn-chromatic, $n \le 200$ için renk sayısını sınırlarla karşılaştırıyor.

::: figure fig:jsn-chromatic {fig=d4-jsn-chromatic width=1}
$n = 25, 50, \dots, 200$ için $\chi(G(n, 1/2))$ üzerine sınırlar; her çizge, @fig:jsn-coloring içindeki örneğin (tohum 3) ilk $n$ köşesi üzerindeki alt çizgesidir. Dolu noktalar, @alg:jsn-greedy-coloring algoritmasının renk sayılarıdır; $8$'den $28$'e kadardır. İçi boş noktalar $\lceil n/\alpha \rceil$ alt sınırlarıdır; $4$'ten $19$'a kadardır. $n/(2 \log_2 n)$ mavi eğrisi bütün noktaların altında, $13.08$'de, $n/\log_2 n$ kesikli eğrisi ise $26.16$'da biter.
:::

Bu büyüklüklerde @thm:jsn-chromatic teoreminin iki tarafı birbirinden uzaktır. $n/\alpha$ alt sınırı $n/(2 \log_2 n)$'nin üstündedir, çünkü $\alpha$, $2 \log_2 n$'den $2 \log_2 \log_2 n + O(1)$ kadar küçük olan $k_0$'a yakındır. Teoremdeki yakınsama yavaştır.

::: check chk:jsn-chromatic
1. Her $m$-kümenin $k$ büyüklüğünde bir bağımsız kümesi varsa en az $m$ köşeli her kümenin neden vardır?
2. $n = 2^{20}$ için $m = \lfloor n / \log_2^2 n \rfloor$ sayısını ve $k = 2L - 6 \log_2 L - 7$'nin aşağı yuvarlanmış değeriyle $n/k + m$ sınırını bulun.
3. @alg:jsn-greedy-coloring algoritmasının çıktısı her zaman en iyi boyama mıdır?
:::
