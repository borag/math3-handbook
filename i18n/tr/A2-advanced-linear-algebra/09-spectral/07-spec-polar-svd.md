---
title: Bir operatörün kutupsal ayrışımı ve tekil değer ayrışımı
source: content/A2-advanced-linear-algebra/09-spectral/07-spec-polar-svd.md
source_hash: "c371d278"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her karmaşık sayının $z = e^{i\theta}|z|$ biçiminde bir kutupsal yazılışı vardır ve burada $|z| = \sqrt{\overline{z}z}$ olur. Birinci çarpanın modülü 1'dir, ikinci çarpan ise en az 0'dır. Operatörlerde üniter operatörler birim çemberin, pozitif operatörler de en az 0 olan sayıların yerini alır. Bu yüzden $T = U\sqrt{T^*T}$ bekleriz ve bu doğrudur.

## Kutupsal ayrışım

::: definition def:spec-polar (Kutupsal ayrışım)
Sonlu boyutlu bir iç çarpım uzayında bir $T$ operatörünün, $U$ üniter ve $P$ pozitif olmak üzere $T = UP$ biçimindeki çarpanlara ayrılışına $T$'nin bir **kutupsal ayrışım**ı (polar decomposition) denir.
:::

::: lean def:spec-polar
:::

::: theorem thm:spec-polar (Kutupsal ayrışım) {lean="none: Mathlib has no polar decomposition of an operator"}
Sonlu boyutlu bir karmaşık iç çarpım uzayı $V$ üzerindeki her $T$ operatörünün $T = U\sqrt{T^*T}$ biçiminde bir kutupsal ayrışımı vardır. Her $T = UP$ kutupsal ayrışımında $P$ çarpanı $\sqrt{T^*T}$'dir. $T$ tersinir ise $U$ da tektir.
:::

::: proof
$T^*T$ operatörü @thm:spec-square-root gereğince pozitiftir, bu yüzden $P = \sqrt{T^*T}$ vardır. Her $v$ için
$$ \lVert Pv \rVert^2 = \langle v, P^2v \rangle = \langle v, T^*Tv \rangle = \lVert Tv \rVert^2 . $$ {#eq:spec-polar-norm}
$S$'yi $\operatorname{range} P$ uzayından $\operatorname{range} T$ uzayına $S(Pv) = Tv$ ile tanımlayın. $Pv = Pw$ ise @eq:spec-polar-norm gereğince $\lVert T(v - w) \rVert = \lVert P(v - w) \rVert = 0$ olur, yani $Tv = Tw$ ve $S$ iyi tanımlıdır. $S$ doğrusaldır, örtendir ve @eq:spec-polar-norm gereğince uzunlukları korur. Böylece iki görüntü uzayının boyutu aynıdır, ortogonal tümleyenlerinin boyutu da aynıdır. $S'$, $(\operatorname{range} P)^\perp$ uzayının bir ortonormal tabanını $(\operatorname{range} T)^\perp$ uzayının bir ortonormal tabanına göndersin. $\operatorname{range} P$ üzerinde $U = S$, tümleyeni üzerinde $U = S'$ olsun. O zaman $U$, bir vektörün iki ortogonal parçasının her birinin uzunluğunu korur ve onları ortogonal vektörlere gönderir. Bu yüzden $U$ uzunlukları korur ve @thm:cip-unitary-equivalent gereğince üniterdir. Ayrıca her $v$ için $UPv = S(Pv) = Tv$ olur.

$U$ üniter, $P$ pozitif ve $T = UP$ ise $T^*T = PU^*UP = P^2$ olur. Yani $P$, $T^*T$'nin pozitif kareköküdür ve bu kök @thm:spec-square-root gereğince tektir. $T$ tersinir ise @eq:spec-polar-norm gereğince $P$ tersinirdir ve $U = TP^{-1}$ olur.
:::

Aynı ispat $\mathbb{R}$ üzerinde, $U$ ortogonal alınarak da çalışır. $T$ tersinir değilse $U$ çarpanı $(\operatorname{range} P)^\perp$ üzerinde serbesttir, bu yüzden tek değildir (@exr:spec-polar-unique).

::: example ex:spec-polar-shear (Bir kaymanın kutupsal ayrışımı)
$T = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ olsun. O zaman $T^{\mathsf T}T = \begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$ olur. $P = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & 3 \end{pmatrix}$ matrisinin pozitif olduğunu ve $P^2 = T^{\mathsf T}T$ sağladığını kontrol edebilirsiniz. Yani $P = \sqrt{T^{\mathsf T}T}$ ve
$$ U = TP^{-1} = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}\frac{1}{\sqrt2}\begin{pmatrix} 3 & -1 \\ -1 & 1 \end{pmatrix} = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix} . $$
Kayma, iki ortogonal doğru boyunca bir $P$ uzatması ve ardından $-45$ derecelik bir $U$ dönmesidir. $P$'nin özdeğerleri $\sqrt2 + 1$ ve $\sqrt2 - 1$'dir.
:::

