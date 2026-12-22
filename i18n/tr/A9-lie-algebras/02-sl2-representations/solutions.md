---
title: "Çözümler"
source: content/A9-lie-algebras/02-sl2-representations/solutions.md
source_hash: "383a73ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sltw-opening
1. $m = 5$ ve $i = 1$ ile @eq:sltw-on-monomials gereğince $e(x^4y) = x^5$, $h(x^4y) = 3x^4y$ ve $f(x^4y) = 4x^3y^2$'dir.
2. Yalnızca $x^3$'ün katlarını. $x^2y$, $xy^2$, $y^3$'ün görüntüleri $x^3$, $2x^2y$, $3xy^2$'dir ve bunlar doğrusal bağımsızdır.
3. Hayır. Sabitler bir alt modül gerer, derecesi $1$ olan polinomlar da öyle.
:::

::: answer chk:sltw-weights
1. $f^3v$'nin ağırlığı $5 - 6 = -1$'dir. $e^2fv$'nin ağırlığı $5 - 2 + 4 = 7$'dir.
2. Hayır, çünkü $e(x^2y) = x^3 \ne 0$'dır. $e$ operatörü $x^3 + x^2$'yi sıfırlar, ama $h(x^3 + x^2) = 3x^3 + 2x^2$ onun bir katı değildir. Demek ki ilkel değildir.
3. @eq:sltw-ef-primitive gereğince $ef^4v = 4(3 - 4 + 1)f^3v = 0$'dır.
:::

::: answer chk:sltw-irreducible
1. $e$'nin satırları $(0, 1), (0, 0)$, $f$'nin satırları $(0, 0), (1, 0)$'dır. Bunlar @eq:lalg-efh matrisleridir.
2. Hayır. $V(m)$'nin ağırlıkları $m, m - 2, \dots, -m$'dir ve hepsinin paritesi aynıdır.
3. Boyut en az $7$'dir, çünkü bu vektör $V(6)$'nın bir kopyasını üretir.
:::

::: answer chk:sltw-weight-diagrams
1. $a_4 = 1$, $a_2 = 2 - 1 = 1$ ve $a_0 = 2 - 2 = 0$'dır. Modül $V(4) \oplus V(2)$'dir.
2. Hayır. Burada $n_1 = 2$ ve $n_{-1} = 1$'dir, ama @prop:sltw-symmetric gereğince $n_{-1} = n_1$'dir.
3. Üç. $0$ ağırlığı iki $V(4)$'te birer kez, $1$ ağırlığı $V(5)$'te bir kez bulunur, dolayısıyla $\dim V_0 + \dim V_1 = 2 + 1 = 3$'tür.
:::

::: answer chk:sltw-triples
1. $t = E_{11} - E_{33}$ için $[t, E_{13}] = (1 + 1)E_{13} = 2E_{13}$ ve $[t, E_{31}] = -2E_{31}$'dir. Ayrıca $[E_{13}, E_{31}] = E_{11} - E_{33} = t$'dir.
2. Hayır, çünkü $[2E_{12}, 2E_{21}] = 4(E_{11} - E_{22})$'dir. $(2E_{12}, E_{11} - E_{22}, \tfrac12 E_{21})$ üçlüsü bir sl2-üçlüsüdür.
3. Hayır. $L$ değişmeli ise $t = [x, y] = 0$, $2x = [t, x] = 0$ ve $2y = -[t, y] = 0$'dır. Ama üç elemanın hepsi birden $0$ değildir.
:::

::: answer chk:sltw-tensor
1. $V(4) \otimes V(1) = V(5) \oplus V(3)$'tür ve $5 \cdot 2 = 10 = 6 + 4$'tür.
2. Toplam terimlerinin sayısı $4$'tür: $V(10)$, $V(8)$, $V(6)$ ve $V(4)$. En küçüğü $V(4)$'tür.
3. $(V(2) \oplus V(0)) \otimes V(1) = V(3) \oplus V(1) \oplus V(1)$. Demek ki $V(3)$ bir kez, $V(1)$ iki kez bulunur.
:::

::: answer chk:sltw-casimir
1. $V(8)$ üzerinde $c = 8 \cdot 10/2 = 40$'tır. $c = 5$ için $m(m + 2) = 10$ gerekir. Ama $2 \cdot 4 = 8$ ve $3 \cdot 5 = 15$'tir, dolayısıyla böyle bir $m$ yoktur.
2. İz $3 \cdot 4 + 2 \cdot \tfrac32 = 15$'tir.
3. $f^mv = m!\, v_m$ olduğundan $f^mv \ne 0$ önermesinde ve sonda, $m + 1$'e böldüğümüz yerde.
:::

