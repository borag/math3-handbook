---
title: Çözümler
source: content/A6-modules/02-exact-sequences/solutions.md
source_hash: "f13af8b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:exsq-diagrams
1. Evet. $f(1) = 2 \neq 0$ olduğundan $f$ bire birdir ve $\operatorname{im} f = \{0, 2\} = \ker g$ olur, çünkü $\mathbb{Z}/4$ içinde ancak ve ancak $x \in \{0, 2\}$ ise $2x = 0$ olur.
2. Çekirdek, $9 \mid 6x$ olan $x$ değerlerinin kümesidir, yani $3 \mid x$. Bu yüzden çekirdek $\{0, 3, 6\} \cong \mathbb{Z}/3$ olur. Görüntü $6\mathbb{Z}/9\mathbb{Z} = \{0, 3, 6\}$ olduğundan, eş çekirdek $\mathbb{Z}/3$ olur.
3. Kare, her $x$ için $b(2x) = 2 \cdot 3x$ olduğunda değişmelidir. Böylece $b(1) = 3$ ve $b$, $3$ ile çarpmadır.
:::

::: answer chk:exsq-five
1. $a$ ve $c$'nin örten olduğunu kullanır. $b$'nin bire bir olduğunun ispatı, $a$ ve $c$'nin bire bir olduğunu kullanır.
2. Evet. $cg = g'b$ örten olduğundan $c$ örtendir. $c(z) = 0$ ise $z = g(y)$ yazın. O zaman $g'(b(y)) = 0$ olur, dolayısıyla bir $x$ için $b(y) = f'(a(x)) = b(f(x))$ olur, yani $y = f(x)$ ve $z = g(f(x)) = 0$ bulunur.
3. $a = 1$ için çekirdek ve eş çekirdek $0$'dır. $\mathbb{Z}$ üzerinde $b = 2$ için çekirdek $0$, eş çekirdek $\mathbb{Z}/2$'dir. $c: 0 \to \mathbb{Z}/2$ için çekirdek $0$, eş çekirdek $\mathbb{Z}/2$'dir.
:::

::: answer chk:exsq-snake
1. Çünkü $f'$ bire birdir.
2. Ortadaki $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ modülü $2$ ile sıfırlanır, bu yüzden $b = 0$ olur. Adım 3'te $b(y) = 0$ olduğundan $x = 0$ ve her $z$ için $\delta(z) = 0$ olur.
3. $d = \gcd(6, 4) = 2$ ve dizi şudur: $0 \to 0 \to 0 \to \mathbb{Z}/2 \xrightarrow{\delta} \mathbb{Z}/4 \xrightarrow{6} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$.
:::

::: answer chk:exsq-split
1. Evet. $s(x) = 4x$ olsun. Bu iyi tanımlıdır, çünkü $\mathbb{Z}/6$ içinde $3 \cdot 4 = 12 = 0$ olur ve $g(s(1)) = 4 \bmod 3 = 1$ bulunur.
2. Hayır. Bir $s: \mathbb{Z}/2 \to \mathbb{Z}$ parçalanması için $2s(1) = s(0) = 0$ olur, yani $s(1) = 0$ ve o zaman $g(s(1)) = 0 \neq 1$ olur.
3. $\mathbb{H} \cdot (0, 1)$. Her $(a, b)$ için $(a, b) = a(1, i) + (b - ai)(0, 1)$ yazılır ve $a(1, i) = (0, c)$ olması $a = 0$ olmasını gerektirir.
:::

::: answer chk:exsq-extensions
1. $e = 1$ ile $5e = 5$ olur ve $\mathbb{Z}/25$ içinde $f(c) = 10c = 5$ olması $2c \equiv 1 \pmod 5$ demektir. Dolayısıyla $c = 3$.
2. Böyle tek bir dizi vardır, çünkü $f(1) = 2$ ve $g(x) = x \bmod 2$ zorunludur ve değişmezi $c = 1$'dir. Yani $2$ sınıf vardır: bu dizi ve parçalanan dizi.
3. $s(1) = (1, 0)$ için $g(s(1)) = 1$ ve $2s(1) = 0$ olur, dolayısıyla $s$ bir parçalanmadır.
:::

