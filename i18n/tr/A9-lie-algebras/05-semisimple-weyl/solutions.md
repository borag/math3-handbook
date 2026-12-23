---
title: "Çözümler"
source: content/A9-lie-algebras/05-semisimple-weyl/solutions.md
source_hash: "b397cd1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ssla-opening
1. $s = \operatorname{diag}(2, -1, -1)$ ve $n = 5E_{23}$'tür. $s$, $e_2$ ve $e_3$'ün gerdiği uzay üzerinde $-1$ sayısı olduğundan birbirleriyle değişmelidirler.
2. $\det(e - f) = 1 \neq 0$'dır, dolayısıyla köşegenleştirilebilirdir ve özdeğerleri $\pm i$'dir. Nilpotent değildir.
3. $x = I + E_{12}$, parçaları $I$ ve $E_{12}$'dir.
:::

::: answer chk:ssla-jordan
1. $\det(h + e) = -1 \neq 0$'dır, dolayısıyla $h + e$ köşegenleştirilebilirdir. Parçalar $x_s = h + e$ ve $x_n = 0$'dır.
2. Parçalar $L_1$ ve $L_2$'de alınmak üzere $x_s = y_s + z_s$'dir. $\operatorname{ad}(y_s + z_s)$ dönüşümü iki idealin her birinin üzerinde köşegenleştirilebilirdir, $\operatorname{ad}(y_n + z_n)$ her birinin üzerinde nilpotenttir ve $L_1$ ile $L_2$ arasındaki bütün parantezler $0$'dır. Teklik iddiayı verir.
3. $(ax)_s = ax_s$'dir, çünkü $ax_s$ ve $ax_n$, $ax$ için üç özelliği taşır.
:::

::: answer chk:ssla-trace-forms
1. Üç eleman birbirine ortogonaldir ve karelerinin izleri $2$, $-2$ ve $2$'dir. Demek ki dual taban $\tfrac12(e + f)$, $-\tfrac12(e - f)$, $\tfrac12h$'dir.
2. Evet, çünkü $x$, ancak $V$ üzerinde $0$ olarak etki ederse $V \oplus V$ üzerinde $0$ olarak etki eder. İz iki toplam terimi üzerinden toplanır, dolayısıyla $\beta_{V \oplus V} = 2\beta_V$'dir.
3. $-\tfrac12e_1$, $-\tfrac12e_2$, $-\tfrac12e_3$.
:::

::: answer chk:ssla-casimir
1. $\tfrac18m(m + 2) = 3$, $m(m + 2) = 24$ verir, dolayısıyla $m = 4$'tür.
2. Bütün $x_i$'ler $0$ olarak etki eder, dolayısıyla $c_\beta = 0$'dır.
3. $efv_m = 0$, $\tfrac12h^2v_m = \tfrac12m^2v_m$ ve $fev_m = fv_{m-1} = mv_m$'dir. Toplam $\tfrac12m(m + 2)v_m$'dir; bu, $v_0$ üzerindeki değerin aynısıdır.
:::

::: answer chk:ssla-weyl
1. $L$ yarı basit olduğu için $L' = L/K$ yarı basittir. Demek ki sadık $V$ modülünün iz formu dejenere değildir ve Casimir elemanı vardır. Ayrıca $L = [L, L]$, $LV \subseteq W$ verir ve $X$'in aşikâr olduğunu gösterir.
2. $\dim U = 2$ olmak üzere $V = V(1) \oplus U$'dur. Demek ki $V$, $V(1) \oplus V(1)$ ya da $V(1) \oplus V(0) \oplus V(0)$'dır.
3. Evet. $V = W \oplus U$ ise bölüm dönüşümü $U$'dan $V/W$'ye bir izomorfizma verir.
:::

