---
title: "Çember üzerinde fonksiyonlar"
source: content/N8-fourier-analysis/01-fourier-series/02-fser-circle.md
source_hash: "29fa7615"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çember ve ölçüsü

$\mathbb{T} = \mathbb{R} / 2\pi\mathbb{Z}$ olsun; bu, farkları $2\pi$'nin bir katı olan iki sayının özdeşleştirildiği gerçek sayı doğrusudur. $\theta \mapsto e^{i \theta}$ dönüşümü $\mathbb{T}$'yi N6'daki $\{z \in \mathbb{C} : |z| = 1\}$ çember grubuyla özdeşleştirir. $\mathbb{T}$ üzerindeki bir fonksiyon, [[periodic-function|$\mathbb{R}$ üzerinde $2\pi$ periyotlu bir fonksiyonla]] aynı şeydir ve iki bakışı da kullanırız. @fig:fser-circle içindeki resim bir fonksiyonu iki bakışta da gösteriyor.

::: figure fig:fser-circle {fig=n8-fser-circle width=0.9}
$f(\theta) = 1 + 0.5 \cos \theta + 0.3 \sin 2\theta$ fonksiyonu. Solda: $[-\pi, \pi]$ üzerinde; iki uç değer eşittir, $f(-\pi) = f(\pi) = 0.5$. Sağda: çember üzerinde, $e^{i \theta}$ yönünde $1 + 0.4 f(\theta)$ yarıçapı olarak çizilmiş. Aralığın iki uç noktası çemberin tek bir noktası olur.
:::

$\mathbb{T}$ üzerindeki bir $f$ fonksiyonu, $\mathbb{R}$ üzerinde periyodik bir fonksiyon olarak sürekliyse süreklidir. $[-\pi, \pi]$ üzerindeki bir fonksiyon için bu, aralık üzerinde süreklilik ve $f(-\pi) = f(\pi)$ ister. $\mathbb{T}$ üzerindeki sürekli fonksiyonların uzayı, $\lVert f \rVert_\infty = \sup |f|$ normuyla $C(\mathbb{T})$'dir. Bir fonksiyonun periyodik genişlemesinin $\mathbb{R}$ üzerinde $k$ sürekli türevi varsa, fonksiyon $\mathbb{T}$ üzerinde $C^k$ sınıfındandır.

