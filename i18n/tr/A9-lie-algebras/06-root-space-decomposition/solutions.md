---
title: "Çözümler"
source: content/A9-lie-algebras/06-root-space-decomposition/solutions.md
source_hash: "ea06ba85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rtsp-opening
1. $h_1 - h_2 = 3$ ve $h_1 - h_3 = 3$'tür. Ötekilerin değerleri $0, 0, -3, -3$'tür. Demek ki iki fonksiyon $\varepsilon_1 - \varepsilon_2$ ve $\varepsilon_1 - \varepsilon_3$'tür.
2. $[E_{13}, E_{32}] = E_{12}$ ve $(\varepsilon_1 - \varepsilon_3) + (\varepsilon_3 - \varepsilon_2) = \varepsilon_1 - \varepsilon_2$'dir. $[E_{13}, E_{21}] = -E_{23}$ ve $(\varepsilon_1 - \varepsilon_3) + (\varepsilon_2 - \varepsilon_1) = \varepsilon_2 - \varepsilon_3$'tür.
3. $n(n - 1)$ tanedir. $\dim H = n - 1$ ile toplam $(n - 1)(n + 1) = n^2 - 1$'dir.
:::

::: answer chk:rtsp-toral
1. Evet. Matrisin birbirinden farklı üç özdeğeri $1, -1, 0$'dır, dolayısıyla köşegenleştirilebilirdir. $g$ onu köşegen yapıyorsa, onun $\operatorname{ad}$'si, eşlenikleri alınmış matris birimlerinde köşegendir. Demek ki bütün katları yarı basit elemanlardır.
2. Evet. Matris, köşegeni $-1, 0, 1$ olan bir üst üçgen matristir. Birbirinden farklı üç özdeğeri vardır ve 1. sorunun akıl yürütmesi geçerlidir.
3. Evet. $x_i \in T_i$ için $\operatorname{ad}(x_1 + x_2)$ operatörü $L_1$ üzerinde $\operatorname{ad} x_1$, $L_2$ üzerinde $\operatorname{ad} x_2$'dir. İkisi de köşegenleştirilebilirdir, dolayısıyla $x_1 + x_2$ yarı basittir.
:::

::: answer chk:rtsp-weights
1. $i \leq j$ olan $e_ie_j$ çarpımları, ağırlığı $\varepsilon_i + \varepsilon_j$ olan özvektörlerdir. Demek ki ağırlıklar $2\varepsilon_i$ ve $i < j$ için $\varepsilon_i + \varepsilon_j$'dir; hepsinin katlılığı $1$'dir.
2. $H^* = 0$'dır, dolayısıyla biricik ağırlık $0$'dır; $V_0 = V$ ve $L_0 = L$'dir.
3. $z_i - z_j$ özdeğerleri, $2 \times 2$ bloktaki yerler için $0$, $E_{13}, E_{23}$ için $3$ ve $E_{31}, E_{32}$ için $-3$'tür. $0$ ağırlığının katlılığı, $E_{12}, E_{21}$'den ve köşegen matrislerin iki boyutundan $2 + 2 = 4$'tür. $z$'deki değerleri $\pm3$ olan ağırlıkların her birinin katlılığı $2$'dir ve $4 + 2 + 2 = 8$'dir.
:::

::: answer chk:rtsp-cartan
1. 2\. adım geçersizdir: $C$'nin boyutu $4$'tür ve $C$, yarı basit olan ve $H$'nin içinde olmayan $\operatorname{diag}(1, -1, 0)$'ı içerir. 1. adım ve 3. adım her $H$ toral alt cebiri için geçerlidir. 4. adım 2. adıma dayanır ve burada $C$, $\mathfrak{sl}_2$'nin bir kopyasını içerir ve nilpotent değildir. 5. ve 6. adımlar 4. adıma dayanır.
2. $\mathbb{C}x$ değişmelidir. $u = ax + by$ için $[u, x] = -by$, ancak $b = 0$ olduğunda $\mathbb{C}x$'in içindedir. Demek ki $N_L(\mathbb{C}x) = \mathbb{C}x$'tir ve $\mathbb{C}x$ bir Cartan alt cebiridir. $\mathbb{C}y$ bir idealdir, dolayısıyla normalleyeni $L$'dir ve bir Cartan alt cebiri değildir.
3. $6\operatorname{tr}(t_\alpha h) = h_2 - h_3$ olduğundan $t_\alpha = \tfrac16\operatorname{diag}(0, 1, -1)$'dir. Demek ki $\alpha(t_\alpha) = \tfrac16 + \tfrac16 = \tfrac13$'tür.
:::

::: answer chk:rtsp-decomposition
1. $\alpha + \alpha = 2\alpha \neq 0$ olduğundan $\kappa(x, x) = 0$'dır. $\kappa$ toplam üzerinde $0$ değildir, çünkü $L_\alpha$'daki $x \neq 0$ için $\kappa(x, y) \neq 0$ olan bir $y \in L_{-\alpha}$ vardır.
2. Parçalar $\operatorname{diag}(1, 1, -2) \in H$, $E_{12} \in L_{\varepsilon_1 - \varepsilon_2}$ ve $2E_{21} \in L_{\varepsilon_2 - \varepsilon_1}$'dir. Yalnızca karşıt parçalar eşlenir: $\kappa(x, x) = 6(1 + 1 + 4) + 2 \cdot 6 \cdot 2\operatorname{tr}(E_{12}E_{21}) = 36 + 24 = 60$'tır.
3. Toplam $12$'dir. $\dim L_{-\alpha} = \dim L_\alpha$ olduğundan $\alpha$ ile birlikte $-\alpha$ da adjoint modülün bir ağırlığıdır ve $-\alpha \neq \alpha$'dır. Demek ki kökler çiftler hâlinde gelir.
:::