::: answer chk:exsq-index
1. $\mathbb{Z}/6$ üzerinde $4$ ile çarpmanın çekirdeği $\{0, 3\}$, görüntüsü $\{0, 2, 4\}$'tür, bu yüzden indeksi $1$'dir. $\mathbb{Z}/3 \to \mathbb{Z}/6$ dönüşümü bire birdir ve görüntüsü $\{0, 2, 4\}$'tür, bu yüzden indeksi @prop:exsq-index-endomorphism ile gösterildiği gibi $2 = 6/3$ olur.
2. Çekirdek $(2, -1)$ ve onun bütün katlarını içerir, bu yüzden sonsuzdur ve indeks tanımlı değildir. Eş çekirdek $\mathbb{Z}/2$'dir.
3. $\ker f = 0$. Eş çekirdek, $|\det| = 6$ mertebeli $\mathbb{Z}^2 / \langle (3, 1), (0, 2) \rangle$ grubudur ve $(1, 0)$ bu grupta $6$ mertebelidir. Yani $\operatorname{coker} f \cong \mathbb{Z}/6$ ve $i(f) = 6$.
:::

::: answer chk:exsq-homology
1. $H_1 = \ker 2 = 0$ ve $H_0 = \mathbb{Z}/2$.
2. $r_1 = 0$ ve $r_2 = 1$, Smith elemanı $2$. Böylece $H_0 = \mathbb{Z}^2$, $H_1 = \mathbb{Z} \oplus \mathbb{Z}/2$ ve $H_2 = \mathbb{Z}$ olur, $e_2$ ile gerilir.
3. Tamlık, her yerde $\ker d_k = \operatorname{im} d_{k+1}$ demektir, bu yüzden her $H_k$ sıfırdır.
:::

## Alıştırmalar

::: solution exr:exsq-z3-exact
İlk $\mathbb{Z}$ içinde: $3n = 0$ olması $n = 0$ demektir. $\mathbb{Z}/3$ içinde: $g$ örtendir. Ortada $\operatorname{im} f = 3\mathbb{Z} = \ker g$. Dizi parçalanmaz: bir $s: \mathbb{Z}/3 \to \mathbb{Z}$ parçalanması için $3s(1) = s(0) = 0$ olur, yani $s(1) = 0$.
:::

::: solution exr:exsq-ker-coker
1. $\det A = 16 - 24 = -8 \neq 0$, bu yüzden $A$, $\mathbb{Q}$ üzerinde bire birdir ve $\ker A = 0$.
2. Elemanların en büyük ortak böleni $2$'dir ve iki değişmez çarpanın çarpımı $|\det A| = 8$'dir (@prop:snf-minors). Böylece Smith normal biçimi $\operatorname{diag}(2, 4)$ olur ve eş çekirdek $\mathbb{Z}/2 \oplus \mathbb{Z}/4$ olur.
3. Eş çekirdeğin $8 = |\det A|$ elemanı vardır.
:::

::: solution exr:exsq-alternating
$K_j$, $V_{j-1} \to V_j$ dönüşümünün görüntüsü olsun ve $K_1 = K_{n+1} = 0$ olsun. $0 \to K_j \to V_j \to K_{j+1} \to 0$ dizileri tamdır, bu yüzden $\dim V_j = \dim K_j + \dim K_{j+1}$ olur. $\sum_j (-1)^j \dim V_j$ toplamında $2 \le j \le n$ için her $\dim K_j$ ters işaretlerle iki kez görünür, dolayısıyla toplam $0$'dır.
:::