@fig:spec-polar içindeki resim iki adımı gösterir.

::: figure fig:spec-polar {fig=a2-spec-polar width=0.95}
$T = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ kaymasının $T = UP$ kutupsal ayrışımı. Solda: $P$'nin ortonormal özvektörleri $e_1$ ve $e_2$ ile birim çember. Ortada: $P$, $e_1$'i $\sqrt2 + 1$ katına uzatır, $e_2$'yi $\sqrt2 - 1$ çarpanıyla kısaltır. Sağda: $U$ elipsi $-45$ derece döndürür ve sonuç, çemberin $T$ altındaki görüntüsüdür.
:::

## Tekil değer ayrışımı

Kutupsal ayrışım ile $P$ için spektral teorem birlikte, koordinatsız bir biçimde tekil değer ayrışımını verir.

::: corollary cor:spec-svd (Bir operatörün tekil değer ayrışımı) {lean="none: Mathlib has no singular value decomposition of an operator"}
$T$, boyutu $n$ olan karmaşık bir iç çarpım uzayı $V$ üzerinde bir operatör olsun. $V$'nin $e_1, \dots, e_n$ ve $f_1, \dots, f_n$ ortonormal tabanları ile $\sigma_1 \ge \dots \ge \sigma_n \ge 0$ sayıları vardır ve şu eşitlik sağlanır:
$$ Tv = \sigma_1\langle e_1, v \rangle f_1 + \dots + \sigma_n\langle e_n, v \rangle f_n \quad \text{her } v \text{ için, uzay: } V . $$
$\sigma_k$ sayıları $\sqrt{T^*T}$'nin özdeğerleridir ve $T$'nin [[singular-value|tekil değerleri]] olarak adlandırılır.
:::

::: proof
$T = UP$ ve $P = \sqrt{T^*T}$ olsun. @thm:spec-complex gereğince $P$'nin özvektörlerinden oluşan bir $e_1, \dots, e_n$ ortonormal tabanı vardır, $Pe_k = \sigma_ke_k$ ve @thm:spec-square-root gereğince $\sigma_k \ge 0$. Bunları $\sigma_1 \ge \dots \ge \sigma_n$ olacak biçimde sıralayın. $f_k = Ue_k$ alın. $U$ üniter olduğu için bu bir ortonormal tabandır. O zaman $v = \sum_k \langle e_k, v \rangle e_k$ ve $Tv = UPv = \sum_k \sigma_k\langle e_k, v \rangle f_k$ olur.
:::

Matrislerle: $V$'nin sütunları $e_k$, $W$'nin sütunları $f_k$ olsun ve $\Sigma = \operatorname{diag}(\sigma_1, \dots, \sigma_n)$ alın. O zaman $A = W\Sigma V^*$ olur ve bu, @thm:svd teoreminin karmaşık biçimidir. Tersine, tekil değer ayrışımı kutupsal çarpanları verir: $U = WV^*$ ve $P = V\Sigma V^*$. @ex:spec-polar-shear örneğinde kaymanın tekil değerleri $\sqrt2 + 1$ ve $\sqrt2 - 1$'dir.

