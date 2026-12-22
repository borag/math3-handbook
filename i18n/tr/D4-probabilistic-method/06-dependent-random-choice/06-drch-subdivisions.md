---
title: "Yoğun çizgelerde altbölüntüler"
source: content/D4-probabilistic-method/06-dependent-random-choice/06-drch-subdivisions.md
source_hash: "c4e2b433"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $F$ çizgesinin bir [[graph-subdivision|altbölüntüsü]], $F$'nin her ayrıtının yerine bir yol koyar ve bu yolların ortak iç köşesi yoktur (@def:kur-subdivision). $F$'nin köşeleri dal köşeleridir. Her yolun tam olarak iki ayrıtı olduğunda sonuç, $F$'nin [1-altbölüntüsüdür]{.idx}. $F$'nin her ayrıtı üzerinde bir yeni köşesi vardır ve her yeni köşenin derecesi 2'dir.

$F$'nin 1-altbölüntüsü iki parçalıdır. Bir parça $V(F)$'dir, öteki parça ise her birinin ilk parçada 2 komşusu olan yeni köşelerden oluşur. Demek ki @lem:drch-embedding, $r = 2$ ile uygulanır. $F = K_k$ için ilk parçanın $a = k$ köşesi, ikinci parçanın $b = \binom{k}{2}$ köşesi vardır. @fig:drch-subdivision, $K_5$'i ve 1-altbölüntüsünü gösterir.

::: figure fig:drch-subdivision {fig=d4-drch-subdivision width=1}
(a) 5 köşesi vurgu renginde olan $K_5$ tam çizgesi. (b) 1-altbölüntüsü: 10 ayrıtın her birinin ortasında, küçük ve gri çizilmiş yeni bir köşe vardır. 1-altbölüntünün 15 köşesi ve 20 ayrıtı vardır.
:::

Bollobás ve Thomason ile onlardan bağımsız olarak Komlós ve Szemerédi, $c p^2 n$ ayrıtın, $n$ köşeli bir çizgede $K_p$'nin bir altbölüntüsünü zorunlu kıldığını ispatladı. Demek ki $\varepsilon n^2$ ayrıtlı bir çizgede, köşe sayısı $\sqrt{n}$ mertebesinde olan bir tam çizgenin bir altbölüntüsü vardır, ama yollar uzun olabilir. Erdős, $c$ yalnızca $\varepsilon$'a bağlı olmak üzere, $\varepsilon n^2$ ayrıtın, $c \sqrt{n}$ köşeli bir tam çizgenin 1-altbölüntüsünü zorunlu kılıp kılmadığını sordu [@foxsudakov2011, Kısım 3.2]. Bağımlı rastgele seçim kısa bir ispat verir.

::: theorem thm:drch-subdivision (Tam çizgelerin 1-altbölüntüleri) {lean="none: rests on dependent random choice and an embedding; the proof is long"}
$\varepsilon > 0$ olmak üzere $G$, $n$ köşeli ve en az $\varepsilon n^2$ ayrıtlı bir çizge olsun. O zaman $G$, $1 \le k \le \varepsilon^{3/2} \sqrt{n}$ olan her $k$ tam sayısı için $K_k$'nin 1-altbölüntüsünü içerir.
:::

::: proof
$k = 1$ durumu geçerlidir, çünkü $G$'nin bir köşesi vardır. $k \ge 2$ olsun. $G$'nin $n^2/2$'den az ayrıtı olduğundan $\varepsilon < 1/2$'dir. Ortalama derece $d \ge 2 \varepsilon n$'dir. $r = 2$, $a = k$ ve $m = k + \binom{k}{2}$, yani 1-altbölüntünün köşe sayısı olsun. O zaman $m \le k^2 \le \varepsilon^3 n$ olur.

$t$, $\varepsilon^t \le \sqrt{2/n}$ olan en küçük pozitif tam sayı olsun. $\varepsilon < 1$ olduğundan böyle bir $t$ vardır. $y = \varepsilon^t$ olsun; o zaman $n y^2 \le 2$ olur. @eq:drch-condition koşulunun sol tarafı en az şu kadardır:
$$ \frac{(2 \varepsilon n)^t}{n^{t-1}} - \frac{n^2}{2} \left( \frac{\varepsilon^3 n}{n} \right)^t = 2^t n y - \frac{n y}{2} \cdot n y^2 \ge 2^t n y - n y \ge n y . $$
$t = 1$ ise $n y = \varepsilon n \ge \varepsilon^{3/2} \sqrt{n} \ge k$ olur. $t \ge 2$ ise $t$'nin seçimi gereğince $\varepsilon^{t-1} > \sqrt{2/n}$'dir. Demek ki $n y > \varepsilon \sqrt{2n} > \varepsilon^{3/2} \sqrt{n} \ge k$ olur. Her iki durumda da @eq:drch-condition koşulu $a = k$ ile sağlanır.

