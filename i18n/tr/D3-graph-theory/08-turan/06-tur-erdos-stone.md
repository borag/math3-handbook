---
title: Erdős-Stone teoremi
source: content/D3-graph-theory/08-turan/06-tur-erdos-stone.md
source_hash: "fc74d047"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$H = K_{r+1}$ için ekstremal sayı yaklaşık $(1 - \frac{1}{r}) \frac{n^2}{2}$'dir. İki parçalı $H$ için ise $o(n^2)$'dir. Her $H$ çizgesi için cevabı tek bir sayı belirler: kromatik sayısı.

## Teorem

Bütün parçaları $t$ büyüklüğünde olan tam $(r+1)$-parçalı çizgeyi $K_{r+1}(t)$ ile gösterin. Bu çizge $T_{r+1}((r+1)t)$'dir. $\chi = r + 1$ olan büyük bir çizgedir.

::: theorem thm:tur-erdos-stone (Erdős-Stone teoremi) {lean="none: this library has only the form with a minimum degree, not the form with a number of edges"}
$r \ge 1$, $t \ge 1$ ve $\varepsilon > 0$ olsun. Öyle bir $n_0$ vardır ki, $n \ge n_0$ köşeli ve en az $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ ayrıtlı her çizge $K_{r+1}(t)$ içerir.
:::

Turán teoremi, bir $K_{r+1}$ için $(1 - \frac{1}{r}) \frac{n^2}{2}$ ayrıtın yaklaşık yeterli olduğunu söyler. Erdős-Stone teoremi ise $\varepsilon n^2$ ayrıt daha olunca, parçaları istediğimiz kadar büyük olan şişirilmiş bir $K_{r+1}$ elde edildiğini söyler. Teoremi burada ispatlamıyoruz. D7 Ekstremal Kombinatorik, Bölüm 2'deki ispat @thm:tur-kst anlayışıyla tam alt çizgeleri sayar. O cildin Bölüm 5'i, düzenlilik lemmasıyla ikinci bir ispat verir.

::: theorem thm:tur-erdos-simonovits (Erdős ve Simonovits) {lean="none: Mathlib has the Erdős-Stone-Simonovits theorem only as an asymptotic equivalence with the Turán density, without its explicit value"}
$H$ en az bir ayrıtı olan bir çizge olsun ve $\chi(H) = r + 1$ olsun. O zaman şu eşitlik geçerlidir:
$$ \operatorname{ex}(n, H) = \left(1 - \frac{1}{r} + o(1)\right) \frac{n^2}{2} . $$
:::

::: proof
Turán çizgesi $T_r(n)$, her parça için bir renk kullanılarak $r$-boyanabilir. Onun her alt çizgesi de $r$-boyanabilir, bu yüzden $T_r(n)$, $H$ içermez. $T_r(r \lfloor n/r \rfloor)$ çizgesini içerir, bu yüzden @prop:tur-edge-count ile şunu elde ederiz:
$$ \operatorname{ex}(n, H) \ge t_r(n) \ge \left(1 - \frac{1}{r}\right) \frac{(n - r)^2}{2} = \left(1 - \frac{1}{r} - o(1)\right) \frac{n^2}{2} . $$
Üst sınır için $H$'yi $r + 1$ renkle boyayın. O zaman $|V(H)| = t$ köşesi, büyüklüğü en çok $t$ olan $r + 1$ bağımsız kümede yer alır, yani $H$, $K_{r+1}(t)$'nin bir alt çizgesidir. @thm:tur-erdos-stone ile, her $\varepsilon > 0$ ve yeterince büyük her $n$ için, $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ ayrıtlı bir çizge $K_{r+1}(t)$ içerir, dolayısıyla $H$ içerir. Böylece yeterince büyük her $n$ için $\operatorname{ex}(n, H) < (1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ olur.
:::

## Turán yoğunluğu

$\operatorname{ex}(n, H) / \binom{n}{2}$ oranı, $n$ köşeli ve $H$ içermeyen bir çizgenin en büyük ayrıt yoğunluğudur. Bu oran $n$ ile artmaz. $n$ köşeli, $\operatorname{ex}(n, H)$ ayrıtlı ve $H$ içermeyen bir $G$ çizgesi alın ve her köşeyi ayrı ayrı, her seferinde yalnızca birini, çıkarın. Her ayrıt, $n$ tane $G - v$ çizgesinin $n - 2$ tanesinde kalır ve her $G - v$, $H$ içermez. Bu yüzden $n \operatorname{ex}(n - 1, H) \ge (n - 2) \operatorname{ex}(n, H)$ olur. İddiayı elde etmek için $n(n-1)(n-2)/2$ ile bölün. Böylece aşağıdaki limit vardır.

::: definition def:tur-turan-density (Turán yoğunluğu)
Bir $H$ çizgesinin **Turán yoğunluğu** (Turán density) şudur:
$$ \pi(H) = \lim_{n \to \infty} \frac{\operatorname{ex}(n, H)}{\binom{n}{2}} . $$
:::

::: lean def:tur-turan-density
:::

@thm:tur-erdos-simonovits ile, ayrıtı olan her $H$ için $\pi(H) = 1 - \frac{1}{\chi(H) - 1}$ olur. Yani $\pi(K_3) = \pi(C_5) = \pi(\text{Petersen çizgesi}) = \frac{1}{2}$, $\pi(K_4) = \frac{2}{3}$ ve iki parçalı $H$ için $\pi(H) = 0$'dır. Olabilecek tek yoğunluklar $1 - 1/r$ değerleridir. @fig:tur-erdos-stone üç çizge için yoğunlukları gösterir.

::: figure fig:tur-erdos-stone {fig=d3-tur-erdos-stone width=0.75}
$4 \le n \le 40$ için $\operatorname{ex}(n, H)/\binom{n}{2}$ yoğunluğu. $K_4$ ve $K_3$ için $t_3(n)$ ve $\lfloor n^2/4 \rfloor$ tam değerleri $2/3$ ve $1/2$ limitlerine iner. $C_4$ için eğri @exr:tur-reiman içindeki üst sınırdır, noktalar ise $\operatorname{ER}_2$, $\operatorname{ER}_3$, $\operatorname{ER}_5$ kutupluluk çizgeleridir. İkisi de 0'a yaklaşır.
:::

Teorem, iki parçalı olmayan bütün $H$ çizgeleri için $\operatorname{ex}(n, H)$'nin birinci mertebesini belirler. İki parçalı $H$ için yalnızca $\operatorname{ex}(n, H) = o(n^2)$ der. Gerçek mertebe konunun açık kalan kısmıdır. Erdős ve Simonovits, her iki parçalı $H$ için $\operatorname{ex}(n, H) = \Theta(n^{\gamma})$ olacak şekilde $[1, 2)$ aralığında bir rasyonel $\gamma$ sayısı bulunduğunu sanı olarak ortaya attı. Önceki kısım $C_4$ için $\gamma = 3/2$ olduğunu gösterdi.

::: check chk:tur-erdos-stone
1. $W_5$ tekerleği (bir 5-döngü ve onun tamamına bağlı bir köşe) ve $Q_3$ küpü için $\pi(H)$ değerini bulun.
2. $\lim_n \operatorname{ex}(n, K_{3,3,3}) / n^2$ değerini bulmak için @thm:tur-erdos-simonovits kullanın.
3. $\pi(H) = \pi(K_3)$ olan, $K_3$ içeren ve $K_3$ olmayan bir $H$ çizgesi verin.
:::
