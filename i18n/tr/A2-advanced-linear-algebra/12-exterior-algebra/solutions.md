---
title: Çözümler
source: content/A2-advanced-linear-algebra/12-exterior-algebra/solutions.md
source_hash: "05694983"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wedge-multilinear
1. İkisi de alternedir. Karma çarpım $\det[u \; v \; w]$'dir ve iki vektör eşit olduğunda 0'dır; @def:cross-product gereğince de $u \times u = 0$'dır.
2. $f(e_3, e_1, e_2) = 2$'dir, çünkü $(1\,2\,3) \mapsto (3\,1\,2)$ devri iki yer değiştirmedir. $f(e_1 + e_2, e_2, e_3) = f(e_1, e_2, e_3) + f(e_2, e_2, e_3) = 2 + 0 = 2$.
3. Bütün 3-doğrusal formlar: $2^3 = 8$. Alterne olanlar: 0, çünkü $F^2$'nin üç vektörü her zaman bağımlıdır.
:::

::: answer chk:wedge-powers
1. $e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + e_2 \wedge e_3$. $-2\, e_3 \wedge e_1$ terimi $+2\, e_1 \wedge e_3$'e, $-e_3 \wedge e_2$ terimi de $e_2 \wedge e_3$'e dönüşür.
2. $1, 5, 10, 10, 5, 1$.
3. $+e_1 \wedge e_2 \wedge e_3 \wedge e_4$: $4, 2, 1, 3$ sıralamasında $(4, 2)$, $(4, 1)$, $(4, 3)$ ve $(2, 1)$ olmak üzere dört ikili ters sıradadır, bu yüzden dört yer değiştirme onu sıralar.
:::

::: answer chk:wedge-determinant
1. $T e_1 = e_1$ ve $T e_2 = e_1 + 2 e_2$'dir, bu yüzden $T e_1 \wedge T e_2 = 2\, e_1 \wedge e_2$ ve $\det T = 2$'dir.
2. $C_2(A)$, $3 \times 3$'tür; $C_3(A)$ da $1 \times 1$ türündeki $[\det A]$ matrisidir.
3. $A$'nın $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ sütunları üzerindeki $2 \times 2$ minörleri $1$, $1$ ve $-1$'dir; $B = A^{\mathsf T}$'nin aynı satırlar üzerindeki minörleri bunlara eşittir. Dolayısıyla $\det(AB) = 1 + 1 + 1 = 3$'tür. Doğrudan hesapla da $AA^{\mathsf T} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$'nin determinantı 3'tür.
:::

::: answer chk:wedge-algebra
1. $e_1 \wedge e_2 \wedge e_3 + e_2 \wedge e_3 \wedge e_4$, çünkü $e_4 \wedge e_2 \wedge e_3$ için iki yer değiştirme gerekir.
2. $(2, 1)$, $(4, 1)$ ve $(4, 3)$ ikilileri ters sıradadır, bu yüzden $e_{\{2, 4\}} \wedge e_{\{1, 3\}} = -e_1 \wedge e_2 \wedge e_3 \wedge e_4$'tür.
3. Hayır. $(1, 1, 0) \wedge (0, 1, 1) = e_1 \wedge e_2 + e_1 \wedge e_3 + e_2 \wedge e_3$'tür ve bunun $e_1 - e_3$ ile kama çarpımı $-e_{123} + e_{123} = 0$'dır. Gerçekten de $(1, 0, -1) = (1, 1, 0) - (0, 1, 1)$'dir.
4. $2^5 = 32$; çift dereceli kısmın boyutu $1 + 10 + 5 = 16$'dır.
:::

::: answer chk:wedge-plucker
1. $(p_{12}, p_{13}, p_{14}, p_{23}, p_{24}, p_{34}) = (0, 1, 1, 1, 1, 0)$ ve $0 \cdot 0 - 1 \cdot 1 + 1 \cdot 1 = 0$.
2. Birincisi: $e_1 \wedge (e_2 + e_3 + e_4)$'e eşittir ve bağıntısı $0 - 0 + 0 = 0$'dır. İkincisinde $p_{13} = p_{24} = 1$'dir ve bağıntı $0 - 1 + 0 = -1 \ne 0$ verir.
3. @prop:wedge-subspace önermesinin 1. maddesi gereğince hepsi 3 ile çarpılır.
:::