::: answer chk:sltw-limits
1. $f(x^5) = 5x^4y$'nin ve $e(y^5) = 5xy^4$'ün $5$ katsayısı. Ötekiler $1, 2, 3, 4$'tür ve $0$ değildir.
2. Evet, çünkü $-2$ bir $\ge 0$ tam sayısı değildir. $v_0$ üzerinde $c = 2fe + h + \tfrac12h^2$ gereğince skaler $-2 + 2 = 0$'dır.
3. $L_k$, $\mathbb{C}^3$ üzerinde $w \mapsto \mathbf{e}_k \times w$ olarak etki eder. $v = \mathbf{e}_1 + i\mathbf{e}_2$ vektörü için $e'v = v \times v = \mathbf{0}$ ve $h'v = 2i\, \mathbf{e}_3 \times v = 2i(\mathbf{e}_2 - i\mathbf{e}_1) = 2v$'dir. Demek ki bu, ağırlığı $2$ olan bir ilkel vektördür.
:::

::: answer chk:sltw-link-d2
1. Bölüntüler $\emptyset$; $(1)$; $(2)$ ve $(1, 1)$; $(2, 1)$; $(2, 2)$'dir. Demek ki $4, 2, 0, -2, -4$ ağırlıklarının katlılıkları $1, 1, 2, 1, 1$'dir ve $S^2V(2) = V(4) \oplus V(0)$'dır.
2. $ab$ ağırlığı. İlkel vektör $v_0^a$'dır.
3. $2 \times 4$ kutusunda $0, 1, 2, 3, 4$ büyüklüklerinin $1, 1, 2, 2, 3$ bölüntüsü vardır. Demek ki $S^2V(4) = V(8) \oplus V(4) \oplus V(0)$'dır ve boyutu $15 = 9 + 5 + 1$'dir.
:::

## Alıştırmalar

::: solution exr:sltw-v3-matrices
$\lambda = 3$ ile @eq:sltw-action gereğince $ev_1 = 3v_0$, $ev_2 = 2v_1$, $ev_3 = v_2$ ve $fv_0 = v_1$, $fv_1 = 2v_2$, $fv_2 = 3v_3$'tür. Demek ki
$$ e = \begin{bmatrix} 0 & 3 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 3 & 0 \end{bmatrix}, \qquad h = \operatorname{diag}(3, 1, -1, -3) . $$
Çarpımlar $ef = \operatorname{diag}(3 \cdot 1, 2 \cdot 2, 1 \cdot 3, 0) = \operatorname{diag}(3, 4, 3, 0)$ ve $fe = \operatorname{diag}(0, 3, 4, 3)$'tür. Fark $\operatorname{diag}(3, 1, -1, -3) = h$'dir.
:::

::: solution exr:sltw-weights-of-tensor
Çarpanların ağırlıkları $2, 0, -2$ ve $1, -1$'dir. Altı toplam $3, 1, 1, -1, -1, -3$'tür. Demek ki $n_3 = 1$ ve $n_1 = 2$'dir ve @eq:sltw-multiplicity, $a_3 = 1$ ve $a_1 = 1$ verir. Modül, boyutu $4 + 2 = 6$ olan $V(3) \oplus V(1)$'dir.
:::

::: solution exr:sltw-adjoint
$v_0 = e$ vektörü için $[h, e] = 2e$ ve $[e, e] = 0$'dır, dolayısıyla ağırlığı $2$ olan bir ilkel vektördür. O zaman $v_1 = [f, e] = -h$ ve $v_2 = \tfrac12[f, -h] = \tfrac12[h, f] = -f$'dir. @thm:sltw-classification gereğince bu üç vektör $\lambda = 2$ ile @eq:sltw-action formüllerine uyar ve $\mathfrak{sl}_2$'nin bir tabanını oluşturur. Demek ki $V(2)$'nin $x^2, 2xy, y^2$ standart tabanını $e, -h, -f$'ye gönderen doğrusal dönüşüm modüllerin bir izomorfizmasıdır. Kontrol için, @eq:sltw-action formüllerinin söylediği gibi $[e, v_1] = -[e, h] = 2e = 2v_0$ ve $[e, v_2] = -[e, f] = -h = v_1$'dir.
:::

::: solution exr:sltw-read-multiplicities
@eq:sltw-multiplicity gereğince $a_4 = 1$, $a_3 = 2$, $a_2 = 2 - 1 = 1$, $a_1 = 2 - 2 = 0$ ve $a_0 = 3 - 2 = 1$'dir. Modül $V(4) \oplus 2V(3) \oplus V(2) \oplus V(0)$'dır. Boyutu $5 + 8 + 3 + 1 = 17$'dir. Toplam terimlerinin sayısı $5 = n_0 + n_1$'dir.
:::

