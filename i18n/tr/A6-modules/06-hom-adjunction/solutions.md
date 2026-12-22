---
title: Çözümler
source: content/A6-modules/06-hom-adjunction/solutions.md
source_hash: "218feaf2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hadj-hom
1. $\gcd(6, 9) = 3$, bu yüzden grup $\mathbb{Z}/3$'tür. Dönüşümleri $c = 0, 1, 2$ için $x \mapsto 3cx$ dönüşümleridir, yani $0$, $x \mapsto 3x$ ve $x \mapsto 6x$.
2. @prop:hadj-sums-products önermesinin 1. maddesi ve @ex:hadj-cyclic gereğince grup $\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z}) \times \operatorname{Hom}(\mathbb{Z}, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/4 \oplus \mathbb{Q}/\mathbb{Z}$ olur.
3. $\mathbb{Q}/\mathbb{Z}$'nin her $y$ elemanı için bir $n \geq 1$ ile $ny = 0$ olur. O zaman $\mathbb{Z}$'de $nf(y) = 0$ olur, bu yüzden $f(y) = 0$.
4. @eq:hadj-hom-groups eşitliğinden EBOB'lar $3, 3, 3, 9$ çıkar, bu yüzden mertebe $3 \cdot 3 \cdot 3 \cdot 9 = 243$ olur.
:::

::: answer chk:hadj-left-exact
1. $\operatorname{Hom}(\mathbb{Z}/3, \mathbb{Z}) = 0$ ve $\operatorname{Hom}(\mathbb{Z}/3, \mathbb{Z}/3) \cong \mathbb{Z}/3$. Sonuç $0 \to 0 \to 0 \to \mathbb{Z}/3 \to 0$ olur. Tamlık $\mathbb{Z}/3$'te bozulur, çünkü $0 \to \mathbb{Z}/3$ dönüşümü örten değildir.
2. $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}) = 0$ ve $\operatorname{Hom}(\mathbb{Z}, \mathbb{Q}) \cong \mathbb{Q}$. Sonuç $0 \to 0 \to \mathbb{Q} \xrightarrow{2} \mathbb{Q}$ olur ve 2 ile çarpma birebir ve örtendir. Yani dizi, sonunda $\to 0$ olsa bile tamdır. Bölüm 7 bunu açıklar: $\mathbb{Q}$ injektiftir.
3. $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$, ama $x \mapsto 2x$ sıfırdan farklı bir $\mathbb{Z}/2 \to \mathbb{Z}/4$ dönüşümüdür.
:::

::: answer chk:hadj-dual
1. @ex:hadj-duals gereğince rank $2$'dir ve çekirdek, @prop:hadj-double-dual önermesinin 3. maddesi gereğince burulma kısmı $\mathbb{Z}/5$'tir.
2. $\varphi(e_1) = 2$ ve $\varphi(e_2) = 3$ olduğundan $\varphi = 2e_1^* + 3e_2^*$.
3. @prop:hadj-cyclic-hom önermesinin 1. maddesini $I = (2)$ ile uygularsak $(\mathbb{Z}/2)^*$, $\mathbb{Z}/4$'ün $2$ ile sıfırlanan elemanlarının kümesidir, yani $\{0, 2\} \cong \mathbb{Z}/2$.
4. Matris $(x, y)$ çiftini $(x + 2y)e_1$'e gönderir. Yani bu matris $\theta\bigl((e_1^* + 2e_2^*) \otimes e_1\bigr)$'dir.
:::

::: answer chk:hadj-adjunction
1. $\gcd(6, 10, 4) = 2$, bu yüzden grup $\mathbb{Z}/2$'dir.
2. $\Phi(\beta)(e_1)$ dönüşümü $x \mapsto -x_2$, $\Phi(\beta)(e_2)$ dönüşümü $x \mapsto x_1$'dir. Yani $\Phi(\beta)(e_1) = -e_2^*$ ve $\Phi(\beta)(e_2) = e_1^*$ olur ve matris $\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$'dir. Bu, $\beta(x, y) = x^{\mathsf T} B y$ için $B$'dir.
3. $R = S = \mathbb{Z}$ için @thm:hadj-adjunction gereğince grup $\operatorname{Hom}(N, \operatorname{Hom}(\mathbb{Z}/n, P))$ olur. @prop:hadj-cyclic-hom önermesinin 1. maddesi gereğince $\operatorname{Hom}(\mathbb{Z}/n, P) \cong P[n]$.
:::

