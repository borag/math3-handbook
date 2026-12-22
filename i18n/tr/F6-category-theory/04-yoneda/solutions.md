---
title: Çözümler
source: content/F6-category-theory/04-yoneda/solutions.md
source_hash: "7e7d6f42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:yon-cayley
1. $\lambda_1$, $h$'yi $1 + h$'ye gönderir, bu yüzden $(0\,1\,2\,3)$ devridir.
2. Sağdan çarpma $\rho_s \colon h \mapsto h s$. Her $\lambda_g$ ile değişmelidir, çünkü $g (h s) = (g h) s$. $\rho_s = \lambda_g$ olsaydı $g = \lambda_g(1) = \rho_s(1) = s$ olurdu, ama $\rho_s(t) = t s$ ile $\lambda_s(t) = s t$ farklıdır, çünkü $s$ ile $t$ birbiriyle değişmeli değildir.
3. $\mathord{\downarrow} 6 = \{1, 2, 3, 6\}$. $\{1, 2, 3\}$ aşağı kümesinin en büyük elemanı yoktur, bu yüzden hiçbir $x$ için $\mathord{\downarrow} x$ değildir.
:::

::: answer chk:yon-representable
1. $A = \{0, 1\} \times \{0, 1\}$ olsun. $\chi \colon X \to A$ fonksiyonunu $(\chi^{-1}(\{1\} \times \{0, 1\}), \chi^{-1}(\{0, 1\} \times \{1\}))$ ikilisine gönderin. Bu birebir örtendir, çünkü $A$'ya giden bir fonksiyon $\{0, 1\}$'e giden iki fonksiyondan oluşan bir ikilidir ve @prop:yon-power-set gereğince bunların her biri bir alt kümedir. Doğallık, o ispattakiyle aynı nedenle sağlanır: $(\chi \circ f)^{-1}(B) = f^{-1}(\chi^{-1}(B))$.
2. $\operatorname{Hom}(-, 0)$ tek bir köşeye, $1_0$'a sahiptir ve ayrıtı yoktur, çünkü $\operatorname{Hom}(1, 0)$ boştur. $\operatorname{Hom}(-, 1)$'in $u$ ve $v$ olmak üzere iki köşesi ve $1_1 \circ u = u$ köşesinden $1_1 \circ v = v$ köşesine giden bir ayrıtı, $1_1$ vardır.
3. $\{0, 1\}$'in $1_{\{0, 1\}}^{-1}(1) = \{1\}$ alt kümesi ve $S$'nin $\{1\}$ açık kümesi.
:::

::: answer chk:yon-lemma
1. $\alpha^S_{\{a, b\}}(f) = \mathcal{P}(f)(S) = f^{-1}(\{1, 2\}) = \{a\}$.
2. İki tane, $F$'nin her ayrıtı için bir tane, çünkü $|F(1)| = 2$. $\operatorname{Hom}(-, 1)$'in ayrıtı ilmeklerden birine gider, iki köşe de tek köşeye gider.
3. A4, @prop:pring-universal gereğince $U$ unutkan funktörü $\mathbb{Z}[x]$ tarafından temsil edilir. Bu yüzden $U \Rightarrow U$ doğal dönüşümleri $U(\mathbb{Z}[x]) = \mathbb{Z}[x]$ kümesinin elemanlarıyla eşleşir. $p$ polinomu, her halkada $r \mapsto p(r)$ fonksiyonunu verir. Sayılabilir sonsuz tane dönüşüm vardır.
:::

::: answer chk:yon-embedding
1. $\mathsf{y}(1)(0) = \{0 \to 1\}$, $\mathsf{y}(1)(1) = \{1_1\}$ ve $\mathsf{y}(1)(2) = \varnothing$. $0 \le 1$ için fonksiyon $1_1$'i $0 \to 1$'e gönderir, $1 \le 2$ ve $0 \le 2$ için fonksiyonlar boş fonksiyonlardır.
2. $\mathsf{y}(1) = \lambda_1$, $h$'yi $1 + h$'ye gönderir, yani $0 \mapsto 1 \mapsto 2 \mapsto 0$. Her sağdan çarpmayla değişmelidir, çünkü $1 + (h + g) = (1 + h) + g$.
3. $\lambda_m(h) = m h$ olmak üzere $m \mapsto \lambda_m$ fonksiyonu bir monoid homomorfizmasıdır ve $\lambda_m(1) = m$ olduğundan birebirdir. Görüntüsü, $M \to M$ fonksiyonlarından oluşan bir monoiddir. Bu fonksiyonların birebir örten olması gerekmez: $(\mathbb{Z}, \cdot)$ monoidinde $\lambda_0$ her elemanı $0$'a gönderir.
:::

