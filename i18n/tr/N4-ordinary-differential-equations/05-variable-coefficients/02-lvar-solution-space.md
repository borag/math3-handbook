---
title: Çözümlerin uzayı
source: content/N4-ordinary-differential-equations/05-variable-coefficients/02-lvar-solution-space.md
source_hash: "6bd0bb76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sabit bir matris için Bölüm 2, $\mathbf{x}' = A\mathbf{x}$ denkleminin çözümlerinin $e^{tA}\mathbf{c}$ fonksiyonları olduğunu ve $n$ boyutlu bir uzay oluşturduğunu buldu (@cor:lsys-solution-space). İspat üstel fonksiyonu kullandı. Değişken bir matris için aynı sonuç, üstel fonksiyon olmadan, varlık ve teklikten çıkar.

## Boyut

$S$, @eq:lvar-homogeneous denkleminin $J$ üzerindeki bütün çözümlerinin kümesi olsun. $\mathbf{x}$ ve $\mathbf{y}$, $S$ içindeyse ve $c$ bir sayıysa, $(\mathbf{x} + c\mathbf{y})' = A(\mathbf{x} + c\mathbf{y})$ olur. Bu yüzden $S$, $J \to \mathbb{R}^n$ biçimindeki bütün fonksiyonların vektör uzayının bir alt uzayıdır.

::: theorem thm:lvar-dimension (Çözümler n boyutlu bir uzay oluşturur)
Her $t_0 \in J$ için $E_{t_0} \colon S \to \mathbb{R}^n$, $\mathbf{x} \mapsto \mathbf{x}(t_0)$ dönüşümü bir doğrusal izomorfizmadır. Özel olarak $\dim S = n$.
:::

::: proof
$E_{t_0}$ dönüşümü doğrusaldır, çünkü bir toplamın $t_0$ noktasındaki değeri, değerlerin toplamıdır. @thm:lvar-global gereğince her $\boldsymbol{\xi} \in \mathbb{R}^n$ için $J$ üzerinde $\mathbf{x}(t_0) = \boldsymbol{\xi}$ olan bir çözüm vardır, bu yüzden $E_{t_0}$ örtendir. $E_{t_0}\mathbf{x} = \mathbf{0}$ ise $\mathbf{x}$ ve sıfır fonksiyonu, $t_0$ noktasında aynı değeri alan iki çözümdür ve @thm:lvar-global içindeki teklik $\mathbf{x} = \mathbf{0}$ sonucunu verir. Yani $E_{t_0}$ birebirdir.
:::

Bir izomorfizma, bağımsız vektörleri bağımsız vektörlere götürür, tersi de aynısını yapar. Bu yüzden $\mathbf{x}_1, \dots, \mathbf{x}_n$ çözümleri için şunlar denktir: $J$ üzerinde fonksiyon olarak doğrusal bağımsızdırlar; bir $t_0$ noktasındaki değerleri bağımsızdır; $J$ içindeki her noktadaki değerleri bağımsızdır. Aynı sistemin çözümleri olmayan fonksiyonlar için bu bozulur. $(1, t)$ ve $(t, t^2)$ fonksiyonları fonksiyon olarak bağımsızdır, ama her $t$ için ikinci değer, birinci değerin $t$ katıdır.

