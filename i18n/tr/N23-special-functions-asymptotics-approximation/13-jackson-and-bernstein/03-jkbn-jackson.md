---
title: Doğrudan teoremler
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/03-jkbn-jackson.md
source_hash: "46118dcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Trigonometrik yaklaşım

$\mathcal{T}_n$, derecesi en çok $n$ olan gerçek [[trigonometric-polynomial|trigonometrik polinomların]] uzayı olsun. İçindeki bir fonksiyon $a_0 + \sum_{k=1}^n (a_k \cos kt + b_k \sin kt)$ biçimindedir. 0 değilse $[0, 2\pi)$ içinde, katlılıklarıyla sayıldığında, en çok $2n$ sıfırı vardır, çünkü onun $e^{int}$ katı, $e^{it}$'ye göre derecesi en çok $2n$ olan bir polinomdur. Periyodu $2\pi$ olan sürekli bir $f$ fonksiyonu için şöyle olsun:
$$ E_n^*(f) = \min_{T \in \mathcal{T}_n} \lVert f - T \rVert . $$
Minimum, @prop:chba-existence gereğince vardır. Bu kısımda, $f'$ yalnızca hemen her yerde varsa $\lVert f' \rVert$, $|f'|$'nün esas supremumudur.

$|f'| \le 1$ ise $f$'ye ne kadar iyi yaklaşabiliriz? Eğimi $\pm 1$ olan bir dalga yükselmek ve alçalmak zorundadır. Bunu bir periyotta $n + 1$ kez yaparsa, @fig:jkbn-favard içinde görüldüğü gibi, $n$. dereceden bir polinom onu izleyemez. Teorem, en kötü durumun bu olduğunu söyler.

::: figure fig:jkbn-favard {fig=n23-jkbn-favard width=0.85}
$[0, 2\pi]$ üzerinde, eğimi $\pm 1$ ve periyodu $\frac{2\pi}{3}$ olan üçgen dalga. $[0, 2\pi)$'nin işaretli 6 noktasında dönüşümlü işaretlerle $\pm \frac\pi6$ değerlerini alır. Demek ki 0, $\mathcal{T}_2$ içinde bir en iyi yaklaşımdır ve $E_2^* = \frac\pi6$'dır.
:::

::: theorem thm:jkbn-favard (Favard eşitsizliği) {lean="none: Mathlib has no such inequality; the proof comes with the Lean file of the volume"}
$f$, periyodu $2\pi$ olan, türevi sınırlı, mutlak sürekli bir fonksiyon ve $n \ge 0$ olsun.

