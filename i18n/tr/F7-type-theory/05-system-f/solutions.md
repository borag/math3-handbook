---
title: Çözümler
source: content/F7-type-theory/05-system-f/solutions.md
source_hash: "eb01b144"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sysf-rules
1. $\mathrm{id} = \Lambda X.\lambda x{:}X.x$ terimi, var, ${\to}\mathrm{I}$ ve ${\forall}\mathrm{I}$ ile $\forall X.X \to X$ tipine sahiptir. Sonra $B = \forall X.X \to X$ ile ${\forall}\mathrm{E}$ kuralı $\vdash \mathrm{id}\,[\forall X.X \to X] : (\forall X.X \to X) \to \forall X.X \to X$ yargısını verir. $\mathrm{id}$'nin ikinci kopyasıyla ${\to}\mathrm{E}$ kuralı $\forall X.X \to X$ tipini verir. `sysf -check` aynı ağacı, $\mathrm{id}$ bir yaprak olacak biçimde yazdırır.
2. $\forall W.X \to W \to Y$: bağlı $Y$ yeniden adlandırılır, böylece yerine konan $Y$ yakalanmaz.
3. Önce $(\lambda x{:}A.x)\,N$ terimine bir $\beta\forall$-adımı, sonra $N$ terimine bir $\beta$-adımı. Silinmiş biçimler $(\lambda x.x)\,|N|$, yine $(\lambda x.x)\,|N|$ ve $|N|$'dir.
:::

::: answer chk:sysf-encodings
1. $\mathrm{and} = \lambda a{:}\mathrm{Bool}.\lambda b{:}\mathrm{Bool}.a\,[\mathrm{Bool}]\,b\,\mathrm{false}$.
2. $\lambda x$ içermediği için $\Lambda X.\lambda f.\lambda x.f^n x$ biçiminde değildir. $[A]$, $f$ ve $a$ ile uygulandığında, $\overline{1}$ gibi $f\,a$ verir. Bu terimin η-açılımı $\overline{1}$'dir.
3. $\mathrm{cons}\,[A]\,a\,(\mathrm{cons}\,[A]\,b\,(\mathrm{nil}\,[A]))$. Ekleme sonucu $\Lambda X.\lambda c{:}A \to X \to X.\lambda n{:}X.c\,a\,(c\,b\,n)$ olup $[a, b]$ listesinin normal biçimidir. `sysf -norm` bunu $a = \overline{1}$, $b = \overline{2}$ için $26$ adımda bulur.
:::

::: answer chk:sysf-logic
1. $\lambda p{:}A \wedge B.\Lambda X.\lambda k{:}B \to A \to X.p\,[X]\,(\lambda a{:}A.\lambda b{:}B.k\,b\,a)$.
2. $\Lambda X.\lambda k{:}(\forall Y.Y \to X).k\,[\forall Z.Z \to Z]\,\mathrm{id}$. Bu terim, @prop:sysf-connectives önermesinin 4. maddesinden $B = \forall Z.Z \to Z$ ve $M = \mathrm{id}$ ile elde edilir. Formül, geçerli olan bir önermenin var olduğunu söyler ve $\forall Z.Z \to Z$ geçerli olan bir önermedir.
3. Aksi hâlde kural fazlasını ispatlar. $A = Y$, $C = Y$ ve $N = y$ ile $\exists Y.Y$ için kapalı bir ispat, açık varsayımı olmayan bir $Y$ ispatına dönüşür. O zaman ${\forall}\mathrm{I}$ kuralı $\bot$ için kapalı bir ispat verir. Terimler cinsinden, bağlı değişken yeniden adlandırıldıktan sonra $P\,[Y]$ terimi $\forall Y'.Y' \to Y$ tipinde bir argüman bekler ve $\Lambda Y.\lambda y{:}Y.y$ bu tipe sahip değildir.
:::

::: answer chk:sysf-parametricity
1. Tüm kapalı $B$, $C$ tipleri, tüm $R : B \leftrightarrow C$ bağıntıları ve tüm $(b, c), (b', c') \in R$ için: $(f\,[B]\,b\,b', g\,[C]\,c\,c') \in R$.
2. $u =_\beta b$ ve $u =_\beta u'$ ise $u' =_\beta b$ olur, çünkü $=_\beta$ bir denklik bağıntısıdır. Aynısı $v$ için de geçerlidir.
3. İki taraf da $\mathrm{nil}\,[C]$ ile β-eşittir: boş listeye $\mathrm{map}$ uygulamak boş listeyi verir. Önerme bu $r$ için bundan fazlasını söylemez.
:::

