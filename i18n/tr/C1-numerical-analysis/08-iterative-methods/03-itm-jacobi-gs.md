---
title: Jacobi ve Gauss-Seidel
source: content/C1-numerical-analysis/08-iterative-methods/03-itm-jacobi-gs.md
source_hash: "412f6d79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Model problemin bir denklemine, $(i, j)$ ızgara noktasındaki denkleme bakın:
$$ 4 u_{ij} - u_{i - 1, j} - u_{i + 1, j} - u_{i, j - 1} - u_{i, j + 1} = h^{2} f_{ij} . $$
En basit yöntem, her denklemi kendi bilinmeyeni için çözer ve komşuların yerine o anki tahminleri koyar. İkinci yöntem, her yeni değeri bilinir bilinmez kullanır.

## Jacobi yöntemi

$A = D - L - U$ yazın. Burada $D$, $A$'nın köşegenidir, $-L$ köşegenin altındaki kısım, $-U$ ise üstündeki kısımdır. Model problem için $D = (4/h^{2}) I$ olur. $L$ ve $U$, bir noktayı satır satır sıralamada kendinden önceki ve sonraki komşularına bağlayan $1/h^{2}$ elemanlarını taşır.

::: definition def:itm-jacobi (Jacobi yöntemi)
$A$'nın köşegeni sıfırdan farklı olsun. $M = D$, $N = L + U$ matris parçalanışının yinelemesine **Jacobi yöntemi** (Jacobi iteration) denir:
$$ x_{k + 1} = D^{-1} \bigl( (L + U) x_k + b \bigr) , \qquad (x_{k + 1})_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j \ne i} a_{ij} (x_k)_j \Bigr) . $$ {#eq:itm-jacobi}
Yineleme matrisi $G_J = D^{-1}(L + U) = I - D^{-1} A$ olur.
:::

::: lean def:itm-jacobi
:::

Her yeni eleman yalnızca eski vektörü kullanır, bu yüzden bütün elemanlar aynı anda hesaplanabilir. Model problemde yeni değer, dört eski komşunun ortalaması artı $h^{2} f_{ij}/4$ olur:

```go file=examples/C1/iterative/iterative.go region=jacobi
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        s := h2 * b[k]
        if i > 0 {
            s += old[k-m]
        }
        if i < m-1 {
            s += old[k+m]
        }
        if j > 0 {
            s += old[k-1]
        }
        if j < m-1 {
            s += old[k+1]
        }
        x[k] = s / 4 // all four neighbours from the previous step
    }
}
```

Örnek:
$$ A = \begin{pmatrix} 4 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 4 \end{pmatrix} , \qquad b = \begin{pmatrix} 3 \\ 2 \\ 3 \end{pmatrix} , \qquad x_0 = 0 , $$
için çözüm $(1, 1, 1)$'dir. Jacobi önce $x_1 = (0.75, 0.5, 0.75)$, sonra $x_2 = (0.875, 0.875, 0.875)$, sonra $x_3 = (0.96875, 0.9375, 0.96875)$ verir. Hata her adımda yaklaşık $\rho(G_J) = \sqrt{2}/4 \approx 0.35$ katına iner.

Karşı örnek: $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisi tersinirdir, ama Jacobi yöntemi bunun için tanımlı değildir, çünkü $D = 0$ tersinir değildir. Önce iki satırın yerini değiştirin.

Jacobi ne zaman yakınsar? Kolay bir durum, Bölüm 7'deki [köşegen baskın]{.idx} matrislerdir (@def:dls-diagonally-dominant).

::: theorem thm:itm-jacobi-dominant (Köşegen baskın matrisler için Jacobi yakınsar)
$A$ satırlara göre kesin olarak köşegen baskınsa $\lVert G_J \rVert_\infty < 1$ olur ve Jacobi yöntemi her başlangıç için yakınsar; ayrıca $\lVert e_k \rVert_\infty \le \lVert G_J \rVert_\infty^{k} \lVert e_0 \rVert_\infty$ olur.
:::

::: proof
$G_J = I - D^{-1} A$ matrisinin elemanları köşegende $0$, köşegen dışında $-a_{ij}/a_{ii}$'dir. $\infty$-normu, mutlak değerlerin en büyük satır toplamıdır (@prop:man-norm-formulas):
$$ \lVert G_J \rVert_\infty = \max_i \sum_{j \ne i} \frac{\lvert a_{ij} \rvert}{\lvert a_{ii} \rvert} < 1 , $$
bu kesin baskınlıktan gelir. Sonra $\lVert e_k \rVert_\infty = \lVert G_J^{k} e_0 \rVert_\infty \le \lVert G_J \rVert_\infty^{k} \lVert e_0 \rVert_\infty$ olur.
:::

::: lean thm:itm-jacobi-dominant
:::

::: pitfall pit:itm-weak-dominance
Model problem kesin olarak köşegen baskın değildir. Dört iç komşusu olan bir noktada $\lvert a_{ii} \rvert = 4/h^{2}$, diğer elemanların toplamına eşittir ve teorem yalnızca $\lVert G_J \rVert_\infty = 1$ verir. Jacobi model problemde yakınsar, ama bunu görmek için özdeğerlere ihtiyacımız vardır. Genel olarak pozitif tanımlı matrisler de yardımcı olmaz: Jacobi, simetrik pozitif tanımlı bir matriste ıraksayabilir (@exr:itm-jacobi-spd-diverges).
:::

## Gauss-Seidel yöntemi

Jacobi taraması bilgiyi boşa harcar. $x_i$ bilinmeyenine geldiğinde $x_1, \dots, x_{i - 1}$'in yeni değerlerini zaten hesaplamıştır, ama eski değerleri kullanır.

::: definition def:itm-gauss-seidel (Gauss-Seidel yöntemi)
$A$'nın köşegeni sıfırdan farklı olsun. $M = D - L$, $N = U$ matris parçalanışının yinelemesine **Gauss-Seidel yöntemi** (Gauss-Seidel iteration) denir:
$$ (x_{k + 1})_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j < i} a_{ij} (x_{k + 1})_j - \sum_{j > i} a_{ij} (x_k)_j \Bigr) , \qquad i = 1, \dots, n . $$ {#eq:itm-gauss-seidel}
Yineleme matrisi $G_{GS} = (D - L)^{-1} U$ olur.
:::

::: lean def:itm-gauss-seidel
:::

Matris biçiminde $(D - L) x_{k + 1} = U x_k + b$ olur, bu alt üçgen bir sistemdir. Uygulamada $x$'in üzerine yazarız ve tek bir vektör yeter. Sonuç, bilinmeyenlerin sırasına bağlıdır. Sonraki kısımdaki Go kodu $\omega = 1$ ile satır satır sıralamada Gauss-Seidel yöntemidir.

Örnek: yukarıdaki $3 \times 3$ sistemde Gauss-Seidel $x_1 = (0.75, 0.6875, 0.921875)$ ve $x_2 = (0.921875, 0.9609375, 0.990234375)$ verir. İki adım sonra hata yaklaşık $0.08$'dir, Jacobi'de ise $0.125$'tir.

Karşı örnek: Gauss-Seidel simetrik bir yöntem değildir. Simetrik $A$ için $M = D - L$ simetrik değildir ve ters sırada yapılan bir tarama başka bir sonuç verir. Bir ileri taramayı bir geri tarama izlerse [simetrik Gauss-Seidel]{.idx} yöntemi elde edilir.

::: proposition prop:itm-gauss-seidel-spd (Pozitif tanımlı matrisler için Gauss-Seidel yakınsar) {lean="none: the proof needs the energy norm of a positive definite matrix and the spectral radius of a matrix, and it is long"}
$A$ gerçek simetrik pozitif tanımlıysa $\rho(G_{GS}) < 1$ olur ve Gauss-Seidel yöntemi her başlangıç için yakınsar.
:::

::: proof
$A$ simetrik olduğundan $U = L^{\mathsf T}$ olur. $a_{ii} = e_i^{\mathsf T} A e_i$ köşegen elemanları pozitiftir. $\lambda$, $G_{GS} = (D - L)^{-1} L^{\mathsf T}$ matrisinin bir özdeğeri ve $v \ne 0$ karmaşık bir özvektörü olsun. O zaman $L^{\mathsf T} v = \lambda (D - L) v$ olur. Soldan $v^{*}$ ile çarpın ve şu tanımları yapın:
$$ \delta = v^{*} D v > 0 , \qquad \alpha = v^{*} L v = a + \mathrm{i} c . $$
$L$ gerçek olduğundan $v^{*} L^{\mathsf T} v = \overline{v^{*} L v} = \bar{\alpha}$ olur, dolayısıyla $\bar{\alpha} = \lambda (\delta - \alpha)$ bulunur. Ayrıca
$$ v^{*} A v = v^{*} (D - L - L^{\mathsf T}) v = \delta - \alpha - \bar{\alpha} = \delta - 2a > 0 , $$
çünkü $A$ pozitif tanımlıdır. Özellikle $\delta - a > a$ olur ve $\delta - \alpha \ne 0$ olur, çünkü $\delta - \alpha = 0$ olsaydı $a = \delta$ ve $\delta - 2a = -\delta < 0$ olurdu. Yani $\lambda = \bar{\alpha} / (\delta - \alpha)$ olur ve şu eşitlik geçerlidir:
$$ \lvert \lambda \rvert^{2} = \frac{a^{2} + c^{2}}{(\delta - a)^{2} + c^{2}} . $$
Pay, paydadan ancak ve ancak $a^{2} < (\delta - a)^{2}$, yani $\delta(\delta - 2a) > 0$ ise küçüktür. İki çarpan da pozitiftir, bu yüzden $\lvert \lambda \rvert < 1$ olur.
:::

## Model problemde hızlar

Model problem için iki spektral yarıçapı da, satır satır sıralamanın bir özelliğinden kesin olarak bulabiliriz. $(i, j)$ noktasının [düzey]{.idx} değeri $s = i + j$ olsun. Sıralamada $(i, j)$'den önce gelen bir komşunun, $(i - 1, j)$ ya da $(i, j - 1)$'in düzeyi $s - 1$'dir. Ondan sonra gelen bir komşunun düzeyi $s + 1$'dir. Yani $L$ her düzeyi bir alttakine, $U$ ise bir üsttekine bağlar.

::: proposition prop:itm-model-rates (Model problemde Jacobi ve Gauss-Seidel) {lean="none: the proof needs all the eigenvalues of the model problem, and this library has only some of them"}
$h = 1/(m + 1)$ olan model problem için, satır satır sıralamada şu eşitlikler geçerlidir:
$$ \rho(G_J) = \cos \pi h , \qquad \rho(G_{GS}) = \cos^{2} \pi h . $$
Daha kesin olarak, $G_{GS}$'nin sıfırdan farklı her özdeğeri, $G_J$'nin bir özdeğerinin karesidir.
:::

::: proof
Jacobi: $G_J = I - \frac{h^{2}}{4} A_2$ matrisinin özvektörleri @prop:itm-laplacian-eigen içindeki $v_{kl}$ vektörleridir ve özdeğerleri şunlardır:
$$ 1 - \sin^{2} \frac{k\pi h}{2} - \sin^{2} \frac{l\pi h}{2} = \frac{\cos k\pi h + \cos l\pi h}{2} , $$
bu eşitlik $2 \sin^{2} t = 1 - \cos 2t$ özdeşliğinden gelir. En büyük mutlak değer $k = l = 1$ ve $k = l = m$ noktalarında $\cos \pi h$'dir, çünkü $\cos m\pi h = -\cos \pi h$.

Gauss-Seidel: $B_L = D^{-1} L$ ve $B_U = D^{-1} U$ alın, böylece $G_J = B_L + B_U$ olur. $t \ne 0$ sayısı için $S_t$, $s$ düzeyindeki bir noktada $t^{s}$ elemanı olan köşegen matris olsun. $S_t^{-1} B_L S_t$ matrisinin $(p, q)$ elemanı $t^{-s_p} (B_L)_{pq} t^{s_q}$'dur. Bu eleman ancak $s_q = s_p - 1$ ise sıfırdan farklıdır ve o zaman $t^{-1} (B_L)_{pq}$'ya eşittir. Aynı şekilde $S_t^{-1} B_U S_t = t B_U$ olur, dolayısıyla şunu buluruz:
$$ S_t^{-1} (B_L + B_U) S_t = t^{-1} B_L + t B_U . $$
Demek ki $t^{-1} B_L + t B_U$, her $t \ne 0$ için $G_J$ ile aynı özdeğerlere sahiptir.

Şimdi $\lambda \ne 0$ olsun ve $t^{2} = \lambda$ olacak şekilde $t$ seçin. $\lambda I - G_{GS} = (D - L)^{-1} \bigl( \lambda (D - L) - U \bigr)$ olduğundan, $\lambda$ sayısı ancak ve ancak $\lambda I - \lambda B_L - B_U$ tekil ise $G_{GS}$'nin özdeğeridir. Yukarıdaki formül $t$ yerine $t^{-1}$ ile uygulanırsa şu eşitlik elde edilir:
$$ \lambda B_L + B_U = t \, (t B_L + t^{-1} B_U) = t \, S_{1/t}^{-1} G_J S_{1/t} , $$
yani $\lambda I - \lambda B_L - B_U$ matrisi $t (t I - G_J)$ ile benzerdir. Dolayısıyla $\lambda \ne 0$ sayısı ancak ve ancak $t$, $G_J$'nin özdeğeri ise $G_{GS}$'nin özdeğeridir. $t = -1$ için formül, $-G_J$'nin $G_J$ ile benzer olduğunu gösterir. Bu yüzden $G_J$'nin özdeğerleri $\pm \mu$ çiftleri hâlinde gelir ve karekök seçimi önemli değildir. Böylece $G_{GS}$'nin sıfırdan farklı özdeğerleri $\mu^{2}$ sayılarıdır ve en büyüğü $\cos^{2} \pi h$'dir.
:::

Düzey özelliğine sahip matrislere [tutarlı sıralı]{.idx} matrisler denir. Önce $i + j$ çift olan bütün noktaları numaralayan kırmızı-siyah sıralama da tutarlı sıralıdır ve sonuç onun için de geçerlidir.

Küçük $h$ için $\cos \pi h \approx 1 - \frac{\pi^{2} h^{2}}{2}$ ve $\cos^{2} \pi h \approx 1 - \pi^{2} h^{2}$ olur. Bir Gauss-Seidel adımı iki Jacobi adımı değerindedir. @eq:itm-steps gereğince sekiz basamak için yaklaşık $3.7/h^{2}$ Jacobi adımı gerekir. $m = 16$, $h = 1/17$ için formül 1073 adım verir. Go kodu artığı $10^{8}$'de birine indirmek için 1064 Jacobi adımı ve 533 Gauss-Seidel adımı alır.

Yöntemler neden yavaştır? @fig:itm-smoothing, tek boyutlu problemde Jacobi'yi gösterir. Burada $G_J = I - \frac{h^{2}}{2} A_1$, $\sin k\pi x$ modunu $\cos k\pi h$ ile çarpar. Hızlı dalgalanmalar birkaç adımda söner. Hatanın $k = 1$ olan pürüzsüz kısmının çarpanı $\cos \pi h \approx 1 - \pi^{2} h^{2}/2$'dir ve bu kısım neredeyse hiç kıpırdamaz.

::: figure fig:itm-smoothing {fig=c1-itm-smoothing width=0.95}
$m = 63$ ve $b = 0$ olan tek boyutlu model problemde Jacobi yöntemi; böylece $x_k$ hatadır. Başlangıç $\sin \pi x + 0.5 \sin 10\pi x + 0.4 \sin 25\pi x$'tir; gri eğri $\sin \pi x$'tir. 5 adım sonra $k = 25$ modunun çarpanı $\cos^{5}(25\pi/64) < 0.01$ olur. 50 adım sonra $k = 10$ modu da kaybolur, ama pürüzsüz mod boyutunun $\cos^{50}(\pi/64) > 0.94$ kadarını korur.
:::

Hatanın pürüzlü kısmını hızla gideren yönteme [düzleştirici]{.idx} denir. [Çok ızgaralı]{.idx} yöntemler, kalan pürüzsüz hatayı, pürüzlü göründüğü daha kaba bir ızgarada düzeltir.

::: pitfall pit:itm-jacobi-high-modes
Jacobi bütün pürüzlü modları sönümlemez. @fig:itm-smoothing içinde $k$'si $m$'ye yakın modların çarpanı $\cos k\pi h \approx -1$'dir. Bu modlar her adımda işaret değiştirir ama boyutlarını korur. Düzleştirici olarak kullanmak için [sönümlü Jacobi]{.idx} yöntemi $x_{k + 1} = x_k + \frac{2}{3} D^{-1}(b - A x_k)$ alınır; bunun $1 - \frac{2}{3}(1 - \cos k\pi h)$ çarpanları, $k > m/2$ olan bütün $k$ için $[-\frac{1}{3}, \frac{1}{3}]$ aralığındadır.
:::

::: check chk:itm-jacobi-gs
1. $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} x = \begin{pmatrix} 3 \\ 3 \end{pmatrix}$ için $x_0 = 0$ noktasından bir Jacobi adımı ve bir Gauss-Seidel adımı yapın.
2. Jacobi taraması neden paralel çalışabilir, satır satır sıralamadaki Gauss-Seidel taraması neden çalışamaz?
3. $h = 1/101$ olan model problem, sekiz basamak için yaklaşık kaç Gauss-Seidel adımı ister?
:::
