---
title: Çözümler
source: content/F14-monoidal-categories/02-coherence/solutions.md
source_hash: "195ec942"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mlch-opening
1. $b$, $c$ ve $d$ nesnelerini, soldan $a$ ile ve sağdan $e$ ile çarpılmış $\alpha_{b, c, d}$ ile taşır.
2. Bir adım $a(b(c(de)))$ sözcüğüne götürür. İki adım ona gelir: $((ab)c)(de)$ sözcüğünden ve $(ab)((cd)e)$ sözcüğünden.
:::

::: answer chk:mlch-formal
1. Yalın sözcük $a, b, a$, normal biçim $a \otimes (b \otimes a)$ olur.
2. $a$, $I \otimes a$ ve $a \otimes I$ sözcükleri.
3. Hayır. Bir formel ifadenin bütün parçaları yalın sözcüğü korur ve $a, b$ ile $b, a$ farklı dizilerdir.
4. Hayır. Kaynağın sözcüğü $(x \otimes x) \otimes x$, hedefin sözcüğü $x \otimes (x \otimes x)$ olur. $1_X$ oku, bu iki sözcük arasındaki bir formel morfizmanın değeri değildir.
:::

::: answer chk:mlch-cayley
1. $f(y) = wy$ dönüşümleri; bunlar sabit bir $w = f(\text{boş dizgi})$ dizgisini öne yazar.
2. $A$, $X$, $Y$ ve $Z$ için beşgen.
3. $\gamma = 1$ ile birlikte $A \otimes (B \otimes -) = (A \otimes B) \otimes -$ bileşkesi.
:::

::: answer chk:mlch-strictification
1. Adım 2'de, $\Lambda(\rho_A)$ içeren eşitlik için. Kelly teoreminin kullandığımız iki eşitliği de ona dayanır.
2. Katı bir funktördür, çünkü $\varphi$ ve $\varphi_0$ birim morfizmalardır. Genel olarak kategorilerin izomorfizması değildir. $\mathrm{Mat}_K$ kategorisini ve her $n$ için tersinir bir $n \times n$ matris $P_n$ alın. $F(n) = n$, $F(A) = P_n A P_m^{-1}$ funktörü, $\gamma_{m, n} = P_{mn}(P_m^{-1} \otimes 1)$ ile bir modül endofunktörüdür. $F$ birim funktör değilse $\Lambda(1)$ ile izomorftur ama hiçbir $\Lambda(k)$ funktörüne eşit değildir.
3. $M$ monoidi, $f(xy) = f(x)y$ koşulunu sağlayan $f \colon M \to M$ dönüşümlerinin monoidiyle $a \mapsto L_a$ aracılığıyla izomorftur.
:::

::: answer chk:mlch-coherence
1. Sadıklık son adımda, $\Lambda(f) = \Lambda(g)$ eşitliğinden $f = g$ eşitliğine geçmek için kullanılır. Katılık, parantezi olmayan $N(v)$ için kullanılır; böylece $N(v) = N(w)$ olur. İddiada bir kez daha kullanılır; orada $\mathcal{D}$ kategorisinin yapı dönüşümleri birim morfizmalardır.
2. Evet, her ikisi de $I \otimes I \to I$ formel morfizmasıdır. Tutarlılık teoreminin ispatı @thm:mnct-kelly içindeki eşitliklerin yalnızca ilk ikisini kullanır, dolayısıyla üçüncüsünü ondan çıkarabilirdik. İlk iki eşitlik daha önce ispatlanmalıdır.
3. $a \otimes b$ ve $c \otimes d$ için $n$ dönüşümleri birim morfizmalardır. Buna göre $n_v = j_{(a, b), (c, d)} = (1 \otimes j_{b, (c, d)}) \circ \alpha_{a, b, c \otimes d} = \alpha_{a, b, c \otimes d}$.
:::