::: answer chk:yon-universal
1. Evrensel elemanı $(R[x, y], (\iota, x, y))$ olan $S \mapsto \operatorname{Hom}(R, S) \times S \times S$ funktörü.
2. Evet: her $T \subseteq Y$ alt kümesi, tek bir $f \colon Y \to \{0, 1\}$ fonksiyonu için $f^{-1}(\{0\})$'dır; bu fonksiyon $T$ üzerinde $0$, $T$ dışında $1$ olan fonksiyondur. $h$ izomorfizması $h^{-1}(\{1\}) = \{0\}$ özelliğine sahiptir, yani $h$, $0$ ile $1$'in yerini değiştiren fonksiyondur.
3. $\mathsf{Set}$ üzerindeki $Z \mapsto \operatorname{Hom}(Z, X) \times \operatorname{Hom}(Z, Y)$ ön demetinin $(X \times Y, (p_1, p_2))$ evrensel elemanı. Bir $Z \to X \times Y$ fonksiyonu iki koordinatıyla belirlenir.
:::

::: answer chk:yon-elements
1. $(1, 1_1)$ ayrıtı. $(0, u)$ köşesinden ona giden tek bir morfizma, $u$ vardır; $(0, v)$ köşesinden de tek bir morfizma, $v$ vardır. Kendisinden yalnızca birim morfizma vardır.
2. Her $(G, g)$ nesnesi için, $f(1) = g$ olan tek bir $f \colon \mathbb{Z} \to G$ homomorfizması vardır: $f(n) = g^n$.
3. $\mathbb{Z}/4$'ün kendi üzerindeki etkisinde dört nesne de sondur. $\{0, 1\}$ üzerindeki etkide hiçbiri değildir: her noktanın sabitleyeni $\{0, 2\}$'dir, bu yüzden her $y$, iki $g$ elemanı için $x \cdot g$ biçimindedir.
:::

::: answer chk:yon-compute
1. Beş: $(0, u)$, $(0, v)$ ve $(1, 1_1)$ nesnelerinin üç birim morfizması ile $(1, 1_1)$'e giden $u$ ve $v$ morfizmaları.
2. Her $F(0) \to F(0)$ fonksiyonunu ve her $F(1) \to F(1)$ fonksiyonunu dener, yani $m^m \cdot n^n$ aile.
:::

## Alıştırmalar

::: solution exr:yon-abelian
$f \colon \mathbb{Z} \to A$ homomorfizması $f(1)$ ile belirlenir, çünkü $f(n) = n f(1)$; her $a \in A$ da $n \mapsto n a$ homomorfizmasını verir. Böylece $f \mapsto f(1)$, birebir örten bir $\operatorname{Hom}(\mathbb{Z}, A) \to A$ fonksiyonudur. Bu fonksiyon doğaldır: $\varphi \colon A \to B$ için $\varphi \circ f$ homomorfizması $\varphi(f(1))$'e gider. Dolayısıyla $(\mathbb{Z}, 1)$ bir evrensel elemandır. $(\mathbb{Z}, -1)$ de öyledir: her $a$, tek bir $f$ için $f(-1)$'dir, yani $f(n) = -n a$.
:::

::: solution exr:yon-products-of-sets
$1 = \{\ast\}$ olsun. Bir $f \colon 1 \to X$ fonksiyonu $f(\ast)$ ile belirlenir ve $g \circ f$, $g(f(\ast))$'a gider; bu yüzden $(1, \ast)$, birim funktörün bir evrensel elemanıdır. $2 = \{0, 1\}$ olsun. Bir $f \colon 2 \to X$ fonksiyonu $(f(0), f(1))$ ikilisiyle belirlenir ve $g \circ f$, $(g(f(0)), g(f(1))) = (g \times g)(f(0), f(1))$'e gider. Dolayısıyla $(2, (0, 1))$, $X \mapsto X \times X$ funktörünün bir evrensel elemanıdır.
:::

