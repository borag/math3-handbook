---
title: Alıştırmalar
source: content/F13-proof-theory/07-dialectica/exercises.md
source_hash: "4915ca9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dial-excluded-middle-negative {level=1}
$P$ bir eşitlik olsun. $(P \vee \neg P)^N$'yi yazın ve onu sezgici mantıkta türetin.
:::

::: exercise exr:dial-swap {level=1}
$A \wedge B \rightarrow B \wedge A$ için delil bulun: $A$ ve $B$ cümleyse onu gerçekleyen bir sayı ve değiştirilmiş bir gerçekleyicinin terimleri. Gödel'in yorumu hangi itirazları ekler?
:::

::: exercise exr:dial-realizer-types {level=1}
$P$, $Q$ ve $R$ eşitlik olsun. Bu formüllerin değiştirilmiş gerçekleyicilerinin tipleri ve düzeyleri nedir? Bütün değişkenler $\mathbb{N}$ tipindedir.

1. $\forall x \, \exists y \, P(x, y)$
2. $\exists x \, \forall y \, P(x, y) \rightarrow \exists z \, Q(z)$
3. $\bigl( \forall x \, \exists y \, P(x, y) \rightarrow \exists z \, Q(z) \bigr) \rightarrow \exists w \, R(w)$
:::

::: exercise exr:dial-forall-exists {level=1}
$P$ bir eşitlik olsun. $A = \forall x \, \exists y \, P(x, y)$ için $A^D$'yi, sonra $(\neg A)^D$'yi hesaplayın. $\neg A$'nın bir tanığının ne yaptığını sözle söyleyin.
:::

::: exercise exr:dial-equality-decidable {level=2}
$\mathsf{HA} \vdash x = y \vee \neg \, x = y$ olduğunu gösterin. Yalnızca @def:dial-heyting-arithmetic tanımını kullanın. Önce tümevarımla her sayının 0 ya da bir ardıl olduğunu gösterin. Sonra $\forall y \, (x = y \vee \neg \, x = y)$ için $x$ üzerinde bir tümevarım kullanın.
:::

::: exercise exr:dial-pa-not-ha {level=2}
$H(e)$, @cor:dial-no-excluded-middle sonucundaki formül olsun. $\mathsf{PA}$'nın $\forall e \, \bigl( \neg H(e) \vee \neg \neg H(e) \bigr)$'yi ispatladığını, $\mathsf{HA}$'nın ise ispatlamadığını gösterin.
:::

::: exercise exr:dial-exists-to-exists {level=2}
$P$ ve $Q$ eşitlik olsun. $A = \exists x \, P(x) \rightarrow \exists y \, Q(y)$ için $A^D$'yi hesaplayın. Bunu, bir terimin $A$'yı değiştirilmiş anlamda gerçeklediğini söyleyen formülle karşılaştırın. Sonra $P(x)$, $x \cdot x = n$ ve $Q(y)$, $y \cdot y \cdot y \cdot y = n \cdot n$ olsun ve bir tanık bulun.
:::

::: exercise exr:dial-both-arguments {level=2}
$\rightarrow$ maddesinde $X$ terimi $u$'ya ve $y$'ye bağlıdır. İkisinin de gerekli olduğunu gösterin.

1. $u$'dan bağımsız hiçbir $X$'in tanık olmadığı doğru bir $\neg A$ cümlesi verin.
2. $f$, $\mathbb{N} \to \mathbb{N}$ tipinde bir değişken olsun ve $\forall x \, (f x = 0) \rightarrow \forall y \, (f y = 0)$'ı alın. $y$'yi kullanan bir tanık bulun. Sonra T sisteminin hiçbir kapalı $X$ teriminin, standart modelde bütün $f$ ve $y$ için $f(X f) = 0 \rightarrow f y = 0$'ı sağlamadığını gösterin. Durma problemini kullanın.
:::

::: exercise exr:dial-induction-realizer {level=2}
Tümevarımı bir tek formül olarak yazın: $A(0) \wedge \forall x \, (A(x) \rightarrow A(S x)) \rightarrow \forall x \, A(x)$. $A(x)$'in gerçekleyicilerinin $\sigma$ tipinde tek terimler olduğunu varsayın. Formülü değiştirilmiş anlamda gerçekleyen kapalı bir terim bulun ve gerçeklediğini ispatlayın.
:::