## Üniter çarpanı hesaplamak

Higham, $T$ tersinir olduğunda $U$ için hızlı bir yöntem buldu [@higham1986]. $X_0 = T$ ile başlayın ve
$$ X_{k+1} = \tfrac12\left(X_k + X_k^{-*}\right) , $$ {#eq:spec-newton}
adımını tekrarlayın. Burada $X^{-*}$, $X^*$'ın tersidir. Yöntemin neden işe yaradığını görmek için $T = W\Sigma V^*$ yazın. $\Sigma_k$ köşegen ve pozitif olmak üzere $X_k = W\Sigma_kV^*$ ise $X_k^{-*} = W\Sigma_k^{-1}V^*$ olur, bu yüzden $X_{k+1} = W\Sigma_{k+1}V^*$ yine aynı biçimdedir. Her tekil değer $s \mapsto \frac12(s + 1/s)$ kuralını izler. Bu, $s^2 = 1$ denklemi için Newton yöntemidir ve her $s > 0$ için 1'e yakınsar. Böylece $X_k$, $WV^* = U$'ya yakınsar. Limitin yakınında doğru basamak sayısı her adımda yaklaşık iki katına çıkar.

::: algorithm alg:spec-polar-newton (Kutupsal ayrışım için Newton yinelemesi)
1. girdi: tersinir bir $n \times n$ $T$ matrisi ve bir $\varepsilon$ toleransı
2. $X \leftarrow T$
3. tekrarlayın:
4. | $Y \leftarrow \frac12(X + (X^{-1})^*)$
5. | $\lVert Y - X \rVert_F \le \varepsilon\lVert Y \rVert_F$ olunca durun
6. | $X \leftarrow Y$
7. $U \leftarrow Y$ ve $P \leftarrow U^*T$
8. $U$ ve $P$'yi döndürün
:::

Go paketi `polar`, $X$'in tersini kısmi pivotlamalı Gauss-Jordan yok etmesiyle bulur.

```go file=examples/A2/polar/polar.go region=newton
for done := false; !done; {
    if steps == maxSteps {
        return nil, nil, steps, ErrNoConvergence
    }
    y, err := Inverse(x)
    if err != nil {
        return nil, nil, steps, err
    }
    yh := cmat.ConjTranspose(y) // X^{-*}
    next := cmat.Zero(n, n)
    for i := range next {
        for j := range next[i] {
            next[i][j] = (x[i][j] + yh[i][j]) / 2
        }
    }
    done = cmat.Dist(next, x) <= tol*frobenius(next)
    x = next
    steps++
}
```

Testler @ex:spec-polar-shear örneğini, 20. mertebeye kadar rastgele matrisleri ve tekil bir matris için hatayı kontrol eder. @fig:spec-newton içindeki resim her adımdaki hatayı gösterir.

::: figure fig:spec-newton {fig=a2-spec-newton width=0.95}
Newton yinelemesi @eq:spec-newton için $\lVert X_k - U \rVert_F$ hatası, logaritmik ölçekte. Renkli: @ex:spec-polar-shear örneğindeki kayma. Siyah, kesikli: 6. mertebeden rastgele bir karmaşık matris. Gri: tekil değerleri 1'den $10^{-4}$'e kadar inen 6. mertebeden bir matris. İlk adım büyük tekil değeri $10^4/2$ yapar, sonraki adımlar onu yalnızca yarıya indirir, ta ki hızlı evre başlayana kadar.
:::

Gri eğrinin yavaş başlangıcının bir çaresi vardır. Higham, her adımdan önce $X_k$'yi bir skalerle çarpar. Böylece en büyük ve en küçük tekil değerleri birlikte 1'e doğru kayar. Bu ölçeklemeyle yavaş başlangıç neredeyse ortadan kalkar.

::: check chk:spec-polar
$T = \begin{pmatrix} -2 & 0 \\ 0 & 3i \end{pmatrix}$ operatörünün kutupsal ayrışımını bulun.
:::
