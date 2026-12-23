---
title: "Bir uzayı bir noktada ters yüz etmek"
source: content/G8-riemannian-geometry/11-symmetric-spaces/01-rsym-opening.md
source_hash: "1b71820e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$'de $s_p(x) = 2p - x$ dönüşümü, $p$'yi koruyan ve oradaki türevi $-1$ olan bir izometridir. Öbür model uzayların da böyle dönüşümleri vardır:
$$ s_p(x) = 2 \langle x, p \rangle p - x \ \text{ şunun üzerinde: } S^n , \qquad s_p(x) = -2 \langle x, p \rangle_L \, p - x \ \text{ şunun üzerinde: } \mathbb{H}^n . $$ {#eq:rsym-models}
Burada $\mathbb{H}^n$, $\langle x, x \rangle_L = -1$ hiperboloididir. İki dönüşüm de doğrusaldır ve formu, $p$ noktasını ve modeli korur. $p$'ye ortogonal olan vektörler üzerinde $-1$'dirler. @fig:rsym-opening (c) içindeki diskte merkezdeki simetri $z \mapsto -z$'dir.

Sıradaki uzay bütün bölüm boyunca bize eşlik eder.

::: example ex:rsym-inverse (Pozitif tanımlı matrisler)
$\mathcal{P}_n$, pozitif tanımlı simetrik $n \times n$ matrislerin kümesi olsun. Simetrik matrislerin $\operatorname{Sym}(n)$ vektör uzayında açıktır. Demek ki $A \in \mathcal{P}_n$'deki bir teğet vektör bir $V \in \operatorname{Sym}(n)$ matrisidir. Onu
$$ |V|_A^2 = \operatorname{tr} \big( (A^{-1} V)^2 \big) = \operatorname{tr} \big( (A^{-1/2} V A^{-1/2})^2 \big) , $$
ile ölçün; bu, $V \ne 0$ için pozitiftir. $n = 1$ için bu, $(0, \infty)$'un $\frac{dx^2}{x^2}$ metriğidir ve $x$'ten $y$'ye uzaklık $|\log \frac{y}{x}|$'tir.

$S(A) = A^{-1}$ dönüşümü $\mathcal{P}_n$'yi kendisine götürür. Tek bir sabit noktası vardır: $A^2 = 1$ ve $A > 0$, $A = 1$ verir. $A$'daki türevi $dS_A(V) = -A^{-1} V A^{-1}$'dir ve $|dS_A(V)|_{A^{-1}}^2 = \operatorname{tr} \big( (V A^{-1})^2 \big) = |V|_A^2$'dir. Demek ki $S$ bir izometridir ve $1$ noktasındaki türevi $V \mapsto -V$'dir. $x \mapsto \frac{1}{x}$ dönüşümünün $(0, \infty)$ üzerinde yaptığı gibi, matrisin tersini almak bu uzayı $1$'de ters çevirir.
:::

Koşul ne kadar güçlüdür? Bir yüzeyin, noktalarının her birinde türevi $-1$ olan bir izometrisi olsun. $m$, $x$'ten $y$'ye bir en kısa jeodeziğin orta noktası ise $m$'deki izometri $x$ ile $y$'nin yerini değiştirir. Demek ki Gauss eğriliği $x$'te ve $y$'de aynıdır. Bu türden bir yüzeyin eğriliği sabittir.

Daha yüksek boyutlarda aynı akıl yürütme bütün noktaların birbirine benzediğini gösterir, ama bütün düzlemlerin birbirine benzediğini göstermez. $\mathcal{P}_n$ uzayında bazı düzlemler için $K = 0$, başka düzlemler için $K < 0$'dır.

Bölüm üç soruyu yanıtlar. Metriğin hangi yerel özelliği simetriye karşılık gelir (Kısım 11.3)? Hangi cebir verileri böyle uzayların hepsini betimler (Kısım 11.4-11.6)? Bu, matrislerle hesap yapmak için ne verir (Kısım 11.7-11.9)?

::: check chk:rsym-opening
1. @eq:rsym-models içindeki, $S^n$ üzerindeki $s_p$'nin iç çarpımı koruduğunu doğrulayın. Sabit noktaları nelerdir?
2. $\mathbb{R}^3$'teki yuvarlak bir silindirin her noktasında, türevi $-1$ olan bir izometri var mıdır?
3. $\mathcal{P}_n$'nin, sabit noktası $4 \cdot 1$ ve oradaki türevi $-1$ olan bir izometrisini bulun.
:::