::: answer chk:hadj-scalars
1. @thm:hadj-scalars gereğince grup $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Q}) \cong \mathbb{Q}^2 \oplus 0$ olur, boyutu $2$'dir.
2. Temsilciler $e$ ve $g$'dir, bu yüzden $x_0 = e \otimes 1$ ve $x_1 = g \otimes 1$ bir tabandır. O zaman $gx_0 = x_1$ ve $gx_1 = g^2 \otimes 1 = e \otimes g^2 \cdot 1 = x_0$. Yani $g$ iki taban vektörünü değiş tokuş eder.
3. Bu, $\dim \operatorname{Hom}_{k[H]}(k, k^3)$ değeridir, yani $(1\,2)$ ile sabit kalan vektörlerin boyutudur. Bu vektörler $(a, a, c)$ biçimindedir, bu yüzden boyut $2$'dir.
:::

::: answer chk:hadj-commuting
1. Değişmez çarpanlar $x - 3$, $(x - 2)(x - 3)$ ve $(x - 2)(x - 3)$'tür, bu yüzden @eq:hadj-commutant eşitliği $5 \cdot 1 + 3 \cdot 2 + 1 \cdot 2 = 13$ verir. Doğrudan bakarsak, $X$ matrisi ancak ve ancak iki özuzayı koruyorsa bu matrisle değişmelidir. Bu durumda $X$, boyutları $2$ ve $3$ olan bloklardan oluşan bir blok köşegen matristir: $4 + 9 = 13$.
2. $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix} = aI + bN$ matrisleri.
3. Değişmez çarpanlar $x^2$ ve $x - \lambda$'dır. EBOB ancak ve ancak $\lambda \neq 0$ ise $1$ olur.
:::

::: answer chk:hadj-functors
1. @prop:hadj-left-adjoint önermesinin 4. maddesini $(S, R)$-çift modül $M = S$ için uygulayın.
2. İspat, $v$'yi bulmak için $P = X$ iken $u^*$'ın örten olduğunu, $P = Y$ iken $u^*$'ın birebir olduğunu kullanır.
3. $\mathbb{Z}/4 \xrightarrow{6} \mathbb{Z}/4 \to \mathbb{Z}/4 \otimes \mathbb{Z}/6 \to 0$ dizisi tamdır ve $\mathbb{Z}/4 \otimes \mathbb{Z} \cong \mathbb{Z}/4$. 6 ile çarpmanın görüntüsü $\{0, 2\}$'dir, bu yüzden $\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/2$.
:::

## Alıştırmalar

::: solution exr:hadj-z6-z4
1. $\gcd(6, 4) = 2$ ve dönüşümler $x \mapsto 2cx$ dönüşümleridir: sıfır dönüşümü ve $x \mapsto 2x$.
2. Mertebe $\gcd(12, 18) = 6$'dır ve $x \mapsto 3x$ grubu üretir.
3. $1 \mapsto \tfrac16$ olan dönüşüm (@ex:hadj-cyclic).
:::

::: solution exr:hadj-q-q
1. $n \geq 1$ için $nf(\tfrac mn) = f(m) = mf(1)$, bu yüzden $f(\tfrac mn) = \tfrac mn f(1)$. $x \mapsto qx$ ve $x \mapsto q'x$ dönüşümlerinin toplamı $x \mapsto (q + q')x$, bileşkesi $x \mapsto qq'x$ dönüşümüdür.
2. $f: \mathbb{Z}/n \to \mathbb{Q}$ ise $nf(y) = f(ny) = 0$, bu yüzden $f(y) = 0$. $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ bölüm dönüşümü $0$ değildir.
:::

