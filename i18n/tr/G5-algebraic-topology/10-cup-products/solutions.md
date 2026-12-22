---
title: "Çözümler"
source: content/G5-algebraic-topology/10-cup-products/solutions.md
source_hash: "4d7738fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cup-examples
1. $T^2$ ve $W$ için kompleks $\mathbb{Z} \xleftarrow{0} \mathbb{Z}^2 \xleftarrow{0} \mathbb{Z}$'dir.
2. @prop:cell-surfaces gereğince $M_2$ için $H_0 \cong \mathbb{Z}$, $H_1 \cong \mathbb{Z}^4$ ve $H_2 \cong \mathbb{Z}$'dir. @eq:exc-wedge gereğince dört çember ile bir kürenin kama toplamının grupları aynıdır.
3. Bir $0$-simpleks bir $x$ noktasıdır ve ön ve arka $0$-yüzlerinin ikisi de $x$'tir. Demek ki çarpım $\varphi(x) \psi(x)$'tir.
:::

::: answer chk:cup-product
1. $(\varphi \smile \psi)(\sigma) = \varphi(\sigma | [v_0, v_1]) \, \psi(\sigma | [v_1, v_2])$ ve $(\psi \smile \varphi)(\sigma) = \psi(\sigma | [v_0, v_1]) \, \varphi(\sigma | [v_1, v_2])$'dir. $\sigma$, $\mathbb{R}^2$'deki $[0, e_1, e_1 + e_2]$ afin simpleksi olsun. $\varphi$, $\sigma | [v_0, v_1]$ ayrıtı üzerinde $1$ ve öteki bütün $1$-simpleksler üzerinde $0$ olsun; $\psi$ yalnızca $\sigma | [v_1, v_2]$ üzerinde $1$ olsun. O zaman değerler $1$ ve $0$'dır.
2. $\sigma$, $x_0$'dan $x_1$'e gitsin. O zaman $\delta(\varphi \psi)(\sigma) = \varphi(x_1) \psi(x_1) - \varphi(x_0) \psi(x_0)$'dır. @eq:cup-leibniz formülünün sağ tarafı $(\varphi(x_1) - \varphi(x_0)) \psi(x_1) + \varphi(x_0) (\psi(x_1) - \psi(x_0))$, yani aynısıdır.
3. $\varepsilon_0, \ldots, \varepsilon_4 = 1, -1, -1, 1, 1$'dir. $p = q = 1$ için $\varepsilon_2 = -1 = (-1)^1 \varepsilon_1 \varepsilon_1$'dir.
:::

::: answer chk:cup-computations
1. $(\alpha + \beta)(\alpha - \beta) = \alpha^2 - \alpha \beta + \beta \alpha - \beta^2 = - 2 \gamma$ ve $(\alpha + \beta)^2 = \alpha \beta + \beta \alpha = 0$'dır.
2. Çarpanlar $\sigma$ üzerinde $c$ ve $b$'yi, $\tau$ üzerinde $b$ ve $a$'yı okur. $\varphi(b) = 0$ olduğundan iki değer de $0$'dır.
3. $H^*(S^1 \vee S^2)$'nin tabanı $0$, $1$, $2$ derecelerinde $1$, $x$, $y$'dir. @prop:cup-wedge gereğince $x y = 0$'dır ve $H^2(S^1) = 0$ olduğundan $x^2 = r^*(u^2) = 0$'dır. Demek ki $x$ ve $y$'nin bütün çarpımları $0$'dır.
:::

::: answer chk:cup-kunneth
1. Taban, $x^2 = 0$ ve $y^2 = 0$ olmak üzere, $0$, $2$, $4$, $6$ derecelerinde $1$, $x = u \times 1$, $y = 1 \times v$ ve $x y = u \times v$'dir. $S^6$ küresinin $2$ ve $4$ derecelerinde sınıfı yoktur.
2. İlk iki çarpan $\alpha_1 \alpha_2 + \alpha_1 \alpha_3 + \alpha_2 \alpha_3$ verir. $\alpha_1 + \alpha_3$ ile çarpınca geriye $\alpha_1 \alpha_2 \alpha_3 + \alpha_2 \alpha_3 \alpha_1 = 2 \alpha_1 \alpha_2 \alpha_3$ kalır.
3. $\mathbb{Z}/2$ cismi üzerinde teorem uygulanır. Halka $\mathbb{Z}/2[a, b] / (a^3, b^3)$'tür ve $0$'dan $4$'e kadar olan derecelerdeki boyutlar $1, 2, 3, 2, 1$'dir.
:::

