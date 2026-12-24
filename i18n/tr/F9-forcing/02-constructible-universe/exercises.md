---
title: Alıştırmalar
source: content/F9-forcing/02-constructible-universe/exercises.md
source_hash: "48f30ea6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cstr-one-element {level=1}
$V_3$'ün $\{1, \{1\}\}$ alt kümesini seçen parametresiz bir formül bulun. Bu, @fig:cstr-opening içinde formülü olmayan satırdır. Bu iki kümenin ortak yanı nedir?
:::

::: exercise exr:cstr-l-five {level=1}
$L_5$'in 65 536 elemanı olduğunu gösterin. Bunların kaç tanesi $L_4$'te değildir?
:::

::: exercise exr:cstr-omega-singleton {level=1}
$\{\omega\} \in L_\beta$ olan en küçük $\beta$'yı bulun.
:::

::: exercise exr:cstr-finite-subsets {level=1}
$L_\alpha$'nın her sonlu alt kümesinin $L_{\alpha + 1}$'in bir elemanı olduğunu gösterin. $\lambda$ bir limit ordinal olsun. $L_\lambda$'nın her sonlu alt kümesinin $L_\lambda$'nın bir elemanı olduğunu gösterin.
:::

::: exercise exr:cstr-stage-element {level=2}
1. $L_\alpha \in L_{\alpha + 1}$ ve $L_\alpha \notin L_\alpha$ olduğunu, ayrıca $L_\alpha$'nın rankının $\alpha$ olduğunu gösterin.
2. $\alpha$ sonsuz ve $b \in L_\alpha$ olsun. $L_\alpha \setminus \{b\}$ kümesinin $L_{\alpha + 1}$'de olduğunu ve $L_\alpha$'da olmadığını gösterin. $\alpha + 1$ aşamasına kaç yeni küme gelir?
:::

::: exercise exr:cstr-rank {level=2}
1. Bir $x \in \mathbf{L}$ kümesinin rankının en çok inşa mertebesi kadar olduğunu gösterin.
2. Bu iki sayının farklı olduğu bir küme bulun.
3. $\mathbf{V} = \mathbf{L}$ olduğunu varsayın. Her sayılabilir $\gamma$ için, rankı $\omega$ olan ve inşa mertebesi $\gamma$'dan büyük olan bir küme bulunduğunu gösterin.
:::

::: exercise exr:cstr-h-omega-one {level=2}
İspatlayın: $\mathbf{V} = \mathbf{L}$ ise $L_{\omega_1} = H(\omega_1)$ olur. Bir $x \in H(\omega_1)$ kümesi için, $x$'i içeren ve içinde $\sigma$'nın doğru olduğu bir $L_\delta$ aşaması alın. Ayrıca $x$'i ve $\operatorname{TC}(x)$'in bütün elemanlarını içeren sayılabilir bir $X \preccurlyeq L_\delta$ alın. Sonra $X$'i çökertin.
:::

::: exercise exr:cstr-l-of-a-cap {level=2}
$A$ bir küme ve $B = A \cap \mathbf{L}[A]$ olsun. @thm:cstr-l-of-a kullanmadan, her $\alpha$ için $L_\alpha[A] = L_\alpha[B]$ olduğunu tümevarımla ispatlayın. Sonra $x \notin \mathbf{L}$ olmak üzere $A = \{x\}$ için $\mathbf{L}[A]$'yı bulun.
:::

::: exercise exr:cstr-l-singleton {level=2}
$x \subseteq \omega$ olsun. $\mathbf{L}(\{x\}) = \mathbf{L}[x]$ olduğunu gösterin. Seçim aksiyomu $\mathbf{L}(\{x\})$ içinde doğru mudur?
:::

::: exercise exr:cstr-v-l-hod {level=2}
$\mathbf{V} = \mathbf{L}$ olmasının $\mathbf{HOD} = \mathbf{V}$ olmasını gerektirdiğini gösterin. @thm:cstr-minimal ile bir ispat verin. $L_\alpha$'nın her elemanının ordinal tanımlanabilir olduğunu $\alpha$ üzerinde tümevarımla gösteren ikinci bir ispat verin.
:::