::: answer chk:rtsp-sl2
1. Hayır. $\dim L_{-\alpha} = 1$ olduğundan $f_\alpha$ tek bir vektörün bir katıdır ve $[e_\alpha, f_\alpha] = h_\alpha$ çarpanı belirler.
2. $\kappa(h_\alpha, h_\alpha) = 4\kappa(t_\alpha, t_\alpha)/\kappa(t_\alpha, t_\alpha)^2 = 4/\kappa(t_\alpha, t_\alpha)$'dır. $\mathfrak{sl}_3$'te bu $4/\tfrac13 = 12$'dir ve $6\operatorname{tr}\operatorname{diag}(1, 1, 0) = 12$'dir.
3. $H^*$'ın boyutu $1$'dir, dolayısıyla bütün kökler tek bir $\alpha$ kökünün katlarıdır. @thm:rtsp-dim-one gereğince $\Phi = \{\alpha, -\alpha\}$'dır ve her iki kök uzayının boyutu $1$'dir. $\Phi$, $H^*$'ı gerdiğinden bir kök vardır. Demek ki $\dim L = 1 + 2 = 3$'tür.
:::

::: answer chk:rtsp-strings
1. $m = r + q = 3$'tür, dolayısıyla dizi $V(3)$'tür. Değerler $-3, -1, 1, 3$'tür ve $\beta(h_\alpha) = r - q = 1$'dir.
2. $r - q < 0$'dır, dolayısıyla $q > r \geq 0$ ve $q \geq 1$'dir. Demek ki $\beta + \alpha$ dizidedir.
3. $\alpha_1 - \alpha_2$ listede değildir, $\alpha_1 + \alpha_2$ listededir, $\alpha_1 + 2\alpha_2$ listede değildir. Demek ki dizi $\alpha_1, \alpha_1 + \alpha_2$'dir; $r = 0$, $q = 1$ ve $\alpha_1(h_{\alpha_2}) = -1$'dir.
:::

::: answer chk:rtsp-euclidean
1. $h_\beta = \operatorname{diag}(1, 0, -1)$'dir, dolayısıyla $\langle\alpha, \beta\rangle = \alpha(h_\beta) = 1$'dir. $h_\alpha = \operatorname{diag}(1, -1, 0)$'dır, dolayısıyla $\langle\beta, \alpha\rangle = 1$'dir. $(\alpha, \alpha) = (\beta, \beta) = \tfrac13$ ile $(\alpha, \beta) = \tfrac16$ ve $\cos\theta = \tfrac12$ elde ederiz, dolayısıyla açı $60$ derecedir.
2. $\Phi = \{\alpha, -\alpha\}$'dır ve karelerin toplamı $4 + 4 = 8$'dir. Demek ki $1/(\alpha, \alpha) = 2$ ve $(\alpha, \alpha) = \tfrac12$'dir.
3. Her iki sayı da $(\alpha, \beta)$'nın, $0$ olmayan bir sayıyla çarpımıdır, dolayısıyla her biri ancak ve ancak $(\alpha, \beta) = 0$ ise $0$'dır.
:::

::: answer chk:rtsp-classical
1. $\mathfrak{so}_6$ için $n = 3$ ve $2n(n - 1) = 12$'dir. $\mathfrak{sl}_4$ için $4 \cdot 3 = 12$ kök vardır. Her iki durumda da $\dim H = 3$'tür. Her iki cebirin boyutu $15$'tir.
2. $\beta = \varepsilon_1 - \varepsilon_2$ ve $\alpha = 2\varepsilon_2$ olsun. O zaman $\beta + \alpha = \varepsilon_1 + \varepsilon_2$ bir köktür, $\beta + 2\alpha$ ve $\beta - \alpha = \varepsilon_1 - 3\varepsilon_2$ değildir. Demek ki $r = 0$, $q = 1$ ve $r - q = -1$'dir. Eş kök $a_2$'dir ve $\beta(a_2) = -1$'dir.
3. $1' = 3$ ve $2' = 4$ ile bunlar $x = E_{14} - E_{23}$ ve $y = E_{12} - E_{43}$'tür. $xy$'de çarpımlar, $-1$ işaretiyle $E_{14}E_{43} = E_{13}$'tür, ötekiler $0$'dır, dolayısıyla $xy = -E_{13}$'tür. $yx$'te sıfırdan farklı biricik çarpım $-1$ işaretiyle $E_{12}E_{23}$'tür, dolayısıyla $yx = -E_{13}$'tür. Demek ki $[x, y] = 0$'dır.
:::

## Alıştırmalar

::: solution exr:rtsp-sl3-roots
$\varepsilon_1 - \varepsilon_3 = \alpha_1 + \alpha_2$'dir. Değerler $h_1 - h_2 = 4$ ve $h_2 - h_3 = 1$'den çıkar.

| Kök | Bileşim | Kök vektörü | Değer |
| --- | --- | --- | --- |
| $\varepsilon_1 - \varepsilon_2$ | $\alpha_1$ | $E_{12}$ | $4$ |
| $\varepsilon_2 - \varepsilon_3$ | $\alpha_2$ | $E_{23}$ | $1$ |
| $\varepsilon_1 - \varepsilon_3$ | $\alpha_1 + \alpha_2$ | $E_{13}$ | $5$ |
| $\varepsilon_2 - \varepsilon_1$ | $-\alpha_1$ | $E_{21}$ | $-4$ |
| $\varepsilon_3 - \varepsilon_2$ | $-\alpha_2$ | $E_{32}$ | $-1$ |
| $\varepsilon_3 - \varepsilon_1$ | $-\alpha_1 - \alpha_2$ | $E_{31}$ | $-5$ |
:::

