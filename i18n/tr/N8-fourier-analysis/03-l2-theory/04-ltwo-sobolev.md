---
title: "Çember üzerinde Sobolev uzayları"
source: content/N8-fourier-analysis/03-l2-theory/04-ltwo-sobolev.md
source_hash: "c36d6562"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:fser-derivative gereğince türev almak $\hat f(n)$'yi $i n$ ile çarpar. $f'$, $L^2(\mathbb{T})$ içindeyse Parseval özdeşliği gereğince $\sum n^2 |\hat f(n)|^2 < \infty$ olur. Türevleri, katsayıların taşıyabildiği ağırlığın büyümesiyle saymak, gerçek indisli bir uzaylar ailesi verir.

::: definition def:ltwo-sobolev (Çember üzerinde Sobolev uzayı)
$s \ge 0$ olsun. Şu koşulu sağlayan $f \in L^2(\mathbb{T})$ fonksiyonlarının $H^s(\mathbb{T})$ uzayına **çember üzerinde Sobolev uzayı** (Sobolev space on the circle) denir:
$$ \lVert f \rVert_{H^s}^2 = \sum_{n \in \mathbb{Z}} (1 + n^2)^s \, |\hat f(n)|^2 < \infty . $$
:::

::: lean def:ltwo-sobolev
:::

Demek ki $H^0(\mathbb{T}) = L^2(\mathbb{T})$ ve $t < s$ için $H^s(\mathbb{T}) \subseteq H^t(\mathbb{T})$ olur. @thm:ltwo-riesz-fischer gereğince $H^s(\mathbb{T})$, $((1 + n^2)^{s/2} \hat f(n))$ dizisi $\ell^2(\mathbb{Z})$ içinde olan $f$'lerin kümesidir ve bir Hilbert uzayıdır. $s$ bir tam sayı ise bu, $L^2$ içinde $s$ tane türevi olan fonksiyonların uzayıdır.

