---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/02-maschke/solutions.md
source_hash: "ec7ab8b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:msk-opening
1. Evet. Burada $s\pi s^{-1}(x, y) = s\pi(y, x) = (x, x)$, dolayısıyla $\bar{\pi}(x, y) = \left(\tfrac{x + y}{2}, \tfrac{x + y}{2}\right)$ olur; bu, öncekiyle aynı dönüşümdür.
2. $W$ üzerinde $0$'dır. Her $A^j\pi A^{-j}$ eşleniği, değişmez $W$ doğrusu üzerinde birim dönüşümdür; dolayısıyla toplam, $\mathbb{F}_3$'te $W$ üzerinde $3 \cdot \mathrm{id} = 0$'dır.
3. Evet. Derecesi $1$'dir, dolayısıyla indirgenemezdir ve bir toplam terimi olan bir direkt toplamdır.
:::

::: answer chk:msk-maschke
1. İki kez: $\rho(g)$, $W$'yi $W$'nin içine götürür, dolayısıyla $\bar{\pi}$'nin görüntüsü $W$'nin içindedir; ayrıca $\rho(g)^{-1}w \in W$ olur, dolayısıyla $\pi$ onu sabit bırakır ve $\bar{\pi}w = w$ olur.
2. Evet, çünkü $2 \nmid 3$. Tümleyen $x_1 + x_2 + x_3 = 0$ düzlemidir. Kaydırma altında değişmezdir ve $\mathbb{F}_2$'de $1 + 1 + 1 = 1$ olduğundan $(1, 1, 1)$'i içermez.
3. $\mathbb{F}_3$'te $6 = 0$ olduğundan $N^2 = 6N = 0$'dır. Bütün $h$ için $hN = N$ olduğundan $kN$ doğrusu aşikâr temsildir.
:::

::: answer chk:msk-averaging
1. $\rho(e) = \frac{1}{6}\sum_g \operatorname{sgn}(g) = \frac{3 - 3}{6} = 0$, dolayısıyla $V^G = 0$ olur.
2. $6$ transpozisyon, $3$ çift transpozisyon, $8$ tane 3-devir ve $6$ tane 4-devir vardır, dolayısıyla yörünge sayısı $(12 + 6 \cdot 2)/24 = 1$'dir. Etki geçişlidir.
3. $\rho(e)$, bir alt temsil olan $V^G$ üzerine izdüşürür. $V^G = V$ ise her $g \in G$ birim dönüşüm olarak etki eder ve $V$ aşikâr temsildir. Demek ki $V^G = 0$ ve $\rho(e) = 0$ olur.
:::

::: answer chk:msk-unitary
1. $\rho(g)^*\rho(g) = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$, dolayısıyla $H = \begin{pmatrix} 1 & 1/2 \\ 1/2 & 3/2 \end{pmatrix}$ olur.
2. $\rho(g)^6 = I$ olduğundan altıncı birim kökleri: $j = 0, \dots, 5$ için $e^{2\pi ij/6}$.
3. Ortogonal bir matris normaldir, dolayısıyla $\mathbb{C}$ üzerinde köşegenleştirilebilirdir. Kaymanın tek özdeğeri $1$'dir ve kayma $I$ değildir, dolayısıyla köşegenleştirilebilir değildir. Ayrıca uzunlukları değiştirir: $Ae_2 = (1, 1)$.
:::

::: answer chk:msk-isotypic
1. $V \oplus V$'nin katlılığı $2$ olan tek bir izotipik bileşeni vardır, dolayısıyla $\operatorname{End}_G(V \oplus V) \cong M_2(\mathbb{C})$'nin boyutu $4$'tür.
2. $\dim\operatorname{End}_G(\mathbb{C}^3) = 2 = 1 + 1$, dolayısıyla $\mathbb{C}^3$ denk olmayan iki indirgenemez temsilin toplamıdır: aşikâr doğru ve $V_0$.
3. $2$'yi karelerin toplamı olarak yazmanın tek yolu $2 = 1^2 + 1^2$'dir. Demek ki $V$, denk olmayan iki indirgenemez temsilin toplamıdır.
:::