::: solution exr:yon-empty-presheaf
$E$ temsil edilebilir değildir. Her $A$ kümesi için $\operatorname{Hom}(\varnothing, A)$ hom-kümesinin bir elemanı, boş fonksiyon vardır; ama $E(\varnothing)$ boştur. $F$ ön demeti, tek elemanlı bir $1$ kümesi tarafından temsil edilir: her $X$ için $\operatorname{Hom}(X, 1)$'in tek bir elemanı vardır ve her $\{0\} \to \{0\}$ fonksiyonu birim fonksiyondur, bu yüzden birebir örten fonksiyonlar doğaldır. Evrensel eleman $(1, 0)$'dır.
:::

::: solution exr:yon-down-set-representable
@def:yon-universal-element gereğince, $(x, \ast)$ ikilisinin $D$'nin bir evrensel elemanı olması için, $D(y) \ne \varnothing$ olan her $y$ için tek bir $y \to x$ morfizması olmalı, $D(y) = \varnothing$ olduğunda hiç olmamalıdır. Bir kısmi sıralı kümede en çok bir $y \to x$ morfizması vardır, bu yüzden koşul şunu söyler: ancak ve ancak $y \le x$ ise $y \in D$ olur. Yani $x \in D$, $D = \mathord{\downarrow} x$ ve $x$, $D$'nin en büyük elemanıdır. Tersine, $x$ aşağı kümesi $D$'nin en büyük elemanıysa $D = \mathord{\downarrow} x$ ve $(x, \ast)$ evrenseldir. @prop:yon-universal gereğince $D$, yalnızca ve yalnızca bu durumda temsil edilebilirdir.
:::

::: solution exr:yon-power-units
@prop:yon-ring-units gereğince $U$, evrensel elemanı $x$ olan $A = \mathbb{Z}[x, x^{-1}]$ tarafından temsil edilir. @cor:yon-covariant gereğince $U \Rightarrow U$ doğal dönüşümleri $A$'nın tersinir elemanlarıyla eşleşir ve $w$ tersinir elemanı, $u$'yu $\varphi_u(w)$'ye gönderen dönüşümü verir; burada $\varphi_u \colon A \to R$, $\varphi_u(x) = u$ olan homomorfizmadır.

$A$'nın tersinir elemanları, $n \in \mathbb{Z}$ için $\pm x^n$'dir. Bir tersinir elemanı $g \in \mathbb{Z}[x]$ ve $g(0) \ne 0$ olmak üzere $f = x^a g$ biçiminde, tersini de aynı biçimde $x^b k$ olarak yazın. O zaman $\mathbb{Z}[x]$ içinde $g k = x^{-a-b}$ olur ve $g(0) k(0) \ne 0$ olduğundan $a + b = 0$ ve $g k = 1$ çıkar. $\mathbb{Z}[x]$'in tersinir elemanları $\pm 1$'dir, yani $f = \pm x^a$.

Dolayısıyla doğal dönüşümler, $n \in \mathbb{Z}$ için $u \mapsto u^n$ ve $u \mapsto -u^n$'dir. İlkleri her halkada bir grup homomorfizmasıdır, çünkü halkalar değişmelidir. İkinciler değildir: $\mathbb{Q}$ halkasında $1$'i $-1$'e gönderirler.
:::

::: solution exr:yon-idempotents
$A = \mathbb{Z}[x]/(x^2 - x)$ olsun. A4, @prop:pring-universal gereğince bir $\mathbb{Z}[x] \to R$ homomorfizması $x$'in görüntüsü $e$ ile belirlenir ve her $e$ ortaya çıkar. A4, @prop:rquo-universal gereğince bu homomorfizma, ancak ve ancak $x^2 - x$'i $0$'a gönderiyorsa, yani $e^2 = e$ ise $A$ üzerinden çarpanlanır. Böylece $\varphi \mapsto \varphi(x)$, $\operatorname{Hom}(A, R)$'den $R$'nin idempotent elemanlarına birebir örten bir fonksiyondur. Bu fonksiyon doğaldır, çünkü @prop:yon-ring-units önermesinin ispatındaki gibi $\psi \circ \varphi$, $\psi(\varphi(x))$'e gider.