::: answer chk:cup-projective
1. $0 \le k \le 5$ için $\alpha^k \ne 0$'dır. $k = 0, 2, 4, 6$ için $H^k(\mathbb{C}P^3) \ne 0$'dır.
2. $P = \{ z_2 = 0 \}$, $Q = \{ z_0 = 0 \}$, $\Pi = \{ z_1 = 0 \}$ ve $x = [0 : 1 : 0]$'dır.
3. $H^2(\mathbb{C}P^2) = \mathbb{Z} \alpha$'dır, dolayısıyla $f^* \alpha = d \alpha$ ve $f^*(\alpha^2) = (f^* \alpha)^2 = d^2 \alpha^2$'dir.
:::

::: answer chk:cup-borsuk-ulam
1. $x^2 + y = x^2 - y$, $y = 0$ verir, dolayısıyla noktalar $(\pm 1, 0)$'dır.
2. $S^{n-1}$'in $S^n$'nin ekvatoru olarak içerme dönüşümü. Teorem yalnızca daha düşük boyutlu bir küreye giden tek dönüşümleri yasaklar.
3. Evet, içerme dönüşümü. Sıcaklık, basınç ve nem gibi üç ölçümle teorem bir ikili vermez.
:::

::: answer chk:cup-hopf
1. $n = 1$ için $n$ ve $2 n$ boyutlu hücreler komşudur. O zaman $C_f = S^1 \cup_d e^2$ için, $d \ne 0$ ise, $H^2 \cong \mathbb{Z}/|d|$'dir ve $b$ üreteci yoktur; $d = 2$ için bu uzay $\mathbb{R}P^2$'dir.
2. $h(\lambda, 0) = [\lambda : 0] = [1 : 0]$'dır ve $h(z_1, z_2) = [1 : 0]$, $z_2 = 0$ ve $|z_1| = 1$ olmasını zorunlu kılar. $(0, 1)$'den geçen lif $\{ (0, \lambda) : |\lambda| = 1 \}$'dir.
3. Burada $n = 3$ tek sayıdır, dolayısıyla madde 1 uygulanır.
:::

## Alıştırmalar

::: solution exr:cup-torus-table
1. $(x^* \smile y^*)(\sigma) = x^*(a) y^*(b)$ ve $(x^* \smile y^*)(\tau) = x^*(b) y^*(a)$'dır. Demek ki $a^* \smile b^* = \sigma^*$, $b^* \smile a^* = \tau^*$'dır ve öteki yedi çarpım $0$'dır.
2. $(a^* + c^*) \smile (b^* + c^*) = a^* \smile b^* = \sigma^*$ ve aynı biçimde $(b^* + c^*) \smile (a^* + c^*) = \tau^*$'dır, iki kare ise $0$'dır.
3. Hiçbir üçgenin $c$'ye eşit bir ön ya da arka ayrıtı yoktur. Demek ki, $\delta c^* = - \sigma^* - \tau^*$ olduğu hâlde, $c^*$ ile her çarpım $0$'dır.
:::

::: solution exr:cup-s2xs2
1. Taban, $0$, $2$, $2$, $4$ derecelerinde, $1$, $x$, $y$, $u \times u$'dur. @prop:cup-cross-ring gereğince $x^2 = u^2 \times 1 = 0$, $y^2 = 0$ ve $x y = u \times u$'dur, dereceler çift olduğundan da $y x = x y$'dir.
2. $(x + y)^2 = x^2 + x y + y x + y^2 = 2 \, u \times u$'dur.
3. İkisinin de $0$, $2$, $4$ derecelerindeki grupları $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$'dir. Kama toplamında $2$ dereceli iki sınıfın her çarpımı, @prop:cup-wedge ve $H^4(S^2) = 0$ gereğince, $0$'dır. $S^2 \times S^2$'de $x y \ne 0$'dır.
:::