::: answer chk:msk-group-algebra
1. $3$ derecesi kareler toplamına $9 > 6$ eklerdi.
2. Toplamın geri kalanı $8 - 4 = 4$'tür ve başka her derece en az $2$'dir. Demek ki derecesi $2$ olan bir temsil daha vardır.
3. $\hat{f}(\rho) = \rho(1) = I$.
:::

::: answer chk:msk-fields
1. Karakteristik polinomu olan $x^2 + 1$'in gerçek kökü yoktur, dolayısıyla $\mathbb{R}$ üzerinde indirgenemezdir. $\mathbb{C}$ üzerinde $i$ ve $-i$ özdeğerleri vardır ve iki doğruya ayrılır.
2. $s_3$, $v_1$ ile $v_2$'nin yerlerini değiştirir, dolayısıyla $a = b$ ise $av_1 + bv_2$ sabit kalır: bunlar $v_1 + v_2$'nin katlarıdır.
3. Evet, çünkü $\mathbb{F}_3$'te $-1 = 2 \neq 1$.
:::

## Alıştırmalar

::: solution exr:msk-swap-average
1. $(x, y) = a(1, 1) + b(1, 2)$ yazın. O zaman $b = y - x$ ve $a = 2x - y$, dolayısıyla $\pi(x, y) = (2x - y)(1, 1)$ olur.
2. $s$, $(1, 1)$'i sabit bıraktığından $s\pi s(x, y) = (2y - x)(1, 1)$ olur. Demek ki $\bar{\pi}(x, y) = \tfrac{1}{2}(x + y)(1, 1)$'dir; bu, @sec:msk-opening kısmındakiyle aynı dönüşümdür. Çekirdeği $x + y = 0$, yani $(1, -1)$'in gerdiği doğrudur.
:::

::: solution exr:msk-nilpotent-f3
$gN = g + g^2 + g^3 = N$ ve $N^2 = (1 + g + g^2)N = 3N = 0$ olur. Demek ki $kN$, etkinin aşikâr olduğu bir alt temsildir. $L$ değişmez olmak üzere $k[C_3] = kN \oplus L$ ise $L$ bir sol idealdir. $1 = cN + l$ yazın ve $N$ ile çarpın: $N = cN^2 + Nl = Nl \in L$. Bu, @prop:msk-converse önermesindeki gibi, $kN \cap L = 0$ ile çelişir.
:::

::: solution exr:msk-regular-invariants
Bütün $h$ için $hv = v$ olan $v = \sum_x a_x x$ alın. $hv$'de $hx$'in katsayısı $a_x$'tir, dolayısıyla bütün $h$ ve $x$ için $a_{hx} = a_x$ olur. $G$ kendi üzerinde geçişli olduğundan bütün $a_x$'ler eşittir ve $v = aN$ olur. Tersine, $hN = N$ olur. Bu, bölme kullanmaz, dolayısıyla her karakteristikte geçerlidir. $\operatorname{char} k \nmid |G|$ iken $\rho(e)1 = e = N/|G|$ olur.
:::

::: solution exr:msk-square-vertices
Köşeleri karenin çevresinde $1, 2, 3, 4$ diye numaralayın. Birim eleman $4$ köşeyi sabit bırakır. $90^\circ$, $180^\circ$ ve $270^\circ$'lik dönmeler hiçbir köşeyi sabit bırakmaz. Köşegenlere göre iki yansımanın her biri $2$ köşeyi sabit bırakır, karşılıklı kenarların orta noktalarından geçen doğrulara göre iki yansıma ise hiçbirini sabit bırakmaz. Demek ki köşeler üzerinde $(4 + 2 + 2)/8 = 1$, sıralı ikililer üzerinde $(16 + 4 + 4)/8 = 3$ yörünge vardır. @sec:msk-isotypic kısmına göre $\dim\operatorname{End}_G(\mathbb{C}^4) = 3 = 1 + 1 + 1$, dolayısıyla $\mathbb{C}^4$, her biri bir kez geçen ve hiçbir ikisi denk olmayan üç indirgenemez temsilin toplamıdır.
:::

