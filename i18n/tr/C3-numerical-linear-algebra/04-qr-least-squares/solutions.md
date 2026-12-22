---
title: Çözümler
source: content/C3-numerical-linear-algebra/04-qr-least-squares/solutions.md
source_hash: "ccdd189e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qrl-opening
1. $\hat{Q}^{\mathsf T} \hat{Q}$ matrisinin $(i, j)$ elemanı $\hat{q}_i^{\mathsf T} \hat{q}_j$'dir. Sütunlar ancak ve ancak bu sayılar $i = j$ için 1, diğer durumlarda 0 olduğunda ortonormaldir, yani $\hat{Q}^{\mathsf T} \hat{Q} = I$ olduğunda. Bir matrisin 2-normu ancak sıfır matrisse 0'dır.
2. Oran $7.8 \cdot 10^{-11} / 9.5 \cdot 10^{-16} \approx 8 \cdot 10^{4}$'tür. Öngörüler $u \kappa$ ve $u$'dur, oranları $\kappa = 10^{6}$'dır. Ölçülen oran bunun yaklaşık 12'de biridir, çünkü Householder QR $u$'dan daha fazla kayıp verir ve değiştirilmiş Gram-Schmidt $u \kappa$'dan biraz daha az kayıp verir.
3. $q_i$ çıkarılmadan önce $w = a_j - \sum_{l < i} r_{lj} q_l$'dir. $l < i$ olan $q_l$ vektörleri $q_i$'ye ortogonaldir, bu yüzden $q_i^{\mathsf T} w = q_i^{\mathsf T} a_j$'dir.
:::

::: answer chk:qrl-householder
1. $\lVert x \rVert_2 = 5$ ve $x_1 < 0$, bu yüzden $\alpha = 5$. O zaman $v_1 = -3 - 5 = -8$ ve $v = (-8, 4)/(-8) = (1, -\tfrac12)$. Son olarak $\beta = 1 + \lvert x_1 \rvert / \lVert x \rVert_2 = \tfrac85$.
2. @eq:qrl-beta gereğince $\beta = 1 + \lvert x_1 \rvert / \lVert x \rVert_2$ ve $0 \le \lvert x_1 \rvert \le \lVert x \rVert_2$.
3. $m = n = 1000$ için @prop:qrl-householder-cost, $2 n^{3} - \tfrac23 n^{3} = \tfrac43 n^{3} \approx 1.33 \cdot 10^{9}$ flop verir. LU $\tfrac23 n^{3} \approx 6.7 \cdot 10^{8}$ flop alır, yani yarısı kadar.
:::

::: answer chk:qrl-givens
1. $\lvert b \rvert = \lvert a \rvert$ olduğu için son dal çalışır: $t = b/a = -1$, $\tau = -\sqrt{2}$, $c = 1/\tau = -1/\sqrt{2}$, $s = t/\tau = 1/\sqrt{2}$ ve $r = a \tau = \sqrt{2}$. Kontrol: $c a + s b = 1/\sqrt{2} + 1/\sqrt{2} = \sqrt{2}$ ve $-s a + c b = 1/\sqrt{2} - 1/\sqrt{2} = 0$.
2. Çarpım yalnızca $i$ ve $k$ satırlarını değiştirir. Her sütunda iki eski elemandan iki yeni eleman hesaplar: 4 çarpma ve 2 toplama.
3. Yansımanın determinantı $-1$'dir, dönmenin determinantı $c^{2} + s^{2} = 1$'dir.
:::

