---
title: Üstel matris sistemi çözer
source: content/N4-ordinary-differential-equations/02-linear-systems/02-lsys-exponential.md
source_hash: "1e46143e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, bir kare matrisin üstelini $e^A = \sum_{k \ge 0} A^k/k!$ serisiyle tanımladı (@def:matrix-exponential) ve @thm:linear-ode içinde $e^{tA}\mathbf{x}_0$ fonksiyonunun, $\mathbf{x}(0) = \mathbf{x}_0$ koşulunu sağlayan ve $\mathbf{x}' = A\mathbf{x}$ denkleminin tek çözümü olduğunu ispatladı. Bu ispat eleman eleman yakınsamayı ve kuvvet serilerinin türevini kullandı. Bu kısım ispatı normlarla yeniden veriyor. Norm, kestirimleri kısa yapar ve aynı kestirimler Bölüm 4 ile Bölüm 5'te yeniden karşımıza çıkar.

## Operatör normunda yakınsama

$\mathbb{R}^n$ uzayına Öklid normunu, $n \times n$ matrislere de @def:operator-norm içindeki operatör normunu $\lVert A \rVert$ veriyoruz. @prop:rn-operator-norm-rules gereğince $\lVert AB \rVert \le \lVert A \rVert \lVert B \rVert$ olur, dolayısıyla her $k$ için $\lVert A^k \rVert \le \lVert A \rVert^k$ olur. Bu durumda şu eşitsizlik elde edilir:
$$ \sum_{k = 0}^{\infty} \Big\lVert \frac{A^k}{k!} \Big\rVert \le \sum_{k = 0}^{\infty} \frac{\lVert A \rVert^k}{k!} = e^{\lVert A \rVert} , $$
yani $e^A$ serisi mutlak yakınsar. $n \times n$ matrislerin uzayı sonlu boyutludur, bu yüzden her normda tamdır ve @thm:nsp-absolute-series gereğince seri yakınsar ve şu eşitsizlik sağlanır:
$$ \lVert e^A \rVert \le e^{\lVert A \rVert} . $$ {#eq:lsys-exp-bound}
Bir matris dizisi ancak ve ancak eleman eleman yakınsıyorsa operatör normunda yakınsar. Dolayısıyla bu, A1'deki matristir.

::: lemma lem:lsys-exp-commute (Bir toplamın üsteli)
$AB = BA$ ise $e^{A + B} = e^A e^B$ olur.
:::

::: proof
$A$ ve $B$ değişmeli olduğundan binom formülü geçerlidir: $(A + B)^k = \sum_{j = 0}^{k} \binom{k}{j} A^j B^{k - j}$. Böylece şunu buluruz:
$$ \frac{(A + B)^k}{k!} = \sum_{j = 0}^{k} \frac{A^j}{j!} \cdot \frac{B^{k - j}}{(k - j)!} , $$
ve $\sum_k (A + B)^k/k!$, $\sum_j A^j/j!$ ile $\sum_m B^m/m!$ serilerinin Cauchy çarpımıdır. İkisi de mutlak yakınsar. @thm:cauchy-product teoreminin ispatı, mutlak yakınsak matris serileri için, mutlak değer yerine norm ve $|xy| = |x||y|$ yerine $\lVert XY \rVert \le \lVert X \rVert \lVert Y \rVert$ alınarak hiç değişmeden işler. Böylece Cauchy çarpımı, toplamların çarpımı olan $e^A e^B$'ye yakınsar.
:::

::: lean lem:lsys-exp-commute
:::

Her $s$ ve $t$ için $sA$ ve $tA$ matrisleri değişmelidir, bu yüzden lemma şunu verir:
$$ e^{(s + t)A} = e^{sA} e^{tA}, \qquad e^{tA} e^{-tA} = e^{0} = I . $$ {#eq:lsys-group}
Demek ki her $e^{tA}$ tersinirdir ve tersi $e^{-tA}$'dır. $t \mapsto e^{tA}$ ailesi, sayılarda $e^{ta}$ gibi, zamanların toplamını matrislerin çarpımına çevirir. @pit:dyn-exp-sum, lemmanın $AB = BA$ olmadan geçersiz olduğunu göstermişti.

## Türev

::: proposition prop:lsys-exp-derivative ($e^{tA}$ matrisinin türevi)
Her gerçek $n \times n$ matrisi $A$ için $t \mapsto e^{tA}$ fonksiyonu $\mathbb{R}$ üzerinde türevlenebilirdir ve türevi şudur:
$$ \frac{d}{dt} e^{tA} = A e^{tA} = e^{tA} A . $$
:::

::: proof
$e^{hA}$ serisi şunu verir:
$$ \Big\lVert e^{hA} - I - hA \Big\rVert \le \sum_{k = 2}^{\infty} \frac{|h|^k \lVert A \rVert^k}{k!} \le \frac{(|h| \lVert A \rVert)^2}{2} e^{|h| \lVert A \rVert} , $$
çünkü $k \ge 2$ için $1/k! \le 1/(2 \cdot (k - 2)!)$ olur. $|h|$'ye bölün: $(e^{hA} - I)/h$ oranı $h \to 0$ iken $A$'ya yakınsar. @eq:lsys-group eşitliğinden şu çıkar:
$$ \frac{e^{(t + h)A} - e^{tA}}{h} = e^{tA} \, \frac{e^{hA} - I}{h} = \frac{e^{hA} - I}{h} \, e^{tA} , $$
ve sağ taraflar $e^{tA}A$ ile $Ae^{tA}$ matrislerine yakınsar. Sabit $e^{tA}$ matrisiyle çarpma süreklidir, bu yüzden limitler vardır ve eşittir.
:::

::: lean prop:lsys-exp-derivative
:::

## Varlık ve teklik

::: theorem thm:lsys-exp-solution ($\mathbf{x}' = A\mathbf{x}$ denkleminin çözümü)
$A$ gerçek bir $n \times n$ matrisi, $t_0 \in \mathbb{R}$ ve $\mathbf{x}_0 \in \mathbb{R}^n$ olsun.
$$ \mathbf{x}(t) = e^{(t - t_0)A} \mathbf{x}_0 $$ {#eq:lsys-exp-solution}
fonksiyonu $\mathbf{x}' = A\mathbf{x}$ denklemini $\mathbb{R}$ üzerinde $\mathbf{x}(t_0) = \mathbf{x}_0$ koşuluyla çözer. $t_0$'ı içeren her $J$ aralığında bu başlangıç değerine sahip tek çözüm budur.
:::

::: proof
@prop:lsys-exp-derivative ve zincir kuralı gereğince $\mathbf{x}'(t) = Ae^{(t - t_0)A}\mathbf{x}_0 = A\mathbf{x}(t)$ olur ve $\mathbf{x}(t_0) = I\mathbf{x}_0 = \mathbf{x}_0$ olur.

$\mathbf{y}$, $J$ üzerinde $\mathbf{y}(t_0) = \mathbf{x}_0$ koşulunu sağlayan bir çözüm olsun ve $\mathbf{z}(t) = e^{-(t - t_0)A}\mathbf{y}(t)$ alalım. Çarpım kuralı, bir matris fonksiyonu ile bir vektör fonksiyonunun çarpımı için, çarpanlar sıraları korunarak geçerlidir, çünkü her eleman gerçek fonksiyonların çarpımlarının bir toplamıdır. Böylece şunu buluruz:
$$ \mathbf{z}'(t) = -Ae^{-(t - t_0)A}\mathbf{y}(t) + e^{-(t - t_0)A}A\mathbf{y}(t) = \mathbf{0} , $$
çünkü $A$, $e^{-(t - t_0)A}$ ile değişmelidir. $\mathbf{z}$'nin her elemanının $J$ aralığında türevi $0$'dır, bu yüzden $\mathbf{z}$ sabittir: $\mathbf{z}(t) = \mathbf{z}(t_0) = \mathbf{x}_0$. $e^{(t - t_0)A}$ ile çarpın: $\mathbf{y}(t) = \mathbf{x}(t)$.
:::

::: lean thm:lsys-exp-solution
:::

İspat, Picard-Lindelöf teoremine de bir Lipschitz sabitine de ihtiyaç duymaz ve bu teoremden daha fazlasını verir: çözüm bütün $t$ değerleri için vardır. Doğrusal olmayan bir sistem, $y' = y^2$ denkleminde olduğu gibi çözümlerini sonlu zamanda yitirebilir ve Bölüm 3 bunun ne zaman olduğunu inceler. Doğrusal bir sistem yitiremez: @eq:lsys-exp-bound gereğince $\lVert \mathbf{x}(t) \rVert \le e^{|t - t_0| \lVert A \rVert} \lVert \mathbf{x}_0 \rVert$ olur, yani bir çözüm en çok üstel hızla büyür.

::: corollary cor:lsys-solution-space (Çözümlerin uzayı)
$\mathbf{x}' = A\mathbf{x}$ denkleminin $\mathbb{R}$ üzerindeki çözümleri, boyutu $n$ olan bir vektör uzayı oluşturur. Her $t_0$ için, bir $\mathbf{x}$ çözümünü $\mathbf{x}(t_0)$ değerine gönderen dönüşüm, $\mathbb{R}^n$ üzerine bir izomorfizmadır.
:::

::: proof
Dönüşüm doğrusaldır. @thm:lsys-exp-solution gereğince örtendir, çünkü $e^{(t - t_0)A}\mathbf{x}_0$ çözümünün $t_0$'daki değeri $\mathbf{x}_0$'dır. Birebirdir, çünkü $t_0$'da değeri $\mathbf{0}$ olan çözüm sıfır çözümdür.
:::

$e^{tA}$ matrisinin sütunları, $t = 0$ anında $\mathbf{e}_1, \dots, \mathbf{e}_n$ başlangıç değerlerine sahip çözümlerdir. Bunlar çözüm uzayının bir tabanını oluşturur ve $e^{tA}$, $X(0) = I$ koşuluyla $X' = AX$ matris denkleminin çözümüdür. Sütunları $n$ bağımsız çözüm olan başka her $X(t)$ matrisi, teoremin her sütuna uygulanmasıyla $X(t) = e^{tA}X(0)$ olur. Bölüm 5 böyle bir matrise temel matris der ve onu değişken katsayılı sistemler için kullanır.

@prop:jor-det-exp gereğince $\det e^{tA} = e^{t \operatorname{tr} A}$ olur. $\mathbf{x}_0 \mapsto e^{tA}\mathbf{x}_0$ dönüşümü, $0$ anındaki çözümleri $t$ anındaki çözümlere gönderir ve bütün hacimleri $e^{t \operatorname{tr} A}$ ile çarpar. İzi $0$ olan bir sistem hacimleri korur. Bölüm 4 aynı şeyi doğrusal olmayan sistemler için, iz yerine alanın diverjansını alarak ispatlar.

::: pitfall pit:lsys-variable-coefficients
Tek bir $x' = a(t)x$ denkleminde çözüm $e^{\int_0^t a} x_0$ ifadesidir. Değişken matrisli bir sistem için, $B(t) = \int_0^t A(s) \, ds$ olmak üzere benzer $e^{B(t)}\mathbf{x}_0$ formülü genelde yanlıştır. $A(t) = \begin{bmatrix} 1 & t \\ 0 & 0 \end{bmatrix}$ ve $\mathbf{x}_0 = (0, 1)$ alın. Sistem $x_1' = x_1 + t x_2$, $x_2' = 0$ olur ve çözüm $x_2 = 1$, $x_1 = e^t - 1 - t$ biçimindedir. Burada $B(t) = \begin{bmatrix} t & t^2/2 \\ 0 & 0 \end{bmatrix}$ matrisi $B^2 = tB$ koşulunu sağlar, bu yüzden $e^{B(t)} = I + \frac{e^t - 1}{t} B(t)$ olur ve bunun $\mathbf{x}_0$'daki değerinin birinci elemanı $t(e^t - 1)/2$'dir. $t = 1$ için iki birinci eleman $0.718$ ve $0.859$'dur. Formül geçersizdir, çünkü $A(t)$ ile $B(t)$ değişmeli değildir. Bölüm 5 değişken katsayıları ele alır.
:::

::: check chk:lsys-exponential
1. $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ için $e^{tA}$ matrisini seriden hesaplayın ve $\frac{d}{dt}e^{tA} = Ae^{tA}$ eşitliğini kontrol edin.
2. $\lVert e^{tA}\mathbf{x}_0 \rVert \ge e^{-|t| \lVert A \rVert} \lVert \mathbf{x}_0 \rVert$ olduğunu gösterin. Sıfır olmayan bir $\mathbf{x}' = A\mathbf{x}$ çözümü hiç $\mathbf{0}$'a ulaşabilir mi?
3. $\operatorname{tr} A = 0$ ise $\det e^{tA}$ kaçtır?
:::
