---
title: "Tamlığın ikinci bir ispatı"
source: content/N8-fourier-analysis/03-l2-theory/02-ltwo-completeness.md
source_hash: "854be698"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{T}_N$, derecesi en çok $N$ olan trigonometrik polinomların uzayı olsun; bu uzayı $e_{-N}, \dots, e_N$ ortonormal vektörleri gerer. $f \in L^2(\mathbb{T})$ için $S_N f = \sum_{|n| \le N} \langle e_n, f \rangle e_n$ kısmi toplamı, $f$'nin $\mathcal{T}_N$ üzerine ortogonal izdüşümüdür. Demek ki $f - S_N f$, $\mathcal{T}_N$'ye ortogonaldir ve her $P \in \mathcal{T}_N$ için Pisagor teoremi şunu verir:
$$ \lVert f - P \rVert_2^2 = \lVert f - S_N f \rVert_2^2 + \lVert S_N f - P \rVert_2^2 , \qquad \lVert f \rVert_2^2 = \sum_{|n| \le N} |\hat f(n)|^2 + \lVert f - S_N f \rVert_2^2 . $$ {#eq:ltwo-projection}
Birinci özdeşlik, $S_N f$'nin $f$'ye $\mathcal{T}_N$ içindeki en iyi yaklaşım olduğunu söyler. İkincisi $\sum_n |\hat f(n)|^2 \le \lVert f \rVert_2^2$ Bessel eşitsizliğini verir (@prop:hilb-bessel ve A2'de @prop:cip-bessel). Eşitlik, ancak ve ancak $\lVert f - S_N f \rVert_2 \to 0$ ise sağlanır.

N7 bu limiti trigonometrik polinomların yoğunluğundan elde etti; yoğunluk da Stone-Weierstrass teoreminden geldi. Bölüm 2, $f$'ye yakın bir trigonometrik polinomu doğrudan verir: @def:fejr-cesaro-mean tanımındaki $\sigma_N f$ Fejér ortalaması, @eq:fejr-fejer-mean gereğince $\mathcal{T}_N$ içindedir.

::: theorem thm:ltwo-parseval-fejer (Fejér ortalamalarından Parseval özdeşliği)
$f \in L^2(\mathbb{T})$ olsun.

1. $\lVert f - S_N f \rVert_2 \le \lVert f - \sigma_N f \rVert_2$ olur ve ikisi de $0$'a yakınsar.
2. $\lVert f \rVert_2^2 = \sum_{n \in \mathbb{Z}} |\hat f(n)|^2$.
3. Her $n$ için $\hat f(n) = 0$ ise hemen her yerde $f = 0$'dır. Demek ki $(e_n)_{n \in \mathbb{Z}}$ sistemi $L^2(\mathbb{T})$ içinde tamdır.
:::

::: proof
Madde 1: eşitsizlik, $P = \sigma_N f$ ile @eq:ltwo-projection içindeki birinci özdeşliktir. Fejér teoreminin (@thm:fejr-fejer) 2. maddesi, $p = 2$ ile, $\lVert f - \sigma_N f \rVert_2 \to 0$ verir. Madde 2, 1. maddeden ve @eq:ltwo-projection içindeki ikinci özdeşlikten çıkar. Madde 3, 2. maddeden çıkar.
:::

::: lean thm:ltwo-parseval-fejer
:::

İspat yalnızca Fejér çekirdeklerinin iyi çekirdekler olmasını (@def:fejr-good-kernel) gerektirir; bunu @prop:fejr-fejer-formula gösterir. A2 Kısım 8.7, testere dişi için $|c_k|^2$'lerin $\frac{\pi^2}{12}$'nin altında kalan toplamlarını çizdi (@fig:cip-bessel-bars) ve toplamların bu değere ulaştığının ispatını analize bıraktı. Bu ispat 2. maddedir.

@fig:ltwo-fejer içindeki resim, $f$ kare dalgası için iki hatayı karşılaştırır. $S_N f$'nin hatasının karesi, $|n| > N$ olan katsayıların enerjisidir. $f - \sigma_N f$'nin katsayıları $|n| \le N$ için $\frac{|n|}{N + 1} \hat f(n)$ ve $|n| > N$ için $\hat f(n)$'dir, dolayısıyla onun hatası daha büyüktür.

::: figure fig:ltwo-fejer {fig=n8-ltwo-fejer width=0.95}
(a) $f$ kare dalgası ve $N = 1, \dots, 40$ için $\lVert f - S_N f \rVert_2$ (dolu noktalar) ve $\lVert f - \sigma_N f \rVert_2$ (içi boş noktalar) hataları. $N = 1$'de bunlar $0.4352$ ve $0.6262$'dir. (b) $N = 400$'e kadar aynı hataların $\sqrt N$ katı; bunlar $\frac{2}{\pi} \approx 0.6366$ ve $\frac{2\sqrt2}{\pi} \approx 0.9003$ değerlerine yakınsar.
:::

Demek ki kare dalga için iki hata da $N^{-1/2}$ gibi azalır ve Fejér ortalaması $\sqrt2$'ye yakın bir çarpan kaybeder. Buna karşılık Fejér ortalaması her sürekli $f$ için düzgün yakınsar; $S_N f$ için bu doğru değildir (@thm:fejr-divergent).

İç çarpımın da bir serisi vardır. $f$ için Parseval özdeşliği bunun $g = f$ durumudur.

::: proposition prop:ltwo-polarized (İç çarpımlar için Parseval özdeşliği)
$f, g \in L^2(\mathbb{T})$ olsun. O zaman $\sum_n |\hat f(n)| \, |\hat g(n)| \le \lVert f \rVert_2 \lVert g \rVert_2$ ve şu olur:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f(\theta)} \, g(\theta) \, d\theta = \sum_{n \in \mathbb{Z}} \overline{\hat f(n)} \, \hat g(n) . $$ {#eq:ltwo-polarized}
:::

::: proof
Sınır, Bessel eşitsizliğiyle birlikte diziler için Cauchy-Schwarz eşitsizliğidir. Ortonormallik gereğince $\langle S_N f, S_N g \rangle = \sum_{|n| \le N} \overline{\hat f(n)} \hat g(n)$ olur. @thm:ltwo-parseval-fejer teoreminin 1. maddesi gereğince $L^2(\mathbb{T})$ içinde $S_N f \to f$ ve $S_N g \to g$ olur. İç çarpım, Cauchy-Schwarz eşitsizliği gereğince süreklidir, dolayısıyla sol taraf $\langle f, g \rangle$'ye yakınsar.
:::

::: lean prop:ltwo-polarized
:::

@exr:ltwo-polarized alıştırması @eq:ltwo-polarized eşitliğini bunun yerine, @thm:hilb-parseval teoreminin 4. maddesinin yaptığı gibi, @eq:ltwo-parseval eşitliğinden kutuplamayla çıkarır.

::: check chk:ltwo-completeness
1. $\lVert f - S_N f \rVert_2$ neden $N$'nin azalan bir fonksiyonudur?
2. @eq:ltwo-polarized ile $\frac{1}{2\pi} \int_{-\pi}^{\pi} |\theta| \operatorname{sign} \theta \, d\theta$ integralini katsayılardan hesaplayın. Cevap neden katsayılar olmadan da açıktır?
3. @thm:ltwo-parseval-fejer teoreminin ispatı, Fejér çekirdeğinin Dirichlet çekirdeğinde bulunmayan hangi özelliğini kullanır?
:::