Aynısı $n$. mertebeden bir denklem için de geçerlidir. $y \mapsto (y, y', \dots, y^{(n-1)})$ dönüşümü, $g = 0$ olan @eq:lvar-order-n denkleminin çözümlerinden eşlik sisteminin çözümlerine giden doğrusal bir izomorfizmadır. Bu yüzden $J$ üzerinde $n$. mertebeden homojen bir doğrusal denklemin çözümleri, @thm:lsys-order-n-basis teoremindeki sabit katsayılı durumda olduğu gibi, $n$ boyutlu bir uzay oluşturur.

## Temel matrisler

Bütün çözümleri bir arada yazmanın doğru yolu, $S$ için bir taban almaktır.

::: definition def:lvar-fundamental-matrix (Temel sistem ve temel matris)
@eq:lvar-homogeneous denkleminin çözümlerinin $S$ uzayının bir $\mathbf{x}_1, \dots, \mathbf{x}_n$ tabanına **temel sistem** (fundamental system) denir. Sütunları $\mathbf{x}_1(t), \dots, \mathbf{x}_n(t)$ olan $X(t)$ matris fonksiyonuna **temel matris** (fundamental matrix) denir. $s \in J$ için, $X(s) = I$ olan temel matrise **esas matris çözüm** (principal matrix solution) denir ve $\Phi(t, s)$ ile gösterilir.
:::

::: lean def:lvar-fundamental-matrix
:::

Bir $X$ matris fonksiyonu, $X' = A(t) X$ matris denklemini ancak ve ancak her sütunu @eq:lvar-homogeneous denklemini çözüyorsa çözer. @thm:lvar-dimension gereğince, matris denkleminin bir $X$ çözümü, ancak ve ancak bir $t_0$ için $X(t_0)$ tersinir ise temel matristir ve bu durumda her $t \in J$ için $X(t)$ tersinirdir. $\Phi(t, s)$ matrisinin $k$. sütunu, $t = s$ anında $\mathbf{e}_k$ değerini alan çözümdür. Bu yüzden $\Phi(t, s)$, @thm:lvar-global gereğince vardır ve $\mathbf{x}(s) = \boldsymbol{\xi}$ olan çözüm şu biçimdedir:
$$ \mathbf{x}(t) = \Phi(t, s) \boldsymbol{\xi} . $$ {#eq:lvar-principal-solution}
Yani $\Phi(t, s)$, $s$ anındaki durumu $t$ anındaki duruma götüren doğrusal dönüşümdür. Sabit bir matris için $\Phi(t, s) = e^{(t - s)A}$ olur.

::: proposition prop:lvar-principal (Esas matris çözüm için kurallar)
$X$, @eq:lvar-homogeneous denkleminin bir temel matrisi olsun ve $r, s, t \in J$ olsun. O zaman:

1. $\Phi(t, s) = X(t) X(s)^{-1}$.
2. $\Phi(t, t) = I$, $\Phi(t, s) \Phi(s, r) = \Phi(t, r)$ ve $\Phi(s, t) = \Phi(t, s)^{-1}$.
3. Temel matrisler, tersinir sabit bir $C$ matrisi için $X(t) = \Phi(t, s) C$ biçimindeki fonksiyonlardır.
:::

::: proof
Madde 1 için, $Y(t) = X(t) X(s)^{-1}$ fonksiyonu $Y' = X' X(s)^{-1} = A(t) Y$ ve $Y(s) = I$ denklemlerini sağlar. $Y$ ve $\Phi(\cdot, s)$ matrislerinin karşılıklı sütunları, $s$ anında aynı değeri alan çözümlerdir, bu yüzden teklikten $Y = \Phi(\cdot, s)$ olur. Madde 2, madde 1'den çıkar: $X(t) X(s)^{-1} X(s) X(r)^{-1} = X(t) X(r)^{-1}$ ve $X(t) X(s)^{-1}$ matrisinin tersi $X(s) X(t)^{-1}$ matrisidir. Madde 3 için, madde 1 $X(t) = \Phi(t, s) X(s)$ eşitliğini verir ve $C = X(s)$ tersinirdir. Tersine, $\Phi(t, s) C$ matris denklemini çözer ve $t = s$ anında tersinirdir.
:::

$\Phi(t, s)\Phi(s, r) = \Phi(t, r)$ kuralı, $r$ anından $s$ anına, sonra $s$ anından $t$ anına gitmenin, $r$ anından $t$ anına gitmekle aynı olduğunu söyler. Otonom bir sistem için bu, akışın grup yasasıydı: $\varphi_t \circ \varphi_s = \varphi_{t + s}$ (@def:exu-flow). Zamana bağlı bir sistemde dönüşüm, başlangıç anına ve bitiş anına bağlıdır, yalnızca aralarındaki farka değil.

## Airy denklemi

$y'' = ty$ Airy denklemi için $\mathrm{Ai}$ ve $\mathrm{Bi}$ Airy fonksiyonları,
$$ \mathrm{Ai}(0) = 0.35503, \quad \mathrm{Ai}'(0) = -0.25882, \quad \mathrm{Bi}(0) = 0.61493, \quad \mathrm{Bi}'(0) = 0.44829 , $$
değerlerini (beş basamağa kadar) alan çözümlerdir. Bölüm 6 bunların kesin değerlerini ve serilerini verir. $(\mathrm{Ai}(0), \mathrm{Ai}'(0))$ ve $(\mathrm{Bi}(0), \mathrm{Bi}'(0))$ vektörleri bağımsızdır, bu yüzden $\mathrm{Ai}, \mathrm{Bi}$ bir temel sistemdir ve her çözüm $c_1 \mathrm{Ai} + c_2 \mathrm{Bi}$ biçimindedir. @fig:lvar-basis bunları gösteriyor. Verilen başlangıç değerleri için sabitleri bulmak üzere $2 \times 2$ tipinde bir sistem çözeriz. $y(0) = 1$, $y'(0) = 0$ için Cramer kuralı $c_1 = \pi \, \mathrm{Bi}'(0) = 1.40834$ ve $c_2 = -\pi \, \mathrm{Ai}'(0) = 0.81311$ verir. $\pi$ çarpanı sistemin determinantından gelir; bunu @sec:lvar-wronskian hesaplar.

::: figure fig:lvar-basis {fig=n4-lvar-basis width=0.8}
$[-8, 2]$ aralığında $\mathrm{Ai}$ (sürekli çizgi) ve $\mathrm{Bi}$ (kesikli çizgi) Airy fonksiyonları; $y'' = ty$ denkleminin bir temel sistemi. $t < 0$ için denklem $y'' + |t| y = 0$ olur; $t$ azaldıkça sertleşen bir yaydır ve iki fonksiyon da, sıfırları birbirine yaklaşarak salınır. $t > 0$ için $\mathrm{Ai}$ azalır, $\mathrm{Bi}$ büyür. Noktalı eğri, $y(0) = 1$ ve $y'(0) = 0$ olan çözümdür ve $1.408 \, \mathrm{Ai} + 0.813 \, \mathrm{Bi}$ fonksiyonuna eşittir.
:::

## Değişken matrisler değişmeli değildir

$n = 1$ için $x' = a(t) x$ denkleminde $\Phi(t, s) = \exp \int_s^t a$ olur. Matris karşılığı $\exp \int_s^t A$ genel olarak yanlıştır.

::: example ex:lvar-noncommuting (İntegralin üsteli işe yaramaz)
$A(t) = \begin{bmatrix} 1 & t \\ 0 & 0 \end{bmatrix}$ ve $s = 0$ olsun. Bir çözümün ikinci koordinatı sabittir, $x_2 = c_2$, ve birinci koordinat $x_1' = x_1 + t c_2$ denklemini çözer. $\mathbf{x}(0) = \mathbf{e}_1$ için $x_1 = e^t$, $\mathbf{x}(0) = \mathbf{e}_2$ için $x_1 = e^t - t - 1$ bulunur. Yani
$$ \Phi(t, 0) = \begin{bmatrix} e^t & e^t - t - 1 \\ 0 & 1 \end{bmatrix} . $$
$B = \int_0^t A = \begin{bmatrix} t & t^2/2 \\ 0 & 0 \end{bmatrix}$ integrali $B^2 = tB$ koşulunu sağlar, bu yüzden $e^B = I + \frac{e^t - 1}{t} B$ olur ve sağ üst elemanı $\frac{t}{2}(e^t - 1)$ değerindedir. $t = 1$ için iki eleman $e - 2 = 0.718$ ve $\frac12(e - 1) = 0.859$ olur. Formül bozulur, çünkü $t \ne s$ için $A(t)A(s) \ne A(s)A(t)$ olur. Bütün $A(t)$ değerleri birbiriyle değişmeliyse $\Phi(t, s) = \exp \int_s^t A$ olur (@exr:lvar-scalar-multiple).
:::

::: check chk:lvar-solution-space
1. $\mathbf{x}_1 = (e^t, 0)$ ve $\mathbf{x}_2 = (t e^t, e^t)$ fonksiyonlarının $\mathbf{x}' = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \mathbf{x}$ denkleminin bir temel sistemi olduğunu gösterin ve $\Phi(t, 0)$ matrisini bulun.
2. $(\cos t, \sin t)$ ve $(-\sin t, \cos t)$ fonksiyonları aynı $\mathbf{x}' = A(t)\mathbf{x}$ sisteminin çözümleri olabilir mi? $(1, t)$ ve $(t, t^2)$ olabilir mi?
3. $\Phi(t, s)$ matrisini $\Phi(\cdot, 0)$ cinsinden ifade edin.
:::
