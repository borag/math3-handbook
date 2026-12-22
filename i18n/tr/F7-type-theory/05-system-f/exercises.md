---
title: Alıştırmalar
source: content/F7-type-theory/05-system-f/exercises.md
source_hash: "06abccbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sysf-derive {level=1}
$\vdash \mathrm{id}\,[\mathrm{Bool}]\,\mathrm{true} : \mathrm{Bool}$ ifadesinin ve @sec:sysf-why içindeki gibi tanımlanan $\mathrm{comp}$ için $\vdash \mathrm{comp} : \forall X.\forall Y.\forall Z.(Y \to Z) \to (X \to Y) \to X \to Z$ ifadesinin türetimlerini verin. Her adımda kuralın adını yazın ve sonucu `sysf -check` ile karşılaştırın.
:::

::: exercise exr:sysf-typable {level=1}
Her terim için ya tipini verin ya da her denemenin başarısız olduğu kuralı ve nedenini yazın.

1. $\Lambda X.\lambda x{:}X.\lambda f{:}X \to X.f\,(f\,x)$
2. $\lambda x{:}\forall X.X \to X.x\,x$
3. $\Lambda X.\lambda x{:}X.x\,[X]$
:::

::: exercise exr:sysf-bool-ops {level=1}
$\mathrm{or} : \mathrm{Bool} \to \mathrm{Bool} \to \mathrm{Bool}$ terimini, ilk argümanının tek bir örneğini kullanarak yazın. $\mathrm{or}\,\mathrm{false}\,\mathrm{true}$ terimini elle normal sırayla indirgeyin, $\beta$ ve $\beta\forall$ adımlarını sayın ve sonucu `sysf -norm` ile karşılaştırın.
:::

::: exercise exr:sysf-exp {level=2}
$\mathrm{exp}_1 = \lambda m{:}\mathrm{Nat}.\lambda n{:}\mathrm{Nat}.n\,[\mathrm{Nat}]\,(\mathrm{mul}\,m)\,\overline{1}$ ve $\mathrm{exp}_2 = \lambda m{:}\mathrm{Nat}.\lambda n{:}\mathrm{Nat}.\Lambda X.n\,[X \to X]\,(m\,[X])$ olsun.

1. İkisinin de tipinin $\mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat}$ olduğunu ve $n \ge 1$ iken ikisinin de $\overline{m}$, $\overline{n}$ argümanlarını $\overline{m^n}$ ile β-eşit bir terime gönderdiğini gösterin. $\mathrm{exp}_2$, $n = 0$ için ne verir?
2. İkisinin $\overline{2}$, $\overline{3}$ üzerindeki adımlarını `sysf -norm` ile sayın ve farkı açıklayın.
3. İkisinden hangisi, $\mathrm{Nat}$ yerine sabit bir $A$ için $N_A$ konarak basit tipli λ-hesabında tiplenebilir?
:::

::: exercise exr:sysf-sum-swap {level=2}
@sec:sysf-encodings kütüphanesiyle kapalı bir $\mathrm{swap} : \forall A.\forall B.A + B \to B + A$ terimi yazın ve $\mathrm{swap}\,[A]\,[B]\,(\mathrm{inl}\,[A]\,[B]\,a) =_\beta \mathrm{inr}\,[B]\,[A]\,a$ olduğunu gösterin. $A = \mathrm{Nat}$, $B = \mathrm{Bool}$, $a = \overline{2}$ durumunu `sysf -norm` ile kontrol edin.
:::

::: exercise exr:sysf-two-points {level=2}
$\vdash M : \mathrm{Bool}$ olsun. @thm:sysf-abstraction ile ve $u\,[B]\,b\,c =_\beta v$ olan $(u, v)$ ikililerinden oluşan $R : \mathrm{Bool} \leftrightarrow B$ bağıntısıyla, her kapalı $B$ tipi ve $B$ tipinde her kapalı $b$, $c$ terimi için $M\,[B]\,b\,c =_\beta M\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}\,[B]\,b\,c$ olduğunu gösterin. Normalleşmeyi kullanmayın.
:::

::: exercise exr:sysf-exists {level=2}
$T = \exists Y.Y \times (Y \to \mathrm{Bool})$ olsun. Bu, gizli bir durumu ve tek bir yöntemi olan nesnelerin tipidir.

1. @prop:sysf-connectives önermesinin 4. maddesiyle, $\mathrm{pack} = \Lambda X.\lambda k{:}(\forall Y.Y \times (Y \to \mathrm{Bool}) \to X).k\,[\mathrm{Bool}]\,(\mathrm{pair}\,[\mathrm{Bool}]\,[\mathrm{Bool} \to \mathrm{Bool}]\,\mathrm{true}\,\mathrm{not})$ teriminin $T$ tipinde olduğunu gösterin.
2. Yöntemi duruma uygulayan kapalı bir $\mathrm{run} : T \to \mathrm{Bool}$ terimi yazın ve $\mathrm{run}\,\mathrm{pack}$ terimini `sysf -norm` ile indirgeyin.
3. $\exists$ eleme kuralı, neden bir programın durumu $T$ tipindeki bir terimin dışına çıkarmasına izin vermez?
:::

