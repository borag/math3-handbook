---
title: Alıştırmalar
source: content/F7-type-theory/03-curry-howard/exercises.md
source_hash: "09a78864"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cuho-term-of-derivation {level=1}
F2'nin metin biçimindeki bu türetimlerin ispat terimlerini @alg:cuho-extract ile verin ve her terimin tipini yazın. Yanıtlarınızı `cuho -extract` ile kontrol edin.

1. `(impI 1 {(p → q) → ((p ∧ r) → (q ∧ r))} (impI 2 {(p ∧ r) → (q ∧ r)} (andI {q ∧ r} (impE {q} (hyp 1 {p → q}) (andE1 {p} (hyp 2 {p ∧ r}))) (andE2 {r} (hyp 2 {p ∧ r})))))`
2. `(impI 1 {(p ∨ q) → (q ∨ p)} (orE 2 3 {q ∨ p} (hyp 1 {p ∨ q}) (orI2 {q ∨ p} (hyp 2 {p})) (orI1 {q ∨ p} (hyp 3 {q}))))`
3. `(impI 1 {¬¬(p ∨ ¬p)} (impE {⊥} (hyp 1 {¬(p ∨ ¬p)}) (orI2 {p ∨ ¬p} (impI 2 {¬p} (impE {⊥} (hyp 1 {¬(p ∨ ¬p)}) (orI1 {p ∨ ¬p} (hyp 2 {p})))))))`
:::

::: exercise exr:cuho-derivation-of-term {level=1}
Bu kapalı terimlerin türetimlerini çizin. Her varsayımın ve onu kapatan kuralın üzerine bir etiket koyun.

1. $\lambda x{:}p \to q \to r.\lambda y{:}q.\lambda z{:}p.x z y$
2. $\lambda f{:}p \to q.\lambda a{:}p.(\lambda g{:}p \to q.\lambda b{:}p.g b) f ((\lambda c{:}p.c) a)$

İkinci terimde redeksler vardır. Bu redekslerin türetimde oluşturduğu dolambaçları bulun ve terimin normal biçimini yazın.
:::

::: exercise exr:cuho-three-p {level=1}
1. $p \to p \to p$ tipindeki kapalı normal terimleri listeleyin. Etiketlerin adları farkıyla, bu formülün kaç normal türetimi vardır?
2. $(p \to p) \to p \to p$ tipinin sonsuz sayıda kapalı normal terimi olduğunu gösterin. Bunları Bölüm 2'nin hangi lemması listeler?
:::

::: exercise exr:cuho-de-morgan {level=2}
1. $\neg(p \vee q) \to \neg p \wedge \neg q$, $\neg p \wedge \neg q \to \neg(p \vee q)$ ve $\neg p \vee \neg q \to \neg(p \wedge q)$ tiplerinde kapalı terimler verin.
2. $\neg(p \wedge q) \to \neg p \vee \neg q$ formülünü çürüten, üç dünyalı bir Kripke modeli verin. Modeli `cuho -kripke` ile kontrol edin.
:::

::: exercise exr:cuho-remove-detour {level=2}
$M$ şu terim olsun:
$$ \begin{aligned} &(\lambda f{:}(p \to p) \vee q \to q \vee (p \to p).f(\operatorname{inl}_q(\lambda y{:}p.y))) \\ &\quad (\lambda s{:}(p \to p) \vee q.\operatorname{case} s \operatorname{of} \operatorname{inl} u \Rightarrow \operatorname{inr}_q u \mid \operatorname{inr} v \Rightarrow \operatorname{inl}_{p \to p} v). \end{aligned} $$

1. $M$'nin tipini yazın ve türetimini çizin.
2. $M$'yi @alg:cuho-normalize ile normalleştirin. Her dolambacın türünü ve her adımdan sonraki türetimi yazın.
3. Normal biçim, tikel evetlemenin hangi tarafını ispatlar? İzi `cuho -normalize` ile kontrol edin.
:::