::: exercise exr:dial-choice-numbers {level=2}

1. $x$ ve $y$ $\mathbb{N}$ tipinde olsun. Bir terim listesinin $\forall x \, \exists y \, A(x, y) \rightarrow \exists Y \, \forall x \, A(x, Y x)$'i değiştirilmiş anlamda gerçeklemesinin ne demek olduğunu açık yazın ve özdeşliğin bunu yaptığını kontrol edin.
2. $\mathsf{HA}$'nın dilinde nesne olarak fonksiyonlar yoktur, ama bu dil programlardan söz edebilir. Church tezi $\forall x \, \exists y \, A(x, y) \rightarrow \exists e \, \forall x \, \exists s \, \bigl( \mathrm{Run}(e, x, s) \wedge A(x, U(s)) \bigr)$ şemasıdır. Bu biçimdeki her cümlenin Kleene anlamında gerçeklendiğini gösterin.
3. Church tezi eklenmiş $\mathsf{HA}$'nın tutarlı olduğu, bu tez eklenmiş $\mathsf{PA}$'nın ise tutarlı olmadığı sonucunu çıkarın.
:::

::: exercise exr:dial-markov-modified {level=2}
$\mathrm{Run}(e, e, s)$ formülü için Markov ilkesine bakın: $\forall e \, \bigl( \neg \neg \exists s \, \mathrm{Run}(e, e, s) \rightarrow \exists s \, \mathrm{Run}(e, e, s) \bigr)$. T sisteminin hiçbir teriminin bu cümleyi değiştirilmiş anlamda gerçeklemediğini gösterin. $\mathsf{AC}$ ve $\mathsf{IP}_{\mathrm{ef}}$ ile birlikte $\mathsf{HA}^\omega$'nın onu ispatlamadığı, $\mathsf{HA}$'nın da ispatlamadığı sonucunu çıkarın.
:::

::: exercise exr:dial-closed-or {level=2}
$A$ ve $B$, $\mathsf{HA} \vdash A \vee B$ olan cümleler olsun. $A$'nın ya da $B$'nin gerçeklendiğini ve bir programın türetimden hangi durumun sağlandığını bulduğunu gösterin.
:::

::: exercise exr:dial-disjunction-property {level=3}
@def:dial-realizability tanımını iki yerde değiştirin. Yeni bağıntı $e \Vdash A$ diye yazılır. Madde 4'te ayrıca $\mathsf{HA} \vdash A \rightarrow B$ olmasını, madde 5'te de $\mathsf{HA} \vdash \forall x \, A(x)$ olmasını isteyin.

1. Şunu gösterin: $e \Vdash A$ ise $\mathsf{HA} \vdash A$.
2. @thm:dial-realizability ispatını baştan sona izleyin ve $\Vdash$ için geçerli olduğunu gösterin. Hangi durumlarda kontrol edilecek yeni bir şey vardır?
3. *Disjonksiyon özelliği* sonucunu çıkarın: $A$ ve $B$ cümleleri için $\mathsf{HA} \vdash A \vee B$ ise $\mathsf{HA} \vdash A$ ya da $\mathsf{HA} \vdash B$. Aynısını $\exists$ için ifade edin ve ispatlayın.
4. $\mathsf{PA}$ tutarlıysa onda disjonksiyon özelliğinin bulunmadığını gösterin.
:::

::: exercise exr:dial-fast-terms {level=3}
$F_0(n) = n + 1$ ve $F_{k + 1}(n) = F_k^{n + 1}(n)$ fonksiyonları, Bölüm 5'teki hızlı büyüyen hiyerarşinin ilk fonksiyonlarıdır.

1. $F_k$'yi $F_{k + 1}$'e çeviren, $(\mathbb{N} \to \mathbb{N}) \to \mathbb{N} \to \mathbb{N}$ tipinde kapalı bir $G$ terimi bulun ve onunla $F_2$ için bir terim yazın. $F_2(3)$'ü hesaplayın.
2. İlkel özyinelemeli olmayan $(k, n) \mapsto F_k(n)$ fonksiyonu için kapalı bir terim bulun. Hangi özyineleyiciyi kullanır?
3. Ackermann fonksiyonunun eşitlikleri $\operatorname{ack}(0, n) = n + 1$, $\operatorname{ack}(m + 1, 0) = \operatorname{ack}(m, 1)$ ve $\operatorname{ack}(m + 1, n + 1) = \operatorname{ack}(m, \operatorname{ack}(m + 1, n))$'dir. Onun için kapalı bir terim bulun ve doğru olduğunu ispatlayın.
:::

