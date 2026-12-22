---
title: Çözümler
source: content/C3-numerical-linear-algebra/13-preconditioning/solutions.md
source_hash: "062e1fce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pcd-opening
1. $M = 4I$, yani $z_k = r_k / 4$. $1/4$ çarpanı $\beta_k$ içinde sadeleşir ve $\alpha_k$ içinde geri alınır, bu yüzden $x_k$ aynı kalır.
2. $\sqrt{103.1 / 9.96} \approx 3.2$.
3. $M = A$ ile yapılan bir çözüm, başladığımız problemin kendisidir.
:::

::: answer chk:pcd-forms
1. $\langle x, y \rangle = x^{\mathsf T} M^{-1} y$ içinde, @prop:pcd-pcg gereğince.
2. Sağdan ön koşullandırma (@prop:pcd-left-right-norms).
3. $z_j = M_j^{-1} v_j$ vektörleri. Sabit bir $M$ ile bir çözüm daha $x_k = M^{-1} V_k y_k$ değerini verir.
:::

::: answer chk:pcd-equivalence
1. $\kappa(M^{-1} A) \le 4 / 0.5 = 8$.
2. $i$ ve $j$ satırlarından oluşan $2 \times 2$ esas alt matris pozitif tanımlıdır, bu yüzden $\hat{a}_{ij}^{2} < \hat{a}_{ii} \hat{a}_{jj} = 1$.
3. $S$ köşegen ve pozitif olsun. $S T S$ matrisinin köşegeni $S^{2} D_T$ olur, bu yüzden $(S^{2} D_T)^{-1/2} S T S (S^{2} D_T)^{-1/2} = D_T^{-1/2} T D_T^{-1/2}$.
:::

::: answer chk:pcd-incomplete
1. Düzey $0 + 0 + 1 = 1$.
2. Atılan her güncelleme kendi satırının köşegenine gider, bu yüzden $R$ matrisinin her satırının toplamı sıfırdır ve $R e = 0$.
3. Bu bir Z-matris değildir: $a_{14} = 2 > 0$.
:::

::: answer chk:pcd-splitting
1. @eq:pcd-ssor-factor içindeki $\check{L}$.
2. 1 merkezli, yarıçapı $0.5^{3} = 0.125$ olan diskte.
3. $\lVert A M - I \rVert_F^{2}$, her sütun için bir terimden oluşan bir toplamdır ve $j$ sütununun terimi yalnızca $m_j$'ye bağlıdır.
:::

::: answer chk:pcd-saddle
1. $m = 8$. Blok ayrışımı, $K$ matrisinin $\operatorname{diag}(A, -S)$ ile bir eş dönüşümüdür ve Sylvester'ın eylemsizlik yasası $m$ tane negatif özdeğer sayar.
2. $\varphi = (1 + \sqrt{5})/2$ ile $\varphi / (\varphi - 1) = \varphi^{2} \approx 2.618$, çünkü $\varphi - 1 = 1/\varphi$.
3. $S$ için $A$ ile $m$ çözüm gerekir ve $S$ yoğun bir $m \times m$ matristir. Bunun maliyeti çözümün kendisi kadardır.
:::

::: answer chk:pcd-next
1. Her adımda bilginin global olarak değiş tokuş edilmesi. Bu, $\kappa$ üzerindeki sınırı alt bölge sayısından bağımsız kılar.
2. Sabit bir doğrusal dönüşümdür. Düzgünleştirme simetrik ve yakınsak olduğunda simetrik pozitif tanımlıdır.
3. Jacobi, polinom ön koşullandırıcılar ve seyrek yaklaşık tersler.
:::

## Çözümler

::: solution exr:pcd-pcg-hand
1. $z_0 = (1/4, 2/3)$, $r_0^{\mathsf T} z_0 = 19/12$, $A p_0 = (5/3, 9/4)$ ve $p_0^{\mathsf T} A p_0 = 23/12$, yani $\alpha_0 = 19/23$. PCG $n = 2$ adımda biter, bu yüzden $x_2 = A^{-1} b = (1/11, 7/11)$.
2. $r_1 = b - \alpha_0 A p_0 = (-26/69, 13/92)$ ve $r_0^{\mathsf T} M^{-1} r_1 = -26/276 + 26/276 = 0$.
:::

