---
title: "Π-tipleri"
source: content/F7-type-theory/07-dependent-types/02-dept-pi.md
source_hash: "1a53a24f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağımlı tiplerde bir tip değişkenler içerebilir. Bu yüzden $\Gamma \vdash t : A$ yargısının (@def:stlc-typing) yanında, $\Gamma \vdash A : \mathrm{Type}$ yargısı $A$'nın $\Gamma$ bağlamında bir tip olduğunu söyler. $x_1 : A_1, \dots, x_n : A_n$ bağlamı her değişkeni bir kez bildirir ve her $A_i$, kendisinden önceki bağlamda bir tiptir. Dolayısıyla $A_i$, $x_1, \dots, x_{i-1}$ değişkenlerini içerebilir.

::: definition def:dept-pi (Π-tipi)
$\Gamma \vdash A : \mathrm{Type}$ olsun ve $B$, $\Gamma, x : A$ bağlamında bir tip olsun. **Π-tipi** (Π-type) $\Pi x{:}A.B$, her $a : A$ elemanını $B[x := a]$ tipinden bir terime gönderen fonksiyonların tipidir. Oluşum, giriş ve eleme kuralları şunlardır:
$$ \begin{gathered} \dfrac{\Gamma \vdash A : \mathrm{Type} \quad \Gamma, x : A \vdash B : \mathrm{Type}}{\Gamma \vdash \Pi x{:}A.B : \mathrm{Type}}\ \Pi\mathrm{F} \qquad \dfrac{\Gamma, x : A \vdash b : B}{\Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \Pi\mathrm{I} \\[8pt] \dfrac{\Gamma \vdash f : \Pi x{:}A.B \quad \Gamma \vdash a : A}{\Gamma \vdash f\,a : B[x := a]}\ \Pi\mathrm{E} \end{gathered} $$
Hesaplama kuralı ise β-kuralı $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$ olur. $x$ değişkeni $B$ içinde ve $b$ içinde bağlıdır.
:::

::: lean def:dept-pi
:::

@fig:dept-pi dört kuralı yan yana koyuyor. $\Pi\mathrm{E}$ kuralında $f\,a$ teriminin tipi yalnızca $a$'nın tipine değil, $a$ argümanının kendisine de bağlıdır. $\mathrm{cons}$ için ve $\mathrm{succ}\,\mathrm{zero}$ argümanı için bu kural şunu verir:
$$ \mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero}) : \mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero}) \to \mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})). $$

::: figure fig:dept-pi {fig=f7-dept-pi width=1.0}
Π-tipinin oluşum, giriş, eleme ve hesaplama kuralları. Alttaki şerit, $x$'in $B$ içinde serbest olmadığı durumu gösterir: Π-tipi okun kendisidir ve kurallar basit tipli hesabın kurallarıdır.
:::

Bir bağlamın sırası önemlidir: $n : \mathrm{Nat}, v : \mathrm{Vec}\,n$ bağlamında bildirimler yer değiştiremez. @sec:dept-cube çevrim kuralını verene kadar, hesaplama farkıyla eşit olan tipler aynı tip sayılır.

::: proposition prop:dept-arrow (Ok bir Π-tipidir)
$x$, $B$ içinde serbest olmayan bir değişken olsun ve $\Pi x{:}A.B$ için $A \to B$ yazalım. O zaman $A \to B$ için $\Pi\mathrm{F}$, $\Pi\mathrm{I}$ ve $\Pi\mathrm{E}$ kuralları fonksiyon tipinin kurallarıdır ve basit tipli hesabın $\to\mathrm{I}$ ve $\to\mathrm{E}$ kuralları bunların örnekleridir.
:::