::: solution exr:rtsp-toral-sl2
1. $0$ alt cebiri toraldır. $x \neq 0$ yarı basit ise bütün katları yarı basittir ve birbiriyle değişmelidir, dolayısıyla $\mathbb{C}x$ toraldır. Şimdi $T$ toral olsun. $T$ değişmelidir, dolayısıyla $T$'deki $x \neq 0$ için $T$, $x$ ile değişmeli elemanların uzayının içindedir. @ex:rtsp-toral-sl2 örneğine göre bu uzay $\mathbb{C}x$'tir. Demek ki $T = \mathbb{C}x$'tir ve $x$ yarı basittir.
2. @ex:ssla-sl2-types örneğine göre $0$ olmayan bir eleman ancak ve ancak determinantı $0$ değilse yarı basittir. Determinant $e + h = \begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}$ için $-1$, $e - f = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ için $1$'dir. Demek ki bu iki doğru toraldır. $h + e - f = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ için $-1 + 1 = 0$'dır, dolayısıyla bu doğru toral değildir.
:::

::: solution exr:rtsp-a2-strings
Dört kök $\pm\alpha_1$ ve $\pm(\alpha_1 + \alpha_2)$'dir.

- $\alpha = \alpha_1$: $\alpha_2 + \alpha_1$ bir köktür, $\alpha_2 + 2\alpha_1$ ve $\alpha_2 - \alpha_1$ değildir. Dizi, $r = 0$, $q = 1$ olmak üzere $\alpha_2, \alpha_2 + \alpha_1$'dir. $h_\alpha = \operatorname{diag}(1, -1, 0)$ ile $\alpha_2(h_\alpha) = -1$'dir.
- $\alpha = -\alpha_1$: aynı iki kök; $r = 1$, $q = 0$ ve $\alpha_2(h_\alpha) = 1$'dir.
- $\alpha = \alpha_1 + \alpha_2$: $\alpha_2 - \alpha = -\alpha_1$ bir köktür, $\alpha_2 - 2\alpha$ ve $\alpha_2 + \alpha$ değildir. Dizi, $r = 1$, $q = 0$ olmak üzere $-\alpha_1, \alpha_2$'dir. $h_\alpha = \operatorname{diag}(1, 0, -1)$ ile $\alpha_2(h_\alpha) = 0 + 1 = 1$'dir.
- $\alpha = -\alpha_1 - \alpha_2$: aynı iki kök; $r = 0$, $q = 1$ ve $\alpha_2(h_\alpha) = -1$'dir.

Dört durumun hepsinde $r - q = \alpha_2(h_\alpha)$'dır.
:::

::: solution exr:rtsp-tensor-dual
$e_1^*, e_2^*, e_3^*$ dual taban olsun. Dual modül üzerinde $(he_j^*)(v) = -e_j^*(hv)$'dir, dolayısıyla $e_j^*$'ın ağırlığı $-\varepsilon_j$'dir. Demek ki $e_i \otimes e_j^*$'ın ağırlığı $\varepsilon_i - \varepsilon_j$'dir. Ağırlıklar, $i \neq j$ olan ve katlılığı $1$ olan altı $\varepsilon_i - \varepsilon_j$ fonksiyonu ile $e_1 \otimes e_1^*$, $e_2 \otimes e_2^*$, $e_3 \otimes e_3^*$'dan gelen, katlılığı $3$ olan $0$'dır. Toplam $6 + 3 = 9$'dur.

Adjoint modülün de katlılığı $1$ olan aynı altı ağırlığı ve katlılığı $\dim H = 2$ olan $0$ ağırlığı vardır. Fark, tek bir $0$ ağırlığıdır. Bu, skaler matrislerden gelir: $\mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong \mathfrak{gl}_3 = \mathfrak{sl}_3 \oplus \mathbb{C}I$.
:::

::: solution exr:rtsp-toral-abelian
$T$ toral olsun. Birinci ispattaki gibi, $x \in T$ için $\operatorname{ad} x$, $T$ üzerinde köşegenleştirilebilirdir. Orada $0$ değilse, $[x, y] = ay$ olacak biçimde $T$'de bir $y \neq 0$ ve bir $a \neq 0$ vardır.

$[\operatorname{ad} x, \operatorname{ad} y] = a\operatorname{ad} y$ olduğundan $K = \mathbb{C}\operatorname{ad} x + \mathbb{C}\operatorname{ad} y$ uzayı $\mathfrak{gl}(L)$'nin bir alt cebiridir. Türetilmiş cebiri $\mathbb{C}\operatorname{ad} y$'dir ve bu değişmelidir. Demek ki $K$ çözülebilirdir. @cor:nsol-triangular gereğince $L$'nin, $\operatorname{ad} x$ ile $\operatorname{ad} y$'nin üst üçgen olduğu bir tabanı vardır. O zaman $a\operatorname{ad} y$'nin, üst üçgen matrislerin bir komütatörü olarak, köşegeni $0$'dır. Demek ki $\operatorname{ad} y$ nilpotenttir. $y \in T$ olduğundan aynı zamanda köşegenleştirilebilirdir. Demek ki $\operatorname{ad} y = 0$ ve $ay = [x, y] = -(\operatorname{ad} y)(x) = 0$'dır. Bu, $a \neq 0$ ve $y \neq 0$ ile çelişir.
:::

::: solution exr:rtsp-additive
$\varphi : L \otimes V \to V$, $\varphi(x \otimes v) = xv$ olan doğrusal dönüşüm olsun. $y \in L$ için
$$ \varphi(y(x \otimes v)) = \varphi([y, x] \otimes v + x \otimes yv) = [y, x]v + x(yv) = y(xv) = y\varphi(x \otimes v) . $$
Demek ki $\varphi$ bir modül homomorfizmasıdır. $x \in L_\alpha$, $v \in V_\mu$ ve $h \in H$ olsun. O zaman $h(x \otimes v) = \alpha(h)x \otimes v + x \otimes \mu(h)v = (\alpha + \mu)(h)\,x \otimes v$'dir. $h\varphi(u) = \varphi(hu)$ olduğundan bir modül homomorfizması $\alpha + \mu$'nün ağırlık uzayını $\alpha + \mu$'nün ağırlık uzayının içine götürür. Demek ki $xv = \varphi(x \otimes v) \in V_{\mu + \alpha}$'dır.
:::