::: solution exr:exsq-commute
Sol kare $\beta \cdot 2x = 2 \cdot \alpha x$ ister, yani $\beta = \alpha$. Sağ kare $c(x \bmod 2) = \beta x \bmod 2$ ister, yani $c$, $2$ modülünde $\beta$ ile çarpmadır: $\beta$ tek ise birim dönüşüm, $\beta$ çift ise $0$. Diyagram ancak ve ancak $\alpha = \beta$ ve $c = \beta \bmod 2$ ise değişmelidir.
:::

::: solution exr:exsq-homology-small
$\det d_1 = -2 \neq 0$, bu yüzden $H_1 = \ker d_1 = 0$. Elemanların en büyük ortak böleni $1$'dir, dolayısıyla Smith biçimi $\operatorname{diag}(1, 2)$ ve $H_0 = \mathbb{Z}^2 / \operatorname{im} d_1 \cong \mathbb{Z}/2$ olur.
:::

::: solution exr:exsq-not-split
$f$ ve $g$, $k[x]$-doğrusaldır: $f(x \cdot a) = 0 = a x^2 = x f(a)$ ve $g(xp) = 0 = x \cdot g(p)$. $f$ bire bir, $g$ örten ve $\operatorname{im} f = kx = \ker g$ olur. Bir $s$ parçalanması için $x s(1) = s(x \cdot 1) = s(0) = 0$ olurdu. $k[x]/(x^2)$ içinde $x$ ile sıfırlanan elemanlar $kx$ içindekilerdir, yani $s(1) \in kx$ ve $g(s(1)) = 0 \neq 1$ olur. $k$-modülleri olarak dizi, @prop:exsq-division-ring-splits gereğince parçalanır; $s(1) = 1$ alınabilir.
:::

::: solution exr:exsq-extension-pq
$0 \to \mathbb{Z}/p \xrightarrow{f} E \xrightarrow{g} \mathbb{Z}/q \to 0$ tam olsun ve $g(e) = 1$ olsun. O zaman $g(qe) = 0$ olur, yani $qe = f(c)$. $q$, $p$ modülünde tersinir olduğundan $\mathbb{Z}/p$ içinde $qa = -c$ olan bir $a$ vardır. O zaman $e' = e + f(a)$ için $g(e') = 1$ ve $qe' = f(c + qa) = 0$ olur. Böylece $s(j) = je'$, $gs = \mathrm{id}$ olan iyi tanımlı bir $\mathbb{Z}/q \to E$ homomorfizmasıdır. Tek bir sınıf vardır, parçalanan sınıf. $q = p$ için ise $p$ sınıf vardır.
:::

::: solution exr:exsq-snake-three
Burada $m = 6$, $n = 3$ ve $d = 3$. $\mathbb{Z}$ üzerinde $3$ ile çarpmanın çekirdeği $0$, eş çekirdeği $\mathbb{Z}/3$'tür. $\mathbb{Z}/6$ üzerinde çekirdeği $\{0, 2, 4\}$, görüntüsü $\{0, 3\}$'tür, yani eş çekirdeği $\mathbb{Z}/3$ olur. Dizi $0 \to 0 \to 0 \to \{0, 2, 4\} \xrightarrow{\delta} \mathbb{Z}/3 \xrightarrow{6} \mathbb{Z}/3 \to \mathbb{Z}/3 \to 0$ olur ve $6$ dönüşümü $0$'dır, bu yüzden $\delta$ bir izomorfizmadır. $\delta(2)$ için: $2$'yi $y = 2 \in \mathbb{Z}$ elemanına kaldırın. O zaman $b(y) = 6 = f'(1)$, yani $x = 1$ ve $\delta(2) = 1 + 3\mathbb{Z}$ olur.
:::

::: solution exr:exsq-index-matrix
$\det A = 6 \neq 0$, bu yüzden $\ker A = 0$. Elemanların en büyük ortak böleni $1$'dir, dolayısıyla Smith biçimi $\operatorname{diag}(1, 6)$ ve eş çekirdek $\mathbb{Z}/6$ olur. İndeks $6$'dır.
:::

