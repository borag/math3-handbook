---
title: Çözümler
source: content/F5-computability/10-arithmetical-hierarchy/solutions.md
source_hash: "6aabc7ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ahier-classes
1. $\Pi_2$, $\forall \forall$ ve $\exists \exists$ bloklarıyla.
2. Evet: $W_e \ne \emptyset \iff \exists x \, \exists s \, T(e, x, s)$ ve daraltma tek bir $\exists$ verir.
3. $v$ tanığı $y$'ye bağlıdır ve tek bir sayı $v_0, \dots, v_{z - 1}$ tanıklarının hepsini tutmalıdır.
:::

::: answer chk:ahier-index-sets
1. $e \in E \iff \forall x \, \forall s \, \neg T(e, x, s)$, yani $\Pi_1$.
2. $W_{g(x)} = \mathbb{N}$: her arama $z = 0$'da biter.
3. Bunun için $\mathrm{Tot}$'un $\Sigma_2$ olması gerekirdi ve @sec:ahier-post bunun doğru olmadığını gösterir.
:::

::: answer chk:ahier-oracles
1. $14$, $15$, $16$ ve $17$ hakkında dört soru sorar ve $17$ çıktısını verir.
2. $\emptyset$ kâhini ile program sıradan bir programdır ve $K$ karar verilebilir değildir (@thm:halt-halting).
3. Evet, @prop:ahier-preorder gereğince. Her zaman $\le_m$ değil: $K \le_m \overline{K}$ olsaydı $K$ ko-h.s., dolayısıyla karar verilebilir olurdu (@thm:cenum-complement).
:::

::: answer chk:ahier-jump
1. $\emptyset'$, @thm:ahier-jump gereğince h.s.'dir. $\emptyset''$ bir $\Pi_2$ kümesi değildir (@thm:ahier-proper), dolayısıyla $\Sigma_1$ de değildir.
2. $A \equiv_T \emptyset$ olduğundan @prop:ahier-jump-monotone gereğince $A' \equiv_T \emptyset' \equiv_T K$ olur.
3. Evet: $A \le_m B$ ise $A \le_T B$ olur ve sonra $A' \le_1 B'$ olur.
:::

::: answer chk:ahier-post
1. $\mathrm{Tot}$ bir $\Pi_2$ kümesidir, dolayısıyla $\Delta_3$'tür, yani $\mathrm{Tot} \le_T \emptyset''$. $\mathrm{Tot} \le_T \emptyset'$ olsaydı $\mathrm{Tot}$ $\Delta_2$, dolayısıyla $\Sigma_2$ olurdu ve değildir.
2. Aksi hâlde $D$, $\sigma$'nın $C$'nin bir elemanı için “hayır” cevabını verdiği bir çalışmayı kontrol edebilirdi.
3. Bunlar $\Delta_3$ kümeleridir; $\mathrm{Fin}$ ve $\mathrm{Tot}$ bunların arasındadır.
:::

::: answer chk:ahier-limit
1. $1 - g(e, s)$, burada $g$, $K$ için tahmindir. En çok bir kez değişir.
2. Her $s$ için $0$: $P_{22}$ hiçbir girdide durmaz.
3. $g(x, s)$ yalnızca $s$ adım çalıştırır.
:::

::: answer chk:ahier-truth
1. $\Sigma_1$'dir, dolayısıyla h.s.'dir. Tümleyeni değildir: @prop:ahier-truth önermesinin 1. maddesi gereğince $K \le_m \mathrm{Tr}_{\Sigma_1}$ olur, dolayısıyla $\overline{K}$ h.s. olurdu.
2. Farklı $x$ değerleri farklı $\bar{x}$ sayı terimleri verir.
3. Evet. Bir $\Pi_2$ cümlesi $\psi$ için $\neg$ işaretini hesaplanabilir biçimde içeri taşımak, $\neg \psi$ ile mantıksal olarak denk bir $\Sigma_2$ cümlesi $\psi^*$ verir. O zaman $\psi$ ancak ve ancak $\ulcorner \psi^* \urcorner \notin \mathrm{Tr}_{\Sigma_2}$ ise doğrudur ve bu bir $\Pi_2$ koşuludur.
:::