::: answer chk:ssla-consequences
1. Evet. Birincisi, $x \otimes 1$ ve $1 \otimes x$ nilpotenttir ve birbiriyle değişmelidir, dolayısıyla toplamları nilpotenttir. İkincisi, $\mathfrak{sl}_n$'de $x = x_n$'dir ve @thm:ssla-preserve-jordan, $x$'in her modül üzerinde nilpotent bir operatörle etki ettiğini söyler.
2. $\dim V_3 = 1$ ve $\dim V_1 = 3$'tür, dolayısıyla $n_3 = 1$ ve $n_1 = 2$'dir. Demek ki $V \cong V(3) \oplus V(1) \oplus V(1)$'dir.
3. Bütün $x \in L$ için $x(v - v') = 0$'dır. Demek ki $v - v'$ aşikâr bir alt modül gerer ya da $0$'dır. $V$'nin $0$'dan başka aşikâr alt modülü yoksa $v$ biriciktir.
:::

::: answer chk:ssla-limits
1. Evet. Bir $W$ alt modülü, $h$'nin $V_a$ özuzaylarıyla kesişimlerinin direkt toplamıdır. Her $V_a$'da $W \cap V_a$'nın bir tümleyenini seçin. $V_a$'nın her alt uzayı değişmezdir, dolayısıyla bu tümleyenlerin toplamı bir alt modüldür.
2. $e$ için $X^2 \mapsto 0$, $XY \mapsto X^2$ ve $Y^2 \mapsto 2XY = 0$'dır. $f$ için $X^2 \mapsto 2XY = 0$, $XY \mapsto Y^2$ ve $Y^2 \mapsto 0$'dır. Demek ki $e = E_{12}$ ve $f = E_{32}$'dir.
3. $S = \mathfrak{sl}_n(\mathbb{C})$. $\mathfrak{gl}_n(\mathbb{C})$'nin radikali $\mathbb{C}I$'dır ve $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus \mathbb{C}I$'dır.
:::

::: answer chk:ssla-link-a8
1. İzdüşüm $(a, b)$'yi $(a, a)$'ya gönderir. Yer değiştirmeyle eşleniği $(a, b)$'yi $(b, b)$'ye gönderir. Ortalama $(a, b)$'yi $\tfrac12(a + b, a + b)$'ye gönderir ve çekirdeği $\mathbb{C}(e_1 - e_2)$'dir.
2. $x = \tfrac12(e - f)$ ve $y = -\tfrac{i}{2}(e + f)$. İkisi de izi $0$ olan çarpık Hermitsel matristir ve $x + iy = \tfrac12(e - f) + \tfrac12(e + f) = e$'dir.
3. Cisimde $\lvert G \rvert = p = 0$'dır, dolayısıyla ona bölemeyiz.
:::

## Alıştırmalar

::: solution exr:ssla-parts
$\begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$ bloğunun izi $4$, determinantı $4$'tür, dolayısıyla karakteristik polinomu $(t - 2)^2$'dir. Şunları koyun:
$$ s = \operatorname{diag}(2, 2, -4), \qquad n = x - s = \begin{bmatrix} 1 & 1 & 0 \\ -1 & -1 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$
O zaman $n^2 = 0$'dır. Ayrıca $sn = 2n = ns$'dir ve $s$ köşegendir. Demek ki bunlar $x$'in bir matris olarak parçalarıdır. İkisinin de izi $0$'dır, dolayısıyla ikisi de $\mathfrak{sl}_3$'ün içindedir ve Kısım 5.2 gereğince $x_s = s$ ve $x_n = n$'dir.

$\operatorname{ad} x$'in özdeğerleri $\operatorname{ad} s$'ninkilerdir. Bunlar $2, 2, -4$'ün farklarıdır: dört kez $0$ (ikisi $E_{12}, E_{21}$'den, ikisi izi $0$ olan köşegen matrislerden), iki kez $6$ ve iki kez $-6$.
:::

::: solution exr:ssla-casimir-c2
$(e + f)^2 = I$, $h^2 = I$ ve $(e - f)^2 = -I$'dır. Demek ki karelerin izleri $2, 2, -2$'dir. İki farklı taban vektörünün çarpımlarının izi $0$'dır: $(e + f)(e - f) = fe - ef = -h$'dir ve $eh$ ile $fh$'nin köşegeni sıfırdır. Demek ki dual taban $\tfrac12(e + f)$, $\tfrac12h$, $-\tfrac12(e - f)$'dir ve
$$ c = \tfrac12(e + f)^2 + \tfrac12h^2 - \tfrac12(e - f)^2 = \tfrac12I + \tfrac12I + \tfrac12I = \tfrac32I . $$
:::

::: solution exr:ssla-line-e
$0$ ve $\mathbb{C}^2$ uzayları her zaman alt modüldür ve her biri ötekinin bir tümleyenidir.

$\mathbb{C}e$ için, alt modül olan bir doğru $e = E_{12}$'nin özvektörlerinden oluşur. Yalnız bir özdeğer vardır, o da özuzayı $\mathbb{C}e_1$ olan $0$'dır. Demek ki $1$ boyutlu yalnız bir alt modül vardır, o da $\mathbb{C}e_1$'dir ve tümleyeni yoktur.

$\mathfrak{b}_2$ için her alt modül, $\mathbb{C}e$ için de bir alt modüldür. $\mathbb{C}e_1$ doğrusu üst üçgen matrisler altında değişmezdir. Demek ki alt modüller aynı üç alt modüldür ve yine $\mathbb{C}e_1$'in tümleyeni yoktur.

$\mathfrak{sl}_2$ için her alt modül yine $\mathbb{C}e$ için bir alt modüldür ve $fe_1 = e_2$ olduğundan $\mathbb{C}e_1$ doğrusu değişmez değildir. Demek ki alt modüller yalnızca $0$ ve $\mathbb{C}^2$'dir ve ikisinin de tümleyeni vardır.
:::

::: solution exr:ssla-cube
$v_i \otimes v_j \otimes v_k$ üzerinde $h$ elemanının özdeğeri $\pm 1 \pm 1 \pm 1$'dir. Demek ki özdeğerler, birer kez $3$ ve $-3$, üçer kez $1$ ve $-1$'dir. @eq:ssla-multiplicity gereğince $n_3 = 1$ ve $n_1 = 3 - 1 = 2$'dir ve öteki bütün $n_m$'ler $0$'dır. Demek ki
$$ V(1) \otimes V(1) \otimes V(1) \cong V(3) \oplus V(1) \oplus V(1) . $$
Casimir elemanı $V(3)$ üzerinde $\tfrac12 \cdot 3 \cdot 5 = \tfrac{15}{2}$, iki $V(1)$ modülü üzerinde $\tfrac32$'dir. Her özuzayın boyutu $4$'tür.
:::

