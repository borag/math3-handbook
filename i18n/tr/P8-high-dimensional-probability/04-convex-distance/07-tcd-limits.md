---
title: Ortancanın gizledikleri
source: content/P8-high-dimensional-probability/04-convex-distance/07-tcd-limits.md
source_hash: "d8c1795d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün sonuçları $f(X)$'in ortancasına yakın olduğunu söyler. Ortancanın nerede olduğunu söylemezler ve pencerenin olabilecek en iyi pencere olması gerekmez.

## Ortanca nerede?

@cor:tcd-increasing sonucunun ispatı $M$ için ayrı bir sınır gerektirdi ve $3 \sqrt n$ sınırı zincirlerin sayılmasından geldi. Gerçek büyüklük $M/\sqrt n \to 2$ ile verilir. Bunu Anatoly Vershik ve Sergei Kerov ispatladı, Benjamin Logan ve Larry Shepp ise alt sınırı ispatladı [@vershik1977; @logan1977].

## Pencere ne kadar geniş?

$n$ düzgün dağılımlı noktanın en uzun artan zinciri için artık üç cevabımız var.

| Yöntem | Pencerenin büyüklük sırası | $n = 10^4$ için aralık |
| --- | --- | --- |
| sınırlı farklar | $n^{1/2}$ | ortalama $\pm 135.9$ |
| dışbükey uzaklık | $n^{1/4}$ | ortanca $-58.1$, $+67.5$ |
| dağılımın kendisi | $n^{1/6}$ | $185$ ile $201$ arası |

İlk iki aralığın her birinin olasılığı en az $0.95$'tir ve üçüncüsü @ex:tcd-lis içindeki örneklemlerin en az $\%95$'ini içerir. İlk satır için, bir $(U_i, V_i)$ noktasındaki değişiklik $L_n$'yi en çok $1$ değiştirir. @exr:mart-mcdiarmid alıştırmasının 2. maddesi sonlu sayıda değer alan değişkenler içindir. Bu yüzden her iki koordinatı $1/m$'nin katlarına yukarı yuvarlayın ve $m \to \infty$ alın. $2e^{-2s^2/n}$ sınırı $s = 135.9$ için $0.05$'in altındadır. İkinci satır için, @eq:tcd-increasing içindeki sınırların her biri $M = 192$ ile $0.025$'in altındadır.

$n^{1/6}$ büyüklük sırası bir teoremdir ve limit dağılımıyla birlikte gelir.

::: theorem thm:tcd-bdj (Baik, Deift ve Johansson yasası) {lean="none: far from Mathlib; the statement is quoted"}
$\mathbb{R}$ üzerinde öyle bir sürekli $F$ dağılım fonksiyonu vardır ki
$$ \lim_{n \to \infty} \mathbb{P}\Big( \frac{L_n - 2 \sqrt n}{n^{1/6}} \le s \Big) = F(s) \qquad \text{şu değerler için: } s \in \mathbb{R} . $$ {#eq:tcd-bdj}
:::

$F$ fonksiyonu Tracy-Widom dağılım fonksiyonudur. Aynı zamanda Gauss elemanlı rastgele bir Hermitsel matrisin en büyük özdeğerinin limit dağılımıdır. İspat, $\mathbb{P}(L_n \le k)$ için kesin formüller kullanır ve bu kitabın dışındadır [@baikdeiftjohansson1999].

@cor:tcd-increasing sonucunun ispatı yalnızca ağırlıkların $0$ ya da $1$ olduğunu ve toplamlarının $f(x)$ olduğunu kullanır. $n$ bağımsız bitin toplamının da böyle ağırlıkları vardır: $\alpha_i(x) = x_i$. Bitler küçük bir $p$ olasılığıyla $1$ ise standart sapma $\sqrt{np(1 - p)}$ olur, bu da neredeyse ortalamanın kareköküdür. Dolayısıyla yalnızca bu ağırlıklardan daha iyi bir büyüklük sırası çıkamaz.

Matris normu için durum benzerdir. Bir eleman $[-1, 1]$ üzerinde düzgün dağılımlı ve diğerlerinin hepsi $0$ ise norm, her boyut için $[0, 1]$ üzerinde düzgün dağılımlıdır. Dolayısıyla elemanların genel dağılımları için @cor:tcd-matrix-norm içindeki pencere doğru büyüklük sırasındadır.

::: check chk:tcd-limits
1. Sınırlı farklar neden ortalama hakkında, dışbükey uzaklık ise neden ortanca hakkında bir önerme verir?
2. Hangi $n$ değerleri için $n^{1/4}$, $n^{1/6}$'nın iki katından büyüktür?
:::