::: exercise exr:cuho-search-by-hand {level=2}
@alg:cuho-inhabit algoritmasını $((p \to q) \to r) \to q \to r$ ve $\neg\neg(\neg\neg p \to p)$ formülleri üzerinde elle çalıştırın. İki arama ağacını çizin, terimleri yazın ve bunları `cuho -inhabit` çıktısıyla karşılaştırın. İkinci ağaçta hangi hedefler başarısız olur ve neden?
:::

::: exercise exr:cuho-kripke-refute {level=2}
Her formülü çürüten bir Kripke modeli bulun ve hangi dünyanın formülü zorlamadığını söyleyin.

1. $(p \to q) \vee (q \to p)$
2. $((p \wedge q) \to r) \to (p \to r) \vee (q \to r)$
3. $\neg\neg(p \vee q) \to \neg\neg p \vee \neg\neg q$
4. $(\neg\neg p \to p) \to p \vee \neg p$

Her modeli `cuho -kripke` ile kontrol edin.
:::

::: exercise exr:cuho-disjunction-use {level=2}
1. @prop:cuho-disjunction önermesini ve doğruluk tablolarını kullanarak, iki formül de klasik birer totoloji olduğu hâlde $\nvdash_{\mathrm{i}} (p \to q) \vee (q \to p)$ ve $\nvdash_{\mathrm{i}} \neg p \vee \neg\neg p$ olduğunu gösterin.
2. Aynı argüman $\nvdash_{\mathrm{i}} \neg\neg p \to p$ olduğunu da gösterebilir mi? Bunu bu bölümün hangi yöntemi gösterir?
:::

::: exercise exr:cuho-twenty {level=2 compute=true}
Yirmi formülün her biri için bir terim ya da bir karşı model yazdıran `cuho -twenty` komutunu çalıştırın.

1. $(\neg q \to \neg p) \to p \to q$ ve $((p \to q) \to q) \to (q \to p) \to p$ formüllerinin karşı modellerinin bu formülleri çürüttüğünü elle kontrol edin.
2. $\neg\neg\neg p \to \neg p$ ve $(\neg\neg p \to \neg\neg q) \to \neg\neg(p \to q)$ formüllerinin terimlerinin bu tiplere sahip olduğunu elle kontrol edin.
3. Terimi olmayan beş formülün her biri klasik bir totolojidir. $(\neg p \to p) \to p$ için, çift değillemesinin dolu olduğunu bir terimle ya da `cuho -inhabit` ile gösterin.
:::

::: exercise exr:cuho-lean-terms {level=2 lean=true}
Lean'de şu önermeleri taktiklerle değil, terimlerle ispatlayın. `fun`, anonim kurucu `⟨_, _⟩`, `.1`, `.2`, `Or.inl`, `Or.inr`, `Or.elim` ve `absurd` kullanın.

1. `(p → q) ∧ (q → r) → p → r`
2. `p ∨ q → q ∨ p`
3. `¬(p ∨ q) → ¬p ∧ ¬q` ve `¬p ∨ ¬q → ¬(p ∧ q)`
4. `p → ¬p → q`

Hiçbir ispatın bir aksiyom kullanmadığını `#print axioms` ile kontrol edin. Sonra `¬¬p → p` önermesini `Classical.byContradiction` ile ispatlayın ve bunun için `#print axioms` komutunun ne yazdırdığını ve nedenini söyleyin.
:::

::: lean exr:cuho-lean-terms
:::

::: exercise exr:cuho-negative-compute {level=2 compute=true}
1. $(p \wedge \neg q)^{\mathrm{N}}$, $(\neg\neg p \to p)^{\mathrm{N}}$ ve $(p \vee \neg p)^{\mathrm{N}}$ formüllerini @def:cuho-negative ile hesaplayın ve `Negative` ile kontrol edin.
2. @sec:cuho-classical kısmındaki $(\neg\neg p \to p)^{\mathrm{N}}$ teriminde bir $\operatorname{abort}$ vardır. Aynı tipte, $\operatorname{abort}$ içermeyen daha kısa bir kapalı terim bulun.
3. @alg:cuho-inhabit algoritmasının araması neden önce daha uzun terimi bulur?
:::