::: proof
$x$, $B$ içinde serbest olmadığından $B[x := a]$ yerine koyması $B$'dir. Dolayısıyla $\Pi\mathrm{E}$, $f : A \to B$ ve $a : A$ için $f\,a : B$ sonucunu çıkarır ve bu $\to\mathrm{E}$'dir. $\Pi\mathrm{I}$ kuralı, $\Gamma, x : A \vdash b : B$ yargısından $\lambda x{:}A.b : A \to B$ sonucunu çıkarır ve bu $\to\mathrm{I}$'dir. $\Pi\mathrm{F}$ kuralında $B$ tipi $x$'i kullanmaz. Bu yüzden $\Gamma, x : A \vdash B : \mathrm{Type}$ öncülü ancak ve ancak $\Gamma \vdash B : \mathrm{Type}$ ise sağlanır. Bu, zayıflatmayı ve güçlendirmeyi (kullanılmayan bir bildirimin silinmesi) kullanır. İkisi de bu bölümdeki bütün sistemlerde geçerlidir [@barendregt1992].
:::

::: lean prop:dept-arrow
:::

Lean'de `(x : A) → B x` ifadesi $\Pi x{:}A.B$'dir ve `∀ n : Nat, P n` ifadesi `(n : Nat) → P n` ile aynı terimdir (@sec:typ-dependent):

```lean
example : (∀ n : Nat, n + 0 = n) = ((n : Nat) → n + 0 = n) := rfl
example (P : Nat → Prop) (h : ∀ n, P n) : P 3 := h 3
```

Dolayısıyla tip olarak önermeler anlayışında (@def:typ-propositions-as-types) evrensel niceleyici, `Prop` içine giden bir Π-tipidir.

::: proposition prop:dept-forall-rules (∀ kuralları Π kurallarıdır)
$A$ bir tip olsun ve $P$, $A$ üzerinde bir önerme ailesi olsun, yani $\Gamma, x : A \vdash P\,x : \mathrm{Prop}$ olsun. $\forall x{:}A.\,P\,x$ ifadesini $\Pi x{:}A.\,P\,x$ olarak, bir ispatı da önermenin bir terimi olarak okuyun. O zaman @def:fnd-forall-rules içindeki ${\forall}\mathrm{E}$ kuralı $\Pi\mathrm{E}$'dir. Özdeğişken koşuluyla (@def:fnd-eigenvariable) birlikte ${\forall}\mathrm{I}$ kuralı ise $\Pi\mathrm{I}$'dir.
:::

::: proof
$f : \Pi x{:}A.\,P\,x$ ve $a : A$ için $\Pi\mathrm{E}$ kuralı $f\,a : P\,a$ sonucunu verir ve bu ${\forall}\mathrm{E}$'dir. Yerine koyma yakalamadan kaçınır (@sec:ulc-substitution), bu yüzden terim her zaman yerine konabilir.

${\forall}\mathrm{I}$ için $b$, $\Gamma, x : A$ bağlamında $P\,x$'in bir ispatı olsun. Açık varsayımları $\Gamma$ içindeki $h : C$ biçiminde ispat değişkenleridir ve $x$, $\Gamma$'nın tamamından sonra gelir. Bu yüzden $x$ hiçbir $C$ içinde serbest değildir: özdeğişken koşulu budur. O zaman $\Pi\mathrm{I}$ kuralı $\lambda x{:}A.b : \Pi x{:}A.\,P\,x$ sonucunu verir. Tersine, $x$ bir $h : C$ açık varsayımında serbestse $x$, $h$'den önce bildirilmiştir ve $\Pi\mathrm{I}$ yalnızca bağlamın son değişkenini bağlar. Bu yüzden kural, özdeğişken koşulunun istediği gibi $x$'i bağlayamaz.
:::

::: lean prop:dept-forall-rules
:::

::: check chk:dept-pi
1. $\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil}$ teriminin tipini, $\Pi\mathrm{E}$'nin her kullanımını göstererek verin.
2. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n \to \mathrm{Nat}$ bir ok tipi midir?
3. $v : \mathrm{Vec}\,n, n : \mathrm{Nat}$ bağlamı neden ortaya çıkamaz?
:::