::: answer chk:wedge-volume
1. Gram matrisi $\begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix}$'dir ve determinantı 6'dır. Kama çarpımı $-e_1 \wedge e_2 - 2\, e_1 \wedge e_3 - e_2 \wedge e_3$'tür ve $1 + 4 + 1 = 6$'dır. Alan $\sqrt 6$'dır.
2. $\star e_1 = e_2 \wedge e_3 \wedge e_4$ ve $\star (e_1 \wedge e_3) = -e_2 \wedge e_4$'tür, çünkü $e_1 \wedge e_3 \wedge e_2 \wedge e_4 = -\mathrm{vol}$'dür.
3. $\Lambda^1 \mathbb{R}^4$ üzerinde $\star \star = (-1)^{1 \cdot 3} = -\mathrm{id}$'dir. $\Lambda^2 \mathbb{R}^4$ üzerinde $\star \star = (-1)^{2 \cdot 2} = \mathrm{id}$'dir.
:::

::: answer chk:wedge-symmetric
1. $\dim S^2 F^3 = \binom{4}{2} = 6$ ve $\dim S^3 F^2 = \binom{4}{3} = 4$'tür. $S^2 F^3$'ün tabanı $e_1^2, e_1 e_2, e_1 e_3, e_2^2, e_2 e_3, e_3^2$'dir.
2. $\begin{bmatrix} 1 & 2 \\ 2 & 3 \end{bmatrix}$: $4 x_1 x_2$ terimi köşegen dışındaki iki yere eşit olarak paylaştırılır.
3. $M = \begin{bmatrix} 1 & 1 \\ 1 & 3 \end{bmatrix} + \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$.
:::

## Alıştırmalar

::: solution exr:wedge-compute
1. $e_1 \wedge e_3 - e_1 \wedge e_4 + e_2 \wedge e_3 - e_2 \wedge e_4$.
2. Önce $(e_1 + 2e_3) \wedge (e_2 + e_3) = e_1 \wedge e_2 + e_1 \wedge e_3 - 2\, e_2 \wedge e_3$. $e_1$ ile kama çarpımı ilk iki terimi yok eder ve $-2\, e_2 \wedge e_3 \wedge e_1 = -2\, e_{123}$ verir. $-e_4$ ile kama çarpımı $-e_{124} - e_{134} + 2\, e_{234}$ verir. Sonuç, $e_{ijk} = e_i \wedge e_j \wedge e_k$ olmak üzere $-2\, e_{123} - e_{124} - e_{134} + 2\, e_{234}$'tür.
3. $e_1 \wedge e_1 \wedge e_2$ ve $e_2 \wedge e_1 \wedge e_2$ terimleri 0'dır, bu yüzden sonuç $e_{134} + e_{234}$'tür.
:::

::: solution exr:wedge-alternating-check
1. Çift doğrusal ve alterne: $u_1 u_2 - u_2 u_1 = 0$.
2. Çift doğrusal ve simetrik, alterne değil: $u = v = e_1 + e_2$ için değer 2'dir.
3. Çift doğrusal, çünkü matris çarpımı çift doğrusaldır; alterne, çünkü $AA - AA = 0$.
4. Üç doğrusal, çünkü vektörel çarpım çift doğrusaldır. Alterne değil: $e_1 \times (e_1 \times e_2) = e_1 \times e_3 = -e_2 \ne 0$. Dönüşüm $v = w$ olduğunda 0'dır, ama alterne olmak, eşit argümanlardan oluşan her çiftte 0 olmayı gerektirir.
5. Çift doğrusal, çünkü türev doğrusaldır; alterne: $p p' - p' p = 0$.
:::

::: solution exr:wedge-dims
1. $1, 6, 15, 20, 15, 6, 1$; toplamları $2^6 = 64$. En büyüğü $\Lambda^3 V$'dir.
2. $\binom{7}{2} = 21$ ve $\binom{8}{3} = 56$.
3. $1 + 1 \ne 0$ iken @prop:wedge-tensor-square önermesinin söylediği gibi $36 = 21 + 15$'tir. Boyutlar her cisim üzerinde tutar.
:::