::: solution exr:cup-odd-square
1. @thm:cup-commutative gereğince $b a = (-1)^{p q} a b = - a b$'dir. Demek ki $(a + b)^2 = a^2 + a b + b a + b^2 = a^2 + b^2$ ve $(a b)^2 = a (b a) b = - a^2 b^2$'dir.
2. $2 a^k = (2 a^2) a^{k-2} = 0$'dır.
3. $2 \alpha^2 = 0$'dır ve $H^2(T^n) \cong \mathbb{Z}^{\binom{n}{2}}$ serbesttir, dolayısıyla $\alpha^2 = 0$'dır. Doğrudan, $(\sum c_i \alpha_i)^2 = \sum_{i < j} c_i c_j (\alpha_i \alpha_j + \alpha_j \alpha_i) = 0$'dır.
:::

::: solution exr:cup-h0
1. Bir $\varphi$ $0$-koçevrimi için, $x_0$'dan $x_1$'e giden her yol için $\varphi(x_1) = \varphi(x_0)$'dır, dolayısıyla $\varphi$ sabittir. $0$ derecesinde kosınır yoktur.
2. $r$ sınıfı sabit $r$ kozinciridir ve $(r \smile \varphi)(\sigma) = r \varphi(\sigma)$'dır.
3. Koçevrimler, her bileşen üzerinde sabit olan fonksiyonlardır. Özdeşlikler noktasal olarak geçerlidir.
:::

::: solution exr:cup-klein
1. $x = s \alpha + t \beta$ için, $[\sigma^*] = [\tau^*]$ ve $2 = 0$ olduğundan, $x^2 = s t (\alpha \beta + \beta \alpha) + t^2 \beta^2 = t [\sigma^*]$'dır. Demek ki $x^2 \ne 0$, ancak ve ancak $x = \beta$ ya da $x = \alpha + \beta$ ise geçerlidir.
2. Simit üzerinde her $x \in H^1(T^2; \mathbb{Z}/2)$ için $x^2 = 0$'dır (@ex:cup-klein). Bir halka izomorfizması kareleri korurdu.
3. $(x + y)^2 = x^2 + y^2 + x y + y x$'tir ve @thm:cup-commutative gereğince $x y + y x = 0$'dır. Çekirdek $\{ 0, \alpha \}$'dır.
:::

::: solution exr:cup-genus
1. $x = \sum (s_i \alpha_i + t_i \beta_i)$ yazın. $s_i \ne 0$ ise $y = \beta_i$ alın; $x y = s_i \gamma$ olur. $t_i \ne 0$ ise $y = \alpha_i$ alın; $x y = - t_i \gamma$ olur.
2. $M_g \simeq X \vee Y$ olduğunu varsayın. @prop:cup-wedge gereğince $H^*(M_g)$ pozitif derecelerde $H^*(X) \oplus H^*(Y)$'dir ve ayrı parçalardan gelen sınıfların çarpımları $0$'dır. $H^2 \cong \mathbb{Z}$ olduğundan $H^2(X)$, $H^2(Y)$'den biri $0$'dır; $H^2(Y) = 0$ diyelim. O zaman $\tilde{H}^*(Y) = H^1(Y)$'dir ve oradaki bir $x \ne 0$ sınıfı için, $Y$'den gelen $y$'lerle $x \smile y \in H^2(Y) = 0$, $X$'ten gelen $y$'lerle $x \smile y = 0$'dır. Bu, madde 1 ile çelişir.
3. Dönüşümün matrisi @prop:cup-surfaces önermesindeki matristir ve determinantı $1$'dir. Demek ki rank $2 g$'dir.
:::

