---
title: Çözümler
source: content/A6-modules/01-modules-over-rings/solutions.md
source_hash: "0d1cc487"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lmod-concrete
1. Hayır: $\mathbb{Z}/6$ içinde $3 \cdot 1 = 3 \neq 0$, bu yüzden $3$, $\mathbb{Z}/6$'yı sıfırlamaz. Evet: $3$, $\mathbb{Z}/3 \oplus \mathbb{Z}/3$'ü sıfırlar, bu yüzden bu bir $\mathbb{Z}/3$-modülüdür, yani $\mathbb{F}_3$ üzerinde bir düzlemdir.
2. Tek özdeğer $2$'dir ve özvektörleri $\langle e_1 \rangle$'i gerer. Bu yüzden alt modüller $0$, $\langle e_1 \rangle$ ve $\mathbb{Q}^2$'dir.
3. Hayır. Çarpımlar $\begin{pmatrix} 1 & 2 \\ 0 & 2 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$'dir, yani matrisler birbiriyle değişmeli değildir.
:::

::: answer chk:lmod-left
1. $1 - g + g^2 + g - g^2 + g^3 = 1 + g^3 = 2$, çünkü $g^3 = 1$.
2. $\mathbb{F}_2^2$'nin doğruları $\langle e_1 \rangle$, $\langle e_2 \rangle$ ve $\langle e_1 + e_2 \rangle$'dir. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrisi $e_2$'yi $e_1 + e_2$'ye gönderir ve $\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ matrisi $e_1 + e_2$'yi $e_1$'e gönderir. Bu yüzden yalnızca $\langle e_1 \rangle$ bir alt modüldür ve alt modüller $0$, $\langle e_1 \rangle$ ve $\mathbb{F}_2^2$'dir.
3. Bir $D$ homomorfizması $D(x \cdot 1) = x D(1)$ eşitliğini sağlardı. Oysa $D(x) = 1$ ve $xD(1) = 0$.
:::

::: answer chk:lmod-right
1. $\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix}\begin{pmatrix} p & q \\ r & s \end{pmatrix} = \begin{pmatrix} ap + br & aq + bs \\ 0 & 0 \end{pmatrix}$, bu yüzden küme sağdan çarpmaya göre kapalıdır. Ama $\begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ a & b \end{pmatrix}$, bu yüzden bir sol ideal değildir.
2. $i * j = ji = -k$.
3. $AX$ ile $M_2(k)$ üzerinde bir sol modül ve $XB$ ile $M_3(k)$ üzerinde bir sağ modül. $B \in M_3(k)$ için $BX$ çarpımı tanımlı değildir.
:::

::: answer chk:lmod-carry-over
1. $\operatorname{Ann}(e_1)$, $\begin{pmatrix} 0 & b \\ 0 & d \end{pmatrix}$ matrislerinin kümesidir ve $\operatorname{Ann}(e_2)$, $\begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix}$ matrislerinin kümesidir.
2. Hayır. $M = k^2$ üzerinde $\varphi = \mathrm{id}$ ve $r = E_{11}$ için $m \mapsto E_{11}m$ dönüşümü bir homomorfizma değildir, çünkü $E_{11}(E_{12}e_2) = e_1$ iken $E_{12}(E_{11}e_2) = 0$.
3. Dönüşüm, ancak ve ancak $r$ $\mathbb{H}$'nin bütün elemanlarıyla değişmeliyse, yani $r$, $\mathbb{H}$'nin merkezi olan $\mathbb{R}$ içindeyse bir homomorfizmadır.
:::

::: answer chk:lmod-endomorphisms
1. @thm:lmod-end-of-r gereğince $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/12) \cong \mathbb{Z}/12$. İdempotent elemanları $0$, $1$, $4$ ve $9$'dur.
2. $M_2(k)^{\mathrm{op}}$, bu da devrik ile $M_2(k)$'ye izomorftur.
3. Komütant, $B \in M_2(k)$ ve $c \in k$ olmak üzere $\operatorname{diag}(B, c)$ blok matrislerinin kümesidir. Böyle bir matris, $B^2 = B$ ve $c \in \{0, 1\}$ olduğunda idempotenttir. Yani $B$, $0$, $I$ ya da bir doğru üzerine başka bir doğru boyunca alınan rank $1$ izdüşümdür ve $c$, $0$ ya da $1$'dir.
:::