::: answer chk:qrl-stability
1. $\hat{P}$ matrisi ortogonal değildir, çünkü genel olarak $\hat{\beta} \ne 2/(\hat{v}^{\mathsf T} \hat{v})$'dir. İspat, bir adım dizisinin hataların büyümesi olmadan geri alınabilmesi için kesin bir ortogonal dönüşüm ister. $x$ için kesin $P$ böyle bir dönüşümdür ve hesaplanan sonuç $P b$'den küçük bir $f$ kadar farklıdır.
2. $P_k$ yansımaları, çalışma matrisinin hesaplanan $k$. sütunlarıyla, her adım için bir tane olmak üzere tanımlanır ve her $j$ sütunu aynı adımlardan geçer. Yansımalar $j$'ye bağlı değildir.
3. Hayır. Bu, $\hat{R}$'nin yakın bir matrisin kesin çarpanı olduğunu söyler. İleri hata $\hat{R} - R$ ayrıca $A$'dan $R$'ye giden dönüşümün koşullanmasına da bağlıdır.
:::

::: answer chk:qrl-gram-schmidt
1. 3\. satırda ayrılırlar: klasik Gram-Schmidt $q_i^{\mathsf T} a_j$ hesaplar, değiştirilmiş Gram-Schmidt $q_i^{\mathsf T} w$ hesaplar. Klasik Gram-Schmidt, $w$'ye ek olarak $a_j$'ye döngünün sonuna kadar ihtiyaç duyar.
2. Normal $v_k = (e_k, q_k)$'dır; $v_k^{\mathsf T} v_k = 1 + \lVert q_k \rVert_2^{2} = 2$ ve $\beta_k = 2/(v_k^{\mathsf T} v_k)$'dir.
3. $1.7 \cdot 10^{-14}$'ten $5.6 \cdot 10^{-9}$'a, yani yaklaşık $3 \cdot 10^{5}$ katına çıkar, oysa $\kappa$ $10^{6}$ katına çıkar.
:::

::: answer chk:qrl-ls-condition
1. O zaman $r = 0$, yani $\theta = 0$, $\cos \theta = 1$ ve $\tan \theta = 0$. Sınır $2 \kappa \varepsilon$'dur: problem kare bir doğrusal denklem sistemi kadar duyarlıdır.
2. Akıl yürütme, $A + \Delta A = Q [\hat{R}; 0]$ ve $b + \Delta b = Q \hat{c}$ olacak şekilde tek bir ortogonal $Q$ ister; böylece $\hat{x}$, $\lVert Q^{\mathsf T} ((b + \Delta b) - (A + \Delta A) y) \rVert_2$ ifadesini en küçük yapar. İki farklı ortogonal matrisle iki geri hata tek bir en küçük kareler problemine ait olmazdı.
3. $\lambda_n^{-} = \tfrac12 - \sqrt{\tfrac14 + 10^{-6}} \approx -10^{-6}$, iki basamakla $-1.0 \cdot 10^{-6}$.
:::

::: answer chk:qrl-pivoting
1. $k$. adımda program, $k$'dan $m$'ye kadar olan satırlarda en büyük norma sahip sütunu alır ve sonraki yansımalar bu satırlardaki sütunların normlarını değiştirmez. Son $R$'nin $k + 1$. sütununun bu satırlardaki normu $\sqrt{r_{k, k + 1}^{2} + r_{k + 1, k + 1}^{2}}$'dir ve bu en çok $\lvert r_{kk} \rvert$ kadardır. Dolayısıyla $\lvert r_{k + 1, k + 1} \rvert \le \lvert r_{kk} \rvert$.
2. $U^{-1} = \begin{pmatrix} 1 & c & c + c^{2} \\ 0 & 1 & c \\ 0 & 0 & 1 \end{pmatrix}$ ve $c + c^{2} = c (1 + c)$. Kontrol için $U$ ile çarpın: $U$'nun 1. satırı çarpı $U^{-1}$'in 3. sütunu $(c + c^{2}) - c \cdot c - c \cdot 1 = 0$ eder.
3. Çözümler, $T y_{1 : k} = c_{1 : k}$ olan $x$'lerdir ve $y_{k + 1 : n}$ serbesttir. $x = \Pi Z y$ ve $\Pi Z$ ortogonal olduğundan $\lVert x \rVert_2^{2} = \lVert y_{1 : k} \rVert_2^{2} + \lVert y_{k + 1 : n} \rVert_2^{2}$ olur ve bu, $y_{k + 1 : n} = 0$ için en küçüktür.
:::