::: solution exr:cup-cpn-maps
1. İkisinin de $0, 2, 4, 6$ derecelerindeki grupları $\mathbb{Z}$'dir. $S^2 \times S^4$'te $2$ dereceli $x = u \times 1$ sınıfı için $x^2 = 0$'dır, ama $\mathbb{C}P^3$'te $\alpha^2 \ne 0$'dır.
2. $f^* \alpha \in H^2(S^4) = 0$'dır, dolayısıyla $f^*(\alpha^2) = (f^* \alpha)^2 = 0$'dır ve $\alpha^2$, $H^4$'ü üretir.
3. $(\mathbb{C}P^2, \mathbb{C}P^1)$ çifti iyidir ve $H^3(\mathbb{C}P^1) = H^4(\mathbb{C}P^1) = 0$'dır, dolayısıyla Kısım 10.5'teki gibi $q^*$, $H^4$ üzerinde bir izomorfizmadır. $q s \simeq 1$ ise $H^4(S^4) \cong \mathbb{Z}$ üzerinde $s^* q^* = 1$'dir. Ama madde 2 gereğince $H^4$ üzerinde $s^* = 0$'dır.
:::

::: solution exr:cup-s1xs2
1. Taban, $x^2 = y^2 = 0$ olmak üzere, $0, 1, 2, 3$ derecelerinde $1$, $x = u \times 1$, $y = 1 \times v$ ve $x y = u \times v$'dir.
2. @thm:cup-kunneth ve @eq:exc-wedge gereğince ikisinin de $0$'dan $3$'e kadar her derecedeki grubu $\mathbb{Z}$'dir.
3. Kama toplamında $1$ ve $2$ dereceli sınıfların çarpımı @prop:cup-wedge gereğince $0$'dır. @prop:fgrp-product, @prop:svk-wedge ve @prop:fgrp-sphere gereğince iki temel grup da $\mathbb{Z}$'dir.
:::

::: solution exr:cup-torus-degree
1. $\alpha^2 = \beta^2 = 0$ kullanılarak, $f^* \gamma = f^* \alpha \smile f^* \beta = k n \, \alpha \beta + l m \, \beta \alpha = (k n - l m) \gamma$'dır.
2. O zaman $k = n = 1$ ve $l = m = 0$'dır.
3. $(z, w) \mapsto (z^5, w)$ dönüşümü için $f^* \alpha = 5 \alpha$ ve $f^* \beta = \beta$'dır.
:::

::: solution exr:cup-compute
1. `cup_test.go` dosyasındaki `TestLeibniz` ve `TestAssociativeUnit`, iki özdeşliği bölüm boyunca kullanılan bütün komplekslerin rastgele kozincirleri üzerinde, $m = 0$, $2$ ve $5$ ile kontrol eder.
2. Testler, $2$ ve $3$ modülünde, simit için rankı $2$ olan çarpık simetrik matrisi, $M_2$ için @prop:cup-surfaces önermesindeki blok matrisi bulur. $2$ modülünde $\mathbb{R}P^2$ için $(1)$ matrisini, Klein şişesi için rankı $2$ olan ve köşegeninde sıfırdan farklı bir eleman bulunan bir matris bulurlar. Tabanlar Kısım 10.3'tekilerden farklıdır, dolayısıyla matrisler metindekilere kongrüenttir. $3$ modülünde iki uzay için de, $H_2 = 0$ ve $\operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}/3) = 0$ olduğundan, @thm:coh-uct gereğince $H^2 = 0$'dır, dolayısıyla `Table`, $H^2$'nin bir üretecini bulamaz ve bir hata döndürür.
3. Matrisin rankı $3$'tür. Altıgenin iki köşegenini çökerten bölüm dönüşümü $N_3$'ü $\mathbb{R}P^2$'nin üç kopyasının bir kama toplamı üzerine gönderir. $M_g$'deki gibi, $x_1, x_2, x_3$ dual tabanı için $x_i^2$ üreteçtir ve $i \ne j$ için $x_i x_j = 0$'dır, dolayısıyla matris birim matristir.
:::

::: solution exr:cup-lean-square
Birinci ifade `ExteriorAlgebra.ι_sq_zero`'dur. İkincisi için $(x + y)^2 = 0$'ı açın ve kareleri atın. Geriye $x y + y x = 0$ kalır.

