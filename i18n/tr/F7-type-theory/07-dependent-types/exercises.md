---
title: Alıştırmalar
source: content/F7-type-theory/07-dependent-types/exercises.md
source_hash: "e82ae243"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dept-replicate {level=1}
$\mathrm{replicate}$ fonksiyonu $n$ ve $a : \mathrm{Nat}$ alır ve bütün elemanları $a$ olan, uzunluğu $n$ olan vektörü döndürür. Π-tipini yazın ve $\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero}$ teriminin tipini bulmak için $\Pi\mathrm{E}$ kuralını iki kez kullanın.
:::

::: exercise exr:dept-arrow {level=1}
Bu Π-tiplerinden hangileri oktur? Her oku $A \to B$ biçiminde yazın.

1. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$.
2. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Nat}$.
3. $\Pi v{:}\mathrm{Vec}\,\mathrm{zero}.\,\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
4. $\Pi A{:}\mathrm{Type}.\,A \to A$.
:::

::: exercise exr:dept-pair-projections {level=1}
$p = (\mathrm{succ}\,\mathrm{zero}, \mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil}) : \Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$ olsun. $\mathrm{fst}\,p$ ve $\mathrm{snd}\,p$ terimlerinin tiplerini bulun ve ikincisinin $\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ ile çevrilebilir olduğunu gösterin.
:::

::: exercise exr:dept-corner {level=1}
$A : *$ bağlamında her terimin tipini ve bir tipinin bulunduğu en küçük köşeyi verin.

1. $\lambda F{:}* \to *.\,\lambda X{:}*.\,F\,(F\,X)$.
2. $\lambda P{:}A \to *.\,\lambda x{:}A.\,P\,x \to P\,x$.
3. $\lambda X{:}*.\,\lambda Y{:}*.\,\Pi Z{:}*.\,(X \to Y \to Z) \to Z$.
:::

::: exercise exr:dept-elim-from-proj {level=2}
Güçlü toplamın kurallarına $p \equiv (\mathrm{fst}\,p, \mathrm{snd}\,p)$ η-kuralını ekleyin. O zaman $c[x := \mathrm{fst}\,p, y := \mathrm{snd}\,p]$ teriminin tipinin $\Sigma\mathrm{E}$ kuralındaki tip olduğunu ve terimin bu kuralın hesaplama kuralını sağladığını gösterin. η-kuralı neden gereklidir?
:::

::: exercise exr:dept-place {level=2}
F sistemini, $F\omega$ sistemini (tip operatörlü F sistemi) ve LF mantıksal çatısını λ-küpüne yerleştirin. Her biri için orada tipi olan ama altındaki hiçbir köşede tipi olmayan bir terim verin.
:::

::: exercise exr:dept-conversion {level=2}
Bu alıştırmada @eq:dept-infer ve @eq:dept-check kurallarını kullanın. Şu terimi ele alın:

$$ \mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero}\,(\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil}) $$

Bu terimin $\mathrm{Vec}\,((\lambda m.\,\mathrm{succ}\,m : \mathrm{Nat} \to \mathrm{Nat})\,(\mathrm{succ}\,\mathrm{zero}))$ tipine karşı denetlendiğini gösterin. İki tip yazıldığı biçimde hangi kip değişiminde birbirinden farklıdır?
:::

::: exercise exr:dept-exists-snd {level=2}
1. $\exists x{:}A.\,P\,x$ için bir ikinci izdüşüm, $h$ ispatından kurulan ve $h$, $\langle n, q\rangle$ iken $w = n$ olan, $A$ tipinde bir $w$ terimi için $P\,w$ tipinde olurdu. @prop:dept-exists önermesini kullanarak $A = \mathrm{Nat}$ için genel olarak böyle bir $w$ bulunmadığını gösterin.
2. Lean'de `fun h : ∃ n : Nat, n > 2 => match h with | ⟨n, _⟩ => n` reddedilir. İleti, @sec:dept-sigma kısmındaki hangi kuralın uygulandığını gösterir?
3. Tanığın bir ispatın içinde kullanılmasına izin verildiğini gösterin: `(∃ n : Nat, n > 2) → ∃ n : Nat, n > 1` için bir Lean ispatı verin.
:::

::: exercise exr:dept-leibniz {level=2}
Leibniz eşitliğinin simetrisini ispatlayın: $\mathrm{Eq}$, @eq:dept-leibniz içindeki gibi olmak üzere $\Pi A{:}*.\,\Pi x\,y{:}A.\,\mathrm{Eq}\,A\,x\,y \to \mathrm{Eq}\,A\,y\,x$ tipinde bir terim verin ve tipini denetleyin.
:::