## Alıştırmalar

::: solution exr:qrl-house-34
1. $\alpha = -5$, $v_1 = 3 + 5 = 8$, $v = (1, \tfrac12)$ ve $\beta = 2/(1 + \tfrac14) = \tfrac85$. O zaman $v^{\mathsf T} x = 3 + 2 = 5$ ve $x - \tfrac85 \cdot 5 \, v = (3, 4) - 8 (1, \tfrac12) = (-5, 0)$.
2. $\alpha = 5$, $v_1 = -3 - 5 = -8$, $v = (1, -\tfrac12)$ ve $\beta = \tfrac85$. O zaman $v^{\mathsf T} x = -3 - 2 = -5$ ve $x + 8 v = (-3, 4) + (8, -4) = (5, 0)$.
:::

::: solution exr:qrl-givens-34
1. $c \cdot 3 + s \cdot 4 = \tfrac{9 + 16}{5} = 5$ ve $-s \cdot 3 + c \cdot 4 = \tfrac{-12 + 12}{5} = 0$.
2. $(3, 4)$ için $\lvert b \rvert > \lvert a \rvert$: $t = \tfrac34$, $\tau = \tfrac54$, $s = \tfrac45$, $c = \tfrac35$, $r = 5$. $(4, 3)$ için son dal çalışır: $t = \tfrac34$, $\tau = \tfrac54$, $c = \tfrac45$, $s = \tfrac35$, $r = 5$.
3. $3 c + 4 s = 0$ ve $-3 s + 4 c = 5$ olmalıdır. Birincisi $(c, s) = \lambda (4, -3)$ verir, ikincisi $25 \lambda = 5$ verir. Dolayısıyla $c = \tfrac45$ ve $s = -\tfrac35$.
:::

::: solution exr:qrl-cost-2n
1. Yalnızca $R$ için maliyet $2 (2n) n^{2} - \tfrac23 n^{3} = \tfrac{10}{3} n^{3}$ flop'tur; $R$ ve $Q(:, 1{:}n)$ birlikte $\tfrac{20}{3} n^{3}$ flop tutar.
2. $A^{\mathsf T} A$ simetriyle $m n^{2} = 2 n^{3}$, $A^{\mathsf T} b$ $2 m n = 4 n^{2}$ ve Cholesky $\tfrac13 n^{3}$ tutar. Toplam, baş terimle $\tfrac73 n^{3}$'tür; bu, $R$ için Householder QR'nin $\tfrac{10}{3} n^{3}$ değerinden azdır.
:::

::: solution exr:qrl-pivot-hand
1. $\lVert a_1 \rVert_2 = 1$ ve $\lVert a_2 \rVert_2 = 3$, bu yüzden önce $a_2$ gelir.
2. $r_{11} = 3$ ve $q_1 = (2, 2, 1)/3$. Sonra $r_{12} = q_1^{\mathsf T} a_1 = \tfrac23$, $w = a_1 - \tfrac23 q_1 = (\tfrac59, -\tfrac49, -\tfrac29)$ ve $r_{22} = \lVert w \rVert_2 = \sqrt{45}/9 = \sqrt{5}/3 \approx 0.745$. Householder QR işaretler farkıyla aynı sayıları verir.
3. $3 \ge 0.745$. Alan $\lVert a_1 \times a_2 \rVert_2 = \lVert (0, -1, 2) \rVert_2 = \sqrt{5}$'tir ve $r_{11} r_{22} = 3 \cdot \sqrt{5}/3 = \sqrt{5}$.
:::

