---
title: Dudley eşitsizliği
source: content/P8-high-dimensional-probability/10-chaining/03-chn-dudley.md
source_hash: "fd3857bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir noktaya, **zincirleme** (chaining) yönteminde, sabit bir noktadan başlayıp gittikçe incelen ağlardan geçen bir bağlantılar zinciriyle ulaşılır ve birleşim sınırı her ölçek için bir kez kullanılır. @fig:chn-chain böyle bir zinciri, burada ağların en yakın noktalarıyla gösteriyor.

::: figure fig:chn-chain {fig=p8-chn-chain width=1.0 panels=4}
Düzlemdeki bir kümenin bir $t$ noktası (çarpı) ve kümenin, yarıçapları soldan sağa yarıya inen dört ağı. Büyük nokta, ağın $t$'ye en yakın noktasıdır ve çemberin yarıçapı ağın yarıçapıdır. Kırık çizgi, buna kadarki bütün ağlar için bu noktaları birleştirir.
:::

::: theorem thm:chn-dudley (Dudley eşitsizliği) {lean="none: Mathlib has no entropy bound for a process; the tie is planned"}
$(X_t)_{t \in T}$, $d$ için $K$ sabitiyle alt Gauss artışlı, merkezlenmiş bir süreç olsun. O zaman
$$ \mathbb{E} \sup_{t \in T} X_t \le 8 K \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon \le 8 K \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$ {#eq:chn-dudley}
@eq:chn-exponential sağlanıyorsa $8K$ yerine $4 \sqrt2$ konabilir.
:::

Bu eşitsizliğe **Dudley eşitsizliği** (Dudley's inequality), $(0, \infty)$ üzerindeki integrale de **entropi integrali** (entropy integral) denir, çünkü $\log N(T, d, \varepsilon)$ sayısına $T$'nin metrik entropisi denir. $\varepsilon > \Delta(T)$ için bir nokta bir ağdır, dolayısıyla integrali alınan fonksiyon $0$'dır. İntegrali yalnızca küçük $\varepsilon$ değerleri sonsuz yapabilir. @fig:chn-integral bunu Brown hareketi için gösteriyor.

::: figure fig:chn-integral {fig=p8-chn-integral width=1.0 panels=2}
$\sqrt{\log N(\varepsilon)}$ fonksiyonu, $[0, 1]$ ve $\sqrt{\lvert s - t \rvert}$ uzaklığı için. (a) Entropi integrali, basamakların altındaki alandır. (b) $\sum_{k \ge 1} 2^{-k} \sqrt{\log N(2^{-k})}$ toplamı, basamakların altında kalan gri dikdörtgenlerin alanının iki katıdır. $\varepsilon = 0$ yakınındaki kısım çizilmemiştir ve (b) ilk dört dikdörtgeni gösterir.
:::

İspatın fikri bir sayımdır. $k$ ağının her noktası, $k - 1$ ağında sabit bir ebeveyn alır. Bu yüzden yalnızca $k$ ağındaki noktalar kadar bağlantı vardır ve bunların uzunlukları yaklaşık $2^{-k} \Delta(T)$ kadardır.

::: proof
$\Delta = \Delta(T)$ olsun. $\Delta = 0$ ise $X_t$'lerin herhangi ikisi hemen hemen kesin olarak eşittir. Bu yüzden her sonlu küme üzerindeki maksimumun beklenen değeri $0$'dır ve her iki taraf da $0$'dır. İlk integral sonsuzsa gösterilecek bir şey yoktur. O hâlde $0 < \Delta < \infty$ olsun ya da integral sonluyken $\Delta = \infty$ olsun. İkinci durum olanaksızdır: sonlu bir integral, bir $\varepsilon > 0$ için sonlu bir $N(T, d, \varepsilon)$ verir ve o zaman $T$ sınırlıdır.

*Ağlar.* $k \ge 1$ için $\varepsilon_k = 2^{-k} \Delta$ ve $N_k = N(T, d, \varepsilon_k)$ koyalım. İntegral sonlu olduğu için bu sayılar da sonludur. $T_k \subseteq T$, $N_k$ noktalı bir ağ olsun: her $t \in T$ noktasının $T_k$'nin bir noktasına uzaklığı $\varepsilon_k$'den küçüktür. Herhangi bir $t_0 \in T$ ile $T_0 = \{t_0\}$ olsun. Her $t \in T$ noktasının $t_0$'a uzaklığı en çok $\varepsilon_0 = \Delta$'dır. $k \ge 1$ için her $s \in T_k$ noktasına, $d(s, \pi_k(s)) \le \varepsilon_{k-1}$ olacak şekilde bir $\pi_k(s) \in T_{k-1}$ ebeveyni seçelim.

*Zincir.* $F \subseteq T$ sonlu ve $m \ge 1$ olsun. $t \in F$ için $d(t, t_m) < \varepsilon_m$ olan bir $t_m \in T_m$ seçelim ve $k = m, \ldots, 1$ için $t_{k-1} = \pi_k(t_k)$ koyalım. Zincir $t_0$'da biter ve şu geçerlidir:
$$ X_t - X_{t_0} = ( X_t - X_{t_m} ) + \sum_{k=1}^m ( X_{t_k} - X_{t_{k-1}} ) \le \max_{s \in F} ( X_s - X_{s_m} ) + \sum_{k=1}^m \max_{s \in T_k} ( X_s - X_{\pi_k(s)} ) . $$
Sağ taraf $t$'ye bağlı değildir. $t \in F$ üzerinden maksimumu, sonra da beklenen değeri alalım. $\mathbb{E} X_{t_0} = 0$ olduğu için @eq:chn-links şunu verir:
$$ \mathbb{E} \max_{t \in F} X_t \le 2 K \varepsilon_m \sqrt{\log \lvert F \rvert} + \sum_{k=1}^m 2 K \varepsilon_{k-1} \sqrt{\log N_k} . $$ {#eq:chn-chain-sum}
$F$'yi sabit tutup $m \to \infty$ alalım. İlk terim $0$'a yakınsar. $\varepsilon_{k-1} = 2 \varepsilon_k$ olduğundan $F$ üzerinden supremum şunu verir:
$$ \mathbb{E} \sup_{t \in T} X_t \le 4 K \sum_{k=1}^\infty 2^{-k} \Delta \sqrt{\log N(T, d, 2^{-k} \Delta)} . $$ {#eq:chn-dudley-sum}

*Toplamdan integrale.* $\varepsilon_k = 2 (\varepsilon_k - \varepsilon_{k+1})$ eşitliği ve $\varepsilon \le \varepsilon_k$ için $N(T, d, \varepsilon) \ge N_k$ eşitsizliği vardır. Dolayısıyla
$$ \varepsilon_k \sqrt{\log N_k} \le 2 \int_{\varepsilon_{k+1}}^{\varepsilon_k} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$
$k \ge 1$ için aralıklar $(0, \Delta/2]$ aralığını doldurur ve $k$ üzerinden toplam @eq:chn-dudley eşitsizliğini verir. @eq:chn-exponential altında @eq:chn-chain-sum içindeki $2K$ çarpanı $\sqrt2$ olur ve son çarpan $4 \sqrt 2$'dir.
:::

@eq:chn-dudley-sum içindeki toplam, integralle aynı mertebededir (@exr:chn-sum-integral). Sonlu bir küme için $\varepsilon_m$ en küçük pozitif uzaklığın altına indiğinde durabiliriz: o zaman $d(s, s_m) = 0$ olur ve @eq:chn-chain-sum eşitsizliğinin ilk terimi $0$'dır. @fig:chn-levels sonlu bir küme için bütün bağlantıları gösteriyor.

::: figure fig:chn-levels {fig=p8-chn-levels width=1.0 panels=3}
Düzlemdeki $200$ nokta için bütün bağlantılar. $k$ ağının her noktası (noktalar), $k - 1$ ağındaki ebeveynine bağlanmıştır; burada $k = 1, 2, 3$. Bağlantıların sayısı artar, uzunlukları azalır.
:::

::: example ex:chn-brownian ($[0, 1]$ üzerinde Brown hareketi)
$d(s, t) = \sqrt{\lvert s - t \rvert}$ için $\varepsilon$ yarıçaplı bir açık yuvar, merkezinin çevresinde $2 \varepsilon^2$ uzunluğunda, uç noktaları içermeyen bir aralıktır. Bu yüzden $N$ yuvar $[0, 1]$ aralığını ancak ve ancak $2 N \varepsilon^2 > 1$ ise örter ve şu geçerlidir:
$$ N([0, 1], d, \varepsilon) = \Big\lfloor \frac{1}{2 \varepsilon^2} \Big\rfloor + 1 . $$ {#eq:chn-line-cover}
$\varepsilon \to 0$ için bu sayı $\varepsilon^{-2}$ mertebesindedir ve logaritması o kadar yavaş büyür ki integral sonludur: $\int_0^{1/2} \sqrt{\log N} \, d\varepsilon = 0.794$ ve $\int_0^\infty \sqrt{\log N} \, d\varepsilon = 0.966$. $4\sqrt2$ çarpanıyla $\mathbb{E} \max_{t \le 1} B_t \le 4.49$ buluruz. Gerçek değer $0.798$'dir.
:::

::: example ex:chn-sphere (Küre)
$\mathbb{R}^n$'nin birim küresinin çapı $2$'dir ve @prop:rmn-volume gereğince $N(S^{n-1}, \varepsilon) \le (1 + 2/\varepsilon)^n$ olur. $X_t = \langle g, t \rangle$ ya da $X_t = \sum_i \varepsilon_i t_i$ için teorem şunu verir:
$$ \mathbb{E} \sup_{t \in S^{n-1}} X_t \le 4 \sqrt2 \, \sqrt n \int_0^1 \sqrt{\log(1 + 2/\varepsilon)} \, d\varepsilon = 7.65 \sqrt n . $$
İşaretler için supremum kesin olarak $\lvert (\varepsilon_1, \ldots, \varepsilon_n) \rvert = \sqrt n$ değeridir, Gauss vektörü için ise supremumun beklenen değeri $\sqrt{n - 1}$ ile $\sqrt n$ arasındadır. Demek ki mertebe her boyutta doğrudur.

@ex:chn-processes içindeki dördüncü sürecin $S^{n-1} \times S^{m-1}$ kümesinin çapı $4$'tür ve bir örtüsünde $\varepsilon$ yarıçaplı en çok $(1 + 4/\varepsilon)^{m + n}$ yuvar vardır. Dolayısıyla $\mathbb{E} \lVert A \rVert \le C K \sqrt{m + n}$ olur.
:::

İspat, kümenin bütün kısımlarında aynı $\varepsilon_k$ yarıçapını kullanır. Bazı kümeler için kayıp, sabit bir çarpandan fazladır (@prop:chn-gap).

::: check chk:chn-dudley
1. $T$, $M \ge 2$ noktalı ve bütün uzaklıkları $1$'e eşit olan sonlu bir küme olsun. Entropi integralini hesaplayın.
2. İspatın hangi adımı $\mathbb{E} X_t = 0$ olduğunu kullanır?
3. $g_t$ bağımsız standart Gauss değişkenleri olmak üzere, $X_t = g_t/\sqrt2$ ve $t \in \mathbb{N}$ olsun. Kanonik metriği, entropi integralini ve $\mathbb{E} \sup_t X_t$ değerini bulun.
:::
