---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/11-tensor-products/exercises.md
source_hash: "56575def"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tp-coordinates {level=1}
$F^2 \otimes F^3$ içinde $e_1, e_2$ ve $f_1, f_2, f_3$ standart tabanlar olsun.

1. $(e_1 + 2e_2) \otimes (f_1 - f_3)$ tensörünü $e_i \otimes f_j$ tabanında ve katsayılardan oluşan $2 \times 3$ bir tablo olarak yazın.
2. $t = 2\, e_1 \otimes f_1 + e_1 \otimes f_2 + 4\, e_2 \otimes f_1 + 2\, e_2 \otimes f_2$ tensörünü tek bir saf tensör $v \otimes w$ olarak yazın.
3. $e_1 \otimes f_1 + e_1 \otimes f_2 + e_2 \otimes f_2$ bir saf tensör müdür?
:::

::: exercise exr:tp-complexify {level=1}
$0 < \theta < \pi$ için $R = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$ olsun.

1. $u = (1, -i)$ vektörünün $R_{\mathbb{C}}$ için bir özvektör olduğunu gösterin ve özdeğerini bulun.
2. $x$ ve $y$ gerçek olmak üzere $u = x + iy$ yazın ve @eq:tp-real-plane formüllerini kontrol edin.
3. @prop:tp-real-plane önermesi burada hangi düzlemi verir ve $R$'nin $x, y$ tabanındaki matrisi nedir?
:::

::: exercise exr:tp-strassen-expand {level=1}
@eq:tp-strassen-products çarpımlarından oluşan $M_1 + M_4 - M_5 + M_7$, $M_2 + M_4$ ve $M_1 - M_2 + M_3 + M_6$ ifadelerini, her terimde $A$'nın elemanı solda olacak biçimde açın. Bunların $AB$'nin $C_{11}$, $C_{21}$ ve $C_{22}$ elemanları olduğunu kontrol edin.
:::

::: exercise exr:tp-rank-2x2 {level=2}
$F^2 \otimes F^2$ içindeki bir tensör $t = \sum_{i, j} t_{ij}\, e_i \otimes e_j$ olsun.

1. $t$'nin rankının ancak ve ancak $t \ne 0$ ve $t_{11} t_{22} - t_{12} t_{21} = 0$ ise 1 olduğunu ispatlayın.
2. $e_1 \otimes e_2 - e_2 \otimes e_1$ ve $2\, e_1 \otimes e_1 + 6\, e_1 \otimes e_2 + e_2 \otimes e_1 + 3\, e_2 \otimes e_2$ tensörlerinin rankını bulun ve her birini o sayıda saf tensörün toplamı olarak yazın.
3. İki elemanlı $\mathbb{F}_2$ cismi üzerinde $\mathbb{F}_2^2 \otimes \mathbb{F}_2^2$ uzayının 16 elemanı vardır. Bunların kaçı saf tensördür?
:::

::: exercise exr:tp-kronecker-eigen {level=2}
1. $A = \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix}$ ve $B = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ olsun. $A \otimes B$ ve $A \otimes I_2 + I_2 \otimes B$ matrislerinin özdeğerlerini bulun. $A \otimes B$ tersinir midir?
2. $L$, köşegeninde 2, köşegenin yanlarında $-1$ ve başka her yerde 0 olan $n \times n$ matris olsun. Özdeğerleri $k = 1, \dots, n$ için $2 - 2\cos\bigl(k\pi/(n+1)\bigr)$'dir. $L \otimes I_n + I_n \otimes L$ matrisi, $n \times n$ noktalı bir ızgara üzerindeki ayrık Laplace matrisidir. Özdeğerlerini ve $n = 3$ için en küçük özdeğerini bulun.
:::

::: exercise exr:tp-sylvester-solve {level=2}
$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ ve $C = \begin{bmatrix} 3 & 4 \\ 3 & 4 \end{bmatrix}$ olsun.