::: solution exr:rtsp-orthogonality
$\alpha + \beta \neq 0$ olmak üzere $x \in L_\alpha$ ve $y \in L_\beta$ olsun. @prop:rtsp-additive gereğince her $\gamma$ ağırlığı için $\operatorname{ad} y$, $L_\gamma$'yı $L_{\gamma + \beta}$'nın içine, $\operatorname{ad} x \operatorname{ad} y$ ise $L_\gamma$'yı $L_{\gamma + \alpha + \beta}$'nın içine götürür. $L$'nin, ağırlık uzaylarının tabanlarından oluşan bir tabanını alın. $L_\gamma$'nın bir taban vektörünün görüntüsü farklı bir ağırlık uzayının içindedir ya da $0$'dır, dolayısıyla vektörün görüntüdeki kendi katsayısı $0$'dır. Demek ki $\operatorname{ad} x \operatorname{ad} y$'nin matrisinin bütün köşegen elemanları $0$'dır ve $\kappa(x, y) = 0$'dır.
:::

::: solution exr:rtsp-sp4
@ex:lalg-block-shapes örneğine göre $\mathfrak{sp}_4$'ün elemanları, $B$ ve $C$ simetrik olmak üzere, $\begin{bmatrix} A & B \\ C & -A^T \end{bmatrix}$ matrisleridir. Demek ki
$$ x = \begin{bmatrix} a & c & p & q \\ d & b & q & r \\ u & v & -a & -d \\ v & w & -c & -b \end{bmatrix} . $$
On parametre vardır. $H$'yi $a$ ve $b$ verir, yani $\varepsilon_1(h) = a$ ve $\varepsilon_2(h) = b$ olmak üzere $h = \operatorname{diag}(a, b, -a, -b)$'dir. $(i, j)$ yeri, $h$'nin $i$. ve $j$. elemanlarının farkıyla çarpılır.

| Parametre | Matris | Kök |
| --- | --- | --- |
| $c$ | $E_{12} - E_{43}$ | $\varepsilon_1 - \varepsilon_2$ |
| $d$ | $E_{21} - E_{34}$ | $\varepsilon_2 - \varepsilon_1$ |
| $p$ | $E_{13}$ | $2\varepsilon_1$ |
| $q$ | $E_{14} + E_{23}$ | $\varepsilon_1 + \varepsilon_2$ |
| $r$ | $E_{24}$ | $2\varepsilon_2$ |
| $u$ | $E_{31}$ | $-2\varepsilon_1$ |
| $v$ | $E_{32} + E_{41}$ | $-\varepsilon_1 - \varepsilon_2$ |
| $w$ | $E_{42}$ | $-2\varepsilon_2$ |

İki yeri olan her satırda iki fark aynıdır. $q$ için bunlar $(1, 4)$'te $a - (-b)$ ve $(2, 3)$'te $b - (-a)$'dır. Her $\operatorname{ad} h$, tablonun tabanı ile $H$'nin bir tabanından oluşan tabanda köşegendir, dolayısıyla $H$ toraldır. Sekiz fonksiyon birbirinden farklıdır ve $0$ değildir, dolayısıyla $H$ ile değişmeli elemanlar yalnızca $a$ ve $b$'si olanlardır. Demek ki $H$ maksimal toraldır ve her kök uzayı, kendi satırındaki matrisin gerdiği doğrudur.
:::

::: solution exr:rtsp-sln-length
$h_\alpha = E_{ii} - E_{jj}$ olmak üzere $\alpha = \varepsilon_i - \varepsilon_j$ olsun. $\gamma = \varepsilon_k - \varepsilon_l$ için $\gamma(h_\alpha)$ sayısı, $h_\alpha$'nın $k$ yerindeki elemanı eksi $l$ yerindeki elemanıdır.

- Bu sayı yalnızca $\gamma = \alpha$ için $2$, yalnızca $\gamma = -\alpha$ için $-2$'dir.
- $k = i$ ve $l \neq i, j$ için, ayrıca $l = j$ ve $k \neq i, j$ için $1$'dir. Bunlar $2(n - 2)$ köktür. Aynı biçimde $2(n - 2)$ kök için $-1$'dir.
- $k$ ve $l$'nin ikisi de $i$'den ve $j$'den farklı olduğunda $0$'dır. Bunlar $(n - 2)(n - 3)$ köktür.

Toplam, olması gerektiği gibi, $2 + 4(n - 2) + (n - 2)(n - 3) = n^2 - n$'dir. Karelerin toplamı $2 \cdot 4 + 4(n - 2) = 4n$'dir. Demek ki $1/(\alpha, \alpha) = \tfrac14 \cdot 4n = n$'dir.
:::

::: solution exr:rtsp-direct-sum
$x_i \in L_i$ için $\operatorname{ad}(x_1 + x_2)$ operatörü $L_1$ üzerinde $\operatorname{ad} x_1$ olarak, $L_2$ üzerinde $\operatorname{ad} x_2$ olarak etki eder. Demek ki $h_i \in H_i$ için $h_1 + h_2$ elemanı yarı basittir ve $H$ toraldır. $x_1 + x_2$, $H$ ile değişmeli ise $x_i$, $H_i$ ile değişmelidir, dolayısıyla @thm:rtsp-centralizer gereğince $x_i \in C_{L_i}(H_i) = H_i$'dir. Demek ki $C_L(H) = H$'dir. Daha büyük bir toral alt cebir değişmeli olurdu ve $C_L(H)$'nin içinde bulunurdu, dolayısıyla $H$ maksimaldir.

$\alpha \in \Phi_1$ için $\tilde\alpha \in H^*$, $h_1 + h_2 \mapsto \alpha(h_1)$ fonksiyonu olsun ve $\beta \in \Phi_2$ için $\tilde\beta$'yı aynı biçimde tanımlayın. $x \in (L_1)_\alpha$ için $[h_1 + h_2, x] = \alpha(h_1)x$'tir. Demek ki bu kök uzayları $\tilde\alpha$ ağırlıklarına aittir ve $L$, $H$ ile bütün $\tilde\alpha$ ve $\tilde\beta$'ların uzaylarının toplamıdır. Demek ki $L$'nin kökleri $\tilde\alpha$ ve $\tilde\beta$ fonksiyonlarıdır.