## Çözümler

::: solution exr:sysf-derive
$\mathrm{id}\,[\mathrm{Bool}]\,\mathrm{true}$ için: ${\to}\mathrm{E}$ kuralı şu öncüllerle uygulanır: $\vdash \mathrm{id} : \forall X.X \to X$ yargısından ${\forall}\mathrm{E}$ ile $\vdash \mathrm{id}\,[\mathrm{Bool}] : \mathrm{Bool} \to \mathrm{Bool}$ ve $x : X, y : X \vdash x : X$ var yargısı üzerinde iki ${\to}\mathrm{I}$ ve ${\forall}\mathrm{I}$ ile $\vdash \mathrm{true} : \mathrm{Bool}$. $\mathrm{comp}$ için: $g : Y \to Z, f : X \to Y, x : X$ bağlamında ${\to}\mathrm{E}$ kuralı $f\,x : Y$ ve sonra $g\,(f\,x) : Z$ verir. Üç ${\to}\mathrm{I}$ boş bağlamda $(Y \to Z) \to (X \to Y) \to X \to Z$ verir. Bağlam boş olduğundan yan koşulları sağlanan üç ${\forall}\mathrm{I}$ de tipi verir. `sysf -check`, $\mathrm{id}$ ve $\mathrm{true}$ terimlerini `def` yaprağı olarak yazdırır.
:::

::: solution exr:sysf-typable
1. $\forall X.X \to (X \to X) \to X$.
2. ${\to}\mathrm{E}$ adımında başarısız olur: $x$ terimi $\forall X.X \to X$ tipindedir ve bu bir ok tipi değildir. Terimin, $x\,[\forall X.X \to X]\,x$ gibi bir örneğe ihtiyacı vardır.
3. ${\forall}\mathrm{E}$ adımında başarısız olur: $x$ terimi $X$ tipindedir ve bu $\forall X.A$ biçiminde bir tip değildir.
:::

::: solution exr:sysf-bool-ops
$\mathrm{or} = \lambda a{:}\mathrm{Bool}.\lambda b{:}\mathrm{Bool}.a\,[\mathrm{Bool}]\,\mathrm{true}\,b$. Normal sırada $\mathrm{or}\,\mathrm{false}\,\mathrm{true}$ terimi iki $\beta$-adımıyla $\mathrm{false}\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{true}$ terimine, bir $\beta\forall$-adımıyla $(\lambda x{:}\mathrm{Bool}.\lambda y{:}\mathrm{Bool}.y)\,\mathrm{true}\,\mathrm{true}$ terimine ve iki $\beta$-adımıyla $\mathrm{true}$ terimine gider: $4$ $\beta$-adımı ve $1$ $\beta\forall$-adımı. `sysf -norm` de bunu yazdırır.
:::

::: solution exr:sysf-exp
1. $\mathrm{exp}_1$ içinde $n\,[\mathrm{Nat}] : (\mathrm{Nat} \to \mathrm{Nat}) \to \mathrm{Nat} \to \mathrm{Nat}$ ve $\mathrm{mul}\,m : \mathrm{Nat} \to \mathrm{Nat}$ olur. $\mathrm{exp}_2$ içinde $m\,[X] : (X \to X) \to X \to X$ olur ve bu $(X \to X) \to (X \to X)$ tipidir. Böylece $n\,[X \to X]\,(m\,[X]) : (X \to X) \to X \to X$ olur ve ${\forall}\mathrm{I}$ kuralı $\mathrm{Nat}$ tipini verir. @prop:sysf-numerals gereğince $\mathrm{exp}_1\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta (\mathrm{mul}\,\overline{m})^n\,\overline{1} \twoheadrightarrow_\beta \overline{m^n}$. $\mathrm{exp}_2$ için $\overline{m}\,[X]\,f \twoheadrightarrow_\beta \lambda x{:}X.f^m x$ ve $\overline{m}\,[X]\,(\lambda x{:}X.f^j x) \twoheadrightarrow_\beta \lambda x{:}X.f^{jm} x$ olur. Dolayısıyla $n \ge 1$ üzerinde tümevarımla, $\overline{m}\,[X]$ terimini $f$ üzerine $n$ kez uygulamak $\lambda x{:}X.f^{m^n} x$ verir ve $\mathrm{exp}_2\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m^n}$ olur. $n = 0$ için $0$ kez uygulama $f$ verir, yani $\mathrm{exp}_2\,\overline{m}\,\overline{0} \twoheadrightarrow_\beta \Lambda X.\lambda f{:}X \to X.f$ olur. Bu, @prop:sysf-booleans önermesindeki fazladan normal terimdir. $\overline{1}$'den farklı bir normal biçimdir, bu yüzden @thm:sysf-church-rosser gereğince $\overline{1}$ ile β-eşit değildir, ancak $\overline{1}$ onun η-açılımıdır.
2. $\overline{2}$, $\overline{3}$ üzerinde: $\mathrm{exp}_1$ için $206$ adım ($160$ $\beta$, $46$ $\beta\forall$), $\mathrm{exp}_2$ için $24$ adım ($16$ $\beta$, $8$ $\beta\forall$) gerekir. Birincisi her kuvveti tekrarlı toplamayla bir sayı terimi olarak kurar. İkincisi yineleyicileri bileştirir ve $\overline{8}$ sayı terimi yalnızca normal biçimde ortaya çıkar.
3. Hepsi için tek bir $N_A$ kullanılacaksa hiçbiri. $\lambda m.\lambda n.n\,(\mathrm{mul}\,m)\,\overline{1}$ silinmiş biçimi $n : N_{N_A}$ ister. $\mathrm{exp}_2$ teriminin silinmiş biçimi $\lambda m.\lambda n.n\,m$ ise $m : N_A$ ve $n : N_{A \to A}$ ister. F sisteminde tek bir sayı terimi iki tipte de kullanılır.
:::