::: solution exr:qrl-reflection-product
1. $H v = v - 2 v = -v$ ve $v$'ye ortogonal her $w$ için $H w = w$. Bunlar $1 + (m - 1)$ bağımsız özvektördür ve determinant özdeğerlerin çarpımı olan $-1$'dir.
2. Ortogonal matrislerin çarpımı ortogonaldir, çünkü $(H_1 H_2)^{\mathsf T} H_1 H_2 = H_2^{\mathsf T} H_2 = I$. Determinant çarpımsaldır, bu yüzden $k$ yansımanın çarpımının determinantı $(-1)^{k}$'dir.
3. $A = Q R$ ve $Q$, kullanılan $k$ yansımanın çarpımıdır, bu yüzden $\det A = (-1)^{k} r_{11} \cdots r_{nn}$. `House` fonksiyonunun $\beta = 0$ döndürdüğü $x = 0$ adımı yansıma kullanmaz ve sayılmaz.
:::

::: solution exr:qrl-cgs-mgs-same
İki yöntemin de ortonormal olan aynı $q_1, \dots, q_{j - 1}$ vektörlerini verdiğini varsayın. Değiştirilmiş Gram-Schmidt'te, $q_i$ çıkarılmadan önce $w = a_j - \sum_{l < i} r_{lj} q_l$'dir ($i$ üzerinden tümevarımla). Dolayısıyla $q_i^{\mathsf T} w = q_i^{\mathsf T} a_j - \sum_{l < i} r_{lj} q_i^{\mathsf T} q_l = q_i^{\mathsf T} a_j$, yani klasik Gram-Schmidt'in katsayısı. Katsayılar aynıdır, bu yüzden son $w = a_j - \sum_{i < j} r_{ij} q_i$ de aynıdır; $r_{jj}$ ve $q_j$ de öyle.
:::

::: solution exr:qrl-augmented-nonsingular
$K_\alpha (y, z) = 0$ olsun, yani $\alpha y + A z = 0$ ve $A^{\mathsf T} y = 0$. O zaman $0 = y^{\mathsf T} (\alpha y + A z) = \alpha \lVert y \rVert_2^{2} + (A^{\mathsf T} y)^{\mathsf T} z = \alpha \lVert y \rVert_2^{2}$, yani $y = 0$ ve sonra $A z = 0$. $A$ tam sütun rankına sahipse $z = 0$'dır ve $K_\alpha$ tekil değildir. Bir $z \ne 0$ için $A z = 0$ ise $K_\alpha (0, z) = 0$'dır ve $K_\alpha$ tekildir.
:::

::: solution exr:qrl-padded-two
1. $r_{11} = 5$ ve $q_1 = (0.6, 0.8)$. Sonra $r_{12} = q_1^{\mathsf T} a_2 = 1.2 + 0.8 = 2$, $w = (2, 1) - 2 (0.6, 0.8) = (0.8, -0.6)$, $r_{22} = 1$ ve $q_2 = (0.8, -0.6)$.
2. Doldurulmuş matrisin sütunları $(0, 0, 3, 4)$ ve $(0, 0, 2, 1)$'dir. 1. adım: $x = (0, 0, 3, 4)$, $\alpha = -5$, $x - \alpha e_1 = (5, 0, 3, 4)$, yani $v_1 = (1, 0, 0.6, 0.8) = (e_1, q_1)$ ve $\beta_1 = 2/2 = 1$. 2. sütun için $v_1^{\mathsf T} (0, 0, 2, 1) = 2$ ve yeni sütun $(0, 0, 2, 1) - 2 v_1 = (-2, 0, 0.8, -0.6)$'dır. 2. adım 2'den 4'e kadar olan satırlarda çalışır: $x = (0, 0.8, -0.6)$, $\alpha = -1$, $x - \alpha e_1 = (1, 0.8, -0.6)$, yani bütün koordinatlarda $v_2 = (0, 1, 0.8, -0.6) = (e_2, q_2)$ ve $\beta_2 = 1$. Üçgen çarpan $\begin{pmatrix} -5 & -2 \\ 0 & -1 \end{pmatrix} = -R$'dir.
:::