::: solution exr:pcd-scaling-2x2
$A$ matrisinin özdeğerleri $(101 \pm \sqrt{9805})/2$'dir, yani 100.0101 ve 0.9899. Dolayısıyla $\kappa(A) \approx 101.03$. Ölçeklenmiş matrisin köşegeni birdir, köşegen dışı elemanı $1/10$'dur ve özdeğerleri 1.1 ile 0.9'dur, yani $\kappa = 11/9$. $q = 2$ ile teorem yalnızca $\kappa(E A E) \ge 0.611$ verir ve bu, $\kappa \ge 1$'den daha azını söyler. Aslında $2 \times 2$ bir matris için eşit köşegen elemanları en iyisidir. $2 \times 2$ bir simetrik pozitif tanımlı matris için $\kappa + 1/\kappa + 2 = \operatorname{tr}^{2} / \det$ olur, bu yüzden $\kappa$, $\operatorname{tr}^{2} / \det$ ile birlikte büyür. $E A E$ matrisinin determinantı $e_1^{2} e_2^{2}$ çarpanı farkıyla sabittir ve $a_{11} e_1^{2} + a_{22} e_2^{2}$ izi, çarpım sabitken iki terim eşit olduğunda en küçüktür.
:::

::: solution exr:pcd-ic0-tridiagonal
Yok etmenin $k$. adımı yalnızca $(k + 1, k + 1)$ elemanını, $l_{k + 1, k} u_{k, k + 1}$ aracılığıyla değiştirir. İki konum da desenin içindedir, bu yüzden hiçbir güncelleme atlanmaz. Dolayısıyla IC(0), kesin ayrışıma eşittir ve simetrik pozitif tanımlı bir matris için bu ayrışım Cholesky'dir. Hiçbir konumda dolgu oluşmaz.
:::

::: solution exr:pcd-breakdown
Satır 2: $l_{21} = -2/3$, $u_{22} = 3 - 4/3 = 5/3$ ve $(2, 4)$ konumundaki $4/3$ dolgusu atılır. Satır 3: $l_{32} = -6/5$, $u_{33} = 3 - 12/5 = 3/5$, $u_{34} = -2$. Satır 4: $l_{41} = 2/3$, $(4, 2)$ konumundaki $4/3$ dolgusu atılır, köşegen $3 - 4/3 = 5/3$ olur, sonra $l_{43} = -10/3$ ve $u_{44} = 5/3 - 20/3 = -5$. $v = (1, \sqrt{2}, 1, 0)$ için $A v = (3 - 2\sqrt{2}, 3\sqrt{2} - 4, 3 - 2\sqrt{2}, 0) = (3 - 2\sqrt{2}) v$.
:::

::: solution exr:pcd-three-eigenvalues
$K$ matrisinin satırları $(1, 0, 1)$, $(0, 1, 0)$ ve $(1, 0, 0)$'dır, $S = B A^{-1} B^{\mathsf T} = 1$ ve $P = I$. İkinci koordinat, özdeğeri 1 ve özvektörü $(0, 1, 0)$ olarak ayrılır. Bu özvektör $B$ matrisinin sıfır uzayını gerer. Birinci ve üçüncü koordinatlar $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ matrisini verir ve $\lambda^{2} - \lambda - 1 = 0$ olur.
:::

::: solution exr:pcd-left-right
1. $\lVert r_k \rVert \le \lVert M \rVert \lVert M^{-1} r_k \rVert \le \lVert M \rVert \epsilon \lVert M^{-1} b \rVert \le \lVert M \rVert \lVert M^{-1} \rVert \epsilon \lVert b \rVert$.
2. İki yaklaşık çözüm de $x = t M^{-1} b = t (1, 1/2)$ biçimindedir. Sağdan ön koşullandırma $(1 - t)^{2} + (1 - t/2)^{2}$ ifadesini en küçük yapar, yani $t = 6/5$. Soldan ön koşullandırma $(1 - t)^{2} + (1 - t/2)^{2} / 4$ ifadesini en küçük yapar, yani $t = 18/17$.
:::