$p \mapsto (p(0), p(1))$ ile verilen $\mathbb{Z}[x] \to \mathbb{Z} \times \mathbb{Z}$ homomorfizması örtendir, çünkü $a + (b - a) x$, $(a, b)$'ye gider. Çekirdeği $(x^2 - x)$ idealidir: $p$'yi monik $x^2 - x$ polinomuna bölerek $p = (x^2 - x) q + c + d x$ elde edin. O zaman $p(0) = c$ ve $p(1) = c + d$ olur; ikisi de ancak ve ancak $c = d = 0$ ise sıfırdır. Birinci izomorfizma teoremi $A \cong \mathbb{Z} \times \mathbb{Z}$ verir.
:::

::: solution exr:yon-equivalence-relations
1. $\sim$, $X$ üzerinde bir denklik bağıntısı ise, $f(y) \sim f(y')$ bağıntısı $y$ ve $y'$ için yansıyan, simetrik ve geçişkendir, yani $Q(f)(\sim)$, $Y$ üzerinde bir denklik bağıntısıdır. Birim fonksiyon için $Q(1_X)(\sim) = {\sim}$. $g \colon Z \to Y$ için hem $Q(f \circ g)(\sim)$ hem $Q(g)(Q(f)(\sim))$, $z$ ile $z'$'yi ancak ve ancak $f(g(z)) \sim f(g(z'))$ ise ilişkilendirir.
2. $Q \cong \operatorname{Hom}(-, A)$ olsun. Tek elemanlı bir kümenin tek bir denklik bağıntısı vardır ve $\operatorname{Hom}(\{0\}, A)$ kümesinin $|A|$ elemanı vardır, yani $|A| = 1$. O zaman $\operatorname{Hom}(\{0, 1\}, A)$ kümesinin bir elemanı olur, ama $\{0, 1\}$ kümesinin iki denklik bağıntısı vardır. Bu bir çelişkidir.
:::

::: solution exr:yon-down-set-meets
1. Her $z$ için, en büyük alt sınırın tanımına göre $z \le x \wedge y$ önermesi, $z \le x$ ve $z \le y$ ile aynıdır. Bu yüzden ancak ve ancak $z \in \mathord{\downarrow} x \cap \mathord{\downarrow} y$ ise $z \in \mathord{\downarrow} (x \wedge y)$ olur.
2. $\mathord{\downarrow} 4 \cup \mathord{\downarrow} 6 = \{1, 2, 4\} \cup \{1, 2, 3, 6\} = \{1, 2, 3, 4, 6\}$ ve $\mathord{\downarrow} 12$, altı bölenin hepsidir. $4$ ile $6$'nın en küçük üst sınırı $12$'dir ve birleşimde $12$ yoktur.
:::

::: solution exr:yon-closed-sets
Sürekli bir $\chi \colon X \to S$ dönüşümünü $\chi^{-1}(0)$'a gönderin. Bu küme, açık olan $\chi^{-1}(1)$'in tümleyenidir, yani kapalıdır. Kapalı bir $Z$ kümesi, tek bir sürekli $\chi$ için $\chi^{-1}(0)$'dır; bu $\chi$, $U = X \setminus Z$ olmak üzere @prop:yon-sierpinski önermesindeki $\chi_U$ fonksiyonudur. Birebir örten fonksiyonlar doğaldır, çünkü $(\chi \circ f)^{-1}(0) = f^{-1}(\chi^{-1}(0))$. Evrensel eleman $(S, \{0\})$'dır, yani kapalı noktadır.

$U \mapsto X \setminus U$ fonksiyonları açık kümelerden kapalı kümelere birebir örten fonksiyonlardır ve bir doğal izomorfizma oluşturur, çünkü $f \colon Y \to X$ için $f^{-1}(X \setminus U) = Y \setminus f^{-1}(U)$.
:::

::: solution exr:yon-covariant-power-set
Görüntünün görüntüsü bileşkenin görüntüsüdür, $g(f(S)) = (g \circ f)(S)$ ve $1_X(S) = S$, yani $\mathcal{P}_\ast$ bir funktördür. $\mathcal{P}_\ast \cong \operatorname{Hom}(A, -)$ olsun. $\mathcal{P}_\ast(\varnothing) = \{\varnothing\}$ kümesinin tek bir elemanı vardır, bu yüzden $\operatorname{Hom}(A, \varnothing)$ kümesinin tek bir elemanı vardır ve $A = \varnothing$ olur. Ama $\operatorname{Hom}(\varnothing, \{0\})$ kümesinin tek bir elemanı, $\mathcal{P}_\ast(\{0\})$ kümesinin ise iki elemanı vardır. Bu bir çelişkidir.
:::

::: solution exr:yon-covariant-direct
$\theta(\alpha) = \alpha_X(1_X)$ olsun. $x \in G(X)$ için, $f \colon X \to Y$ olmak üzere $\alpha^x_Y(f) = G(f)(x)$ olsun. Bu doğaldır: $g \colon Y \to Z$ için $\alpha^x_Z(g \circ f) = G(g \circ f)(x) = G(g)(G(f)(x)) = G(g)(\alpha^x_Y(f))$. O zaman $\theta(\alpha^x) = G(1_X)(x) = x$. Tersine, $\alpha$ doğal ve $f \colon X \to Y$ olsun. $f$'nin doğallık karesi $1_X$'e uygulanınca $\alpha_Y(f \circ 1_X) = G(f)(\alpha_X(1_X))$ verir, yani $\alpha = \alpha^{\theta(\alpha)}$. Böylece $\theta$ ile $x \mapsto \alpha^x$ birbirinin tersi olan birebir örten fonksiyonlardır.
:::

::: solution exr:yon-truth-values
1. $D$, $F(x) \ne \varnothing$ olan $x$'lerin kümesi olsun. $y \le x$ ve $F(x) \ne \varnothing$ ise $F$ bir $F(x) \to F(y)$ fonksiyonu verir, yani $F(y) \ne \varnothing$. Böylece $D$ bir aşağı kümedir. $D$'nin $D$ üzerinde $\{\ast\}$ olan ön demeti $F$'ye izomorftur, çünkü tek elemanlı kümeler arasındaki fonksiyonlar birebir örtendir ve bunların her karesi değişmelidir.
2. Bir doğal dönüşüm, her $x$'te bir $F(x) \to G(x)$ fonksiyonu ister. Böyle bir fonksiyon ancak ve ancak $F(x) = \varnothing$ ya da $G(x) \ne \varnothing$ ise vardır ve tektir, çünkü $G(x)$'in en çok bir elemanı vardır. Aynı nedenle her kare değişmelidir. Bu yüzden $D_F \subseteq D_G$ ise bir doğal dönüşüm vardır, değilse yoktur.
3. Her $\mathsf{y}(x)$'in her kümede en çok bir elemanı vardır ve aşağı kümesi $\mathord{\downarrow} x$'tir. @thm:yon-embedding gereğince $\operatorname{Hom}(x, x')$ ile $\mathsf{y}(x) \Rightarrow \mathsf{y}(x')$ doğal dönüşümleri arasında birebir örten bir fonksiyon vardır. Madde 2'ye göre bir taraf ancak ve ancak $x \le x'$ ise, öbür taraf ancak ve ancak $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$ ise boş değildir.
:::

::: solution exr:yon-frac-direct
$j \colon R \to \operatorname{Frac} R$, $a \mapsto a/1$ olsun. $K$'nin özelliği $j$'ye uygulanınca $\Phi \circ \iota = j$ olan bir $\Phi \colon K \to \operatorname{Frac} R$ verir. A4, @thm:idom-universal, $\iota$'ya uygulanınca $\Psi \circ j = \iota$ olan bir $\Psi \colon \operatorname{Frac} R \to K$ verir. O zaman $\Phi \circ \Psi \circ j = j$. $\operatorname{Frac} R$'nin birim homomorfizması da bunu sağlar, bu yüzden A4, @thm:idom-universal içindeki teklik $\Phi \circ \Psi = 1$ verir. Aynı biçimde $\Psi \circ \Phi \circ \iota = \iota$ ve $K$'nin özelliğindeki teklik $\Psi \circ \Phi = 1$ verir. Böylece $\Phi$, $\iota(a)$'yı $a/1$'e gönderen bir izomorfizmadır. Böyle her izomorfizma $\Phi \circ \iota = j$ sağlar, yani tektir.

@thm:yon-unique teoreminin ispatında $\Phi \circ \Psi$ ve $\Psi \circ \Phi$ bileşkeleri $\gamma = (\alpha^b)^{-1} \circ \alpha^a$ ve tersinde gizlidir; teklik adımları ise $\alpha^b_A$'nın birebir olması ve @cor:yon-iso sonucudur.
:::

::: solution exr:yon-abelian-elements
1. Nesneler, bir değişmeli grup ile bir elemandan oluşan $(A, a)$ ikilileridir. $(A, a) \to (B, b)$ morfizması $f(a) = b$ olan bir $f$ homomorfizmasıdır ve bileşke, homomorfizmaların bileşkesidir.
2. @thm:yon-elements gereğince başlangıç nesneleri evrensel elemanlardır. $(A, a)$, ancak ve ancak her $(B, b)$ için $f(a) = b$ olan tek bir $f$ var ise bir başlangıç nesnesidir. Bu $(\mathbb{Z}, 1)$'e uygulanınca, @thm:yon-unique ve @exr:yon-abelian ile $a$'yı $1$'e gönderen bir $A \to \mathbb{Z}$ izomorfizması verir. Demek ki başlangıç nesneleri, sonsuz devirli bir grup ile bir üretecin ikilileridir; bunların arasında $(\mathbb{Z}, 1)$ ve $(\mathbb{Z}, -1)$ vardır. Bunların herhangi ikisi arasında tek bir izomorfizma vardır: bir üreteci ötekine gönderen homomorfizma.
3. $(T, t)$ bir son nesne olsun. $(0, 0)$'dan tek bir morfizma vardır, bu yüzden $t = 0$. $(\mathbb{Z}, 0) \to (T, 0)$ morfizmaları $\mathbb{Z} \to T$ homomorfizmalarının hepsidir ve sayıları $|T|$'dir, yani $|T| = 1$. Tersine, tek elemanı $t$ olan bir gruba her nesneden tek bir morfizma vardır. Dolayısıyla son nesneler, tek elemanlarıyla birlikte aşikâr gruplardır.
:::

::: solution exr:yon-ext
1. $q$ örtendir ve çekirdeği $p$ elemanlı $i(\mathbb{Z}/p)$'dir, yani $|E| = p \cdot p$. A3, @thm:fab-structure gereğince $E$, $\mathbb{Z}/p^2$ ya da $\mathbb{Z}/p \times \mathbb{Z}/p$'dir.
2. $E = \mathbb{Z}/p \times \mathbb{Z}/p$ olsun. $e_1 = i(1)$ alın ve $q(e_2) = 1$ olan bir $e_2$ seçin. O zaman $e_1$ ve $e_2$, $E$'nin $\mathbb{F}_p$ üzerinde bir tabanıdır ve onları $(1, 0)$ ile $(0, 1)$'e gönderen doğrusal dönüşüm, $i(x) = (x, 0)$ ve $q(x, y) = y$ olan genişlemeye bir denkliktir. Dolayısıyla bu genişlemeler tek bir sınıf oluşturur.

$E = \mathbb{Z}/p^2$ olsun. $p$ mertebeli elemanlar $c \not\equiv 0$ için $c p$ katlarıdır, yani $a \in (\mathbb{Z}/p)^{\times}$ için $i(1) = a p$. $q$ homomorfizması, $\mathbb{Z}/p$'de $b \ne 0$ olmak üzere $q(1) = b$'dir ve çekirdeği istendiği gibi $p \mathbb{Z}/p^2$'dir. Bir $E \to E$ izomorfizması, $\mathbb{Z}/p^2$'nin bir tersinir elemanı $u$ için $x \mapsto u x$'tir. Bu, $(a, b)$'den $(a', b')$'ye ancak ve ancak $p$ modülünde $a' = u a$ ve $b = u b'$ ise bir denkliktir. Dolayısıyla $(\mathbb{Z}/p)^{\times}$ içindeki $a b$ çarpımı değişmez ve aynı çarpıma sahip iki ikili, $u \equiv a'/a$ ile denktir. Bu $p - 1$ sınıf verir. Farklı $E$ gruplu genişlemeler denk değildir. Böylece $1 + (p - 1) = p$ sınıf vardır.
:::

::: solution exr:yon-enriched
1. $M = F(\ast)$ ve $m \cdot a = F(a)(m)$ olsun. Bir ön demet bileşkeleri tersine çevirir, bu yüzden $(m \cdot a) \cdot b = F(b)(F(a)(m)) = F(a b)(m) = m \cdot (a b)$ ve $m \cdot 1 = m$. Her $F(a)$ doğrusaldır ve $F$, $a$'da doğrusaldır, yani etki çift doğrusaldır. Bu, sağ bir $A$-modülüdür. $\operatorname{Hom}(-, \ast)$ içinde $a$'nın fonksiyonu $h$'yi $h \circ a = h a$'ya gönderir; bu, sağdan çarpmadır.
2. Modül homomorfizmalarının toplamı ve skaler katı da modül homomorfizmasıdır, bu yüzden bir vektör uzayı oluştururlar ve $\varphi \mapsto \varphi(1)$ doğrusaldır. Bir modül homomorfizması $\varphi(a) = \varphi(1 \cdot a) = \varphi(1) \cdot a$ sağlar, yani $\varphi(1)$ ile belirlenir. Her $m$, $a \mapsto m \cdot a$ homomorfizmasını verir ve bu, $m \cdot (a b) = (m \cdot a) \cdot b$ olduğundan etkiye uyar. Böylece bu fonksiyon doğrusaldır ve birebir örtendir.
3. $M = A$ için $a$'nın homomorfizması $\lambda_a \colon h \mapsto a h$'dir. O zaman $\lambda_a \circ \lambda_b = \lambda_{a b}$ ve $\lambda_1 = 1$, yani $a \mapsto \lambda_a$, sağ $A$-modüllerinin $A \to A$ homomorfizmaları üzerine bir cebir izomorfizmasıdır.
:::

::: solution exr:yon-graph-compute
1. @thm:yon-lemma gereğince $|F(0)| = 2$ ve $|F(1)| = 3$ tane vardır ve `Nats` $2$ ile $3$'ü bulur.
2. Ayrıtlara $e_0 \colon 0 \to 1$, $e_1 \colon 1 \to 0$ ve $e_2 \colon 1 \to 1$ deyin. Bir çizge dönüşümü her ayrıtı, uçlarının görüntüleri arasındaki bir ayrıta gönderir. İki köşeyi de sabit bırakırsa her ayrıtı aynı uçlara sahip tek ayrıta gönderir, yani birim dönüşümdür. İki köşeyi de $1$'e gönderirse her ayrıtı $e_2$ ilmeğine gönderir ve bu bir dönüşümdür. İki köşeyi de $0$'a gönderirse $e_2$ ilmeğinin görüntüsü olmaz, çünkü $0$'da ilmek yoktur. Köşelerin yerini değiştirirse $e_2$ yine görüntüsüz kalır. Yani $2$ dönüşüm vardır.
3. Nesneler $2$ köşe ve $3$ ayrıttır. Morfizmalar $5$ birim morfizma ve her ayrıt için kaynağından gelen $u$ ile hedefinden gelen $v$ morfizmasıdır, yani $5 + 6 = 11$. @ex:yon-elements örneğindeki gibi hiçbir nesne son değildir. $e_1$ ve $e_2$ ayrıtlarını silin: çizge $\operatorname{Hom}(-, 1)$ olur ve $e_0$ ayrıtı son nesne olur.
:::

::: solution exr:yon-lean-iso
Yoneda gömmesi tam sadıktır, bu yüzden `Yoneda.fullyFaithful` için `preimageIso` izomorfizmayı verir:

```lean
import Mathlib.CategoryTheory.Yoneda
open CategoryTheory

example {C : Type*} [Category C] (X Y : C) (e : yoneda.obj X ≅ yoneda.obj Y) : X ≅ Y :=
  Yoneda.fullyFaithful.preimageIso e
```

Bu izomorfizmanın $X \to Y$ morfizması `e.hom.app (op X) (𝟙 X)` olarak verilir. Bu, @cor:yon-iso sonucunun ispatındaki $h$ morfizmasıdır; @cor:yon-hom gereğince `e.hom` doğal dönüşümünün $1_X$'teki değeridir.
:::