1. $B = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$ için @eq:tp-sylvester sisteminin $4 \times 4$ matrisini yazın ve $AX + XB = C$ denklemini çözün.
2. $B' = \begin{bmatrix} -1 & 0 \\ 0 & 5 \end{bmatrix}$ için $AX + XB' = C$ denkleminin sonsuz sayıda çözümü olduğunu gösterin. $AX + XB' = C'$ denkleminin hiç çözümü olmadığı bir $C'$ matrisi bulun. Her iki olguyu da @cor:tp-sylvester ile açıklayın.
:::

::: exercise exr:tp-distributive {level=2}
$V_1$, $V_2$ ve $W$ sonlu boyutlu olsun.

1. @thm:tp-isomorphisms teoremindeki dördüncü izomorfizmayı ispatlayın: $\psi((v_1 + v_2) \otimes w) = (v_1 \otimes w, v_2 \otimes w)$ koşulunu sağlayan tek bir $\psi : (V_1 \oplus V_2) \otimes W \to (V_1 \otimes W) \oplus (V_2 \otimes W)$ doğrusal dönüşümü vardır ve bu bir izomorfizmadır. ($V_1 \oplus V_2$ içindeki $(v_1, v_2)$ elemanı için $v_1 + v_2$ yazın.)
2. $F^k \otimes W$ uzayının, $W$'nin $k$ kopyasının direkt toplamına izomorf olduğunu çıkarın.
:::