::: solution exr:wedge-independence-test
1. $\omega = (e_1 + e_3) \wedge (e_2 + e_4) = e_1 \wedge e_2 + e_1 \wedge e_4 - e_2 \wedge e_3 + e_3 \wedge e_4$.
2. $(1, 1, 1, 1) = v_1 + v_2$'dir ve gerçekten $(v_1 + v_2) \wedge v_1 \wedge v_2 = 0$'dır, bu yüzden bu vektör germededir. $w = (1, 1, 0, 0)$ için hesap $w \wedge \omega = -e_{123} - e_{124} + e_{134} + e_{234} \ne 0$ verir, bu yüzden $w$ germede değildir.
:::

::: solution exr:wedge-cauchy-binet-compute
$AB = \begin{bmatrix} 2 & 3 \\ 1 & 4 \end{bmatrix}$, bu yüzden $\det(AB) = 5$. $A$'nın $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ sütunları üzerindeki minörleri $1$, $1$, $2$; $B$'nin aynı satırlar üzerindeki minörleri $2$, $5$, $-1$'dir. Dolayısıyla $1 \cdot 2 + 1 \cdot 5 + 2 \cdot (-1) = 5$. $BA$ çarpımı $3 \times 3$'tür ve $F^2$ üzerinden geçer, bu yüzden @cor:wedge-cauchy-binet sonucunun $k = 3 > 2$ durumu $\det(BA) = 0$ verir.
:::

::: solution exr:wedge-planes-meet
1. Tabanlar $u_1, \dots, u_k$ ve $w_1, \dots, w_l$ olsun. $U \cap W$ içinde bir $x \ne 0$ varsa, en az biri 0'dan farklı katsayılarla $x = \sum a_i u_i = \sum b_j w_j$ olur ve $k + l$ vektör bağımlıdır. Tersine, katsayılarının en az biri 0'dan farklı olan bir $\sum a_i u_i + \sum b_j w_j = 0$ bağımlılığı $U \cap W$ içinde bir $x = \sum a_i u_i = -\sum b_j w_j$ verir ve her taban bağımsız olduğu için $x \ne 0$'dır. Dolayısıyla $U \cap W = 0$ ancak ve ancak $k + l$ vektör bağımsız ise geçerlidir; @thm:wedge-independence ispatı tamamlar.
2. $\omega_U = e_{13} + e_{14} + e_{23} + e_{24}$. İlk ikili kesişir: $e_1 + e_2 + e_3 + e_4$ iki düzlemde de bulunur ve $\omega_U \wedge (e_1 + e_3) \wedge (e_2 + e_4)$ kama çarpımı 0'dır. $e_1$ ve $e_3$'ün düzlemi için yalnızca $e_{24} \wedge e_{13} = -e_{1234}$ kalır, bu yüzden düzlemler yalnızca 0'da kesişir.
3. Koordinatları $p_{ij}$ olan bir düzlem ancak ve ancak $\omega \wedge \omega_U = 0$ ise $U$ ile kesişir. @thm:wedge-decomposable teoremindeki işaretlerle bu, $(-p_{13} + p_{14} + p_{23} - p_{24})\, e_{1234} = 0$, yani tek bir doğrusal denklem olur: $p_{14} + p_{23} - p_{13} - p_{24} = 0$. 2. maddedeki iki düzlem için sol taraf $0$ ve $-1$'dir.
:::

::: solution exr:wedge-lagrange
1. Sol taraf $\sum_{i, j} u_i^2 v_j^2 - \sum_{i, j} u_i v_i u_j v_j$'dir. $i = j$ olan terimler birbirini götürür. $i < j$ için $i$ ve $j$ indisli kalan dört terim $u_i^2 v_j^2 + u_j^2 v_i^2 - 2 u_i v_i u_j v_j = (u_i v_j - u_j v_i)^2$'dir.
2. Sağ taraf negatif değildir, bu yüzden $\langle u, v \rangle^2 \le |u|^2 |v|^2$'dir. Eşitlik ancak ve ancak bütün $u_i v_j - u_j v_i$'ler 0 ise, yani $u \wedge v = 0$ ise sağlanır; @thm:wedge-independence gereğince bu, $u$ ile $v$'nin bağımlı olması demektir.
3. @ex:wedge-cross gereğince $u \times v$'nin koordinatları $p_{23}$, $-p_{13}$ ve $p_{12}$'dir, bu yüzden $|u \times v|^2$ özdeşliğin sağ tarafıdır.
:::