::: solution exr:sysf-sum-swap
$\mathrm{swap} = \Lambda A.\Lambda B.\lambda s{:}A + B.s\,[B + A]\,(\mathrm{inr}\,[B]\,[A])\,(\mathrm{inl}\,[B]\,[A])$. Birinci fonksiyon $A \to B + A$, ikincisi $B \to B + A$ tipindedir. Sonra $\mathrm{swap}\,[A]\,[B]\,(\mathrm{inl}\,[A]\,[B]\,a) \twoheadrightarrow_\beta \mathrm{inl}\,[A]\,[B]\,a\,[B + A]\,(\mathrm{inr}\,[B]\,[A])\,(\mathrm{inl}\,[B]\,[A]) \twoheadrightarrow_\beta \mathrm{inr}\,[B]\,[A]\,a$. $\overline{2}$ için `sysf -norm`, $\mathrm{inr}\,[\mathrm{Bool}]\,[\mathrm{Nat}]\,\overline{2}$ teriminin normal biçimine $12$ adımda ($5$ $\beta$, $7$ $\beta\forall$) ulaşır.
:::

::: solution exr:sysf-two-points
$R$ çevrim altında kapalıdır. $\mathrm{true}\,[B]\,b\,c =_\beta b$ olduğundan $(\mathrm{true}, b) \in R$ ve $(\mathrm{false}, c) \in R$. @thm:sysf-abstraction gereğince $(M, M) \in [\![\forall X.X \to X \to X]\!]$. $\mathrm{Bool}$, $B$ ve $R$ ile 3. madde ve 2. maddenin iki kez uygulanması $(M\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}, M\,[B]\,b\,c) \in R$ verir. İddia budur.
:::

::: solution exr:sysf-exists
1. $A = Y \times (Y \to \mathrm{Bool})$, $B = \mathrm{Bool}$ ve $A[Y := \mathrm{Bool}]$ tipinde $M = \mathrm{pair}\,[\mathrm{Bool}]\,[\mathrm{Bool} \to \mathrm{Bool}]\,\mathrm{true}\,\mathrm{not}$ alın.
2. $\mathrm{run} = \lambda p{:}T.p\,[\mathrm{Bool}]\,(\Lambda Y.\lambda q{:}Y \times (Y \to \mathrm{Bool}).\mathrm{snd}\,[Y]\,[Y \to \mathrm{Bool}]\,q\,(\mathrm{fst}\,[Y]\,[Y \to \mathrm{Bool}]\,q))$. Bu, $C = \mathrm{Bool}$ ile yapılan eleme kuralıdır. `sysf -norm` bunu $31$ adımda ($18$ $\beta$, $13$ $\beta\forall$) $\mathrm{not}\,\mathrm{true}$ değeri olan $\mathrm{false}$ terimine götürür.
3. Durum $Y$ tipindedir. Onu döndürmek için eleme kuralı $C = Y$ ister, yan koşul ise $C$ içinde $Y$ bulunmasını yasaklar. Bir program durumu yalnızca yöntem aracılığıyla kullanabilir. $\exists Y.A$ tipi, verinin tipini bu yolla gizler.
:::

