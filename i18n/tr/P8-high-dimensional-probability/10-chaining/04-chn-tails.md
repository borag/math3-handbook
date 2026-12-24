---
title: Supremumun kuyruğu
source: content/P8-high-dimensional-probability/10-chaining/04-chn-tails.md
source_hash: "dcb3184b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zincirin her halkasının alt Gauss kuyruğu vardır. Bu yüzden birleşim sınırını ortalamalar yerine kuyruklar için kullanabiliriz.

::: theorem thm:chn-tails (Supremumun kuyruğu) {lean="none: it rests on chaining, which Mathlib does not have"}
$(X_t)_{t \in T}$, $d$ için $K$ sabitiyle alt Gauss artışlı ayrılabilir bir süreç olsun ve $I = \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$ sonlu olsun. O zaman her $u \ge 0$ için, olasılığı en çok $2 e^{-u^2}$ olan bir istisna dışında, şu geçerlidir:
$$ \sup_{s, t \in T} \lvert X_s - X_t \rvert \le 19 K \big( I + u \, \Delta(T) \big) . $$ {#eq:chn-tails}
:::

Sürecin merkezlenmiş olması gerekmez, çünkü yalnızca artışları geçer. $u$ sayısı yalnızca çapın yanında durur: büyük bir sapma, az sayıdaki uzun halkadan gelir.

Fikir şudur: $k$ düzeyinde, normalden $x_k$ çarpanı kadar daha büyük halkalara izin veririz ve $x_k$, $k$ ile birlikte yavaş büyür.

::: proof
$\Delta = \Delta(T)$ olsun. Bu sayı sonludur, çünkü $I$ sonludur. $\Delta = 0$ ise sayılabilir bir ayırıcı kümenin bütün değişkenleri hemen hemen kesin olarak eşittir ve supremum $0$'dır. Bu yüzden $\Delta > 0$ olsun ve $T_k$ ağlarını, $\varepsilon_k$ ve $N_k$ sayılarını ve $\pi_k$ ebeveynlerini @thm:chn-dudley ispatından alalım.

*İyi olay.* Şöyle tanımlayalım:
$$ x_k = \sqrt{\log N_k + k \log 2 + u^2} \qquad (k \ge 1) . $$
@thm:sgv-equivalence gereğince her $s \in T_k$ için $\mathbb{P}(\lvert X_s - X_{\pi_k(s)} \rvert > K \varepsilon_{k-1} x_k) \le 2 e^{-x_k^2}$ olur. $k$ düzeyinde $N_k$ halka vardır. Bu yüzden herhangi bir düzeyde bu sınırdan büyük en az bir halkanın bulunma olasılığı en çok şudur:
$$ \sum_{k=1}^\infty N_k \cdot 2 e^{-x_k^2} = 2 e^{-u^2} \sum_{k=1}^\infty 2^{-k} = 2 e^{-u^2} . $$
Bundan sonra hiçbir halka daha büyük değildir.

*Bir zincirin toplamı.* $t_m \in T_m$ noktasından $t_0$ noktasına inen bir zincir, $\varepsilon_{k-1} = 2 \varepsilon_k$ ve $\sqrt{a + b + c} \le \sqrt a + \sqrt b + \sqrt c$ ile şunu verir:
$$ \lvert X_{t_m} - X_{t_0} \rvert \le 2K \sum_{k=1}^\infty \varepsilon_k x_k \le 2K \Big( \sum_{k=1}^\infty \varepsilon_k \sqrt{\log N_k} + \Delta \sqrt{\log 2} \sum_{k=1}^\infty 2^{-k} \sqrt k + u \Delta \Big) . $$
Birinci toplam, @thm:chn-dudley ispatındaki gibi, en çok $2I$'dır. İkincisi $1.347\ldots$ değerindedir. $\varepsilon < \Delta/2$ için $\varepsilon$ yarıçaplı bir yuvar $T$'yi örtmez, dolayısıyla $I \ge \frac{\Delta}{2} \sqrt{\log 2}$ olur. Buradan $\lvert X_{t_m} - X_{t_0} \rvert \le 2K ( 4.7 \, I + u \Delta )$ elde edilir.

*Limit.* $D$ sayılabilir bir ayırıcı küme ve $t \in D$ olsun. Her $m$ için $d(t, t_m) < \varepsilon_m$ olacak şekilde bir $t_m \in T_m$ seçelim. O zaman $\mathbb{P}(\lvert X_t - X_{t_m} \rvert > K \varepsilon_m m) \le 2 e^{-m^2}$ olur. $m$ üzerinden toplam sonludur, bu yüzden @thm:borel-cantelli-first gereğince hemen hemen kesin olarak $X_{t_m} \to X_t$ olur. Bu, bütün $t \in D$ için birlikte geçerlidir. Bu yüzden iyi olay üzerinde, olasılığı $0$ olan bir olay farkıyla, bütün $t \in D$ için $\lvert X_t - X_{t_0} \rvert \le 2K ( 4.7 \, I + u \Delta )$ olur. $s, t \in D$ için bu, $\lvert X_s - X_t \rvert \le K ( 18.8 \, I + 4 u \Delta )$ verir. Ayrılabilirlik gereğince $T$ üzerindeki supremum daha büyük değildir.
:::

Süreç merkezlenmişse en büyük farkın ortalaması da @thm:chn-dudley ile elde edilir. $(-X_t)$ süreci aynı artışlara sahiptir ve $\sup_{s,t} \lvert X_s - X_t \rvert = \sup_s X_s + \sup_t ( -X_t )$ olur. Buna göre şu geçerlidir:
$$ \mathbb{E} \sup_{s, t \in T} \lvert X_s - X_t \rvert \le 16 K \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$ {#eq:chn-two-point}

::: example ex:chn-matrix-tail (Rastgele bir matrisin normu)
@ex:chn-processes içindeki $X_{x,y} = \langle Ax, y \rangle$ süreci için integral en çok $C \sqrt{m + n}$, çap ise $4$'tür. $X_{-x,y} = -X_{x,y}$ olduğundan en büyük fark $2 \lVert A \rVert$'dır. Bu yüzden olasılığı en çok $2 e^{-u^2}$ olan bir istisna dışında şu geçerlidir:
$$ \lVert A \rVert \le C K ( \sqrt m + \sqrt n + u ) . $$
Bu yine @thm:rmn-upper sonucudur, bu kez matrislere özgü bir argüman olmadan.
:::

Sonlu bir $T$ üzerindeki bir Gauss süreci için @thm:lsi-herbst, ortalama çevresinde daha keskin bir kuyruk verir: $\sigma = \max_t \lVert X_t \rVert_{L^2}$ olmak üzere $\mathbb{P}(\max_t X_t \ge \mathbb{E} \max_t X_t + \sqrt2 \, \sigma u) \le e^{-u^2}$. Zincirleme daha kötü bir sabit verir ama Gauss dağılımı gerektirmez.

::: check chk:chn-tails
1. @eq:chn-tails içindeki istisnanın olasılığı hangi $u$ değerleri için en çok $0.001$ olur?
2. $x_k = \sqrt{\log N_k + u^2}$ alınırsa ispatta ne ters gider?
3. $T$'nin, aralarındaki uzaklık $\Delta$ olan iki noktası olsun. @eq:chn-tails eşitsizliğini @thm:sgv-equivalence içindeki (1) önermesiyle karşılaştırın.
:::