::: answer chk:lmod-quivers
1. Matrisin rankı $1$'dir, bu yüzden temsil $P_1 \oplus S_1 \oplus S_2$'dir.
2. Yollar $e_1$, $e_2$, $e_3$, $a : 1 \to 2$, $b : 2 \to 3$ ve $ba$'dır. Yani $\dim kQ = 6$.
3. $kA_2e_1$'in tabanı $e_1$ ve $a$'dır. O zaman $V_1 = e_1(kA_2e_1) = ke_1$ ve $V_2 = ka$ olur ve ok $e_1$'i $a$'ya gönderir. Yani bu $P_1$'dir.
:::

::: answer chk:lmod-free
1. $\mathbb{Z}^2 \cong \mathbb{Z}^3$ izomorfizması, $AB = I_2$ ve $BA = I_3$ olan matrisler verirdi. $2$ modülünde indirgemek aynısını $\mathbb{F}_2$ üzerinde verir, yani $\mathbb{F}_2^2 \cong \mathbb{F}_2^3$ olurdu, bu da yanlıştır.
2. $v_5 = v_{2 \cdot 2 + 1}$ tek indislidir. Bu yüzden $s_1t_1(v_5) = s_1(0) = 0$ ve $s_2t_2(v_5) = s_2(v_2) = v_5$.
3. $A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & s_1 & s_2 \end{pmatrix}$ ve $B = \begin{pmatrix} 1 & 0 \\ 0 & t_1 \\ 0 & t_2 \end{pmatrix}$. O zaman @eq:lmod-cuntz gereğince $AB = I_2$ ve $BA = I_3$.
:::

## Alıştırmalar

::: solution exr:lmod-z6-z4
1. $n = \operatorname{lcm}(6, 4) = 12$. Bu yüzden $M$ bir $\mathbb{Z}/12$-modülüdür.
2. $2M = \{0, 2, 4\} \oplus \{0, 2\}$, $6$ elemanlıdır.
3. $\mathbb{Z}/6$ içinde $2a = 0$ ise $a \in \{0, 3\}$ ve $\mathbb{Z}/4$ içinde $2b = 0$ ise $b \in \{0, 2\}$. Yani böyle $4$ eleman vardır.
:::

::: solution exr:lmod-nilpotent
1. $A^2 = \begin{pmatrix} 1 - 1 & -1 + 1 \\ 1 - 1 & -1 + 1 \end{pmatrix} = 0$.
2. $A(x, y) = (x - y, x - y)$, bu yüzden $\ker A = \operatorname{im} A = \langle (1, 1) \rangle$. Bir alt modül doğrusu bir özvektör tarafından gerilir ve tek özdeğer $0$'dır. Bu yüzden alt modüller $0$, $\langle (1, 1) \rangle$ ve $\mathbb{Q}^2$'dir.
3. $b_2 = e_1$ ve $b_1 = Ab_2 = (1, 1)$ alın ve $Q$'nun sütunları $b_1$, $b_2$ olsun. O zaman $Q^{-1}AQ = N$. Yani $P = Q^{-1} = \begin{pmatrix} 0 & 1 \\ 1 & -1 \end{pmatrix}$ ve $PA = NP$ olduğundan $m \mapsto Pm$, $V_A \to V_N$ izomorfizmasıdır.
:::

::: solution exr:lmod-left-ideals
1. $BA$'nın satırları $A$'nın satırlarının doğrusal bileşimleridir, bu yüzden $W$ içindedir. İki satırın her biri $W$'nin herhangi bir vektörü olabilir, bu yüzden $\dim L_W = 2\dim W$.
2. $L$ bir sol ideal olsun ve $W$, bütün matrislerinin satırlarının gerdiği uzay olsun; böylece $L \subseteq L_W$. $A \in L$ matrisinin $i$. satırı $w$ ise $E_{1i}A$'nın birinci satırı $w$, ikinci satırı $0$'dır ve $E_{2i}A$'nın ikinci satırı $w$, birinci satırı $0$'dır. Bunlar $L$ içindedir ve toplamları $L_W$'nin tamamını verir. Yani $L = L_W$ ve $\dim L = 2$ olduğundan $\dim W = 1$ olmak zorundadır.
3. $\mathbb{F}_2^2$'nin her doğrusu için bir tane, yani $3$.
:::

