---
title: "Sınır keskin mi?"
source: content/G8-riemannian-geometry/07-second-variation/07-svar-sharp.md
source_hash: "b32d7b0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sınır olmadan pozitif eğrilik

::: example ex:svar-paraboloid (Paraboloit)
$z = \frac12 (x^2 + y^2)$ paraboloidi $\mathbb{R}^3$'ün kapalı bir alt kümesidir, dolayısıyla tamdır (@prop:hori-submanifold). Eksenden $r$ uzaklığında eğriliği @prop:gcv-revolution gereğince $K = (1 + r^2)^{-2} > 0$'dır ve kompakt değildir (@fig:svar-paraboloid). Demek ki @thm:svar-bonnet-myers içindeki $k$ sınırının yerine $\operatorname{Ric} > 0$ konamaz. Bir meridyen üzerinde en alçak noktadan ölçülen yay uzunluğu $s = \frac12 (r \sqrt{1 + r^2} + \operatorname{arsinh} r)$'dir. Büyük $r$ için $\frac{r^2}{2}$'ye yakındır, dolayısıyla $s^2 K \to \frac14$'tür. Bir noktadan uzakta, $s$ uzaklığında, bir $c > \frac14$ ile $\operatorname{Ric} \ge (n - 1) c/s^2$ ise ve $n \ge 2$ ise $M$ kompakttır (@exr:svar-ricci-decay).
:::

::: figure fig:svar-paraboloid {fig=g8-svar-paraboloid width=0.95}
(a) Bir meridyeniyle paraboloit. (b) En alçak noktadan ölçülen $s$ yay uzunluğunun fonksiyonu olarak meridyen boyunca $K$ eğriliği ve onun üstten yaklaştığı $\frac{1}{4s^2}$ eğrisi.
:::

## Sınır ve çap

::: example ex:svar-five (Beş uzay)
$\operatorname{Ric} = \lambda g$ olan bir Einstein metriği için sınır $\pi \sqrt{(n - 1)/\lambda}$'dır. @fig:svar-diameters onu gerçek çapla birlikte gösterir.

- $S^n$ için $\lambda = n - 1$'dir. Sınır ve çap $\pi$'dir.
- $\mathbb{R}P^n$ için sınır yine $\pi$'dir. Çap $\frac{\pi}{2}$'dir.
- $S^2 \times S^2$ için $\lambda = 1$ ve $n = 4$'tür (@ex:rcur-einstein-product). Sınır $\pi\sqrt3 = 5.4414$, çap $\pi\sqrt2 = 4.4429$'dur: bir çarpımda uzaklıkların kareleri toplanır.
- $S^3 \times S^3$ için $\lambda = 2$ ve $n = 6$'dır. Sınır $\pi\sqrt{5/2} = 4.9673$, çap yine $4.4429$'dur.
- $1 \le K \le 4$ olan $\mathbb{C}P^2$ için $\lambda = 6$'dır (@cor:rcur-cpn). Sınır $\frac{\pi}{\sqrt2} = 2.2214$, çap $\frac{\pi}{2} = 1.5708$'dir.
:::

::: figure fig:svar-diameters {fig=g8-svar-diameters width=0.9}
Beş uzay için @thm:svar-bonnet-myers teoreminin $\pi/\sqrt{k}$ sınırı (içi boş daireler) ve çap (dolu daireler).
:::

$m \ge 2$ ile $S^m \times S^m$ için çapın sınıra oranı $\sqrt{\frac{2m - 2}{2m - 1}}$'dir. $m \to \infty$ iken $1$'e gider, ama hiçbir zaman $1$ değildir. Cheng, eşitliğin yalnızca küre için geçerli olduğunu ispatladı: $M$ tam ve bağlantılı, $\operatorname{Ric} \ge (n-1)k > 0$ ve $\operatorname{diam} M = \pi/\sqrt{k}$ ise $M$, yarıçapı $1/\sqrt{k}$ olan küreye izometriktir [@cheng1975]. İspatı planlanan G41 cildi verir. Kürenin bölüm uzayları için bkz. @exr:svar-quotients.

## Kompakt Lie grupları

::: corollary cor:svar-weyl (Weyl)
$G$, merkezi sonlu olan kompakt ve bağlantılı bir Lie grubu olsun. O zaman $\pi_1(G)$ sonludur.
:::

::: proof
$\dim G = 0$ ise $G$ aşikârdır. $1$ boyutta bağlantılı bir grup değişmeli ve sonsuzdur, dolayısıyla merkezi sonlu değildir. $\dim G \ge 2$ olsun. $G$ kompakt olduğundan iki yanlı değişmez bir metriği vardır (@prop:rmet-biinvariant). $X$, Lie cebiri $\mathfrak{g}$'de bir birim vektör ve $X = e_1, \dots, e_n$ bir ortonormal taban olsun. @prop:rcur-biinvariant gereğince
$$ \operatorname{Ric}(X, X) = \frac14 \sum_{i=2}^{n} |[X, e_i]|^2 . $$ {#eq:svar-group-ricci}
Bunun $0$ olduğunu varsayalım. O zaman bütün $Y \in \mathfrak{g}$ için $[X, Y] = 0$'dır. Dolayısıyla bütün $s$ ve $Y$ için $\exp(sX)$, $\exp(Y)$ ile değişmelidir. $\exp(Y)$ elemanları bağlantılı $G$ grubunu üretir, dolayısıyla bütün $\exp(sX)$'ler merkezdedir. Küçük $|s|$ için bunlar farklıdır, dolayısıyla merkez sonsuzdur; bu bir çelişkidir. Demek ki $\mathfrak{g}$'nin birim küresi üzerinde $\operatorname{Ric}(X, X) > 0$'dır. Sol ötelemeler izometridir, dolayısıyla $G$ üzerinde $\operatorname{Ric} > 0$'dır ve @cor:svar-betti uygulanır.
:::

$\operatorname{ad} X$ çarpık simetrik olduğundan @eq:svar-group-ricci eşitliğinin sağ tarafı $-\frac14 \operatorname{tr}(\operatorname{ad} X)^2$'dir ve bu, iki yanlı değişmez metriğe bağlı değildir. $n \ge 2$ için $SU(n)$ ve $n \ge 3$ için $SO(n)$ gruplarının merkezleri sonludur, çünkü yalnızca birim matrisin katları grubun tamamıyla değişmelidir. $U(n)$ üniter grubunun merkezi bir çemberdir. Temel grubu sonsuzdur: determinant, $\operatorname{diag}(e^{2\pi i t}, 1, \dots, 1)$ ilmeğini $\pi_1(S^1)$'in bir üretecine götürür.

::: check chk:svar-sharp
1. Yarıçapı $2$ olan iki $S^2$ küresinin çarpımı için sınırı ve çapı hesaplayın.
2. $S^2 \times S^3$ üzerinde yuvarlak metriklerin çarpımı olsun. @thm:svar-bonnet-myers içinde hangi $k$'yi alabiliriz?
3. @cor:svar-weyl neden $T^n$ simidine uygulanmaz?
:::