::: proposition prop:ltwo-sobolev-derivatives (Tam sayı mertebeli Sobolev uzayları) {lean="none: Mathlib has no Sobolev spaces on the circle and no characterization by absolutely continuous derivatives"}
$k \ge 1$ bir tam sayı ve $f \in L^2(\mathbb{T})$ olsun. $f$, ancak ve ancak şu koşulu sağlıyorsa $H^k(\mathbb{T})$ içindedir: $f$, bir $g \in C^{k-1}(\mathbb{T})$ fonksiyonuna hemen her yerde eşittir; burada $g^{(k-1)}$, $[-\pi, \pi]$ üzerinde mutlak süreklidir ve $g^{(k)} \in L^2(\mathbb{T})$'dir. O zaman şu olur:
$$ \lVert f \rVert_{H^k}^2 = \sum_{j=0}^{k} \binom{k}{j} \lVert g^{(j)} \rVert_2^2 . $$ {#eq:ltwo-sobolev-norm}
:::

::: proof
Önce $G$, $[-\pi, \pi]$ üzerinde $G(-\pi) = G(\pi)$ olan mutlak sürekli bir fonksiyon olsun. O zaman $G' \in L^1$, $G(\theta) = G(-\pi) + \int_{-\pi}^{\theta} G'$ (gerçek ve sanal kısımlara uygulanan @thm:ldiff-ftc) ve $\widehat{G'}(0) = 0$ olur. $n \ne 0$ için Fubini teoremi (@thm:fub-fubini) şunu verir:
$$ \hat G(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} G'(t) \int_{t}^{\pi} e^{-i n \theta} \, d\theta \, dt = \frac{1}{2\pi} \int_{-\pi}^{\pi} G'(t) \, \frac{e^{-i n t} - (-1)^n}{i n} \, dt = \frac{\widehat{G'}(n)}{i n} . $$
Demek ki @prop:fser-derivative önermesindeki gibi her $n$ için $\widehat{G'}(n) = i n \hat G(n)$ olur.

$g$ önermedeki gibiyse bunu $g^{(k-1)}, \dots, g$ fonksiyonlarına uygulayın. Bu, $j \le k$ için $\widehat{g^{(j)}}(n) = (i n)^j \hat f(n)$ verir. $(1 + n^2)^k = \sum_j \binom{k}{j} n^{2j}$ açılımını yazın ve her $g^{(j)}$'ye @eq:ltwo-parseval eşitliğini uygulayın. Bu, @eq:ltwo-sobolev-norm eşitliğini, dolayısıyla $f \in H^k(\mathbb{T})$ olduğunu verir.

Tersine, $f \in H^1(\mathbb{T})$ olsun. O zaman $\sum n^2 |\hat f(n)|^2 < \infty$ olur, dolayısıyla @thm:ltwo-riesz-fischer gereğince $\hat h(n) = i n \hat f(n)$ olan bir $h \in L^2(\mathbb{T})$ vardır ve $\hat h(0) = 0$'dır. $G(\theta) = \int_{-\pi}^{\theta} h$ olsun. Yine gerçek ve sanal kısımlar için kullanılan @thm:ldiff-ftc gereğince $G$ mutlak süreklidir, hemen her yerde $G' = h$ olur ve $G(\pi) = 2\pi \hat h(0) = 0 = G(-\pi)$'dir. Birinci adım gereğince $n \ne 0$ için $\hat G(n) = \hat f(n)$ olur. Demek ki $g = G + \hat f(0) - \hat G(0)$ fonksiyonunun katsayıları $f$'nin katsayılarıdır ve @thm:ltwo-parseval-fejer teoreminin 3. maddesi gereğince hemen her yerde $g = f$ olur. $k \ge 2$ için $h$, $H^{k-1}(\mathbb{T})$ içindedir; dolayısıyla $k$ üzerinden tümevarımla $h$, bir $\tilde h \in C^{k-2}(\mathbb{T})$ fonksiyonuna hemen her yerde eşittir; burada $\tilde h^{(k-2)}$ mutlak süreklidir ve $\tilde h^{(k-1)} \in L^2(\mathbb{T})$'dir. $h$ yerine $\tilde h$ koymak $G$'yi değiştirmez ve $\tilde h$ sürekli olduğundan şimdi @thm:ftc-first gereğince her yerde $G' = \tilde h$ olur. Demek ki $g' = \tilde h$ ile $g \in C^{k-1}(\mathbb{T})$ olur ve $g$, önermede istenen pürüzsüzlüğe sahiptir.
:::

Mertebe $\frac12$'den büyükken $H^s(\mathbb{T})$'nin fonksiyonları süreklidir.

::: theorem thm:ltwo-sobolev-embedding (Çember üzerinde Sobolev gömmesi) {lean="none: Mathlib has no Sobolev spaces on the circle"}
$s > \frac12$ ve $f \in H^s(\mathbb{T})$ olsun. O zaman şu olur:
$$ \sum_{n \in \mathbb{Z}} |\hat f(n)| \le C_s \lVert f \rVert_{H^s} , \qquad C_s^2 = \sum_{n \in \mathbb{Z}} \frac{1}{(1 + n^2)^s} < \infty . $$
Demek ki $S_N f$, sürekli bir $g$ fonksiyonuna mutlak ve düzgün yakınsar; burada hemen her yerde $g = f$ ve her $\theta$ için $|g(\theta)| \le C_s \lVert f \rVert_{H^s}$'dir.
:::

::: proof
$|\hat f(n)| = (1 + n^2)^{s/2} |\hat f(n)| \cdot (1 + n^2)^{-s/2}$ yazın ve diziler için Cauchy-Schwarz eşitsizliğini uygulayın. $n \ne 0$ için $(1 + n^2)^{-s} \le |n|^{-2s}$ ve $2s > 1$ olduğundan sabit sonludur. Gerisi @thm:fser-absolute-convergence ve $|g(\theta)| \le \sum |\hat f(n)|$ eşitsizliğidir.
:::

$s = 1$ için sabit, $C_1^2 = \sum_n \frac{1}{1 + n^2}$ ile verilir. Bölüm 7 bu toplamı hesaplar.

Her eşik katsayıların azalmasından okunabilir. Kare dalga için, tek sayı olan $n$'lerde $|\hat f(n)| = \frac{2}{\pi |n|}$'dir, dolayısıyla $(1 + n^2)^s |\hat f(n)|^2$ terimleri $n^{2s - 2}$ mertebesindedir. Seri, ancak ve ancak $2s - 2 < -1$ ise yakınsar, dolayısıyla kare dalga ancak ve ancak $s < \frac12$ ise $H^s(\mathbb{T})$ içindedir. $s = \frac12$'de terimler $\frac{4}{\pi^2 n}$ gibi davranır ve bu, ıraksak bir seridir. Kare dalga sıçradığından, @thm:ltwo-sobolev-embedding gereğince $s > \frac12$ olan hiçbir $H^s$ içinde olamaz.

Üçgen dalga için, tek sayı olan $n$'lerde $|\hat f(n)| = \frac{2}{\pi n^2}$'dir ve terimler $n^{2s - 4}$ mertebesindedir. Üçgen dalga ancak ve ancak $s < \frac32$ ise $H^s(\mathbb{T})$ içindedir. Türevi olan kare dalga $L^2$ içinde olduğundan $H^1(\mathbb{T})$ içindedir; bu türev sıçradığından $H^2(\mathbb{T})$ içinde değildir. $P_{1/2}$ Poisson çekirdeği için $\hat P_{1/2}(n) = 2^{-|n|}$'dir (@prop:fejr-poisson-good önermesinin 1. maddesi), dolayısıyla her $H^s(\mathbb{T})$ içindedir. @fig:ltwo-sobolev içindeki resim üç fonksiyonu gösteriyor.

::: figure fig:ltwo-sobolev {fig=n8-ltwo-sobolev width=0.95}
(a) $[-\pi, \pi]$ üzerinde kare dalga, üçgen dalga ve $P_{1/2}$ Poisson çekirdeği. (b) $n = 1, \dots, 41$ için, logaritmik ölçeklerde, bunların $|\hat f(n)|$ katsayıları. $-1$ ve $-2$ eğimleri $s < \frac12$ ve $s < \frac32$ eşiklerini verir. $P_{1/2}$'nin $2^{-n}$ katsayıları her kuvvetten daha hızlı azalır ve $P_{1/2}$ her $H^s(\mathbb{T})$ içindedir.
:::

Norm, $|n| \le N$'de kesilen katsayılardan hesaplanabilir.

::: algorithm alg:ltwo-sobolev (Katsayılardan Sobolev normu)
1. girdi: $|n| \le N$ için $c_n$ katsayıları, bir $s \ge 0$ mertebesi
2. $\big( \sum_{|n| \le N} (1 + n^2)^s |c_n|^2 \big)^{1/2}$ değerini döndürün
:::

```go file=examples/N8/parseval/parseval.go region=sobolev
sum := 0.0
for n := -N; n <= N; n++ {
    a := cmplx.Abs(c(n))
    sum += math.Pow(1+float64(n*n), s) * a * a
}
return math.Sqrt(sum)
```

Kare dalga ve $s = 0.4$ için kesilmiş norm, $N = 10^4$'ten $N = 10^5$'e $0.037$ büyür. Norm yakınsar, ama terimler $n^{-1.2}$ gibi azaldığından yavaş yakınsar.

::: check chk:ltwo-sobolev
1. $\lVert e_n \rVert_{H^s}$ normunu hesaplayın. Neden $\lVert f \rVert_{H^1} \le C \lVert f \rVert_2$ biçiminde bir sınır yoktur?
2. @thm:ltwo-sobolev-embedding üçgen dalgaya hangi $s$ değerleriyle uygulanabilir?
3. $\lVert \cos \theta \rVert_{H^2}$ normunu hesaplamak için @eq:ltwo-sobolev-norm eşitliğini kullanın ve sonucu @def:ltwo-sobolev ile kontrol edin.
:::
