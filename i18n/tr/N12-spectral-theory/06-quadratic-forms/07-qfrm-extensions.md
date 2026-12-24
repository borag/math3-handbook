---
title: "Başka genişlemeler"
source: content/N12-spectral-theory/06-quadratic-forms/07-qfrm-extensions.md
source_hash: "cbf720bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İfadesi aynı, tanım kümesi daha büyük olan kapalı formlar başka öz-eşlenik genişlemeler verir (@fig:qfrm-extensions).

::: example ex:qfrm-interval-forms (Bir ifade için üç form)
$L^2(0, 1)$ üzerinde ifadesi $\int_0^1 |u'|^2$ olan üç formu ele alın.

1. *Dirichlet.* $H_0^1(0, 1)$ üzerinde $q_D(u) = \int_0^1 |u'|^2$. Operatörü, @ex:qfrm-friedrichs-interval gereğince $A_D$'dir.
2. *Neumann.* $H^1(0, 1)$ üzerinde $q_N(u) = \int_0^1 |u'|^2$. Form normu, $H^1(0, 1)$ üzerindeki kapalı $-i \frac{d}{dx}$ operatörünün grafik normudur, dolayısıyla $q_N$ kapalıdır. Bütün $u \in H^1(0, 1)$ için $q_N(u, v) = \langle u, f \rangle$ ise $u \in C_c^\infty(0, 1)$ almak $-v'' = f$ verir, dolayısıyla $v \in H^2(0, 1)$'dir (@lem:sadj-weak-derivative) ve genel $u$ için kısmi integrasyondan $\overline{u(1)} v'(1) - \overline{u(0)} v'(0) = 0$ kalır: bu, $v'(0) = v'(1) = 0$ doğal koşuluyla, @sec:sadj-extensions kısmının Neumann operatörüdür.
3. *Robin.* Gerçek $h$ için, $H^1(0, 1)$ üzerinde $q_h(u) = \int_0^1 |u'|^2 + h \big( |u(0)|^2 + |u(1)|^2 \big)$. @eq:ubd-ftc gereğince $x \le \delta \le 1$ için $|u(0)| \le |u(x)| + \delta^{1/2} \lVert u' \rVert$'dür ve $x \in [0, \delta]$ üzerinden ortalama almak $|u(0)|^2 \le 2\delta \lVert u' \rVert^2 + \frac{2}{\delta} \lVert u \rVert^2$ verir. $2\delta = \varepsilon$ ile şu geçerlidir:
$$ |u(0)|^2 \le \varepsilon \lVert u' \rVert^2 + \frac{4}{\varepsilon} \lVert u \rVert^2 \qquad (0 < \varepsilon \le 2) , $$ {#eq:qfrm-trace-bound}
ve aynısı $1$'de de geçerlidir. $|h| \ge \frac18$ için $\varepsilon = 1 / (4|h|)$ ile $q_h(u) \ge \frac12 \lVert u' \rVert^2 - 32 h^2 \lVert u \rVert^2$, $|h| < \frac18$ için $\varepsilon = 2$ ile $q_h(u) \ge \frac12 \lVert u' \rVert^2 - 4|h| \lVert u \rVert^2$'dir; iki durumda da $q_h(u) \ge -(32 h^2 + 1) \lVert u \rVert^2$'dir. Demek ki $q_h$ alttan sınırlıdır, form normu $H^1(0, 1)$'inkine denktir ve $q_h$ kapalıdır. 2. maddedeki gibi kısmi integrasyondan $\overline{u(1)} (v'(1) + h v(1)) - \overline{u(0)} (v'(0) - h v(0)) = 0$, yani @sec:sadj-extensions kısmının $v'(0) = h v(0)$ ve $v'(1) = -h v(1)$ Robin koşulları kalır.

$h \ge 0$ için formlar sıralıdır: $H_0^1(0, 1)$ üzerinde $q_D = q_h$ ve $H^1(0, 1)$ üzerinde $q_h \ge q_N$'dir. @thm:qfrm-representation teoreminin 1. maddesi gereğince $0 = \lambda_1(q_N) \le \lambda_1(q_h) \le \lambda_1(q_D) = \pi^2$'dir ve $\lambda_1(q_h)$, $h$ ile artar. @alg:sadj-robin-eigenvalues gereğince $\lambda_1(q_h)$, $h = 10$ için $6.9047$ ve $h = 100$ için $9.4865$'tir.
:::