::: solution exr:qrl-hessenberg-rq
1. Sağdan etki eden $G_1^{\mathsf T}$, $R$'nin 1. ve 2. sütunlarını bunların bileşimleriyle değiştirir. $R$'nin 2. sütunu 1. ve 2. satırlarda sıfırdan farklıdır, 1. sütun ise yalnızca 1. satırda. Dolayısıyla yeni 1. ve 2. sütunlar en çok 1. ve 2. satırlarda sıfırdan farklıdır ve köşegenin altında yalnızca $(2, 1)$ vardır.
2. $R G_1^{\mathsf T} \cdots G_{k - 1}^{\mathsf T}$ matrisinin, $i < k$ için $(i + 1, i)$ elemanları dışında üst üçgen olduğunu varsayın. $G_k^{\mathsf T}$ dönmesi $k$ ve $k + 1$ sütunlarını birleştirir. $k + 1$. sütuna henüz dokunulmamıştır, bu yüzden $k + 1$. satırın altında sıfırdır. $k$. sütun $k$. satırın altında sıfırdır, çünkü önceki dönmeler yalnızca $i < k$ için $(i + 1, i)$ konumlarında sıfırdan farklı değer üretti. Dolayısıyla yeni sütunlar $k + 1$. satırın altında sıfırdır ve köşegenin altındaki yeni sıfırdan farklı eleman en çok $(k + 1, k)$'dadır.
3. $R = Q^{\mathsf T} H$, bu yüzden $R Q = Q^{\mathsf T} H Q$ ve bu, $H$'ye benzerdir.
:::

::: solution exr:qrl-lean-rotation
`Matrix.mem_orthogonalGroup_iff` sonrasında hedef $A \cdot \operatorname{star} A = 1$ olur. `ext` ve `fin_cases` taktikleri onu dört elemana böler; `Matrix.mul_apply` ve `Fin.sum_univ_two` ile `simp`, her elemanı iki çarpımın toplamı olarak yazar. $\mathbb{R}$ üzerinde bir sayının yıldızı sayının kendisidir. Elemanlar $c^{2} + s^{2} = 1$, $c s - s c = 0$, $s c - c s = 0$ ve $s^{2} + c^{2} = 1$'dir. Köşegen olanlar varsayımdan `linear_combination h` ile, köşegen dışındakiler `ring` ile çıkar.

```lean
import Mathlib

theorem rotation_mem_orthogonalGroup (c s : ℝ) (h : c ^ 2 + s ^ 2 = 1) :
    !![c, -s; s, c] ∈ Matrix.orthogonalGroup (Fin 2) ℝ := by
  rw [Matrix.mem_orthogonalGroup_iff]
  ext i j
  fin_cases i <;> fin_cases j <;>
    simp [Matrix.mul_apply, Fin.sum_univ_two] <;>
    first | linear_combination h | ring
```
:::

::: solution exr:qrl-wy-two
1. $H_1 H_2 = I - \beta_1 v_1 v_1^{\mathsf T} - \beta_2 v_2 v_2^{\mathsf T} + \beta_1 \beta_2 (v_1^{\mathsf T} v_2) v_1 v_2^{\mathsf T}$. Bu, şu $T$ ile $I - Y T Y^{\mathsf T}$'dir:
$$ T = \begin{pmatrix} \beta_1 & -\beta_1 \beta_2 v_1^{\mathsf T} v_2 \\ 0 & \beta_2 \end{pmatrix} , $$
Bu, $k = 2$ için @eq:qrl-wy bağıntısıdır.
2. $v_1^{\mathsf T} v_2 = 1$, bu yüzden $T = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}$. Doğrudan, $H_2 e_1 = e_1$ ve $H_1 e_1 = e_1 - v_1 = (0, -1, 0)$. Formülle, $Y^{\mathsf T} e_1 = (1, 0)$, $T (1, 0) = (1, 0)$, $Y (1, 0) = v_1$ ve $e_1 - v_1 = (0, -1, 0)$.
:::