::: solution exr:sysf-lean-connectives
```lean
def ImpOr (A B : Prop) : Prop := ∀ C : Prop, (A → C) → (B → C) → C
def ImpEx {α : Type} (P : α → Prop) : Prop := ∀ C : Prop, (∀ a, P a → C) → C

theorem impOr_iff (A B : Prop) : ImpOr A B ↔ A ∨ B :=
  Iff.intro (fun h => h (A ∨ B) Or.inl Or.inr) (fun h _ f g => h.elim f g)

theorem impEx_iff {α : Type} (P : α → Prop) : ImpEx P ↔ ∃ a, P a :=
  Iff.intro (fun h => h (∃ a, P a) (fun a p => ⟨a, p⟩)) (fun ⟨a, p⟩ _ k => k a p)

#print axioms impOr_iff  -- does not depend on any axioms
#print axioms impEx_iff  -- does not depend on any axioms
```
:::

::: solution exr:sysf-erasure
1. $M$ üzerinde tümevarımla. Silme tipleri atar ve bir tipin yerine konması yalnızca tipleri değiştirir.
2. Kökte, 1. madde gereğince $|(\lambda x{:}A.M)\,N| = (\lambda x.|M|)\,|N| \to_\beta |M|[x := |N|] = |M[x := N]|$ ve $|(\Lambda X.M)\,[B]| = |M| = |M[X := B]|$. Bir terimin içindeki bir adım, silinmiş biçimin aynı yerinde bir adım verir. Adım bir $\beta\forall$-adımıysa hiç adım vermez.
3. Bir $\beta\forall$-adımı bir $\Lambda$ kaldırır ve yeni bir $\Lambda$ eklemez, çünkü $M[X := B]$ yalnızca tipleri değiştirir. Bu yüzden terimdeki $\Lambda$ sayısı azalır.
4. 3\. madde gereğince $M$ teriminin sonsuz bir indirgemesinde sonsuz sayıda $\beta$-adımı vardır. 2. madde gereğince silinmiş biçimi $|M|$ teriminin sonsuz bir indirgemesidir.
:::

::: solution exr:sysf-numeral-free
$\rho X = R$ olsun; $R$, $h\,u =_\beta v$ olan $(u, v)$ ikililerinin bağıntısıdır. O zaman $(k, k') \in [\![X \to X]\!]\rho$: $h\,u =_\beta v$ ise $h\,(k\,u) =_\beta k'\,(h\,u) =_\beta k'\,v$. Ayrıca $(b, h\,b) \in R$. @thm:sysf-abstraction ile 3. ve 2. maddelerden $(M\,[B]\,k\,b, M\,[C]\,k'\,(h\,b)) \in R$ çıkar. İddia budur. $\overline{n}$ için bu, $h\,(k^n b) =_\beta k'^n (h\,b)$ der. $\Lambda X.\lambda f{:}X \to X.f$ için $h\,(k\,b) =_\beta k'\,(h\,b)$ der, yani $n = 1$ durumunu.
:::

