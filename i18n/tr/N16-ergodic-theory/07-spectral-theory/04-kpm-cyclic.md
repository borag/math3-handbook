---
title: "Bir çarpma olarak operatör"
source: content/N16-ergodic-theory/07-spectral-theory/04-kpm-cyclic.md
source_hash: "4de2c1c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $U$, bir $H$ Hilbert uzayının üniter bir operatörüdür. Standart bir uzay üzerindeki bir sistem için bu, $T$'nin tersinir olduğu anlamına gelir (@prop:mps-koopman). Bir vektörle ve onun bütün görüntüleriyle başlıyoruz.

::: definition def:kpm-cyclic (Devirli alt uzay)
$U$, $H$ üzerinde üniter ve $f \in H$ olsun. $n \in \mathbb{Z}$ için $U^n f$ vektörlerinin kapalı doğrusal germesi olan $Z(f)$'ye, $U$ için $f$'nin ürettiği **üniter operatörün devirli alt uzayı** (cyclic subspace of a unitary operator) denir.
:::

::: proposition prop:kpm-cyclic (Tek bir devirli alt uzay)
$U$, $H$ üzerinde üniter ve $f \in H$ olsun. Bütün $n \in \mathbb{Z}$ için $W(U^n f) = e_n$ olan yalnız bir üniter $W : Z(f) \to L^2(\mathbb{T}, \sigma_f)$ dönüşümü vardır. Bu dönüşüm $\varphi \in L^2(\sigma_f)$ için $W U W^{-1} \varphi = e_1 \varphi$ eşitliğini sağlar. $h \in Z(f)$ ve $\varphi = Wh$ ise $\sigma_h$'nin $\sigma_f$'ye göre yoğunluğu $\lvert \varphi \rvert^2$'dir.
:::

::: proof
$j, k \in \mathbb{Z}$ için $\langle U^j f, U^k f \rangle = \hat\sigma_f(j - k) = \int e_j \overline{e_k} \, d\sigma_f$'dir. Demek ki $\sum c_j U^j f \mapsto \sum c_j e_j$ sonlu toplamlar üzerinde iyi tanımlıdır, normları korur ve $Z(f)$ üzerinde yalnız bir $W$ izometrisine genişler. Görüntü kümesi kapalıdır ve bütün trigonometrik polinomları içerir. Bunlar $C(\mathbb{T})$ içinde düzgün yoğundur (@cor:sw-trigonometric), $C(\mathbb{T})$ de $L^2(\sigma_f)$ içinde yoğundur (@thm:rmk-cc-dense). Demek ki $W$ örtendir.

$W U (U^n f) = e_{n+1} = e_1 \cdot W(U^n f)$'dir ve doğrusallık ile süreklilik gereğince her $h \in Z(f)$ için $WUh = e_1 Wh$ olur. O zaman $\langle U^n h, h \rangle = \int e_n \lvert \varphi \rvert^2 \, d\sigma_f$'dir ve bu, son iddiadır.
:::

@fig:kpm-cyclic içindeki iki tarafta iç çarpımlar aynıdır. $U$ yalnızca bir izometriyse ispat, $n \ge 0$ olan $U^n f$'ler için işler. O zaman görüntü kümesi, $n \ge 0$ olan $e_n$'lerin kapalı germesidir ve bu, $L^2(\sigma_f)$'den küçük olabilir.

::: figure fig:kpm-cyclic {fig=n16-kpm-cyclic width=0.95}
@ex:kpm-markov örneğindeki Markov kaydırması üzerinde $f = 1_{[1]} - \frac16$ fonksiyonu için $W$ dönüşümü. Solda: $f$, $Uf$ ve $U^2f$'nin bir yol boyunca değerleri. Sağda: bunların $L^2(\sigma_f)$ içindeki $1$, $e_1$ ve $e_2$ görüntüleri (gerçek kısımlar); $\sigma_f$'nin yoğunluğu gri renktedir.
:::

## Birden çok vektör

Hatırlayın: $\nu \ll \sigma$, $\sigma$'nın her sıfır kümesinin $\nu$'nün de bir sıfır kümesi olması demektir; $\nu \perp \sigma$ ise bir $B$ Borel kümesi için $\nu(\mathbb{T} \setminus B) = \sigma(B) = 0$ olması demektir.

::: lemma lem:kpm-sums (Ortogonal devirli alt uzaylar)
$U$, $H$ üzerinde üniter olsun ve $f, g \in H$ için $g \perp Z(f)$ olsun.

1. $Z(f) \perp Z(g)$ ve $\sigma_{f+g} = \sigma_f + \sigma_g$'dir. Aynı biçimde, $h = \sum_j h_j$ yakınsıyorsa ve $Z(h_j)$ uzayları ikişer ikişer ortogonalse $\sigma_h = \sum_j \sigma_{h_j}$'dir.
2. $\sigma_f \perp \sigma_g$ ise $Z(f + g) = Z(f) \oplus Z(g)$'dir.
:::