::: solution exr:exsq-four-lemma
1. Madde 1'in ispatındaki dört adım, üst satırın $A_2$ ve $A_3$'teki, alt satırın $B_2$'deki tamlığını kullanır. Ayrıca $\delta$ ve $\beta$'nın bire bir, $\alpha$'nın örten olduğunu kullanır. $A_5$, $B_5$ ya da $\varepsilon$'u hiç kullanmaz.
2. $A_2 \to A_3 \to A_4 \to A_5$ ve $B_2 \to B_3 \to B_4 \to B_5$ satırları tam ise, $\beta$ ve $\delta$ örten ise ve $\varepsilon$ bire bir ise $\gamma$ örtendir.
3. Satırlar tamdır: üst satırda $A_1 = A_4 = 0$ olur ve alt satırda $\ker 0 = \mathbb{Z} = \operatorname{im} 1$ ve $\ker 1 = 0 = \operatorname{im} 0$ olur. $A_2$'den $B_3$'e giden kare $\gamma \circ 1 = 0 \circ \beta = 0$ verir, yani $\gamma = 0$ olur ve bu bire bir değildir. Burada $\beta$ ve $\delta: 0 \to \mathbb{Z}$ bire birdir ama $\alpha: 0 \to \mathbb{Z}$ örten değildir.
:::

::: solution exr:exsq-compute-homology
İki çarpım da $0$'dır. Düzlem için $(-1, 1, 0)$ ve $(1, -1, 0)$, $(1, 1, -1)$ ve $(1, 1, 1)$ sütunlarının ikisine de diktir.

Simit: $r_1 = 0$ ve $d_2$'nin rankı $1$, Smith biçimi $\operatorname{diag}(1, 0)$'dır. Böylece $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}^{3 - 0 - 1} = \mathbb{Z}^2$ ve $H_2 = \mathbb{Z}^{2 - 1} = \mathbb{Z}$ olur.

Düzlem: $d_1$'in rankı $1$ ve Smith elemanı $1$'dir. $d_2$'nin $2 \times 2$ minörleri $0$, $2$ ve $2$'dir, bu yüzden Smith biçimi $\operatorname{diag}(1, 2)$ ve $r_2 = 2$ olur. Böylece $H_0 = \mathbb{Z}^{2 - 1} = \mathbb{Z}$, $H_1 = \mathbb{Z}^{3 - 1 - 2} \oplus \mathbb{Z}/2 = \mathbb{Z}/2$ ve $H_2 = \mathbb{Z}^{2 - 2} = 0$ olur. `TestHomology` bu değerleri kontrol eder.
:::

::: solution exr:exsq-lean-exact
`Function.Exact` tanımını `intro y` ile açın. Hedef o zaman `(y : ZMod 3) = 0 ↔ y ∈ Set.range (fun n => 3 * n)` olur. İki tarafı da yeniden yazın, böylece ifade, ancak ve ancak bir $c$ için $y = 3c$ ise $3 \mid y$ olduğunu söylesin ve her yönü $c$ tanığından ispatlayın.

```lean
example : Function.Exact (fun n : ℤ => 3 * n) (fun n : ℤ => (n : ZMod 3)) := by
  intro y
  rw [ZMod.intCast_zmod_eq_zero_iff_dvd, Set.mem_range]
  constructor
  · rintro ⟨c, rfl⟩
    exact ⟨c, by norm_num⟩
  · rintro ⟨c, rfl⟩
    exact ⟨c, by norm_num⟩
```
:::

::: solution exr:exsq-five-onto
$u \in B_3$ olsun. $\delta$ örten olduğundan bir $v \in A_4$ için $g_3(u) = \delta(v)$ olur. O zaman $\varepsilon(f_4(v)) = g_4(\delta(v)) = g_4(g_3(u)) = 0$ olur ve $\varepsilon$ bire bir olduğundan $f_4(v) = 0$, yani bir $w \in A_3$ için $v = f_3(w)$ olur. Şimdi $g_3(u - \gamma(w)) = \delta(v) - \delta(f_3(w)) = 0$ olur, dolayısıyla bir $t \in B_2$ için $u - \gamma(w) = g_2(t)$ ve $\beta$ örten olduğundan $t = \beta(s)$ olur. O zaman $\gamma(f_2(s)) = g_2(\beta(s)) = u - \gamma(w)$, yani $u = \gamma(w + f_2(s))$ bulunur.
:::