::: solution exr:msk-converse-augmentation
$\varepsilon(ha) = \varepsilon(a)$ olduğundan $I$, boyutu $|G| - 1$ olan bir alt temsildir. $L$ değişmez bir tümleyen, yani bir $l$'nin gerdiği doğru olsun. O zaman $l \notin I$ olduğundan $\varepsilon(l) \neq 0$ olur. $h \in G$ için bir $c_h \in k$ ile $hl = c_hl$ olur ve $\varepsilon(l) = \varepsilon(hl) = c_h\varepsilon(l)$ eşitliği $c_h = 1$ verir. Demek ki $l$ değişmezdir ve @exr:msk-regular-invariants alıştırmasına göre $l = aN$ olur. Ama $\varepsilon(N) = |G| = 0$, dolayısıyla $l \in I$ olur; bu bir çelişkidir. A6, @thm:ssm-equivalent gereğince $k[G]$ yarı basit değildir.
:::

::: solution exr:msk-invariants-dim
1. Her $v$, $P(v - Pv) = Pv - P^2v = 0$ olmak üzere $Pv + (v - Pv)$'dir. $v = Pw$ ve $Pv = 0$ ise $v = P^2w = Pv = 0$ olur. Demek ki $V = \operatorname{im} P \oplus \ker P$ olur. $\operatorname{im} P$'nin bir tabanını ve ardından $\ker P$'nin bir tabanını alın. Bu tabanda $P$ köşegendir ve köşegeninde $\operatorname{rank} P$ tane bir vardır, dolayısıyla $k$'de $\operatorname{tr} P = \operatorname{rank} P$ olur.
2. @prop:msk-diagonalizable gereğince $\rho(g)$'nin özdeğerleri $|\lambda_j| = 1$ olan $\lambda_j$'lerdir ve $\rho(g^{-1})$'in özdeğerleri $\lambda_j^{-1} = \bar{\lambda}_j$'dir. Demek ki $\operatorname{tr}\rho(g^{-1}) = \overline{\operatorname{tr}\rho(g)}$ olur. @eq:msk-hom-dim eşitliğinden $\dim\operatorname{Hom}_G(W, V)$, $\dim\operatorname{Hom}_G(V, W)$'nin karmaşık eşleniğidir. İkisi de tam sayıdır, dolayısıyla eşittirler.
:::

::: solution exr:msk-diagonalizable
@sec:msk-unitary kısmına göre $U = \rho(g)$'nin üniter olduğu bir taban vardır. O zaman $U^*U = I = UU^*$, dolayısıyla $U$ normaldir ve karmaşık spektral teorem (A2, @thm:spec-complex) özvektörlerden oluşan ortonormal bir taban verir. $U^n = I$ eşitliğinden her özdeğer için $\lambda^n = 1$ olur. $\mathbb{F}_2$ üzerinde kayma $A^2 = I$ eşitliğini sağlar, ama tek özdeğeri $1$'dir ve $I$ değildir, dolayısıyla köşegenleştirilebilir değildir. $\mathbb{R}$ üzerinde $120^\circ$'lik dönme $r^3 = I$ eşitliğini sağlar, ama gerçek özdeğeri yoktur.
:::

::: solution exr:msk-unitary-subgroup
$G$, $\mathbb{C}^n$ üzerinde kendi matrisleriyle etki eder. @thm:msk-invariant-inner-product gereğince $H = \frac{1}{|G|}\sum_{g} g^*g$ pozitif tanımlıdır ve $g^*Hg = H$ olur. @alg:msk-unitarize algoritmasındaki gibi $H = LL^*$ ve $P = L^*$ yazın. O zaman $(PgP^{-1})^*(PgP^{-1}) = P^{-*}g^*HgP^{-1} = P^{-*}HP^{-1} = I$ olur. $\mathbb{R}$ üzerinde $H = \frac{1}{|G|}\sum_g g^{\mathsf{T}}g$'yi, A1, @thm:cholesky teoremindeki gerçek Cholesky çarpanını ve eşlenik devriklerin yerine devrikleri alın. O zaman $PgP^{-1} \in O(n)$ olur.
:::