$L$ üzerinde $\operatorname{ad} x_1 \operatorname{ad} x_2 = 0$ olduğundan $L$'nin Killing formu $L_1$ ile $L_2$ arasında $0$'dır. $L_1$ üzerinde $L_1$'in Killing formudur (@prop:kill-ideal-restriction). Demek ki $\alpha \in \Phi_1$ için $t_{\tilde\alpha}$ elemanı $t_\alpha \in H_1$'dir: $H_1$ üzerinde doğru değerleri, $H_2$ üzerinde ise $0$ verir. Demek ki $(\tilde\beta, \tilde\alpha) = \tilde\beta(t_{\tilde\alpha}) = 0$'dır.
:::

::: solution exr:rtsp-compute
Paketin `TestPrint` testi, `Roots`'u `SP(2)` ve `SO(5)` üzerinde çağırır ve her kökü, $a_1$ ile $a_2$'deki değerleriyle, eş kökünün köşegeniyle birlikte yazdırır. Onu `examples` klasöründe `go test ./A9/roots -run TestPrint -v` ile çalıştırın. Her çiftin bir kökü için çıktı aşağıdaki gibidir. Negatiflerin eş kökleri karşıttır.

| Cebir | $a_1, a_2$'deki değerler | Kök | Eş kökün köşegeni | $a_1, a_2$ cinsinden |
| --- | --- | --- | --- | --- |
| $\mathfrak{sp}_4$ | $2, 0$ | $2\varepsilon_1$ | $1, 0, -1, 0$ | $a_1$ |
| $\mathfrak{sp}_4$ | $0, 2$ | $2\varepsilon_2$ | $0, 1, 0, -1$ | $a_2$ |
| $\mathfrak{sp}_4$ | $1, 1$ | $\varepsilon_1 + \varepsilon_2$ | $1, 1, -1, -1$ | $a_1 + a_2$ |
| $\mathfrak{sp}_4$ | $1, -1$ | $\varepsilon_1 - \varepsilon_2$ | $1, -1, -1, 1$ | $a_1 - a_2$ |
| $\mathfrak{so}_5$ | $1, 0$ | $\varepsilon_1$ | $2, 0, -2, 0, 0$ | $2a_1$ |
| $\mathfrak{so}_5$ | $0, 1$ | $\varepsilon_2$ | $0, 2, 0, -2, 0$ | $2a_2$ |
| $\mathfrak{so}_5$ | $1, 1$ | $\varepsilon_1 + \varepsilon_2$ | $1, 1, -1, -1, 0$ | $a_1 + a_2$ |
| $\mathfrak{so}_5$ | $1, -1$ | $\varepsilon_1 - \varepsilon_2$ | $1, -1, -1, 1, 0$ | $a_1 - a_2$ |

Son sütun @eq:rtsp-classical-coroots ile uyuşur. Her $\alpha$ kökü için $\alpha(h_\alpha)$ değeri $2$'dir: örneğin $2\varepsilon_1$'in $a_1$'deki değeri $2 \cdot 1$, $\varepsilon_1$'in $2a_1$'deki değeri $2$'dir.
:::

::: solution exr:rtsp-lean
```lean
import Mathlib

open LieAlgebra LieModule

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L] [LieAlgebra.IsKilling K L]
    (H : LieSubalgebra K L) [H.IsCartanSubalgebra] [IsTriangularizable K H L]
    (α : Weight K H L) (hα : α.IsNonZero) :
    Module.finrank K (rootSpace H α) = 1 :=
  LieAlgebra.IsKilling.finrank_rootSpace_eq_one α hα
```

`IsKilling`, Killing formunun dejenere olmadığını söyler. `IsTriangularizable`, $H$'nin elemanlarının $L$ üzerinde bütün özdeğerleri $K$'de olacak biçimde etki ettiğini söyler; bu, $\mathbb{C}$ üzerinde kendiliğinden sağlanır. Mathlib'de bir `Weight`, ağırlık uzayı sıfırdan farklı olan bir fonksiyondur, dolayısıyla `hα` onu bir kök yapar.
:::

::: solution exr:rtsp-dim-one
$h = h_\alpha$ olmak üzere $e, h, f$, $\alpha$'nın üçlüsü ve $P$ şu uzay olsun:
$$ P = \mathbb{C}f \oplus H \oplus \bigoplus_{k \geq 1} L_{k\alpha} . $$
*$P$, $\operatorname{ad} e$, $\operatorname{ad} f$ ve $\operatorname{ad} h$ altında değişmezdir.* $\operatorname{ad} h$ için bu, her toplam terimi için geçerlidir. $\operatorname{ad} e$, $f$'yi $h \in H$'ye, $H$'yi $L_\alpha$'nın içine ve $L_{k\alpha}$'yı $L_{(k + 1)\alpha}$'nın içine götürür. $\operatorname{ad} f$, $f$'yi $0$'a, $H$'yi $\mathbb{C}f$'nin içine, $L_\alpha$'yı $H$'nin içine ve $k \geq 2$ için $L_{k\alpha}$'yı $L_{(k - 1)\alpha}$'nın içine götürür.

*İz.* $P$ üzerinde $\operatorname{ad} h = [\operatorname{ad} e, \operatorname{ad} f]$'dir, dolayısıyla izi $0$'dır. Toplam terimleri üzerinde $h$, $-2$, $0$ ve $2k$ sayılarıyla etki eder. Demek ki
$$ 0 = -2 + 2\dim L_\alpha + 4\dim L_{2\alpha} + 6\dim L_{3\alpha} + \dots . $$
$\dim L_\alpha \geq 1$ olduğundan $\dim L_\alpha = 1$ ve $k \geq 2$ için $L_{k\alpha} = 0$ elde ederiz. Bu, her kök için geçerlidir. Demek ki $k \geq 2$ olan $k$ tam sayıları için, @lem:rtsp-root-facts gereğince $k \leq -2$ için de, $k\alpha \notin \Phi$'dir.

