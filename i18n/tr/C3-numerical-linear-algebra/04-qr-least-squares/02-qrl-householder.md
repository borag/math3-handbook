---
title: Householder yansımaları
source: content/C3-numerical-linear-algebra/04-qr-least-squares/02-qrl-householder.md
source_hash: "9377a0a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, normali $v$ olan [[householder-reflection|Householder yansıması]] $H = I - 2 v v^{\mathsf T}/(v^{\mathsf T} v)$ tanımını verdi (@def:householder-reflection). Bu yansıma simetrik ve ortogonaldir (@prop:orth-householder). $v = x - \alpha e_1$ ve $\alpha = \pm \lVert x \rVert_2$ olduğunda $x$'i $\alpha e_1$'e gönderir. A1 ayrıca Householder QR'yi de verdi (@alg:householder-qr). Bu kısım $v$'nin ölçeklenmesini, maliyeti ve bloklu bir biçimi ekler.

## İşaret ve ölçekleme

$v = x - \alpha e_1$ vektörünün ilk elemanı $x_1 - \alpha$'dır. $\alpha$, $x_1$ ile aynı işaretteyse ve $x$, $e_1$ yönüne yakınsa bu fark sadeleşir. Bu yüzden $\alpha = -\operatorname{sign}(x_1) \lVert x \rVert_2$ alınır ve $v_1 = x_1 - \alpha$ aynı işaretli iki sayının toplamı olur. @fig:qrl-reflection iki seçimi gösteriyor.

::: figure fig:qrl-reflection {fig=c3-qrl-reflection width=0.9}
$x = (3, 1)$'i birinci eksene gönderen iki yansıma. $+\lVert x \rVert e_1$ için ayna (gri), $x - \lVert x \rVert e_1 = (3 - \sqrt{10}, 1)$ normaline sahiptir ve bu normalin ilk elemanı birbirine çok yakın iki sayının farkıdır. $-\lVert x \rVert e_1$ için ayna (vurgulu), $x + \lVert x \rVert e_1 = (3 + \sqrt{10}, 1)$ normaline sahiptir ve bu bir toplamla oluşur. Kesikli çizgiler aynalardır. Yarıçapı $\lVert x \rVert = \sqrt{10}$ olan yay, $x$'i iki görüntüsüne bağlar.
:::

