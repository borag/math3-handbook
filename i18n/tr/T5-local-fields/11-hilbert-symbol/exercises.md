---
title: "Alıştırmalar"
source: content/T5-local-fields/11-hilbert-symbol/exercises.md
source_hash: "2dca9353"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lqfm-six-fifteen {level=1}
$\mathbb{Q}$'nun her $v$ yerinde $(6, 15)_v$'yi hesaplayın. İşaretlerden kaçı $-1$'dir?
:::

::: exercise exr:lqfm-two-three-five {level=1}
$2x^2 + 3y^2 = 5z^2$'nin $\mathbb{Q}_2$ üzerinde, $\mathbb{Q}_3$ üzerinde ve $\mathbb{Q}_5$ üzerinde aşikâr olmayan bir sıfırı var mıdır? Aynısını $2x^2 + 3y^2 = z^2$ için yapın.
:::

::: exercise exr:lqfm-invariants-three {level=1}
$\mathbb{Q}_3$ üzerinde $\langle 1, 2, 3 \rangle$'ün $d$ ve $\varepsilon$ değerlerini bulun. Form izotrop mudur?
:::

::: exercise exr:lqfm-steinberg {level=1}
Çözümler yazarak, $a \in K^\times$ için $(a, -a) = 1$ ve $a \neq 0, 1$ için $(a, 1 - a) = 1$ olduğunu gösterin. $a + b \neq 0$ ise $(a, b) = (a + b, -ab)$ olduğu sonucunu çıkarın.
:::

::: exercise exr:lqfm-forms-five {level=2}
$\mathbb{F}_5$ üzerinde rankı $2$ olan kuadratik formları denklik farkıyla listeleyin. Her biri için, her $c \in \mathbb{F}_5$ için, $Q(x, y) = c$ olan $(x, y) \in \mathbb{F}_5^2$'lerin sayısını bulun.
:::

::: exercise exr:lqfm-two-squares {level=2}
$\mathbb{Q}_p^\times$'teki hangi sayılar $\mathbb{Q}_p$'nin iki karesinin toplamıdır? $4$ modülünde $p \equiv 1$ ve $p \equiv 3$ durumlarını ve $p = 2$ durumunu ele alın.
:::

::: exercise exr:lqfm-real {level=2}
1. $\mathbb{C}$ üzerinde ve $\mathbb{R}$ üzerinde $(a, b)$ sembolünü bulun. @thm:lqfm-symbol bu cisimler için doğru mudur?
2. $Q$, bir köşegen biçiminde $s$ negatif elemanı olan bir gerçek form olsun. $\varepsilon(Q)$'yu $\mathbb{R}$'nin sembolüyle @eq:lqfm-epsilon ile tanımlıyoruz. 1. madde gereğince @thm:lqfm-hasse-invariant teoreminin ispatı $\mathbb{R}$ için de geçerlidir. $\varepsilon(Q)$'yu $s$ ile ifade edin. Hangi $n$ için rank, $d$ ve $\varepsilon$, $\mathbb{R}$ üzerinde sınıfı belirler?
:::

::: exercise exr:lqfm-infinitely-many {level=2}
$K$, karakteristiği $2$ olmayan sonsuz bir cisim olsun. $Q$, $K$ üzerinde rankı $n \geq 2$ olan, dejenere olmayan izotrop bir form olsun. Birbirinin katı olan iki sıfırı aynı sayıyoruz. $Q$'nun $n = 2$ için tam olarak iki sıfırı, $n \geq 3$ için sonsuz sayıda sıfırı olduğunu gösterin.
:::

::: exercise exr:lqfm-ones-threes {level=2}
Hangi $p$ için $\langle 1, 1 \rangle$ ve $\langle 3, 3 \rangle$, $\mathbb{Q}_p$ üzerinde denktir?
:::

::: exercise exr:lqfm-quaternary-three {level=2}
$\mathbb{Q}_3$ üzerinde, aşikâr olmayan hiçbir sıfırı olmayan, rankı $4$ olan bir köşegen form bulun. Bunu denkliklerle ispatlayın ve $d$ ve $\varepsilon$ ile kontrol edin.
:::

::: exercise exr:lqfm-cancellation-integers {level=2}
$\mathbb{Z}$ üzerindeki iki form, elemanları $\mathbb{Z}$'de ve determinantı $\pm1$ olan bir matris birini ötekine dönüştürüyorsa denktir.

1. $2xy + z^2$ ve $x^2 + y^2 - z^2$'nin $\mathbb{Z}$ üzerinde denk olduğunu gösterin.
2. $2xy$ ve $x^2 - y^2$'nin $\mathbb{Z}$ üzerinde denk olmadığını gösterin.
3. Bu neden @thm:lqfm-cancellation teoreminin $\mathbb{Z}$ üzerinde yanlış olduğunu gösterir?
:::

::: exercise exr:lqfm-gaussian {level=3}
$i^2 = -1$, $\pi = 1 + i$ ve $\eta = 3 + 2i$ ile $K = \mathbb{Q}_2(i)$ olsun.

1. $5$, $i$, $\eta$ ve $\pi$'nin $K^\times/K^{\times 2}$ vektör uzayının bir tabanı olduğunu gösterin. İpucu: $K$'den $\mathbb{Q}_2$'ye norm, kareleri karelere götürür.
2. Bütün $a, b$ için $(5, b) = (-1)^{v_K(b)}$ ve $(a, a) = 1$ olduğunu gösterin.
3. $(i, \pi)$ ve $(i\pi, \eta)$'yı bulmak için $\pi = 1 - i^3$ ve $\eta = 1 - i\pi^3$ eşitliklerini kullanın. Sembolün taban için tablosunu bulun.
:::