::: solution exr:sltw-commutation
1. Her ikisi de $k = 1$ için geçerlidir: $[h, e] = 2e$ ve $[f, e] = -h$. $k$ için geçerliyseler $[h, e^{k+1}] = [h, e^k]e + e^k[h, e] = 2ke^{k+1} + 2e^{k+1} = 2(k + 1)e^{k+1}$ olur. İkinci kural için $he = e(h + 2)$ eşitliğini kullanın:
$$ \begin{aligned} [f, e^{k+1}] &= [f, e^k]e + e^k[f, e] = -ke^{k-1}(h + k - 1)e - e^kh \\ &= -ke^k(h + k + 1) - e^kh = -(k + 1)e^k(h + k) . \end{aligned} $$
Bu, $k + 1$ için kuraldır.
2. @eq:sltw-ef-primitive gereğince $ef^kv = k(\lambda - k + 1)f^{k-1}v$'dir. $k$'nin yerinde $k - 1$ ile $e$'yi yeniden uygulayın ve böyle devam edin. $k$ adımdan sonra
$$ e^kf^kv = k!\, \lambda(\lambda - 1) \cdots (\lambda - k + 1)\, v . $$
Demek ki $s$, $k!\, \lambda(\lambda - 1) \cdots (\lambda - k + 1)$ çarpımıdır.
:::

::: solution exr:sltw-c-scalar
$\lambda = m$ ile @eq:sltw-action gereğince $efv_i = (i + 1)(m - i)v_i$, $fev_i = i(m - i + 1)v_i$ ve $h^2v_i = (m - 2i)^2v_i$'dir. Demek ki $cv_i = s_iv_i$'dir; burada
$$ \begin{aligned} s_i &= (im - i^2 + m - i) + (im - i^2 + i) + \tfrac12(m^2 - 4im + 4i^2) \\ &= m + \tfrac12m^2 = \tfrac12m(m + 2) . \end{aligned} $$
$i$ içeren bütün terimler birbirini götürür, dolayısıyla $c$ bu skalerdir. İz $(m + 1) \cdot \tfrac12m(m + 2) = \tfrac12m(m + 1)(m + 2)$'dir.
:::

::: solution exr:sltw-count
1. @prop:sltw-complete-reducibility gereğince $V$, $V(m_j)$ modüllerinin bir direkt toplamıdır ve $\ker e$, toplam terimlerindeki çekirdeklerin direkt toplamıdır. $V(m)$'de $ev_0 = 0$ ve $1 \le i \le m$ için, $0$ olmayan bir katsayıyla $ev_i = (m - i + 1)v_{i-1}$'dir. Demek ki orada $\ker e$'yi $v_0$ gerer ve boyutu $1$'dir. Demek ki $\dim \ker e$ toplam terimlerinin sayısıdır.
2. Bunu $V = V(m)$ için ispatlamak yeter. $\lambda \ge -1$ olsun. $\lambda + 2$, $V(m)$'nin bir ağırlığı değilse gösterilecek bir şey yoktur. Ağırlığı ise $V_{\lambda+2}$'yi $m - 2i = \lambda + 2 \ge 1$ olan bir $v_i$ gerer. Demek ki $i < m$'dir ve $m - i \ne 0$ olan $ev_{i+1} = (m - i)v_i$, $e$'nin örten olduğunu gösterir.
3. $v \in V_\lambda$ için $h(ev) = (\lambda + 2)ev$ olduğundan, bir vektör ancak ve ancak ağırlık uzaylarındaki bileşenleri $\ker e$ içinde ise $\ker e$ içindedir. Demek ki $\dim \ker e$, $e$'nin $V_\lambda$ üzerindeki çekirdeğinin boyutunun $\lambda$ üzerinden toplamıdır. $\lambda < 0$ için bu çekirdek $0$'dır, çünkü bir ilkel vektörün ağırlığı en az $0$'dır. $\lambda \ge 0$ için boyutu 2. madde gereğince $\dim V_\lambda - \dim V_{\lambda+2}$'dir. $\lambda = 0, 1, 2, \dots$ üzerinden toplamda $\dim V_0 + \dim V_1$ dışındaki bütün terimler birbirini götürür.
:::

::: solution exr:sltw-square-of-v2
1. $i \le j$ olan altı $v_iv_j$ çarpımı $S^2V(2)$'nin bir tabanını oluşturur ve ağırlıkları $4, 2, 0, 0, -2, -4$'tür. Demek ki $a_4 = 1$, $a_2 = 1 - 1 = 0$ ve $a_0 = 2 - 1 = 1$'dir; bu, $V(4) \oplus V(0)$ verir. $v_0 \wedge v_1$, $v_0 \wedge v_2$, $v_1 \wedge v_2$ çarpımları, $2, 0, -2$ ağırlıklarıyla $\Lambda^2V(2)$'nin bir tabanını oluşturur. Demek ki $\Lambda^2V(2) \cong V(2)$'dir.
2. $0$ ağırlığı $v_1^2$ ve $v_0v_2$'ye aittir. $ev_1 = 2v_0$ ve $ev_2 = v_1$ ile $e(v_1^2) = 2v_1 \cdot 2v_0 = 4v_0v_1$ ve $e(v_0v_2) = v_0v_1$ elde ederiz. Demek ki $v_1^2 - 4v_0v_2$, ağırlığı $0$ olan bir ilkel vektördür. Bu, katsayıları $v_0, v_1, v_2$ olan ikinci dereceden polinomun diskriminantıdır.
:::