::: answer chk:mlch-limits
1. İspat, $N \times N = N$ olan ve birden fazla $N \to N$ dönüşümü bulunan bir nesneye ihtiyaç duyar. Sonlu bir küme için bu, $N$'nin en çok bir elemanı olmasını zorunlu kılar ve o zaman yalnızca bir dönüşüm vardır.
2. $5$ sayısı $(1, 1)$ yerine geçer, çünkü $6 = 2 \cdot 3$. Dönüşüm bunu $(2, 2)$ ikilisine, yani $4 \cdot 5 - 1 = 19$ sayısına gönderir.
3. Katılık, $\beta$ için eşitliği birleştirici olmadan verir. İskeletsellik $D_a \otimes D_b = D_{a + b}$ eşitliğini verir; böylece $\mu_{a, b}$ bir otomorfizmadır ve bir $\beta(a, b)$ skaleri vardır.
:::

::: answer chk:mlch-functors
1. Biri $\varphi_{X, Y}$ dönüşümüdür. Öbürü $F(\rho_X \otimes 1_Y) \circ \varphi_{X \otimes I, Y} \circ (\varphi_{X, I} \otimes 1) \circ ((1 \otimes \varphi_0) \otimes 1) \circ (\rho^{-1}_{F(X)} \otimes 1)$ dönüşümüdür. @def:mcc-monoidal-functor içindeki üçüncü eşitlik ve $\varphi$'nin doğallığı gereğince eşittirler.
2. $\mathcal{C}'$ kategorisinin nesneleri, $M$'nin elemanlarının sonlu dizileridir. İki dizinin $M$ içindeki çarpımları aynıysa aralarında tek bir morfizma vardır, değilse hiç yoktur. $G$ funktörü homomorfizmayı her terime uygular.
:::

::: answer chk:mlch-rewriting
1. $(ab)((cd)e)$ sözcüğünün ölçüsü $2 + 1 + 2 + 1 = 6$, son sözcüğünki $4$ olur. Dolayısıyla en çok iki adım vardır. İki adım mümkündür: biri $ab$ için, biri $(cd)e$ için; her ikisi de gereklidir. Dolayısıyla her rotanın iki adımı vardır.
2. Sonuçlar $((ab)c)(de)$, $((ab)(cd))e$ ve $((a(bc))d)e$ olur. Birinci ile ikinci, blokları $ab$, $c$, $d$, $e$ olan bir beşgen başlatır. İkinci ile üçüncü, blokları $a$, $b$, $c$, $d$ olan bir beşgen başlatır. Birinci ile üçüncü bir kare başlatır, çünkü üçüncü adım birincinin $(ab)c$ bloğunun içinde gerçekleşir.
3. Hayır. İki taraf aynı sözcükler arasındaki formel morfizmalar değildir ve eşitlik genel olarak yanlıştır.
:::

## Alıştırmalar

::: solution exr:mlch-words
Yalın sözcükler $a, b, c, b$, sonra $a, a$ ve boş dizidir. Normal biçimler $a \otimes (b \otimes (c \otimes b))$, $a \otimes a$ ve $I$ olur. Yalın sözcükler farklıdır, bu yüzden listedeki iki farklı sözcük arasında formel morfizma yoktur.
:::

::: solution exr:mlch-which-formal
1. Her ikisi de $I \otimes (I \otimes a)$ sözcüğünden $I \otimes a$ sözcüğüne formeldir. Dolayısıyla eşittirler.
2. Yer değiştirme dönüşümü formel değildir ve iki dönüşüm $e_1 \otimes e_2$ üzerinde farklıdır.
3. Formel değildirler, çünkü $f$ herhangi bir morfizmadır. $\alpha$'nın doğallığı gereğince eşittirler.
4. Birincisi formeldir. İkincisi $\mathcal{F}(S)$ içindeki bir bileşkenin değeri değildir: birinci çarpanın hedef sözcüğü $t \otimes (t \otimes t)$, ikincinin kaynak sözcüğü $(t \otimes t) \otimes t$ olur. Yalnızca $\alpha_{T, T, T} = 1$ ise eşittirler, çünkü $\alpha_{T, T, T}$ tersinirdir. @sec:mlch-limits kısmının ilk örneğinde bu $-1$ olur.
:::