::: exercise exr:tp-unique {level=2}
$(T, \otimes)$ ve $(T', \otimes')$, $V$ ile $W$'nin iki tensör çarpımı olsun. $\varphi : T \to T'$ ve $\psi : T' \to T$, $\varphi(v \otimes w) = v \otimes' w$ ve $\psi(v \otimes' w) = v \otimes w$ koşullarını sağlayan doğrusal dönüşümler olsun.

1. $T$'nin evrensel özelliğini çift doğrusal $\otimes$ dönüşümünün kendisine uygulayın ve $\psi \circ \varphi$ dönüşümünün $T$'nin birim dönüşümü olduğunu çıkarın.
2. $\varphi$'nin bir izomorfizma olduğunu gösterin. Bu, @thm:tp-universal teoreminin 2. maddesini tamamlar.
:::

::: exercise exr:tp-rank-matrix {level=2}
@prop:tp-rank-matrix önermesini ayrıntılı olarak ispatlayın.

1. $t$, $r$ tane saf tensörün toplamıysa $C$ katsayı matrisinin rankının en çok $r$ olduğunu gösterin.
2. $\operatorname{rank} C = r$ ise $C$'nin sütun uzayının bir tabanını kullanarak $t$'yi $r$ tane saf tensörün toplamı olarak yazın.
:::

::: exercise exr:tp-associative {level=2}
@thm:tp-isomorphisms teoremindeki ikinci izomorfizmayı ispatlayın.

1. Sabit bir $w \in W$ için $L_w(u \otimes v) = u \otimes (v \otimes w)$ koşulunu sağlayan bir $L_w : U \otimes V \to U \otimes (V \otimes W)$ doğrusal dönüşümü bulun.
2. $(x, w) \mapsto L_w(x)$ dönüşümünün $(U \otimes V) \times W$ üzerinde çift doğrusal olduğunu gösterin ve $\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$ koşulunu sağlayan bir $\alpha$ doğrusal dönüşümü çıkarın.
3. Tabanlar kullanarak $\alpha$'nın bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:tp-complexify-basis {level=2}
@prop:tp-complex-basis önermesini ayrıntılı olarak ispatlayın: 1. maddedeki $x$ ve $y$'nin tek olduğunu, $1 \otimes e_k$ tensörlerinin $\mathbb{C}$ üzerinde bağımsız olduğunu ve $T_{\mathbb{C}}$'nin matrisinin $T$'nin matrisi olduğunu gösterin.
:::

::: exercise exr:tp-kronecker-eigen-proof {level=2}
@prop:tp-kronecker-eigen önermesinin ispatını tamamlayın. $R \otimes R'$ matrisinin köşegen elemanları $\lambda_i \mu_k$ olan bir üst üçgen matris olduğunu ve aynı benzerliğin $A \otimes I_m + I_n \otimes B$ matrisini köşegen elemanları $\lambda_i + \mu_k$ olan bir üst üçgen matrise götürdüğünü gösterin.
:::

::: exercise exr:tp-trace-cyclic {level=2}
$V$ ve $W$ sonlu boyutlu olsun, $T : V \to W$ ve $S : W \to V$ olsun.

1. $\alpha \in V^{*}$, $w \in W$, $\gamma \in W^{*}$ ve $v \in V$ için $T = \Phi(\alpha \otimes w)$ ve $S = \Phi(\gamma \otimes v)$ olsun. $ST$ ve $TS$ dönüşümlerini $\Phi$ altındaki görüntüler olarak hesaplayın ve @prop:tp-trace-contraction ile $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ olduğunu gösterin.
2. Bütün $S$ ve $T$ için $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ olduğunu çıkarın.
3. Kare matrisler için $\operatorname{tr}(ABC) = \operatorname{tr}(CAB)$ olduğunu gösterin ve $\operatorname{tr}(ABC) \ne \operatorname{tr}(BAC)$ olan $2 \times 2$ matrisler bulun.
:::

::: exercise exr:tp-sym-alt {level=2}
$V$, $2 \ne 0$ olan bir cisim üzerinde $e_1, \dots, e_n$ tabanına sahip olsun ve $\sigma : V \otimes V \to V \otimes V$, $v \otimes w \mapsto w \otimes v$ yer değiştirmesi olsun. $\mathrm{Sym}$, $\sigma t = t$ olan tensörlerin kümesi, $\mathrm{Alt}$ ise $\sigma t = -t$ olan tensörlerin kümesi olsun.

1. $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ olduğunu ispatlayın.
2. $i \le j$ için $e_i \otimes e_j + e_j \otimes e_i$ tensörlerinin $\mathrm{Sym}$'in bir tabanını, $i < j$ için $e_i \otimes e_j - e_j \otimes e_i$ tensörlerinin $\mathrm{Alt}$'ın bir tabanını oluşturduğunu gösterin. İki boyutu bulun.
3. @eq:tp-matrices altında hangi matrisler $\mathrm{Sym}$'e ve $\mathrm{Alt}$'a karşılık gelir?
4. $\mathbb{F}_2$ üzerinde $e_1 \otimes e_1$ tensörünün iki kümede de bulunduğunu gösterin. 1. maddenin ispatının hangi adımı bozulur?
:::

::: exercise exr:tp-strassen-speed {level=2 compute=true}
`examples/A2/strassen` içindeki `TestCrossover` testi `Plain` ve `Strassen` yöntemlerini ölçer ve her boyut için bir satır yazdırır. Testi `examples` klasöründen `STRASSEN_TIMES=1 GOMAXPROCS=1 go test -run TestCrossover -v ./A2/strassen/` komutuyla kendi bilgisayarınızda çalıştırın.

1. Strassen çarpımının bilgisayarınızda hangi boyuttan itibaren daha hızlı olduğunu bulun ve sonucu @fig:tp-strassen-speed ile karşılaştırın.
2. Kesme boyutunu 64'ten 16, 32, 128 ve 256'ya değiştirin ve ölçümü yineleyin. $n = 1024$ için en iyi kesme boyutu hangisidir?
3. `add` ve `sub` fonksiyonlarını, her düzey için bir kez ayırdığınız bir matrise yazacak biçimde değiştirin ve yeniden ölçün.
:::

::: exercise exr:tp-lean-finrank {level=2 lean=true}
Mathlib'de iki modülün tensör çarpımı `TensorProduct R M N` ile gösterilir ve `M ⊗[R] N` diye yazılır. `Module.finrank_tensorProduct` teoremi, bir tensör çarpımının `finrank` değerinin iki `finrank` değerinin çarpımı olduğunu söyler. `Module.finrank_fin_fun` teoremi ise `finrank R (Fin n → R) = n` olduğunu söyler.

1. Lean'de `Module.finrank ℚ ((Fin 2 → ℚ) ⊗[ℚ] (Fin 3 → ℚ)) = 6` önermesini yazın ve ispatlayın.
2. Bunun @thm:tp-basis teoreminin hangi kısmını kontrol ettiğini, hangi kısmını etmediğini açıklayın.
:::

::: lean exr:tp-lean-finrank
:::

::: exercise exr:tp-lean-trace {level=3 lean=true}
Mathlib'de `A ⊗ₖ B` (`open scoped Kronecker` sonrasında) matrislerin Kronecker çarpımıdır ve indisleri çiftlerdir. `Matrix.trace_kronecker`, @prop:tp-kronecker-rules önermesinin 4. maddesidir.

1. Mathlib'de `Matrix.trace_kronecker` ve `Matrix.det_kronecker` teoremlerini bulun ve ifadelerini @prop:tp-kronecker-rules ve @prop:tp-kronecker-det ile karşılaştırın. `det_kronecker` neden değişmeli bir halka ister de `trace_kronecker` istemez?
2. Değişmeli bir halka üzerindeki kare matrisler için `Matrix.trace (A ⊗ₖ B) = Matrix.trace A * Matrix.trace B` önermesini `trace_kronecker` kullanmadan ispatlayın. (`Matrix.kronecker_apply`, `Fintype.sum_prod_type` ve `Finset.sum_mul_sum` lemmaları yardımcı olur.)
:::

::: lean exr:tp-lean-trace
:::

::: exercise exr:tp-rank-r-vs-c {level=3}
$\mathbb{R}^2 \otimes \mathbb{R}^2 \otimes \mathbb{R}^2$ içinde $t = e_1 \otimes e_1 \otimes e_1 - e_1 \otimes e_2 \otimes e_2 - e_2 \otimes e_1 \otimes e_2 - e_2 \otimes e_2 \otimes e_1$ olsun. $t = e_1 \otimes S_1 + e_2 \otimes S_2$ yazın. Burada $S_1, S_2 \in \mathbb{R}^2 \otimes \mathbb{R}^2$ tensörleri @eq:tp-matrices ile $2 \times 2$ matrisler olarak okunur.

1. $t = (e_1 + e_2) \otimes e_1 \otimes e_1 + (e_2 - e_1) \otimes e_2 \otimes e_2 - e_2 \otimes (e_1 + e_2) \otimes (e_1 + e_2)$ olduğunu kontrol edin. Böylece $t$'nin $\mathbb{R}$ üzerindeki rankı en çok 3'tür.
2. Gerçek $s$ ve $u$ için $\det(sS_1 + uS_2)$ değerini bulun.
3. $a_k \in \mathbb{R}^2$ ve $M_k$ rankı en çok 1 olan matrisler olmak üzere $t = a_1 \otimes M_1 + a_2 \otimes M_2$ olduğunu varsayın. $sS_1 + uS_2$ matrisinin $M_2$'nin bir katı olduğu gerçek bir $(s, u) \ne (0, 0)$ bulun ve 2. maddeyle bir çelişki elde edin. $t$'nin $\mathbb{R}$ üzerindeki rankının 3 olduğu sonucuna varın.
4. $\mathbb{C}^2$ içinde $z = e_1 + i e_2$ ve $\bar z = e_1 - i e_2$ için $t = \tfrac12\, z \otimes z \otimes z + \tfrac12\, \bar z \otimes \bar z \otimes \bar z$ olduğunu gösterin. Yani $t$'nin $\mathbb{C}$ üzerindeki rankı 2'dir.
:::

::: exercise exr:tp-c-tensor-c {level=3}
@def:tp-complexification tanımındaki gibi, $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ uzayını sol çarpanla karmaşık bir vektör uzayı yapın. Böylece bu uzay, gerçek düzlem $\mathbb{C}$'nin karmaşıklaştırması olur.

1. $\psi(z \otimes w) = (zw, z\bar w)$ koşulunu sağlayan tek bir $\psi : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \to \mathbb{C}^2$ gerçek doğrusal dönüşümü olduğunu ve bunun karmaşık doğrusal olduğunu gösterin.
2. $\psi$ dönüşümünü $1 \otimes 1$, $1 \otimes i$, $i \otimes 1$, $i \otimes i$ gerçek tabanı üzerinde hesaplayın ve $\psi$'nin bir izomorfizma olduğunu ispatlayın.
3. $\psi$'nin $(1, 0)$'a ve $(0, 1)$'e gönderdiği tensörleri bulun.
4. Gerçek düzlem $\mathbb{C}$ üzerinde $i$ ile çarpma operatörü $J$'nin matrisi $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ matrisidir. 3. maddedeki iki tensörün $J_{\mathbb{C}}$ için özvektör olduğunu gösterin ve özdeğerleri bulun.
:::

::: exercise exr:tp-winograd {level=4 source=winograd1971}
@eq:tp-matmul-tensor eşitliğindeki $\langle 2, 2, 2 \rangle$ tensörünün rankının tam olarak 7 olduğunu ispatlayın: iki $2 \times 2$ matrisi altı çarpımla çarpan hiçbir çift doğrusal algoritma yoktur. Winograd'ın makalesini izleyin. Bir yol, altı terimli bir ayrışımla başlar, $A$ üzerindeki doğrusal formu sıfır olmayan bir çarpım seçer ve $A$'yı bu formun çekirdeğine kısıtlar. Böylece daha az çarpımlı bir çift doğrusal dönüşüm kalır. Bu dönüşümün hâlâ üretmesi gereken çıktıların sayılması çelişkiyi verir.
:::

::: exercise exr:tp-alphatensor {level=4 source=fawzi2022 compute=true}
$\langle n, n, n \rangle$ tensörünün $r$ terimli bir ayrışımı, $n^2 \times r$ boyutlu üç matristir: $U$, $V$, $W$. $k$ numaralı sütun $u_k$, $v_k$ ve $W_k$ için katsayıları tutar.

1. Bir ayrışımı kontrol eden bir program yazın: bütün $i, j, j', l, i', l'$ için $\sum_k U[(i, j), k]\, V[(j', l), k]\, W[(i', l'), k]$ değerini, $j = j'$, $i = i'$ ve $l = l'$ ise 1 ile, değilse 0 ile karşılaştırsın. Program tam sayılar üzerinde ve 2 modülünde çalışsın.
2. Programı, @fig:tp-strassen-products içindeki resimden okuduğunuz Strassen ayrışımı üzerinde ve Strassen yönteminin iki düzeyinin $4 \times 4$ matrisler için verdiği 49 terimli ayrışım üzerinde test edin.
3. Fawzi ve arkadaşları ayrışımlarını makaleleriyle birlikte yayımladı. $\langle 4, 4, 4 \rangle$ tensörünün 2 modülünde 47 terimli ayrışımını alın ve programınızla kontrol edin.
:::

## Konuşalım

- Üç indisli bir tensör, sayılardan oluşan bir kutudur ve matrisler için doğru olan pek çok önerme kutular için yanlıştır: rankı hesaplamak zordur, rank cisme bağlıdır ve limitler rankı yükseltebilir. Matrislerin hangi özelliğini en çok arayacağınızı ve matrisler için yapılan ispatların neden aktarılamadığını tartışın.
- Strassen yöntemi büyük matrislerde daha hızlıdır ama bazı elemanlarda doğruluktan kaybeder, $\omega$ için bulunan daha hızlı algoritmalar da hiç kullanılmaz. Üssü daha küçük bir yöntemin pratikte maliyetine ne zaman değdiğini tartışın.
- $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ özdeşliğini, indis ve toplam kullanmadan, @fig:tp-contraction içindeki ip resimleriyle birine öğretin.
- Küçük proje: Strassen'in yedi çarpımını @fig:tp-strassen-products içindeki gibi bir afişe çizin ve $C$'nin dört elemanının bunları nasıl topladığını renklerle gösterin. Ya da Strassen yöntemini bilgisayarınızda ölçün (@exr:tp-strassen-speed) ve geçiş noktasının grafiğini gösterin.