::: proof
1. $\langle U^j f, U^k g \rangle = \langle U^{j-k}f, g \rangle = 0$'dır. Demek ki $\langle U^n h, h \rangle$ içindeki karışık terimler sıfırdır ve $\langle U^n h, h \rangle = \sum_j \langle U^n h_j, h_j \rangle$'dir. $\lVert h_j \rVert^2$ kütlelerinin toplamı $\lVert h \rVert^2$'dir, dolayısıyla $\sum_j \sigma_{h_j}$, katsayıları $\sigma_h$'ninkiler olan sonlu bir ölçüdür.
2. $W_f$ ve $W_g$, @prop:kpm-cyclic önermesindeki dönüşümler olsun. $\varphi \in L^2(\sigma_f + \sigma_g)$ için $V\varphi = W_f^{-1}\varphi + W_g^{-1}\varphi$ olsun. O zaman $\lVert V\varphi \rVert^2 = \int \lvert \varphi \rvert^2 \, d\sigma_f + \int \lvert \varphi \rvert^2 \, d\sigma_g$'dir, dolayısıyla $V$ bir izometridir. $V$, $e_n$'yi $U^n(f + g)$'ye götürür, dolayısıyla görüntü kümesi $Z(f + g)$'dir. $\sigma_f(\mathbb{T} \setminus B) = \sigma_g(B) = 0$ olan bir $B$ seçin. O zaman $V1_B = f$'dir. Demek ki $Z(f + g)$, $f$ ile $g$'yi ve onlarla birlikte $Z(f) \oplus Z(g)$'yi içerir. Öbür kapsama, $f + g \in Z(f) \oplus Z(g)$ olduğu için geçerlidir.
:::

::: definition def:kpm-maximal (Maksimal spektral tip)
$U$, $H$ üzerinde üniter olsun. Bütün $h \in H$ için $\sigma_h \ll \sigma_f$ ise bir $f \in H$ vektörü maksimal tiptedir. O zaman, $\mathbb{T}$ üzerinde sıfır kümeleri $\sigma_f$'ninkilerle aynı olan ölçülerin sınıfına, $U$'nun **maksimal spektral tip**i (maximal spectral type) denir.
:::

Bu sınıf, maksimal tipteki bütün vektörler için aynıdır.

::: lemma lem:kpm-maximal (Maksimal tipteki vektörler)
$U$, ayrılabilir bir $H$ Hilbert uzayı üzerinde üniter olsun. Her $h \in H$ için, $h \in Z(f)$ olan, maksimal tipte bir $f$ vektörü vardır.
:::

::: proof
*Bir vektör.* $d_1, d_2, \dots$, $H$ içinde yoğun olsun. $h_1 = d_1$ olsun ve $j \ge 2$ için $h_j$, $d_j$ eksi onun $K_j = Z(h_1) \oplus \dots \oplus Z(h_{j-1})$ üzerine izdüşümü olsun. $Z(h_j)$ uzayları @lem:kpm-sums gereğince ikişer ikişer ortogonaldir. Hepsinin toplamı her $d_j$'yi içerir, dolayısıyla kapanışı $H$'dir. $f_0 = \sum c_j h_j$ yakınsayacak biçimde $c_j > 0$ sayıları seçin. $k_j \in Z(h_j)$ ile $h = \sum k_j$ olsun. @lem:kpm-sums ve @prop:kpm-cyclic gereğince, $\sigma_{k_j} \ll \sigma_{h_j}$ olmak üzere $\sigma_h = \sum \sigma_{k_j}$ ve $\sigma_{f_0} = \sum c_j^2 \sigma_{h_j}$'dir. Demek ki $\sigma_h \ll \sigma_{f_0}$'dır.