::: exercise exr:cuho-stable-facts {level=2}
$C$ ve $D$ formülleri için bu tiplerde kapalı terimler verin. İlk ikisi, @lem:cuho-stable ispatında metinde terimi bulunmayan olgulardır.

1. $\neg\neg(C \wedge D) \to \neg\neg C$
2. $\neg\neg(C \to D) \to C \to \neg\neg D$
3. $\neg\neg C \wedge \neg\neg D \to \neg\neg(C \wedge D)$
:::

::: exercise exr:cuho-glue {level=3}
Bu alıştırma, disjonksiyon özelliğini (@prop:cuho-disjunction) Kripke modelleriyle ispatlar.

1. $w$, bir $K$ Kripke modelinin bir dünyası olsun. $K_w$, $K$'nin $v \geq w$ olan dünyalarına, $K$'nin sıralamasına ve $V$ fonksiyonuna sahip model olsun. $K_w$'nin her $v$ dünyası için, $K_w$'de ancak ve ancak $K$'de $v \Vdash A$ ise $v \Vdash A$ olduğunu ispatlayın.
2. $\nvdash_{\mathrm{i}} A$ ve $\nvdash_{\mathrm{i}} B$ olsun. 1. maddeyi ve @thm:cuho-kripke-complete teoremini kullanarak, $r_1 \nVdash A$ ve $r_2 \nVdash B$ olacak şekilde kökleri $r_1$ ve $r_2$ olan sonlu $K_1$ ve $K_2$ modellerini alın. Bu ikisinden, ortak dünyaları olmadan ve ikisinin de altına $V(r) = \emptyset$ olan yeni bir $r$ kökü ekleyerek bir $K$ modeli yapın. $K$'nin bir Kripke modeli olduğunu ve $r \nVdash A \vee B$ olduğunu ispatlayın.
3. $\nvdash_{\mathrm{i}} A \vee B$ olduğu sonucuna varın.
:::

::: exercise exr:cuho-unravel {level=3}
$K = (W, \leq, V)$ sonlu bir Kripke modeli ve $w \in W$ olsun. $T$, $K$'de $w_0 = w$ ve $w_0 < w_1 < \dots < w_k$ olan $(w_0, w_1, \dots, w_k)$ sonlu dizilerinin kümesi olsun. $T$'yi “başlangıç parçasıdır” bağıntısıyla sıralayın ve bir diziye, son dünyasının $V(w_k)$ değişkenlerini verin.

1. $T$'nin, sıralaması $(w)$ köklü bir ağaç olan sonlu bir Kripke modeli olduğunu ispatlayın.
2. Bir dizinin $T$'de $A$'yı ancak ve ancak son dünyası $K$'de $A$'yı zorluyorsa zorladığını ispatlayın.
3. Sonlu bir karşı modeli olan bir formülün, sıralaması sonlu bir ağaç olan bir karşı modeli de olduğu sonucuna varın.
:::

::: exercise exr:cuho-glivenko {level=3}
1. $w$, bir Kripke modelinin maksimal bir dünyası olsun: üstünde başka dünya yoktur. Ancak ve ancak $A$ formülü F2'nin $V(w)$ değerlemesi altında doğruysa $w \Vdash A$ olduğunu ispatlayın.
2. Sonlu bir Kripke modelinde her dünyanın üstünde maksimal bir dünya bulunduğunu ispatlayın.
3. Glivenko teoremini ispatlayın: $A$ klasik bir totoloji ise $\vdash_{\mathrm{i}} \neg\neg A$ olur. 2. maddeyi ve @thm:cuho-kripke-complete teoremini kullanın.
4. $A = \neg\neg p \to p$ ve $A = p \vee \neg p$ için, Glivenko teoremindeki $\neg\neg A$ formülünü @prop:cuho-double-negation önermesindeki $A^{\mathrm{N}}$ çevirisiyle karşılaştırın.
:::