::: solution exr:sltw-sl3
1. $U_i$, $u_i$'nin ürettiği alt modül olsun. @thm:sltw-classification gereğince indirgenemezdir ve $u_i$ ile başlayan bir standart tabanı vardır. Bu tabanda $e$ yalnızca $u_i$'nin katlarını sıfırlar. $N$, bileşenleri toplayan $U_1 \oplus \dots \oplus U_r \to V$ dönüşümünün çekirdeği olsun. $N \ne 0$ ise $N$, @prop:sltw-primitive-exists gereğince bir $(w_1, \dots, w_r)$ ilkel vektörünü içerir. Her $w_i \in U_i$'yi $e$ sıfırlar, dolayısıyla bir $b_i$ skaleri için $w_i = b_iu_i$'dir. O zaman $b_1u_1 + \dots + b_ru_r = 0$'dır, dolayısıyla bütün $b_i$'ler $0$'dır; çelişki. Demek ki $N = 0$'dır ve toplam direkttir.
2. @eq:sltw-root-triple üçlüsü için $\operatorname{ad} E_{12}$, $E_{12}$, $E_{13}$, $E_{32}$ ve $\operatorname{diag}(1, 1, -2)$'yi sıfırlar. Ağırlıkları $2, 1, 1, 0$'dır. Doğrusal bağımsızdırlar, dolayısıyla 1. madde gereğince, boyutu $3 + 2 + 2 + 1 = 8 = \dim \mathfrak{sl}_3$ olan $V(2) \oplus V(1) \oplus V(1) \oplus V(0)$'ı üretirler. @eq:sltw-principal-triple üçlüsü için, ağırlıklar $4$ ve $2$ olmak üzere $[x', E_{13}] = 0$ ve $[x', x'] = 0$'dır. Demek ki $E_{13}$ ve $x'$, boyutu $5 + 3 = 8$ olan $V(4) \oplus V(2)$'yi üretir. Her iki durumda da toplam $\mathfrak{sl}_3$'ün tümüdür.
:::

::: solution exr:sltw-dual
Dual modülde $(z\varphi)(v) = -\varphi(zv)$'dir. $\varphi_{-1} = \varphi_{m+1} = 0$ olmak üzere, $v_j$ üzerinde @eq:sltw-action ile değer hesaplarız. Önce, $(h\varphi_i)(v_j) = -(m - 2j)\varphi_i(v_j)$'dir, dolayısıyla $h\varphi_i = -(m - 2i)\varphi_i$'dir. Sonra, $(e\varphi_i)(v_j) = -(m - j + 1)\varphi_i(v_{j-1})$ yalnızca $j = i + 1$ için $0$ değildir, dolayısıyla $e\varphi_i = -(m - i)\varphi_{i+1}$'dir. Son olarak $(f\varphi_i)(v_j) = -(j + 1)\varphi_i(v_{j+1})$ yalnızca $j = i - 1$ için $0$ değildir, dolayısıyla $f\varphi_i = -i\varphi_{i-1}$'dir.

Demek ki $e\varphi_m = 0$ ve $h\varphi_m = m\varphi_m$'dir ve $\varphi_m$, ağırlığı $m$ olan bir ilkel vektördür. @thm:sltw-classification gereğince $V(m)$'nin bir kopyasını üretir; bu kopyanın boyutu $m + 1 = \dim V(m)^*$'dir, dolayısıyla $V(m)^*$'nin tümüdür. İzomorfizma $v_k$'yi şuna gönderir:
$$ \frac{1}{k!}f^k\varphi_m = \frac{(-1)^k}{k!}m(m - 1) \cdots (m - k + 1)\, \varphi_{m-k} = (-1)^k\binom{m}{k}\varphi_{m-k} . $$
:::