::: exercise exr:sysf-lean-connectives {level=2 lean=true}
@sec:sysf-logic içindeki tarzda, Lean'de $\vee$ ve $\exists$ için impredikatif tanımlarla `ImpOr (A B : Prop) : Prop` ve `ImpEx {α : Type} (P : α → Prop) : Prop` tanımlayın, `ImpOr A B ↔ A ∨ B` ve `ImpEx P ↔ ∃ a, P a` önermelerini ispatlayın ve `#print axioms` ile ispatların hiçbir aksiyom kullanmadığını kontrol edin.
:::

::: lean exr:sysf-lean-connectives
:::

::: exercise exr:sysf-erasure {level=3}
1. $|M[x := N]| = |M|[x := |N|]$ ve $|M[X := B]| = |M|$ olduğunu gösterin.
2. Bir $M \to_\beta N$ $\beta$-adımının $|M| \to_\beta |N|$ verdiğini ve bir $\beta\forall$-adımının $|M| = |N|$ verdiğini gösterin.
3. Yalnızca $\beta\forall$-adımları kullanan her indirgemenin sonlu olduğunu gösterin.
4. $|M|$ güçlü normalleşen ise $M$'nin de güçlü normalleşen olduğu sonucunu çıkarın.
:::

::: exercise exr:sysf-numeral-free {level=3}
$\vdash M : \mathrm{Nat}$ olsun. $h : B \to C$, $k : B \to B$, $k' : C \to C$ ve $b : B$ kapalı terimler olsun ve $B$ tipindeki her kapalı $u$ için $h\,(k\,u) =_\beta k'\,(h\,u)$ olsun. $h\,(M\,[B]\,k\,b) =_\beta M\,[C]\,k'\,(h\,b)$ olduğunu gösterin. Bu, $M = \overline{n}$ için ne söyler, $M = \Lambda X.\lambda f{:}X \to X.f$ için ne söyler?
:::

::: exercise exr:sysf-identity-extension {level=3}
$\mathrm{Bool}$ tipindeki her kapalı $b$ terimi için $(b, b\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}) \in [\![\mathrm{Bool}]\!]$ olduğunu normalleşmeyi kullanmadan gösterin. $b$ için @thm:sysf-abstraction teoremini kullanın. Verilen $R : B \leftrightarrow C$ ve $(u, u'), (v, v') \in R$ için, $(x, y\,[C]\,u'\,v') \in R$ olan $(x, y)$ ikililerinden oluşan $R'' : B \leftrightarrow \mathrm{Bool}$ bağıntısını kullanın.
:::

::: exercise exr:sysf-filter {level=3}
$\forall X.(X \to \mathrm{Bool}) \to \mathrm{List}\,X \to \mathrm{List}\,X$ tipinin bedava teoremini @prop:sysf-map önermesindeki biçimde yazın ve ispatlayın. Bu tipte bir $s$ terimi, kapalı $f : B \to C$ ve $p : C \to \mathrm{Bool}$ ve oradaki gibi standart $l$ ve $l'$ listeleri için, $\mathrm{map}\,[B]\,[C]\,f\,(s\,[B]\,(\lambda u{:}B.p\,(f\,u))\,l)$ terimini $s\,[C]\,p\,l'$ ile ilişkilendirin. Bu, bir listeyi süzen fonksiyon hakkında ne söyler?
:::

::: exercise exr:sysf-wadler1989 {level=4 source=wadler1989b}
$\vdash m : \forall X.\forall Y.(X \to Y) \to \mathrm{List}\,X \to \mathrm{List}\,Y$ olsun, $f : B \to C$ kapalı olsun ve $l = [b_1, \dots, b_n]_B$ olsun. Şunu gösterin:
$$ m\,[B]\,[C]\,f\,l\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C]) =_\beta \mathrm{map}\,[B]\,[C]\,f\,(m\,[B]\,[B]\,(\lambda x{:}B.x)\,l). $$
Yani $\mathrm{map}$ tipindeki bir terim, yeniden kurma farkıyla, birim fonksiyonla ne yaptığıyla belirlenir. @thm:sysf-abstraction teoremini, $X$ yerine $B$ üzerindeki β-eşitliği ve $Y$ yerine $f$'nin grafiği alınarak kullanın.
:::

::: exercise exr:sysf-reynolds1984 {level=4 source=reynolds1984}
$D$, en az iki elemanlı bir küme olsun ve $S$ kümeleri için $F(S) = (S \to D) \to D$ olsun. Burada $S \to D$, tüm fonksiyonların kümesidir. $g \colon S \to S'$ için $F(g)(\varphi) = \lambda q.\varphi(q \circ g)$ olsun.

1. $F$'nin $\mathsf{Set}$'ten $\mathsf{Set}$'e bir funktör olduğunu gösterin.
2. Bir $F$-cebiri, bir $\mathrm{in} \colon F(T) \to T$ fonksiyonu olan bir $T$ kümesidir. Her $(S, a)$ cebiri için $h \circ \mathrm{in} = a \circ F(h)$ koşulunu sağlayan tek bir $h \colon T \to S$ varsa bu cebire başlangıç cebiri denir. O zaman $\mathrm{in}$'in birebir örten olduğunu gösterin.
3. Cantor teoremiyle, herhangi bir $S$ kümesi için $F(S)$'ten $S$'ye bir birebir fonksiyon olmadığını gösterin.
4. Model @thm:sysf-reynolds teoremindeki gibi olsun ve $D$, $\mathrm{Bool}$ tipinin kümesi olsun. İspatın zor adımı, $\forall X.(F(X) \to X) \to X$ tipinin kümesinden bir başlangıç $F$-cebiri kurar. Bu adımı verilmiş kabul edin ve ispatı bitirin.
:::