::: solution exr:mlch-four
Sözcükler ölçüleriyle birlikte şunlardır: $((ab)c)d$, ölçüsü $3 + 2 + 1 = 6$; $(a(bc))d$, ölçüsü $3 + 1 + 1 = 5$; $(ab)(cd)$, ölçüsü $2 + 1 + 1 = 4$; $a((bc)d)$, ölçüsü $1 + 2 + 1 = 4$; ve $a(b(cd))$, ölçüsü $3$. Adımlar şunlardır:
$$ ((ab)c)d \to (a(bc))d \to a((bc)d) \to a(b(cd)) , \qquad ((ab)c)d \to (ab)(cd) \to a(b(cd)) . $$
Bunlar $3$ ve $2$ adımlı iki rotadır ve başka adım yoktur. Bu, beşgendir.
:::

::: solution exr:mlch-strict-pentagon
1. Her iki diyagramdaki bütün dönüşümler birim morfizmalardır, dolayısıyla her ikisi de $1 = 1$ der.
2. Doğallık bütün $a$, $l$ ve $r$ için geçerlidir, çünkü $M$ değişmelidir. Beşgenin bir tarafında iki, öbür tarafında üç birleştirici vardır. Bir $1 \otimes a$ çarpanı $1 \cdot a = a$ olur. Dolayısıyla beşgen $a^2 = a^3$ der ve $a$ tersinir olduğundan $a = 1$ olur. Üçgen $l a = r$ der, dolayısıyla $l = r$. Cevap $a = 1$ ve $l = r$ olur; $l$ yerine herhangi bir tersinir eleman alınabilir.
:::

::: solution exr:mlch-group-cayley
1. Bir $G \to G$ funktörü, $G$ kümesinin bir $f$ dönüşümüdür. $\gamma$ izomorfizması bir birim morfizmadır, dolayısıyla $f(xy) = f(x) y$. İki kural geçerlidir, çünkü bütün morfizmalar birim morfizmalardır. @eq:mlch-equivariant ve ondan sonraki metin gereğince nesneler $L_a$ dönüşümleridir. Bir doğal dönüşümün değerleri birim morfizmalardır, dolayısıyla morfizmalar yalnızca birim morfizmalardır.
2. $\Lambda$ funktörü $a$'yı $L_a$'ya gönderir. Yalnızca birim morfizmaları olan iki kategori arasında bir denkliktir, dolayısıyla nesneler üzerinde birebir örtendir. Çarpımı ve birimi korur. Dolayısıyla $G$, $L_a$ dönüşümlerinin monoidiyle izomorftur.
3. $L_a \circ L_{a^{-1}} = L_1 = 1$ olduğundan her $L_a$, $G$ kümesinin bir permütasyonudur. Tersleri kullandığımız yalnız bir yer vardır, o da burasıdır. Bir monoid için $L_a$ dönüşümlerinin birebir örten olması gerekmez.
:::

::: solution exr:mlch-loops
1. $1_v$ birim morfizması bir $v \to v$ formel morfizmasıdır. @thm:mlch-coherence gereğince $f = 1_v$, dolayısıyla $f(X) = 1$.
2. Madde 1 gereğince, yalnız bir $a \otimes a \to a \otimes a$ formel morfizması vardır ve değeri birim morfizmadır. $V$ içinde $u \neq 0$ alın. O zaman $c (u \otimes u) \neq u \otimes u$ olur, çünkü $u \otimes u \neq 0$ ve $c \neq 1$.
3. $(x \otimes y) \otimes z \mapsto x \otimes (y \otimes z)$ ve $(x \otimes y) \otimes z \mapsto z \otimes (y \otimes x)$ dönüşümleri. $V$'nin boyutu en az $2$ ve $W \neq 0$ ise bunlar farklıdır. Birincisi birleştiricidir, dolayısıyla formeldir. İkincisi formel değildir, çünkü yalnız bir $(a \otimes b) \otimes a \to a \otimes (b \otimes a)$ formel morfizması vardır. İki $a$ harfinin değeri aynıdır, $V$, ve ikinci dönüşüm onların yerlerini değiştirir.
:::