::: solution exr:hadj-dual-z3
1. $(x, y, t) \mapsto x$ ve $(x, y, t) \mapsto y$ formları $A^* \cong \mathbb{Z}^2$'nin bir tabanıdır (@ex:hadj-duals). @prop:hadj-sums-products ve @ex:hadj-cyclic gereğince $\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z}) \cong (\mathbb{Q}/\mathbb{Z})^2 \oplus \mathbb{Z}/3$. $\mathbb{Z}/3$'ü yalnızca bu ikinci grup görür.
2. @prop:hadj-sums-products gereğince $\operatorname{Hom}(A, \mathbb{Z}/3) \cong (\mathbb{Z}/3)^2 \oplus \mathbb{Z}/3$ grubunun mertebesi $27$, $\operatorname{Hom}(A, \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2 \oplus 0$ grubunun mertebesi $4$'tür.
:::

::: solution exr:hadj-end-zn
1. @prop:hadj-sums-products önermesinin 3. maddesi gereğince bir endomorfizma, $\mathbb{Z}/n \to \mathbb{Z}/n$ dönüşümlerinden oluşan bir $2 \times 2$ matristir ve bileşke matris çarpımıdır. Böyle her dönüşüm bir $c \in \mathbb{Z}/n$ için $x \mapsto cx$ biçimindedir ve $x \mapsto cx$ ile $x \mapsto c'x$ dönüşümlerinin bileşkesi $x \mapsto cc'x$ olur.
2. Otomorfizmalar $M_2(\mathbb{Z}/n)$'nin tersinir elemanlarıdır. $\mathbb{F}_2$ üzerinde $6$ tersinir matris vardır. $\mathbb{Z}/4$ üzerinde bir matris ancak ve ancak determinantı tek sayı ise, yani $2$ modülündeki indirgemesi tersinir ise tersinirdir. $\mathbb{F}_2$ üzerindeki $6$ matrisin her birinin $2^4$ kaldırması vardır, bu yüzden $96$ otomorfizma vardır.
:::

::: solution exr:hadj-diag-112
1. $d_1 = x - 1$ ve $d_2 = (x - 1)(x - 2)$ olur ve @eq:hadj-commutant eşitliği $3 \cdot 1 + 1 \cdot 2 = 5$ verir.
2. $X$, ancak ve ancak $\langle e_1, e_2 \rangle$ ve $\langle e_3 \rangle$ özuzaylarını koruyorsa $XA = AX$ olur. Yani $X$ bir blok köşegen matristir; herhangi bir $2 \times 2$ blok ve herhangi bir $1 \times 1$ blok içerir: $4 + 1 = 5$.
3. $p(A) = \operatorname{diag}(p(1), p(1), p(2))$. Bunlar, $2 \times 2$ bloğu skaler olan $X$ matrisleridir; bu uzayın boyutu $2 = \deg d_2$'dir.
:::

::: solution exr:hadj-nilpotent
1. Değişmez çarpanlar $x^{p_s} \mid \dots \mid x^{p_1}$'dir ve $\gcd(x^a, x^b) = x^{\min(a, b)}$. @thm:hadj-commuting-dimension teoremini uygulayın.
2. $\min(p_i, p_j)$, $l \leq p_i$ ve $l \leq p_j$ olan $l \geq 1$ sayılarının adedidir. Önce $i$ ve $j$ üzerinden toplarsak $\sum_l q_l^2$ elde ederiz.
3. $\min(p_i, p_j)$ tablosunun satırları $3, 2, 1$; $2, 2, 1$; $1, 1, 1$'dir ve toplam $14$'tür. Ayrıca $q = (3, 2, 1)$ ve $9 + 4 + 1 = 14$.
:::

::: solution exr:hadj-compute
1. Minimal polinomun kökleri arasında $\chi_A$'nın her kökü vardır (@cor:canf-char-min). $6$ farklı kökle derecesi $6$ olur, bu yüzden $s = 1$ ve @eq:hadj-commutant eşitliği $6$ verir. Rastgele tam sayı matrislerinde iki fonksiyon örtüşür; `TestExercises` testi, $\chi_A$ polinomunun katlı kökü olmayan her matris için $6$ bulur.
2. Her $P$ için $10$ çıkar, çünkü $X \mapsto PXP^{-1}$, $J$ ile değişmeli olan matrislerin uzayını $A$ ile değişmeli olanlarınkinin üzerine gönderir. Her özdeğer için bloklar $(2, 1)$'dir ve @fig:hadj-commuting içindeki gibi $5$ çıkar.
3. $d_1 = (x - 1)(x - 2)$, $d_2 = (x - 1)^2(x - 2)^2$ ve $e_1 = e_2 = e_3 = (x - 1)(x - 2)$. $6$ EBOB'un her birinin derecesi $2$'dir, bu yüzden boyut $12$'dir.
:::

::: solution exr:hadj-lean
İlk ifade, $\sigma$ yerine $R$'nin birim dönüşümü alınmış `TensorProduct.lift.equiv`'dir. İkincisi `TensorProduct.lift.equiv_apply`'dir ve `rfl` ile de geçerlidir.

```lean
open scoped TensorProduct

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] :
    (M →ₗ[R] N →ₗ[R] P) ≃ₗ[R] (M ⊗[R] N →ₗ[R] P) :=
  TensorProduct.lift.equiv (RingHom.id R) M N P

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] (f : M →ₗ[R] N →ₗ[R] P) (m : M) (n : N) :
    TensorProduct.lift.equiv (RingHom.id R) M N P f (m ⊗ₜ n) = f m n :=
  TensorProduct.lift.equiv_apply (RingHom.id R) M N P f m n
```
:::

::: solution exr:hadj-finite-rank
1. $t \in V^* \otimes W$ elemanını $\sum_i \varphi_i \otimes w_i$ olarak yazın. Her $w_i$'yi $w_i$'lerin gerdiği uzayın bir tabanında ifade edin ve terimleri toplayın. O zaman $w_1, \dots, w_r$ doğrusal bağımsız olmak üzere $t = \sum_{i=1}^r \varphi_i \otimes w_i$ olur. $\theta(t) = 0$ ise her $v$ için $\sum_i \varphi_i(v) w_i = 0$ olur, bu yüzden her $\varphi_i = 0$ ve $t = 0$. $\theta(t)$'nin görüntüsü $w_i$'lerin gerdiği uzayda yer alır, bu yüzden $\theta(t)$'nin rankı sonludur. Tersine, $f$'nin görüntüsünün tabanı $w_1, \dots, w_r$ olsun. $f(v) = \sum_i \varphi_i(v) w_i$ yazın. $\varphi_i$ koordinatları doğrusaldır, bu yüzden $f = \theta\bigl(\sum_i \varphi_i \otimes w_i\bigr)$.
2. $V$ ya da $W$ sonlu boyutluysa her $V \to W$ dönüşümünün rankı sonludur. İkisi de sonsuz boyutluysa, $V$'nin bir tabanından sonsuz sayıda $v_1, v_2, \dots$ vektörü ve $W$'de doğrusal bağımsız $w_1, w_2, \dots$ vektörleri alın. $v_i \mapsto w_i$ olan ve öbür taban vektörlerinde $0$ olan dönüşümün rankı sonsuzdur.
:::

::: solution exr:hadj-right-adjunction
1. $gr$ dönüşümü $S$-doğrusaldır, çünkü $(gr)(ns) = g(rns) = g(rn)s$. Ayrıca $((gr)r')(n) = (gr)(r'n) = g(rr'n) = (g(rr'))(n)$. Toplamla ilgili kurallar da aynı biçimde kontrol edilir.
2. @thm:hadj-adjunction ispatındaki gibi, yalnızca iki taraf yer değiştirmiş olarak. $n \mapsto f(m \otimes n)$ dönüşümü $S$-doğrusaldır ve $f(mr \otimes n) = f(m \otimes rn)$ eşitliği $m \mapsto f(m \otimes -)$ dönüşümünün $R$-doğrusal olduğunu söyler. Tersine, $g$ için $\beta(m, n) = g(m)(n)$ dönüşümü dengelidir, çünkü $g(mr)(n) = (g(m)r)(n) = g(m)(rn)$. Böylece @thm:tnsm-universal toplamsal bir dönüşüm verir ve $g(m)(ns) = g(m)(n)s$ olduğundan bu dönüşüm $S$-doğrusaldır. İki dönüşüm birbirinin tersidir.
3. $u: M' \to M$ ve $v: P \to P'$ için 2. maddedeki izomorfizma, @thm:hadj-adjunction teoreminin 3. maddesindeki gibi $v f (u \otimes 1)$'i $v_* \Phi(f) u$'ya götürür. Şimdi @prop:hadj-left-adjoint önermesinin 3. ve 4. maddelerinin ispatlarını sağ modüllerle tekrarlayın.
:::