::: solution exr:pcd-neumann
$B = D^{1/2} (I - D^{-1} A) D^{-1/2}$ matrisi $I - D^{-1} A$ matrisine benzerdir. Bu matrisin $i$ satırının mutlak toplamı $\sum_{j \ne i} \lvert a_{ij} \rvert / a_{ii} < 1$ olur, bu yüzden $\rho(B) \le \lVert I - D^{-1} A \rVert_\infty < 1$. $k = 2$ için $p_2 = I + B = 2I - D^{-1/2} A D^{-1/2}$ olur ve $A$ için bir ön koşullandırıcı olarak bu, $M^{-1} = 2 D^{-1} - D^{-1} A D^{-1}$ demektir.
:::

::: solution exr:pcd-spai-columns
İspat, @prop:pcd-spai-columns önermesinin ispatıdır. Üç köşegenli matris için $J_j = \{ j - 1, j, j + 1 \}$ ve $I_j = \{ j - 2, \dots, j + 2 \}$ olur, bu yüzden her problem $5 \times 3$ boyutundadır.
:::

::: solution exr:pcd-split-symmetric
$(C^{-1} A C^{-\mathsf T})^{\mathsf T} = C^{-1} A^{\mathsf T} C^{-\mathsf T}$ aynı matristir ve $y = C^{-\mathsf T} x \ne 0$ için $x^{\mathsf T} C^{-1} A C^{-\mathsf T} x = y^{\mathsf T} A y > 0$. $M = \operatorname{diag}(1, 2)$ ve $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ için $M^{-1} A$ matrisinin satırları $(2, 1)$ ve $(1/2, 1)$'dir. Son olarak $\langle M^{-1} A x, y \rangle_M = x^{\mathsf T} A y = \langle x, M^{-1} A y \rangle_M$.
:::

::: solution exr:pcd-ilu1-diagonal
$(i, j)$ konumundaki düzey 1 elemanı, ikisi de düzey 0 olan $l_{ik} u_{kj}$ çarpımından gelir. Yani $i$ ve $j$, $k$'nin daha büyük indisli komşularıdır. Doğal sırada bunlar $k + 1$ ve $k + m$'dir. Dolayısıyla dolgu $(k + m, k + 1)$ konumundadır, yani $L$ içinde $m - 1$ uzaklığındaki köşegendedir. Bu dolgu, $k$ ızgaranın son sütununda ya da son satırında olmadığında vardır ve geriye $(m - 1)^{2}$ nokta kalır. $m = 8$ için bu 49'dur.
:::

::: solution exr:pcd-equivalence-proof
$M^{-1/2} A M^{-1/2}$ simetriktir, bu yüzden $A x = \lambda M x$ denkleminin $x_i^{\mathsf T} M x_j = \delta_{ij}$ olan $x_1, \dots, x_n$ özvektörleri ve $M^{-1} A$ matrisinin özdeğerleri olan gerçek $\lambda_i$ değerleri vardır. $x = \sum c_i x_i$ için $x^{\mathsf T} A x = \sum \lambda_i c_i^{2}$ ve $x^{\mathsf T} M x = \sum c_i^{2}$ olur. Böylece bölüm $[\lambda_{\min}, \lambda_{\max}]$ aralığındadır ve iki ucu da alır.
:::

::: solution exr:pcd-van-der-sluis
İspat metindedir. Pozitif tanımlılık $\lvert \hat{a}_{ij} \rvert < 1$ ve $\lambda_{\min}(B) > 0$ sonucunu verir. Bir satırdaki sıfır olmayan elemanların sayısı üzerindeki sınır $\lVert \hat{A} \rVert_\infty \le q$ sonucunu verir.
:::

