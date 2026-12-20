---
title: Fonksiyon kafesleri
source: content/N3-real-analysis/14-stone-weierstrass/03-sw-lattices.md
source_hash: "7e4ec4ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyon cebiri toplamlar ve çarpımlar altında kapalıdır. Kapanışının iki işlem altında daha kapalı olduğu ortaya çıkar: iki fonksiyonun maksimumu ve minimumu. Nedeni, $|t|$ fonksiyonunun polinomların düzgün limiti olmasıdır. N1 bu tür polinomları Weierstrass teoremini kullanmadan kurmuştu.

## Bir fonksiyonun mutlak değeri

N1, $p_n$ polinomlarını @eq:fs-sqrt-iteration ile tanımladı: $p_0 = 0$ ve $p_{n+1}(t) = p_n(t) + \frac12\big(t - p_n(t)^2\big)$. $[0, 1]$ üzerinde $n$ ile birlikte artarlar ve $\sqrt t$ fonksiyonuna yakınsarlar. Dini teoremine (@prop:fs-dini) göre yakınsama düzgündür. @exr:fs-sqrt-bound şu sınırı verir:
$$ 0 \le \sqrt t - p_n(t) \le \frac{2}{n + 1} \qquad (0 \le t \le 1) . $$ {#eq:sw-sqrt-bound}
Her $p_n$ polinomunun sabit terimi yoktur. Bu $p_0 = 0$ için doğrudur ve $p_n(0) = 0$ ise $p_{n+1}(0) = 0 + \frac12 (0 - 0) = 0$ olur. @fig:sw-square-root içindeki resim hataları gösterir.

::: figure fig:sw-square-root {fig=n3-sw-square-root width=0.85}
$n = 1$, $2$, $4$, $8$ ve $16$ için $[0, 1]$ üzerindeki $\sqrt t - p_n(t)$ hataları. $t = 0$ yakınındaki noktaları açmak için yatay eksende $\sqrt t$ alınarak çizilmiştir. En büyük hatalar $0.5$, $0.2590$, $0.1336$, $0.0681$ ve $0.0344$'tür. $n \ge 2$ için bunlar, $n$ büyüdükçe $0$'a doğru kayan noktalarda ortaya çıkar. Kesikli çizgiler, @eq:sw-sqrt-bound içindeki $2/(n + 1)$ sınırlarıdır.
:::

::: proposition prop:sw-square-root (Bir cebirin kapanışı mutlak değerleri içerir)
$A$, $C(K)$ uzayının bir alt cebiri olsun. $f \in \overline A$ ise $|f| \in \overline A$ olur.
:::

::: proof
Önce $M = \lVert f \rVert_\infty > 0$ olan bir $f \in A$ alalım. $p_n(t) = \sum_{k=1}^{m} a_k t^k$ yazalım, sabit terim yoktur. O zaman
$$ g_n = M p_n\Big( \frac{f^2}{M^2} \Big) = \sum_{k=1}^{m} \frac{a_k}{M^{2k - 1}} f^{2k} $$
fonksiyonu $A$ içindedir. Her $x \in K$ için $t = f(x)^2 / M^2$ sayısı $[0, 1]$ içindedir ve $|f(x)| = M \sqrt t$ olur. @eq:sw-sqrt-bound gereğince şu eşitsizlik geçerlidir:
$$ 0 \le |f(x)| - g_n(x) = M \big( \sqrt t - p_n(t) \big) \le \frac{2M}{n + 1} . $$
Böylece $g_n$, $|f|$'ye düzgün yakınsar ve $|f| \in \overline A$ olur. $f = 0$ için iddia, $0 \in A$ olduğundan doğrudur.

Şimdi $f \in \overline A$ olsun. @prop:sw-closure-algebra gereğince $\overline A$ bir cebirdir ve ispatın ilk adımını $\overline A$ üzerinde uygularsak $|f| \in \overline{\overline A} = \overline A$ buluruz.
:::

::: lean prop:sw-square-root
:::

İspat bir algoritma verir. $[0, 1]$ içindeki $t_i$ nokta ızgarasında yinelemeyi her noktada çalıştırır ve en büyük hatayı kaydederiz.

::: algorithm alg:sw-square-root (Karekök için yineleme)
Girdi: adım sayısı $n$ ve $[0, 1]$ içindeki $t_1, \dots, t_m$ noktaları. Çıktı: $p_n(t_i)$ değerleri ve en büyük hata $\max_i \big(\sqrt{t_i} - p_n(t_i)\big)$.

1. Her $i$ için $p(t_i) = 0$ olsun.
2. $n$ kez tekrarlayın: her $p(t_i)$ değerini $p(t_i) + \frac12\big(t_i - p(t_i)^2\big)$ ile değiştirin.
3. Değerleri ve $\sqrt{t_i} - p(t_i)$ hatalarının en büyüğünü döndürün.
:::

```go file=examples/N3/approx/approx.go region=sqrt
for k := 0; k < n; k++ {
    for i, t := range ts {
        p[i] += (t - p[i]*p[i]) / 2 // p(k+1) = p(k) + (t - p(k)^2)/2
    }
}
worst := 0.0
for i, t := range ts {
    worst = math.Max(worst, math.Sqrt(t)-p[i]) // the error is >= 0
}
```

$t_i = i/100\,000$ ızgarasında $n = 1$, $2$, $4$, $8$, $16$, $32$ ve $64$ için en büyük hatalar $0.5$, $0.25903$, $0.13357$, $0.06808$, $0.03441$, $0.01730$ ve $0.00868$'dir. $n$ her ikiye katlandığında hata yarıya iner. Bu yüzden hata $0.55/n$'ye yakındır, yani $2/(n + 1)$ sınırının yaklaşık dörtte biridir. Yakınsama yavaştır ama ispatın tek ihtiyacı yakınsamanın düzgün olmasıdır.

## Maksimum ve minimum

$a$ ve $b$ gerçek sayıları için
$$ \max(a, b) = \frac{a + b + |a - b|}{2} , \qquad \min(a, b) = \frac{a + b - |a - b|}{2} . $$ {#eq:sw-max-min}
Bunu $f$ ve $g$ fonksiyonlarına her noktada uygulayın. $\max(f, g)$ ve $\min(f, g)$ fonksiyonları, @fig:sw-lattice-max içindeki resimde görüldüğü gibi, $f$, $g$ ve $|f - g|$ fonksiyonlarının doğrusal bileşimleridir.

::: figure fig:sw-lattice-max {fig=n3-sw-lattice-max width=0.85}
$[0, 1]$ üzerinde $f$ ve $g$ fonksiyonları (ince çizgiler) ve maksimumları $\max(f, g) = \frac12 (f + g + |f - g|)$ (kalın çizgi). Maksimum, $f \ge g$ olan yerde $f$'yi, başka yerlerde $g$'yi izler. Grafiklerin kesiştiği yerlerde köşeleri vardır, bu yüzden $f$ ve $g$ polinom olsa bile polinom değildir.
:::

::: definition def:sw-lattice (Fonksiyon kafesi)
Her $f, g \in L$ için $\max(f, g) \in L$ ve $\min(f, g) \in L$ oluyorsa, $L \subseteq C(K)$ kümesine **fonksiyon kafesi** (lattice of functions) denir.
:::

::: lean def:sw-lattice
:::

Tümevarımla, bir kafes kendi elemanlarından oluşan her sonlu ailenin maksimumunu ve minimumunu içerir. @prop:sw-square-root ve @eq:sw-max-min gereğince $C(K)$ uzayının bir alt cebirinin kapanışı bir kafestir. $[0, 1]$ üzerindeki polinomlar bir kafes oluşturmaz ama kapanışları oluşturur.

## Teoremin kafes biçimi

::: theorem thm:sw-lattice (Stone-Weierstrass teoreminin kafes biçimi)
$K$, en az iki noktası olan kompakt bir metrik uzay olsun ve $L \subseteq C(K)$ bir fonksiyon kafesi olsun. $K$ içindeki her $x \ne y$ ve her $a, b \in \mathbb{R}$ için $h(x) = a$ ve $h(y) = b$ olan bir $h \in L$ bulunduğunu varsayalım. O zaman $L$, $C(K)$ içinde yoğundur.
:::

::: proof
$f \in C(K)$ ve $\varepsilon > 0$ olsun. İki adımda $\lVert f - g \rVert_\infty < \varepsilon$ olan bir $g \in L$ kurarız. Birinci adım $f - \varepsilon$'un üstünde kalan fonksiyonlar üretir, ikinci adım bunları $f + \varepsilon$'un altına iter.

$x \in K$ noktasını sabitleyin. Her $y \in K$ için $h_y(x) = f(x)$ ve $h_y(y) = f(y)$ olan bir $h_y \in L$ seçin. $y = x$ için $K$ içinden herhangi bir ikinci $z$ noktası alın ve $h_x(x) = f(x)$ ve $h_x(z) = f(z)$ olmasını isteyin. Şu kümeyi ele alalım:
$$ U_y = \{ t \in K : h_y(t) > f(t) - \varepsilon \} $$
Bu küme açıktır, çünkü $h_y - f$ süreklidir; ayrıca $y$ noktasını içerir. $U_y$ kümeleri kompakt $K$ uzayını örter, bu yüzden bunların sonlu tanesi, $U_{y_1}, \dots, U_{y_m}$, onu örter (@fig:sw-proof-cover). $g_x = \max(h_{y_1}, \dots, h_{y_m})$ olsun. O zaman $g_x \in L$, $g_x(x) = f(x)$ olur ve $t$ bir $U_{y_j}$ içinde olduğundan her $t \in K$ için $g_x(t) > f(t) - \varepsilon$ olur.

Şimdi şu kümeyi ele alalım:
$$ V_x = \{ t \in K : g_x(t) < f(t) + \varepsilon \} $$
Bu küme açıktır ve $x$ noktasını içerir. Bu kümelerden sonlu tanesi, $V_{x_1}, \dots, V_{x_k}$, $K$'yi örter. $g = \min(g_{x_1}, \dots, g_{x_k})$ olsun. O zaman $g \in L$ olur. Her $g_{x_i}$ fonksiyonu $f - \varepsilon$'dan büyük olduğu için $g > f - \varepsilon$ olur. Her $t$ bir $V_{x_i}$ içinde olduğundan $g(t) \le g_{x_i}(t) < f(t) + \varepsilon$ olur. Böylece her $t$ için $|f(t) - g(t)| < \varepsilon$ olur. Sürekli $|f - g|$ fonksiyonu $K$ üzerinde maksimumunu alır (@thm:mcont-extreme-value), bu yüzden $\lVert f - g \rVert_\infty < \varepsilon$ olur.
:::

::: lean thm:sw-lattice
:::

::: figure fig:sw-proof-cover {fig=n3-sw-proof-cover width=0.85}
@thm:sw-lattice ispatının birinci adımı, $K = [0, 1]$ üzerinde ve sabit bir $x$ noktası için. Her $h_{y_j}$ fonksiyonu $x$ ve $y_j$ noktalarında $f$ ile aynı değeri alır. Eksenin altındaki, çizgilerin renklerindeki çubuklar, $h_{y_j} > f - \varepsilon$ olan $U_{y_j}$ açık kümelerini gösterir. $f - \varepsilon$ ile $f + \varepsilon$ arasındaki bant gölgelidir. Üç küme $[0, 1]$ aralığını örter ve üç fonksiyonun maksimumu $f - \varepsilon$ üzerinde kalır.
:::

İspat kompaktlığı iki kez kullanır, sürekliliği ise yalnızca $U_y$ ve $V_x$ kümelerini açık yapmak için kullanır. Kullandığı tek başka bilgi, fonksiyonların tek tek noktalardaki değerleridir.

::: check chk:sw-lattices
1. $p_3$ polinomunu ve $t = \frac14$ noktasındaki $\sqrt t - p_3(t)$ hatasını hesaplayın.
2. $\max(f, g, h)$ ifadesini iki fonksiyonun iki maksimumuyla yazın. $\min(f, g) = -\max(-f, -g)$ olduğunu gösterin.
3. $C[0, 1]$ içindeki artan fonksiyonlar kümesi bir kafes midir? @thm:sw-lattice içindeki koşulu sağlar mı?
:::