::: exercise exr:cstr-v-omega {level=2}
1. $V_\omega = L_\omega$ ve $V_{\omega + 1} \ne L_{\omega + 1}$ olduğunu gösterin. Farkın bir elemanını adlandırabilir misiniz?
2. En az bir $\alpha > \omega$ için $V_\alpha = L_\alpha$ olduğunu varsayın. $|\alpha| \ge 2^{\aleph_0}$ olduğunu gösterin.
3. $\mathbf{V} = \mathbf{L}$ olduğunu varsayın. Her $\gamma$ için $V_\alpha = L_\alpha$ koşulunu sağlayan bir $\alpha > \gamma$ bulunduğunu gösterin.
:::

::: exercise exr:cstr-new-reals {level=2}
ZFC içinde çalışıyoruz. $Z$, $L_{\alpha + 1} \setminus L_\alpha$ farkının $\omega$'nın bir alt kümesini içerdiği sayılabilir $\alpha$ ordinallerinin kümesi olsun.

1. $Z$'nin iki elemanını bulun.
2. $\omega_1^{\mathbf{L}} = \omega_1$ olduğunu varsayın. $Z$'nin sayılamaz olduğunu gösterin. $\mathbf{L}$ içinde @exr:cstr-h-omega-one alıştırmasını ve $\mathbf{L}$ içinde Cantor teoremini kullanın.
:::

::: exercise exr:cstr-quantifiers {level=2 compute=true}
$V_3$'ün 16 alt kümesinin her biri için, onu tanımlayan parametresiz bir formüldeki en küçük niceleyici sayısını bulun. Kaç alt küme hiç niceleyici gerektirmez, kaçı bir, kaçı iki niceleyici gerektirir?
:::

::: exercise exr:cstr-lean {level=2 lean=true}
Mathlib'de `A.Definable₁ L s`, `s` kümesinin `L` dili için bir yapıda `A` kümesinden parametrelerle tanımlanabilir olduğunu söyler. @prop:cstr-def-finite içindeki gibi, sonlu bir yapının her alt kümesinin parametrelerle tanımlanabilir olduğunu Lean'de ispatlayın.
:::

::: exercise exr:cstr-inner-model-test {level=3}
Bir $N$ sınıfına, her $x \subseteq N$ kümesi bir $y \in N$ kümesinin alt kümesi ise *hemen hemen evrensel* deyin. ZF içinde çalışıyoruz. $N$, bütün ordinalleri içeren geçişken bir sınıf olsun.

1. $N$'nin hemen hemen evrensel olduğunu ve her ayırma aksiyomunun $N$ içinde doğru olduğunu varsayın. $N$'nin bir iç model olduğunu gösterin.
2. Her iç modelin hemen hemen evrensel olduğunu gösterin.
:::

::: exercise exr:cstr-dc {level=3}
Bağımlı seçim aksiyomunun (@def:cho-dependent-choice) $\mathbf{V}$ içinde doğru olduğunu varsayın. Bu aksiyomun, $\mathbb{R} = \mathcal{P}(\omega)$ olmak üzere, $\mathbf{L}(\mathbb{R})$ içinde doğru olduğunu gösteriyoruz.

1. $\mathbf{Ord} \times \mathbb{R}$ sınıfından $\mathbf{L}(\mathbb{R})$ üzerine örten olan ve $\mathbf{L}(\mathbb{R})$ içinde tanımlanabilen bir $F$ sınıf fonksiyonu bulun. $\mathbf{L}(\mathbb{R})$'nin elemanlarına Kısım 2.8'deki gibi adlar verin, ama parametre olarak bir gerçek sayıya izin verin.
2. $X \ne \emptyset$ ve $R \subseteq X \times X$, $\mathbf{L}(\mathbb{R})$ içinde olsun ve her $x \in X$ için $x \mathrel{R} y$ olan bir $y \in X$ bulunduğunu varsayın. $\mathbf{V}$ içinde bağımlı seçimi kullanarak, bir $x_0 \mathrel{R} x_1 \mathrel{R} x_2 \cdots$ dizisine götüren bir $r_0, r_1, \dots$ gerçek sayı dizisi bulun. Bu gerçek sayıları bir gerçek sayı içinde kodlayın.
:::