::: exercise exr:dial-friedman-limit {level=3}
$B(e)$, @pit:dial-three-quantifiers içindeki gibi, $P = \bigl( \mathrm{Run}(e, e, z) \rightarrow \mathrm{Run}(e, e, y) \bigr)$ olmak üzere $\exists y \, \forall z \, P$ formülü olsun.

1. $\mathsf{HA} \vdash \neg \neg B(e)$ olduğunu gösterin.
2. @thm:dial-markov-rule ispatını $C = B(e)$ ile tekrarlayın. Sonunda hangi koşullu önermeye ihtiyacınız olurdu?
3. $\mathsf{HA}$'nın bu koşullu önermeyi ispatlamadığını gösterin ve bir niceleyici için doğru olup burada bozulan adımı bulun.
:::

::: exercise exr:dial-rising {level=4 source=kohlenbach2008}
$0 \le a_0 \le a_1 \le a_2 \le \cdots \le c$, sınırı bir $c$ doğal sayısı olan artan bir rasyonel sayı dizisi ve $k \ge 1$ olsun. $a_m - a_n \ge 1/k$ olan bir $n < m$ ikilisine bir *hamle* denir.

1. $n_1 < m_1 \le n_2 < m_2 \le \cdots \le n_r < m_r$, birbiri ardına gelen hamlelerin bir listesi olsun. $r \le c k$ olduğunu ve her $c$ ve $k$ için $r = c k$ olan bir dizinin bulunduğunu gösterin.
2. $g \colon \mathbb{N} \to \mathbb{N}$ ve $h(n) = n + g(n)$ olsun. $n = 0, h(0), \dots, h^{ck}(0)$ sayılarından biri için $n, h(n)$ ikilisinin bir hamle olmadığını gösterin.
3. $\Phi \, c \, k \, g$, $h^{ck}(0)$ sınırı olacak biçimde T sisteminin kapalı bir $\Phi$ terimini yazın.
4. $g$ fonksiyonu çoğu zaman bilinmez, ama $g(n) \le g^*(n)$ olan bir $g^*$ fonksiyonu bilinir ve $g^*$ azalmaz. $\Phi \, c \, k \, g^*$'ın $g$ için de bir sınır olduğunu gösterin.
5. Hiçbir sınırın $g$'den bağımsız olamayacağını gösterin: $c = 1$, $k = 2$ ve her $N$ için, bütün $n \le N$'lerin kötü olduğu bir dizi ve bir $g$ fonksiyonu bulun.
:::

::: exercise exr:dial-division {level=2 compute=true}
$x$ üzerinde tümevarımla, bütün $x$ ve $b$ için $x = q \cdot (b + 1) + r$ ve $r \le b$ olan $q$ ve $r$ bulunduğunu ispatlayın. Herhangi bir şey çalıştırmadan önce ispatınızdan özyinelemeli $q(x)$ ve $r(x)$ fonksiyonlarını okuyun. Sonra türetimi `extract` paketinin fonksiyonlarıyla yazın ve terimleri programa buldurun. $x = 23$ ve $b = 4$ için değerleri kendi fonksiyonlarınızla karşılaştırın.
:::

::: exercise exr:dial-lean-implication {level=2 lean=true}
Lean'in mantığında bir formülün ve yorumunun denk olduğu ispatlanabilir. `U`, `X`, `V`, `Y` tip, `X` ve `V` boş olmayan tipler, `A : U → X → Prop` ve `B : V → Y → Prop` olsun. Şunu ifade edin ve ispatlayın: ancak ve ancak bütün `u` ve `y` için `A u (G u y)`, `B (F u) y`'yi gerektirecek biçimde `F : U → V` ve `G : U → Y → X` fonksiyonları varsa `(∃ u, ∀ x, A u x) → ∃ v, ∀ y, B v y` sağlanır. Hangi yön klasik mantığı gerektirir ve her kullanımın arkasında @sec:dial-interpretation kısmının hangi adımı vardır?
:::