::: solution exr:lmod-matrices-bimodule
Aksiyomlar matris cebirinin kurallarıdır ve $(AX)B = A(XB)$ birleşme özelliğidir. Son sütunu $0$ olan küme bir sol alt modüldür, çünkü $AX$'in son sütunu $A$ çarpı $X$'in son sütunudur. $n \geq 2$ için bir alt çift modül değildir: $B$ birinci ve son sütunun yerini değiştiriyorsa $XB$'nin son sütunu $X$'in birinci sütunudur.
:::

::: solution exr:lmod-transpose-op
1. Devrik toplamsaldır, birebir örtendir ve $I$'yı korur. $(BA)^{\mathsf{T}}$'nin $(i, j)$ elemanı $\sum_k b_{jk}a_{ki}$'dir ve $A^{\mathsf{T}}$ ile $B^{\mathsf{T}}$'nin $M_n(R^{\mathrm{op}})$ içindeki çarpımının $(i, j)$ elemanı $\sum_k a_{ki} * b_{jk} = \sum_k b_{jk}a_{ki}$'dir. Yani $M_n(R^{\mathrm{op}})$ içinde $(A * B)^{\mathsf{T}} = A^{\mathsf{T}}B^{\mathsf{T}}$.
2. $k$ değişmeli olduğundan $k^{\mathrm{op}} = k$.
3. $A \cdot u = uA^{\mathsf{T}}$ tanımlayın. O zaman $(AB) \cdot u = uB^{\mathsf{T}}A^{\mathsf{T}} = A \cdot (B \cdot u)$. $u \mapsto u^{\mathsf{T}}$ dönüşümü $uA^{\mathsf{T}}$'yi $Au^{\mathsf{T}}$'ye gönderir, yani sütunlara bir izomorfizmadır.
:::

::: solution exr:lmod-end-zn
1. $\mathbb{Z}/n$'nin $\mathbb{Z}$-homomorfizmaları onun $\mathbb{Z}/n$-homomorfizmalarıdır, bu yüzden @thm:lmod-end-of-r gereğince $(\mathbb{Z}/n)^{\mathrm{op}} = \mathbb{Z}/n$. Doğrudan: $\varphi$, $a = \varphi(1)$ olmak üzere $m \mapsto ma$ dönüşümüdür.
2. $e^2 = e$, $n \mid e(e - 1)$ demektir. $\gcd(e, e - 1) = 1$ olduğundan $a = \gcd(n, e)$ ve $b = \gcd(n, e - 1)$ alın; o zaman $n = ab$ ve $\gcd(a, b) = 1$. Tersine, $\gcd(a, b) = 1$ olan $n = ab$ için Çin kalan teoremi, $e \equiv 0 \bmod a$ ve $e \equiv 1 \bmod b$ olan tek bir $e$ verir. $n$'nin her asal kuvveti $a$'ya ya da $b$'ye gider, bu yüzden $2^r$ idempotent vardır.
3. $60 = 4 \cdot 3 \cdot 5$, $8$ idempotent verir: $0, 1, 16, 21, 25, 36, 40, 45$. $e\mathbb{Z}/60$ toplam terimi $\mathbb{Z}/b$'dir; burada $b$, modülünde $e \equiv 1$ olan asal kuvvetlerin çarpımıdır. Yani $16$, $\mathbb{Z}/15 \oplus \mathbb{Z}/4$ verir, $21$, $\mathbb{Z}/20 \oplus \mathbb{Z}/3$ verir, $25$, $\mathbb{Z}/12 \oplus \mathbb{Z}/5$ verir, $36$, $40$ ve $45$ toplam terimleri ters sırada aynı üçünü verir, $0$ ve $1$ ise $0 \oplus \mathbb{Z}/60$ ve $\mathbb{Z}/60 \oplus 0$ verir.
:::