::: figure fig:qfrm-extensions {fig=n12-qfrm-extensions width=0.95}
$C_c^\infty(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'nin öz-eşlenik genişlemelerinin, $L^2$'de normalleştirilmiş birinci özfonksiyonları. (a) $\sqrt 2 \sin \pi x$ Dirichlet fonksiyonu, $h = 1$ ve $h = 10$ için Robin fonksiyonları ve Neumann sabiti $1$. (b) Krein genişlemesi: $0$ özdeğerinin iki özfonksiyonu $1$ ve $\sqrt{12} (x - \frac12)$'dir.
:::

Bir $R$ kutusunda, sınıra kadar pürüzsüz olan fonksiyonlar üzerindeki $\int_R |\nabla u|^2 + h \int_{\partial R} |u|^2 \, dS$ Robin formu kapatılabilirdir: bir eksene paralel her doğru parçası üzerinde @eq:qfrm-trace-bound, $\int_{\partial R} |u|^2$'yi $\varepsilon \lVert \nabla u \rVert^2 + C_\varepsilon \lVert u \rVert^2$ ile sınırlar. Bu yüzden $\varepsilon |h| \le \frac12$ ile form normu, $H^1(R)$'nin $(\lVert \nabla u \rVert^2 + \lVert u \rVert^2)^{1/2}$ normuna denktir, dolayısıyla sınır terimi bu fonksiyonların $H^1(R)$'deki kapanışına sürekli olarak genişler ve genişletilmiş form orada kapalıdır. $\varphi_j$, $(0, a_j)$'nin $\lambda_j$ özdeğerli bir Robin özfonksiyonuysa, $v(x) = \prod_j \varphi_j(x_j)$ kısmi integrasyon gereğince $q(u, v) = \langle u, (\lambda_1 + \cdots + \lambda_n) v \rangle$ eşitliğini sağlar ve @thm:qfrm-representation teoreminin 4. maddesi $v$'yi bir özfonksiyon yapar.

## En küçük genişleme

Öz-eşlenik $B, C \ge 0$ için, $q_B$ ve $q_C$ kapalı formlar olmak üzere, $Q(C) \subset Q(B)$ ise ve $u \in Q(C)$ için $q_B(u) \le q_C(u)$ ise $B \le C$ yazın.

::: theorem thm:qfrm-krein (Krein genişlemesi)
$S$, $S \ge c > 0$ olan yoğun tanımlı simetrik bir operatör olsun. $S$'nin öyle bir öz-eşlenik $A_K \ge 0$ genişlemesi vardır ki $S$'nin her öz-eşlenik $B \ge 0$ genişlemesi $A_K \le B \le A_F$ eşitsizliğini sağlar. Tanım kümesi $D(A_K) = D(\bar S) + \ker S^*$ doğrudan toplamıdır ve $A_K (x + k) = \bar S x$'tir.
:::

Bu operatöre $S$'nin **Krein genişlemesi** (Krein extension) denir [@krein1947]; teoremi ispatlamıyoruz. $S$'nin negatif olmayan öz-eşlenik genişlemeleri tam olarak $A_K$ ile $A_F$ arasındaki operatörlerdir ve $\ker A_K = \ker S^*$'dır.

::: example ex:qfrm-krein-interval (Bir aralık üzerinde Krein genişlemesi)
$C_c^\infty(0, 1)$ üzerinde, $S \ge \pi^2$ ile $S = -\frac{d^2}{dx^2}$ olsun. @sec:sadj-extensions gereğince $D(\bar S)$, $u(0) = u'(0) = u(1) = u'(1) = 0$ olan $u \in H^2(0, 1)$'lerin kümesidir ve $\ker S^*$, $1$ ve $x$ tarafından gerilir. $s \in D(\bar S)$ ile bir $s + a + b x$ fonksiyonu için $u'(0) = u'(1) = b = u(1) - u(0)$'dır, dolayısıyla şu geçerlidir:
$$ D(A_K) = \{ u \in H^2(0, 1) : u'(0) = u'(1) = u(1) - u(0) \} , $$
iki tarafın da $H^2(0, 1)$'deki koboyutu $2$'dir. $0$ özdeğerinin özfonksiyonları $1$ ve $x$'tir. Çift olan öteki özfonksiyonlar, özdeğerleri $4\pi^2 j^2$ olan $\cos 2\pi j (x - \frac12)$'lerdir; tek olanlar ise $\tan \frac k2 = \frac k2$ olan $\sin k (x - \frac12)$'lerdir ve bunların birincisi $k \approx 8.9868$'dedir. Demek ki spektrum $0, 0, 39.478, 80.763, 157.914$ ile başlar, $A_F = A_D$'ninki ise $\pi^2$'de başlar (@fig:qfrm-friedrichs).
:::

## Robin özdeğerlerini hesaplamak

Form, @alg:sadj-robin-eigenvalues algoritmasının Robin özdeğerlerini, özfonksiyonlar için bir formül olmadan hesaplar. $x_i = i/N$ olmak üzere, $[0, 1]$ üzerinde sürekli ve her $[x_{i-1}, x_i]$ üzerinde doğrusal olan fonksiyonlar $H^1(0, 1)$'dedir. Şapka fonksiyonları tabanında form ve iç çarpım, $K$ katılık matrisi ve $M$ kütle matrisidir. $\ell = 1/N$ ile şunlar geçerlidir:
$$ K = \frac1\ell \operatorname{tridiag}(-1, 2, -1) + h (E_{00} + E_{NN}) , \qquad M = \frac\ell6 \operatorname{tridiag}(1, 4, 1) , $$
şu farkla ki birinci matrisin iki köşe elemanı $1/\ell$, $M$'ninkiler ise $\ell/3$'tür; burada $E_{ii}$ matris birimidir. Bölüm 9'un Ritz ilkesi gereğince $K x = \lambda M x$'in özdeğerleri Robin özdeğerleri için üst sınırlardır.

::: algorithm alg:qfrm-robin (Sonlu elemanlarla Robin özdeğerleri)
1. girdi: $h$ parametresi, aralıkların $N$ sayısı, özdeğerin $k$ indisi, bir $\tau$ toleransı
2. $K$ ve $M$'nin köşegenlerini yukarıdaki gibi, $N + 1$ boyutunda kurun
3. $\operatorname{count}(\sigma)$'yı tanımlayın: üç köşegenli $K - \sigma M$ matrisinin $L D L^T$ ayrışımını $d_0 = a_0$ ve $d_i = a_i - b_{i-1}^2 / d_{i-1}$ ile yürütün ve $d_i < 0$ olanların sayısını döndürün
4. $\mathrm{lo} = -32 h^2 - 1$ ve $\mathrm{hi} = 1$ olsun; $\operatorname{count}(\mathrm{hi}) \ge k$ olana dek $\mathrm{hi}$'yi iki katına çıkarın
5. $\mathrm{hi} - \mathrm{lo} > \tau$ olduğu sürece: $\sigma = (\mathrm{lo} + \mathrm{hi})/2$ olsun; $\operatorname{count}(\sigma) \ge k$ ise $\mathrm{hi} = \sigma$, değilse $\mathrm{lo} = \sigma$ alın
6. $k$-inci Robin özdeğeri için, $\tau$ farkıyla, bir üst sınır olan $\mathrm{hi}$'yi döndürün
:::

Sylvester eylemsizlik yasası gereğince $K - \sigma M$'nin negatif pivotlarının sayısı, $K x = \lambda M x$'in $\sigma$'nın altındaki özdeğerlerinin sayısıdır. Şapka fonksiyonları $H^1(0, 1)$'de olduğundan bu özdeğerler en az formun $-32 h^2 - 1$ sınırı kadardır.

```go file=examples/N12/forms/forms.go region=robinfem
lo, hi := -32*h*h-1, 1.0
for RobinCount(h, n, hi) < k {
    hi *= 2
}
for hi-lo > tol {
    s := (lo + hi) / 2
    if RobinCount(h, n, s) >= k {
        hi = s
    } else {
        lo = s
    }
}
return hi
```

$h = 10$ için birinci özdeğer $6.90468$'dir ve kod $N = 16, 32, 64, 128$ için $6.92022$, $6.90856$, $6.90565$ ve $6.90492$ verir: $N$ her iki katına çıktığında hata yaklaşık dörtte birine iner.

::: check chk:qfrm-extensions
1. @ex:qfrm-krein-interval örneğinin Krein formunun $D(A_K)$ üzerinde $\int_0^1 |u'|^2 - |u(1) - u(0)|^2$ olduğunu ve $\ge 0$ olduğunu gösterin.
2. Neumann koşulu $q_N$'nin form tanım kümesinde neden görünmez, Dirichlet koşulu ise $q_D$'ninkinde neden görünür?
:::