*Bütün karmaşık katlar.* $c \in \mathbb{C}$ olmak üzere $c\alpha \in \Phi$ olsun. O zaman $c \neq 0$'dır. $h_\alpha$'nın $L$ modülü üzerindeki özdeğerleri tam sayıdır (@cor:ssla-integer-eigenvalues), dolayısıyla $2c = (c\alpha)(h_\alpha) \in \mathbb{Z}$'dir. $\gamma = c\alpha$ kökü için $\alpha = \tfrac1c\gamma$'dır, dolayısıyla $\tfrac2c \in \mathbb{Z}$ de geçerlidir. $2c$ ve $2/c$ tam sayılarının çarpımı $4$'tür, dolayısıyla $2c \in \{\pm1, \pm2, \pm4\}$'tür. $c = \pm2$ durumu dışlanmıştı. $c = \pm\tfrac12$ ise $\alpha = \pm2\gamma$'dır; bu da $\gamma$ kökü için dışlanmıştı. Demek ki $c = \pm1$'dir.
:::

::: solution exr:rtsp-string
$e, h, f$, $\alpha$'nın üçlüsü olsun. $a \leq i \leq b$ alıştırmadaki gibi bir kesintisiz aralık, $R$ de onun kök uzaylarının toplamı olsun. $L_{\beta + (a - 1)\alpha} = 0$ ve $L_{\beta + (b + 1)\alpha} = 0$ olduğundan $R$, $\operatorname{ad} e$ ve $\operatorname{ad} f$ altında değişmezdir. Demek ki $\operatorname{ad} h = [\operatorname{ad} e, \operatorname{ad} f]$'nin $R$ üzerindeki izi $0$'dır. Kök uzaylarının boyutu $1$'dir, dolayısıyla
$$ 0 = \sum_{i=a}^b (\beta(h) + 2i) = (b - a + 1)(\beta(h) + a + b), \qquad \beta(h) = -(a + b) . $$

*Madde 1 ve 2.* $b < a'$ olmak üzere birbirinden farklı iki $a \leq i \leq b$ ve $a' \leq i \leq b'$ kesintisiz aralığı olduğunu varsayın. O zaman $a < a'$ ve $b < b'$'dür, ama $a + b = -\beta(h) = a' + b'$'dür. Bu bir çelişkidir. Demek ki tek bir kesintisiz aralık vardır. Bu aralık $0$'ı içerir, dolayısıyla $r, q \geq 0$ olmak üzere $a = -r$, $b = q$ ve $\beta(h) = r - q$'dur.

*Madde 3.* $\alpha + \beta \in \Phi$ olsun, dolayısıyla $q \geq 1$'dir. $[e, L_\beta] = 0$ olduğunu varsayın. O zaman $-r \leq i \leq 0$ olan $L_{\beta + i\alpha}$'ların toplamı $\operatorname{ad} e$ ve $\operatorname{ad} f$ altında değişmezdir. Aynı iz akıl yürütmesi $\beta(h) = r$ verir. Ama $\beta(h) = r - q$'dur, dolayısıyla $q = 0$'dır; bu bir çelişkidir. Demek ki $[e, L_\beta]$, $L_{\alpha + \beta}$ doğrusunun sıfırdan farklı bir alt uzayıdır ve ona eşittir.
:::

::: solution exr:rtsp-so-odd
$L = \mathfrak{so}_{2n+1}$, $V$'nin $B(xu, u') + B(u, xu') = 0$ olan $x$ operatörlerinden oluşsun.

*Görüntü $L$'nin içindedir.* $y = \varphi(v \wedge w)$ olsun. $(v, w) \mapsto y$ dönüşümü çift doğrusal ve alternedir, dolayısıyla $\varphi$, $\Lambda^2V$ üzerinde tanımlıdır. Şimdi $B(yu, u') = B(w, u)B(v, u') - B(v, u)B(w, u')$'dür. $u$ ile $u'$'nün yerlerini değiştirmek işareti değiştirir, dolayısıyla $B(yu, u') + B(u, yu') = 0$'dır.

*$\varphi$ bir homomorfizmadır.* $x \in L$ için $B(w, xu) = -B(xw, u)$'yu kullanın:
$$ \begin{aligned} [x, y]u &= x(yu) - y(xu) \\ &= B(w, u)xv - B(v, u)xw + B(xw, u)v - B(xv, u)w \\ &= \varphi(xv \wedge w)u + \varphi(v \wedge xw)u . \end{aligned} $$
Demek ki $[x, \varphi(v \wedge w)] = \varphi(x(v \wedge w))$'dir.

*$\varphi$ birebir örtendir.* Bir $e_a$ taban vektörü için $e_{\bar a}$, $B(e_a, e_{\bar a}) = 1$ olan taban vektörü olsun; demek ki $\bar i = i'$, $\overline{i'} = i$, $\bar o = o$'dur. O zaman $\varphi(e_a \wedge e_b) = E_{a\bar b} - E_{b\bar a}$'dır. Farklı $a \neq b$ çiftleri için bu matrisler, farklı yerleri kullandıklarından, bağımsızdır. Demek ki $\varphi$ birebirdir. Her iki uzayın boyutu $n(2n + 1)$'dir, dolayısıyla $\varphi$ bir izomorfizmadır.