::: solution exr:sysf-identity-extension
$b' = b\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}$ olsun ve $B$, $C$, $R$ ile $(u, u'), (v, v') \in R$ verilsin. $(b\,[B]\,u\,v, b'\,[C]\,u'\,v') \in R$ olduğunu göstermeliyiz. $R''$ bağıntısı çevrim altında kapalıdır. $\mathrm{true}\,[C]\,u'\,v' =_\beta u'$ olduğundan $(u, \mathrm{true}) \in R''$ ve aynı biçimde $(v, \mathrm{false}) \in R''$. @thm:sysf-abstraction gereğince $(b, b) \in [\![\mathrm{Bool}]\!]$. Bu yüzden $B$, $\mathrm{Bool}$ ve $R''$ ile 3. madde $(b\,[B]\,u\,v, b') \in R''$ verir, yani $(b\,[B]\,u\,v, b'\,[C]\,u'\,v') \in R$.
:::

::: solution exr:sysf-filter
Teorem: $\mathrm{map}\,[B]\,[C]\,f\,(s\,[B]\,(\lambda u{:}B.p\,(f\,u))\,l) =_\beta s\,[C]\,p\,l'\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C])$. @prop:sysf-map ispatındaki gibi $\rho X = R$, $f$ fonksiyonunun grafiği olsun. @thm:sysf-abstraction gereğince $\mathrm{Bool}$ tipindeki her kapalı $t$ için $(t, t) \in [\![\mathrm{Bool}]\!]$. Bu yüzden @lem:sysf-relation lemmasının 1. maddesi gereğince $\mathrm{Bool}$ tipindeki β-eşit her kapalı terim ikilisi $[\![\mathrm{Bool}]\!]$ içindedir. Dolayısıyla $(\lambda u{:}B.p\,(f\,u), p) \in [\![X \to \mathrm{Bool}]\!]\rho$: $f\,u =_\beta v$ ise $p\,(f\,u) =_\beta p\,v$. O ispattan gelen $(l, l') \in [\![\mathrm{List}\,X]\!]\rho$ ile $(s\,[B]\,(\lambda u.p\,(f\,u))\,l, s\,[C]\,p\,l') \in [\![\mathrm{List}\,X]\!]\rho$ olur ve o ispatın sonu teoremi verir. Bir süzgeç için bu şunu söyler: önce $\mathrm{map}\,f$ uygulayıp sonra $p$'yi sağlayan elemanları tutmak, görüntüsü $p$'yi sağlayan elemanları tutup sonra $\mathrm{map}\,f$ uygulamakla aynıdır.
:::

::: solution exr:sysf-wadler1989
$E : B \leftrightarrow B$ β-eşitlik, $G : B \leftrightarrow C$ $f$'nin grafiği olsun ve $\rho$, $X$'i $E$'ye, $Y$'yi $G$'ye göndersin. @thm:sysf-abstraction ve 3. maddenin iki kez uygulanmasıyla $(m\,[B]\,[B], m\,[B]\,[C]) \in [\![(X \to Y) \to \mathrm{List}\,X \to \mathrm{List}\,Y]\!]\rho$. $u =_\beta u'$ iken $f\,((\lambda x.x)\,u) =_\beta f\,u'$ olduğundan $(\lambda x{:}B.x, f)$ ikilisi $[\![X \to Y]\!]\rho$ içindedir. @prop:sysf-map ispatının ilk adımı, $f$ yerine birim fonksiyonla, $(l, l) \in [\![\mathrm{List}\,X]\!]\rho$ verir. Böylece $(m\,[B]\,[B]\,(\lambda x.x)\,l, m\,[B]\,[C]\,f\,l) \in [\![\mathrm{List}\,Y]\!]\rho$ olur ve o ispatın sonu, $c_1 = \lambda a.\lambda t.\mathrm{cons}\,[C]\,(f\,a)\,t$, $c_2 = \mathrm{cons}\,[C]$ ve $\mathrm{nil}\,[C]$ ile eşitliği verir.
:::

::: solution exr:sysf-reynolds1984
1. $F(\mathrm{id})(\varphi) = \lambda q.\varphi(q) = \varphi$ ve $F(g' \circ g)(\varphi) = \lambda q.\varphi(q \circ g' \circ g) = F(g')(F(g)(\varphi))$.
2. $(F(T), F(\mathrm{in}))$ bir cebirdir, bu yüzden $h \circ \mathrm{in} = F(\mathrm{in}) \circ F(h)$ olan bir $h \colon T \to F(T)$ vardır. O zaman $\mathrm{in} \circ h$ fonksiyonu $(\mathrm{in} \circ h) \circ \mathrm{in} = \mathrm{in} \circ F(\mathrm{in} \circ h)$ eşitliğini sağlar. $\mathrm{id}_T$ de bunu sağlar, bu yüzden teklikten $\mathrm{in} \circ h = \mathrm{id}_T$ olur. Ayrıca $h \circ \mathrm{in} = F(\mathrm{in} \circ h) = \mathrm{id}$.
3. $U = S \to D$ olsun ve $D$ içinde $d_0 \ne d_1$ alın. Köşegen yöntemiyle $U$ kümesinden $U \to D = F(S)$ kümesine örten bir fonksiyon yoktur: $e \colon U \to F(S)$ için, $q$ elemanını $e(q)(q)$'dan farklı bir elemana götüren fonksiyon $e$'nin bir değeri değildir. $s$ elemanını, $s$'de $d_1$ ve başka yerlerde $d_0$ olan fonksiyona götüren fonksiyon, bir $S \to U$ birebir fonksiyonudur. Bir $F(S) \to S$ birebir fonksiyonu bir $F(S) \to U$ birebir fonksiyonu verirdi ve $F(S)$ boş olmadığından bir $U \to F(S)$ örten fonksiyonu verirdi.
4. 2\. madde gereğince başlangıç cebiri birebir örten bir $\mathrm{in} \colon F(T) \to T$ fonksiyonu verir. $D$ kümesinin $\mathrm{true}$ ve $\mathrm{false}$ diye iki elemanı olduğundan 3. madde buna izin vermez.
:::