```lean
import Mathlib.LinearAlgebra.ExteriorAlgebra.Basic

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ x = 0 := by
  exact ExteriorAlgebra.ι_sq_zero x

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x y : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ y =
      -(ExteriorAlgebra.ι ℤ y * ExteriorAlgebra.ι ℤ x) := by
  have h := ExteriorAlgebra.ι_sq_zero (R := ℤ) (x + y)
  simp only [map_add, add_mul, mul_add, ExteriorAlgebra.ι_sq_zero, zero_add, add_zero] at h
  exact eq_neg_of_add_eq_zero_right h
```
:::

::: solution exr:cup-commutative-proof
1. $n(n+1)/2 - (n-1)n/2 = n$'dir. $j = n - i$ alındığında, $\partial \kappa \sigma$'nın $i$ teriminin işareti $\varepsilon_n (-1)^i$, $\kappa \partial \sigma$'nın $j$ teriminin işareti $\varepsilon_{n-1} (-1)^{n-i}$'dir. $(-1)^i = (-1)^{n} (-1)^{n-i}$ ve $\varepsilon_n = (-1)^n \varepsilon_{n-1}$ olduğundan bunlar aynıdır.
2. Açın: $(p+q)(p+q+1) = p(p+1) + q(q+1) + 2 p q$'dur. Tersine çevrilmiş simpleksin köşeleri $v_{p+q}, \ldots, v_0$'dır. İlk $q + 1$ köşesi $v_{p+q}, \ldots, v_p$, son $p + 1$ köşesi $v_p, \ldots, v_0$'dır.
3. $D \sigma = \sigma_\sharp b$, $\sigma$'nın görüntüsü üzerinde bir zincirdir, dolayısıyla $\sigma$, $A$'da iken o da $A$'dadır. O zaman $\kappa$, $D$ ve birim dönüşüm $C_\bullet(X) / C_\bullet(A)$ üzerinde etki eder ve bağıl kozincirler bu bölüm grubunun dualleridir. Adım 3 ve 4 kelimesi kelimesine geçerlidir.
:::

::: solution exr:cup-rpn-proof
1. @prop:cw-projective gereğince $\mathbb{R}P^n / \mathbb{R}P^{n-1} \cong S^n$'dir, dolayısıyla $k < n$ için $H^k(\mathbb{R}P^n, \mathbb{R}P^{n-1}; \mathbb{Z}/2) = 0$'dır. $k < n - 1$ için çiftin dizisi iddiayı verir. $k = n - 1$ için, $\mathbb{Z}/2$ grupları arasında birebir (@prop:coh-rpn), dolayısıyla birebir ve örten bir dönüşüm verir. $\mathbb{C}P^n$'deki gibi, $i$ ve $n - i$ derecelerindeki üreteçlerin bir çarpımının $n$ derecesindeki üreteç olduğunu göstermek yeter.
2. Gerçek koordinatlarla $P = \{ x_{i+1} = \cdots = x_n = 0 \}$ ve $Q = \{ x_0 = \cdots = x_{i-1} = 0 \}$, $x = [e_i]$'de kesişir. $A = X \setminus Q$, $B = X \setminus P$, $U = \{ x_i \ne 0 \} \cong \mathbb{R}^i \times \mathbb{R}^{n-i}$ olsun. Diyagram, $i$, $n - i$, $n$ dereceleri ve $\mathbb{Z}/2$ katsayılarıyla @eq:cup-projective-diagram diyagramıdır.
3. Ölçeklemeyle verilen retraksiyonlar, $A \simeq \mathbb{R}P^{i-1}$, $B \simeq \mathbb{R}P^{n-i-1}$ ve $X \setminus x \simeq \mathbb{R}P^{n-1}$ olmak üzere, önceki gibi geçerlidir; bu uzayların $\mathbb{Z}/2$ kohomolojisi boyutlarının üzerinde $0$'dır. Demek ki düşey dönüşümler aynı argümanlarla izomorfizmadır. @thm:cup-kunneth $\mathbb{Z}/2$ cismi üzerinde geçerli olduğundan @lem:cup-local lemmasının ispatı $\mathbb{Z}/2$ katsayılarıyla da işler. Demek ki $\alpha^i \alpha^{n-i}$, $H^n$'yi üretir.
:::