::: solution exr:exsq-snake-ends
$\ker b$ teriminde: $\ker a \to \ker b \to \ker c$ bileşkesi $gf = 0$'dır. $y \in \ker b$ ve $g(y) = 0$ ise $y = f(x)$ olur ve $f'(a(x)) = b(f(x)) = 0$ olur, $f'$ bire bir olduğundan $a(x) = 0$ bulunur. $\operatorname{coker} b$ teriminde: $g'f' = 0$ olduğundan $\bar g' \bar f' = 0$ olur. $\bar g'$, $y'$ elemanının sınıfını $0$'a gönderiyorsa, $g$ örten olduğundan bir $z = g(y)$ için $g'(y') = c(z)$ olur. Böylece $g'(y' - b(y)) = 0$, $y' - b(y) = f'(x')$ ve $y'$ sınıfı, $x'$ sınıfının $\bar f'$ altındaki görüntüsüdür. $\ker a \to \ker b$ dönüşümü $f$'nin bir kısıtlamasıdır, bu yüzden $f$ bire bir ise o da bire birdir. $g'$ örten ise $\operatorname{coker} c$ içindeki her sınıf bir $g'(y')$ sınıfıdır, yani $\bar g'$ örtendir.
:::

::: solution exr:exsq-extensions-z4
$g(e) = 1$ olsun. O zaman $4e \in \ker g$ olur, yani $c \in \mathbb{Z}/2$ için $4e = f(c)$ ve $e$ yerine $e + f(a)$ alındığında $c$ değişmez, çünkü $4f(a) = f(4a) = 0$. @prop:exsq-zp-extensions ispatının ikinci ve üçüncü adımlarında $p$ yerine $4$ koyarak, iki genişlemenin ancak ve ancak aynı $c$'ye sahipse denk olduğunu görürüz. $c = 0$ için $s(j) = je$ dönüşümü diziyi parçalar ve $E \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$ olur. $c = 1$ için $4e = f(1)$ elemanı $2$ mertebelidir, dolayısıyla $e$, $8 = |E|$ mertebelidir ve $E \cong \mathbb{Z}/8$ olur, $f(1) = 4$ ve $g(x) = x \bmod 4$ ile. Yani $2$ sınıf vardır.
:::

::: solution exr:exsq-index-det
1. @thm:snf-smith gereğince tersleri tam sayılı $P$, $Q$ vardır ve $PAQ = D = \operatorname{diag}(d_1, \dots, d_n)$ olur. O zaman $\det P, \det Q = \pm 1$, dolayısıyla $\prod d_i = \pm \det A \neq 0$ olur. $D$ bire birdir, bu yüzden $A = P^{-1} D Q^{-1}$ de bire birdir. $P$ ve $Q$, $\mathbb{Z}^n$ üzerinde izomorfizmalardır, dolayısıyla $\mathbb{Z}^n / A\mathbb{Z}^n \cong \mathbb{Z}^n / D\mathbb{Z}^n = \bigoplus \mathbb{Z}/d_i$ olur ve mertebesi $|\prod d_i| = |\det A|$'dır.
2. $i(A) = |\det A| / 1$.
3. $AB$'nin de $\det$'i sıfırdan farklıdır, bu yüzden $|\det AB| = i(AB) = i(A) \, i(B) = |\det A| \, |\det B|$ olur.
:::