1. $E_n^*(f) \le \dfrac{\pi}{2(n+1)} \, \lVert f' \rVert$.
2. Her $T \in \mathcal{T}_n$ için $E_n^*(f) \le \dfrac{\pi}{2(n+1)} \, \lVert f' - T \rVert$'dir. $f'$ sürekliyse
   $$ E_n^*(f) \le \frac{\pi}{2 (n + 1)} \, E_n^*(f') . $$ {#eq:jkbn-favard-step}
3. Periyodu $\frac{2\pi}{n+1}$ ve eğimi $\pm 1$ olan üçgen dalga için 1. maddede eşitlik geçerlidir.
:::

Buna **Favard eşitsizliği** (Favard's inequality) denir. Bunun, Bölüm 8'deki ortogonal polinomlar üzerine Favard teoremiyle hiçbir ilgisi yoktur.

*İspatın planı.*

1. $f$'yi, ortalaması artı $f'$'nün sabit bir $B$ çekirdeğiyle evrişimi olarak yazarız.
2. $B$'nin yerine bir $\tau \in \mathcal{T}_n$ polinomu koyarız. Sonuç $\mathcal{T}_n$'de bir polinomdur ve hata en çok $\frac1\pi \lVert f' \rVert \int |B - \tau|$'dur.
3. $\tau$'yu interpolasyonla, $B - \tau$ ancak ve ancak $\sin (n+1) t$'nin işaret değiştirdiği yerlerde işaret değiştirecek biçimde seçeriz.
4. O zaman $|B - \tau|$'nun integrali $\tau$ olmadan hesaplanabilir.

## Çekirdek

$B$'nin periyodu $2\pi$ olsun; $0 < t < 2\pi$ için $B(t) = \frac{\pi - t}{2}$ ve $B(0) = 0$ olsun. Bu, $\sum_{k \ge 1} \frac{\sin kt}{k}$ serisinin toplamıdır, ama ispat seriyi kullanmaz.

::: lemma lem:jkbn-kernel (Ortalama anlamında çekirdek) {lean="none: Mathlib has no such lemma; it comes with the Lean file of the volume"}
$n \ge 0$ ve $N = n + 1$ olsun. Şunu sağlayan bir $\tau \in \mathcal{T}_n$ vardır:
$$ \int_0^{2\pi} |B(t) - \tau(t)| \, dt = \frac{\pi^2}{2N} . $$
:::

::: proof
*$\mathcal{T}_n$'nin görmediği bir fonksiyon.* $s(t) = \operatorname{sgn} \sin Nt$ olsun. O zaman $s(t + \frac\pi N) = -s(t)$'dir. Demek ki $|k| \le n$ için $I = \int_0^{2\pi} s(t) e^{ikt} \, dt$ sayısı $I = -e^{ik\pi/N} I$'yı sağlar. $|k| < N$ olduğundan çarpan 1 değildir ve $I = 0$'dır. Demek ki her $T \in \mathcal{T}_n$ için $\int s \, T = 0$'dır.

*$B$ ile integral.* $s$ işareti $(\frac{2j\pi}{N}, \frac{(2j+1)\pi}{N})$ üzerinde $1$, aynı uzunluktaki sonraki aralıkta $-1$'dir. Orada $B$, $\frac{\pi}{2N}$ kadar küçüktür. $0 \le j < N$ üzerinden toplarız:
$$ \int_0^{2\pi} B(t) \, s(t) \, dt = N \cdot \frac{\pi}{2N} \cdot \frac{\pi}{N} = \frac{\pi^2}{2N} . $$

*$\tau$'nun seçimi.* $1 \le j \le n$ için $\frac{j\pi}{N}$'de $\tau = B$ olan bir $\tau(t) = \sum_{k=1}^n b_k \sin kt$ arıyoruz. $\tau(t) / \sin t$ bölümü, $\cos t$'ye göre derecesi en çok $n - 1$ olan herhangi bir polinom olabilir. Demek ki bu, $n$ farklı $\cos \frac{j\pi}{N}$ noktasında bir interpolasyondur ve $\tau$ vardır. $n = 0$ için $\tau = 0$ alırız.

*İşaretler.* $(0, 2\pi)$ üzerinde $g = B - \tau$ olsun. $g(2\pi - t) = -g(t)$ olduğundan $g$ fonksiyonu, $1 \le j \le 2n + 1$ olan $2n + 1$ tane $\frac{j\pi}{N}$ noktasında 0'dır. $g$'nin başka bir sıfırı olduğunu ya da bu sıfırlardan en az birinin basit olmadığını varsayalım. O zaman Rolle teoremi gereğince $g'$'nün $(0, 2\pi)$ içinde en az $2n + 1$ sıfırı vardır. Ama $g' = -\frac12 - \tau'$, $\mathcal{T}_n$ içindedir ve ortalaması $-\frac12$'dir. Demek ki 0 değildir ve en çok $2n$ sıfırı vardır; bu bir çelişkidir.

Demek ki $g$ ancak ve ancak $s$'nin işaret değiştirdiği yerlerde işaret değiştirir ve $(0, 2\pi)$'nin tamamında aynı işaretle $|g| = \pm g s$'dir. Bu nedenle $\int |g| = \big| \int g s \big| = \big| \int B s \big| = \frac{\pi^2}{2N}$'dir.
:::

@fig:jkbn-kernel, $B$ ve $\tau$'yu gösteriyor. @thm:chba-duality teoreminin diliyle $\tau$, $B$'ye ortalama anlamında bir en iyi yaklaşımdır. İspat buna ihtiyaç duymaz.

::: figure fig:jkbn-kernel {fig=n23-jkbn-kernel width=1}
(a) $B(t) = \frac{\pi - t}{2}$ çekirdeği (ince) ve $n = 2$ için lemmadaki $\tau(t) = 0.9069 \sin t + 0.3023 \sin 2t$ polinomu (kalın). (b) $B - \tau$ farkı, işaretli $\frac{j\pi}{3}$ noktalarında ve sıçramada işaret değiştirir. Boyalı alan $\frac{\pi^2}{6} = 1.6449$'dur.
:::

::: proof (of @thm:jkbn-favard)
*Gösterim.* $t \mapsto f(x - t)$ fonksiyonu mutlak süreklidir ve türevi $-f'(x - t)$'dir. $B' = -\frac12$ olan $(0, 2\pi)$ üzerinde kısmi integrasyon yaparız. Sınır terimleri $\frac\pi2 f(x) + \frac\pi2 f(x)$ verir. Demek ki
$$ \frac1\pi \int_0^{2\pi} f'(x - t) \, B(t) \, dt = f(x) - \frac{1}{2\pi} \int_0^{2\pi} f(t) \, dt . $$

*Madde 1 ve 2.* $T \in \mathcal{T}_n$ olsun ve $\tau$'yu @lem:jkbn-kernel lemmasından alın. $f'(x - t) B(t)$'yi üç terime ayırırız:
$$ (f' - T)(x - t) \, (B - \tau)(t) \; + \; (f' - T)(x - t) \, \tau(t) \; + \; T(x - t) \, B(t) . $$
İntegrallenebilir bir fonksiyonun $\mathcal{T}_n$'nin bir fonksiyonuyla evrişimi $\mathcal{T}_n$ içindedir, çünkü $\sin k(x - t)$ ve $\cos k(x - t)$, $\sin kx$ ile $\cos kx$'in doğrusal bileşimleridir. Demek ki son iki terim ve $f$'nin ortalaması $\mathcal{T}_n$'nin bir fonksiyonunu verir. Birinci terim hatadır. En çok şudur:
$$ \frac1\pi \, \lVert f' - T \rVert \int_0^{2\pi} |B - \tau| = \frac{\pi}{2(n+1)} \, \lVert f' - T \rVert . $$
Madde 1, $T = 0$ durumudur. Madde 2'de $f'$ için en iyi $T$'yi alırız.

*Madde 3.* Dalganın yüksekliği $\frac{\pi}{2(n+1)}$'dir, çünkü $-\frac{\pi}{2(n+1)}$'den başlayarak $\frac{\pi}{n+1}$ uzunluğu boyunca 1 eğimiyle yükselir. Ekstrem değerlerini $[0, 2\pi)$'nin $2n + 2$ noktasında dönüşümlü işaretlerle alır. @prop:chba-lower-bound gereğince $\mathcal{T}_n$'ye uzaklığı en az $\frac{\pi}{2(n+1)}$'dir.
:::

::: pitfall pit:jkbn-integrate (En iyi polinomun integralini almayın)
@eq:jkbn-favard-step eşitsizliğini şöyle ispatlamak çekicidir: $f'$ için en iyi $T$'yi alın ve integralini hesaplayın. Ama $T$'nin bir $c \ne 0$ sabit terimi olabilir ve $c$'nin integrali $ct$'dir; bunun periyodu yoktur. Yukarıdaki ispat $T$'nin integralini hiçbir zaman almaz.
:::

::: example ex:jkbn-abs-periodic ($|t|$ fonksiyonu)
$[-\pi, \pi]$ üzerinde, $2\pi$ periyoduyla $f(t) = |t|$ olsun. Burada $\lVert f' \rVert = 1$'dir. En iyi hataları, çember üzerinde aynı biçimde kullanılan @alg:chba-exchange değişim yöntemiyle hesapladık.

| $n$ | $1$ | $3$ | $5$ | $10$ |
| --- | --- | --- | --- | --- |
| $E_n^*(f)$ | $0.190746$ | $0.086089$ | $0.054209$ | $0.030794$ |
| $\frac{\pi}{2(n+1)}$ | $0.785398$ | $0.392699$ | $0.261799$ | $0.142800$ |

İki satır da $\frac1n$ gibi azalır. Sınır, hatanın 4 ile 5 katı arasındadır, çünkü üçgen dalga için de geçerli olmak zorundadır ve o dalga $n$ ile değişir.
:::

## Jackson teoremi

Türevi olmayan bir fonksiyon için önce bir Steklov ortalaması alırız.

::: theorem thm:jkbn-jackson (Jackson teoremi) {lean="none: Mathlib has no rate of approximation; the proof comes with the Lean file of the volume"}
$f$, periyodu $2\pi$ olan sürekli bir fonksiyon ve $n \ge 0$ olsun. O zaman
$$ E_n^*(f) \le 2 \, \omega \Big( f, \frac{\pi}{2(n+1)} \Big) . $$
:::

::: proof
$h = \frac{\pi}{2(n+1)}$ olsun. @lem:jkbn-steklov ve @thm:jkbn-favard gereğince
$$ E_n^*(f) \le \lVert f - f_h \rVert + E_n^*(f_h) \le \omega \Big( f, \frac h2 \Big) + h \cdot \frac{\omega(f, h)}{h} \le 2 \, \omega(f, h) . $$
:::

Buna **Jackson teoremi** (Jackson's theorem) denir. Jackson başka bir yaklaşım yöntemi kullandı [@jackson1912]. Bernstein polinomları $\omega(f, n^{-1/2})$'yi, en iyi polinomlar ise sabit bir çarpan farkıyla $\omega(f, \frac1n)$'yi verir.

Bir aralıkta, [[chebyshev-polynomial|Chebyshev polinomlarında]] olduğu gibi, $x = \cos \theta$ kullanırız. $E_n(f)$, Bölüm 12'deki gibi, $f$'nin $[-1, 1]$ üzerinde $\mathcal{P}_n$'ye uzaklığı olsun.

::: corollary cor:jkbn-jackson-interval (Bir aralık üzerinde Jackson teoremi) {lean="none: Mathlib has no rate of approximation; the proof comes with the Lean file of the volume"}
$f \in C[-1, 1]$ ve $g(\theta) = f(\cos \theta)$ olsun ve $n \ge 0$ olsun.

1. $E_n(f) = E_n^*(g)$.
2. $E_n(f) \le 2 \, \omega \big( f, \frac{\pi}{2(n+1)} \big)$.
3. $f$ mutlak sürekli ve türevi sınırlı ise $E_n(f) \le \frac{\pi}{2(n+1)} \, \lVert f' \rVert$'dür.
:::

::: proof
1. $p \in \mathcal{P}_n$ ise $p(\cos \theta)$, $\mathcal{T}_n$ içindedir, dolayısıyla $E_n^*(g) \le E_n(f)$'dir. Tersine $T \in \mathcal{T}_n$, $g$'ye bir en iyi yaklaşım olsun. $g$ çift fonksiyon olduğundan $T(-\theta)$ da bir en iyi yaklaşımdır ve $\frac12 (T(\theta) + T(-\theta))$ da öyledir. Bu fonksiyonda yalnızca kosinüsler vardır, dolayısıyla bir $p \in \mathcal{P}_n$ ile $p(\cos \theta)$'dır. Demek ki $E_n(f) \le E_n^*(g)$'dir.
2. $|\cos \theta - \cos \theta'| \le |\theta - \theta'|$ olduğundan $\omega(g, \delta) \le \omega(f, \delta)$'dır. Şimdi $g$ için @thm:jkbn-jackson sınırı verir.
3. Burada $f$, sabiti $\lVert f' \rVert$ olan bir Lipschitz fonksiyonudur. Demek ki $g$ de aynı sabitle bir Lipschitz fonksiyonudur; $g$ mutlak süreklidir ve $\lVert g' \rVert \le \lVert f' \rVert$'dür. $g$ için @thm:jkbn-favard teoreminin 1. maddesini kullanırız.
:::

::: check chk:jkbn-jackson
1. Favard eşitsizliğinin ispatında $B$ çekirdeği $f$'nin hangi parçasını görmez?
2. Çember üzerinde $|f(x) - f(y)| \le |x - y|^{1/2}$ olsun. Jackson teoremi hangi hızı verir?
3. @thm:jkbn-favard teoreminin 1. maddesinde neden $\frac{\pi}{2(n+1)}$'den daha iyi bir sabit yoktur?
:::