::: exercise exr:cuho-linear {level=3}
1. $(p \to q) \vee (q \to p)$ formülünün, sıralaması doğrusal olan her Kripke modelinin her dünyasında zorlandığını ispatlayın.
2. Bir $w$ dünyasının üstündeki herhangi iki dünyanın üstünde ortak bir dünya varsa, Kripke modeline yönlendirilmiş diyelim. $\neg p \vee \neg\neg p$ formülünün, yönlendirilmiş bir modelin her dünyasında zorlandığını ispatlayın.
3. @fig:cuho-kripke içindeki modellerden hangileri doğrusal, hangileri yönlendirilmiştir?
:::

::: exercise exr:cuho-howard1980 {level=4 source=howard1980}
Howard, eşlemeyi birinci mertebeden mantığa genişletti. İspat terimlerine şunları ekleyin: bir $x$ birey değişkeni üzerinde $\lambda x.M$ soyutlaması, dilin bir $t$ terimine $M t$ uygulaması, $\langle t, M \rangle$ ikilisi ve $\operatorname{let} \langle x, y \rangle = M \operatorname{in} N$.

1. Bu terimler için, F2'nin $\forall$ ve $\exists$ kurallarına (@def:fnd-forall-rules, @def:fnd-exists-rules) uyan tipleme kurallarını, @def:fnd-eigenvariable içindeki özdeğişken koşuluyla birlikte yazın.
2. $\forall$ ve $\exists$ türündeki dolambaçları ve bunların indirgenmiş terimlerini yazın ve indirgenmiş terimlerin tipi koruduğunu ispatlayın.
3. $M t$ kuralında terimin tipi, $t$ terimine bağlıdır. Bunun, birinci mertebeden mantığın tiplerini neden Bölüm 7 anlamında bağımlı tipler yaptığını açıklayın.
:::

::: exercise exr:cuho-statman1979 {level=4 source=statman1979}
Bu alıştırma, yalnızca $\to$ için doluluk probleminin PSPACE-zor olduğunu gösterir. Statman'ın ispatı nicelenmiş Boole formüllerini kodlar. Buradaki indirgeme, aynı türden daha basit bir indirgemedir. $\Phi$, her değişkenin bir kez bağlandığı ve $\neg$ işaretinin yalnızca değişkenlerin önünde bulunduğu, kapalı bir nicelenmiş Boole formülü olsun. Her $p$ değişkeni için iki atom $t_p$ ve $f_p$ alın, bir $\varphi$ alt formülünün her bulunuşu için de bir $a_\varphi$ atomu alın. $\Gamma$ şu formülleri içersin:

1. $\varphi$, $p$ ise $t_p \to a_\varphi$; $\varphi$, $\neg p$ ise $f_p \to a_\varphi$;
2. $\varphi = \psi \wedge \chi$ ise $a_\psi \to a_\chi \to a_\varphi$; $\varphi = \psi \vee \chi$ ise $a_\psi \to a_\varphi$ ve $a_\chi \to a_\varphi$;
3. $\varphi = \forall p.\psi$ ise $(t_p \to a_\psi) \to (f_p \to a_\psi) \to a_\varphi$;
4. $\varphi = \exists p.\psi$ ise $(t_p \to a_\psi) \to a_\varphi$ ve $(f_p \to a_\psi) \to a_\varphi$.

Ancak ve ancak $\Gamma \vdash_{\mathrm{i}} a_\Phi$ ise $\Phi$'nin doğru olduğunu ispatlayın. $\varphi$ üzerinde tümevarımı ve normal terimlerin biçimini (@lem:cuho-normal-shape) kullanın. Bunun için, $\varphi$'nin üstünde bağlanan her değişken için $t_p$ ya da $f_p$ içeren bir $\Delta$ kümesi alın. Nicelenmiş Boole formüllerinin doğruluğu PSPACE-tam olduğundan, problemin PSPACE-zor olduğu sonucuna varın.
:::