::: solution exr:hadj-pontryagin
1. $A \cong \bigoplus_i \mathbb{Z}/n_i$ yazın (@cor:snf-abelian-groups). @prop:hadj-sums-products ve @ex:hadj-cyclic gereğince $\widehat{A} \cong \bigoplus_i \operatorname{Hom}(\mathbb{Z}/n_i, \mathbb{Q}/\mathbb{Z}) \cong \bigoplus_i \mathbb{Z}/n_i$.
2. Bu biçimde $a = (a_i)$ ve bir $a_j \neq 0$ olsun, diyelim $0 < a_j < n_j$. $\chi(x) = x_j/n_j$ olsun. O zaman $\mathbb{Q}/\mathbb{Z}$'de $\chi(a) = a_j/n_j \neq 0$.
3. $\mathrm{ev}$ toplamsaldır. $\mathrm{ev}(a) = 0$ ise her $\chi$ için $\chi(a) = 0$ olur, bu yüzden 2. madde gereğince $a = 0$. 1. maddeyi iki kez uygularsak $\widehat{\widehat{A}}$'nın mertebesi $A$'nınkiyle aynıdır, bu yüzden $\mathrm{ev}$ örtendir. Son olarak $\mathrm{ev}_A(a)(\widehat{f}(\chi)) = \chi(f(a)) = \mathrm{ev}_B(f(a))(\chi)$.
:::