::: solution exr:pcd-meijerink
Köşegen dışı elemanları atmak kesin baskınlığı korur. $S$ kesin baskın olsun, $a = s_{11} > 0$ olsun ve Schur tümleyeni elemanları $t_{ij} = s_{ij} - s_{i1} s_{1j} / a$ olsun. O zaman $t_{ii} - \sum_{j \ne i} \lvert t_{ij} \rvert \ge s_{ii} - \sum_{j \ne i, 1} \lvert s_{ij} \rvert - \lvert s_{i1} \rvert \sum_{j \ne 1} \lvert s_{1j} \rvert / a$ olur. Son toplam $a$'dan küçüktür, bu yüzden sınır en az $s_{ii} - \sum_{j \ne i} \lvert s_{ij} \rvert > 0$ olur. $i \ne j$ için $s_{i1} s_{1j} \ge 0$ olduğundan $t_{ij} \le s_{ij} \le 0$ olur ve Schur tümleyeni yine bir Z-matristir. Böylece her pivot pozitiftir ve Z-matrisin işaretleri $L$ ile $U$'ya taşınır.
:::

::: solution exr:pcd-saddle-three
İspat metindedir. $P = \operatorname{diag}(A, -S)$ için @eq:pcd-saddle-eig denkleminin ikincisi $B u = -\lambda S v$ olur. $\lambda \ne 1$ için bu, $1/(\lambda - 1) = -\lambda$ yani $\lambda^{2} - \lambda + 1 = 0$ verir ve kökler $(1 \pm \sqrt{3} i)/2$'dir.
:::

::: solution exr:pcd-mic-order
$c = 0$ alın. MIC'te $R = L U - A$ matrisinin köşegen dışı elemanları negatif değildir ve satır toplamları sıfırdır. Dolayısıyla $-R$ ağırlıklı bir çizge Laplasyenidir, $x^{\mathsf T} R x \le 0$ olur ve $M^{-1} A$ matrisinin özdeğerleri en az 1'dir. Satır toplamı koşulu, $A$'nın da küçük olduğu pürüzsüz vektörlerde $R$'yi küçük yapar. Gustafsson, pivotların köşegen dışı elemanlara fazla yaklaşmasını önleyen pertürbasyonun yardımıyla $-x^{\mathsf T} R x \le C h^{-1} x^{\mathsf T} M x$ sınırını elde eder. Böylece $\lambda_{\max}(M^{-1} A) \le 1 + C h^{-1}$ olur.
:::

::: solution exr:pcd-survey
Benzi, çarpımlarla uygulanan ve paralel makinelere uygun olan, çarpanlara ayrılmış yaklaşık tersleri, yani $A^{-1} \approx Z D^{-1} W^{\mathsf T}$ biçimindekileri anlatır. Ayrıca bağımsız kümelerle yeniden sıralayan ve bir Schur tümleyeni üzerinde özyinelemeli olarak işleyen çok düzeyli ILU yöntemlerini anlatır. Bunlar, tek düzeyli ILU'nun yetersiz kaldığı büyük yapısız problemler için tasarlanmıştır.
:::

::: solution exr:pcd-compute
Program, $m = 15, 31, 63, 127$ için şu sayıları verir: ön koşullandırıcısız ve Jacobi ile 27, 58, 118, 237; SSOR ile 16, 23, 34, 49; IC(0) ile 16, 29, 51, 99; MIC ile 16, 24, 36, 54. Ön koşullandırıcısız, Jacobi ve IC(0) sayıları, $h$ yarıya indikçe $h^{-1}$ gibi yaklaşık iki katına çıkar. SSOR ve MIC yaklaşık 1.5 çarpanıyla, yani $\sqrt{2}$'ye yakın bir çarpanla, $h^{-1/2}$ gibi büyür. Bu, @fig:pcd-kappa-h içindeki eğimler için $\sqrt{\kappa}$ değeridir.
:::

::: solution exr:pcd-lean
```lean
import Mathlib

example : ((1 + Real.sqrt 5) / 2) ^ 2 - (1 + Real.sqrt 5) / 2 - 1 = 0 := by
  have h : Real.sqrt 5 ^ 2 = 5 := Real.sq_sqrt (by norm_num)
  linear_combination (1 / 4 : ℝ) * h
```
:::