::: exercise exr:cstr-goedel-operations {level=3}
Gödel $\mathbf{L}$'yi formüllerin kodları olmadan da tanımladı. $(x_1) = x_1$ olmak üzere, bir sıralı $n$'li $(x_1, \dots, x_n) = ((x_1, \dots, x_{n-1}), x_n)$ olsun. $\{X, Y\}$, $X \setminus Y$, $X \times Y$, $\operatorname{dom}(X) = \{u : \exists v\ (u, v) \in X\}$ işlemlerini ve şu işlemleri kullanıyoruz:
$$ \begin{aligned} E(X) &= \{(u, v) \in X : u \in v\}, & X^{-1} &= \{(v, u) : (u, v) \in X\}, \\ Q(X) &= \{((u, v), w) : ((u, w), v) \in X\}, & R(X) &= \{((u, v), w) : (u, (v, w)) \in X\} . \end{aligned} $$

1. $E(A \times A)$ kümesini $A = \{0, 1, 2\}$ için bulun.
2. $i \ne j$ ve $i, j \le n$ olsun. $\{(x_1, \dots, x_n) \in A^n : x_i \in x_j\}$ kümesinin $A$'dan bu işlemlerin sonlu tanesiyle elde edildiğini gösterin.
3. $A$ geçişken olsun. $\{(x_1, \dots, x_n) \in A^n : (A, \in) \models \varphi[x_1, \dots, x_n]\}$ kümesinin, her $\varphi$ formülü için, $A$'dan bu işlemlerle elde edildiğini gösterin.
4. $\operatorname{Def}(A)$'nın her elemanının, $A$'dan ve $A$'nın sonlu sayıda elemanından bu sekiz işlemle elde edildiği sonucuna varın.
:::

::: exercise exr:cstr-hod-hod {level=4 source=mcaloon1974}
$\mathbf{V} = \mathbf{HOD}$ cümlesi $\mathbf{HOD}$ modelinde doğru olmak zorunda değildir. McAloon, $\mathbf{HOD}$'u tekrar tekrar oluşturduğumuzda elde ettiğimiz modeller dizisini inceledi.

1. @thm:cstr-minimal için verilen ispatın 1. maddeye ait kısmını, $\mathbf{HOD}$'u $\mathbf{L}$'nin yerine koyarak izleyin. İspat hangi adımda bozulur?
2. ZF içinde $\mathbf{L} \subseteq \mathbf{HOD}^{\mathbf{HOD}} \subseteq \mathbf{HOD}$ olduğunu gösterin. Burada $\mathbf{HOD}^{\mathbf{HOD}}$, $\mathbf{HOD}$'un kalıtsal ordinal tanımlanabilir dediği kümelerin sınıfıdır.
3. $\mathbf{HOD} = \mathbf{L}$ olduğunu varsayın. $\mathbf{V} = \mathbf{HOD}$ cümlesi $\mathbf{HOD}$ içinde doğru mudur?
:::

## Konuşalım

- Bir formülün $V_4$'ün her alt kümesini neden adlandırabildiğini, ama $V_\omega$'nın her alt kümesini neden adlandıramadığını bir arkadaşınıza açıklayın.
- Gödel'in $\mathbf{L}$ sınıfında yalnızca var olmak zorunda olan kümeler vardır. $\mathbf{V} = \mathbf{L}$ bütün matematik için iyi bir aksiyom mudur? Bunun lehine bir gerekçe ve aleyhine bir gerekçe bulun.
- *Öğretin.* Bir $N$ iç modelinde yaşayan ve $\mathbf{L}$'nin inşasını orada yapan bir kişi düşünün. Bu kişinin neden bizim bulduğumuz $\mathbf{L}$ sınıfının aynısını bulduğunu açıklayın.
- Proje: $V_3$'ün 16 alt kümesini, her biri için bir formülle birlikte gösteren bir poster yapın. Okurlarınızdan daha kısa formüller isteyin ve bunları elle ya da Kısım 2.9'daki programla kontrol edin.