::: solution exr:hadj-frobenius1910
1. @eq:hadj-commutant gereğince boyut $n + \sum_i 2(s - i) \deg d_i$'dir. Her $d_i$'nin derecesi en az $1$'dir, bu yüzden toplam ancak ve ancak $s = 1$ ise $0$ olur.
2. @thm:canf-jordan gereğince $A$, $J_{p_i(\lambda)}(\lambda)$ bloklarının direkt toplamına benzerdir ve benzer matrislerle değişmeli olan matrislerin uzaylarının boyutu aynıdır. $J_e(\lambda)$ bloğunun tek değişmez çarpanı $(x - \lambda)^e$'dir, bu yüzden $V_A \cong \bigoplus_{\lambda, i} k[x]/\bigl((x - \lambda)^{p_i(\lambda)}\bigr)$. @prop:hadj-sums-products ve @prop:hadj-cyclic-hom gereğince boyut, toplam terimi çiftleri üzerinden $\deg \gcd\bigl((x - \lambda)^a, (x - \mu)^b\bigr)$ değerlerinin toplamıdır. Bu değer $\lambda \neq \mu$ için $0$, $\lambda = \mu$ için $\min(a, b)$'dir.
3. @thm:canf-rational gereğince $V_A = \bigoplus_i k[x]v_i$ ve $v_i$'nin sıfırlayanı $(d_i)$'dir. $A$ kendisiyle değişmeli olduğu için $Y$ de $A$ ile değişmelidir, yani $Y$, $k[x]$-doğrusaldır. $k[x]v_i$ toplam terimi üzerine izdüşüm $A$ ile değişmelidir, bu yüzden $Y$ her toplam terimini kendi içine gönderir. Böylece bir $p$ polinomu için $Yv_s = pv_s$. $d_i \mid d_s$ olduğundan, $\psi_i(qv_s) = qv_i$ olan ve öbür toplam terimlerinde $0$ olan $k[x]$-doğrusal bir $\psi_i$ dönüşümü vardır. Bu dönüşüm $A$ ile değişmelidir, bu yüzden $Yv_i = Y\psi_i(v_s) = \psi_i(pv_s) = pv_i$. Yani $k[x]$-doğrusal $Y$ ve $p(A)$ dönüşümleri $v_i$ üreteçlerinde örtüşür ve $Y = p(A)$.
:::

::: solution exr:hadj-kan1958
1. Kuralı $v = f: X \to P$ dönüşümüne ve $1_X$'e uygulayın: $\beta_P(f) = \beta_P(f 1_X) = f\beta_X(1_X) = fu$. Böylece $\beta_P = u^*$ her $P$ için birebir ve örtendir ve @prop:hadj-left-adjoint önermesinin 2. maddesi gereğince $u$ bir izomorfizmadır.
2. $\beta_P = \Phi^{-1}\alpha_P: \operatorname{Hom}_S(T, P) \to \operatorname{Hom}_S(M \otimes_R N, P)$ olsun. @thm:hadj-adjunction teoreminin 3. maddesini $u = 1$ ile uygularsak $\Phi(vf) = v_*\Phi(f)$ olur, bu yüzden $\Phi^{-1}(v_*g) = v\Phi^{-1}(g)$. O zaman $\beta_{P'}(vf) = \Phi^{-1}(v_*\alpha_P(f)) = v\beta_P(f)$ olur ve 1. madde bir $M \otimes_R N \to T$ izomorfizması verir.
:::