::: solution exr:wedge-hodge-r4
1. $\star e_{12} = e_{34}$, $\star e_{13} = -e_{24}$, $\star e_{14} = e_{23}$, $\star e_{23} = e_{14}$, $\star e_{24} = -e_{13}$, $\star e_{34} = e_{12}$. Örneğin $e_{14} \wedge e_{23} = e_1 \wedge e_4 \wedge e_2 \wedge e_3$ için iki yer değiştirme gerekir, bu yüzden $\varepsilon(\{1, 4\}) = 1$'dir.
2. Burada $k(n - k) = 4$'tür, bu yüzden $\star \star = \mathrm{id}$'dir ve özdeğerler $\pm 1$'dir. $1$ için bir taban $e_{12} + e_{34}$, $e_{13} - e_{24}$, $e_{14} + e_{23}$; $-1$ için bir taban $e_{12} - e_{34}$, $e_{13} + e_{24}$, $e_{14} - e_{23}$'tür.
3. @eq:wedge-hodge eşitliğinde $\alpha = \omega$ ve $\beta = \star \omega$ alın: $\omega \wedge \star \star \omega = \langle \omega, \star \omega \rangle \mathrm{vol}$ olur ve $\star \star \omega = \omega$'dır. $\star \omega = \omega \ne 0$ ise $\omega \wedge \omega = |\omega|^2 \mathrm{vol} \ne 0$ olur; oysa ayrışabilir bir $\omega = u \wedge v$ için $\omega \wedge \omega = 0$'dır.
:::

::: solution exr:wedge-symmetric-construction
1. $(v_1, \dots, v_k) \mapsto v_1 \otimes \dots \otimes v_k$'nın sınıfı dönüşümü $k$-doğrusaldır. İki argümanın yer değiştirmesi tensörü $B_k$'nın bir elemanı kadar değiştirir, bu yüzden sınıf değişmez ve dönüşüm simetriktir. Simetrik bir $f$ için, $V^{\otimes k}$ üzerinde $\tilde L(v_1 \otimes \dots \otimes v_k) = f(v_1, \dots, v_k)$ olan $\tilde L$ doğrusal dönüşümü $B_k$'yı geren farklar üzerinde 0'dır, dolayısıyla $B_k$ üzerinde 0'dır ve @thm:quo-universal bölüm uzayı üzerinde $L$'yi verir. Saf tensörlerin sınıfları bölüm uzayını gerer, bu yüzden $L$ tektir.
2. Bir $u \otimes v - v \otimes u$ farkı $(u, v)$'de çift doğrusaldır, bu yüzden taban vektörleri için alınan farkların bir bileşimidir; bunlar da $0$ ve $\pm(e_1 \otimes e_2 - e_2 \otimes e_1)$'dir. Dolayısıyla $B_2$'nin tabanı $e_1 \otimes e_2 - e_2 \otimes e_1$'dir ve bölüm uzayının boyutu $4 - 1 = 3 = \binom{3}{2}$'dir.
:::

::: solution exr:wedge-plucker-proof
1. Burada $p_{ij} = u_i v_j - u_j v_i$'dir. $u_a v_b u_c v_d$ terimi $p_{ab} p_{cd}$'den $+$ işaretiyle, $p_{ad} p_{bc}$'den de $u_a v_d$ ile $-u_c v_b$'nin çarpımı olarak $-$ işaretiyle gelir. Diğer on terim de aynı biçimde birbirini götürür, bu yüzden $R = 0$'dır.
2. $a$ ile $b$'nin yerini değiştirirseniz üç terim $-p_{ab} p_{cd}$, $-p_{ad} p_{bc}$ ve $+p_{ac} p_{bd}$ olur, yani $R$ işaret değiştirir. $b$ ile $c$'nin ve $c$ ile $d$'nin yer değiştirmesi de işareti değiştirir ve bu üç yer değiştirme bütün permütasyonları üretir.
3. $u \wedge v$ içinde $e_i \wedge e_j$'nin katsayısı $p_{ai} p_{bj} - p_{aj} p_{bi}$'dir. $i$ ve $j$, $\{a, b\}$ içinde değilse 2. madde gereğince $R(a, b, i, j) = 0$'dır ve $p_{ab} = 1$ ile bu, $p_{ij} = p_{ai} p_{bj} - p_{aj} p_{bi}$ demektir. $i = a$ ise katsayı $p_{aa} p_{bj} - p_{aj} p_{ba} = p_{aj}$'dir; $i = b$ ise $p_{ab} p_{bj} - p_{aj} p_{bb} = p_{bj}$'dir. $j \in \{a, b\}$ durumu aynıdır.
4. @prop:wedge-product-rules önermesinin 4. maddesi gereğince tekrarlanan indisi olan bir terim 0'dır. Altı terim $e_a \wedge e_b \wedge e_c \wedge e_d$ verir: $\{a, b\}$ ve $\{c, d\}$ ikilileri iki sırada da $+$ işaretiyle, $\{a, c\}$ ve $\{b, d\}$ ikilileri $-$ işaretiyle, $\{a, d\}$ ve $\{b, c\}$ ikilileri de $+$ işaretiyle. Toplam $2 R(a, b, c, d)$'dir.
:::