::: solution exr:cup-borsuk-ulam-proof
1. Bir $g \colon S^n \to S^{n-1} \subseteq \mathbb{R}^n$ tek dönüşümünün $g(x) = g(-x) = -g(x)$ olan bir noktası olurdu, dolayısıyla $g(x) = 0$ olurdu; bu ise küre üzerinde değildir.
2. Madde 2, $f(x) = f(-x)$ olan bir $x$ verir. Bir $i \le n$ için $d(x, F_i) = 0$ ise $x$ ve $-x$'in ikisi de $F_i$ kapalı kümesindedir. Değilse ikisi de $F_1, \ldots, F_n$'nin hiçbirinde değildir, dolayısıyla ikisi de $F_{n+1}$'dedir.
3. Madde 2, $g(x) = g(-x) = -g(x)$ verir, dolayısıyla $g(x) = 0$'dır.
:::

::: solution exr:cup-ham-sandwich
1. $A_i \cap S_u$ ve $A_i \cap S_v$ kümeleri, $A_i \cap (S_u \triangle S_v)$'nin bir alt kümesi kadar farklıdır.
2. $u' \ne 0$ olsun. $|x| \le r$ için $v' \cdot x - v_0$ değeri $u' \cdot x - u_0$'a düzgün olarak yakınsar, dolayısıyla $u$'ya yakın $v$'ler için simetrik fark, $\eta \to 0$ olmak üzere, bir $|u' \cdot x - u_0| \le \eta$ levhasının içindedir. Levhanın yuvarla kesişiminin hacmi $0$'a yakınsar. $u = (1, 0)$ için, $|v'| r < v_0$ iken yuvar $S_v$'nin içindedir ve bu $u$'nun yakınında geçerlidir, dolayısıyla $f(v) = f(u)$'dur. $(-1, 0)$ durumu boş kümelerle aynıdır.
3. Her noktanın çevresine yarıçapı $\varepsilon$ olan bir disk koyun ve teoremi $n = 2$ için uygulayın. $\varepsilon \to 0$ iken doğruların bir alt dizisi yakınsar, çünkü doğrular sabit bir diskle kesişir. Limit doğrusundan pozitif uzaklıktaki bir nokta, küçük $\varepsilon$ için tek bir yandadır. Demek ki her açık yan, her kümenin noktalarının en çok yarısını içerir ve doğrunun üzerindeki noktalar yarılar oluşturacak biçimde dağıtılabilir.
:::

::: solution exr:cup-tn-cover
1. @prop:cup-tn gereğince $\alpha_1 \cdots \alpha_n$, $S = \{ 1, \ldots, n \}$ olmak üzere, $H^n(T^n) \cong \mathbb{Z}$'nin $\alpha_S$ taban elemanıdır, dolayısıyla $0$ değildir. Pozitif dereceli $n + 1$ sınıfın bir çarpımının derecesi en az $n + 1$'dir ve $k > n$ için $H^k(T^n) = 0$'dır.
2. $i \colon U \to X$ içerme dönüşümü ve $c$ ona homotop sabit bir dönüşüm olsun. @thm:cup-properties teoreminin 2. maddesi gereğince $i^* = c^*$'dır ve bu, bir noktanın $k \ge 1$ derecesinde $0$ olan kohomolojisi üzerinden çarpanlara ayrılır. Demek ki $i^* a = 0$'dır ve @thm:coh-cohomology-axioms teoremindeki $H^k(X, U) \to H^k(X) \to H^k(U)$ tam dizisi sınıfı verir.
3. $a_1, \ldots, a_m$'nin dereceleri pozitif olsun ve madde 2 gereğince her $a_i$'yi bir $b_i \in H^*(X, U_i; R)$'ye yükseltin. $m - 1$ kez uygulanan @eq:cup-relative gereğince $b_1 \cdots b_m$, $H^*(X, U_1 \cup \cdots \cup U_m; R) = H^*(X, X; R) = 0$'dadır. Bağıl çarpım $j^*$ dönüşümlerinden sonra mutlak çarpımla aynıdır, dolayısıyla $a_1 \cdots a_m = 0$'dır. $T^n$ için $n$ sınıfın $\alpha_1 \cdots \alpha_n$ çarpımı madde 1 gereğince $0$ değildir.
:::