::: answer chk:ahier-link-ordinals
1. Hayır. $\emptyset^{(n + 1)} \le_m \emptyset^{(\omega)}$ olduğundan bu, $\emptyset^{(n + 1)} \le_T \emptyset^{(n)}$ verirdi; bu, @thm:ahier-jump ile çelişir.
2. $(1, 0)$ ikilisi.
3. $x \ne 0$ ve ($y = 0$ ya da $x < y$) ise $x \prec y$ olur: $0$ en sonda gelir.
:::

## Alıştırmalar

::: solution exr:ahier-place
1. Sınırlıdır, dolayısıyla $\Delta_1$: $\bar{1} < x \wedge \forall y < x \, \forall z < x \, \neg (y \cdot z = x)$.
2. $\forall n \, \exists x \, \exists s \, (n < x \wedge T(e, x, s))$, yani $\Pi_2$. Bu $\overline{\mathrm{Fin}}$'dir ve @prop:ahier-fin gereğince $\Pi_2$-tamdır, dolayısıyla $\Sigma_2$ değildir.
3. $\exists s \, (T(e, 0, s) \wedge U(s) = 7)$, yani $\Sigma_1$. $\Pi_1$ değildir: girdisini yok sayan, $P_e$'yi $e$ üzerinde çalıştıran ve $7$ çıktısını veren $h(e)$ programı $K$'yı ona indirger (s-m-n).
:::

::: solution exr:ahier-one-quantifier
$\forall w \, R(\pi_1(w), \pi_2(w), z)$. İkincisi $\exists x \, \forall v \, \exists w \, R(x, \pi_1(v), \pi_2(v), w)$ olur, bu bir $\Sigma_3$ biçimidir. Genel olarak daha kısa bir biçim yoktur: $\mathrm{Cof}$ bu şekle sahiptir ve $\Sigma_3$-tamdır.
:::

::: solution exr:ahier-sigma-two
Evet: sonuna yeni bir değişken üzerinde bir $\forall$ ekleyin. Hayır: $\mathrm{Fin}$ bir $\Sigma_2$ kümesidir ve $\Pi_2$ değildir (@sec:ahier-post), her $\Sigma_1$ kümesi ise $\Pi_2$'dir.
:::

::: solution exr:ahier-both
$\mathrm{ask}(1, 6), \mathrm{inc}(1), \mathrm{ask}(1, 6), \mathrm{inc}(0), \mathrm{halt}, \mathrm{halt}$. Bir “hayır”, $R_0 = 0$ iken 6. komuta atlar. `TestBoth` testi bunu $x < 40$ için asallarla kontrol eder.
:::

::: solution exr:ahier-rec
$W_e$ ancak ve ancak $\exists d \, \forall x \, \big( (x \in W_e \vee x \in W_d) \wedge \neg (x \in W_e \wedge x \in W_d) \big)$ ise karar verilebilirdir. Parantez içi $\Sigma_1 \wedge \Pi_1$, dolayısıyla $\Delta_2$'dir; bu yüzden $\forall x$'li hâli @thm:ahier-closure gereğince $\Pi_2$'dir ve bütün ifade $\Sigma_3$'tür.
:::

::: solution exr:ahier-eq
Ancak ve ancak her $x$ ve $s$ için $T(a, x, s)$, $\exists t \, (T(b, x, t) \wedge U(t) = U(s))$ koşulunu gerektiriyorsa ve aynısı $a$ ile $b$ yer değiştirince de geçerliyse $\pi(a, b) \in \mathrm{Eq}$ olur. Bu bir $\Pi_2$ koşuludur. s-m-n teoremi gereğince $h(e)$, $P_e$'yi $x$ üzerinde çalıştırsın ve $0$ çıktısını versin, $z$ de sabit $0$'ı hesaplasın. O zaman $e \in \mathrm{Tot} \iff \pi(h(e), z) \in \mathrm{Eq}$ olur. Sonra @thm:ahier-tot ve @prop:rice-transitive kullanılır.
:::