::: solution exr:qrl-rotation-error
1. $\hat{y}_1 = (c x_1 (1 + \delta_1) + s x_2 (1 + \delta_2))(1 + \delta_3)$ ve $\lvert \delta_i \rvert \le u$. Dolayısıyla @lem:bks-gamma-rules ile $\hat{y}_1 - y_1 = c x_1 \theta_2 + s x_2 \theta_2'$ ve $\lvert \theta_2 \rvert, \lvert \theta_2' \rvert \le \gamma_2$. Aynısı $\hat{y}_2$ için de geçerlidir.
2. Cauchy-Schwarz eşitsizliğiyle $\lvert c \rvert \lvert x_1 \rvert + \lvert s \rvert \lvert x_2 \rvert \le \sqrt{c^{2} + s^{2}} \lVert x \rVert_2 = \lVert x \rVert_2$, bu yüzden her $\lvert f_i \rvert \le \gamma_2 \lVert x \rVert_2$ ve $\lVert f \rVert_2 \le \sqrt{2} \gamma_2 \lVert x \rVert_2$.
3. Hesaplanan $\hat{c} = c (1 + \epsilon_1)$ ve $\hat{s} = s (1 + \epsilon_2)$ olsun; burada $c^{2} + s^{2} = 1$ kesin olarak sağlanır ve $\lvert \epsilon_i \rvert$, $u$'nun küçük bir katıdır. $\hat{c}$ ve $\hat{s}$'nin bağıl hataları $\delta_i$'lere katılır ve sınır, daha büyük bir sabitle $\tilde{\gamma}_1 \lVert x \rVert_2$ olur.
:::

::: solution exr:qrl-padded-q
1. $v^{\mathsf T} v = 1 + \lVert q \rVert_2^{2} = 2$, bu yüzden $P = I - 2 v v^{\mathsf T}/(v^{\mathsf T} v)$.
2. $v^{\mathsf T} e_1 = 1$, bu yüzden $P e_1 = e_1 - v = (0, -q)$. $(0, z)$ için $v^{\mathsf T} (0, z) = q^{\mathsf T} z$, bu yüzden $P (0, z) = (0, z) - (q^{\mathsf T} z)(1, q) = (-q^{\mathsf T} z, z - q q^{\mathsf T} z)$.
3. Kesin aritmetikte $\tilde{A} = \tilde{Q} [-R; 0]$, bu yüzden $\tilde{Q}$'nun ilk $n$ sütunu $\tilde{A} (-R)^{-1} = (0, -A R^{-1}) = (0, -Q)$'dur. $n = 1$ için bu, 2. maddedir: $\tilde{Q} e_1 = P e_1 = (0, -q)$.
:::

::: solution exr:qrl-kappa-squared
1. $A^{\mathsf T} b = (1, 0)$ ve $A^{\mathsf T} A = \operatorname{diag}(1, \varepsilon^{2})$, bu yüzden $x = (1, 0)$, $A x = (1, 0, 0)$ ve $r = (0, 0, 1)$. Tekil değerler 1 ve $\varepsilon$'dur, bu yüzden $\kappa_2(A) = 1/\varepsilon$ ve $\tan \theta = \lVert r \rVert_2 / \lVert A x \rVert_2 = 1$.
2. $A + E$ matrisinin sütunları $(1, 0, 0)$ ve $(0, \varepsilon, \delta)$'dır ve bunlar ortogonaldir. Dolayısıyla $x_1 = 1$ ve $x_2 = (0, \varepsilon, \delta)^{\mathsf T} b / (\varepsilon^{2} + \delta^{2}) = \delta / (\varepsilon^{2} + \delta^{2})$.
3. $\lVert \delta x \rVert_2 / \lVert x \rVert_2 = \delta / (\varepsilon^{2} + \delta^{2}) = \delta / \varepsilon^{2} + O(\delta^{3})$. $\lVert E \rVert_2 / \lVert A \rVert_2 = \delta$ ve $\kappa^{2} \tan \theta = 1/\varepsilon^{2}$ ile bu, istenen sonuçtur. @eq:qrl-ls-first-order içinde $E x = 0$ ve $E^{\mathsf T} r = (0, \delta)$'dir, bu yüzden $\delta x = (A^{\mathsf T} A)^{-1} (0, \delta) = (0, \delta/\varepsilon^{2})$: yalnızca $r$'li terim vardır.
:::