::: solution exr:msk-integers
1. $\rho(m)\rho(n) = \begin{pmatrix} 1 & m + n \\ 0 & 1 \end{pmatrix} = \rho(m + n)$ ve $\rho(0) = I$ olur. Değişmez bir doğru, $\rho(1)$'in bir özvektör doğrusudur; $\rho(1)$'in tek özdeğeri $1$'dir ve özuzayı $e_1$'in gerdiği doğrudur. Demek ki tek değişmez doğru bu doğrudur.
2. $e_1$'in gerdiği doğrunun bir tümleyeni ikinci bir değişmez doğru olurdu, dolayısıyla tümleyen yoktur. Değişmez bir iç çarpım, @cor:msk-unitary-complement sonucundaki gibi, ortogonal tümleyeni değişmez yapardı. Ayrıca $\lVert\rho(n)e_2\rVert$ sabit olurdu, ama $\rho(n)e_2 = (n, 1)$ sınırsızdır.
3. İlk adım: sonsuz $\mathbb{Z}$ grubu üzerinden bir $\frac{1}{|G|}\sum_g$ ortalaması yoktur ve $\sum_n \rho(n)\pi\rho(n)^{-1}$ toplamı yakınsamaz.
:::

::: solution exr:msk-c2-reps
1. $e_+ + e_- = 1$, $e_+e_- = \tfrac{1}{4}(1 - g^2) = 0$ ve $e_{\pm}^2 = \tfrac{1}{4}(1 \pm 2g + g^2) = \tfrac{1}{2}(1 \pm g) = e_{\pm}$.
2. $V_{\pm} = e_{\pm}V$ alın. O zaman $v = e_+v + e_-v$ olur ve $ge_{\pm} = \pm e_{\pm}$ olduğundan $g$, $V_{\pm}$ üzerinde $\pm 1$ olarak etki eder. $v \in V_+ \cap V_-$ ise $v = e_+v$ ve $v = e_-v$, dolayısıyla $v = e_+e_-v = 0$ olur.
3. $a + bg \mapsto (a + b, a - b)$ dönüşümü, aşikâr temsil ile işaret temsilinin çarpımıdır, dolayısıyla bir cebir homomorfizmasıdır. Birebir örtendir ve tersi $(c, d) \mapsto \tfrac{c + d}{2} + \tfrac{c - d}{2}g$'dir.
:::

::: solution exr:msk-s4-complement
`examples/A8/maschke/maschke_test.go` içindeki `TestS4ProjectionAverage` testi bunu yapar. $24$ matrisi `PermMat` ile kurar, $\pi$'nin son sütununu $(1, 1, 1, 1)$ yapar ve `Conjugate` fonksiyonunu çağırır. Çıktının bütün elemanları $1/4$'tür, dolayısıyla $\bar{\pi}(x) = \frac{x_1 + x_2 + x_3 + x_4}{4}(1, 1, 1, 1)$ olur. `Kernel`, toplamı $0$ olan üç vektör, yani $V_0$'ın bir tabanını döndürür. Elle: $\rho(g)\pi\rho(g)^{-1}x = x_{g(4)}(1, 1, 1, 1)$ olur ve $g(4)$ her değeri $6$ kez alır.
:::

::: solution exr:msk-lean
```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [Finite G] [NeZero (Nat.card G : k)]
    [AddCommGroup V] [Module (MonoidAlgebra k G) V] (p : Submodule (MonoidAlgebra k G) V) :
    ∃ q : Submodule (MonoidAlgebra k G) V, IsCompl p q := by
  exact MonoidAlgebra.Submodule.exists_isCompl p
```
`IsCompl p q`, $p \cap q = 0$ ve $p + q = V$ olduğunu, dolayısıyla $q$'nun değişmez bir tümleyen olduğunu söyler. Mathlib teoremi, @thm:msk-maschke teoremindeki gibi, bir izdüşümün ortalamasını alarak ispatlar ve `IsSemisimpleModule (MonoidAlgebra k G) V` örneğini (instance) verir.
:::