*Kökler.* $V$'nin ağırlıkları, her birinin katlılığı $1$ olan $\varepsilon_i, -\varepsilon_i, 0$'dır. $v$ ve $w$'nin ağırlıkları $\mu$ ve $\nu$ ise $v \wedge w$'nin ağırlığı $\mu + \nu$'dür. Demek ki $\Lambda^2V$'nin ağırlıkları, birbirinden farklı iki taban vektöründen oluşan çiftler üzerinden toplamlardır. $\varepsilon_i, -\varepsilon_i$ çiftleri, katlılığı $n = \dim H$ olan $0$ ağırlığını verir. Ötekiler $i < j$ olan $\pm\varepsilon_i \pm \varepsilon_j$ ve $\pm\varepsilon_i + 0$'dır; her biri bir kez geçer. Demek ki $\Phi$'nin, tablodaki gibi, $4 \cdot \tfrac12n(n - 1) + 2n = 2n^2$ elemanı vardır.
:::

::: solution exr:rtsp-nilpotent-cartan
1. $K$, $L/K$ bölüm uzayı üzerinde $y(x + K) = [y, x] + K$ ile etki eder; $[K, K] \subseteq K$ olduğundan bu iyi tanımlıdır. $L$ nilpotent olduğundan $y \in K$ için $\operatorname{ad} y$ operatörü $L$ üzerinde nilpotenttir. Demek ki $y$, $L/K$ üzerinde nilpotent bir operatör olarak etki eder. $L/K \neq 0$ olduğundan @thm:nsol-engel-common, bütün $y \in K$'lerin $0$'a götürdüğü bir $x + K \neq 0$ vektörü verir. Bu, $x \notin K$ olduğunu ve her $y \in K$ için $[y, x] \in K$ olduğunu söyler. Demek ki $x \in N_L(K)$ ve $x \notin K$'dir.
2. $L$ nilpotenttir ve $N_L(L) = L$'dir. Demek ki $L$ bir Cartan alt cebiridir. Bir $K \neq L$ alt cebiri 1. maddeye göre normalleyenine eşit değildir, dolayısıyla bir Cartan alt cebiri değildir. Heisenberg cebirinde $x = ap + bq + cz$ olsun. O zaman $[x, p] = -bz$'dir ve bu ancak $b = 0$ olduğunda $\mathbb{C}p$'nin içindedir. Demek ki $N_L(\mathbb{C}p) = \mathbb{C}p \oplus \mathbb{C}z$'dir; bu, $\mathbb{C}p$'den daha büyüktür.
:::

::: solution exr:rtsp-sln-conjugate
1. Her $x \in T$, $\mathfrak{sl}_n$'nin yarı basit bir elemanıdır, dolayısıyla $\mathbb{C}^n$ üzerinde köşegenleştirilebilir bir matrisle etki eder (@thm:ssla-preserve-jordan). @prop:rtsp-weight-decomposition gereğince $\mathbb{C}^n$'nin, $T$'nin ortak özvektörlerinden oluşan bir $v_1, \dots, v_n$ tabanı vardır. Sütunları bunlar olan $P$ matrisinin determinantı $1$ olacak biçimde $v_1$'i bir sayıyla çarpın. O zaman her $x \in T$ için $P^{-1}xP$, izi $0$ olan bir köşegen matristir. $g = P^{-1}$ koyun.

2. $x \mapsto gxg^{-1}$ dönüşümü $\mathfrak{sl}_n$'nin bir otomorfizmasıdır. Demek ki maksimal bir $T$ toral alt cebirini maksimal bir toral alt cebir üzerine götürür ve 1. maddeye göre bu, $D$'nin içindedir. $D$ toraldır, dolayısıyla $gTg^{-1} = D$ ve $T = g^{-1}Dg$'dir.

3. $x \in K$ olsun. @thm:ssla-abstract-jordan gereğince $\operatorname{ad} x_s$, $\operatorname{ad} x$'in köşegenleştirilebilir parçasıdır. Demek ki $\operatorname{ad} x$'in bir polinomudur (@thm:minp-jordan-chevalley). Bu polinomun sabit terimi yoktur: $x \neq 0$ için $[x, x] = 0$ denklemi, $0$'ın $\operatorname{ad} x$'in bir özdeğeri olduğunu gösterir ve $\operatorname{ad} x_s$, bunun $x$ özvektörü üzerinde $0$'dır. Demek ki polinomun $0$'daki değeri $0$'dır. $[x, K] \subseteq K$ olduğundan $[x_s, K] \subseteq K$ elde ederiz. Demek ki $x_s \in N(K) = K$ ve $x_n = x - x_s \in K$'dir.

$K$ nilpotenttir, dolayısıyla $\operatorname{ad} x$, $K$ üzerinde nilpotenttir. Demek ki $\operatorname{ad} x$'in sabit terimi olmayan bir polinomu olan $\operatorname{ad} x_s$, $K$ üzerinde nilpotenttir. Aynı zamanda köşegenleştirilebilirdir. Demek ki $[x_s, K] = 0$'dır. @prop:rtsp-commuting-toral gereğince $x_s$'lerin $T$ germesi bir toral alt cebirdir. $K$'nin içindedir ve $[T, K] = 0$'dır. $T$'nin her elemanı yarı basittir ve $K$'dedir, dolayısıyla kendi $x_s$ parçasıdır. Demek ki $T$, $x_s$'lerin kümesidir.

4. $\mathbb{C}^n = V_1 \oplus \dots \oplus V_r$, $T$'nin ağırlık uzaylarına ayrışım olsun. $K$, $T$ ile değişmeli olduğundan her $V_i$, $K$ altında değişmezdir. $V_i$ üzerinde her $x \in K$'nin tek bir özdeğeri vardır, o da $x_s$'ninkidir, çünkü $x_n$ nilpotenttir ve $x_s$ ile değişmelidir. @cor:nsol-triangular ile her $V_i$'de, $K$'nin üst üçgen olduğu bir taban seçin. Bunlar birlikte $\mathbb{C}^n$'nin bir tabanını oluşturur. $\mathfrak{n}$, her $V_i$'yi kendi içine götüren ve orada kesin üst üçgen olan matrislerin kümesi olsun. Demek ki $x \in K$ için $x_n \in \mathfrak{n}$ ve $\mathfrak{m} = K \cap \mathfrak{n}$ olmak üzere $K = T \oplus \mathfrak{m}$'dir.