::: solution exr:mlch-free-monoid
1. Bir $v \to w$ formel morfizması yalnızca $\bar v = \bar w$ ise vardır ve funktör onu $\bar v$'nin birim morfizmasına gönderir. $\overline{v \otimes w} = \bar v \, \bar w$ ve $\bar I = ()$ olduğundan funktör katıdır. @thm:mlch-coherence gereğince tam ve sadıktır: $\bar v = \bar w$ ise tek bir $v \to w$ morfizması vardır, değilse hiç yoktur. Nesneler üzerinde örtendir, çünkü $p$, $r(p)$'nin yalın sözcüğüdür. Dolayısıyla bir denkliktir.
2. $r(p) \otimes r(q) \to r(p \, q)$ izomorfizmalarına ihtiyacımız var ve tek bir formel seçim vardır: @thm:mlch-coherence ispatındaki $j_{p, q}$ dönüşümü. Birim için $1 \colon I \to r(())$ alın. Üç eşitlik geçerlidir, çünkü formel morfizmalar arasındaki eşitliklerdir. Funktör katı değildir: $r(a, b) \otimes r(c) = (a \otimes b) \otimes c$, $r(a, b, c)$ sözcüğü değildir.
3. Bir denklik tam ve sadıktır. $\bar v$ ile $\bar w$ arasında, eşitlerse tek bir morfizma vardır, değillerse hiç yoktur. Dolayısıyla aynısı $v$ ve $w$ için de geçerlidir. Bu morfizma bir izomorfizmadır, çünkü her formel morfizma öyledir.
:::

::: solution exr:mlch-invertible
1. İskeletsel bir kategoride izomorf nesneler eşittir. Dolayısıyla $A$ ancak ve ancak $A \otimes B = I = B \otimes A$ olan bir $B$ varsa tersinirdir. $A$ ve $A'$, $B$ ve $B'$ ile tersinirse $(A \otimes A') \otimes (B' \otimes B) = I$ olur ve öbür sırada da aynısı geçerlidir. Kategori katı olduğundan çarpım birleşmelidir ve $I$ bir birimdir. $A$'nın tersi $B$'dir. Dolayısıyla bir grubumuz vardır.
2. @prop:mlch-skeletal ispatı küçük değişikliklerle işler. $D_a = F(K_a)$ koyun ve $\beta(a, b)$, $D_a \otimes D_b = D_{ab}$ nesnesinin $F(m_{a, b}) \circ \varphi$ otomorfizmasının skaleri olsun. Skalerler aynı argümanla çarpımdan geçer. $\beta$ için eşitlik şuna dönüşür:
$$ \beta(a, bc) \, \beta(b, c) = \omega(a, b, c) \, \beta(ab, c) \, \beta(a, b) , $$
dolayısıyla $\omega$, $\beta$'nın kosınırıdır. $K$'nin karakteristiğini ya da $G$'nin değişmeli olduğunu kullanmadık.
3. Nesne olarak $G$'nin elemanlarını alın; $\operatorname{End}(a) = K$ olsun ve $a \neq b$ için $a \to b$ morfizması yalnızca $0$ olsun. $a \otimes b = ab$ olsun ve $\otimes$, $s \colon a \to a$, $t \colon b \to b$ morfizmaları üzerinde $K$'nin çarpımı olsun. Çarpanlardan biri $0$ ise çarpım $0$'dır. Bu, katı bir monoidal kategoridir ve farklı nesneler izomorf değildir. $a \mapsto K_a$ funktörü, $\varphi_{a, b} = m_{a, b}$ ve $\varphi_0 = 1$ ile güçlü monoidaldir, çünkü $\omega = 1$. Tam, sadık ve özünde örtendir.
:::