::: solution exr:wedge-inner-proof
Yerleri değiştirilmiş çiftin matrisinin determinantı, devriğin determinantıdır, bu yüzden @prop:det-transpose gereğince $B$ simetriktir. $k$ elemanlı $S$ ve $T$ kümeleri için $[\langle e_{s_i}, e_{t_j} \rangle]$ matrisi, $S = T$ ise birim matristir. $S \ne T$ ise bir $s_i$ $T$'de değildir ve $i$. satır sıfırdır. Dolayısıyla $B(e_S, e_T)$, $S = T$ için 1, diğer durumlarda 0'dır. $e_S$ tabanının koordinatlarında $B$, A1'deki standart iç çarpımdır, bu yüzden pozitif tanımlıdır.
:::

::: solution exr:wedge-hodge-unique
$\gamma = \sum_T c_T e_T$ yazın; toplam $n - k$ elemanlı $T$ kümeleri üzerindedir. $k$ elemanlı bir $S$ kümesi için $T = S'$ olmadıkça $e_S \wedge e_T$ 0'dır, bu yüzden $e_S \wedge \gamma = \varepsilon(S)\, c_{S'} \, \mathrm{vol} = 0$ ve $c_{S'} = 0$'dır. Her $T$, $S = T'$ için $S'$'ye eşittir, bu yüzden $\gamma = 0$'dır. İki dönüşüm @eq:wedge-hodge eşitliğini sağlıyorsa, her $\beta$ için değerlerinin $\gamma$ farkı her $\alpha$ için $\alpha \wedge \gamma = 0$ sağlar, bu yüzden iki dönüşüm aynıdır.
:::

::: solution exr:wedge-lean-finrank
1. `import Mathlib` ile:
```lean
example : Module.finrank ℚ (⋀[ℚ]^2 (Fin 4 → ℚ)) = 6 := by
  rw [exteriorPower.finrank_eq, Module.finrank_fin_fun]
  rfl
```
İki yeniden yazmadan sonra hedef `Nat.choose 4 2 = 6` olur ve `rfl` bunu hesaplayarak kapatır.
2. $n = 4$ ve $k = 2$ için $\dim \Lambda^k V = \binom{n}{k}$ formülünü kontrol eder. $e_S$ tabanından söz etmez.
:::

::: solution exr:wedge-lean-dependent
```lean
example {M N : Type*} [AddCommGroup M] [Module ℚ M] [AddCommGroup N] [Module ℚ N]
    (f : M [⋀^Fin 3]→ₗ[ℚ] N) (v : Fin 3 → M) (h : ¬ LinearIndependent ℚ v) : f v = 0 :=
  f.map_linearDependent v h
```
Bu, @prop:wedge-alternating-rules önermesinin 4. maddesidir. Mathlib lemmayı sıfır böleni olmayan bir halka (`IsDomain`) ve burulmasız bir hedef (`IsTorsionFree`) için ifade eder. İspat, bir bağımlılığın sıfırdan farklı bir $g$ katsayısı için $g\, f(v) = 0$ elde eder ve $g$'yi sadeleştirmesi gerekir.
:::