Yalnızca $v$'nin doğrultusu önemlidir, bu yüzden bir kütüphane onu $v_1 = 1$ olacak şekilde ölçekler. O zaman vektör, sıfır yaptığı elemanların yerinde köşegenin altına sığar. Ayrıca yalnızca şu sayı saklanır:
$$ \beta = \frac{2}{v^{\mathsf T} v} = \frac{x_1 - \alpha}{-\alpha} $$ {#eq:qrl-beta}
İkinci biçim geçerlidir, çünkü $1/(x_1 - \alpha)$ ile ölçeklemeden önce $\lVert x - \alpha e_1 \rVert^{2} = 2 \alpha (\alpha - x_1)$ olur. $\alpha$'nın işareti $x_1$'in işaretine ters olduğundan $\beta = 1 + \lvert x_1 \rvert / \lVert x \rVert_2$ olur, yani $1 \le \beta \le 2$. `House` fonksiyonu $v$, $\beta$ ve $\alpha$'yı bu biçimde hesaplar. $x = (3, 4)$ için $\alpha = -5$, $v = (1, \tfrac12)$ ve $\beta = \tfrac85$ döndürür.

Bir yansıma oluşturulmadan uygulanır. Bir $y$ vektörü için şu eşitlik geçerlidir:
$$ H y = y - \beta v (v^{\mathsf T} y) , $$
Bu, bir iç çarpım ve bir güncellemedir; $m$ uzunluğundaki vektörler için $4m$ flop tutar. $p$ sütunlu bir $C$ matrisi için $H C = C - \beta v (v^{\mathsf T} C)$, $4mp$ flop tutar.

## Householder QR ve maliyeti

::: algorithm alg:qrl-householder-qr (Householder QR)
1. $k = 1, \dots, n$ için:
2. | $(v_k, \beta_k, \alpha_k) \leftarrow \operatorname{House}(A(k{:}m, k))$
3. | $A(k{:}m, k{+}1{:}n) \leftarrow A(k{:}m, k{+}1{:}n) - \beta_k v_k (v_k^{\mathsf T} A(k{:}m, k{+}1{:}n))$
4. | $a_{kk} \leftarrow \alpha_k$ ve $A(k{+}1{:}m, k) \leftarrow$ $v_k$'nın $2, \dots, m - k + 1$ elemanları
:::

Döngüden sonra $A$'nın üst üçgeni $R$'yi, köşegenin altındaki kısım ise baştaki 1'leri olmayan $v_k$ vektörlerini tutar. $Q = H_1 H_2 \cdots H_n$ matrisi oluşturulmaz: $Q^{\mathsf T} b = H_n \cdots H_1 b$ ve $Q y$, yansımaları sırayla uygular. `HouseholderQR` fonksiyonu vektörleri bir listede tutar. @fig:qrl-householder-steps her yansımanın değiştirdiği elemanları gösteriyor.

::: figure fig:qrl-householder-steps {fig=c3-qrl-householder-steps width=0.95}
$6 \times 4$ bir matrisin Householder QR'si. Her panel, bir yansıma daha uygulandıktan sonraki matrisi gösterir. Yansımanın değiştirdiği elemanlar gölgelidir (vurgulu), yaptığı sıfırların içi boştur ve 0 ile işaretlidir, daha önce yapılan sıfırların içi boştur, dokunmadığı elemanlar griydir. $k$. yansıma, $k$ ile 4 arasındaki sütunların $k$ ile 6 arasındaki satırlarını değiştirir.
:::

::: proposition prop:qrl-householder-cost (Householder QR'nin maliyeti) {lean="none: a count of flops to leading order, and the book has no model of the cost of an algorithm in Lean"}
$m \ge n$ olmak üzere $m \times n$ bir matrisin Householder QR'si, baş mertebede $2 m n^{2} - \tfrac{2}{3} n^{3}$ flop tutar. Saklanan vektörlerden $Q$'nun ilk $n$ sütununu oluşturmak ayrıca $2 m n^{2} - \tfrac{2}{3} n^{3}$ flop tutar.
:::

::: proof
$k$. adım, $m - k + 1$ uzunluğunda bir yansımayı $n - k$ sütuna uygular ve sütun başına $4 (m - k + 1)$ flop tutar. Vektörün kendisi $O(m)$ flop tutar. $j = k - 1$ alın. Baş mertebede toplam şudur:
$$ \sum_{j = 0}^{n - 1} 4 (m - j)(n - j) = 4 \sum_{j = 0}^{n - 1} \bigl( m n - (m + n) j + j^{2} \bigr) \approx 4 \Bigl( m n^{2} - (m + n) \frac{n^{2}}{2} + \frac{n^{3}}{3} \Bigr) = 2 m n^{2} - \frac{2}{3} n^{3} . $$
$Q(:, 1{:}n)$'yi oluşturmak için $I_m$'nin ilk $n$ sütunundan başlayın ve $H_n, \dots, H_1$'i bu sırayla uygulayın. $H_k$ uygulandığında $1, \dots, k - 1$ sütunları, $k, \dots, m$ satırlarında hâlâ $I_m$'nin sütunlarıdır. Bu satırlarda sıfırdırlar ve $H_k$ onları değiştirmez. Böylece $H_k$, $m - k + 1$ uzunluğunda $n - k + 1$ sütuna etki eder ve aynı toplam çıkar.
:::

Kare bir matris için $R$, $\tfrac43 n^{3}$ flop tutar, bu LU maliyetinin iki katıdır. Gram-Schmidt, $Q$ ve $R$ için birlikte $2 m n^{2}$ flop tutar. $m \gg n$ olduğunda Householder QR, $Q$ olmadan yalnızca $R$ için yaklaşık o kadar tutar.

## WY biçimi

Her yansıma 2. düzey bir işlemdir ve okuduğu her eleman için 4 flop yapar. Bölüm 3, bu tür işlemlerin neden en yüksek hızın çok altında çalıştığını açıkladı (@prop:luc-blas-ratio). LU'da olduğu gibi çare, $b$ yansımayı toplamak ve bunları birlikte matris çarpımları olarak uygulamaktır.

::: definition def:qrl-wy (WY biçimi)
$Q = H_1 H_2 \cdots H_b$, $m$ mertebesinde $H_k = I - \beta_k v_k v_k^{\mathsf T}$ Householder yansımalarının çarpımı olsun. $Q$'nun bir **WY gösterimi** (WY representation), $Q = I - W Y^{\mathsf T}$ olacak şekilde $m \times b$ boyutlu $W$ ve $Y$ matrislerinin ikilisidir. Sıkıştırılmış WY biçimi, $Y = [v_1 \; \cdots \; v_b]$ ve $b$ mertebesinde üst üçgen bir $T$ ile $Q = I - Y T Y^{\mathsf T}$ biçimidir.
:::

::: lean def:qrl-wy
:::

::: proposition prop:qrl-wy (Sıkıştırılmış WY biçimi)
$Y_1 = [v_1]$ ve $T_1 = [\beta_1]$ olsun. $k = 2, \dots, b$ için $Y_k = [Y_{k - 1} \; v_k]$ olsun ve $T_k$ matrisi şöyle tanımlansın:
$$ T_k = \begin{pmatrix} T_{k - 1} & -\beta_k T_{k - 1} Y_{k - 1}^{\mathsf T} v_k \\ 0 & \beta_k \end{pmatrix} . $$ {#eq:qrl-wy}
O zaman her $k$ için $H_1 \cdots H_k = I - Y_k T_k Y_k^{\mathsf T}$ olur. Householder QR'de olduğu gibi $v_k$'nin ilk $k - 1$ elemanı sıfır ve $k$. elemanı 1 ise $Y_b$ birim alt yamuk biçimlidir.
:::

::: proof
$k = 1$ için $I - Y_1 T_1 Y_1^{\mathsf T} = I - \beta_1 v_1 v_1^{\mathsf T} = H_1$ olur. İddianın $k - 1$ için geçerli olduğunu varsayın ve $Y = Y_{k - 1}$, $T = T_{k - 1}$ olmak üzere $Q_{k - 1} = I - Y T Y^{\mathsf T}$ yazın. O zaman şunu buluruz:
$$ Q_{k - 1} H_k = (I - Y T Y^{\mathsf T})(I - \beta_k v_k v_k^{\mathsf T}) = I - Y T Y^{\mathsf T} - \beta_k v_k v_k^{\mathsf T} + \beta_k Y T Y^{\mathsf T} v_k v_k^{\mathsf T} . $$
$z = -\beta_k T Y^{\mathsf T} v_k$ alın. Şu blok çarpımı ele alın:
$$ \begin{pmatrix} Y & v_k \end{pmatrix} \begin{pmatrix} T & z \\ 0 & \beta_k \end{pmatrix} \begin{pmatrix} Y^{\mathsf T} \\ v_k^{\mathsf T} \end{pmatrix} = Y T Y^{\mathsf T} + Y z v_k^{\mathsf T} + \beta_k v_k v_k^{\mathsf T} $$
Bu çarpımda $Y z v_k^{\mathsf T} = -\beta_k Y T Y^{\mathsf T} v_k v_k^{\mathsf T}$ olur. Yani $I$ eksi bu çarpım, $Q_{k - 1} H_k$'dir. $Y_b$'nin sıfır deseni, sütunlarının desenidir.
:::

::: lean prop:qrl-wy
:::

$Q^{\mathsf T} = I - Y T^{\mathsf T} Y^{\mathsf T}$'yi $m \times p$ boyutlu arka $C$ bloğuna uygulamak için önce $Y^{\mathsf T} C$'yi, sonra $T^{\mathsf T}$ çarpı sonucu, sonra da $C - Y(\cdot)$'yi hesaplayın. Bunlar yaklaşık $4 m b p$ flop tutan üç matris çarpımıdır ve bu sayı $b$ ayrı yansımanın flop sayısıyla aynıdır. LAPACK'taki bloklu QR, $b$ sütunluk bir paneli ayrıştırır, $T$'yi @eq:qrl-wy ile kurar ve geri kalanı bu çarpımlarla günceller. 12 mertebesinde $b = 4$ yansıma için $Y$ ve $T$, $Q$'nun 144 elemanı yerine $38 + 10 = 48$ sayı tutar.

Rastgele bir $12 \times 4$ matris için `TestWY` testi, $I - Y T Y^{\mathsf T}$'yi $Q$'ya $1.5 \cdot 10^{-16}$ içinde yakın bulur.

::: check chk:qrl-householder
1. `House` için $x = (-3, 4)$ olduğunda $v$, $\beta$ ve $\alpha$'yı hesaplayın.
2. $1 \le \beta \le 2$ neden doğrudur?
3. $1000 \times 1000$ bir matrisin Householder QR'si kaç flop tutar, LU kaç flop tutar?
:::