::: solution exr:ssla-derivation-parts
$x \otimes y$ üzerinde $Db = bD'$ eşitliği $D[x, y] = [Dx, y] + [x, Dy]$ der. Demek ki ancak ve ancak $D$ bir türetme ise geçerlidir.

$S' = D_s \otimes 1 + 1 \otimes D_s$ ve $N' = D_n \otimes 1 + 1 \otimes D_n$ koyun. O zaman $D' = S' + N'$'dür. $D_s$'nin özvektörlerinin tensörleri $L \otimes L$'yi gerer ve $S'$'nün özvektörleridir, dolayısıyla $S'$ köşegenleştirilebilirdir. $D_n \otimes 1$ ve $1 \otimes D_n$ operatörleri nilpotenttir ve birbiriyle değişmelidir, dolayısıyla $N'$ nilpotenttir. $D_s$ ve $D_n$ birbiriyle değişmeli olduğu için $S'$ ve $N'$ de değişmelidir. Demek ki $S'$ ve $N'$, $D'$'nün parçalarıdır.

$r = (\dim L)^2$ olsun. Çin kalan teoremi gereğince, $D$'nin ya da $D'$'nün her $a$ özdeğeri için $p(t) - a$'nın $(t - a)^r$'ye bölündüğü bir $p$ polinomu vardır. $D$'nin $a$ için genelleştirilmiş özuzayı üzerinde $p(D)$, $a$ sayısıdır. Demek ki $p(D) = D_s$'dir ve aynı biçimde $p(D') = S'$'dür.