::: solution exr:ahier-empty
$E$, @chk:ahier-index-sets gereğince $\Pi_1$'dir. $\overline{A} = W_a$ ise $f(x)$ girdisini yok saysın ve $P_a$'yı $x$ üzerinde çalıştırsın. O zaman $W_{f(x)} = \emptyset \iff x \in A$ olur.
:::

::: solution exr:ahier-delta-two
$K$ kâhini ile $\lfloor x / 2 \rfloor$ hakkında sorun ve tek sayı olan $x$ için cevabı tersine çevirin. Böylece $A \le_T K \le_T \emptyset'$ olur (@prop:ahier-empty-jump) ve @thm:ahier-limit gereğince $A$ bir $\Delta_2$ kümesidir. $x \mapsto 2x + 1$ eşlemesi $\overline{K}$'yı $A$'ya, $x \mapsto 2x$ eşlemesi $\overline{K}$'yı $\overline{A}$'ya indirger, dolayısıyla ne $A$ ne de $\overline{A}$ h.s.'dir.
:::

::: solution exr:ahier-once
$A = W_e$ ise $g(x, 0) = 0$ olsun ve $s \ge 1$ için $P_e$, $x$ üzerinde $s - 1$ adım içinde duruyorsa $g(x, s) = 1$ olsun. Tersine, böyle bir tahmin $1$'den $0$'a hiç dönmez, dolayısıyla $x \in A \iff \exists s \, g(x, s) = 1$ olur ve @prop:cenum-projection gereğince $A$ h.s.'dir.
:::

::: solution exr:ahier-pairs-jump
$e \mapsto \pi(e, e)$ eşlemesi $A'$ kümesini $A'_0$ kümesine indirger. s-m-n teoremi ve dolgu ile, $f(z)$ kâhinli programı girdisini yok sayıp $\varphi^A_{\pi_1(z)}(\pi_2(z))$ değerini hesaplayacak biçimde birebir hesaplanabilir bir $f$ alın. O zaman $f(z) \in A' \iff z \in A'_0$ olur.
:::

::: solution exr:ahier-tot-jump
$\mathrm{Tot}$ bir $\Delta_3$ kümesidir, dolayısıyla @thm:ahier-post gereğince $\mathrm{Tot} \le_T \emptyset''$ olur. Ayrıca $\overline{\emptyset''}$ bir $\Pi_2$ kümesidir, dolayısıyla @thm:ahier-tot gereğince $\overline{\emptyset''} \le_m \mathrm{Tot}$ olur ve @prop:ahier-preorder gereğince $\emptyset'' \le_T \mathrm{Tot}$ olur.
:::

::: solution exr:ahier-two-changes
Tahmini en az bir kez değişen $x$ değerleri h.s. bir $C$ kümesi, iki kez değişenler h.s. bir $D$ kümesi oluşturur ve $A = C \setminus D$ olur. Tersine, $C_s$ ve $D_s$, $C$ ve $D$ için programların $s$ adım içinde durduğu sayılar olsun. $g(x, 0) = 0$ koyun ve $s \ge 1$ için, ancak ve ancak $x \in C_{s - 1} \setminus D_{s - 1}$ ise $g(x, s) = 1$ olsun. Tahmin en çok iki kez değişir ve limiti $\chi_{C \setminus D}(x)$'tir. Böylece @thm:ahier-limit gereğince $A$ bir $\Delta_2$ kümesidir.
:::

::: solution exr:ahier-low
$A$ karar verilebilirse @prop:ahier-jump-monotone gereğince $A' \equiv_T \emptyset'$ olur. $A$ düşükse $A \le_T A' \le_T \emptyset'$ olur, dolayısıyla $A$ bir $\Delta_2$ kümesidir. $\emptyset'$ düşük olsaydı $\emptyset'' \le_T \emptyset'$ olurdu ve bu @thm:ahier-jump ile çelişirdi.
:::