::: solution exr:mlch-left-module
1. $y = 1$ koyun. O zaman $f(x) = x f(1)$ olur, dolayısıyla $R_a(x) = xa$ olmak üzere $f = R_a$. $R_a(R_b(x)) = xba$ olduğundan $R_a \circ R_b = R_{ba}$.
2. Birleştirici $(A \otimes^{\mathrm{rev}} B) \otimes^{\mathrm{rev}} C = C \otimes (B \otimes A)$ nesnesinden $(C \otimes B) \otimes A$ nesnesine gitmelidir. $\alpha_{C, B, A}^{-1}$ alın. Yeni kategorinin sol birim dönüşümü $\rho$, sağ birim dönüşümü $\lambda$ olur. Beşgen ve üçgen, ters oklarla $\mathcal{C}$'ninkilerdir.
3. $\mathcal{C}$'nin bir sol modül endofunktörü, $\mathcal{C}^{\mathrm{rev}}$ kategorisinin bir modül endofunktörü ile aynı şeydir; $(X, Y)$ için $\gamma$, $(Y, X)$ için $\gamma$'nın yerini alır. Dolayısıyla @def:mlch-module-endofunctor içindeki kurallar şuna dönüşür:
$$ F(\alpha_{X, Y, Z}^{-1}) \circ \gamma_{X, Y \otimes Z} \circ (1_X \otimes \gamma_{Y, Z}) = \gamma_{X \otimes Y, Z} \circ \alpha_{X, Y, F(Z)}^{-1} , \qquad F(\lambda_X) \circ \gamma_{I, X} = \lambda_{F(X)} . $$
$F = - \otimes A$ için $\gamma_{X, Y} = \alpha_{X, Y, A}^{-1} \colon X \otimes (Y \otimes A) \to (X \otimes Y) \otimes A$ alın. Bu, @thm:mlch-strictification ispatının Adım 1'inin $\mathcal{C}^{\mathrm{rev}}$ için hâlidir.
4. $\mathcal{C}^{\mathrm{rev}}$ için @thm:mlch-strictification gereğince, $A \mapsto - \otimes A$ aracılığıyla $\mathcal{C}^{\mathrm{rev}}$ kategorisine denktir. Madde 1 aynı sıra değişikliğini gösterir.
:::

::: solution exr:mlch-degree
1. $n$ harfin bir parantezlemesinde $n - 1$ çarpım vardır. Bir çarpımın harflerinin dizisine onun bloğu deyin. En dıştaki dışında bir çarpım, başka bir çarpımın sol çarpanı ya da sağ çarpanıdır. $x \otimes y$, $(x \otimes y) \otimes z$ içinde bir sol çarpansa, sözcükten çıkan ve $x \otimes y$'nin bloğunu kaldırıp $y \otimes z$'nin bloğunu ekleyen bir adım vardır. $y \otimes z$, $x \otimes (y \otimes z)$ içinde bir sağ çarpansa, sözcüğe gelen bir adım vardır ve bu adımın başındaki sözcükte $y \otimes z$'nin bloğu yoktur. Dolayısıyla $n - 2$ iç çarpımın her biri bir ayrıt verir ve sözcükteki her ayrıt bunlardan birinden gelir. Öbür uçtaki sözcük, verilen sözcüğün biri dışında bütün bloklarını içerir. Dolayısıyla farklı çarpımlar farklı noktalara götürür ve $n - 2$ ayrıt vardır.
2. Her ayrıtın iki ucu vardır. Dolayısıyla $V$ noktanın $V(n - 2)/2$ ayrıtı vardır. $n = 5$ için bu $14 \cdot 3/2 = 21$, $n = 6$ için $42 \cdot 4/2 = 84$ ve $n = 7$ için $132 \cdot 5/2 = 330$ olur.
:::

::: solution exr:mlch-count
Sonuçlar tablodadır. Program, bir sözcükten çıkan rotaları o sözcüğün sonraki sözcükleri üzerinden toplam olarak sayar ve her sonucu saklar.