::: solution exr:wedge-go-volume
1. `math/rand` kullanan bir test, elemanları $[-s, s]$ aralığından düzgün dağılımla çeker ve $a$ = `Norm(WedgeVectors(u, v, w))` ile $b$ = `GramVolume(u, v, w)` için $|a - b| / a$'yı kaydeder. 1000 üçlüyle yapılan bir çalıştırmada en büyük bağıl fark $s = 1$ için yaklaşık $1.5 \cdot 10^{-14}$, $s = 10^6$ için yaklaşık $3 \cdot 10^{-13}$ oldu. Vektörleri $s$ ile ölçeklemek iki değeri de $s^3$ ile çarpar, bu yüzden ölçeğin kendisi önemli değildir. En büyük farklar bağımlıya yakın üçlülerden gelir; bunlarda Gram determinantı sadeleşme yüzünden basamak kaybeder.
2. 1000 düzlemle yapılan bir çalıştırmada `PluckerRelation`'ın en büyük değeri yaklaşık $3 \cdot 10^{-16}$ oldu; bu, tek bir yuvarlama hatası büyüklüğündedir.
:::

::: hint exr:wedge-n-minus-one
$v \mapsto v \wedge \omega$ dönüşümü $v$'de doğrusaldır ve değerlerini $\Lambda^n V$ doğrusunda alır, bu yüzden $\varphi_\omega$ bir doğrusal formdur; $\omega$'da da doğrusaldır. Birebirdir: $\omega = \sum_T c_T e_T$ için, $i$'yi içermeyen $T$ kümesiyle $e_i \wedge \omega = \pm c_{T} e_{1 \cdots n}$ olur, bu yüzden $\varphi_\omega = 0$ ise bütün $c_T$'ler 0'dır. İki uzayın da boyutu $n$'dir, bu yüzden bu bir izomorfizmadır. $\omega \ne 0$ için $U = \ker \varphi_\omega$ olsun; $U$'nun boyutu $n - 1$'dir. $u_1, \dots, u_{n-1}$ onun bir tabanı ve $\eta = u_1 \wedge \dots \wedge u_{n-1} \ne 0$ olsun. Bu durumda $\varphi_\eta$, $U$ üzerinde 0 olan sıfırdan farklı bir formdur, bu yüzden $c \ne 0$ olmak üzere $\varphi_\eta = c\, \varphi_\omega$'dır ve $\omega = c^{-1} \eta$'dır.
:::

::: hint exr:wedge-charpoly
Madde 1 için @prop:wedge-compound gereğince $C_k(A)$'nın $S$ satırı ile $S$ sütunundaki elemanı $\det A[S, S]$'dir. 2. madde için: $tI - A$'nın $j$. sütunu $t e_j - a_j$'dir. Determinantı her sütundaki doğrusallıkla açın. Her $S$ kümesi için $j \in S$ olanlarda $-a_j$'yi, $j \notin S$ olanlarda $t e_j$'yi seçin. $t e_j$ sütunları boyunca açınca geriye $t^{n - k} (-1)^k \det A[S, S]$ kalır. 3. madde için: $A[S, S]$, köşegeni $s \in S$ için $\lambda_s$'lerden oluşan üçgen bir matristir.
:::

::: hint exr:wedge-compound-det
$\det C_k(A) = \det C_k(P) \det C_k(T) \det C_k(P)^{-1} = \det C_k(T)$. Bir $i$ için $s_i > r_i$ ise, $T[S, R]$'nin $s_i, \dots, s_k$ satırları ve $r_1, \dots, r_i$ sütunları $(k - i + 1) \times i$ türünde bir sıfır bloğu oluşturur ve $(k - i + 1) + i > k$ olduğu için $\det T[S, R] = 0$ olur. Dolayısıyla sıfırdan farklı bir elemanda her $i$ için $s_i \le r_i$'dir ve bu durumda sözlük sırasında $S$, $R$'den önce gelir ya da ona eşittir. $S$'ye karşılık gelen köşegen elemanı $\prod_{s \in S} \lambda_s$'dir ve her indis $S$ kümelerinin $\binom{n-1}{k-1}$ tanesinde bulunur. @fig:wedge-compound için $(-7)^{\binom{2}{1}} = 49$'dur.
:::

::: hint exr:wedge-forms-r3
Kaynak: H. Flanders, Differential Forms with Applications to the Physical Sciences [@flanders1963], dış cebir ve dış türev üzerine olan bölümler. $d(d\omega) = 0$ için: $\partial_i \partial_j f$ ikinci türevleri $i$ ve $j$'de simetrik, $dx_i \wedge dx_j$ ise alternedir, bu yüzden terimler ikişer ikişer birbirini götürür.
:::
