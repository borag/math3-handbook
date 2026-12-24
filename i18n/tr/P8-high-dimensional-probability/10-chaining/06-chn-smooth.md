---
title: Pürüzsüz fonksiyon sınıfları
source: content/P8-high-dimensional-probability/10-chaining/06-chn-smooth.md
source_hash: "273b90c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$Pf$ integralini, $[0, 1]$ üzerindeki $P$ dağılımına sahip bir $\xi_1, \ldots, \xi_N$ örneklemi üzerinden alınan $P_N f$ ortalamasıyla kestiriyoruz. Değerleri $[0, 1]$ içinde olan bir fonksiyon için ortalama hata en çok $\frac{1}{2\sqrt N}$ olur. Bir örneklem bütün pürüzsüz fonksiyonlara aynı anda hizmet edebilir mi? @ex:chn-processes gereğince ölçeklenmiş $\sqrt N (P_N f - Pf)$ hataları, $\lVert f - h \rVert_\infty$ uzaklığı için @eq:chn-exponential koşulunu sağlar.

Bütün $x$ ve $y$ için $\lvert f(x) - f(y) \rvert \le L \lvert x - y \rvert$ ise bir fonksiyon $L$-Lipschitz'dir.

::: proposition prop:chn-lipschitz-entropy (Lipschitz fonksiyonlarının entropisi) {lean="none: Mathlib has no metric entropy of a class of functions"}
$\mathcal{F}$, $1$-Lipschitz olan $f : [0, 1] \to [0, 1]$ fonksiyonlarının sınıfı olsun. O hâlde şunlar geçerlidir:
$$ \log N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \le \frac6\varepsilon \quad (\varepsilon > 0) , \qquad \log N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \ge \frac{\log 2}{8 \varepsilon} \quad \big( 0 < \varepsilon \le \tfrac14 \big) . $$ {#eq:chn-lipschitz-entropy}
:::

Fikir şudur: adımı $h$ olan bir ızgara üzerindeki değerleri $h$'nin katlarına yuvarlayın. O zaman yalnızca üç adım mümkündür (@fig:chn-lipschitz).

::: figure fig:chn-lipschitz {fig=p8-chn-lipschitz width=0.9 panels=2}
(a) Bir $1$-Lipschitz fonksiyon (ince) ve adımı $\frac18$ olan ızgara üzerinde yuvarlanmış yolu (kalın). (b) Her ızgara değerinden çıkan üç olası adım. Bu ızgara üzerinde böyle $40\,503$ yol vardır.
:::

::: proof
*Üst sınır.* $\varepsilon > 1$ için bir yuvar yeter. $\varepsilon \le 1$, $m = \lceil 2/\varepsilon \rceil$, $h = 1/m$ ve $x_i = ih$ olsun. $f \in \mathcal{F}$ için $v_i = h \lfloor f(x_i)/h \rfloor$ koyalım. O zaman $0 \le f(x_i) - v_i < h$ olur ve $v_{i+1} - v_i$, $h$'nin mutlak değeri $2h$'den küçük olan bir katıdır. Demek ki bu fark $-h$, $0$ ya da $h$'dir. $\tilde f$, $\tilde f(x_i) = v_i$ olan ve ızgara noktaları arasında doğrusal olan fonksiyon olsun. Bu fonksiyon $\mathcal{F}$ sınıfına aittir. Bir $x$ noktasının bir $x_i$ ızgara noktasına uzaklığı en çok $h/2$'dir, dolayısıyla şu elde edilir:
$$ \lvert f(x) - \tilde f(x) \rvert \le \lvert f(x) - f(x_i) \rvert + \lvert f(x_i) - v_i \rvert + \lvert v_i - \tilde f(x) \rvert < \tfrac h2 + h + \tfrac h2 = 2h \le \varepsilon . $$
$v_0$ için $m + 1$ değer, her adım için de en çok üç değer vardır. Buradan $N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \le (m + 1) 3^m \le 6^m$ çıkar. $m \le 2/\varepsilon + 1 \le 3/\varepsilon$ olduğundan logaritma en çok $3 \log 6/\varepsilon < 6/\varepsilon$ olur.

*Alt sınır.* Yaklaşık $\frac{1}{4\varepsilon}$ aralığın her birine küçük bir çadır koyun ya da hiç çadır koymayın. Bu, @exr:chn-lipschitz-lower alıştırmasıdır.
:::

::: theorem thm:chn-lipschitz-law (Lipschitz fonksiyonları için düzgün yasa) {lean="none: it rests on thm:chn-dudley"}
$P$, $[0, 1]$ üzerinde bir dağılım, $P_N$ de $P$ dağılımına sahip $N$ bağımsız noktanın ampirik ölçüsü olsun. $L > 0$ ve $N \ge 1$ için şu geçerlidir:
$$ \mathbb{E} \sup \big\{ \lvert P_N f - Pf \rvert : f : [0, 1] \to \mathbb{R} \text{ fonksiyonu } L\text{-Lipschitz} \big\} \le \frac{20 L}{\sqrt N} . $$ {#eq:chn-lipschitz-law}
:::

::: proof
$P_N f - Pf$ hatası, $f$'ye bir sabit eklersek değişmez; $f$ $L$ ile çarpılırsa hata da $L$ ile çarpılır. Bu yüzden $L = 1$ ve $\min f = 0$ olsun. O zaman $f \le 1$ olur ve $f$, @prop:chn-lipschitz-entropy içindeki $\mathcal{F}$ sınıfındadır. $f$ ile birlikte $1 - f$ de $\mathcal{F}$ içindedir ve onun hatası $-(P_N f - Pf)$'dir. Demek ki mutlak değerlerin supremumu, $P_N f - Pf$'nin supremumudur.

$X_f = \sqrt N (P_N f - Pf)$ süreci merkezlenmiştir ve $d(f, h) = \lVert f - h \rVert_\infty$ için @eq:chn-exponential koşulunu sağlar. Her örneklem için $f$'ye göre süreklidir, dolayısıyla supremumu bir rastgele değişkendir. $\mathcal{F}$'nin çapı $1$'dir. $4 \sqrt2$ çarpanıyla @thm:chn-dudley gereğince şu elde edilir:
$$ \mathbb{E} \sup_{f \in \mathcal{F}} X_f \le 4 \sqrt 2 \int_0^{1/2} \sqrt{\frac6\varepsilon} \, d\varepsilon = 4 \sqrt 2 \cdot \sqrt 6 \cdot \sqrt 2 = 8 \sqrt 6 < 20 . $$
:::

$1$ boyutunda sınırı kesin bir formülle karşılaştırabiliriz. $f(x) = f(0) + \int_0^1 f'(t) \mathbf{1}\{t < x\} \, dt$ için ve $P$'nin $F$, $P_N$'nin $F_N$ dağılım fonksiyonları için $P_N f - Pf = -\int_0^1 f'(t) ( F_N(t) - F(t) ) \, dt$ buluruz. En iyi seçim olan $f' = \pm 1$ ile şu elde edilir:
$$ \sup_f \lvert P_N f - Pf \rvert = \int_0^1 \lvert F_N(t) - F(t) \rvert \, dt \qquad (L = 1) . $$ {#eq:chn-kantorovich}
Bunun ortalaması en çok $\frac{1}{2\sqrt N}$ olur, çünkü $F_N(t)$, $N$ göstergenin ortalamasıdır. Demek ki teoremin verdiği büyüklük mertebesi doğrudur, sabiti ise olması gerekenin kırk katıdır. @fig:chn-rates düzgün dağılım için hatayı gösteriyor.

::: figure fig:chn-rates {fig=p8-chn-rates width=0.7}
$[0, 1]$ üzerindeki düzgün dağılımdan alınan örneklemler için bütün $1$-Lipschitz fonksiyonlar üzerinden en büyük hata, $N$'ye göre. Noktalar her $N$ için dört örneklemdir. Düz çizgi ortalamanın limiti olan $0.313/\sqrt N$, kesikli çizgi ise $\frac{1}{2\sqrt N}$ sınırıdır. Her iki eksen de logaritmiktir.
:::

::: example ex:chn-thousand (Bir örneklemden bin integral)
$N = 10\,000$ düzgün dağılımlı noktayı bir kez çekiyoruz ve onları, eğimleri $\pm 1$ olan $1000$ rastgele zikzak fonksiyon için kullanıyoruz. Birleşim sınırı (@prop:sgv-maximum), en büyük hatanın ortalamasının en çok $\sqrt{\log(2000)/(2N)} = 0.0195$ olduğunu söyler. @eq:chn-kantorovich gereğince, kaç tane kullanırsak kullanalım, bütün $1$-Lipschitz fonksiyonlar için birlikte ortalama en çok $0.005$'tir. Bir denemede $1000$ fonksiyon üzerinden en büyük hata $0.0013$, bu örneklem için @eq:chn-kantorovich ile verilen değer ise $0.0025$ oldu.
:::

## Daha yüksek boyutlar

$[0, 1]^n$ küpü üzerinde yaklaşık $\varepsilon^{-n}$ hücreyle yapılan aynı yuvarlama şunu verir:
$$ \log N(\mathcal{F}_n, \lVert \cdot \rVert_\infty, \varepsilon) \le C_n \varepsilon^{-n} \qquad (0 < \varepsilon \le \sqrt n) $$ {#eq:chn-cube-entropy}
Burada $\mathcal{F}_n$, $f(0) = 0$ olan $1$-Lipschitz $f$ fonksiyonlarının sınıfıdır. $n \ge 2$ için $\varepsilon^{-n/2}$'nin $0$'daki integrali sonsuzdur. Ama zincirin sonuna kadar gitmesi gerekmez. Zincir yarıçapı $a$ olan bir ağda durursa, son adımın $P_N f - Pf$ hatasındaki maliyeti en çok $2a$ olur, çünkü $\lvert P_N f - P_N h \rvert \le \lVert f - h \rVert_\infty$. Dolayısıyla $0 < a \le \sqrt n$ için şu geçerlidir:
$$ \mathbb{E} \sup_{f \in \mathcal{F}_n} ( P_N f - Pf ) \le 2a + \frac{4 \sqrt 2}{\sqrt N} \int_{a/4}^{\sqrt n} \sqrt{C_n \varepsilon^{-n}} \, d\varepsilon . $$ {#eq:chn-truncated}

::: proposition prop:chn-higher-dimension (Bir küp üzerinde Lipschitz fonksiyonları) {lean="none: it rests on thm:chn-dudley"}
$P$, $[0, 1]^n$ üzerinde bir dağılım, $E_N$ de küp üzerindeki bütün $1$-Lipschitz fonksiyonlar üzerinden en büyük $\lvert P_N f - Pf \rvert$ değerinin ortalaması olsun.

1. $n = 2$ ise $N \ge 2$ için $E_N \le C (\log N)/\sqrt N$ olur.
2. $n \ge 3$ ise $N \ge 1$ için $E_N \le C_n N^{-1/n}$ olur. Düzgün dağılım için ayrıca $E_N \ge c_n N^{-1/n}$ olur.
:::

Madde 1, $a = 1/\sqrt N$ ile @eq:chn-truncated eşitsizliğidir; madde 2 ise aynı eşitsizliğin $a = N^{-1/n}$ ile alınmış hâlidir. $n = 3$ için ayrıntılar @exr:chn-cube alıştırmasındadır. Alt sınır için $f(x) = \min_i \lvert x - \xi_i \rvert$ fonksiyonunu alın. Bunun örneklem üzerindeki ortalaması $0$'dır, ama küpün noktalarının çoğu örneklemden yaklaşık $N^{-1/n}$ uzaklıktadır. $2$ boyutunda düzgün dağılım için kesin büyüklük mertebesi, Miklós Ajtai, János Komlós ve Gábor Tusnády'nin teoremi gereğince $\sqrt{(\log N)/N}$'dir [@ajtai1984]. Onlar iki örneklemin noktalarını eşler; buradan $E_N$'ye geçiş adımını ispatlamıyoruz.

::: check chk:chn-smooth
1. $P$, $P(\{0\}) = P(\{1\}) = \frac12$ olan dağılım olsun. @eq:chn-kantorovich ile verilen değeri $0$'daki noktaların sayısı cinsinden hesaplayın.
2. Bir sınıf için $\log N(\varepsilon) \le C \varepsilon^{-a}$ geçerlidir. @thm:chn-dudley hangi $a > 0$ değerleri için $1/\sqrt N$ hızını verir?
3. $10$ boyutunda $N^{-1/n}$'yi $0.1$'e eşit yapmak için kaç noktaya ihtiyacımız var?
:::