::: solution exr:exsq-three-by-three
1. $v_j: B_j \to C_j$ sütun dönüşümleri olsun. Bunlar örtendir ve çekirdekleri $A_j$'nin görüntüleridir. $B$ satırından $C$ satırına giden dönüşüm için yılan lemması, $0 \to \ker v_1 \to \ker v_2 \to \ker v_3 \to \operatorname{coker} v_1 = 0$ tam dizisini verir. $\ker v_j \to \ker v_{j+1}$ dönüşümleri $B_j \to B_{j+1}$'in kısıtlamalarıdır ve $A$ ile $B$ satırları arasındaki kareler değişmelidir, bu yüzden $A_j \cong \ker v_j$ altında bunlar $A$ satırının dönüşümleridir. Yani $A$ satırı kısa tamdır.
2. $B_2 \to B_3 \to C_3$ örten olduğundan ve $B_2 \to C_2 \to C_3$'e eşit olduğundan $C_2 \to C_3$ örtendir. $C_1 \to C_3$ bileşkesi $0$'dır, çünkü $C_1$'in her elemanı $B_1$'den gelir ve $B_1 \to B_3$ dönüşümü $0$'dır. Bire birlik: $z = v_1(b)$ elemanı $C_2$ içinde $0$'a gitsin. $b$'nin $B_2$ içindeki görüntüsü $b_2$ için $v_2(b_2) = 0$ olur, yani $b_2$ bir $a_2 \in A_2$'den gelir. $a_2$'nin $A_3$ içindeki görüntüsü $B_3$ içinde $0$'a gider ve $A_3 \to B_3$ bire bir olduğundan $a_2$ bir $a_1 \in A_1$'den gelir. O zaman $a_1$ ve $b$'nin $B_2$ içinde aynı görüntüsü vardır ve $B_1 \to B_2$ bire bir olduğundan $b$, $a_1$'den gelir ve $z = 0$ olur. $C_2$ teriminde tamlık: $z_2 = v_2(b_2)$ elemanı $C_3$ içinde $0$'a gitsin. $b_2$'nin $B_3$ içindeki görüntüsü bir $a_3 \in A_3$'ten gelir ve $a_3$ bir $a_2 \in A_2$'den gelir. O zaman $b_2$ eksi $a_2$'nin görüntüsü $B_3$ içinde $0$'a gider, yani bir $b_1 \in B_1$'den gelir ve $z_2$, $v_1(b_1)$'in görüntüsüdür.
:::

::: solution exr:exsq-mod-two
1. Her $C_k$ serbesttir, bu yüzden $2: C_k \to C_k$ bire birdir ve eş çekirdeği $C_k / 2C_k$'dir. $d(2x) = 2d(x)$ olduğundan bu bir zincir dönüşümüdür ve $d$, $C/2C$'nin sınır dönüşümlerini doğurur.
2. $H_k(C) \xrightarrow{2} H_k(C) \to H_k(C/2C) \xrightarrow{\delta} H_{k-1}(C) \xrightarrow{2} H_{k-1}(C)$ uzun tam dizisinde $2$ dönüşümleri $2$ ile çarpmadan doğar. $H_k(C) \to H_k(C/2C)$ dönüşümünün çekirdeği $2H_k(C)$'dir ve $\delta$'nın görüntüsü, $2$'nin çekirdeği olan $H_{k-1}(C)[2]$'dir. Bu, kısa tam dizileri verir.
3. $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2$ ve $H_2 = 0$ ile: $0$ derecesinde $\mathbb{Z}/2$ ve $0$; $1$ derecesinde $\mathbb{Z}/2$ ve $\mathbb{Z}[2] = 0$; $2$ derecesinde $0$ ve $(\mathbb{Z}/2)[2] = \mathbb{Z}/2$. Yani her $H_k(C/2C)$'nin boyutu $1$'dir. $2$ modülünde $d_1 = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 1 & 0 \end{pmatrix}$ ve $d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ 1 & 1 \end{pmatrix}$ ikisinin de rankı $1$'dir, bu yüzden boyutlar $2 - 1 = 1$, $3 - 1 - 1 = 1$ ve $2 - 1 = 1$ olur.
:::
