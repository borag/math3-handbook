---
title: "Blackwell teoremi ve anahtar yenileme teoremi"
source: content/P4-stochastic-processes/07-renewal-theory/04-renw-key.md
source_hash: "a542166d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başlangıçtan uzakta bir $(t, t + h]$ penceresi ortalama $h / \mu$ yenileme içermelidir. Bir engel vardır. Bütün ömürler tam sayıda gün ise, bir saatlik bir pencere her gün boş olabilir.

::: definition def:renw-arithmetic (Aritmetik dağılım)
Bir $d > 0$ için $\mathbb{P}(X \in \{d, 2d, 3d, \ldots\}) = 1$ ise $X > 0$'ın dağılımı bir *aritmetik dağılım*dır. Böyle $d$'lerin en büyüğü dağılımın *adımı*dır. Aksi hâlde dağılım *aritmetik olmayan* bir dağılımdır.
:::

::: lean def:renw-arithmetic
:::

En büyük $d$ vardır: $\mathbb{P}(X = x_0) > 0$ ise böyle her $d$, $x_0, \frac{x_0}{2}, \frac{x_0}{3}, \ldots$ sayılarından biridir ve bunlardan yalnızca sonlu sayıdası, verilmiş pozitif bir sayıya eşit ya da ondan büyüktür. Yoğunluğu olan bir dağılım aritmetik değildir.

::: theorem thm:renw-blackwell (Blackwell yenileme teoremi) {lean="none: Blackwell's renewal theorem is not in Mathlib and needs a long coupling proof"}
1. $X$'in dağılımı, adımı $d$ olan aritmetik bir dağılım olsun. O zaman $n$ doğal sayılar üzerinden $n \to \infty$ iken $\mathbb{P}(nd \text{ bir yenileme zamanıdır}) \to \dfrac{d}{\mu}$'dür.
2. $X$'in dağılımı aritmetik olmasın. O zaman her $h > 0$ için $t \to \infty$ iken $U(t + h) - U(t) \to \dfrac h\mu$'dür.