$\mathbb{T}$ üzerindeki ölçü $d\theta / 2\pi$'dir: bir $E \subseteq [-\pi, \pi)$ kümesinin ölçüsü $m(E)/2\pi$'dir, dolayısıyla bütün çemberin ölçüsü $1$'dir. @prop:rmk-haar-examples gereğince yay uzunluğu, çember grubu üzerinde bir Haar ölçüsüdür (bkz. @fig:rmk-haar-circle) ve bizim ölçümüz, yay uzunluğunun $2\pi$'ye bölünmüşüdür. Demek ki dönme altında değişmezdir. İntegraller için bu, uzunluğu $2\pi$ olan her aralığın aynı değeri verdiği anlamına gelir:
$$ \frac{1}{2\pi} \int_{a}^{a + 2\pi} f(\theta) \, d\theta = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta , \qquad \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - a) \, d\theta = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta , $$ {#eq:fser-shift}
burada $f$, $[-\pi, \pi]$ üzerinde integrallenebilir ve $2\pi$ periyoduyla genişletilmiştir. Birincisi için $-\pi \le b < \pi$ ile $a = 2\pi k + b$ yazın; o zaman integral $[b, b + 2\pi]$ üzerinden alınır. $[\pi, b + 2\pi]$ üzerindeki parça, $\theta \mapsto \theta - 2\pi$ değişken değiştirmesi gereğince $[-\pi, b]$ üzerindeki parçaya eşittir. İkincisi, $\theta \mapsto \theta + a$ değişken değiştirmesiyle birincisinden çıkar.

## $L^p(\mathbb{T})$ uzayları

$1 \le p < \infty$ için $L^p(\mathbb{T})$, $2\pi$ periyotlu olan ve
$$ \lVert f \rVert_p = \Big( \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^p \, d\theta \Big)^{1/p} < \infty , $$
koşulunu sağlayan ölçülebilir fonksiyonların uzayıdır; hemen her yerde eşit olan fonksiyonlar özdeşleştirilir. $L^\infty(\mathbb{T})$'nin normu esas supremumdur. $[-\pi, \pi]$ üzerindeki fonksiyonların uzayları olarak bunlar, N6'daki $L^p[-\pi, \pi]$ uzaylarıdır. $\frac{1}{2\pi}$ çarpanı yalnızca normda bulunur, dolayısıyla her biri bir Banach uzayıdır ve $p < \infty$ için $C(\mathbb{T})$ her birinde yoğundur.

Ölçünün kütlesi $1$ olduğundan normlar $p$ ile artar (@prop:lsp-inclusions):
$$ \lVert f \rVert_1 \le \lVert f \rVert_2 \le \lVert f \rVert_\infty . $$
Demek ki $L^\infty(\mathbb{T}) \subseteq L^2(\mathbb{T}) \subseteq L^1(\mathbb{T})$ olur. $L^2(\mathbb{T})$ uzayının iç çarpımı $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$'dir. @thm:hilb-trig-complete gereğince $n \in \mathbb{Z}$ için $e_n(\theta) = e^{i n \theta}$ fonksiyonları bu uzayın bir tam ortonormal sistemini oluşturur.

## Öteleme

$a \in \mathbb{R}$ ve $\mathbb{T}$ üzerindeki bir $f$ için $f(\theta - a)$ ötelemesi yine $\mathbb{T}$ üzerinde bir fonksiyondur. @eq:fser-shift gereğince her $L^p(\mathbb{T})$'de $f$ ile aynı norma sahiptir.

::: lemma lem:fser-translation (Çember üzerinde ötelemenin sürekliliği) {lean="none: Mathlib has no continuity of translation in Lp of the circle"}
$1 \le p < \infty$ ve $f \in L^p(\mathbb{T})$ olsun. O zaman $a \to 0$ iken $\lVert f(\cdot - a) - f \rVert_p \to 0$ olur.
:::

::: proof
$F$, $[-2\pi, 2\pi]$ üzerinde periyodik $f$ fonksiyonuna eşit, dışında $0$ olsun. O zaman $F \in L^p(\mathbb{R})$ olur, çünkü $\int |F|^p = 2 \int_{-\pi}^{\pi} |f|^p$'dir. $|a| \le \pi$ olsun. $\theta \in [-\pi, \pi]$ için $\theta - a$ noktası $[-2\pi, 2\pi]$ içindedir, dolayısıyla $f(\theta - a) = F(\theta - a)$ ve $f(\theta) = F(\theta)$ olur. N6'daki gibi $\tau_h F(x) = F(x + h)$ ile şu elde edilir:
$$ \lVert f(\cdot - a) - f \rVert_p^p = \frac{1}{2\pi} \int_{-\pi}^{\pi} |F(\theta - a) - F(\theta)|^p \, d\theta \le \frac{1}{2\pi} \lVert \tau_{-a} F - F \rVert_{L^p(\mathbb{R})}^p . $$
Sağ taraf, @prop:lsp-translation gereğince $a \to 0$ iken $0$'a yakınsar.
:::

::: pitfall
Lemma $p = \infty$ için geçersizdir. $f$ kare dalga ve $0 < a < \pi$ olsun. $(0, a)$ üzerinde $f(\theta - a)$ ötelemesi $-1$, $f(\theta)$ ise $1$'dir, dolayısıyla böyle her $a$ için $\lVert f(\cdot - a) - f \rVert_\infty = 2$ olur.
:::

::: check chk:fser-circle
1. $[-\pi, \pi]$ üzerinde verilen $\theta^2$, $e^\theta$, $\cos(\theta / 2)$ ve $|\sin \theta|$ fonksiyonlarından hangileri $\mathbb{T}$ üzerinde sürekli fonksiyonlara genişler?
2. Kare dalga ve $|\theta|$ üçgen dalgası için $\lVert f \rVert_1$, $\lVert f \rVert_2$ ve $\lVert f \rVert_\infty$ değerlerini bulun.
3. Kare dalga ve $0 < a < \pi$ için $\lVert f(\cdot - a) - f \rVert_1$ değerini bulun. $a \to 0$ iken $0$'a yakınsadığını kontrol edin.
:::