::: exercise exr:dept-nbe-hand {level=2}
@alg:dept-nbe algoritmasını, $y$ serbest olmak üzere $(\lambda x\,y.\,x)\,y$ üzerinde elle çalıştırın. Değeri, geri okumanın yaptığı çağrıyı ve sonucu verin. Bağlı değişken neden yeniden adlandırılmalıdır?
:::

::: exercise exr:dept-compute {level=2}
`examples/F7/dept` içindeki `dept -check` komutunu, $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n)$ tipine karşı Π örneği $\lambda n\,v.\,\mathrm{cons}\,n\,\mathrm{zero}\,v$ üzerinde ve $\Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$ tipine karşı Σ örneği $(\mathrm{one}, \mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil})$ üzerinde çalıştırın. Her kipin satırlarını sayın. Σ örneğinde tip, karşılaştırmadan önce hangi çevrim adımında ve hangi kuralla değişti?
:::

::: exercise exr:dept-sr-sigma {level=3}
Özne indirgemesini (@thm:dept-subject-reduction), denetleyicinin sistemindeki güçlü toplamın izdüşüm kurallarına genişletin. Σ için kullandığınız üretim ve birebirlik durumlarını belirtin.
:::

::: exercise exr:dept-decidable-go {level=3}
`conv` fonksiyonunun, tipli iki $A$ ve $B$ tipinin değerleri üzerinde ancak ve ancak $A \equiv B$ ise evet cevabı verdiğini ispatlayın. Sonra normal biçimi olan ama üzerinde `Normalize` fonksiyonunun durmadığı tipsiz bir terim verin ve ispatın başarısız olan adımını söyleyin.
:::

::: exercise exr:dept-bidir-annotate {level=3}
Denetleyicinin sisteminde $\Gamma \vdash t : A$ olsun ve $t$ normal olmasın. Uygulanan her λ'ya ve izdüşümü alınan her ikiliye tipini tip notu olarak ekleyin ve bütün λ'ların tanım kümelerini silin. Sonucun $A$ tipine karşı denetlendiğini ispatlayın.
:::

::: exercise exr:dept-fomega {level=3}
@prop:dept-system-f önermesini $F\omega$ sistemine genişletin: türlerini, tiplerini ve terimlerini $\lambda\omega$ sistemine çevirin ve tiplemenin korunduğunu ispatlayın.
:::

::: exercise exr:dept-coquand1988 {level=4 source=coquand1988}
Coquand ve Huet'ten uyarlanmıştır. $\lambda C$ içinde çalışın ve @thm:dept-coc-sn teoremini kullanın.

1. $\bot = \Pi C{:}*.\,C$ tipinde kapalı normal terim bulunmadığını gösterin ve $\lambda C$ sisteminin tutarlı olduğu sonucunu çıkarın.
2. $\Pi X{:}*.\,X \to X$ tipinde, normal biçimdeki bütün kapalı terimleri bulun.
:::

::: exercise exr:dept-barendregt1992 {level=4 source=barendregt1992}
Barendregt'ten uyarlanmıştır. $\lambda P$ sisteminden $\lambda{\to}$ sistemine, tiplerin terimlere bağımlılığını silen bir $|\cdot|$ dönüşümü tanımlayın. Bir türün $P$ değişkeni bir tip değişkeni olur, $|P\,t| = |P|$, bir aile için $|\lambda x{:}A.B| = |B|$, $|\Pi x{:}A.B| = |A| \to |B|$ olur ve terimlerde $|\lambda x{:}A.t| = \lambda x{:}|A|.\,|t|$ ile $|t\,u| = |t|\,|u|$ geçerlidir.

1. İki tip $A$ ve $B$ için $A \equiv B$ olmasının $|A| = |B|$ verdiğini gösterin.
2. $A$ bir tip olmak üzere $\Gamma \vdash t : A$ olmasının $|\Gamma| \vdash |t| : |A|$ verdiğini gösterin. Burada $|\Gamma|$, terim değişkenlerini silinmiş tiplerle tutar.
3. Terimlerin bir redeksi üzerindeki bir β-adımının tek bir β-adımına dönüştüğünü gösterin ve hiçbir adıma dönüşmeyen bir β-adımı verin.
:::

::: exercise exr:dept-lean-sigma {level=2 lean=true}
`p : (n : Nat) × Fin (n + 1)` terimi `⟨3, 2⟩` olsun. Lean'de `rfl` ile `p.fst = 3` ve `p.snd = 2` olduğunu ispatlayın. İkinci ifade neden iyi biçimlidir ve `2` sayısal sabiti hangi tipi alır?
:::

::: lean exr:dept-lean-sigma
:::
