---
title: Funktörler ve dönüşümler
source: content/F14-monoidal-categories/01-monoidal-categories/05-mnct-functors.md
source_hash: "e6cfb266"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Temsillerden vektör uzaylarına giden unutkan funktör tensör çarpımını korur. Vektör uzaylarından kümelere giden unutkan funktör ise korumaz: bir tensör bir ikili değildir. Ama her $(v, w)$ ikilisi bir $v \otimes w$ tensörü verir. Tek yönde böyle bir dönüşüm çoğu zaman yeterlidir.

## Gevşek, oplax ve güçlü

@def:mcc-monoidal-functor tanımını hatırlayalım. Gevşek bir monoidal funktör $(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$, bir $\varphi_{A, B} \colon F(A) \otimes F(B) \to F(A \otimes B)$ doğal dönüşümüne ve bir $\varphi_0 \colon I \to F(I)$ morfizmasına sahiptir ve şunlar sağlanır:
$$ F(\alpha_{A, B, C}) \circ \varphi_{A \otimes B, C} \circ (\varphi_{A, B} \otimes 1) = \varphi_{A, B \otimes C} \circ (1 \otimes \varphi_{B, C}) \circ \alpha_{F(A), F(B), F(C)} , $$ {#eq:mnct-lax-assoc}
$$ F(\lambda_A) \circ \varphi_{I, A} \circ (\varphi_0 \otimes 1) = \lambda_{F(A)} , \qquad F(\rho_A) \circ \varphi_{A, I} \circ (1 \otimes \varphi_0) = \rho_{F(A)} . $$ {#eq:mnct-lax-unit}
@fig:mnct-lax bunları gösteriyor. $\varphi_0$ ve bütün $\varphi_{A, B}$ dönüşümleri izomorfizma ise funktör güçlü monoidaldir ve buna *monoidal funktör* deriz. Bazı kitaplar bu sözcükleri gevşek olanlar için kullanır.

::: figure fig:mnct-lax {fig=f14-mnct-lax width=0.95}
Gevşek bir monoidal funktör $F$'nin eşitlikleri; $F(A)$ yerine $FA$ ve $A \otimes B$ yerine $AB$ yazılmıştır. Solda: üç çarpan. $(FA \, FB) FC$ nesnesinden $F(A(BC))$ nesnesine giden iki yol aynı sonucu verir. Sağda: birim. $F(IA)$ üzerinden giden yol, $FA$'nın birim izomorfizmasını verir. Oplax bir funktörde $\varphi$ ve $\varphi_0$ okları öbür yöndedir.
:::

::: definition def:mnct-oplax (Oplax monoidal funktör)
$\mathcal{C}$ ve $\mathcal{D}$ monoidal kategoriler olsun. Bir **oplax monoidal funktör** (oplax monoidal functor) $(F, \psi, \psi_0) \colon \mathcal{C} \to \mathcal{D}$, bir $F$ funktöründen, bir $\psi_{A, B} \colon F(A \otimes B) \to F(A) \otimes F(B)$ doğal dönüşümünden ve bir $\psi_0 \colon F(I) \to I$ morfizmasından oluşur; bunlar şu eşitlikleri sağlar:
$$ \alpha_{F(A), F(B), F(C)} \circ (\psi_{A, B} \otimes 1) \circ \psi_{A \otimes B, C} = (1 \otimes \psi_{B, C}) \circ \psi_{A, B \otimes C} \circ F(\alpha_{A, B, C}) , $$ {#eq:mnct-oplax-assoc}
$$ \lambda_{F(A)} \circ (\psi_0 \otimes 1) \circ \psi_{I, A} = F(\lambda_A) , \qquad \rho_{F(A)} \circ (1 \otimes \psi_0) \circ \psi_{A, I} = F(\rho_A) . $$ {#eq:mnct-oplax-unit}
:::

Bir monoidal kategorinin karşıt kategorisi $\mathcal{C}^{\mathrm{op}}$, aynı çarpımla ve $\alpha^{-1}$, $\lambda^{-1}$ ve $\rho^{-1}$ ters dönüşümleriyle monoidaldir. Oplax bir $\mathcal{C} \to \mathcal{D}$ funktörü, gevşek bir $\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$ funktörüyle aynı şeydir. Böylece gevşek funktörler hakkındaki her önerme, oplax funktörler hakkında bir önerme verir. $\varphi$ ve $\varphi_0$ izomorfizma ise, $(F, \varphi, \varphi_0)$ ancak ve ancak $(F, \varphi^{-1}, \varphi_0^{-1})$ oplax ise gevşektir.

::: example ex:mnct-functors (Dört funktör)
1. *Temsiller.* Unutkan funktör $\operatorname{Rep}_K(G) \to \mathsf{Vect}_K$ monoidaldir. Burada $\varphi$ ve $\varphi_0$ birim dönüşümlerdir. Dereceleri unutan $\mathsf{Vect}_K(G) \to \mathsf{Vect}_K$ funktörü de aynı şekilde monoidaldir.
2. *Kuvvet kümeleri.* $P(X)$, $X$'in alt kümelerinin kümesi olsun ve $f \colon X \to Y$ için $P(f)(S) = f(S)$ olsun. $\varphi(S, T) = S \times T$ ve $\varphi_0(\ast) = \{\ast\}$ ile bu, $(\mathsf{Set}, \times, 1)$ kategorisinden kendisine giden gevşek bir funktördür. Başka hiçbir dönüşümle de güçlü olamaz, çünkü $P(1)$'in iki elemanı, $1$'in ise bir elemanı vardır (@exr:mnct-power-set).
3. *Serbest vektör uzayları.* $X \mapsto K^{(X)}$ funktörü, @prop:mcc-free-strong gereğince $(\mathsf{Set}, \times, 1)$ kategorisinden $(\mathsf{Vect}_K, \otimes, K)$ kategorisine monoidaldir. Burada $\varphi(e_x \otimes e_y) = e_{(x, y)}$ olur.
4. *Dual uzaylar.* Dual uzay okları ters çevirir, bu yüzden $\mathsf{Vect}_K^{\mathrm{op}}$ kategorisinden $\mathsf{Vect}_K$ kategorisine giden bir $V \mapsto V^*$ funktörüdür. Bu funktör şu dönüşümle gevşektir:
$$ \varphi \colon V^* \otimes W^* \to (V \otimes W)^* , \qquad \varphi(f \otimes g)(v \otimes w) = f(v) g(w) , $$
burada ayrıca $c$'yi $c$ ile çarpmaya gönderen $\varphi_0 \colon K \to K^*$ izomorfizması alınır. Sonlu boyutlu uzaylarda $\varphi$ bir izomorfizmadır, çünkü dual tabanların bir çarpımını dual tabana gönderir. $V = W = K^{(\mathbb{N})}$ için örten değildir. $i = j$ için $\beta(e_i \otimes e_j) = 1$, diğer durumlarda $0$ olan $\beta$ doğrusal formu, $f \otimes g$ formlarının sonlu bir toplamı değildir, çünkü matrisinin rankı sonlu değildir.
:::

*Bir tuzak.* “$F$ monoidaldir” ifadesi $F$'nin bir özelliği değildir: $\varphi$ ve $\varphi_0$ dönüşümleri veridir ve bir funktörün bunlardan birçoğu olabilir. $\mathsf{Vect}_K$ kategorisinin birim funktörünü ve $K$'nin bir $c \neq 0$ elemanını alın. O zaman her ikisi de çarpma olarak alınan $\varphi_{V, W} = c$ ve $\varphi_0 = c^{-1}$, her iki yanında $c^2$ çarpanı bulunan @eq:mnct-lax-assoc eşitliğini ve çarpanların sadeleştiği @eq:mnct-lax-unit eşitliklerini sağlar.

## Bileşkeler

::: proposition prop:mnct-compose (Monoidal funktörlerin bileşkeleri)
$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ ve $(G, \gamma, \gamma_0) \colon \mathcal{D} \to \mathcal{E}$ gevşek monoidal funktörler olsun. O zaman $G \circ F$ şu dönüşümlerle gevşek monoidaldir:
$$ \chi_{A, B} = G(\varphi_{A, B}) \circ \gamma_{F(A), F(B)} , \qquad \chi_0 = G(\varphi_0) \circ \gamma_0 . $$
$F$ ve $G$ güçlü ise $G \circ F$ güçlüdür. $(F, \psi, \psi_0)$ ve $(G, \psi', \psi'_0)$ oplax ise $G \circ F$, $\psi'_{F(A), F(B)} \circ G(\psi_{A, B})$ ve $\psi'_0 \circ G(\psi_0)$ ile oplaxtır.
:::

::: proof
$\chi$ ailesi, doğal dönüşümlerin bir bileşkesi olarak doğaldır. Üç çarpan için $\alpha_{F(A), F(B), F(C)}$ yerine $\alpha'$ ve $\alpha_{GF(A), GF(B), GF(C)}$ yerine $\alpha''$ yazarız. $\gamma$'nın $\varphi_{A, B}$ ve $1_{F(C)}$ için doğallığı, $G(\varphi_{A, B}) \otimes 1$ dönüşümünü $\gamma$'nın soluna taşımamızı sağlar:
$$ \begin{aligned} GF(\alpha) \circ \chi_{A \otimes B, C} \circ (\chi_{A, B} \otimes 1) &= G\bigl( F(\alpha) \circ \varphi_{A \otimes B, C} \circ (\varphi_{A, B} \otimes 1) \bigr) \circ \gamma_{F(A) \otimes F(B), F(C)} \circ (\gamma_{F(A), F(B)} \otimes 1) \\ &= G\bigl( \varphi_{A, B \otimes C} \circ (1 \otimes \varphi_{B, C}) \bigr) \circ G(\alpha') \circ \gamma_{F(A) \otimes F(B), F(C)} \circ (\gamma_{F(A), F(B)} \otimes 1) \\ &= G\bigl( \varphi_{A, B \otimes C} \circ (1 \otimes \varphi_{B, C}) \bigr) \circ \gamma_{F(A), F(B) \otimes F(C)} \circ (1 \otimes \gamma_{F(B), F(C)}) \circ \alpha'' \\ &= \chi_{A, B \otimes C} \circ (1 \otimes \chi_{B, C}) \circ \alpha'' . \end{aligned} $$
İkinci adım $F$ için @eq:mnct-lax-assoc eşitliğidir, üçüncü adım $G$ için aynı eşitliktir, son adım ise $\gamma$'nın $1$ ve $\varphi_{B, C}$ için doğallığıdır. Birim için, $\gamma$'nın $\varphi_0$ için doğallığı ile $F$ ve $G$ için @eq:mnct-lax-unit eşitlikleri şunu verir:
$$ \begin{aligned} GF(\lambda_A) \circ \chi_{I, A} \circ (\chi_0 \otimes 1) &= G\bigl( F(\lambda_A) \circ \varphi_{I, A} \circ (\varphi_0 \otimes 1) \bigr) \circ \gamma_{I, F(A)} \circ (\gamma_0 \otimes 1) \\ &= G(\lambda_{F(A)}) \circ \gamma_{I, F(A)} \circ (\gamma_0 \otimes 1) = \lambda_{GF(A)} . \end{aligned} $$
$\rho$ için eşitlik, çarpanların yerleri değiştirilerek aynı şekilde elde edilir. Bütün dönüşümler izomorfizma ise $\chi$ ve $\chi_0$ da izomorfizmadır. Oplax durum, karşıt kategoriler için gevşek durumdur.
:::

## Bir nesnenin noktaları

Bir $X$ kümesinin bir elemanı bir $1 \to X$ dönüşümüdür ve $V$'nin bir vektörü bir $K \to V$ doğrusal dönüşümüdür. Her monoidal kategoride bir $I \to A$ morfizmasına $A$'nın bir noktası deriz.

::: proposition prop:mnct-points (Noktalar gevşek bir monoidal funktör oluşturur)
$\mathcal{C}$ yerel olarak küçük bir monoidal kategori olsun. $\operatorname{Hom}(I, -) \colon \mathcal{C} \to \mathsf{Set}$ funktörü, kümelerin çarpımı için şu dönüşümlerle gevşek monoidaldir:
$$ \varphi_{A, B}(x, y) = (x \otimes y) \circ \lambda_I^{-1} \colon I \to I \otimes I \to A \otimes B , \qquad \varphi_0(\ast) = 1_I . $$
:::

::: proof
Doğallık, yer değiştirme yasasıdır: $(f \otimes g) \circ (x \otimes y) = (f \circ x) \otimes (g \circ y)$. $x \colon I \to A$, $y \colon I \to B$ ve $z \colon I \to C$ olsun. @eq:mnct-lax-assoc eşitliğinin bir yanı $((x, y), z)$ elemanını şuna gönderir:
$$ \alpha_{A, B, C} \circ ((x \otimes y) \otimes z) \circ (\lambda_I^{-1} \otimes 1_I) \circ \lambda_I^{-1} = (x \otimes (y \otimes z)) \circ \alpha_{I, I, I} \circ (\lambda_I^{-1} \otimes 1_I) \circ \lambda_I^{-1} , $$
öbür yanı ise onu $(x \otimes (y \otimes z)) \circ (1_I \otimes \lambda_I^{-1}) \circ \lambda_I^{-1}$ morfizmasına gönderir. Üçgen ve $\rho_I = \lambda_I$ gereğince $(1_I \otimes \lambda_I) \circ \alpha_{I, I, I} = \lambda_I \otimes 1_I$ olur. Böylece $\alpha_{I, I, I} \circ (\lambda_I^{-1} \otimes 1_I) = 1_I \otimes \lambda_I^{-1}$ elde edilir ve iki yan eşittir. Birim için, $\lambda$'nın doğallığı gereğince $\lambda_A \circ (1_I \otimes y) \circ \lambda_I^{-1} = y$ olur. Aynı şekilde $\rho_A \circ (x \otimes 1_I) \circ \rho_I^{-1} = x$ olur ve yine $\rho_I = \lambda_I$'dır.
:::

$K$-uzayları için bu, $\varphi(v, w) = v \otimes w$ ile kümelere giden unutkan funktördür. Temsiller için $V$'nin noktaları değişmez vektörlerdir, yani her $g$ için $gv = v$ olan vektörlerdir. Önerme, $v$ ve $w$ değişmez ise $v \otimes w$'nin de değişmez olduğunu söyler.

## Dönüşümler

::: definition def:mnct-monoidal-transformation (Monoidal doğal dönüşüm)
$(F, \varphi, \varphi_0)$ ve $(G, \gamma, \gamma_0)$, $\mathcal{C}$'den $\mathcal{D}$'ye giden gevşek monoidal funktörler olsun. Bir **monoidal doğal dönüşüm** (monoidal natural transformation) $\theta \colon F \Rightarrow G$, bütün $A$ ve $B$ nesneleri için şu eşitlikleri sağlayan bir doğal dönüşümdür:
$$ \theta_{A \otimes B} \circ \varphi_{A, B} = \gamma_{A, B} \circ (\theta_A \otimes \theta_B) , \qquad \theta_I \circ \varphi_0 = \gamma_0 $$ {#eq:mnct-transformation}
:::

İki monoidal doğal dönüşümün bileşkesi monoidaldir ve her $\theta_A$ bir izomorfizma ise $\theta^{-1}$ monoidaldir. Birinci önerme için @eq:mnct-transformation eşitliklerini önce dönüşümlerin biri, sonra öbürü için kullanın. İkincisi için @eq:mnct-transformation eşitliklerinin $\theta_{A \otimes B}^{-1}$ ile ve $\theta_A^{-1} \otimes \theta_B^{-1}$ ile bileşkesini alın.

::: example ex:mnct-transformations (İki dönüşüm)
1. $X \to P(X)$, $x \mapsto \{x\}$ dönüşümleri, birim funktörden kuvvet kümesi funktörüne giden bir monoidal doğal dönüşüm oluşturur, çünkü $\{x\} \times \{y\} = \{(x, y)\}$ olur.
2. $F$, tuzaktaki gibi $\varphi = c$ ve $\varphi_0 = c^{-1}$ ile $\mathsf{Vect}_K$ kategorisinin birim funktörü olsun; $G$ de birim dönüşümlerle birim funktör olsun. $t \in K$ ile çarpma bir $F \Rightarrow G$ doğal dönüşümüdür. @eq:mnct-transformation eşitlikleri $tc = t^2$ ve $t c^{-1} = 1$ olduğunu söyler. Böylece biricik çözüm $t = c$'dir. Bu bir izomorfizmadır, çünkü $c \neq 0$'dır. Demek ki tuzaktaki yapılar farklı $c$'ler için farklıdır, ama hepsi $G$'ye izomorftur.
:::

::: check chk:mnct-functors
1. Sonlu boyutlu $K$-uzayları üzerindeki $F(V) = V \oplus V$ funktöründe, $\dim V = m$ ve $\dim W = n$ için $F(V) \otimes F(W)$ uzayının boyutu $4mn$, $F(V \otimes W)$ uzayının boyutu $2mn$'dir. $F$, en az bir $\varphi$ için güçlü monoidal midir? En az bir $\varphi$ için gevşek midir?
2. $G$-dereceli bir uzayın bir noktası nedir?
3. Serbest vektör uzayı funktörü $F$ ve unutkan funktör $U$ için, $U \circ F$ bileşkesinin $\chi_{X, Y}$ dönüşümünü bir eleman ikilisi üzerinde betimleyin.
:::