::: solution exr:lmod-c2-modules
1. $v_+ = \frac12(v + Tv)$ için $Tv_+ = v_+$ ve $v_- = \frac12(v - Tv)$ için $Tv_- = -v_-$, çünkü $T^2 = I$. Yani $V$, $1$ ve $-1$ özuzaylarının toplamıdır ve bu toplam direkt toplamdır.
2. $T$, iki özuzayın boyutlarına göre $I$'ya, $-I$'ya ya da $\operatorname{diag}(1, -1)$'e benzerdir. Bunlar hiçbir ikisi izomorf olmayan üç modüldür.
3. $\mathbb{F}_2$ üzerinde $T^2 = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = I$. Tek değişmez doğrusu $\langle e_1 \rangle$'dir, çünkü $Te_2 = e_1 + e_2$ ve $T(e_1 + e_2) = e_2$. Bu yüzden $V$ iki doğrunun toplamı değildir. Madde 1 bozulur, çünkü $\mathbb{F}_2$ içinde $\frac12$ yoktur.
:::

::: solution exr:lmod-quaternion-op
Eşleme toplamsaldır, birebir örtendir, $1$'i korur ve $\overline{pq} = \bar q\,\bar p = \bar p * \bar q$. Yani $\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$ izomorfizmasıdır. Bir sağ modül için $(pq) \cdot m = m\bar q\,\bar p = p \cdot (q \cdot m)$. $\mathbb{H}$ sağ modülünde $i \cdot m = m\bar i = -mi$; örneğin $i \cdot j = -ji = k$.
:::

::: solution exr:lmod-ibn-op
@prop:lmod-iso-matrices gereğince $R^m \cong R^n$, $R$ üzerinde $AB = I_m$ ve $BA = I_n$ olan matrisler verir. @exr:lmod-transpose-op içindeki hesap dikdörtgen matrisler için de geçerlidir, bu yüzden $R^{\mathrm{op}}$ üzerinde devrikler $B^{\mathsf{T}}A^{\mathsf{T}} = I_m$ ve $A^{\mathsf{T}}B^{\mathsf{T}} = I_n$ eşitliklerini sağlar. Yani $(R^{\mathrm{op}})^n \cong (R^{\mathrm{op}})^m$. $R^{\mathrm{op}}$ halkasından $(R^{\mathrm{op}})^{\mathrm{op}} = R$ halkasına aynı adım karşıtını verir. Sağ $R$-modülleri sol $R^{\mathrm{op}}$-modülleridir, bu yüzden sağ modüller için değişmez taban sayısı aynı koşuldur.
:::

::: solution exr:lmod-rotation-c3
1. $0$ ve $\mathbb{R}^2$ dışındaki bir alt modül, $T$'nin kendi içine gönderdiği ve bir gerçek özvektörün gerdiği bir doğrudur. $T$'nin karakteristik polinomu $x^2 + x + 1$'dir ve gerçek kökü yoktur.
2. Özdeğerler $\omega = e^{2\pi i/3}$ ve $\bar\omega$'dir; özvektörleri $(1, -i)$ ve $(1, i)$'dir. Alt modüller $0$, $\mathbb{C}(1, -i)$, $\mathbb{C}(1, i)$ ve $\mathbb{C}^2$'dir.
3. Endomorfizmalar $T$ ile değişmeli olan matrislerdir. $T$ skaler olmadığından bunlar $aI + bT$ matrisleridir ve $\mathbb{R}[T] \cong \mathbb{R}[x]/(x^2 + x + 1) \cong \mathbb{C}$ bir cisimdir.
:::

::: solution exr:lmod-compute-pairs
Paketin `CommutingPairClasses(2)` fonksiyonu $88$ çift ve $28$ sınıf döndürür. Elle: iki skaler matris $16$ matrisin hepsiyle değişmelidir ve diğer $14$ matrisin her birinin komütantı $2$ boyutludur, yani $4$ elemanlıdır. Böylece $2 \cdot 16 + 14 \cdot 4 = 88$ çift vardır. Sınıflar da elle sayılabilir. $A_1$'i eşlenme farkıyla sabitleyin: $0$, $I$, $N$, $I + N$, $\operatorname{diag}(1, 0)$ ve $x^2 + x + 1$'in eşlik matrisi $C$ arasından. $A_1 = 0$ ve $A_1 = I$ için $A_2$, eşlenme farkıyla herhangi bir matristir, bu da her biri için $6$ sınıf verir. Diğer dört için komütant $4$ elemanlıdır ve komütantın tersinir elemanları bunların her birini eşlemede sabit bırakır, bu da her biri için $4$ sınıf verir. Toplam $6 + 6 + 4 \cdot 4 = 28$'dir.
:::

