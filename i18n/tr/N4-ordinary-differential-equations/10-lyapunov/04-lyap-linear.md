---
title: Doğrusal sistemler ve Lyapunov denklemi
source: content/N4-ordinary-differential-equations/10-lyapunov/04-lyap-linear.md
source_hash: "6b30fab0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu matrisle $\mathbf{x}' = A\mathbf{x}$ sistemini alın:
$$ A = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix} , $$
Bu matrisin özdeğerleri $-1$ ve $-2$'dir. Her çözüm $\mathbf{0}$'a yakınsar, bu yüzden bir Lyapunov fonksiyonu bulunmalıdır. İlk deneme $V = \lVert \mathbf{x} \rVert^2$ olur ve $\dot V = 2 \mathbf{x} \cdot A\mathbf{x} = -2 x_1 x_2 - 6 x_2^2$ bulunur. $\mathbf{x} = (1, -0.2)$ noktasında bu değer $0.16 > 0$ olur: bu noktadan geçen çözüm bir an için $\mathbf{0}$'dan uzaklaşır. Demek ki Öklid normu bir Lyapunov fonksiyonu değildir ve $A$'ya uyan bir kuadratik forma ihtiyacımız var. Bu kısım, böyle bir formun ancak ve ancak $A$'nın bütün özdeğerlerinin gerçek kısımları negatifse var olduğunu ve onun nasıl hesaplanacağını gösteriyor.

## Lyapunov denklemi