*Verilen bir $h$ ile.* $p \in Z(h)$ ve $g \perp Z(h)$ ile $f_0 = p + g$ yazın. @thm:radn-lebesgue-decomposition gereğince, $\sigma_h(B) = 0$ ve $1_{\mathbb{T} \setminus B} \, \sigma_g \ll \sigma_h$ olan bir $B$ Borel kümesi vardır. $g' \in Z(g)$, $L^2(\sigma_g)$ içindeki görüntüsü $1_B$ olan vektör olsun; o zaman $\sigma_{g'} = 1_B \, \sigma_g$'dir. $f = h + g'$ olsun. $\sigma_h$ ve $\sigma_{g'}$ ölçüleri karşılıklı tekildir, dolayısıyla @lem:kpm-sums lemmasının 2. maddesi gereğince $h \in Z(f)$'dir. 1\. madde gereğince $\sigma_f = \sigma_h + 1_B \, \sigma_g$'dir. $\sigma_f$'nin bir sıfır kümesi $\sigma_h$'nin, dolayısıyla $\sigma_p$'nin ve $1_{\mathbb{T} \setminus B} \, \sigma_g$'nin de bir sıfır kümesidir; ayrıca $1_B \, \sigma_g$'nin bir sıfır kümesidir. Demek ki $\sigma_{f_0} = \sigma_p + \sigma_g$'nin bir sıfır kümesidir. Buna göre $f$ maksimal tiptedir.
:::

::: theorem thm:kpm-spectral-theorem (Çarpmalar olarak üniter operatörler)
$U$, ayrılabilir bir $H \ne 0$ Hilbert uzayının üniter bir operatörü olsun. $H$ içinde, bazıları $0$ olabilen ve şu koşulları sağlayan $f_1, f_2, \dots$ vektörleri vardır:
$$ H = Z(f_1) \oplus Z(f_2) \oplus \cdots , \qquad \sigma_{f_1} \gg \sigma_{f_2} \gg \sigma_{f_3} \gg \cdots . $$ {#eq:kpm-spectral-theorem}
Demek ki $U$, $\bigoplus_n L^2(\mathbb{T}, \sigma_{f_n})$ üzerindeki $(\varphi_n) \mapsto (e_1 \varphi_n)$ operatörüne üniter olarak denktir.
:::

::: proof
$d_1, d_2, \dots$, $H$ içinde yoğun ve $H_1 = H$ olsun. Devirli alt uzayları ikişer ikişer ortogonal olan $f_1, \dots, f_{n-1}$ vektörlerinin elimizde olduğunu varsayalım. $H_n$, $Z(f_1) \oplus \dots \oplus Z(f_{n-1})$'in ortogonal tümleyeni olsun. $U$ ve $U^{-1}$ operatörleri onu korur, dolayısıyla $U$, $H_n$ üzerinde üniterdir. $P_n$, $H_n$ üzerine izdüşüm olsun. $H_n$ ve $P_n d_n$ vektörü için @lem:kpm-maximal gereğince, $H_n$ içinde maksimal tipte olan ve $P_n d_n \in Z(f_n)$ koşulunu sağlayan bir $f_n \in H_n$ vardır.

$d_n - P_n d_n$ vektörü $Z(f_1) \oplus \dots \oplus Z(f_{n-1})$'in, $P_n d_n$ ise $Z(f_n)$'nin içindedir. Demek ki bütün $Z(f_n)$'lerin kapalı toplamı her $d_n$'yi içerir ve $H$'ye eşittir. $f_{n+1}$ vektörü $H_{n+1} \subseteq H_n$ içindedir ve $f_n$, $H_n$ içinde maksimal tiptedir. Demek ki $\sigma_{f_{n+1}} \ll \sigma_{f_n}$'dir. Son iddia, her $f_n$ için @prop:kpm-cyclic önermesidir.
:::

$\sigma_{f_n}$ ölçülerinin sınıfları yalnızca $U$'ya bağlıdır. Queffélec'in kitabında, Bölüm 2'de bir ispat vardır [@queffelec2010] ve bu bölümün hiçbir ispatı bunu kullanmaz. Demek ki iki üniter operatör, ancak ve ancak sınıf listeleri aynıysa üniter olarak denktir. Karşıtı için $\sigma$ ile $\tau$'nun sıfır kümeleri aynı olsun. $\frac{d\sigma}{d\tau}$ yoğunluğunun kareköküyle çarpma, $L^2(\sigma)$'dan $L^2(\tau)$'ya üniter bir dönüşümdür ve $e_1$ ile çarpmayla değişmelidir. Teorem her tersinir standart sisteme uygulanır, çünkü o zaman $L^2(\mu)$ ayrılabilirdir (@thm:rmk-cc-dense, @cor:sw-separable).

::: example ex:kpm-rotation-spectrum (Dönmeler)
$\alpha$ irrasyonel ve $f = \sum_k 2^{-\lvert k \rvert} e_k$ olsun. O zaman $\sigma_f = \sum_k 4^{-\lvert k \rvert} \delta_{k\alpha}$'dır ve $k\alpha$ noktaları birbirinden farklıdır. $k\alpha$ noktasının $L^2(\sigma_f)$ içindeki göstergesi $2^{-\lvert k \rvert}e_k$'ye karşılık gelir, dolayısıyla tek bir devirli alt uzay yeter: $Z(f) = L^2(\mathbb{T})$. $\alpha = \frac14$ için $1, i, -1, -i$ özdeğerlerinin özuzayları sonsuz boyutludur. O zaman bütün $\sigma_{f_n}$'lerin sıfır kümeleri $\delta_0 + \delta_{1/4} + \delta_{1/2} + \delta_{3/4}$'ünkilerdir.
:::

::: check chk:kpm-cyclic
1. $H = \mathbb{C}^2$ ve $U = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ olsun. $Z(f) = H$ olan bir $f$ vektörü ve onun $\sigma_f$ ölçüsünü bulun.
2. $\mathbb{C}^2$ üzerinde $U = 1$ için böyle bir vektör var mıdır? @thm:kpm-spectral-theorem teoreminin ölçülerini verin.
3. @thm:kpm-spectral-theorem teoreminin ispatı, $H$'nin ayrılabilir olmasını nerede kullanır?
:::