::: solution exr:lmod-lean-units
Çarpımlar $E_{12}E_{21} = E_{11}$ ve $E_{21}E_{12} = E_{22}$'dir ve bunlar $(1, 1)$ elemanında farklıdır. İki matrisin de elemanları $\mathbb{Z}$ içindedir ve yalnızca dört elemanı vardır, bu yüzden Lean bunları hesaplayabilir ve `decide` hedefi kapatır:

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  decide
```

Elemanı gösteren bir ispat: iki çarpımın eşit olduğunu varsayın, iki tarafın $(0, 0)$ elemanını alın ve sadeleştirin. Sol taraf $1$, sağ taraf $0$ verir.

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  intro h
  have := congrFun (congrFun h 0) 0
  simp [Matrix.mul_apply, Matrix.single] at this
```

Her iki ispat da Mathlib ile denetlendi.
:::

::: solution exr:lmod-end-right
$\varphi$, $R_R$'nin bir endomorfizması olsun ve $a = \varphi(1)$ alın. O zaman $\varphi(r) = \varphi(1 \cdot r) = \varphi(1)r = ar$, yani $\varphi = \lambda_a$ ve her $\lambda_a$ bir homomorfizmadır, çünkü $\lambda_a(rs) = ars = \lambda_a(r)s$. Şimdi $\lambda_a\lambda_b(r) = abr = \lambda_{ab}(r)$, yani sıra korunur. Endomorfizmalar soldan, skalerler sağdan etki eder, bu yüzden birbirlerine karışmazlar; bir sol modül için ikisi de soldan etki eder ve tersine çevrilme ortaya çıkar. $R$ değişmeli ise $R^{\mathrm{op}} = R$ ve ikisi de $\operatorname{End}_R(R) \cong R$ der.
:::

::: solution exr:lmod-t2-summands
1. $e = \begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$ için $e^2 = e$ eşitliği $a^2 = a$, $d^2 = d$ ve $b(a + d) = b$ verir. Yani idempotentler $0$, $I$, ve herhangi bir $b$ için $\begin{pmatrix} 1 & b \\ 0 & 0 \end{pmatrix}$ ile $\begin{pmatrix} 0 & b \\ 0 & 1 \end{pmatrix}$'dir.
2. $Re_{11}$, $\begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix}$ matrislerinin kümesidir; sütunların $\langle e_1 \rangle$ alt modülünün bir kopyasıdır. $Re_{22}$, $\begin{pmatrix} 0 & b \\ 0 & d \end{pmatrix}$ matrislerinin kümesidir; bütün $k^2$ sütunlarının bir kopyasıdır. $e_{11} + e_{22} = 1$ olduğundan ${}_RR = Re_{11} \oplus Re_{22}$.
3. @thm:lmod-end-of-r gereğince $\operatorname{End}_R(R)$'nin idempotentleri, $R$'nin $e$ idempotentleri için $r \mapsto re$ dönüşümleridir. $e = \begin{pmatrix} 1 & b \\ 0 & 0 \end{pmatrix}$ için $N = Re$, $\begin{pmatrix} x & xb \\ 0 & 0 \end{pmatrix}$ matrislerinin kümesidir ve $K = R(1 - e) = Re_{22}$. Yani ayrışımlar, her $b \in k$ için bir tane olmak üzere ${}_RR = Re \oplus Re_{22}$'dir. $e_{11}$ ile sağdan çarpmak $Re \to Re_{11}$ izomorfizmasıdır, bu yüzden toplam terimleri her zaman $Re_{11}$ ve $Re_{22}$'ye izomorftur, ama $Re$ alt modülü $b$ ile değişir.
:::

::: solution exr:lmod-double-commutant
1. $Je_1 = 0$, $Je_2 = e_1$ ve $Je_3 = e_2$ ile $e_3$ vektörü devirlidir. $XJ = JX$ ise $Xe_3 = ae_3 + be_2 + ce_1 = p(J)e_3$ yazın; burada $p = a + bx + cx^2$. O zaman $X$ ve $p(J)$, bir taban olan $e_3$, $Je_3$ ve $J^2e_3$ üzerinde aynıdır, yani $X = p(J)$. $I$, $J$, $J^2$ matrisleri bağımsızdır, bu yüzden boyut $3$'tür.
2. Bir matris, ancak ve ancak $J$ ile değişmeliyse her $a + bJ + cJ^2$ ile değişmelidir. Yani $\{J\}'' = \{J\}'$.
3. Paketin $J_3(0)$ için testi $3$ boyutunu verir.
:::