::: solution exr:ahier-limit-direct
$Q(x, s) \iff \exists t \ge s \, g(x, t) \ne g(x, s)$ bağıntısı $\Sigma_1$'dir, dolayısıyla @exr:rice-k-complete gereğince, eşleme fonksiyonu aracılığıyla, hesaplanabilir bir $f$ için $Q(x, s) \iff f(x, s) \in K$ olur. $s = 0, 1, 2, \dots$ için $f(x, s) \in K$ olup olmadığını sorun ve ilk “hayır” cevabında $g(x, s)$ çıktısını verin. Böyle bir $s$ vardır ve o zaman $g(x, s)$, $\chi_A(x)$ limitidir.
:::

::: solution exr:ahier-kleene1943
$U_1(e, x) \iff x \in W_e$ ve $U_{n + 1}(e, x) \iff \exists y \, \neg U_n(e, \pi(x, y))$ olsun. Tümevarımla $U_n$ bir $\Sigma_n$ bağıntısıdır ve $\Sigma_n$ kümelerini listeler. $P$, $\Pi_n$ içinde olmak üzere $x \in B \iff \exists y \, P(x, y)$ ise $\{ \pi(x, y) : P(x, y) \}$ kümesinin tümleyeni bir $e$ için $\{ z : U_n(e, z) \}$ olur ve o zaman $x \in B \iff U_{n + 1}(e, x)$ olur. $\{ x : \neg U_n(x, x) \} = \{ x : U_n(e, x) \}$ ise $U_n(e, e) \iff \neg U_n(e, e)$ olurdu.
:::

::: solution exr:ahier-shoenfield1959
@thm:ahier-limit ispatı göreceleşir: $A \le_T B'$ ise $B'$ kümesine $\{ d < s : \varphi^B_d(d)\text{, } s \text{ adım içinde durur} \}$ kümeleriyle yaklaşın. Tersine, @exr:ahier-limit-direct içindeki sorular $B$ kümesine göre h.s.'dir, dolayısıyla $B'$ bunları @thm:ahier-jump gereğince cevaplar. Son iddia için $B = \emptyset'$ alın ve $g \le_T \emptyset'$ tam fonksiyonunu fonksiyonlar için aynı ispatla $\lim_t h(x, s, t)$ olarak yazın.
:::

::: solution exr:ahier-compute
1. $500$ tahminin $450$'si $100\,000$. aşamaya kadar $1$'e ulaşır: $418$'i bir kez değişir, $32$'si $0$. aşamadan itibaren $1$'dir. Son değişim $749$. aşamadadır.
2. $P_{374} = \mathrm{dec}(1, 0), \mathrm{dec}(0, 1)$. İki adımlık her tur $R_1$'i $1$ azaltır. $374$ turdan sonra $\mathrm{dec}(1, 0)$, $0$'a atlar ve durur: $2 \cdot 374 + 1 = 749$ adım.
3. $P_{1298}$ için tahmin $60$'a kadar olan ve numarası tek sayı olan $30$ aşamada $1$'dir ve $60$ değişim vardır. `Three` için tahmin $1$, $2$ ve $3$. aşamalarda $1$'dir ve $20$. aşamaya kadar $2$ değişim vardır.
:::

::: solution exr:ahier-lean
```lean
open Nat.Partrec in
example : REPred (fun c : Code => (c.eval 0).Dom) ∧
    ¬ComputablePred (fun c : Code => (c.eval 0).Dom) :=
  ⟨ComputablePred.halting_problem_re 0, ComputablePred.halting_problem 0⟩
```
Bu, Mathlib kodları için $\{ e : \varphi_e(0) \downarrow \}$ kümesinin karşılığıdır. Bu küme, @exr:ahier-place içindeki $h$ indirgemesiyle ($7$ çıktısı olmadan) $\Sigma_1$-tamdır.
:::