::: solution exr:qrl-augmented-scaling
1. Özdeğerler $\alpha$ ve $\lambda_i^{\pm}$'dir. $\lambda_i^{+} \lambda_i^{-} = -\sigma_i^{2}$ ve $\lambda_i^{+} + \lambda_i^{-} = \alpha$ olduğundan $\lvert \lambda_i^{-} \rvert = \sqrt{\alpha^{2}/4 + \sigma_i^{2}} - \alpha/2$, $\sigma_i$ ile artar ve $\lambda_i^{+} > \alpha$. Dolayısıyla en küçük büyüklük $\min(\alpha, \lvert \lambda_n^{-} \rvert)$'dir; en büyük büyüklük $\lambda_1^{+}$'dır ve bu, $\lvert \lambda_1^{-} \rvert = \lambda_1^{+} - \alpha$ değerini aşar.
2. $\alpha = \sigma_n/\sqrt{2}$ için $\sigma_n^{2} = 2 \alpha^{2}$ ve $\lvert \lambda_n^{-} \rvert = \sqrt{\alpha^{2}/4 + 2 \alpha^{2}} - \alpha/2 = \tfrac32 \alpha - \tfrac12 \alpha = \alpha$. Dolayısıyla $\kappa_2(K_\alpha) = \lambda_1^{+}/\alpha = \tfrac12 + \sqrt{\tfrac14 + \sigma_1^{2}/\alpha^{2}} = \tfrac12 + \sqrt{\tfrac14 + 2 \kappa^{2}}$. $\sqrt{a + b} \le \sqrt{a} + \sqrt{b}$ olduğundan bu en çok $1 + \sqrt{2} \kappa$'dır.
3. $\lambda_1^{+} = \tfrac12 + \sqrt{\tfrac54} \approx 1.618$ ve $\lvert \lambda_n^{-} \rvert = \sigma_n^{2} / (\sqrt{\tfrac14 + \sigma_n^{2}} + \tfrac12) \le \sigma_n^{2} \le 1 = \alpha$. Dolayısıyla $\kappa_2(K_1) \ge 1.618/\sigma_n^{2} = 1.618 \kappa^{2}$.
:::

::: solution exr:qrl-kahan-singular
1. Bu, @prop:qrl-kahan ispatındaki hesaptır; $n$ yerine $j$ konur: $U^{-1}$'in $j$. sütunu $U w = e_j$'yi çözer ve bu yalnızca ilk $j$ satır ve sütunu içerir.
2. $K^{-1} = U^{-1} D^{-1}$ matrisinin $(i, j)$ elemanı $(U^{-1})_{ij} s^{1 - j}$'dir. $j = i$ için $s^{1 - i} \le s^{1 - n}$'dir ve $j > i$ için $c (1 + c)^{j - i - 1} s^{1 - j} \le (1 + c)^{n - 1} s^{1 - n}$'dir. Dolayısıyla $\lVert K^{-1} \rVert_2 \le \lVert K^{-1} \rVert_F \le n (1 + c)^{n - 1} s^{1 - n}$ ve $\sigma_n = 1/\lVert K^{-1} \rVert_2 \ge s^{n - 1}/(n (1 + c)^{n - 1})$.
3. $\lvert r_{nn} \rvert = s^{n - 1}$ ile 2. madde üst sınırı, @prop:qrl-kahan içindeki 3. madde alt sınırı verir. $\theta = 1.2$ için $c = 0.3624$ ve sınırlar $c (1 + c)^{48} = 1.0 \cdot 10^{6}$ ve $50 (1 + c)^{49} = 1.9 \cdot 10^{8}$'dir. $2.0 \cdot 10^{6}$ değeri alt sınıra yakındır.
:::