::: solution exr:msk-regular-wedderburn
$A = M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C}) \cong \mathbb{C}[G]$ olsun. Soldan çarpma bir matrisin her sütunu üzerinde ayrı ayrı etki eder, dolayısıyla $M_n(\mathbb{C})$, her biri $\mathbb{C}^n$'nin bir kopyası olan $n$ sütununun toplamıdır. $S_i = \mathbb{C}^{n_i}$ olsun; $A$ onun üzerinde $i$. çarpanı yoluyla etki etsin. $v \neq 0$ ve herhangi bir $w$ için $Xv = w$ olan bir $X$ matrisi vardır, dolayısıyla $S_i$ indirgenemezdir. $i$. çarpanın $\varepsilon_i$ birim elemanı $S_i$ üzerinde $1$, $j \neq i$ için $S_j$ üzerinde $0$ olarak etki eder, dolayısıyla $S_i$'lerin hiçbir ikisi denk değildir. $W$ indirgenemez ve $w \neq 0$ ise $a \mapsto aw$, $A = \bigoplus_i S_i^{n_i}$'yi $W$ üzerine götürür. Bir $S_i$ üzerinde sıfırdan farklıdır ve Schur lemması gereğince $W \cong S_i$ olur. Demek ki $\mathbb{C}[G] \cong \bigoplus_i S_i^{\dim S_i}$ olur.
:::

::: solution exr:msk-maschke-hom
1. $G$, $\operatorname{Hom}(V, W)$ üzerinde $g \cdot f = \rho(g)f\rho(g)^{-1}$ ile, $\operatorname{End}(W)$ üzerinde de aynı yolla etki etsin. $\rho(g)^{-1}$, $W$'yi $W$'nin içine götürdüğünden $(g \cdot f)|_W = g \cdot (f|_W)$ olur. Her $h \in \operatorname{End}(W)$, $hq$'nun kısıtlamasıdır, dolayısıyla kısıtlama örtendir.
2. $\bar{q} = \frac{1}{|G|}\sum_g g \cdot q$ olsun. Değişmezdir, dolayısıyla @thm:rgal-hom-invariants gereğince bir örgüleyen dönüşümdür. $\mathrm{id}_W$ değişmez olduğundan kısıtlaması $\frac{1}{|G|}\sum_g g \cdot \mathrm{id}_W = \mathrm{id}_W$'dir. $\pi = q$, $V$'ye giden bir dönüşüm olarak görülürse @eq:msk-average-projection eşitliğindeki $\bar{\pi}$, $\bar{q}$ ile ardından $W$'nin içermesidir. Demek ki $\ker\bar{q}$ değişmez bir tümleyendir.
:::

