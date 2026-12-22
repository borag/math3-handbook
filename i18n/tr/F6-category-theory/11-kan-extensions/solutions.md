---
title: "Çözümler"
source: content/F6-category-theory/11-kan-extensions/solutions.md
source_hash: "ac89abb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kan-induced
1. @eq:kan-counts gereğince $|G \times_H X| = [G : H] \, |X| = 2 \cdot 2 = 4$'tür. Burada $X$, kendi üzerinde etki eden $H$'dir, dolayısıyla $[g, h] \mapsto g + h$, kendi üzerinde etki eden $G$ üzerine bir izomorfizmadır ve $1$ yörünge vardır.
2. $(g h, x) \sim (g, h \cdot x)$ bağıntısı $x$'i $X$'te ya da $X'$'te tutar, dolayısıyla her sınıf $G \times X$ içinde ya da $G \times X'$ içindedir. $(g, x)$'in sınıfını $G \times_H X$'teki ya da $G \times_H X'$'teki aynı sınıfa gönderen fonksiyon birebir örtendir ve $G$'nin etkisiyle değişmelidir.
3. $H = \{e\}$ için $\varphi(h g) = h \cdot \varphi(g)$ koşulu bütün fonksiyonlar için geçerlidir. Demek ki $\operatorname{Hom}_H(G, X)$, bütün $G \to X$ fonksiyonlarının kümesidir ve $2^3 = 8$ elemanı vardır.
:::

::: answer chk:kan-definition
1. Bir $\alpha \colon F \Rightarrow S K$ dönüşümü $\beta = \alpha K^{-1} \colon F K^{-1} \Rightarrow S$'yi verir ve $\beta K = \alpha$ olur. Tersine $\beta K = \alpha$, $\beta = \alpha K^{-1}$ olmasını zorunlu kılar. Demek ki $\beta \mapsto \beta K$ birebir örtendir; bu, $\eta = 1$ ile @eq:kan-left özelliğidir. Sağ Kan genişlemesi bunun dualidir.
2. Boş funktörden $S \circ K$'ye tek bir dönüşüm vardır. Her $0 \to S(d)$ bileşeni tek olduğundan $0$ sabit funktöründen $S$'ye de tek bir dönüşüm vardır. Demek ki @eq:kan-left içindeki iki tarafın da tek bir elemanı vardır.
3. @eq:kan-pointwise içindeki dual formül gereğince $(\operatorname{Ran}_K F)(0)$, tek nesnesi olan $(0 \downarrow K)$ üzerinden limittir, dolayısıyla $1$'dir. $\mathsf{2}$'de hiçbir $1 \to 0$ morfizması yoktur, dolayısıyla $(1 \downarrow K)$ boştur ve $(\operatorname{Ran}_K F)(1)$, $2$ son nesnesidir. Demek ki $\operatorname{Ran}_K F$, $0 \to 1$'i $1 \le 2$'ye gönderir.
:::

::: answer chk:kan-pointwise
1. Her $c$ için $0 \le K(c)$ olduğundan nesneler, her biri tek $0 \to K(c)$ morfizmasıyla, $x$, $y$ ve $z$'dir. Morfizmalar $3$ birim morfizma ile $x \to z$ ve $y \to z$'dir. Limit, $a = c$ ve $b = c$ olan $(a, b, c)$ üçlülerinin kümesidir, dolayısıyla $2$ elemanı vardır.
2. $(K \downarrow d)$ kategorisi boştur, dolayısıyla $(\operatorname{Lan}_K F)(d)$, $\mathcal{E}$'nin bir başlangıç nesnesidir.
3. $(i \downarrow \ast)$ kategorisi $G$'nin $2$ elemanı üzerindeki ayrık kategoridir, dolayısıyla $(\operatorname{Lan}_i X)(\ast) = G \times X$'in $6$ elemanı vardır. Dual olarak $(\operatorname{Ran}_i X)(\ast)$, $X$'in $2$ kopyasının çarpımıdır ve $3^2 = 9$ elemanı vardır.
:::