$Db = bD'$'den bütün $i$'ler için $D^ib = b(D')^i$ ve böylece $p(D)b = bp(D')$ elde ederiz. Bu, $D_sb = bS'$'dür. $D_s$'ye uygulanan birinci paragraf gereğince $D_s$ operatörü bir türetmedir. Demek ki $D_n = D - D_s$ de bir türetmedir.
:::

::: solution exr:ssla-casimir-commutes
$\Phi(u \otimes v)$, $z \mapsto \beta(v, z)u$ dönüşümü olsun. $\beta$ dejenere olmadığından $v \mapsto \beta(v, \,\cdot\,)$ bir $L \to L^*$ izomorfizmasıdır, dolayısıyla $\Phi$, $L \otimes L$'den $\operatorname{End}(L)$'ye bir izomorfizmadır. $L$ cebiri $L \otimes L$ üzerinde $x(u \otimes v) = [x, u] \otimes v + u \otimes [x, v]$ ile, $\operatorname{End}(L)$ üzerinde $xT = \operatorname{ad} x\, T - T\operatorname{ad} x$ ile etki eder.

$\Phi$ etkilere uyar. $\Phi(x(u \otimes v))$ dönüşümü $z$'yi $\beta(v, z)[x, u] + \beta([x, v], z)u$'ya gönderir. Değişmezlik gereğince $\beta([x, v], z) = -\beta([v, x], z) = -\beta(v, [x, z])$'dir. Demek ki $z$'nin görüntüsü $[x, \Phi(u \otimes v)(z)] - \Phi(u \otimes v)([x, z])$, yani $(x\Phi(u \otimes v))(z)$'dir.

$q = \sum_i x_i \otimes y_i$ olsun. @eq:ssla-coordinates gereğince $\Phi(q)(z) = \sum_i \beta(y_i, z)x_i = z$'dir. Demek ki $q$, $\operatorname{id}$'ye gider. $x\operatorname{id} = \operatorname{ad} x - \operatorname{ad} x = 0$ olduğundan ve $\Phi$ birebir olduğundan $xq = 0$'dır, yani
$$ \sum_i \left([x, x_i] \otimes y_i + x_i \otimes [x, y_i]\right) = 0 . $$
$u \otimes v \mapsto u_Wv_W$ olan $L \otimes L \to \operatorname{End}(W)$ doğrusal dönüşümü sol tarafı $\sum_i ([x, x_i]y_i + x_i[x, y_i]) = [x_W, c_\beta]$'ya gönderir. Demek ki bu komütatör $0$'dır.
:::

::: solution exr:ssla-casimir-scalar
1. Killing formu dejenere değildir, dolayısıyla öyle bir $T : L \to L$ doğrusal dönüşümü vardır ki bütün $x, y$'ler için $\beta_V(x, y) = \kappa(Tx, y)$ olur. İki form da değişmezdir, dolayısıyla
$$ \kappa(T[z, x], y) = \beta_V([z, x], y) = -\beta_V(x, [z, y]) = -\kappa(Tx, [z, y]) = \kappa([z, Tx], y) . $$
Demek ki $T$ her $\operatorname{ad} z$ ile değişmelidir. $T$'nin bir özuzayı bir idealdir ve $0$ değildir, dolayısıyla $L$'dir ve $T$ bir $j$ sayısıdır. $V$ üzerindeki etkinin çekirdeği bir idealdir ve $L$ değildir, dolayısıyla $0$'dır ve $V$ sadıktır. @prop:ssla-trace-nondegenerate gereğince $\beta_V \neq 0$'dır, dolayısıyla $j \neq 0$'dır.
2. $c_V = c_{j\kappa} = j^{-1}c_\kappa$'dır. Demek ki $V$ üzerinde $c_\kappa = jc_V = j\dim L/\dim V$'dir. $V(m)$ için $\beta_{V(m)} = \tfrac16m(m + 1)(m + 2)\operatorname{tr}(xy)$ ve $\kappa = 4\operatorname{tr}(xy)$'dir. Demek ki $j = \tfrac1{24}m(m + 1)(m + 2)$'dir. O zaman @ex:ssla-casimir-sl2 örneğindeki gibi $c_\kappa = j \cdot 3/(m + 1) = \tfrac18m(m + 2)$'dir.
:::

::: solution exr:ssla-sl-n
$\operatorname{tr}(xy)$ formu $\mathfrak{gl}_n$ üzerinde de dejenere değildir ve değişmezdir. Orada $E_{ij}$'lerin dual tabanı $E_{ji}$'dir. Demek ki $\mathfrak{gl}_n$'nin $\mathbb{C}^n$ üzerindeki Casimir elemanı şudur:
$$ \sum_{i,j} E_{ij}E_{ji} = \sum_{i,j} E_{ii} = nI . $$
Şimdi $\mathfrak{gl}_n$'nin başka bir tabanını alın: $\mathfrak{sl}_n$'nin bir $x_1, \dots, x_d$ tabanı ve $I$ matrisi. $x \in \mathfrak{sl}_n$ için $\operatorname{tr}(xI) = 0$ ve $\operatorname{tr}(I \cdot I) = n$ olduğundan dual taban $y_1, \dots, y_d, \tfrac1nI$'dır; burada $y_i$'ler $\mathfrak{sl}_n$'deki dual tabandır. Casimir elemanı tabana bağlı değildir. Demek ki $nI = c + \tfrac1nI$ ve $c = (n - \tfrac1n)I = \frac{n^2 - 1}{n}I$'dır. $n = 3$ için bu, $\tfrac83I$'dır.
:::

::: solution exr:ssla-codim-one
Metindeki gibi $LV \subseteq W$'dir. $\dim V = 1$ ise $W = 0$ ve $X = V$'dir. $\dim V > 1$ olsun ve lemmanın, bütün yarı basit cebirler üzerindeki daha küçük boyutlu bütün modüller için geçerli olduğunu varsayın. $L$, $V$ üzerinde $0$ olarak etki ediyorsa herhangi bir tümleyen alın.

Değilse $K \neq L$ etkinin çekirdeği olsun. $L/K$ cebiri yarı basittir ve alt modülleri aynıdır, dolayısıyla $V$'nin sadık olduğunu varsayabiliriz. $c = c_V$ ve $N = \dim V$ olsun. Bir uzayın bir operatör altında parçalanışı gereğince
$$ V = V_0 \oplus V_1, \qquad V_0 = \ker c^N, \quad V_1 = \operatorname{im} c^N . $$
$c$, $L$ ile değişmeli olduğundan ikisi de alt modüldür. $c$'nin izi $\dim L \neq 0$'dır, dolayısıyla $c$ nilpotent değildir ve $V_1 \neq 0$'dır. $cV \subseteq W$'den $V_1 \subseteq W$ elde ederiz.

Demek ki $V_0 \not\subseteq W$'dir, çünkü yoksa $W = V$ olurdu. O zaman $W \cap V_0$'ın $V_0$'daki koboyutu $1$'dir ve $\dim V_0 < \dim V$'dir. Tümevarımla, $1$ boyutlu aşikâr bir $X$ alt modülü için $V_0 = (W \cap V_0) \oplus X$'tir. $X \cap W \subseteq X \cap (W \cap V_0) = 0$ ve $\dim W + \dim X = \dim V$ olduğundan $V = W \oplus X$'tir.
:::

::: solution exr:ssla-converse
@prop:nsol-no-abelian gereğince, $L$'nin değişmeli bir $I \neq 0$ ideali olmadığını göstermek yeter. Bir tane olduğunu varsayın. Adjoint modülün $I$ alt modülü vardır, dolayısıyla adjoint modülün bir $J$ alt modülüyle, yani bir idealle, $L = I \oplus J$'dir. O zaman $L/J \cong I$ değişmelidir. $\lambda : L \to \mathbb{C}$, $\lambda(J) = 0$ ve $\lambda \neq 0$ olan bir doğrusal dönüşüm olsun. $[L, L] \subseteq J$ olduğundan bütün $x, y$'ler için $\lambda([x, y]) = 0$'dır.

$x \in L$, $\mathbb{C}^2$ üzerinde $\lambda(x)E_{12}$ ile etki etsin. Bu operatörler birbiriyle değişmelidir ve $[x, y]$, $0$ olarak etki eder. Demek ki $\mathbb{C}^2$ bir modüldür. $\lambda(x) = 1$ olan bir $x$ için etki $E_{12}$'ninkidir, dolayısıyla @ex:ssla-no-complement gereğince $\mathbb{C}e_1$'in tümleyeni yoktur. Bu bir çelişkidir.
:::

::: solution exr:ssla-compute-sl3
`l := algebras.SL(3)`'ü ve `c3 := casimir.Natural(l)` modülünü alın. O zaman `q, _ := casimir.Dual(casimir.Gram(c3))` dual tabanın matrisidir. `casimir.Casimir(q, c3)` matrisi, büyüklüğü $3$ olan birim matrisin $\tfrac83$ katıdır. `casimir.Casimir(q, casimir.Adjoint(l))` matrisi, büyüklüğü $8$ olan birim matrisin $6$ katıdır. `casimir.Scalar` fonksiyonu ikisini de kontrol eder. Paketin `TestCasimirSL3` testi aynısını yapar. Form için `casimir.Gram(casimir.Adjoint(l))` ile ikinci skaler $1$ olur.
:::

::: solution exr:ssla-lean
```lean
import Mathlib

example (K V : Type*) [Field K] [PerfectField K] [AddCommGroup V] [Module K V]
    [FiniteDimensional K V] (f : Module.End K V) :
    ∃ s n : Module.End K V, s.IsSemisimple ∧ IsNilpotent n ∧ Commute s n ∧ f = s + n := by
  obtain ⟨n, hn, s, hs, hnil, hss, h⟩ := f.exists_isNilpotent_isSemisimple
  refine ⟨s, n, hss, hnil, ?_, h.trans (add_comm n s)⟩
  exact Algebra.commute_of_mem_adjoin_singleton_of_commute hn
    (Algebra.commute_of_mem_adjoin_self hs).symm
```

Mathlib'in teoremi, $f = n + s$ olmak üzere, $f$'nin ürettiği cebirde $n$ ve $s$ verir. Burada `hn` ve `hs`, bunların bu cebirin içinde olduğunu söyler. $f$ ile değişmeli olan bir eleman $f$'nin her polinomuyla değişmelidir. Bunu iki kez kullanırız: $s$, $f$ ile değişmelidir, dolayısıyla $s$, $n$ ile değişmelidir.
:::

::: solution exr:ssla-weyl
$W \subseteq V$ bir alt modül ve $\pi : V \to W$ bir doğrusal izdüşüm olsun. $\varphi|_W = 0$ olan $\varphi \in \operatorname{Hom}(V, W)$'lerin $\mathcal{W}$ uzayı bir alt modüldür: $\varphi \in \mathcal{W}$ ve $w \in W$ için $(x\varphi)(w) = x\varphi(w) - \varphi(xw) = 0$'dır.

$\operatorname{Hom}(V, W)$'de $\delta(x) = x\pi$ koyun. $w \in W$ için $(x\pi)(w) = x\pi(w) - \pi(xw) = xw - xw = 0$'dır. Demek ki $\delta$ bir $L \to \mathcal{W}$ doğrusal dönüşümüdür. $\operatorname{Hom}(V, W)$ bir modül olduğundan $\delta([x, y]) = [x, y]\pi = x(y\pi) - y(x\pi) = x\delta(y) - y\delta(x)$'tir. $\mathcal{W}$ modülü için @prop:ssla-whitehead gereğince öyle bir $\varphi \in \mathcal{W}$ vardır ki bütün $x \in L$ için $x\pi = x\varphi$ olur.

$\psi = \pi - \varphi$ olsun. O zaman bütün $x$'ler için $x\psi = 0$'dır, dolayısıyla $\psi : V \to W$ bir modül homomorfizmasıdır. Ayrıca $\psi|_W = \pi|_W - 0 = \operatorname{id}_W$'dir. Demek ki $V = W \oplus \ker \psi$'dir ve $\ker \psi$ bir alt modüldür.

Metindeki gibi, indirgenemez alt modüllere ayrılma $\dim V$ üzerinden tümevarımla çıkar. Akıl yürütme döngüsel değildir, çünkü @prop:ssla-whitehead önermesinin ispatı yalnızca @lem:ssla-codim-one lemmasını kullanır.
:::

::: solution exr:ssla-preserve-jordan
$L' = \varphi(L)$ olsun ve $\varphi(x) = s + n$, $V$ üzerindeki Jordan-Chevalley ayrışımı olsun. @eq:ssla-ad-parts gereğince $\operatorname{ad} s$ ve $\operatorname{ad} n$, $\operatorname{ad} \varphi(x)$'in $\mathfrak{gl}(V)$ üzerindeki parçalarıdır. Bunlar $\operatorname{ad} \varphi(x)$'in polinomlarıdır, dolayısıyla $L'$'yü $L'$'nün içine götürürler. Demek ki $L'$ üzerinde, $\operatorname{ad} \varphi(x)$'in $L'$'ye kısıtlamasının parçalarıdırlar.

$\operatorname{ad} \varphi(x_s)$ ve $\operatorname{ad} \varphi(x_n)$ operatörleri de $L'$'yü $L'$'nün içine götürür ve toplamları $\operatorname{ad} \varphi(x)$'tir. Birbirleriyle değişmelidirler. Birincisi $L'$ üzerinde köşegenleştirilebilirdir, çünkü $\varphi$, $\operatorname{ad} x_s$'nin özvektörlerinden oluşan bir tabanı, $L'$'yü geren özvektörlere ya da $0$'a gönderir. İkincisi, $\operatorname{ad} x_n$ nilpotent olduğundan $L'$ üzerinde nilpotenttir. Teklik gereğince $\operatorname{ad} s$ ve $\operatorname{ad} \varphi(x_s)$, $L'$ üzerinde aynıdır. Demek ki $a = s - \varphi(x_s)$, $L'$ ile değişmelidir.

$W$, $V$'nin indirgenemez bir alt modülü olsun. $s$ operatörü $\varphi(x)$'in bir polinomudur, dolayısıyla $aW \subseteq W$'dir. $a$, $L'$ ile değişmeli olduğundan $a|_W$'nin her özuzayı bir alt modüldür ve $a|_W$ bir sayıdır. İzi $\operatorname{tr}(\varphi(x)|_W) - \operatorname{tr}(n|_W) - \operatorname{tr}(\varphi(x_s)|_W)$'dir. Birinci ve üçüncü iz, $L = [L, L]$ olduğu için, ikincisi, $n$ nilpotent olduğu için $0$'dır. Demek ki $a|_W = 0$'dır. @thm:ssla-weyl gereğince $V$, indirgenemez alt modüllerin bir toplamıdır, dolayısıyla $a = 0$'dır. Bu, $s = \varphi(x_s)$ ve $n = \varphi(x) - s = \varphi(x_n)$ verir.
:::

::: solution exr:ssla-whitehead
1. $\beta_V$ altındaki dual tabanlarla $u = \sum_i x_i\delta(y_i)$ olsun ve $x \in L$ olsun. $x\delta(y_i) = \delta([x, y_i]) + y_i\delta(x)$ eşitliğini kullanırız:
$$ xu = \sum_i [x, x_i]\delta(y_i) + \sum_i x_i(x\delta(y_i)) = \sum_i [x, x_i]\delta(y_i) + \sum_i x_i\delta([x, y_i]) + \sum_i x_iy_i\delta(x) . $$
$[x, x_i] = \sum_j a_{ij}x_j$ ve $[x, y_i] = -\sum_j a_{ji}y_j$ ile ilk iki toplam $\sum_{i,j} a_{ij}x_j\delta(y_i)$ ve $-\sum_{i,j} a_{ji}x_i\delta(y_j)$'dir. Bunlar birbirini götürür. Üçüncüsü $c_V\delta(x) = \lambda\delta(x)$'tir. @prop:ssla-casimir-scalar gereğince $\lambda = \dim L/\dim V \neq 0$'dır. Demek ki $\delta(x) = x(\lambda^{-1}u)$'dur.
2. $V$ indirgenemez olsun. $V$ aşikâr ise bütün $x, y$'ler için $\delta([x, y]) = 0$'dır. $L = [L, L]$ olduğundan $\delta = 0$'dır ve $v = 0$ işe yarar.

   Şimdi $V$ indirgenemez olsun, aşikâr olmasın ve $K$ etkinin çekirdeği olsun. @lem:kill-split gereğince $K$ ve $K^{\perp}$ idealleriyle $L = K \oplus K^{\perp}$'dir ve $L' = K^{\perp}$ yarı basittir. $V$, $L'$'nün sadık ve indirgenemez bir modülüdür. 1. madde gereğince öyle bir $v \in V$ vardır ki bütün $y \in L'$ için $\delta(y) = yv$ olur. $\delta'(x) = \delta(x) - xv$ dönüşümü $\delta$ ile aynı eşitliği sağlar ve $L'$ üzerinde $0$'dır. $x \in K$ ve $y \in L'$ için $[x, y] = 0$'dır. Demek ki $0 = \delta'([x, y]) = x\delta'(y) - y\delta'(x) = -y\delta'(x)$'tir. Demek ki $L'$, o zaman da $L$, $\delta'(x)$ üzerinde $0$ olarak etki eder. $L$'nin üzerlerinde $0$ olarak etki ettiği vektörler, $V$ olmayan bir alt modül oluşturur, dolayısıyla bu alt modül $0$'dır. Demek ki bütün $x \in L$ için $\delta'(x) = 0$ ve $\delta(x) = xv$'dir.

   Genel $V$ için $\dim V$ üzerinden tümevarım yaparız. $V = 0$ durumu ve $V$'nin indirgenemez olduğu durum bitti. Değilse $U$, $0 \neq U \neq V$ olan bir alt modül olsun. $L$'den $V/U$'ya $x \mapsto \delta(x) + U$ dönüşümü @eq:ssla-cocycle eşitliğini sağlar. Tümevarımla öyle bir $v_1 \in V$ vardır ki bütün $x$'ler için $\delta(x) - xv_1 \in U$ olur. $L$'den $U$'ya $x \mapsto \delta(x) - xv_1$ dönüşümü de @eq:ssla-cocycle eşitliğini sağlar. Tümevarımla bu, $v_2 \in U$ olmak üzere $x \mapsto xv_2$'dir. Demek ki $\delta(x) = x(v_1 + v_2)$'dir.
:::

::: solution exr:ssla-so4
*İndirgenemezlik.* $S = V(m) \otimes V(n)$ ve $W \neq 0$ bir alt modül olsun. $(h, 0)$ ve $(0, h)$ elemanları $v_i \otimes v_j$ tabanında köşegendir ve özdeğer çiftleri $(m - 2i, n - 2j)$'dir. Bu çiftler birbirinden farklıdır. Demek ki $W$'yi $v_i \otimes v_j$ vektörlerinin bazıları gerer (@thm:inv-simultaneous-diagonal). $v_i \otimes v_j \in W$ olsun. $(e, 0)$ elemanı onu, $i \ge 1$ için $0$ olmayan bir katsayıyla, $(m - i + 1)v_{i-1} \otimes v_j$'ye gönderir. $(0, e)$ elemanı aynısını $j$ için yapar. Demek ki $v_0 \otimes v_0 \in W$'dir. O zaman $(f, 0)$ ve $(0, f)$ her $v_i \otimes v_j$'yi verir. Demek ki $W = S$'dir.

*İzomorf olmama.* $(h, 0)$'ın $S$ üzerindeki en büyük özdeğeri $m$, $(0, h)$'ninki $n$'dir. Demek ki modül $m$ ve $n$'yi belirler.

*Her modül.* $V$ indirgenemez bir $L$-modülü olsun. $(a, 0)$ ve $(0, b)$'nin etkileri için $a$ ve $b$ yazarız. $V$'nin, bir $A$-modülü olarak, bir $S = V(m)$'ye izomorf indirgenemez bir alt modülü vardır (@thm:sltw-classification). $H$, $\varphi : S \to V$ $A$-modülü homomorfizmalarının uzayı olsun. $0$ değildir. $b \in B$ ve $\varphi \in H$ için $(b\varphi)(s) = b\varphi(s)$ olsun. $a$ ve $b$, $V$ üzerinde birbiriyle değişmeli olduğu için bu yine $H$'nin içindedir. Demek ki $H$ bir $B$-modülüdür. Şu dönüşüm
$$ \varepsilon : S \otimes H \to V, \qquad \varepsilon(s \otimes \varphi) = \varphi(s) $$
bir $L$-modülü homomorfizmasıdır: $\varepsilon(as \otimes \varphi + s \otimes b\varphi) = \varphi(as) + b\varphi(s) = (a + b)\varphi(s)$. $H' \subseteq H$ indirgenemez bir $B$-alt modülü olsun; o zaman bir $n$ için $H' \cong V(n)$'dir. Birinci kısım gereğince $S \otimes H' \cong V(m) \otimes V(n)$ indirgenemezdir. $\varphi \neq 0$ iken bir $s$ için $\varphi(s) \neq 0$ olduğundan $\varepsilon$ onun üzerinde $0$ değildir. Demek ki $\varepsilon$'un $S \otimes H'$ üzerindeki çekirdeği $0$'dır ve görüntüsü $V$'nin $0$ olmayan bir alt modülüdür. Demek ki görüntü $V$'dir ve $V \cong V(m) \otimes V(n)$'dir.
:::

::: solution exr:ssla-casimir-waerden
$c$'nin $V(m)$ üzerindeki değeri için $\gamma_m = \tfrac12m(m + 2)$ yazarız (@prop:sltw-c-scalar). @prop:ssla-casimir-commutes gereğince $c$, her modül üzerinde $\mathfrak{sl}_2$ ile değişmelidir.

1. $\gamma_m$ ve $\gamma_n$ sayıları farklıdır. $c$, $V/W$ üzerinde $\gamma_n$ olduğundan $(c - \gamma_n)V \subseteq W$'dir ve böylece $V$ üzerinde $(c - \gamma_m)(c - \gamma_n) = 0$'dır. Demek ki $V' = \ker(c - \gamma_m)$ ve $V'' = \ker(c - \gamma_n)$ olmak üzere $V = V' \oplus V''$'dür ve ikisi de alt modüldür. $W \subseteq V'$'dür. $c$, $V/W$ üzerinde $\gamma_n$ olduğundan $c$ operatörünün $V$ üzerinde $\gamma_m$ özdeğeri tam olarak $\dim W$ kez vardır. Demek ki $V' = W$'dir ve $V''$ bir tümleyendir.
2. Önce formül. $hf = f(h - 2)$'den $hf^j = f^j(h - 2j)$ elde ederiz. $k \ge 1$ ve $ev = 0$ için
$$ ef^kv = \sum_{i=0}^{k-1} f^i[e, f]f^{k-1-i}v = \sum_{i=0}^{k-1} f^{k-1}(h - 2(k - 1 - i))v = kf^{k-1}(h - (k - 1))v . $$
$k = m + 1$ için bu, iddiadır.

   $W$ üzerinde ve $V/W$ üzerinde $h$ operatörünün özdeğerleri, her biri bir kez olmak üzere, $m, m - 2, \dots, -m$'dir. Demek ki $V$ üzerinde bunların her biri, genelleştirilmiş özuzayının boyutu $2$ olan bir özdeğerdir ve başka özdeğer yoktur. $E$, $m$ için genelleştirilmiş özuzay olsun. $(h - a - 2)e = e(h - a)$ olduğundan $e$, $a$ için olan genelleştirilmiş özuzayı $a + 2$ için olanın içine götürür. Aynı biçimde $f$ onu $a - 2$ için olanın içine götürür. Demek ki $eE = 0$ ve $f^{m+1}E = 0$'dır. $v \in E$ için formül $f^m(h - m)v = 0$ verir. $h$, $(E + W)/W$ doğrusu üzerinde $m$ olduğundan $(h - m)v$ vektörü $W \cap E$'nin içindedir. Bu uzay, $v_0 \in W \cong V(m)$'nin gerdiği doğrudur ve $f^mv_0 = m!\,v_m \neq 0$'dır. Demek ki $(h - m)v = 0$'dır ve $h$, $E$ üzerinde köşegendir.

   $v \notin W$ olan bir $v \in E$ alın. O zaman $ev = 0$, $hv = mv$ ve $f^{m+1}v = 0$'dır. $U$, $v, fv, \dots, f^mv$'nin gerdiği uzay olsun. $f$ ve $h$ altında değişmezdir. $ef^kv = k(m - k + 1)f^{k-1}v$ formülü gereğince $e$ altında da değişmezdir. Demek ki $U$ bir alt modüldür. $V/W$'deki görüntüsü $0$ değildir, dolayısıyla indirgenemez $V/W$ modülünün tamamıdır. $\dim U \le m + 1 = \dim V/W$ olduğundan $U \to V/W$ dönüşümü bir izomorfizmadır. Demek ki $U \cap W = 0$ ve $V = W \oplus U$'dur.
3. $\dim V$ üzerinden tümevarımla, $V$'nin indirgenemez alt modüllerin bir toplamı olduğunu gösteririz. $V = 0$ için ya da $V$ indirgenemez iken bu geçerlidir. Değilse $W$ indirgenemez bir alt modül olsun. Tümevarımla $V/W$, $W \subseteq V_i \subseteq V$ olmak üzere $V_i/W$ indirgenemez alt modüllerinin toplamıdır. @thm:sltw-classification gereğince $W$ ve $V_i/W$, $V(m)$ ve $V(n)$ modüllerine izomorftur. 1. ve 2. madde gereğince, $U_i \cong V_i/W$ indirgenemez olmak üzere $V_i = W \oplus U_i$'dir. Demek ki $V = W + \sum_i U_i$, indirgenemez alt modüllerin bir toplamıdır. O zaman @thm:ssm-equivalent gereğince $V$'nin her alt modülünün bir tümleyeni vardır.
:::

::: solution exr:ssla-weyl-su2
1. $(\ ,\ )$, $V$ üzerinde herhangi bir Hermitsel iç çarpım olsun ve şunu koyun:
$$ \langle v, w \rangle = \int (\Phi(g^{-1})v, \Phi(g^{-1})w)\,dg . $$
İntegralin altındaki fonksiyon süreklidir. Form, $(\ ,\ )$ gibi, bir değişkende doğrusal, ötekinde eşlenik doğrusaldır. $v \neq 0$ için $(\Phi(g^{-1})v, \Phi(g^{-1})v)$ fonksiyonu, kompakt $G$ grubu üzerinde pozitif ve süreklidir. Demek ki bir $\epsilon > 0$ sayısından küçük değildir ve $\langle v, v \rangle \ge \epsilon$'dur. Demek ki bu bir iç çarpımdır. $F(g)$, $v$ ve $w$ için integralin altındaki fonksiyon olsun. $u \in G$ için $\Phi(g^{-1})\Phi(u) = \Phi((u^{-1}g)^{-1})$'dir. Demek ki $\langle \Phi(u)v, \Phi(u)w \rangle = \int F(u^{-1}g)\,dg = \int F(g)\,dg = \langle v, w \rangle$'dir.
2. $x \in \mathfrak{su}_2$ olsun. O zaman gerçek $t$ için $\exp(tx) \in G$ ve $\langle \exp(tx_V)v, \exp(tx_V)w \rangle = \langle v, w \rangle$'dir. $t = 0$'daki türev şudur:
$$ \langle xv, w \rangle + \langle v, xw \rangle = 0 . $$
Demek ki $x_V$ çarpık Hermitseldir. $W$, $V$'nin bir alt modülü ve $W^{\perp}$, onun $\langle\ ,\ \rangle$ için ortogonal uzayı olsun. $v \in W^{\perp}$, $w \in W$ ve $x \in \mathfrak{su}_2$ için, $xw \in W$ olduğundan $\langle xv, w \rangle = -\langle v, xw \rangle = 0$'dır. Demek ki $xW^{\perp} \subseteq W^{\perp}$'dir. $W^{\perp}$ uzayı karmaşık bir alt uzaydır, dolayısıyla $ix$ altında da değişmezdir. @eq:ssla-su2 gereğince $\mathfrak{sl}_2(\mathbb{C})$ altında değişmezdir. Demek ki $W^{\perp}$, $W$'nin bir tümleyenidir.
3. $ih = \operatorname{diag}(i, -i)$ matrisi $\mathfrak{su}_2$'nin içindedir. Demek ki $ih_V$ çarpık Hermitseldir ve $h_V$ Hermitseldir. Hermitsel bir operatör köşegenleştirilebilirdir ve özdeğerleri gerçektir. Ayrıca $G$'de $\exp(2\pi ih) = \operatorname{diag}(e^{2\pi i}, e^{-2\pi i}) = I$'dır, dolayısıyla $\exp(2\pi ih_V) = \Phi(I) = \operatorname{id}$'dir. $a$, $h_V$'nin bir özdeğeri ise $e^{2\pi ia} = 1$'dir. Demek ki $a$ bir tam sayıdır.
:::