İki maddeye birlikte **Blackwell yenileme teoremi** (Blackwell's renewal theorem) denir. $\mu = \infty$ için de, $0$ limitiyle, geçerlidirler.
:::

1\. maddeyi $\mu < \infty$ için ispatlarız; $\mu = \infty$ hâlini @exr:renw-blackwell-infinite ele alır. 2. maddeyi ispatlamayız. Durrett bir ispat verir [@durrett2019, Teorem 2.6.4]; @exr:renw-blackwell-coupling ise yoğunluğu olan dağılımlar için onun bağlaşımının daha kısa bir biçimini adım adım yaptırır.

::: proof
*$\mu < \infty$ için 1. madde.* Zamanı $d$ biriminde ölçün; böylece $d = 1$ olur. $u_0 = 1$ olmak üzere $p_k = \mathbb{P}(X = k)$ ve $u_n = \mathbb{P}(n \text{ bir yenileme zamanıdır})$ yazın. $A_n = n - S_{N_n}$, $n$ anındaki yaş olsun. $i$ yaşından sonraki yaş, parça $i + 1$'den uzun dayanırsa $i + 1$, $i + 1$ yaşında bozulursa $0$'dır. Demek ki $(A_n)$, $0$'dan başlayan ve durumları $\mathbb{P}(X > i) > 0$ olan $i \ge 0$'lar olan bir Markov zinciridir; geçiş olasılıkları şunlardır:
$$ P(i, 0) = \frac{p_{i+1}}{\mathbb{P}(X > i)} , \qquad P(i, i + 1) = \frac{\mathbb{P}(X > i + 1)}{\mathbb{P}(X > i)} , $$ {#eq:renw-age-chain}
Zincir ancak ve ancak yenileme zamanlarında $0$'dadır, dolayısıyla $u_n = P^n(0, 0)$'dır.

Zincir $0$'dan her $i$ durumuna, $i$'den uzun dayanan bir parçayla ulaşır ve $X$ sonlu olduğundan her durumdan $0$'a döner. Demek ki zincir indirgenemezdir. $0$'a dönüş zamanının dağılımı $X$'in dağılımıdır, dolayısıyla ortalaması $\mu < \infty$'dur ve zincir, $\pi(0) = 1/\mu$ ile, pozitif kalıcıdır (@thm:cmc-positive-recurrence). $P^k(0, 0) \ge p_k$ olduğundan $0$'ın [[period|periyodu]] $p_k > 0$ olan her $k$'yi böler. Periyot $r > 1$ olsaydı $X$'in bütün değerleri $r$'nin katı olurdu ve dağılımın adımı $1$ olmazdı. Demek ki zincir aperiyodiktir ve @thm:cmc-convergence $u_n = P^n(0, 0) \to \pi(0) = 1/\mu$ verir.
:::

::: example ex:renw-dice (Bir oyun tahtası boyunca yürüyüş)
Bir pul, hilesiz bir zarın atışlarıyla ilerler. Boşluklar $\{1, \ldots, 6\}$ üzerinde düzgün dağılımlıdır, dağılımın adımı $1$'dir ve $\mu = \frac72$'dir. Demek ki pul uzak bir karede $\frac27 \approx 0.2857$'ye yakın bir olasılıkla durur. Başlangıca yakın yerlerde kareler birbirinden farklıdır. $u_0 = 1$ ve $n < 0$ için $u_n = 0$ olmak üzere $u_n = \sum_{k=1}^6 \frac16 u_{n-k}$ indirgeme bağıntısı $u_1 = 0.1667$, $u_6 = 0.3602$ ve $u_7 = 0.2536$ verir. $n = 20$'de değer $0.2856$'dır (@fig:renw-blackwell (a)).
:::

::: figure fig:renw-blackwell {fig=p4-renw-blackwell width=1.0 panels=2}
Aritmetik ve aritmetik olmayan bir dağılım için Blackwell teoremi. (a) Bir zarla ilerletilen bir pulun $n$ karesinde durmasının $u_n$ olasılığı, $\frac27$ limitiyle. (b) Şekli $8$ ve ortalaması $2$ olan gama boşlukları için, uzunluğu $1$ olan bir penceredeki yenilemelerin $U(t + 1) - U(t)$ ortalama sayısı, @alg:renw-equation ile hesaplanmıştır. Limit $\frac12$'dir.
:::

## Doğrudan Riemann integrallenebilir fonksiyonlar

@eq:renw-solution içinde, $t$'den $s$ uzaklığı kadar önceki bir yenilemenin ağırlığı $z(s)$'dir ve uzunluğu $ds$ olan bir pencere bunlardan ortalama $ds/\mu$ tane içerir. Dolayısıyla $Z(t) \to \frac1\mu \int_0^\infty z(s) \, ds$ beklenir. Bu limit için $z$'nin çok uzakta fazla sayıda ince sivri tepesi olmamalıdır.

::: definition def:renw-dri (Doğrudan Riemann integrallenebilirlik)
$z : [0, \infty) \to \mathbb{R}$ ve $\delta > 0$ için $\overline z_k$ ve $\underline z_k$, $z$'nin $[k \delta, (k + 1) \delta)$ üzerindeki supremumu ve infimumu olsun. Her $\delta > 0$ için $\delta \sum_k \sup_{[k\delta, (k+1)\delta)} |z| < \infty$ ise ve şu yakınsama geçerliyse $z$ fonksiyonuna **doğrudan Riemann integrallenebilir** (directly Riemann integrable) denir:
$$ \delta \sum_{k=0}^{\infty} (\overline z_k - \underline z_k) \to 0 \quad \text{şu limitte: } \delta \to 0 . $$ {#eq:renw-dri}
:::

::: lean def:renw-dri
:::

O zaman $\delta \sum_k \overline z_k$ üst toplamının ve $\delta \sum_k \underline z_k$ alt toplamının limiti aynıdır ve $\int_0^\infty z(s) \, ds$'dir. Böyle fonksiyonların toplamları ve katları doğrudan Riemann integrallenebilirdir. Bu, sonlu bir integralden daha sıkı bir koşuldur: her $n \ge 1$ doğal sayısı için $[n, n + 4^{-n})$ üzerinde $1$, başka yerlerde $0$ değerini alan bir fonksiyonun integrali $\frac13$'tür, ama her üst toplamı sonsuzdur.

::: lemma lem:renw-dri-monotone (Azalan fonksiyonlar)
$z \ge 0$ azalan olsun; $z(0) < \infty$ ve $\int_0^\infty z(s) \, ds < \infty$ olsun. O zaman $z$ doğrudan Riemann integrallenebilirdir.
:::

::: proof
Burada $\overline z_k = z(k \delta)$ ve $\underline z_k \ge z((k + 1) \delta)$'dır. $\delta \, z((k+1) \delta) \le \int_{k \delta}^{(k+1) \delta} z(s) \, ds$ olduğundan $\delta \sum_k \overline z_k$ toplamı en çok $\delta z(0) + \int_0^\infty z(s) \, ds < \infty$'dur. Farklar teleskopik olarak sadeleşir: $\delta \sum_k (\overline z_k - \underline z_k) \le \delta \sum_k \big( z(k \delta) - z((k+1) \delta) \big) \le \delta z(0) \to 0$.
:::

::: lean lem:renw-dri-monotone
:::

## Anahtar yenileme teoremi

::: theorem thm:renw-key (Anahtar yenileme teoremi) {lean="none: the proof rests on Blackwell's renewal theorem, which is not in Lean yet"}
$Z$, $z$ için yenileme denkleminin @eq:renw-solution çözümü olsun.

1. $X$'in dağılımı aritmetik değilse ve $z$ ölçülebilir ve doğrudan Riemann integrallenebilir ise
$$ Z(t) \to \frac1\mu \int_0^\infty z(s) \, ds \quad \text{şu limitte: } t \to \infty . $$ {#eq:renw-key}
2. $X$'in dağılımı, adımı $d$ olan aritmetik bir dağılım ve $\sum_{k \ge 0} |z(kd)| < \infty$ ise $n \to \infty$ iken $Z(nd) \to \frac d\mu \sum_{k \ge 0} z(kd)$'dir.

Bu, **anahtar yenileme teoremi**dir (key renewal theorem).
:::

::: proof
*Madde 2.* Yenileme zamanları $d$'nin katlarıdır, dolayısıyla $u_0 = 1$ olmak üzere $u_m = \mathbb{P}(md \text{ bir yenileme zamanıdır})$ ile $Z(nd) = \sum_{k=0}^n z(kd) \, u_{n-k}$'dir. @thm:renw-blackwell gereğince her $k$ için $u_{n-k} \to d/\mu$'dür ve $0 \le u_m \le 1$'dir. Toplamlar için baskın yakınsaklık gereğince limit iddia edildiği gibidir.

*Madde 1, basamak fonksiyonları için.* $\delta > 0$'ı sabitleyin ve $\sum_k |a_k| < \infty$ olmak üzere $z = \sum_k a_k \mathbf{1}_{[k \delta, (k+1) \delta)}$ olsun. O zaman $z(t - S_n) = a_k$ eşitliği ancak ve ancak $S_n$, $I_k = (t - (k + 1) \delta, t - k \delta]$ aralığındaysa geçerlidir. Dolayısıyla $Z(t) = \sum_k a_k \, v_k(t)$'dir; burada $v_k(t)$, $S_n \in I_k$ olan $n \ge 0$'ların ortalama sayısıdır. $t > (k+1) \delta$ için $0$ anı $I_k$'de değildir, dolayısıyla @thm:renw-blackwell gereğince $v_k(t) = U(t - k\delta) - U(t - (k+1) \delta) \to \delta/\mu$'dür. @eq:renw-window gereğince bütün $k$ ve $t$'ler için $v_k(t) \le 2 + U(\delta)$'dır; burada $1$, $0$ anı için eklenmiştir. Baskın yakınsaklık gereğince $Z(t) \to \frac \delta\mu \sum_k a_k$'dir.

*Madde 1, genel hâlde.* $\delta > 0$ için $\overline z$ ve $\underline z$, değerleri $\overline z_k$ ve $\underline z_k$ olan basamak fonksiyonları olsun. O zaman $\underline z \le z \le \overline z$'dir ve @eq:renw-solution gereğince çözümler aynı biçimde sıralanır. Birinci hâl gereğince
$$ \frac \delta\mu \sum_k \underline z_k \le \liminf_{t \to \infty} Z(t) \le \limsup_{t \to \infty} Z(t) \le \frac \delta\mu \sum_k \overline z_k . $$
$\delta \to 0$ iken iki uç da $\frac1\mu \int_0^\infty z(s) \, ds$'ye yakınsar.
:::

Blackwell teoremi $z = \mathbf{1}_{[0, h)}$ hâlidir, dolayısıyla iki teorem denktir.

::: pitfall pit:renw-span (Adımı unutmak)
Aritmetik bir dağılım için, $t$ bütün gerçek sayılardan geçerken @eq:renw-key yanlıştır. $X = 1$ sabit ve $z = \mathbf{1}_{[0, 1/2)}$ olsun. O zaman $Z(t)$, $t$'nin kesir kısmı $\frac12$'nin altındaysa $1$, aksi hâlde $0$'dır. Limit yoktur.
:::

::: check chk:renw-key
1. $\{4, 6\}$, $\{\frac12, \frac13\}$ ve $\{1, \sqrt 2\}$ üzerindeki, her birinde iki ağırlığın eşit olduğu dağılımların adımlarını bulun.
2. Bir pul, hilesiz iki zarın toplamı kadar ilerler. Uzak bir karede hangi olasılıkla durur?
3. $z(s) = \min(1, 1/s^2)$ doğrudan Riemann integrallenebilir midir? Ya $z(s) = \min(1, 1/s)$?
:::