::: answer chk:kan-adjoints
1. $(4 \downarrow G)$ kategorisi $\{y : 4 \le 3 y\} = \{2\}$'dir ve $Q$'daki limiti, en küçük elemanı olan $2$'dir. Demek ki $(\operatorname{Ran}_G 1_Q)(4) = 2 = \lceil 4/3 \rceil = F(4)$ olur.
2. $F = \Delta$ ve $G$ çarpım funktörü alınınca @thm:kan-adjoints gereğince $(A, B) \mapsto A \times B$, $\operatorname{Lan}_{\Delta} 1_{\mathsf{Set}}$'tir. $X \to X \times X$ birimi, $x \mapsto (x, x)$ köşegen fonksiyonudur.
3. @eq:kan-pointwise gereğince $(\operatorname{Lan}_c \{\ast\})(d)$, her $1 \to d$ morfizması için bir noktanın koçarpımıdır. Demek ki $0$'da $\varnothing$, $1$'de tek bir noktadır; bu, $\operatorname{Hom}(1, -)$'dir.
:::

::: answer chk:kan-density
1. Nesneler $(0, b)$, $(1, a)$ ve $(1, a')$'dür. $P(u)(a) = P(u)(a') = b$ olduğundan birim olmayan morfizmalar $u \colon (0, b) \to (1, a)$ ve $u \colon (0, b) \to (1, a')$'dür.
2. Elemanlar kategorisinin nesneleri $(0, v)$ ve $(1, e)$, morfizmaları $s, t \colon (0, v) \to (1, e)$'dir. Demek ki kolimit bir aralığın iki ucunu da bir noktaya yapıştırır ve sonuç bir çemberdir.
3. $x$'ten $x$'e bir ayrıt, $\gamma(0) = \gamma(1) = x$ olan bir $\gamma \colon [0, 1] \to X$ yolu, yani $x$ noktasında bir ilmektir.
:::

::: answer chk:kan-coends
1. $\mathbb{Z}/3$ grubu değişmelidir, dolayısıyla her eşlenik sınıfının tek bir elemanı vardır ve merkez bütün gruptur. Koucun da ucun da $3$ elemanı vardır.
2. Kouç, $\mathcal{C}(1, 0) = \varnothing$'nin elemanlarını kullanan, $u \colon 0 \to 1$ için olan bağıntı farkıyla $\{1_0, 1_1\}$'dir. Demek ki koucun $2$ elemanı vardır. Uç, $x_c = 1_c$ olan $(x_0, x_1)$ aileleridir ve $u$ için koşul $u = u$ diye okunur, dolayısıyla ucun $1$ elemanı, yani birim dönüşüm vardır.
3. $(a h', h)$ ve $(a, h' h)$'nin ikisi de $a h' h$'ye gittiğinden $[a, h] \mapsto a h$ fonksiyonu iyi tanımlıdır. $[a, h] = [a h, e]$ olduğundan $a \mapsto [a, e]$ onun tersidir.
:::

::: answer chk:kan-compute
1. Zincirin her $c$ nesnesinin bir $c \to 2$ morfizması vardır ve $(K \downarrow 2)$, $3$ nesnesi ve $6$ morfizması olan zincirin kendisidir.
2. $(0, 1)$ ve $(1, 2)$'nin koeşitleyicisi $0$'ı $1$ ile, $1$'i $2$ ile birleştirir. Demek ki Lan'ın koni noktasında $1$ elemanı vardır.
3. $g \colon d \to e$ ve $(e \downarrow K)$'nin bir $(c, a)$ nesnesi için $a \colon e \to K(c)$ morfizmasının $g$ ile bileşkesi yalnızca sağdan alınabilir. Demek ki $a \circ g \colon d \to K(c)$, $(d \downarrow K)$'nin bir nesnesidir ve $g \circ a$ tanımlı değildir.
:::

## Alıştırmalar

::: solution exr:kan-restriction-functor
$\beta K$'nin bileşenleri $\beta_{K(c)}$'dir ve $\beta$, $K(f)$ morfizmalarında doğal olduğundan bunlar doğaldır. O zaman her bileşende $(\beta' \circ \beta) K = \beta' K \circ \beta K$ ve $1_S K = 1_{S K}$ olur. @prop:fnt-actions gereğince bir $G$-kümesi bir $\mathsf{B}G \to \mathsf{Set}$ funktörüdür ve eşdeğişken bir dönüşüm bir doğal dönüşümdür. Demek ki kısıtlama, $i \colon \mathsf{B}H \to \mathsf{B}G$ için $i^\ast$'dır ve bir funktördür.
:::

::: solution exr:kan-colimit-point
@prop:kan-limits gereğince $\operatorname{Lan}_{!} F$, $2 + 3 + 4 = 9$ elemanlı koçarpımdır ve birim, koçarpımın üç içermesidir. Sağ Kan genişlemesi $2 \cdot 3 \cdot 4 = 24$ elemanlı çarpımdır ve kobirim, üç izdüşümdür.
:::

::: solution exr:kan-trivial-induced
$(g h, x)$ ve $(g, h \cdot x) = (g, x)$, $(g H, x)$'e gittiğinden $[g, x] \mapsto (g H, x)$ fonksiyonu iyi tanımlıdır. $[g h, x] = [g, h \cdot x] = [g, x]$ olduğundan $(g H, x) \mapsto [g, x]$ fonksiyonu iyi tanımlıdır ve bu, tersidir. İkisi de $G$'nin etkisiyle değişmelidir. $|X| = 3$ için $G$-kümesinin, her biri $3$ elemanlı $3$ tane $G/H \times \{x\}$ yörüngesinde $3 \cdot 3 = 9$ elemanı vardır.
:::

::: solution exr:kan-comma-identity
$(1_{\mathcal{D}} \downarrow d)$'nin bir nesnesi, $a \colon c \to d$ olan bir $(c, a)$ ikilisidir. Bir $(c, a) \to (d, 1_d)$ morfizması, $1_d \circ h = a$ olan bir $h$'dir, dolayısıyla $h = a$ tek morfizmadır. Demek ki $(d, 1_d)$ son nesnedir. Bir $t$ son nesnesi olan bir kategori üzerinden bir kolimit $t$'deki değerdir, dolayısıyla @eq:kan-pointwise, $\eta$ birim dönüşüm olmak üzere $(\operatorname{Lan}_{1} F)(d) = F(d)$ verir. Aynı biçimde $(d, 1_d)$, $(d \downarrow 1_{\mathcal{D}})$'nin başlangıç nesnesidir ve limit $F(d)$'dir.
:::

::: solution exr:kan-induced-orbits
$H$ bir grup olduğundan $(g h, x) \sim (g, h \cdot x)$ bağıntısı zaten bir denklik bağıntısıdır. Demek ki $[g, x] = [e, x']$, ancak ve ancak $g \in H$ ve $x' = g \cdot x$ ise doğrudur. Her $[g, x] = g \cdot [e, x]$ sınıfı $[e, x]$'in yörüngesindedir. $[e, x]$ ve $[e, x']$'nün yörüngeleri, ancak ve ancak bir $g$ için $[e, x'] = [g, x]$ ise, yani $x' \in H x$ ise kesişir. Bu, yörüngeler arasındaki birebir örten fonksiyonu verir. Ayrıca $g \cdot [e, x] = [e, x]$, ancak ve ancak $g \in H$ ve $g \cdot x = x$ ise doğrudur, dolayısıyla sabitleyen $H_x$'tir. Yörünge-sabitleyen birebir örten fonksiyonu gereğince $[e, x]$'in yörüngesi $G/H_x$'e izomorftur. Demek ki $[H : H_x] = |H x|$ olduğundan, her $H x$ $H$-yörüngesi için bir terim olmak üzere $|G \times_H X| = \sum [G : H_x] = [G : H] \sum [H : H_x] = [G : H] \, |X|$ olur.
:::

::: solution exr:kan-coinduced
$s = (1\,2)$ ve $t = (1\,2\,3)$ olsun. $H$'nin sağ yan kümeleri $H$, $H t$ ve $H t^2$'dir. Bir $\varphi$ fonksiyonu $(\varphi(e), \varphi(t), \varphi(t^2)) \in \{0, 1\}^3$ değerleriyle belirlenir ve o zaman $\varphi(s g) = 1 - \varphi(g)$'dir. Demek ki $8$ fonksiyon vardır. Grup $(g' \cdot \varphi)(g) = \varphi(g g')$ ile etki eder. $\{e, t, t^2\}$ üzerinde sabit olan iki fonksiyonu $t$ sabit bırakır ve bunlar $2$ elemanlı bir yörünge oluşturur. Öteki $6$ fonksiyon, $S_3$'ün üzerinde serbest etki ettiği bir yörünge oluşturur.
:::

::: solution exr:kan-discrete-inclusion
$(K \downarrow 0)$ kategorisinin tek nesnesi $(0, 1_0)$'dır, dolayısıyla $(\operatorname{Lan}_K F)(0) = A$'dır. $(K \downarrow 1)$ kategorisi, nesneleri $(0, u)$ ve $(1, 1_1)$ olan ayrık kategoridir, dolayısıyla $(\operatorname{Lan}_K F)(1) = A \sqcup B$'dir ve $u$ üzerindeki fonksiyon $A$'nın içermesidir. Dual olarak $(0 \downarrow K)$ iki nesneli ayrık bir kategoridir, $(1 \downarrow K)$'nin ise bir nesnesi vardır, dolayısıyla $\operatorname{Ran}_K F$, $A \times B \to B$ izdüşümüdür. Eleman sayıları Lan için $2$ ve $5$, Ran için $6$ ve $3$'tür.
:::

::: solution exr:kan-discrete-presheaf
$\operatorname{el}(P)$'nin bir morfizması $\mathcal{C}$'nin bir morfizmasıdır, dolayısıyla bir birim morfizmadır ve $\operatorname{el}(P)$ ayrıktır. Ayrık bir kategori üzerinden bir kolimit bir koçarpımdır. Demek ki @eq:kan-density, $\mathsf{y}(c)$'nin $|P(c)|$ kopyasıyla $P \cong \coprod_c \coprod_{p \in P(c)} \mathsf{y}(c)$ diye okunur.
:::

::: solution exr:kan-end-nat-compute
Çarpımda $2^2 \cdot 2 = 8$ tane $(\alpha_0, \alpha_1)$ ailesi vardır. $u$ için koşul $G(u) \circ \alpha_0 = \alpha_1 \circ F(u)$, yani iki $x$ için de $\alpha_0(x) = \alpha_1(0)$'dır. Demek ki $\alpha_0$, değeri $\alpha_1(0)$ olan sabit fonksiyondur ve uçta $2$ aile vardır.
:::

::: solution exr:kan-adjoint-pointwise
Her $F$ için @thm:kan-pointwise teoremindeki kolimitleri seçin ve sonuç $(\operatorname{Lan}_K F, \eta^F)$ olsun. $\tau \colon F \Rightarrow F'$ için @eq:kan-left, $(\operatorname{Lan}_K \tau) K \circ \eta^F = \eta^{F'} \circ \tau$ olan tek bir $\operatorname{Lan}_K \tau$ verir. Teklik $\operatorname{Lan}_K(\tau' \circ \tau) = \operatorname{Lan}_K \tau' \circ \operatorname{Lan}_K \tau$ ve $\operatorname{Lan}_K 1 = 1$ verir. Her $(\operatorname{Lan}_K F, \eta^F)$, $F$'den $K^\ast$'a bir evrensel oktur, dolayısıyla @thm:adj-universal-arrows, $\eta$ birimiyle $\operatorname{Lan}_K \dashv K^\ast$ verir.
:::

::: solution exr:kan-ran-pointwise
Her $d$ için $(R(d), \rho^d)$, $F \circ P_d$'nin $(d \downarrow K)$ üzerinden bir limiti olsun. $g \colon d \to d'$ için, $(d' \downarrow K)$'nin $(c, a)$ nesneleri üzerindeki $\rho^d_{(c, a \circ g)}$ ailesi bir konidir ve $R(g) \colon R(d) \to R(d')$, $\rho^{d'}_{(c, a)} \circ R(g) = \rho^d_{(c, a \circ g)}$ olan tek morfizmadır. Teklik $R$'yi bir funktör yapar. $\varepsilon_c = \rho^{K(c)}_{(c, 1_{K(c)})}$ alın. $S$ ve $\alpha \colon S K \Rightarrow F$ verildiğinde, $F(h) \circ \alpha_c \circ S(a) = \alpha_{c'} \circ S(K(h) \circ a)$ olduğundan $\alpha_c \circ S(a) \colon S(d) \to F(c)$ morfizmaları bir koni oluşturur. Demek ki $\rho^d_{(c, a)} \circ \beta_d = \alpha_c \circ S(a)$ olan tek bir $\beta_d$ vardır. $R(g) \circ \beta_d$ ve $\beta_{d'} \circ S(g)$'nin ikisi de, ardından her $\rho^{d'}_{(c, a)}$ uygulandığında $\alpha_c \circ S(a \circ g)$ verir, dolayısıyla $\beta$ doğaldır. $(c, 1_{K(c)})$'de $\varepsilon_c \circ \beta_{K(c)} = \alpha_c$ buluruz. Tersine, $\varepsilon \circ \beta K = \alpha$ olan her $\beta$, $\rho^d_{(c, a)} \circ \beta_d = \varepsilon_c \circ R(a) \circ \beta_d = \varepsilon_c \circ \beta_{K(c)} \circ S(a)$'yı sağlar, dolayısıyla yukarıdakidir.
:::

::: solution exr:kan-density-covariant
$F$ funktörü $\mathcal{C}^{\mathrm{op}}$ üzerinde bir ön demettir. Onun için, elemanlar kategorisinin bir $(c', p') \to (c, p)$ morfizması, $\mathcal{C}$'nin $F(f)(p) = p'$ olan bir $f \colon c \to c'$ morfizmasıdır. Bu, @def:yon-elements tanımındaki anlamda $\operatorname{el}(F)$'nin bir $(c, p) \to (c', p')$ morfizmasıdır, dolayısıyla indeks kategorisi $\operatorname{el}(F)^{\mathrm{op}}$'tur. $c$'nin $\mathcal{C}^{\mathrm{op}}$ üzerindeki temsil edilebilir ön demeti $\operatorname{Hom}_{\mathcal{C}}(c, -)$'dir. Demek ki $\mathcal{C}^{\mathrm{op}}$ için @thm:kan-density, $\operatorname{el}(F)^{\mathrm{op}}$ üzerinden $F \cong \operatorname{colim} \operatorname{Hom}(c, -)$ verir. $(c, p)$'deki kolimit içermesi, @cor:yon-covariant sonucundaki $f \mapsto F(f)(p)$ dönüşümüdür.
:::

::: solution exr:kan-yoneda-unique
Madde 2 için, @eq:kan-realization kolimitinden $e$'ye bir morfizma bir kokonidir. Bu, her $f \colon (c, p) \to (c', p')$ için $\varphi_{(c', p')} \circ F(f) = \varphi_{(c, p)}$ olan bir $\varphi_{(c, p)} \in \mathcal{E}(F(c), e) = R(e)(c)$ ailesidir. Koşul, $P(f)(p') = p$ olduğunda $R(e)(f)(\varphi_{(c', p')}) = \varphi_{(c, p)}$ der. Demek ki $p \mapsto \varphi_{(c, p)}$ ailesi bir $P \Rightarrow R(e)$ doğal dönüşümüdür ve her dönüşüm bir kokoni verir. Birebir örten fonksiyon $P$'de ve $e$'de doğaldır.

Şimdi $\Phi(F) = \operatorname{Lan}_{\mathsf{y}} F$ alın; bu, @exr:kan-adjoint-pointwise alıştırmasındaki gibi, @eq:kan-left içindeki teklik gereğince $F$'nin bir funktörüdür. @thm:kan-yoneda-extension gereğince bir sol eşlenik olduğundan $\operatorname{Lan}_{\mathsf{y}} F$ kolimitleri korur. $\Psi(L) = L \circ \mathsf{y}$ alın. 1. madde gereğince birim, $F$'de doğal olan $F \cong \Psi \Phi(F)$'yi verir. 3. madde $\Phi \Psi(L) \cong L$ verir. Bu izomorfizma, $L \circ \mathsf{y} \cong L \circ \mathsf{y}$ izomorfizmasına uygulanan @eq:kan-left özelliğinden gelir, dolayısıyla $L$'de doğaldır. Kolimitleri koruyan funktörler bir tam alt kategori oluşturur, dolayısıyla $\Phi$ ve $\Psi$ birbirinin tersi olan denkliklerdir.
:::

::: solution exr:kan-prove-adjoints
$\beta_Y$ morfizması $A G(Y)$'den $S(Y)$'ye gider ve doğal dönüşümlerin bir bileşkesi olarak $Y$'de doğaldır. $\alpha$'nın $\eta_X$'teki doğallığı ve @thm:adj-unit-counit teoremindeki $\varepsilon_{F(X)} \circ F(\eta_X) = 1$ üçgen özdeşliği şunu verir:
$$ \beta_{F(X)} \circ A(\eta_X) = S(\varepsilon_{F(X)}) \circ S F(\eta_X) \circ \alpha_X = \alpha_X . $$
Demek ki $\beta F \circ A \eta = \alpha$ olur. Tersine, $\beta'$, $\beta' F \circ A \eta = \alpha$ olan herhangi bir dönüşüm olsun. Öteki üçgen özdeşliği $G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$ ve $\beta'$'nün $\varepsilon_Y$'deki doğallığı şunu verir:
$$ \beta'_Y = \beta'_Y \circ A G(\varepsilon_Y) \circ A(\eta_{G(Y)}) = S(\varepsilon_Y) \circ \beta'_{F G(Y)} \circ A(\eta_{G(Y)}) = S(\varepsilon_Y) \circ \alpha_{G(Y)} . $$
Demek ki $\beta' = \beta$'dır.
:::

::: solution exr:kan-realization
$F$, $[n]$'yi $\Delta^n = \{t \in \mathbb{R}^{n+1} : t_i \ge 0, \sum t_i = 1\}$ standart simpleksine, monoton bir fonksiyonu da köşeler üzerinde onunla verilen afin dönüşüme göndersin. @eq:kan-realization gereğince bir $X$ simpleksel kümesinin gerçeklemesi, $X$'in her $x$ $n$-simpleksi için bir tane olmak üzere, yüzler ve dejenerelikler boyunca yapıştırılan $\Delta^n$ simplekslerinin kolimitidir. $X = \mathsf{y}([n])$ için elemanlar kategorisinin son nesnesi $([n], 1_{[n]})$'dir, dolayısıyla kolimit $\Delta^n$'dir. @thm:kan-yoneda-extension teoreminin 2. maddesi gereğince sağ eşlenik, bir $T$ uzayını $n$-simpleksleri $\operatorname{Hom}(\Delta^n, T)$ olan simpleksel kümeye, yani tekil komplekse gönderir.
:::

::: solution exr:kan-nerve
@thm:kan-yoneda-extension teoreminin 2. maddesi gereğince $R(\mathcal{A})([n]) = \operatorname{Hom}([n], \mathcal{A})$, yani $\mathcal{A}$'nın bileşkesi alınabilen $n$ morfizmasından oluşan dizileridir. Bu, sinirdir. Sinirler arasındaki bir dönüşüm nesneleri nesnelere, morfizmaları morfizmalara gönderir ve $2$-simpleksler onu bileşkeleri korumaya zorlar. Bir $n$-simpleks $n$ ayrıtıyla belirlenir, dolayısıyla dönüşüm tek bir funktörden gelir ve sinir tam sadıktır. Sol eşlenik, $[n]$ zincirlerinin $X$'in simpleksleri üzerinden kolimitidir. Her $[n]$ zinciri $i \to i + 1$ ayrıtlarıyla üretilir. Demek ki kolimit, ayrıtları $f$, $g$ ve $h$ olan her $2$-simpleks için $h = g \circ f$ ile ve her dejenere $1$-simpleks bir birim morfizma olmak üzere, $1$-simplekslerin ürettiği kategoridir.
:::

::: solution exr:kan-compute
Bir program `TestCoequalizerAsLan` testindeki gibi $K$'yi ve rastgele fonksiyonları kurar, `Lan` ve `Ran`'ı çağırır ve `L.Size[2]`'yi `finlim.Coequalizer`'ın verdiği sayıyla karşılaştırır. $2$'den $0$'a ya da $1$'e hiçbir morfizma gitmez, dolayısıyla $(2 \downarrow K)$ boştur. Boş kategori üzerinden limit bir son nesnedir, dolayısıyla Ran'ın $2$'de tek bir elemanı vardır.
:::

::: solution exr:kan-lean
Eşleniklik `L.lanAdjunction H`'dir:

```lean
import Mathlib.CategoryTheory.Functor.KanExtension.Adjunction
open CategoryTheory

example {C D H : Type*} [Category C] [Category D] [Category H] (L : C ⥤ D)
    [∀ F : C ⥤ H, L.HasLeftKanExtension F] :
    Nonempty (L.lan ⊣ (Functor.whiskeringLeft C D H).obj L) :=
  ⟨L.lanAdjunction H⟩
```

Bir eşleniklik veri olduğundan ve `lanAdjunction` hesaplanabilir olmadığından ifade `Nonempty` kullanır.

:::