*$\mathfrak{m} = \mathfrak{n}$'dir.* $\mathfrak{n}$ cebiri nilpotenttir. $\mathfrak{m} \neq \mathfrak{n}$ ise @exr:rtsp-nilpotent-cartan alıştırmasına göre $[y, \mathfrak{m}] \subseteq \mathfrak{m}$ olan bir $y \in \mathfrak{n}$, $y \notin \mathfrak{m}$ vardır. Ayrıca $T$ her $V_i$ üzerinde skalerlerle etki ettiğinden $[y, T] = 0$'dır. Demek ki $y \in N(K) = K$ ve $y \in K \cap \mathfrak{n} = \mathfrak{m}$'dir; bu bir çelişkidir.

*Bütün $V_i$'lerin boyutu $1$'dir.* $\dim V_i \geq 2$ olduğunu varsayın. $u$, $V_i$'nin ilk iki taban vektöründe elemanları $1, -1$, başka yerlerde $0$ olan köşegen matris olsun. İzi $0$'dır, $T$ ile değişmelidir ve $[u, \mathfrak{n}] \subseteq \mathfrak{n}$'dir. Demek ki $u \in N(K) = K = T \oplus \mathfrak{n}$'dir. Ama $T \oplus \mathfrak{n}$'nin elemanlarının $V_i$ üzerindeki köşegen elemanları birbirine eşittir; bu bir çelişkidir.

Demek ki $\mathfrak{n} = 0$'dır ve $K = T$ bir toral alt cebirdir. Maksimaldir: daha büyük bir toral alt cebir değişmelidir, dolayısıyla $N(K) = K$'nin içindedir. 2. maddeye göre $K$, $D$'ye eşleniktir.
:::

::: solution exr:rtsp-g2
1. $\beta(h_\alpha) = -3 \neq \pm2$ olduğundan $\beta \neq \pm\alpha$'dır. $\beta$'nın $\alpha$ boyunca dizisi için $r - q = \beta(h_\alpha) = -3$ olsun. Demek ki $q \geq 3$'tür ve $\beta + \alpha$, $\beta + 2\alpha$, $\beta + 3\alpha$ köktür. $\gamma = 3\alpha + \beta$'nın $h_\beta$'daki değeri $3 \cdot (-1) + 2 = -1$'dir. @cor:rtsp-reflection-closed gereğince $\gamma + \beta = 3\alpha + 2\beta$ bir köktür. Her kökle birlikte negatifi de bir köktür. Bu, $12$ fonksiyonu verir. $\alpha$ ve $\beta$ bağımsız olduğundan bunlar birbirinden farklıdır.

2. $2(\beta, \alpha)/(\alpha, \alpha) = -3$ ve $2(\beta, \alpha)/(\beta, \beta) = -1$'den $(\beta, \beta) = 3(\alpha, \alpha)$ elde ederiz. Birimi $(\alpha, \alpha) = 1$ olacak biçimde seçin. O zaman $(\beta, \beta) = 3$ ve $(\alpha, \beta) = -\tfrac32$'dir. Demek ki $\cos\theta = -\tfrac{3}{2\sqrt3} = -\tfrac{\sqrt3}{2}$'dir ve $\alpha$'dan $\beta$'ya olan açı $150$ derecedir. Koordinatlarla $\alpha = (1, 0)$ ve $\beta = (-\tfrac32, \tfrac{\sqrt3}{2})$'dir. Bu şunu verir:

| Kök | Vektör | Uzunluğun karesi | Açı |
| --- | --- | --- | --- |
| $\alpha$ | $(1, 0)$ | $1$ | $0$ |
| $3\alpha + \beta$ | $(\tfrac32, \tfrac{\sqrt3}{2})$ | $3$ | $30$ |
| $2\alpha + \beta$ | $(\tfrac12, \tfrac{\sqrt3}{2})$ | $1$ | $60$ |
| $3\alpha + 2\beta$ | $(0, \sqrt3)$ | $3$ | $90$ |
| $\alpha + \beta$ | $(-\tfrac12, \tfrac{\sqrt3}{2})$ | $1$ | $120$ |
| $\beta$ | $(-\tfrac32, \tfrac{\sqrt3}{2})$ | $3$ | $150$ |

Negatiflerle birlikte, $30$ derecenin her katında $12$ vektörden biri bulunur. Bir $\gamma$ kökü daha olduğunu varsayın. @thm:rtsp-dim-one gereğince bunların hiçbirinin bir katı değildir. Demek ki $12$ kökten bir $\delta$ ile $0 < \theta \leq 15$ derece olan bir $\theta$ açısı oluşturur. O zaman
$$ \langle\gamma, \delta\rangle\langle\delta, \gamma\rangle = \frac{4(\gamma, \delta)^2}{(\gamma, \gamma)(\delta, \delta)} = 4\cos^2\theta . $$
Sol taraf bir tam sayıdır. Sağ taraf $4$'ten küçüktür ve en az $4\cos^2 15^\circ = 2 + \sqrt3 > 3.7$'dir. Bu bir çelişkidir. Demek ki $\Phi$'nin tam olarak $12$ elemanı vardır.

3. $\operatorname{ad} h$ operatörü $H$ üzerinde $0$'dır, boyutu $1$ olan her $L_\gamma$ üzerinde ise $\gamma(h)$'dir. Demek ki $\dim L = 2 + 12 = 14$'tür ve karakteristik polinom şudur:
$$ \begin{gathered} t^2(t^2 - a^2)(t^2 - b^2)(t^2 - (a + b)^2)(t^2 - (2a + b)^2) \\ {} \cdot (t^2 - (3a + b)^2)(t^2 - (3a + 2b)^2) . \end{gathered} $$
Alıştırma, $L$'nin nasıl görünmesi gerektiğini gösterir. Böyle bir cebirin var olduğu ayrı bir olgudur; onu Bölüm 9 ispatlar.
:::