::: solution exr:lmod-weyl-charp
1. $x$ ile çarpma $(x^p)$'yi kendi içine gönderir. Türev de gönderir, çünkü $(x^pg)' = px^{p-1}g + x^pg' = x^pg'$. Yani ikisi de $k[x]/(x^p)$ üzerinde etki eder ve @eq:lmod-weyl, $k[x]$ üzerinde geçerli olduğu için orada da geçerlidir. Bölüm uzayının boyutu $p$'dir.
2. İzler $0 = \operatorname{tr}(PQ - QP) = \operatorname{tr}(I) = n \cdot 1$ eşitliğini $k$ içinde verir, yani $p \mid n$.
3. Tümevarımla $\partial X^n - X^n\partial = nX^{n-1}$: $n$'den $n + 1$'e, $\partial X^{n+1} = (X^n\partial + nX^{n-1})X = X^n(X\partial + 1) + nX^n = X^{n+1}\partial + (n + 1)X^n$. $n = p$ için sağ taraf $0$'dır. Aynı biçimde $X\partial^n - \partial^nX = -n\partial^{n-1}$. Yani $X^p$ ve $\partial^p$ iki üreteçle, dolayısıyla $A_1$'in bütün elemanlarıyla değişmelidir.
:::

::: solution exr:lmod-kronecker
1. Bir izomorfizma, $f_2a = a'f_1$ ve $f_2b = b'f_1$ eşitliklerini sağlayan sıfırdan farklı iki skaler $(f_1, f_2)$ çiftidir, yani $(a', b') = (f_2/f_1)(a, b)$.
2. $(0, 0) = (k \rightrightarrows 0) \oplus (0 \rightrightarrows k)$. $(a, b)$'nin sıfırdan farklı toplam terimlerine ayrışması, $(1, 1)$ boyut vektörünü $(1, 0) + (0, 1)$ olarak bölmelidir ve o zaman iki dönüşüm de $0$'dır. Yani $(a, b) \neq (0, 0)$ ayrışmazdır ve madde 1 gereğince sınıflar, projektif doğrunun $(a : b)$ noktalarıdır.
3. Sonsuz bir cisim üzerinde projektif doğru sonsuzdur. Kronecker sadağının çizgesinde çift ayrıt vardır, bu yüzden bir Dynkin diyagramı değildir [@gabriel1972].
:::

::: solution exr:lmod-hamilton
1. Sıfırdan farklı bir alt modül, sıfırdan farklı bir $q$ içerir, dolayısıyla $q^{-1}q = 1$'i, dolayısıyla bütün $\mathbb{H}$'yi içerir.
2. $\operatorname{End}_\mathbb{H}(\mathbb{H}) \cong \mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$.
3. $w \in \mathbb{C}$ için $wj = j\bar w$. Bu yüzden $q = z + wj$, $1$'i $1 \cdot z + j\bar w$'ye ve $j$'yi $zj + wj^2 = 1 \cdot (-w) + j\bar z$'ye gönderir. Matrisi $\begin{pmatrix} z & -w \\ \bar w & \bar z \end{pmatrix}$'dir. Yani $i$, $j$ ve $k = ij$, $\begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$, $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $\begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$ matrislerini verir. İlk ikisinin çarpımı üçüncüdür ve karesi $-I$'dır, yani $ijk = k^2 = -1$.
4. $\mathbb{R}$ üzerinde sonlu boyutlu bir $M$ $\mathbb{H}$-modülü, $\mathbb{H}$ üzerinde sonlu sayıda elemanla gerilir. A1'deki, geren bir kümenin bir taban içerdiğini söyleyen ispat yalnızca sıfırdan farklı skalerlerin terslerini kullanır, bu yüzden $\mathbb{H}$ üzerinde de çalışır ve $M \cong \mathbb{H}^d$ olur. Yani $\dim_\mathbb{R} M = 4d$ hiçbir zaman $3$ olamaz.
:::