::: solution exr:msk-multiplicity
1. $V = \bigoplus_i W_i^{m_i}$ ve $V' = \bigoplus_j W_j^{m'_j}$ yazın. O zaman $\operatorname{Hom}_G(V, V')$, $\operatorname{Hom}_G(W_i, W_j)$'nin $m_im'_j$ kopyasının toplamıdır; A6, @thm:ssm-schur ve @prop:ssm-schur-closed gereğince bunun boyutu $i = j$ iken $1$, değilse $0$'dır. Demek ki boyut $\sum_i m_im'_i$'dir.
2. @prop:msk-multiplicity-hom gereğince koşul, bütün $i$ için $m_i = m'_i$ olduğunu söyler. O zaman $V \cong \bigoplus_i W_i^{m_i} \cong V'$ olur. Karşıtı açıktır.
3. @thm:msk-regular gereğince $m_i = \dim W_i$, dolayısıyla $\dim\operatorname{End}_G(\mathbb{C}[G]) = \sum_i (\dim W_i)^2 = |G|$ olur.
:::

::: solution exr:msk-quadrics
$x_1^2, x_2^2, x_3^2, x_1x_2, x_1x_3, x_2x_3$ tabanını kullanın. Birim elemanın izi $6$'dır. $(1\ 2)$ gibi bir transpozisyon $x_3^2$ ve $x_1x_2$'yi sabit bırakır ve öteki dördünün yerlerini ikişer ikişer değiştirir, dolayısıyla izi $2$'dir. Bir $3$-devir altısını da yerinden oynatır, izi $0$'dır. Düzlemin, büyüklükleri $1, 3, 2$ olan bu sınıflardaki izleri $2, 0, -1$'dir. @prop:msk-multiplicity-hom ve @eq:msk-hom-dim gereğince katlılıklar aşikâr temsil için $(6 + 3 \cdot 2)/6 = 2$, işaret temsili için $(6 - 3 \cdot 2)/6 = 0$ ve düzlem için $(6 \cdot 2)/6 = 2$'dir. Aşikâr bileşeni $x_1^2 + x_2^2 + x_3^2$ ve $x_1x_2 + x_1x_3 + x_2x_3$ gerer. Kareler de çarpımlar da $3$ nokta üzerinde birer permütasyon temsili oluşturur; dolayısıyla düzlem bileşeni, $\{\sum_i a_ix_i^2 : \sum_i a_i = 0\}$ ile $\{a_3x_1x_2 + a_2x_1x_3 + a_1x_2x_3 : \sum_i a_i = 0\}$'ın toplamıdır ve boyutu $4$'tür.
:::

::: solution exr:msk-maschke1899
1. $\rho(g)\rho(h)$'nin bloklarını çarpmak $A(gh) = A(g)A(h)$, $D(gh) = D(g)D(h)$ ve $B(gh) = A(g)B(h) + B(g)D(h)$ verir. $\det\rho(g) = \det A(g)\det D(g) \neq 0$ olduğundan $A(g)$ ve $D(g)$ blokları tersinirdir.
2. 1\. maddeye göre $A(g)B(h) = B(gh) - B(g)D(h)$ ve $D(h)^{-1} = D(gh)^{-1}D(g)$ olur. Demek ki
$$ A(g)X = \frac{1}{|G|}\sum_h B(gh)D(gh)^{-1}D(g) - B(g) = XD(g) - B(g) , $$
olur, çünkü $h$, $G$'yi tararken $gh$ de tarar.
3. $P^{-1} = \begin{pmatrix} I & X \\ 0 & I \end{pmatrix}$'dir ve 2\. maddeye göre $P\rho(g)P^{-1}$'in sağ üst bloğu $A(g)X + B(g) - XD(g) = 0$'dır. Böylece Maschke'nin sol alttaki sıfır bloğu ikinci bir sıfır bloğu zorunlu kılar.
:::

::: solution exr:msk-weyl-compact
1. $w = e^{i\varphi}$ ile $\theta \mapsto \theta + \varphi$ değişken değişikliği ve $2\pi$ periyodu $\int f(zw)\,dz = \int f(z)\,dz$ verir.
2. $\langle u, v \rangle_T = \int \langle \rho(z)u, \rho(z)v \rangle\,dz$ alın. İntegrali alınan fonksiyon süreklidir. Form Hermitseldir ve $v \neq 0$ için $\langle v, v \rangle_T > 0$ olur, çünkü pozitif sürekli bir fonksiyonun integralidir. 1\. maddeye göre değişmezdir. O zaman @cor:msk-unitary-complement sonucunun ispatı, ortogonal tümleyenlerin değişmez olduğunu gösterir ve boyut üzerinde tümevarım $\rho$'yu indirgenemez parçalara ayırır.
3. $T$ değişmeli olduğundan her $\rho(w)$ bütün $\rho(z)$'lerle değişmelidir, dolayısıyla indirgenemez bir $V$'nin bir örgüleyen dönüşümüdür. A6, @prop:ssm-schur-closed gereğince bir skalerdir. O zaman her doğru değişmezdir, dolayısıyla $\dim V = 1$ olur.
4. $\mathbb{Z}$'nin sonlu bir değişmez ortalaması yoktur: $\sum_n \langle \rho(n)u, \rho(n)v \rangle$ toplamı ıraksar, örneğin $\lVert\rho(n)e_2\rVert^2 = n^2 + 1$ olur. @exr:msk-integers alıştırmasına göre değişmez bir iç çarpım yoktur.
:::