::: solution exr:sltw-triple-product
Go çağrısı `Tensor(Tensor(Irreducible(4), Irreducible(3)), Irreducible(2))`, boyutu $60$ olan bir modül verir. $9, 7, 5, 3, 1$ ağırlıklarının katlılıkları $1, 3, 6, 9, 11$'dir. `Summands` fonksiyonu şunu döndürür:
$$ V(9) \oplus 2V(7) \oplus 3V(5) \oplus 3V(3) \oplus 2V(1) . $$
Boyutların toplamı $10 + 16 + 18 + 12 + 4 = 60 = 5 \cdot 4 \cdot 3$'tür. Toplam terimlerinin sayısı $1 + 2 + 3 + 3 + 2 = 11$'dir. Bütün ağırlıklar tek sayıdır, dolayısıyla @cor:sltw-count sonucunun söylediği gibi $\dim V_0 + \dim V_1 = 0 + 11$'dir.
:::

::: solution exr:sltw-lean
```lean
import Mathlib.Algebra.Lie.Sl2

example (K L V : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [AddCommGroup V] [Module K V] [LieRingModule L V] [LieModule K L V]
    [FiniteDimensional K V] {h e f : L} (t : IsSl2Triple h e f) (v : V) (μ : K)
    (P : t.HasPrimitiveVectorWith v μ) : ∃ n : ℕ, μ = n := by
  exact P.exists_nat
```

`exists_nat` adı, @thm:sltw-classification teoreminin $\lambda = m$ kısmıdır. Mathlib onu, sıfır böleni olmayan, karakteristiği $0$ olan bir skaler halkası ve burulması olmayan bir Noether modülü için ifade eder. $K$ üzerinde sonlu boyutlu bir vektör uzayının bu özellikleri vardır ve Lean onları bulur.
:::

::: solution exr:sltw-clebsch-gordan-vectors
1. @eq:sltw-action gereğince $e(v_i \otimes w_{s-i}) = (m - i + 1)v_{i-1} \otimes w_{s-i} + (n - s + i + 1)v_i \otimes w_{s-i-1}$'dir. $eu_s$ içinde $v_i \otimes w_{s-1-i}$'nin katsayısı şudur:
$$ c_{i+1}(m - i) + c_i(n - s + i + 1) \qquad (0 \le i \le s - 1) . $$
$i \le s - 1 < m$ için $m - i \ne 0$'dır. Demek ki $eu_s = 0$, ancak ve ancak bütün bu $i$'ler için $c_{i+1} = -c_i(n - s + i + 1)/(m - i)$ ise geçerlidir. Demek ki $c_0$ bütün $c_i$'leri belirler ve çözümler şunun katlarıdır:
$$ c_i = (-1)^i(n - s + i)!\,(m - i)! \qquad (0 \le i \le s) . $$
2. Bütün $c_i$'ler sıfırdan farklıdır, dolayısıyla $u_s \ne 0$'dır. $u_s$, ağırlığı $m + n - 2s$ olan bir ilkel vektördür. $s = 0, \dots, n$ için ağırlıklar farklıdır, dolayısıyla $u_s$'ler doğrusal bağımsızdır. @exr:sltw-sl3 alıştırmasının 1. maddesi gereğince ürettikleri alt modüllerin toplamı direkttir ve $u_s$, $V(m + n - 2s)$'nin bir kopyasını üretir. Toplamın boyutu
$$ \sum_{s=0}^{n}(m + n - 2s + 1) = (n + 1)(m + n + 1) - n(n + 1) = (n + 1)(m + 1) , $$
yani $V(m) \otimes V(n)$'nin boyutudur. Demek ki toplam modülün tümüdür.
3. Burada $m = 3$, $n = 2$ ve $s = 1$'dir, dolayısıyla $c_0 = 1! \cdot 3! = 6$ ve $c_1 = -2! \cdot 2! = -4$'tür. $2$'ye böldükten sonra $u_1 = 3v_0 \otimes w_1 - 2v_1 \otimes w_0$ olur. Kontrol için, $eu_1 = 3 \cdot 2\, v_0 \otimes w_0 - 2 \cdot 3\, v_0 \otimes w_0 = 0$'dır.
:::

::: solution exr:sltw-second-proof
1. $V/W$ bölüm modülünün boyutu $1$'dir, dolayısıyla $V(0)$'dır ve $\mathfrak{sl}_2$ onun üzerinde $0$ ile etki eder. $W \cong V(m)$ olsun.

   $m \ge 1$ ise $c$, $V/W$ üzerinde $0$'dır, dolayısıyla $cV \subseteq W$'dir. $W$ üzerinde $c$, $m(m + 2)/2 \ne 0$ skaleridir, dolayısıyla $cV = W$ ve $W \cap \ker c = 0$'dır. $c$'nin çekirdeğinin boyutu $\dim V - \dim W = 1$'dir ve $c$ merkezî olduğundan bu çekirdek bir alt modüldür. Demek ki $V = W \oplus \ker c$'dir.

   $m = 0$ ise $\mathfrak{sl}_2$'nin her elemanı $V$'yi $W$ içine, $W$'yi $0$'a gönderir. Demek ki operatörlerin ikisinin çarpımı $0$'dır. O zaman $h = ef - fe = 0$'dır ve $2e = [h, e] = 0$ ve $2f = -[h, f] = 0$'dır. Etki $0$'dır ve $W$'den farklı her doğru bir tümleyendir.
