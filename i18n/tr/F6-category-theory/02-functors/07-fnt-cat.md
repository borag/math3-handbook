---
title: Kategoriler kategorisi
source: content/F6-category-theory/02-functors/07-fnt-cat.md
source_hash: "4d018146"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Funktörlerin bileşkesi alınabilir ve her kategorinin bir birim funktörü vardır. Böylece kategoriler de kendi başlarına bir kategorinin nesneleri olur. Bu kısım ayrıca $\operatorname{Hom}$ gibi iki değişkenli funktörleri ele alır. $\operatorname{Hom}$, bir yerde kontravaryant, öbür yerde kovaryanttır.

## Cat

$\mathsf{Cat}$ **küçük kategoriler kategorisi** (category of small categories), küçük kategorileri nesne, aralarındaki funktörleri morfizma olarak alır. Funktörlerin bileşkesi @sec:fnt-functors içindeki bileşkedir ve $\mathcal{C}$'nin birimi $1_{\mathcal{C}}$ birim funktörüdür. Bileşke birleşmelidir, çünkü $H(G(F(f)))$ nasıl okunduğuna bağlı değildir. $\mathsf{Cat}$'in yerel olarak küçük olması için kategorilerin küçük olması gerekir: iki küçük kategori arasındaki funktörler bir küme oluşturur.

$\mathsf{Cat}$ büyüktür, bu yüzden kendi nesnelerinden biri değildir. Onun içinde bir izomorfizma, $G \circ F$ ve $F \circ G$ birim funktör olacak şekilde bir $G$ funktörü bulunan bir $F$ funktörüdür. @prop:fnt-mat-vect içindeki $\mathrm{Mat}_K \to \mathsf{Vect}_K$ funktörü, sonlu boyutlu uzaylarla sınırlandığında bile kategorilerin izomorfizması değildir. Bölüm 3, $G \circ F = 1$ ve $F \circ G = 1$ eşitliklerinin yerine doğal izomorfizmaları koyar.

Bölüm 1'deki bazı yapılar $\mathsf{Cat}$ üzerinde funktördür. Karşıt kategori bir $\mathsf{Cat} \to \mathsf{Cat}$ funktörü verir, çünkü bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü aynı zamanda bir $\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$ funktörüdür. $\mathcal{C} \mapsto \operatorname{ob} \mathcal{C}$ kuralı bir $\mathsf{Cat} \to \mathsf{Set}$ unutkan funktörüdür. $M \mapsto \mathsf{B}M$ kuralı bir $\mathsf{Mon} \to \mathsf{Cat}$ funktörüdür ve @ex:fnt-functors örneğinin madde 4'üne göre tam sadıktır.

## İki değişkenli funktörler

İki değişkenli funktör (bifunctor), bir çarpım kategorisinden çıkan bir $F \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$ funktörüdür. Bir $(f, g)$ morfizma çiftini $F(f, g)$'ye gönderir. Bir değişkeni sabitlemek diğer değişkende bir funktör verir: $F(X, -) \colon \mathcal{D} \to \mathcal{E}$, $g$'yi $F(1_X, g)$'ye gönderir. Başlıca örnek $\operatorname{Hom}$'dur.

::: example ex:fnt-hom-bifunctor (İki değişkenli Hom funktörü)
$\mathcal{C}$ yerel olarak küçük olsun. Şu kural bir $\operatorname{Hom} \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathsf{Set}$ funktörüdür:
$$ (X, Y) \mapsto \operatorname{Hom}(X, Y) , \qquad (f, g) \mapsto \bigl(h \mapsto g \circ h \circ f\bigr) $$
Burada $f \colon X' \to X$ ve $g \colon Y \to Y'$ olduğundan $g \circ h \circ f$, $X'$'den $Y'$'ye gider. $X$'i sabitlemek @def:fnt-hom-functors içindeki $\operatorname{Hom}(X, -)$ hom-funktörünü, $Y$'yi sabitlemek $\operatorname{Hom}(-, Y)$'yi verir.
:::

@fig:fnt-hom-bifunctor, $\operatorname{Hom}(f, g)$'yi önce ve sonra bileşke olarak çizer.

::: figure fig:fnt-hom-bifunctor {fig=f6-fnt-hom-bifunctor width=0.75}
$\operatorname{Hom}(f, g)$ dönüşümü, $h \colon X \to Y$'yi $g \circ h \circ f \colon X' \to Y'$'ye gönderir: $f$, $h$'den önce, $g$ ise ondan sonra bileşkeye girer. Program, en çok iki elemanlı kümeler arasındaki bütün dönüşümler için $\operatorname{Hom} \colon \mathsf{Set}^{\mathrm{op}} \times \mathsf{Set} \to \mathsf{Set}$ funktörünün yasalarını kontrol eder.
:::

