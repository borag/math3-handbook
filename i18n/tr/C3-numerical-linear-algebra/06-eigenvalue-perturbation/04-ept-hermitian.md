---
title: Hermitsel matrisler
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/04-ept-hermitian.md
source_hash: "eeab6a95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[self-adjoint-operator|Hermitsel]] matrisler için sınırlar keskindir. Özdeğerleri A2'deki gibi sıralayın: $\lambda_1(A) \ge \lambda_2(A) \ge \dots \ge \lambda_n(A)$.

## Weyl teoremi

Courant-Fischer teoreminin (@thm:man-courant-fischer) bir sonucu olan Weyl teoremi (@cor:man-weyl), Hermitsel $A$ ve $E$ için şunu söyler:
$$ \lvert \lambda_k(A + E) - \lambda_k(A) \rvert \le \lVert E \rVert \quad \text{şu değerlerin her biri için: } k . $$ {#eq:ept-weyl}
Bu, $\kappa(V) = 1$ olduğunda Bauer-Fike sınırıdır ve ayrıca eşleşmenin sıralı düzene göre olduğunu ekler (@fig:ept-weyl).

::: figure fig:ept-weyl {fig=c3-ept-weyl width=0.9}
Simetrik bir $A$ matrisinin 1, 2.2, 3, 4.5, 6 ve 7 özdeğerleri (üstte) ve $\lVert E \rVert = 0.3$ olan rastgele bir simetrik $E$ için $A + E$ matrisinin özdeğerleri (altta). Weyl aralıkları $\lambda_k(A) \pm 0.3$ gri çubuklarla gösterilmiştir. En büyük kayma $0.21$'dir. Kaymaların karelerinin toplamının karekökü $0.27$'dir ve $\lVert E \rVert_F = 0.49$ değerinin altındadır.
:::

## Hoffman-Wielandt teoremi

$E$ Frobenius normunda büyük olmadıkça, kaymaların hepsi $\lVert E \rVert$ kadar büyük olamaz.

::: theorem thm:ept-hoffman-wielandt (Hoffman ve Wielandt) {lean="none: the proof pairs the eigenvalues in decreasing order through doubly stochastic matrices, and Mathlib has no such bound for the eigenvalues of Hermitian matrices"}
$A$ ve $A + E$ Hermitsel olsun. O zaman
$$ \sum_{k = 1}^{n} \bigl( \lambda_k(A + E) - \lambda_k(A) \bigr)^{2} \le \lVert E \rVert_F^{2} . $$ {#eq:ept-hw}
:::

Elemanları negatif olmayan ve her satır ile sütununun toplamı 1 olan gerçek matrise çift stokastik matris denir. İspat Birkhoff teoremini kullanır: her çift stokastik matris, [[permutation-matrix|permütasyon matrislerinin]] bir dışbükey bileşimidir [@birkhoff1946].

::: proof
$\lambda_i = \lambda_i(A)$ ve $\mu_j = \lambda_j(A + E)$ yazalım. $A = U \Lambda U^{*}$ ve $A + E = V M V^{*}$ biçiminde köşegenleştirelim; $U$, $V$ üniterdir. $W = U^{*} V$ olsun, bu da üniterdir. Frobenius normu üniter değişmez olduğundan,
$$ \lVert E \rVert_F^{2} = \lVert U^{*} (V M V^{*} - U \Lambda U^{*}) V \rVert_F^{2} = \lVert W M - \Lambda W \rVert_F^{2} = \sum_{i, j} \lvert w_{ij} \rvert^{2} (\mu_j - \lambda_i)^{2} . $$
$S = (\lvert w_{ij} \rvert^{2})$ matrisi çift stokastiktir ve sağ taraf doğrusal bir $f(S)$ fonksiyonudur. Birkhoff teoremi gereğince, permütasyon matrisleri $P$ üzerinde $f(S) \ge \min f(P)$ olur. $(i, \pi(i))$ konumlarında birler olan matris $f = \sum_i (\mu_{\pi(i)} - \lambda_i)^{2}$ verir. Dolayısıyla
$$ \lVert E \rVert_F^{2} \ge \min_\pi \sum_i (\mu_{\pi(i)} - \lambda_i)^{2} = \sum_i \mu_i^{2} + \sum_i \lambda_i^{2} - 2 \max_\pi \sum_i \lambda_i \mu_{\pi(i)} . $$
Geriye, birim permütasyonun $\sum_i \lambda_i \mu_{\pi(i)}$ toplamını en büyük yaptığını görmek kalır. $i < j$ iken $\pi(i) > \pi(j)$ ise, iki değerin yerini değiştirmek toplamı $(\lambda_i - \lambda_j)(\mu_{\pi(j)} - \mu_{\pi(i)}) \ge 0$ kadar değiştirir. Tekrarlanan yer değiştirmeler, toplamı azaltmadan birim permütasyona ulaşır.
:::

Aynı ispat, $\lvert \mu_j - \lambda_i \rvert^{2}$ ve en iyi permütasyonla, normal $A$ ve $A + E$ için özgün teoremi verir [@hoffman1953]. Normal olmayan matrisler için teorem geçersizdir (@exr:ept-nonnormal).

Aynı ispat Mirsky teoreminin (@thm:svdc-mirsky) Frobenius durumunu da verir. @prop:svdc-jordan-wielandt içindeki $J(A)$ matrisinin özdeğerleri $\pm \sigma_i(A)$ ve sıfırlardır ve $\lVert J(E) \rVert_F^{2} = 2 \lVert E \rVert_F^{2}$ olur.

## Artık sınırları

Uygulamada $\lVert x \rVert = 1$ olan yaklaşık bir $(\theta, x)$ özçiftini ve onun $r = A x - \theta x$ artığını biliriz. Verilen bir $x$ için en iyi $\theta$, [[rayleigh-quotient|Rayleigh bölümü]] $\theta = x^{*} A x$ olur ve bu, $r$'yi $x$'e ortogonal yapar.

::: proposition prop:ept-residual (Artık sınırı) {lean="none: the proof expands x in a unitary eigenbasis of a normal matrix and uses the 2-norm of the resolvent, and Mathlib has no such residual bound"}
$A$ normal, $\lVert x \rVert = 1$, $\theta \in \mathbb{C}$ ve $r = A x - \theta x$ olsun. O zaman $A$'nın $\lvert \lambda - \theta \rvert \le \lVert r \rVert$ koşulunu sağlayan bir $\lambda$ özdeğeri vardır.
:::

::: proof
$E = -r x^{*}$ matrisinin normu $\lVert r \rVert$'dir ve $(A + E) x = \theta x$ olur. Bauer-Fike teoremini $\kappa(V) = 1$ ile uygulayın.
:::

Normal olmayan bir matris için yakın matris yine vardır, ama onun özdeğeri $A$'nın özdeğerlerinden uzak olabilir (@exr:ept-nonnormal). Hermitsel bir matris için sınır, $\lVert r \rVert^{2}$ bölü bir boşluk biçimine iyileşir.

::: proposition prop:ept-kato-temple (Kato ve Temple) {lean="none: the bound needs the expansion of x in an eigenbasis of A together with the only eigenvalue in an interval, and Mathlib has no such residual bound for Hermitian matrices"}
$A$ Hermitsel, $\lVert x \rVert = 1$, $\theta = x^{*} A x$ ve $r = A x - \theta x$ olsun. $\alpha < \theta < \beta$ olsun ve $\lambda$, $A$'nın $(\alpha, \beta)$ aralığındaki tek özdeğeri olsun. O zaman
$$ \theta - \frac{\lVert r \rVert^{2}}{\beta - \theta} \le \lambda \le \theta + \frac{\lVert r \rVert^{2}}{\theta - \alpha} . $$ {#eq:ept-kato-temple}
:::

::: proof
$A$'nın her $\lambda_i$ özdeğeri ya $\lambda$'ya eşittir, ya en çok $\alpha$'dır, ya da en az $\beta$'dır. Bu yüzden $(\lambda_i - \lambda)(\lambda_i - \beta) \ge 0$ olur. Dolayısıyla $x^{*} (A - \lambda I)(A - \beta I) x \ge 0$. Bu, $(A - \lambda I) x = r + (\theta - \lambda) x$ ile $(A - \beta I) x = r + (\theta - \beta) x$ vektörlerinin iç çarpımıdır. $r^{*} x = 0$ olduğundan bu çarpım $\lVert r \rVert^{2} + (\theta - \lambda)(\theta - \beta)$ değerine eşittir. Böylece $(\theta - \lambda)(\beta - \theta) \le \lVert r \rVert^{2}$ olur, bu da soldaki eşitsizliktir. Sağdaki eşitsizlik, $(A - \lambda I)(A - \alpha I)$ ile aynı biçimde çıkar.
:::

Sınır keskindir: $A = \operatorname{diag}(1, 3)$ ve $x = (\cos \varphi, \sin \varphi)$ için, $\beta = 3$ iken @eq:ept-kato-temple eşitsizliğinin sol tarafı tam olarak 1'dir (@exr:ept-kato-temple-2x2). $\varphi = 0.1$ için $\theta - 1 = 0.0199$ hatası $\lVert r \rVert = 0.199$ yanında küçüktür ve Kato-Temple sınırı bunu görür. Bölüm 10, Ritz değerleri için artık sınırını kullanır (@prop:arn-residual).

::: check chk:ept-hermitian
1. $A = \operatorname{diag}(1, 2)$ olsun ve $E$'nin dört elemanı da $0.1$ olsun. @eq:ept-weyl ve @eq:ept-hw eşitsizliklerini kontrol edin.
2. $W$ üniter olduğunda $(\lvert w_{ij} \rvert^{2})$ matrisi neden çift stokastiktir?
3. Bir birim $x$ vektörü için $\theta = 2$ ve $\lVert r \rVert = 0.01$ olsun ve $A$'nın $(1, 3)$ aralığında başka özdeğeri olmasın. @prop:ept-kato-temple ne verir?
:::