::: exercise exr:lqfm-nine-variables {level=3}
Chevalley ve Warning'in bir teoremi [@serre1973, Bölüm I] şunu söyler: $\mathbb{F}_q$ üzerinde $n$ değişkenli, sabit terimi olmayan $f_1, \dots, f_r$ polinomlarının, $\sum \deg f_i < n$ ise $0$'dan farklı ortak bir sıfırı vardır. $Q_1$ ve $Q_2$, $K = \mathbb{F}_q((t))$ üzerinde $9$ değişkenli kuadratik formlar olsun. Aşikâr olmayan ortak bir sıfırları olduğunu gösterin. İpucu: önce katsayılar $t$'nin polinomları olsun ve koordinatları, derecesi $m$'den küçük polinomlar olan bir sıfır arayın.
:::

::: exercise exr:lqfm-class-count {level=3}
$K$, $\mathbb{Q}_2$'nin derecesi $d$ olan bir genişlemesi olsun. Her $n \geq 1$ için $K$ üzerinde rankı $n$ olan kuadratik formların sınıflarının sayısını ve rankı $n \geq 1$ olan bütün anizotrop sınıfların sayısını bulun.
:::

::: exercise exr:lqfm-other-convention {level=3}
$\tilde\varepsilon(\langle a_1, \dots, a_n \rangle) = \prod_{i \leq j}(a_i, a_j)$ olsun. $\tilde\varepsilon(Q) = \varepsilon(Q) \cdot (-1, d(Q))$ olduğunu gösterin. @eq:lqfm-hasse-sum eşitliğini ve $n = 2, 3, 4$ için @thm:lqfm-isotropy teoreminin koşullarını $\tilde\varepsilon$ ile yazın.
:::

::: exercise exr:lqfm-even-clifford {level=4 source=lam2005}
$K$, karakteristiği $2$ olmayan bir cisim, $Q$ ve $Q'$, rankı $3$ ve diskriminantı $1$ olan formlar olsun. Ancak ve ancak Clifford cebirlerinin $\operatorname{Cl}^0(Q)$ ve $\operatorname{Cl}^0(Q')$ çift kısımları izomorfsa $Q \cong Q'$ olduğunu gösterin (@exr:talg-even-clifford).
:::

::: exercise exr:lqfm-compute-random {level=2 compute=true}
Elemanları $-1000$'den $1000$'e kadar, $0$ dışında, rastgele tam sayılar olan $1000$ tane $\langle a, b, c \rangle$ formu seçin. Her formun $\mathbb{Q}_2$ üzerindeki sınıfını bulun ve her sınıfın kaç kez ortaya çıktığını sayın. Formlardan kaçı izotroptur? Beklediğiniz payları açıklayın.
:::

::: exercise exr:lqfm-lean-three-squares {level=2 lean=true}
$\langle 1, 1, 1 \rangle$'in $\mathbb{Q}_2$ üzerinde aşikâr olmayan hiçbir sıfırı olmadığını Lean'de ispatlayın. Mutlak değeri en büyük olan koordinata bölün ve `PadicInt.toZModPow 2` dönüşümüyle $4$ modülündeki kalanlara bakın.

```lean
import Mathlib.NumberTheory.Padics.RingHoms

example (x y z : ℚ_[2]) (h : x ^ 2 + y ^ 2 + z ^ 2 = 0) :
    x = 0 ∧ y = 0 ∧ z = 0 := by
  sorry
```
:::

::: lean exr:lqfm-lean-three-squares
:::

## Konuşalım

- Üç kişi $\langle 1, 2, 5, 10 \rangle$'un $\mathbb{Q}_5$ üzerinde bir sıfırı olup olmadığına karar veriyor. Biri denklikleri, biri $d$ ve $\varepsilon$'u, biri de kuaterniyonları kullanıyor. Her biri ne yazar? $\mathbb{Q}_2$ için de kim cevap verebilir?
- Sonlu bir cisim üzerinde tek bir sayı ve rank, bir formun sınıfını belirler. $\mathbb{Q}_p$ üzerinde iki sayı, $\mathbb{R}$ üzerinde ise imza gerekir. $\mathbb{Q}$ üzerinde ne beklerdiniz?
- @fig:lqfm-table içinde $\mathbb{Q}_2$ için $5$'in satırına ve @fig:lqfm-norms içinde $\mathbb{Q}_2(\sqrt5)$'in doğrusuna bakın. İkisi de cismin hangi özelliğini gösterir?
- Bir arkadaşınız $x_1^2 + x_2^2 + x_3^2 \equiv 0 \pmod{2^{20}}$ olan bir $x$ buluyor ve formun $\mathbb{Q}_2$ üzerinde izotrop olduğunu söylüyor. Hangi soruyu sorarsınız?
- *Öğretin.* $x^2 + y^2 = 3z^2$'nin $\mathbb{Q}_2$ ve $\mathbb{Q}_3$ üzerinde neden hiçbir sıfırı olmadığını beş dakikada, önce denkliklerle, sonra sembolle açıklayın. Dinleyiciniz $x^2 + y^2 = 7z^2$'yi yapsın.
- Proje: programı, @exr:lqfm-gaussian alıştırmasının tablosuyla $\mathbb{Q}_2(i)$ cismine genişletin. Bir sayının bu tabandaki üslerini sonlu sayıda basamaktan nasıl bulursunuz?
