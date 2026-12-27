---
title: "Yörüngeler ve kesirlerle yaklaşım"
source: content/G12-lie-groups/12-lattices/08-mahl-dani.md
source_hash: "08e965a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\alpha$ gerçek sayısına $p/q$ kesirleriyle ne kadar iyi yaklaşılabilir? İyi bir ölçü $q\,|q\alpha - p| = q^2\,|\alpha - p/q|$'dur. $\lVert x \rVert$, $x$ gerçek sayısının en yakın tam sayıya uzaklığı olsun. Ayrıca şöyle yazalım:
$$ c(\alpha) = \inf_{q \ge 1} q\,\lVert q\alpha \rVert . $$ {#eq:mahl-bad}
$c(\alpha) > 0$ ise $\alpha$ sayısına *kötü yaklaşılabilir* denir. Rasyonel bir sayı için $c(\alpha) = 0$'dır, çünkü paydası $q$ için $\lVert q\alpha \rVert = 0$'dır. Bu kısım soruyu $X_2$'deki bir yörünge hakkında bir soruya çevirir. Şunlar verilsin:
$$ \Lambda_\alpha = \begin{pmatrix} 1 & \alpha \\ 0 & 1 \end{pmatrix}\mathbb{Z}^2 = \{ (q\alpha - p, \, q) : p, q \in \mathbb{Z} \} , \qquad g_t = \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} . $$ {#eq:mahl-alpha-lattice}
$t$ büyürken $g_t$ matrisi birinci koordinatı, yani kesrin hatasını uzatır. İkinci koordinatı, yani paydayı kısaltır. İyi bir $p/q$ kesri, belli bir zamanda kısa olan bir vektördür.

::: proposition prop:mahl-dirichlet (Dirichlet teoremi)
Her irrasyonel $\alpha$ sayısı için $q\,\lVert q\alpha \rVert \le 1/\sqrt3$ olan sonsuz sayıda $q \ge 1$ vardır.
:::

::: proof
$t > 1$ olsun. @cor:mahl-hermite gereğince $g_t\Lambda_\alpha$ kafesinin, $x = q\alpha - p$ ve $e^{2t}x^2 + e^{-2t}q^2 \le 2/\sqrt3$ olan, sıfırdan farklı bir $(e^tx, e^{-t}q)$ vektörü vardır. $q = 0$ ise $|x| \ge 1$'dir; bu yanlıştır, çünkü $e^2 > 2/\sqrt3$'tür. Demek ki $q \ge 1$ alabiliriz. Aritmetik ve geometrik ortalama arasındaki eşitsizlik gereğince $2q|x| \le 2/\sqrt3$'tür. Üstelik $0 < |x| < 2e^{-t}$'dir. $t$ büyükse bu $|x|$, herhangi bir sonlu $q'$ kümesinin sonlu sayıdaki $\lVert q'\alpha \rVert$ sayısından küçüktür. Demek ki tekrar tekrar yeni $q$ sayıları buluruz.
:::

::: lean prop:mahl-dirichlet
:::

::: theorem thm:mahl-dani (Sınırlı yörüngeler) {lean="none: not in Mathlib"}
$\alpha$ gerçek bir sayı olsun.

1. $\inf_{t \ge 0} \ell(g_t\Lambda_\alpha) = \sqrt{2c(\alpha)}$'dır.
2. $\{ g_t\Lambda_\alpha : t \ge 0 \}$ yörüngesinin $X_2$'deki kapanışı ancak ve ancak $\alpha$ kötü yaklaşılabilirse kompakttır.
3. $\alpha$ rasyonelse $t \to \infty$ için $\ell(g_t\Lambda_\alpha) \to 0$'dır. $\alpha$ irrasyonelse $\ell(g_t\Lambda_\alpha) \ge 1$ olan, istenildiği kadar büyük $t$'ler vardır.
:::

::: proof
1\. $v = (x, q) \in \Lambda_\alpha$ sıfırdan farklı bir vektör ve $q \ge 0$ olsun. $q = 0$ için $|g_tv| \ge e^t \ge 1$'dir. $q \ge 1$ için $|x| \ge \lVert q\alpha \rVert$'dır ve şu geçerlidir:
$$ |g_tv|^2 = e^{2t}x^2 + e^{-2t}q^2 \ge 2q|x| \ge 2c(\alpha) . $$ {#eq:mahl-am-gm}
Ayrıca $2c(\alpha) \le 2\lVert \alpha \rVert \le 1$'dir. Demek ki $t \ge 0$ için $\ell(g_t\Lambda_\alpha)^2 \ge 2c(\alpha)$'dır.

Tersine, $q \ge 1$ olsun ve $|x| = \lVert q\alpha \rVert$ olan bir $p$ seçin. $x = 0$ ise $|g_tv| = e^{-t}q \to 0$ ve $c(\alpha) = 0$'dır. $x \ne 0$ ise $|x| \le \frac12 < q$'dur, dolayısıyla $e^{2t} = q/|x|$ olan bir $t > 0$ vardır. Bu $t$ için @eq:mahl-am-gm içindeki birinci eşitsizlik bir eşitliktir ve $|g_tv|^2 = 2q\,\lVert q\alpha \rVert$'dır. $q$ üzerinden infimum 1. maddeyi verir.

2\. @thm:mahl-mahler gereğince kapanış ancak ve ancak 1. maddedeki infimum pozitifse kompakttır.

3\. Birinci cümle, 1. maddenin $x = 0$ durumudur. $\alpha$ irrasyonel olsun. $\Lambda_\alpha$'nın sıfırdan farklı hiçbir vektörü için $x = 0$ değildir, dolayısıyla her biri için $|g_tv| \to \infty$'dur. Demek ki en kısa vektör tekrar tekrar değişmek zorundadır. Bir değişim anında bağımsız $v, w$ vektörlerinin ikisi de en kısadır, dolayısıyla $\ell(g_t\Lambda_\alpha)^2 = |g_tv||g_tw| \ge |\det(v, w)| \ge 1$'dir.
:::

Madde 2 Dani'nindir [@dani1985]; Dani, $\alpha$ sayısının yerine matrisleri ele alır. Sözle: $\alpha$'ya yaklaşım, yörüngenin sivri uca doğru bir gezintisidir ve $q\,\lVert q\alpha \rVert$'sı küçük olan bir kesir, bir gezintidir.

::: example ex:mahl-golden (Altın sayı)
$\varphi = \frac{1 + \sqrt5}{2}$ olsun ve $p$, $x = q\varphi - p$ olmak üzere, $q\varphi$'ye en yakın tam sayı olsun. $p^2 - pq - q^2 = (p - q\varphi)(p + q/\varphi)$ tam sayısı $0$ değildir. $\varphi + 1/\varphi = \sqrt5$ olduğundan ikinci çarpan $q\sqrt5 - x$'tir. Demek ki
$$ q|x| \ge \frac{q}{q\sqrt5 + |x|} \ge \frac{1}{\sqrt5 + 1/(2q)} . $$ {#eq:mahl-golden}
$q \ge 2$ için bu en az $0.402$'dir. $q = 1$ için $\lVert \varphi \rVert = 2 - \varphi = \varphi^{-2} \approx 0.382$'dir ve bu daha küçüktür. Dolayısıyla $c(\varphi) = \varphi^{-2}$'dir ve yörüngenin tamamındaki en kısa vektörün uzunluğu $\sqrt2/\varphi \approx 0.8740$'tır. Yörünge bu değeri $t = \log\varphi \approx 0.481$'de, $2/1$ kesriyle alır.
:::

::: example ex:mahl-pi ($\pi$ sayısı ve rasyonel bir sayı)
$\alpha = \pi$ için $\frac{22}{7}$ kesri $2 \cdot 7 \cdot |7\pi - 22| \approx 0.1239$'u verir, dolayısıyla yörüngenin $t = 3.34$ anında uzunluğu $0.3520$ olan bir vektörü vardır. $\frac{355}{113}$ kesri, $t = 7.57$ anında uzunluğu $0.0825$ olan bir vektör verir. Bunlar sivri uca doğru iki gezintidir (@fig:mahl-dani). @eq:mahl-short gereğince rastgele bir kafesin bu kadar kısa bir vektörü yalnızca $0.0065$ olasılıkla vardır.

$\alpha = \frac27$ için, $q = 7$ ve $x = 0$ olan vektörün uzunluğu $7e^{-t}$'dir. Yörünge sivri uca gider ve geri gelmez.
:::

::: figure fig:mahl-dani {fig=g12-mahl-dani width=0.95}
Üç $\alpha$ sayısı için $g_t\Lambda_\alpha$'nın en kısa bir vektörünün uzunluğu. Altın sayı için $0.874$'ün üstünde kalır (kesikli). $\pi$ için $22/7$ ve $355/113$ kesirleri iki düşük minimumu verir. $2/7$ için uzunluk $0$'a yakınsar.
:::

Resim, $\pi$'nin kötü yaklaşılabilir olup olmadığına karar vermez, çünkü yörüngenin yalnızca sonlu bir kısmını gösterir. $\sqrt2$ gibi karesel irrasyonel bir sayı kötü yaklaşılabilirdir ve nedeni kompakt bir yörüngedir (@exr:mahl-quadratic).

::: check chk:mahl-dani
1. $\ell(\Lambda_{1/2})$'yi hesaplayın ve $t \to \infty$ için $e^t\,\ell(g_t\Lambda_{1/2})$'nin limitini bulun.
2. $\alpha$'nın ancak ve ancak $\alpha + 1$ kötü yaklaşılabilirse kötü yaklaşılabilir olduğunu ve o zaman $c(\alpha + 1) = c(\alpha)$ olduğunu gösterin.
3. $t \to -\infty$ için yörünge neden $\alpha$ hakkında hiçbir bilgi vermez?
:::