İki değişkenli bir funktör, bir değişkenli iki funktör ailesiyle belirlenir. Aşağıdaki teorem hangi ailelerin bir funktörden geldiğini söyler.

::: theorem thm:fnt-bifunctor (İki değişkenli funktörler)
$\mathcal{C}$, $\mathcal{D}$ ve $\mathcal{E}$ birer kategori olsun. $\mathcal{C}$'nin her $X$ nesnesi için bir $L_X \colon \mathcal{D} \to \mathcal{E}$ funktörü, $\mathcal{D}$'nin her $Y$ nesnesi için bir $M_Y \colon \mathcal{C} \to \mathcal{E}$ funktörü olsun ve $L_X(Y) = M_Y(X)$ olsun. Her $f \colon X \to X'$ ve $g \colon Y \to Y'$ için şu eşitlik geçerli olsun:
$$ L_{X'}(g) \circ M_Y(f) = M_{Y'}(f) \circ L_X(g) . $$
O zaman, öyle tek bir $F \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$ funktörü vardır ki bütün $X$ ve $Y$ için $F(X, -) = L_X$ ve $F(-, Y) = M_Y$ olur. Bu funktör $F(f, g) = L_{X'}(g) \circ M_Y(f)$ ile verilir.
:::

::: proof
$\mathcal{C} \times \mathcal{D}$ içinde $(f, g) = (f, 1_{Y'}) \circ (1_X, g) = (1_{X'}, g) \circ (f, 1_Y)$ olur. Bu yüzden verilen kısıtlamalara sahip bir $F$ funktörü için $F(X, Y) = L_X(Y)$ ve $F(f, g) = L_{X'}(g) \circ M_Y(f)$ olmak zorundadır ve $F$ tektir. $F$'yi bu biçimde tanımlayın. O zaman $F(1_X, g) = L_X(g) \circ M_Y(1_X) = L_X(g)$ ve $F(f, 1_Y) = L_{X'}(1_Y) \circ M_Y(f) = M_Y(f)$ olur, yani $F$ verilen kısıtlamalara sahiptir ve $F(1_X, 1_Y) = 1$ olur. $f_1 \colon X \to X'$, $f_2 \colon X' \to X''$, $g_1 \colon Y \to Y'$ ve $g_2 \colon Y' \to Y''$ olmak üzere $(f_2, g_2) \circ (f_1, g_1)$ için şu eşitlik geçerlidir:
$$ F(f_2, g_2) \circ F(f_1, g_1) = L_{X''}(g_2) \circ M_{Y'}(f_2) \circ L_{X'}(g_1) \circ M_Y(f_1) . $$
$f_2$ ve $g_1$ için varsayım ortadaki çifti $L_{X''}(g_1) \circ M_Y(f_2)$ ile değiştirir. Sonra $L_{X''}$ ve $M_Y$ yasaları $L_{X''}(g_2 \circ g_1) \circ M_Y(f_2 \circ f_1) = F(f_2 \circ f_1, g_2 \circ g_1)$ eşitliğini verir.
:::

::: lean thm:fnt-bifunctor
:::

$\operatorname{Hom}$ için varsayım birleşme özelliğidir: sonradan $g$ ile ve önceden $f$ ile bileşke almak iki sırayla da yapılabilir. Teoremin doğal dönüşümler için bir eşi vardır. $F, G \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$ birer funktör ve $\alpha_{X, Y} \colon F(X, Y) \to G(X, Y)$ bir morfizma ailesi olsun. $\alpha$, sabit her $Y$ için $X$'te doğal ve sabit her $X$ için $Y$'de doğalsa, $F \Rightarrow G$ dönüşümü olarak doğaldır. $(f, g)$ için kare, ispattaki çarpanlara ayırma sayesinde $(f, 1)$ karesi ile $(1, g)$ karesinin yan yana konmasıyla elde edilir. Böylece “her değişkende doğal” ile “doğal” aynı anlama gelir.

::: check chk:fnt-cat
1. $\mathsf{2}$'den $\mathsf{2}$'ye kaç funktör vardır? Bunlardan hangileri $\mathsf{Cat}$'in izomorfizmalarıdır?
2. $\mathcal{C} = \mathsf{Set}$ için $f \colon \{0\} \to \{0, 1\}$, $f(0) = 1$, $g = 1_{\mathbb{N}}$ ve $h \colon \{0, 1\} \to \mathbb{N}$, $h(x) = x + 5$ olmak üzere $\operatorname{Hom}(f, g)(h)$'yi hesaplayın.
3. $(X, Y) \mapsto X \times Y$ çarpımı bir $\mathsf{Set} \times \mathsf{Set} \to \mathsf{Set}$ funktörü müdür? Bir dönüşüm çiftine ne yapar?
:::