2. $W = 0$ ya da $W$ indirgenemez ise 1. madde gereğince ispat biter. Aksi hâlde $0 \ne W' \ne W$ olan bir $W'$ alt modülü alın. $V/W'$ içinde $W/W'$ alt modülünün koboyutu $1$'dir ve boyutu $W$'ninkinden küçüktür. Tümevarım gereğince, $V' + W = V$, $V' \cap W = W'$ ve $\dim V' = \dim W' + 1$ olan bir $V'/W'$ tümleyeni vardır. $\dim W' < \dim W$ olduğundan, tümevarım gereğince, boyutu $1$ olan bir $X$ alt modülü için $V' = W' \oplus X$'tir. O zaman $X \cap W \subseteq X \cap V' \cap W = X \cap W' = 0$'dır. Demek ki $V = W \oplus X$'tir.
3. $V \to W$ doğrusal dönüşümleri bir modül oluşturur, çünkü $z(z'\varphi) - z'(z\varphi)$ içinde $z\varphi(z'v)$ ve $z'\varphi(zv)$ terimleri birbirini götürür. Geriye $[z, z']\varphi(v) - \varphi([z, z']v)$ kalır.

   $A$, $W$ üzerinde bir skaler olan $\varphi$ dönüşümlerinin uzayı, $B$ de $W$ üzerinde $0$ olanların uzayı olsun. $\varphi$, $W$ üzerinde $a$ skaleri ise $w \in W$ için $(z\varphi)(w) = z(aw) - a(zw) = 0$'dır. Demek ki $zA \subseteq B$'dir ve $A$ ve $B$ alt modüllerdir. $A$'nın boyutu $\dim B + 1$'dir, çünkü $W \ne 0$'dır ve $V$'nin $W$ üzerine doğrusal bir izdüşümü $A$'dadır, $B$'de değildir. 2. madde gereğince bir $\mathbb{C}\psi$ alt modülü için $A = B \oplus \mathbb{C}\psi$'dir. $\psi$'yi, $W$ üzerinde birim dönüşüm olacak biçimde ölçekleriz. Boyutu $1$ olan bir modül aşikârdır, dolayısıyla $z\psi = 0$'dır; bu, $z\psi(v) = \psi(zv)$ demektir. Demek ki $\psi : V \to W$, $w \in W$ için $\psi(w) = w$ olan bir modül homomorfizmasıdır. Çekirdeği bir alt modüldür ve $V = W \oplus \ker \psi$'dir.

Şimdi önermeyi $\dim V$ üzerinde tümevarım verir: $V$, $0$ değilse ve indirgenemez değilse, sıfırdan farklı daha küçük iki alt modül için $W \oplus W'$'dür.
:::

::: solution exr:sltw-char-three
1. $K$'de $h$'nin $x^3, x^2y, xy^2, y^3$ üzerindeki özdeğerleri $0, 1, -1, 0$'dır ve $1 \ne -1$'dir. Bir $C$ alt modülü için $V = T \oplus C$ olduğunu varsayalım. $h$, $V$ üzerinde köşegenleştirilebilir olduğundan $C$ üzerinde de köşegenleştirilebilirdir. $V/T \cong C$ üzerinde $1$ özdeğeri vardır, dolayısıyla $C$, $1$ için bir özvektör içerir. $V$'de $1$ için özuzay $Kx^2y$'dir, dolayısıyla $x^2y \in C$'dir. O zaman $e(x^2y) = x^3 \in C \cap T = 0$ olur; çelişki. Yarı basit bir modülde her alt modülün bir tümleyeni vardır (@thm:ssm-equivalent), dolayısıyla $V$ yarı basit değildir.
2. $e$, $h$, $f$ operatörleri $T$'yi sıfırlar, dolayısıyla $T$'nin her alt uzayı bir alt modüldür. $W$, $T$ içinde olmayan bir alt modül olsun. $W$, $h$'nin özuzaylarıyla kesişimlerinin toplamıdır. Demek ki $x^2y$'yi ya da $xy^2$'yi içerir. $K$'de $2 \ne 0$ olmak üzere $f(x^2y) = 2xy^2$ ve $e(xy^2) = 2x^2y$ olduğundan ikisini de içerir. O zaman $e(x^2y) = x^3$ ve $f(xy^2) = y^3$, $W$ içindedir ve $W = V$'dir. Demek ki alt modüller $V$ ve $T$'nin alt uzaylarıdır.
:::

::: solution exr:sltw-verma
1. @eq:sltw-action gereğince $efv_i = (i + 1)(\lambda - i)v_i$ ve $fev_i = i(\lambda - i + 1)v_i$'dir. @exr:sltw-c-scalar alıştırmasının çözümündeki hesap, $m$'nin yerinde $\lambda$ ile, bütün $i$ için $cv_i = (\lambda + \tfrac12\lambda^2)v_i$ verir.
2. Burada $ev_{m+1} = 0$'dır, dolayısıyla $N$, $e$ altında değişmezdir; $h$ ve $f$ altında da değişmezdir. $W$, $0$ ve $M_m$'den farklı bir alt modül olsun. $v_i$'ler $h$'nin farklı özdeğerli özvektörleridir, dolayısıyla $W$'yi, içerdiği $v_i$'ler gerer. $i$, $v_i \in W$ olan en küçük indis olsun. $f$'nin formülü gereğince bütün $j \ge i$ için $v_j \in W$'dir. $W \ne M_m$ olduğundan $i \ge 1$'dir. O zaman $ev_i = (m - i + 1)v_{i-1} \in W$ ve $v_{i-1} \notin W$'dir, dolayısıyla $i = m + 1$ ve $W = N$'dir.

   $v_{m+1}$ vektörü, ağırlığı $m - 2(m + 1) = -m - 2$ olan bir ilkel vektördür. $j \ge 0$ için $f^jv_{m+1}/j!$ vektörleri $v_{m+1+j}$'nin sıfırdan farklı katlarıdır, dolayısıyla $N$'nin bir tabanını oluştururlar. @thm:sltw-classification teoreminin 1. maddesi gereğince, $\lambda$'nın yerinde $-m - 2$ ile @eq:sltw-action formüllerine uyarlar. Demek ki $N \cong M_{-m-2}$'dir. $0$ ve $M_m$ dışında yalnızca $N$ alt modül olduğundan, $N$'nin tümleyeni yoktur.
3. $M_\lambda$'nın ağırlıkları $\lambda, \lambda - 2, \dots$'dir. $\lambda$ dışında her biri, $2$ eklendiğinde yine bir ağırlık olur, dolayısıyla $M_\lambda$, $\lambda$'yı belirler. Demek ki $\lambda \ne \mu$ için $M_\lambda \not\cong M_\mu$'dür. Skalerler $\lambda(\lambda + 2) = \mu(\mu + 2)$ olduğunda, yani $(\lambda - \mu)(\lambda + \mu + 2) = 0$ olduğunda aynıdır. Demek ki $\lambda \ne \mu$ için, $M_m$ ve onun $N$ alt modülünde olduğu gibi, ancak ve ancak $\mu = -\lambda - 2$ ise aynıdır.
:::

::: solution exr:sltw-partitions-in-a-box
1. $v_\pi = v_{i_1} \cdots v_{i_a}$ olsun; burada $\pi$'nin parçaları $i_1 \ge \dots \ge i_a \ge 0$'dır. @eq:sltw-symmetric-action gereğince $f$, her seferinde tek bir $v_i$ çarpanının yerine $(i + 1)v_{i+1}$ ya da $i = b$ ise $0$ koyar. $i < b$ indisi $q_i$ kez geçiyorsa, $q_i$ yerine koymanın hepsi aynı çarpımı verir. Demek ki
$$ fv_\pi = \sum_{i < b,\ q_i > 0} q_i(i + 1)\, v_{\pi'_i} , $$
burada $\pi'_i$, bir $i$ parçası $i + 1$ olduğunda $\pi$'den elde edilir. Diyagramda bu, uzunluğu $i$ olan ilk satıra bir hücre ekler. Bunlar, kutunun içinde $\pi$'ye bir hücre eklemenin bütün yollarıdır ve katsayılar pozitif tam sayılardır.
2. @eq:sltw-box-weight gereğince $P_s$'nin germesi $\lambda = ab - 2s > 0$ için ağırlık uzayıdır. Modül, $V(k)$ modüllerinin bir direkt toplamıdır. $V(k)$'de $f$ operatörü yalnızca, ağırlığı $-k \le 0$ olan $v_k$'nin katlarını sıfırlar. Demek ki $f$, ağırlığı pozitif olan her ağırlık uzayı üzerinde birebirdir. $P_s$'nin germesini $P_{s+1}$'in germesi içine gönderir, dolayısıyla $p(s) \le p(s + 1)$'dir.
3. $f$'nin, $P_s$'nin germesinden $P_{s+1}$'in germesine matrisinin rankı $p(s)$'dir. Demek ki büyüklüğü $p(s)$ olan, determinantı $0$ olmayan bir kare alt matrisi vardır. Bu determinantın açılımında elemanların bir çarpımı $0$ değildir. Bu çarpım her $\pi \in P_s$ için, sıfırdan farklı bir elemanla, farklı bir $\pi' \in P_{s+1}$ seçer. 1. madde gereğince $\pi'$, $\pi$'nin bir hücre fazlasıdır.
4. $M = \lfloor ab/2 \rfloor$ koyun. $s < M$ için $2s < ab$'dir ve 3. madde birebir bir $P_s \to P_{s+1}$ dönüşümü verir. Kutudaki tümleyen $P_s$'yi $P_{ab-s}$'ye dönüştürür ve kapsamayı tersine çevirir. $s \ge M$ ise $2(ab - s - 1) < ab$'dir. Demek ki 3. madde, $ab - s - 1$ büyüklüğü için, bir hücre çıkaran birebir bir $P_{s+1} \to P_s$ dönüşümü verir.

   Her bölüntüyü bu dönüşümler altındaki görüntüsüyle birleştirin. $M$ büyüklüğünün altında her bölüntü, bir sonraki daha büyük büyüklükteki tam olarak bir bölüntüyle ve, dönüşümler birebir olduğundan, bir önceki daha küçük büyüklükteki en çok bir bölüntüyle birleştirilir. $M$'nin üstünde, daha büyük ile daha küçük yer değiştirmek üzere aynısı geçerlidir. Demek ki kutudaki bölüntüler kapsama için ayrık zincirlere ayrılır ve her zincir $P_M$'nin tam olarak bir elemanını içerir. $p(M)$ zincir vardır. Bir antizincirin her zincirde en çok bir elemanı vardır, dolayısıyla en çok $p(M)$ elemanı vardır.
:::

::: solution exr:sltw-spin
1. İzi $0$ olan her karmaşık matris $z$, $a = \tfrac12(z - z^*)$ ve $b = \tfrac{1}{2i}(z + z^*)$, $\mathfrak{su}_2$ içinde olmak üzere $a + ib$'dir. İki kısım biriciktir, çünkü $i\,\mathfrak{su}_2$, $z^* = z$ olan ve izi $0$ olan matrislerden oluşur. Demek ki $\mathfrak{sl}_2(\mathbb{C}) = \mathfrak{su}_2 \oplus i\,\mathfrak{su}_2$'dir. $\mathfrak{su}_2$, $V$ üzerinde karmaşık doğrusal dönüşümlerle etki ediyorsa $(a + ib)v = av + i(bv)$ koyun. Modül kuralı $\mathfrak{su}_2$ için geçerlidir ve her iki taraf karmaşık çift doğrusaldır, dolayısıyla $\mathfrak{sl}_2(\mathbb{C})$ için geçerlidir. Öteki yönde etkiyi kısıtlarız. Değişmez karmaşık alt uzaylar her iki cebir için aynıdır. Demek ki indirgenemez modüller, $j = m/2$ olmak üzere her $m + 1 = 2j + 1$ boyutu için yalnız bir tane olan $V(m)$'lerdir.
2. $J_k = iu_k = \tfrac12\sigma_k$'dir. Demek ki $J_1 = \tfrac12(e + f)$, $J_2 = \tfrac12(-ie + if)$ ve $J_3 = \tfrac12h$'dir. Bir modül üzerindeki operatörler olarak
$$ J_1^2 + J_2^2 = \tfrac14(e + f)^2 - \tfrac14(e - f)^2 = \tfrac12(ef + fe), \qquad J_3^2 = \tfrac14h^2 . $$
Toplam $\tfrac12(ef + fe + \tfrac12h^2) = \tfrac12c$'dir. $V(2j)$ üzerinde $J_3$'ün özdeğerleri $j, j - 1, \dots, -j$'dir. $\tfrac12c$ operatörü $\tfrac14 \cdot 2j(2j + 2) = j(j + 1)$ skaleridir.
3. $V(1) \otimes V(1) = V(2) \oplus V(0)$'dır, dolayısıyla toplam spin $1$ ya da $0$'dır. $V(1)$'in $x, y$ tabanıyla, spin $1$'in durumlarını $x \otimes x$, $x \otimes y + y \otimes x$, $y \otimes y$ gerer; spin $0$'ın durumu $x \otimes y - y \otimes x$'tir.
4. $u_3 = -iJ_3 = -\tfrac{i}{2}h$, $v_k$ üzerinde $-\tfrac{i}{2}(m - 2k)$ ile etki eder. Demek ki $e^{2\pi u_3}$, $v_k$ üzerinde $e^{-\pi i(m - 2k)} = (-1)^{m - 2k} = (-1)^m$ ile etki eder. $SU(2)$'de $e^{2\pi u_3}$ matrisi $-I$'dır ve üçüncü eksen etrafında tam bir dönüşü temsil eder. Spin $\tfrac12$ için $m = 1$'dir ve tam bir dönüş durum vektörünü $-1$ ile çarpar. İki tam dönüş birim dönüşümü verir.
:::