@thm:drch-lemma gereğince $G$'nin, en az $k \ge 2$ köşeli ve herhangi 2 köşesinin en az $m = k + \binom{k}{2}$ ortak komşusu olan bir $U$ kümesi vardır. Demek ki $\lvert U \rvert \ge \max(k, 2)$ olur ve @lem:drch-embedding, $K_k$'nin 1-altbölüntüsünü verir.
:::

Fox ve Sudakov'un derlemesi $t = \log n / (2 \log (1/\varepsilon))$ alır; bu bir tam sayı olmayabilir ve yukarıdaki $t \ge 2$ durumu yuvarlamayı ele alır.

@fig:drch-subdivision-embed, gömme adımını $k = 4$ için gösterir. $K_4$'ün 1-altbölüntüsünün $4 + 6 = 10$ köşesi vardır, bu yüzden $U$'nun her ikilisinin 10 ortak komşusu olması gerekir.

::: figure fig:drch-subdivision-embed {fig=d4-drch-subdivision-embed width=1}
Bir $U = \{u_1, \dots, u_4\}$ kümesi ve alt sırada, soldan sağa, $w_1, \dots, w_{12}$ olmak üzere 12 köşesi daha olan, $u_i$'nin $j \ne i$ olan her $w_j$ ile komşu olduğu bir çizge. $U$'nun her ikilisinin 10 ortak komşusu vardır. $U$'nun altı ikilisi, sözlük sırasıyla, $w_3, w_2, w_5, w_1, w_6, w_7$ orta köşelerini alır ve kalın ayrıtlar $K_4$'ün 1-altbölüntüsünü oluşturur.
:::

## Sınır ne kadar iyi?

Teorem $\varepsilon^{3/2} \sqrt{n}$ mertebesini verir. Alon, Krivelevich ve Sudakov [@alonkrivelevichsudakov2003], bağımlı rastgele seçimin daha uzun bir biçimiyle daha fazlasını ispatladı. $n$ köşeli ve $\varepsilon n^2$ ayrıtlı bir çizge, sabit bir çarpan farkıyla $\varepsilon \sqrt{n}$ köşeli bir tam çizgenin 1-altbölüntüsünü içerir [@foxsudakov2011, Teorem 8.1]. Bu, Erdős'ün sorusunu yanıtlar.

$\varepsilon$'un 1 olan üssü küçültülemez [@foxsudakov2011, Kısım 8]. Sabit bir $t \ge 1$ için, böyle her çizgenin $\varepsilon^{1 - 1/t} \sqrt{n}$ köşeli bir tam çizgenin 1-altbölüntüsünü içerdiğini varsayalım. $p = n^{-1/2 - 1/(2t)}$ olan $G(n, p)$ rastgele çizgesini alın. Yaklaşık $p n^2 / 2$ ayrıtı vardır, dolayısıyla $\varepsilon$ yaklaşık $p/2$'dir ve $\varepsilon^{1 - 1/t} \sqrt{n}$ köşe sayısı $n^{1/(2t^2)}$ gibi büyür. Ama $G(n, p)$'de $K_{2t+2}$'nin 1-altbölüntülerinin beklenen sayısı 0'a yakınsar, dolayısıyla yüksek olasılıkla hiç yoktur. @exr:drch-subdivision-random bu sayımı verir.

Yöntem $K_k$'den başka çizgeleri de ele alır. $F$, $f \ge 2$ köşeli ve $q$ ayrıtlı bir çizge olsun. 1-altbölüntüsü $r = 2$ ile iki parçalıdır ve $f + q$ köşesi vardır. Yukarıdaki ispat, $f + q \le \varepsilon^3 n$ ve $f \le \varepsilon \sqrt{n}$ olduğunda onu $n$ köşeli ve $\varepsilon n^2$ ayrıtlı her çizgede bulur (@exr:drch-subdivision-general).

::: check chk:drch-subdivisions
1. Bir çizgenin 1-altbölüntüsü neden iki parçalıdır ve hangi parçadaki köşelerin derecesi 2'dir?
2. İspatta neden $\varepsilon < 1/2$'dir ve bu, neden en küçük $t$'nin var olmasını sağlar?
3. $n = 10^6$ ve $\varepsilon = 1/4$ için @thm:drch-subdivision hangi $k$'lere izin verir?
:::