$P$ gerçek bir [[symmetric-matrix|simetrik matris]] olsun ve $V(\mathbf{x}) = \mathbf{x}^{\mathsf T} P \mathbf{x}$ alın. $\mathbf{x}' = A\mathbf{x}$ sisteminin çözümleri boyunca şu eşitlik geçerlidir:
$$ \dot V(\mathbf{x}) = (A\mathbf{x})^{\mathsf T} P \mathbf{x} + \mathbf{x}^{\mathsf T} P A \mathbf{x} = \mathbf{x}^{\mathsf T} \big( A^{\mathsf T} P + P A \big) \mathbf{x} . $$
Böylece $P$ [[positive-definite|pozitif tanımlı]] ve $A^{\mathsf T} P + PA$ negatif tanımlı olduğunda $V$, $\mathbb{R}^n$ üzerinde $\mathbf{0}$'da kesin bir Lyapunov fonksiyonudur. Bu bizi sağ tarafı önceden belirlemeye götürür. Simetrik bir $n \times n$ $Q$ matrisi için, bilinmeyen $P$ matrisine göre doğrusal olan şu denkleme $A$ ve $Q$ için **Lyapunov denklemi** (Lyapunov equation) denir:
$$ A^{\mathsf T} P + P A = -Q $$ {#eq:lyap-equation}
$P$ denklemi sağlıyorsa, $Q$ simetrik olduğundan $P^{\mathsf T}$ de sağlar.

::: example ex:lyap-equation-2x2 (Denklemi elle çözmek)
Yukarıdaki $A$ matrisi ve $Q = I$ için $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$ yazın. O zaman şu eşitlik elde edilir:
$$ A^{\mathsf T} P = \begin{pmatrix} -2b & -2c \\ a - 3b & b - 3c \end{pmatrix} , $$
ve $PA$ bunun devriğidir. @eq:lyap-equation denkleminin köşegen üzerindeki ve köşegenin üstündeki üç elemanı şu denklemleri verir:
$$ -4b = -1 , \qquad a - 3b - 2c = 0 , \qquad 2b - 6c = -1 . $$
Buradan $b = \frac14$, $c = \frac14$ ve $a = \frac54$ bulunur. $\frac54$ ve $\frac54 \cdot \frac14 - \frac1{16} = \frac14$ baş minörleri pozitiftir, bu yüzden @thm:positive-definite-tests gereğince $P$ pozitif tanımlıdır. @fig:lyap-quadratic içindeki resmin sol paneli, yörüngelerin içeriye doğru kestiği $\mathbf{x}^{\mathsf T} P \mathbf{x} = c$ elipslerini gösteriyor.
:::

::: theorem thm:lyap-equation (Lyapunov denklemi)
$A$ gerçek bir $n \times n$ matris olsun. Aşağıdakiler denktir.

1. $A$'nın her özdeğerinin gerçek kısmı negatiftir.
2. Her simetrik pozitif tanımlı $Q$ için @eq:lyap-equation denkleminin tek bir $P$ çözümü vardır ve $P$ simetrik ve pozitif tanımlıdır.
3. Bazı simetrik pozitif tanımlı $Q$ için @eq:lyap-equation denkleminin simetrik pozitif tanımlı bir $P$ çözümü vardır.

Bunlar geçerli olduğunda çözüm şudur:
$$ P = \int_0^\infty e^{tA^{\mathsf T}} Q \, e^{tA} \, dt . $$ {#eq:lyap-integral}
:::

::: proof
Plan: 1. madde geçerliyse integral yakınsar ve denklemi sağlar. Tersine, bir özvektör denklemi, kendi özdeğeri üzerinde bir işaret koşuluna çevirir.

1'den 2'ye. $A$'nın her özdeğerinin gerçek kısmı $-\alpha$'dan küçük olacak biçimde $\alpha > 0$ seçin. $B = A + \alpha I$ matrisinin özdeğerleri $\lambda + \alpha$'dır ve hepsinin gerçek kısmı negatiftir. Bu yüzden @cor:jor-stability gereğince $t \to \infty$ iken $e^{tB} \to 0$ olur. $[0, \infty)$ üzerinde sürekli ve $0$'a yakınsayan bir fonksiyon sınırlıdır, dolayısıyla her $t \ge 0$ için $\lVert e^{tB} \rVert \le M$ olur. $A$ ile $\alpha I$ değişmeli olduğundan @lem:lsys-exp-commute gereğince $e^{tA} = e^{-\alpha t} e^{tB}$ ve $\lVert e^{tA} \rVert \le M e^{-\alpha t}$ olur. Aynı sınır $e^{tA^{\mathsf T}} = (e^{tA})^{\mathsf T}$ için de geçerlidir. Böylece @eq:lyap-integral integralinin integrandı $M^2 \lVert Q \rVert e^{-2\alpha t}$ ile sınırlanır ve integral yakınsar.

İntegrand simetrik olduğundan $P$ simetriktir. $\mathbf{x} \ne \mathbf{0}$ için şu eşitsizlik geçerlidir:
$$ \mathbf{x}^{\mathsf T} P \mathbf{x} = \int_0^\infty (e^{tA}\mathbf{x})^{\mathsf T} Q (e^{tA}\mathbf{x}) \, dt > 0 , $$
çünkü integrand süreklidir, hiçbir yerde negatif değildir ve $t = 0$'da pozitiftir. Demek ki $P$ pozitif tanımlıdır. @prop:lsys-exp-derivative ve çarpım kuralı gereğince şu eşitlik geçerlidir:
$$ \frac{d}{dt} \Big( e^{tA^{\mathsf T}} Q e^{tA} \Big) = A^{\mathsf T} \big( e^{tA^{\mathsf T}} Q e^{tA} \big) + \big( e^{tA^{\mathsf T}} Q e^{tA} \big) A . $$
$0$'dan $T$'ye integral alın ve $T \to \infty$ yapın. Sol taraf $e^{TA^{\mathsf T}} Q e^{TA} - Q \to -Q$ verir, sağ taraf ise $A^{\mathsf T} P + PA$ verir. Böylece $P$, @eq:lyap-equation denklemini sağlar.

Teklik için $X$, $A^{\mathsf T} X + XA = 0$ denklemini sağlasın. O zaman $\frac{d}{dt} \big( e^{tA^{\mathsf T}} X e^{tA} \big) = e^{tA^{\mathsf T}} (A^{\mathsf T} X + XA) e^{tA} = 0$ olur, yani her $t$ için $e^{tA^{\mathsf T}} X e^{tA} = X$ olur. Sol taraf $0$'a yakınsar, dolayısıyla $X = 0$ olur. @eq:lyap-equation denkleminin iki çözümünün farkı böyle bir $X$'tir.

2'den 3'e. $Q = I$ alın.

3'ten 1'e. $\lambda \in \mathbb{C}$, $A$'nın bir özdeğeri ve $\mathbf{v} \in \mathbb{C}^n$ onun özvektörü olsun ve $\mathbf{v}^* = \overline{\mathbf{v}}^{\mathsf T}$ yazın. $A$ gerçek olduğundan $\mathbf{v}^* A^{\mathsf T} = (A\mathbf{v})^* = \overline{\lambda} \mathbf{v}^*$ olur. @eq:lyap-equation denklemini soldan $\mathbf{v}^*$ ile, sağdan $\mathbf{v}$ ile çarpın:
$$ (\overline{\lambda} + \lambda) \, \mathbf{v}^* P \mathbf{v} = -\mathbf{v}^* Q \mathbf{v} . $$
Gerçek $\mathbf{a}$, $\mathbf{b}$ için $\mathbf{v} = \mathbf{a} + i\mathbf{b}$ ise simetrik gerçek $P$ için $\mathbf{v}^* P \mathbf{v} = \mathbf{a}^{\mathsf T} P \mathbf{a} + \mathbf{b}^{\mathsf T} P \mathbf{b}$ olur ve $\mathbf{v} \ne \mathbf{0}$ olduğundan bu pozitiftir. Aynısı $Q$ için de geçerlidir. Böylece $2 \operatorname{Re} \lambda = -\mathbf{v}^* Q \mathbf{v} / \mathbf{v}^* P \mathbf{v} < 0$ olur.
:::

3'ten 1'e adım daha fazlasını söyler: $A^{\mathsf T} P + PA$ negatif tanımlı olacak biçimde tek bir pozitif tanımlı $P$, özdeğerleri hesaplamadan hepsinin sol yarı düzlemde olduğunu belgeler. Gerçek kısmı pozitif bir özdeğeri olan bir matris için denklemin yine de bir çözümü olabilir, ama bu çözüm pozitif tanımlı değildir. $A = \operatorname{diag}(2, -1)$ eyeri ve $Q = I$ için çözüm $P = \operatorname{diag}(-\frac14, \frac12)$ olur. Bir merkez için çözüm tek değildir: $A$'nın özdeğerleri $\pm i\omega$ ise @eq:lyap-equation denkleminin sol tarafı bazı $P \ne 0$ için sıfır olur (@exr:lyap-sylvester).

## Yine doğrusallaştırma

Çekici denge noktalarına ilişkin Bölüm 9 teoremi, $D\mathbf{f}(\mathbf{p})$'nin her özdeğerinin gerçek kısmı negatifse $\mathbf{p}$'nin asimptotik kararlı olduğunu söyler. Lyapunov denklemi, açık bir Lyapunov fonksiyonuyla ikinci bir ispat verir. [[operator-norm|operatör normunu]] $\lVert P \rVert$ ile gösteriyoruz.

::: corollary cor:lyap-linearization (Doğrusallaştırmadan kuadratik bir Lyapunov fonksiyonu)
$\mathbf{f}$, $W \subseteq \mathbb{R}^n$ açık kümesinde $C^1$ sınıfından olsun, $\mathbf{p} \in W$ bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$'nin her özdeğerinin gerçek kısmı negatif olsun. $P$, $A^{\mathsf T} P + PA = -I$ denklemini sağlasın. O zaman $V(\mathbf{x}) = (\mathbf{x} - \mathbf{p})^{\mathsf T} P (\mathbf{x} - \mathbf{p})$, $\mathbf{p}$ etrafındaki bir $B_\rho$ yuvarı üzerinde $\mathbf{f}$ için kesin bir Lyapunov fonksiyonudur ve $\mathbf{p}$ asimptotik kararlıdır.
:::

::: proof
@thm:lyap-equation gereğince $P$ simetrik ve pozitif tanımlıdır, dolayısıyla $V$, bütün $\mathbb{R}^n$ üzerinde @def:lyap-function tanımının 1. koşulunu sağlar. $\mathbf{y} = \mathbf{x} - \mathbf{p}$ ve $\mathbf{f}(\mathbf{x}) = A\mathbf{y} + \mathbf{g}(\mathbf{x})$ yazın. $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ olduğundan şu eşitlik geçerlidir:
$$ \mathbf{g}(\mathbf{x}) = \int_0^1 \big( D\mathbf{f}(\mathbf{p} + s\mathbf{y}) - A \big) \mathbf{y} \, ds , $$
dolayısıyla $\overline{B}_r \subseteq W$ olan her $r > 0$ ve $\lVert \mathbf{y} \rVert \le r$ için $\lVert \mathbf{g}(\mathbf{x}) \rVert \le \omega(r) \lVert \mathbf{y} \rVert$ olur. Burada $\omega(r)$, $\overline{B}_r$ üzerinde $\lVert D\mathbf{f}(\mathbf{z}) - A \rVert$'nin en büyük değeridir. $D\mathbf{f}$ sürekli olduğundan $r \to 0$ iken $\omega(r) \to 0$ olur. Şimdi $\nabla V(\mathbf{x}) = 2P\mathbf{y}$ olur ve şu eşitsizlik elde edilir:
$$ \dot V(\mathbf{x}) = 2 \mathbf{y}^{\mathsf T} P A \mathbf{y} + 2 \mathbf{y}^{\mathsf T} P \mathbf{g}(\mathbf{x}) = -\lVert \mathbf{y} \rVert^2 + 2 \mathbf{y}^{\mathsf T} P \mathbf{g}(\mathbf{x}) \le \big( -1 + 2 \lVert P \rVert \omega(r) \big) \lVert \mathbf{y} \rVert^2 , $$
Burada $2 \mathbf{y}^{\mathsf T} P A \mathbf{y} = \mathbf{y}^{\mathsf T} (A^{\mathsf T} P + PA) \mathbf{y}$ eşitliği kullanıldı. $\overline{B}_\rho \subseteq W$ ve $\omega(\rho) < 1 / (4 \lVert P \rVert)$ olacak biçimde $\rho > 0$ seçin. O zaman $B_\rho$ üzerinde $\mathbf{p}$ dışında $\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2 < 0$ olur ve @thm:lyap-asymptotic uygulanır.
:::

::: lean cor:lyap-linearization
:::

Sonuç, Bölüm 9 teoreminden daha fazlasını verir: azalma hızını verir (@exr:lyap-exponential) ve @prop:lyap-sublevel ile çekim havzasının içinde bir bölge verir.

::: example ex:lyap-pendulum-quadratic (Sönümlü sarkaç)
$x_1' = x_2$, $x_2' = -\sin x_1 - \frac12 x_2$ için $\mathbf{0}$'daki doğrusallaştırma $A = \begin{pmatrix} 0 & 1 \\ -1 & -\frac12 \end{pmatrix}$ olur ve özdeğerleri $(-1 \pm i\sqrt{15})/4$'tür. @ex:lyap-equation-2x2 örneğindeki yöntem şu çözümü verir:
$$ P = \begin{pmatrix} 9/4 & 1/2 \\ 1/2 & 2 \end{pmatrix} . $$
$V = \mathbf{x}^{\mathsf T} P \mathbf{x}$ fonksiyonunun doğrusal olmayan alan boyunca türevi $2 \mathbf{x}^{\mathsf T} P \mathbf{f}(\mathbf{x})$'tir. Bir program, bu türevin $0 < c < c_1 \approx 9.28$ için $V = c$ elipsleri üzerinde negatif olduğunu ve $V = c_1$ elipsinin bir noktasında sıfır olduğunu bulur. $U = \{ V < c_1 \}$ ile @prop:lyap-sublevel gereğince $c < c_1$ olan her kapalı $V \le c$ elipsi $\mathbf{0}$'ın çekim havzasının içindedir. @fig:lyap-quadratic içindeki resmin sağ paneli bunu gösteriyor. Program $2000$ düzey ve $720$ açı örnekler, dolayısıyla bu bir hesaplamadır, ispat değildir. @exr:lyap-pendulum-level, daha küçük bir $c$ için ispat ister.
:::

::: figure fig:lyap-quadratic {fig=n4-lyap-quadratic width=1.0}
$Q = I$ ile @eq:lyap-equation denkleminden elde edilen kuadratik Lyapunov fonksiyonları. Solda: $A = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix}$ ve $c = 0.25$, $0.5$, $1$ ve $1.5$ için $\mathbf{x}^{\mathsf T} P \mathbf{x} = c$ elipsleri; $\mathbf{x}' = A\mathbf{x}$ yörüngeleri bunları içeriye doğru keser. Sağda: @ex:lyap-pendulum-quadratic örneğindeki sönümlü sarkaç. Onun $\dot V$ türevi $c < c_1 \approx 9.28$ olan elipslerde negatiftir ve $c = c_1$ elipsinin işaretli noktasında (vurgu renginde) sıfır olur.
:::

## Denklemi bir programla çözmek

@eq:lyap-equation denklemi, $P$'nin $n^2$ elemanına göre doğrusaldır. $(i, j)$ elemanı şu denklemi verir:
$$ \sum_{k=1}^n \big( a_{ki} \, p_{kj} + p_{ik} \, a_{kj} \big) = -q_{ij} . $$
$n = 2$ ya da $n = 3$ için bu, [[gaussian-elimination|Gauss yok etme yönteminin]] çözdüğü $4$ ya da $9$ denklemlik bir sistemdir.

::: algorithm alg:lyap-solve (Doğrusal bir sistem olarak Lyapunov denklemi)
1. girdi: gerçek bir $n \times n$ matrisi $A$ ve simetrik bir $n \times n$ matrisi $Q$
2. bilinmeyen $p_{kj}$'yi $k, j = 0$ ile $n - 1$ arasında $kn + j$ olarak numaralandırın
3. her $(i, j)$ çifti için $(i, j)$ elemanının denklemini, $n^2 \times (n^2 + 1)$ boyutlu bir matrisin $in + j$ satırı olarak yazın. Her $k$ için $kn + j$ sütununa $a_{ki}$, $in + k$ sütununa $a_{kj}$ ekleyin ve son sütuna $-q_{ij}$ yazın
4. [[partial-pivoting|kısmi pivotlamalı]] Gauss yok etme yöntemiyle çözün. Bir pivot en büyük katsayının $10^{-12}$ katından küçükse denklemin tek çözümünün olmadığını bildirin
5. $(p_{ij} + p_{ji})/2$ elemanlarıyla $P$'yi döndürün
6. $P$'nin pozitif tanımlı olup olmadığını [[cholesky-factorization|Cholesky ayrışımıyla]] test edin (@thm:cholesky): ayrışım pozitif pivotlarla ancak ve ancak $P$ pozitif tanımlıysa vardır
:::

Go paketi `lyapunov`, adım 2 ile 5 arasını `Solve`, adım 6'yı `PosDef` olarak içerir. Adım 2 ve 3 şu satırlardır.

```go file=examples/N4/lyapunov/lyapunov.go region=lyap-solve
m := n * n
M := make([][]float64, m)
for i := 0; i < n; i++ {
    for j := 0; j < n; j++ {
        // equation (i, j): sum_k A[k][i] P[k][j] + P[i][k] A[k][j] = -Q[i][j]
        row := make([]float64, m+1)
        for k := 0; k < n; k++ {
            row[k*n+j] += A[k][i]
            row[i*n+k] += A[k][j]
        }
        row[m] = -Q[i][j]
        M[i*n+j] = row
    }
}
```

Testler `Solve` fonksiyonunu @ex:lyap-equation-2x2 örneğiyle ve @ex:lyap-pendulum-quadratic örneğindeki sarkaçla karşılaştırır. Ayrıca $\begin{pmatrix} -1 & 2 & 0 \\ 0 & -1 & 2 \\ 0 & 0 & -1 \end{pmatrix}$ matrisini kullanırlar. Burada çözüm $P = \begin{pmatrix} \frac12 & \frac12 & \frac12 \\ \frac12 & \frac32 & 2 \\ \frac12 & 2 & \frac92 \end{pmatrix}$ olur ve kalan hata $10^{-12}$'nin altındadır. $\operatorname{diag}(2, -1)$ eyeri için $P$'nin pozitif tanımlı olmadığını, özdeğerleri $\pm i$ olan merkez için ise yöntemin tekil bir sistem bildirdiğini kontrol ederler. Yöntem $n^6$ mertebesinde işlem gerektirir, bu küçük $n$ için yeterlidir. Büyük $n$ için, önce $A$'yı üçgen biçime getiren $n^3$ mertebesinde yöntemler vardır.

::: check chk:lyap-linear
1. $A = \operatorname{diag}(-1, -3)$ için $A^{\mathsf T} P + PA = -I$ denklemini çözün.
2. Hangi gerçek $a$ değerleri için $A = \begin{pmatrix} a & 1 \\ 0 & -1 \end{pmatrix}$ matrisi, $A^{\mathsf T} P + PA = -I$ denkleminin pozitif tanımlı bir çözümünü verir?
3. @eq:lyap-equation denkleminin çözümü tek olduğunda neden simetriktir?
:::