| Çarpanlar | Noktalar | Ayrıtlar | Rotalar | En kısa | En uzun |
| --- | --- | --- | --- | --- | --- |
| 3 | 2 | 1 | 1 | 1 | 1 |
| 4 | 5 | 5 | 2 | 2 | 3 |
| 5 | 14 | 21 | 9 | 3 | 6 |
| 6 | 42 | 84 | 98 | 4 | 10 |
| 7 | 132 | 330 | 2981 | 5 | 15 |

Son iki sütun $n - 2$ ve $(n - 1)(n - 2)/2$ olur; ayrıtlar da @exr:mlch-degree ile uyuşur. `TestGraph` testi bu sayıların hepsini kontrol eder.
:::

::: solution exr:mlch-lean
Elle yapılan ispat @ex:mlch-one-line içindeki ispattır. `leftUnitor_tensor_hom` lemması, @thm:mnct-kelly içindeki birinci eşitliğin $\lambda_{B \otimes C} = (\lambda_B \otimes 1_C) \circ \alpha_{I, B, C}^{-1}$ biçimidir. Sonra iki $\alpha_{I, B, C}$ birleştiricisi sadeleşir. $\alpha$'nın doğallığı $\lambda_B$'yi öne taşır ve üçgen ispatı bitirir.

```lean
import Mathlib.Tactic.CategoryTheory.Monoidal.Basic
open CategoryTheory MonoidalCategory

example {V : Type*} [Category V] [MonoidalCategory V] (A B C : V) :
    (ρ_ A).hom ▷ B ▷ C ≫ (α_ A B C).hom =
      (α_ A (𝟙_ V) B).hom ▷ C ≫ (α_ A (𝟙_ V ⊗ B) C).hom ≫
        A ◁ (α_ (𝟙_ V) B C).hom ≫ A ◁ (λ_ (B ⊗ C)).hom := by
  monoidal

example {V : Type*} [Category V] [MonoidalCategory V] (A B C : V) :
    (ρ_ A).hom ▷ B ▷ C ≫ (α_ A B C).hom =
      (α_ A (𝟙_ V) B).hom ▷ C ≫ (α_ A (𝟙_ V ⊗ B) C).hom ≫
        A ◁ (α_ (𝟙_ V) B C).hom ≫ A ◁ (λ_ (B ⊗ C)).hom := by
  rw [← whiskerLeft_comp, leftUnitor_tensor_hom, Iso.hom_inv_id_assoc,
    ← associator_naturality_middle, ← comp_whiskerRight_assoc,
    MonoidalCategory.triangle]
```

Birinci ispat hangi aksiyomları kullandığını size söylemez. İkincisi onları metindeki sırayla gösterir.
:::

::: solution exr:mlch-termination
1. $m(w)$, $w$ içindeki bütün $u \otimes v$ çarpımları üzerinden $u$'nun harf sayılarının toplamı olsun; burada her $I$ bir harf sayılır. Birleştirici için bir adım, @prop:mlch-routes içindeki gibi, $m$'yi $x$'in harf sayısı kadar azaltır. $I \otimes x \to x$ adımı, sol çarpanı bir harfli olan bir çarpımı kaldırır. $x \otimes I \to x$ adımı, sol çarpanı $x$ olan bir çarpımı kaldırır. Her ikisi de bir harf eksiltir, dolayısıyla bu parçanın çevresindeki çarpımların sol çarpanları büyümez. Dolayısıyla $m$ her durumda en az $1$ azalır.
2. Harf sayısı üzerinde tümevarım kullanırız. Bir harfli bir sözcük $s = r(s)$ ya da $I = r(())$ olur. $w = u \otimes v$ sözcüğünden hiçbir adım başlamasın. O zaman birinci tür adım nedeniyle $u$ bir çarpım değildir ve ikinci tür nedeniyle $u \neq I$. Dolayısıyla $u = s$, $S$'nin bir harfidir. $v$'den hiçbir adım başlamaz, dolayısıyla en az bir $p$ için $v = r(p)$. $p = ()$ ise $v = I$ olur ve üçüncü tür adım mümkündür. Dolayısıyla $p \neq ()$ ve $w = s \otimes r(p) = r(s \, p)$.
3. $m \ge 0$ olduğundan en çok $m(v)$ adım vardır ve dizi, hiçbir adımın başlamadığı bir $w$ sözcüğünde biter. Madde 2 gereğince en az bir $p$ için $w = r(p)$. Adımlar yalın sözcüğü değiştirmez, dolayısıyla $p = \bar w = \bar v$.
:::