::: solution exr:qrl-lauchli
1. $A^{\mathsf T} A = \mathbf{1} \mathbf{1}^{\mathsf T} + \varepsilon^{2} I$ ve $\mathbf{1} = (1, 1, 1)$. Özdeğerleri $\mathbf{1}$ için $3 + \varepsilon^{2}$ ve $\mathbf{1}$'e ortogonal vektörler için iki kez $\varepsilon^{2}$'dir. $A$'nın tekil değerleri bunların karekökleridir, bu yüzden $\kappa_2(A) = \sqrt{3 + \varepsilon^{2}}/\varepsilon$.
2. Köşegen elemanları $1 + \varepsilon^{2}$, 1'e yuvarlanır ve diğer elemanlar 1'dir. Hesaplanan matris, rankı 1 olan $\mathbf{1} \mathbf{1}^{\mathsf T}$'dir.
3. İki yöntem de $r_{11} = 1$ ve $\hat{q}_1 = (1, \varepsilon, 0, 0)$ verir; sonra $r_{12} = 1$, $w = (0, -\varepsilon, \varepsilon, 0)$ ve $\hat{q}_2 = (0, -1, 1, 0)/\sqrt{2}$. Dolayısıyla ikisi için de $\hat{q}_1^{\mathsf T} \hat{q}_2 = -\varepsilon/\sqrt{2}$. 3. sütun için ikisi de $r_{13} = 1$ hesaplar. Klasik Gram-Schmidt $r_{23} = \hat{q}_2^{\mathsf T} a_3 = 0$ hesaplar, bu yüzden $w = (0, -\varepsilon, 0, \varepsilon)$ ve $\hat{q}_3 = (0, -1, 0, 1)/\sqrt{2}$ olur; $\hat{q}_2^{\mathsf T} \hat{q}_3 = \tfrac12$. Değiştirilmiş Gram-Schmidt, $r_{23}$'ü $w = a_3 - \hat{q}_1 = (0, -\varepsilon, 0, \varepsilon)$'dan hesaplar, bu yüzden $r_{23} = \varepsilon/\sqrt{2}$, $w = (0, -\tfrac{\varepsilon}{2}, -\tfrac{\varepsilon}{2}, \varepsilon)$ ve $\hat{q}_3 = (0, -1, -1, 2)/\sqrt{6}$ olur; $\hat{q}_2^{\mathsf T} \hat{q}_3 = 0$. $\hat{R}$'nin köşegeni klasik yöntemde $1$, $\sqrt{2} \varepsilon$, $\sqrt{2} \varepsilon$; değiştirilmiş yöntemde $1$, $\sqrt{2} \varepsilon$, $\sqrt{3/2} \, \varepsilon$'dur.
:::

::: solution exr:qrl-orthogonality-compute
`qr` paketinin `TestOrthogonality` testi 1. maddeyi yapar. Örneğin $\kappa = 10^{6}$ için $8.7 \cdot 10^{-7}$, $1.7 \cdot 10^{-11}$, $6.9 \cdot 10^{-16}$ ve $7.2 \cdot 10^{-16}$ yazdırır. Bu değerler açılış kısmındaki tablodan farklıdır, çünkü test rastgele $U$ ve $V$ matrislerinin tohumunu $\kappa$'nın üssüyle belirler, `TestOpening` ise başka bir tohum kullanır.

1. Klasik yöntem $\kappa = 10^{7}$'ye kadar $u \kappa^{2}$'yi izler ve $10^{9}$'dan itibaren 1 mertebesindedir. Değiştirilmiş yöntem bütün aralıkta $u \kappa$'yı izler. Diğer ikisi $10^{-15}$'in altında kalır.
2. $\kappa \le 10^{7}$ için kaybın $\log_{10}$ değerine $\log_{10} \kappa$'ya karşı yapılan bir uyum, klasik yöntem için 2'ye yakın bir eğim verir. Bütün aralıkta değiştirilmiş yöntem, bir matristen ötekine saçılımla birlikte 1'e yakın bir eğim verir.
:::