::: solution exr:cup-whitney1938b
1. $0 < 1 < 2 < 3$ ve $3 < 2 < 1 < 0$ sıralamalarını alın ve $\varphi = \{ 0, 1 \}^*$ ve $\psi = \{ 1, 2 \}^*$ olsun. Birinci sıralama için $(\varphi \smile \psi)(\{ 0, 1, 2 \}) = 1$'dir. İkincisi için üçgen, ön ayrıtı $\{ 1, 2 \}$ ve arka ayrıtı $\{ 0, 1 \}$ olan $[2, 1, 0]$'dır ve değer $0$'dır.
2. Sıralamalar, simpleksleri aynı olan $X_1$ ve $X_2$ Delta komplekslerini verir. Bir $s$ simpleksi, bir $\pi = \pi_s$ permütasyonu için, $X_1$'de $[w_0, \ldots, w_n]$, $X_2$'de $[w_{\pi(0)}, \ldots, w_{\pi(n)}]$'dir. $c(s) = \operatorname{sgn}(\pi_s) \, s$ dönüşümü bir $C_\bullet(X_2) \to C_\bullet(X_1)$ zincir izomorfizmasıdır, çünkü iki kompleks de aynı simpleksel kompleksin yönlendirilmiş zincirleridir. Demek ki $c^\sharp$ kozincir gruplarını $\operatorname{sgn}(\pi_s)$ işaretleriyle özdeşleştirir. Tekil zincirlere giden $\theta_2$ ve $\theta_1 c$ zincir dönüşümleri $0$ derecesinde aynıdır ve $s$'yi $s$ üzerindeki zincirlere gönderir. @thm:cup-commutative teoreminin 2. adımındaki gibi zincir homotopturlar, dolayısıyla $\theta_2^* = c^* \theta_1^*$'dır. @thm:cup-properties teoreminin 3. maddesi gereğince her $\theta_i^*$, tekil çarpımı kendi sıralamasının çarpımına taşır, dolayısıyla $c^*$ kohomolojide birinci çarpımı ikincisine taşır.
3. $\psi(\varphi \frown \sigma) = \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_n])$'dir ve bu @eq:cup-cup formülüdür.
:::

::: solution exr:cup-hopf1931
1. $h(z_1, z_2) = [1 : 0]$, $z_2 = 0$ demektir, dolayısıyla $|z_1| = 1$'dir. $[0 : 1]$ için de aynı biçimdedir.
2. $z_1 = x_1 + i x_2$ ve $z_2 = x_3 + i x_4$ ile, $(0, 0, -1, 0)$'dan izdüşüm $(x_1, x_2, x_4) / (1 + x_3)$'tür. $C_1$'i ilk iki koordinatın düzlemindeki birim çembere, $C_2$'yi üçüncü eksene gönderir. Eksen birim diskle yalnızca diskin merkezinde kesişir.
3. $S^3 \setminus C_1$ üzerinde $z_2 \ne 0$'dır. $(z_1, z_2) \mapsto ((1 - t) z_1, z_2) / | \cdot |$ dönüşümleri, bu kümenin $C_2$ üzerine bir deformasyon retraksiyonudur. Demek ki $\pi_1(S^3 \setminus C_1) \cong \mathbb{Z}$'dir, bu grubu $C_2$ üretir ve $C_2$ orada sıfıra homotop değildir. Hopf'un $h$ için değişmezi iki çemberin bağlanma sayısı olan $1$'dir ve @thm:cup-hopf-map teoremindeki $H(h) = \pm 1$ ile uyuşur.
:::