::: solution exr:mlch-composite-functor
$\varphi$, $\varphi'$ ve $\varphi''$; $F$, $F'$ ve $F'' = F' \circ F$ funktörlerinin yapıları olsun. O zaman $\varphi''_{A, B} = F'(\varphi_{A, B}) \circ \varphi'_{F(A), F(B)}$ ve $\varphi''_0 = F'(\varphi_0) \circ \varphi'_0$. @eq:mlch-standard-map ile verilen standart dönüşümlerin şunu sağladığını iddia ediyoruz:
$$ \varphi''_v = F'(\varphi_v) \circ \varphi'_v $$
Burada $v$ herhangi bir sözcüktür ve $\varphi'_v$, $F'$ funktörünün $F(X_s)$ nesneleri için standart dönüşümüdür. Bir harf için üç dönüşümün hepsi birim morfizmadır ve $I$ için bu, $\varphi''_0$ formülüdür. Bir çarpım için $\varphi'$ dönüşümünün doğallığı şunu verir:
$$ \begin{aligned} \varphi''_{v \otimes w} &= F'(\varphi_{v(X), w(X)}) \circ \varphi'_{F(v(X)), F(w(X))} \circ \bigl( F'(\varphi_v) \otimes F'(\varphi_w) \bigr) \circ (\varphi'_v \otimes \varphi'_w) \\ &= F'(\varphi_{v(X), w(X)}) \circ F'(\varphi_v \otimes \varphi_w) \circ \varphi'_{v(FX), w(FX)} \circ (\varphi'_v \otimes \varphi'_w) = F'(\varphi_{v \otimes w}) \circ \varphi'_{v \otimes w} . \end{aligned} $$
Nesneler üzerinde her iki funktör de $F' \circ F$ funktörünü her terime uygular. Bir $f \colon \mathbf{X} \to \mathbf{Y}$ morfizması için şunu elde ederiz:
$$ G_{F'}(G_F(f)) = \varphi_{F\mathbf{Y}}'^{-1} \circ F' \bigl( \varphi_{\mathbf{Y}}^{-1} \circ F(f) \circ \varphi_{\mathbf{X}} \bigr) \circ \varphi'_{F\mathbf{X}} = \varphi_{\mathbf{Y}}''^{-1} \circ F''(f) \circ \varphi''_{\mathbf{X}} = G_{F''}(f) . $$
:::

::: hint exr:mlch-direct
@exr:mlch-termination gereğince her sözcükten normal biçimine rotalar vardır. Bunların hepsinin aynı formel morfizmayı verdiğini $m$ üzerinde tümevarımla gösterin. Bir sözcükten çıkan ve örtüşen iki adım şu türlerdendir:

- beşgenle kapanan iki birleştirici;
- $(I \otimes y) \otimes z$, $(x \otimes I) \otimes z$ ve $(x \otimes y) \otimes I$; her birinde bir birleştirici ve birimin kaldırılması vardır; bunlar sırasıyla @thm:mnct-kelly içindeki birinci eşitlikle, üçgenle ve @thm:mnct-kelly içindeki ikinci eşitlikle kapanır;
- bir birimi kaldırmanın iki yoluyla $I \otimes I$; bu, $\lambda_I = \rho_I$ ile kapanır.

Bütün diğer çiftler, $\alpha$, $\lambda$ ve $\rho$'nun doğallığı gereğince ve $\otimes$ bir funktör olduğundan kareler verir.
:::
