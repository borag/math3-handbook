---
title: Alıştırmalar
source: content/F7-type-theory/02-simple-types/exercises.md
source_hash: "177f9e92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:stlc-first-types {level=1}
@def:stlc-typing kurallarıyla her yargıyı türetin ya da başarısız olan kuralı bulun.

1. $\vdash \lambda x{:}o \to o.\lambda y{:}o.x y : (o \to o) \to o \to o$
2. $\vdash \lambda x{:}o.\lambda f{:}o \to o \to o.f x x : o \to (o \to o \to o) \to o$
3. $\vdash \lambda g{:}(o \to o) \to o.g(\lambda z{:}o.z) : ((o \to o) \to o) \to o$
4. $\vdash \lambda x{:}o \to o.x x : (o \to o) \to o$
:::

::: exercise exr:stlc-typable {level=1}
Bu saf terimlerden hangilerinin Curry biçiminde bir tipi olduğuna karar verin. Tipi olan her terimin esas tipini @alg:stlc-infer ile verin, öbürlerinin neden tipi olmadığını söyleyin.

1. $\lambda x.\lambda y.y x$
2. $\lambda x.x(\lambda y.y)$
3. $\lambda x.\lambda y.x y y$
4. $(\lambda x.\lambda y.y)(\lambda z.z z)$
5. $\lambda f.\lambda x.x$
:::

::: exercise exr:stlc-twice {level=1}
$\mathit{twice} = \lambda f.\lambda x.f(f x)$ olsun. Bu, tipsiz $\overline{2}$ sayısıdır.

1. $\overline{0} = \lambda f.\lambda x.x$, $\overline{1} = \lambda f.\lambda x.f x$, $\overline{2}$ ve $\overline{3}$ için esas tipleri bulun. $\overline{1}$'in esas tipi neden $\overline{2}$'nin esas tipinden daha geneldir?
2. $\mathit{twice}\,\mathit{twice}$ teriminin Curry biçiminde bir tipi olduğunu gösterin ve esas tipinin bir türetiminde $\mathit{twice}$'ın iki kopyasının tiplerini verin.
:::

::: exercise exr:stlc-church-s {level=2}
$S = \lambda x.\lambda y.\lambda z.x z(y z)$ için $S_{A,B,C}$ ve $K = \lambda x.\lambda y.x$ için $K_{A,B}$ biçiminde Church biçimindeki sürümleri verin. Bağlı değişkenlerin tipleri $A$, $B$ ve $C$ olsun. Bunların tiplerini de verin. Sonra $S K K$ teriminin üç parçasının tiplerini, Church biçimindeki terim $A \to A$ tipinde olacak biçimde seçin. $A = o$ için cevabınızı paketin `stlc` komutuyla kontrol edin.
:::

::: exercise exr:stlc-expansion {level=2}
1. $(\lambda x.\lambda y.y)(\lambda z.z z) \to_\beta \lambda y.y$ olduğunu gösterin. Burada indirgenmiş terimin bir tipi vardır, terimin ise yoktur.
2. $(\lambda i.i\,i)(\lambda x.x) \to_\beta (\lambda x.x)(\lambda x.x)$ için de aynısını yapın. Burada redeksin değişkeni gövdesinde geçer.
3. Church biçiminde $\Gamma \vdash Q : A$ olsun, $x \notin \operatorname{dom}(\Gamma)$ olsun ve $P$'nin hiçbir bağlı değişkeni $Q$'da serbest olmasın. $\Gamma \vdash P[x := Q] : B$ ise $\Gamma, x : A \vdash P : B$ olduğunu ve dolayısıyla $\Gamma \vdash (\lambda x{:}A.P) Q : B$ olduğunu ispatlayın. $P = x$ durumu @sec:stlc-properties içindeki hangi önermeyi kullanır?
:::

::: exercise exr:stlc-skk {level=2}
$M = S K K$ olsun. Burada $S$ ve $K$, @exr:stlc-church-s içindeki gibidir ve $M$ saf terim olarak yazılmıştır. $\tau(M)$ tipini ve $E(M)$'nin beş denklemini yazın. Tip değişkenlerini @sec:stlc-inference içindeki $S$ örneğindeki gibi numaralayın ve denklemleri @alg:stlc-infer ile çözün. Adımları yazdıran `go run ./F7/stlc/cmd/stlc -infer` ile kontrol edin.
:::

::: exercise exr:stlc-weak-trace {level=2}
@alg:stlc-normalize algoritmasını şu terim üzerinde elle çalıştırın:
$$ (\lambda x{:}o \to o.\lambda y{:}o.x(x y))((\lambda z{:}o \to o.z)(\lambda w{:}o.w)). $$
Her redeksin derecesini, her adımdaki $(d, n)$ çiftini ve normal biçimi verin. Kökteki redeks ilk önce indirgenirse çift ne olur?
:::

::: exercise exr:stlc-closed-normal {level=2}
@lem:stlc-closed-normal ispatındaki yöntemi kullanarak her tip için kapalı normal Church biçimindeki terimleri listeleyin.

1. $o \to o \to o$
2. $(o \to o) \to o$
3. $o \to (o \to o) \to o$
:::

::: exercise exr:stlc-infer-combinators {level=2 compute=true}
$S K$, $K I$, $C = \lambda x.\lambda y.\lambda z.x z y$, $B = \lambda x.\lambda y.\lambda z.x(y z)$ ve $\lambda x.\lambda y.x(\lambda z.y)$ terimlerinin esas tiplerini bulun. Burada $I = \lambda x.x$ olsun. $C$ ve $B$ için elle, beşi için de `go run ./F7/stlc/cmd/stlc -infer` ile bulun. Bu beş tipten hangileri birbirinin örneğidir?
:::

::: exercise exr:stlc-tower-count {level=2 compute=true}
@alg:stlc-normalize algoritmasının stratejisini `stlc -weak` komutuyla $2_{o \to o}\,3_o$, $3_{o \to o}\,2_o$ ve $3_{o \to o}\,3_o$ terimleri üzerinde çalıştırın. Burada $3_A = \lambda f{:}A \to A.\lambda x{:}A.f(f(f x))$ olsun. Her terim için adım sayısını, ilk dört adımın çiftlerini ve normal biçimin hangi sayı olduğunu verin. Sayıları, $\overline{m}\,\overline{n}$ teriminin $\overline{n^m}$ terimine indirgendiği kuralıyla kontrol edin.
:::

::: exercise exr:stlc-lean-numerals {level=2 lean=true}
Lean'de `Num (α : Type) := (α → α) → α → α` tanımını yapın. Örtük tipli `two` ve `four` sayılarını ve her doğal sayının Church sayısını veren `num : Nat → Num α` fonksiyonunu tanımlayın. `two (α := Nat → Nat) two = (four : Num Nat)` eşitliğini `rfl` ile ispatlayın. `pow (m : Num (α → α)) (n : Num α) : Num α := m n` tanımını yapın ve iki değerini `rfl` ile kontrol edin. Sonra `two (α := Nat) two` ifadesini deneyin ve hatayı @sec:stlc-weak ile açıklayın.
:::

::: lean exr:stlc-lean-numerals
:::

::: exercise exr:stlc-strengthening {level=3}
@prop:stlc-weakening önermesinin 3. maddesini ispatlayın: $\Gamma \vdash M : A$ ise ve $\Gamma'$, $\Gamma$'nın $\operatorname{FV}(M)$ içindeki değişkenleri taşıyan kısmıysa $\Gamma' \vdash M : A$ olur.
:::

::: exercise exr:stlc-unify-size {level=3}
$D = \lambda y.\lambda f.f y y$ olsun ve $M_k = \lambda x.D(D(\cdots(D x)\cdots))$ olsun. Burada $D$'nin $k$ kopyası vardır.

1. $D$'nin esas tipinin $\alpha \to (\alpha \to \alpha \to \beta) \to \beta$ olduğunu ve $M_k$'nin boyutunun $8k + 2$ olduğunu gösterin.
2. $M_k$'nin esas tipinde tip değişkenlerinin $3 \cdot 2^k - 1$ bulunuşu olduğunu ispatlayın. Demek ki bir ağaç olarak yazılan esas tip, terimden üstel olarak daha büyük olabilir.
3. $M_1$, $M_2$ ve $M_3$'ün tiplerini `stlc -infer` ile kontrol edin.
:::

::: exercise exr:stlc-creation {level=3}
$M = \lambda x{:}o \to o.3_o(2_o\,x)$ olsun. Burada $3_o$, @exr:stlc-tower-count içindeki gibidir.

1. $M$'nin redekslerini ve derecelerini, ayrıca $(d, n)$ çiftini bulun.
2. $d$ dereceli en soldaki redeksi indirgeyin ve yeni terimin çiftinin $(d, n + 1)$ olduğunu gösterin.
3. @thm:stlc-weak-normalization ispatının, içinde aynı dereceden redeks bulunmayan en büyük dereceli bir redeksi indirgeyen her strateji için işlediğini ispatlayın. En sağdan başlayan en büyük dereceli redeksin böyle bir redeks olduğunu da gösterin.
:::

::: exercise exr:stlc-products {level=3}
@sec:stlc-rules içindeki $A \times B$ çarpım tiplerini, ikilileri ve izdüşümleri yalnızca okun bulunduğu hesaba ekleyin. β'nın yanına $\operatorname{fst} \langle M, N \rangle \to M$ ve $\operatorname{snd} \langle M, N \rangle \to N$ adımlarını koyun.

1. @prop:stlc-generation ve @thm:stlc-subject-reduction sonuçlarını yeni terimlere genişletin.
2. Bir terim ne soyutlama ne de ikili ise ona nötr deyin. $\mathrm{Red}_{A \times B}$, $\operatorname{fst} M \in \mathrm{Red}_A$ ve $\operatorname{snd} M \in \mathrm{Red}_B$ olan $M$ terimlerinin kümesi olsun. $A \times B$ için CR1'den CR3'e kadar olan özellikleri ispatlayın.
3. $M \in \mathrm{Red}_A$ ve $N \in \mathrm{Red}_B$ iken $\langle M, N \rangle \in \mathrm{Red}_{A \times B}$ olduğunu ispatlayın ve @thm:stlc-tait ile @thm:stlc-strong-normalization sonuçlarını genişletin.
:::

::: exercise exr:stlc-extended {level=3}
@thm:stlc-schwichtenberg teoreminin bir yönünü ispatlayın: her genişletilmiş polinom $N$ tipinde tanımlanabilirdir. @sec:stlc-expressive içindeki $\mathit{add}$, $\mathit{mul}$ ve $\mathit{zero}$ terimlerini, @chk:stlc-expressive içindeki $\mathit{nz} = \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.f x)\,x$ terimini kullanın ve $\operatorname{ifzero}(f, g, h)$ ifadesini toplamlar ve çarpımlarla yazın.
:::

::: exercise exr:stlc-tait1967 {level=4 source=tait1967}
Gödel'in T sistemi, @sec:stlc-expressive içindeki hesaptır. Temel tipi $\mathbb{N}$, sabitleri $0$, $S$ ve $R_A$ olur ve $R_A$'nın iki adımı β'nın yanında yer alır. T sisteminin her tipli teriminin güçlü normalleşen olduğunu ispatlayın. $S$ ve $R_A$'yı her zaman bütün argümanlarıyla, $S\,n$ ve $R_A\,a\,g\,n$ biçiminde yazın. $\mathrm{Red}_{\mathbb{N}} = \mathrm{SN}$ alın. Bir terim soyutlama değilse, $0$ değilse ve $S\,n$ biçiminde değilse ona nötr deyin. Her $a \in \mathrm{Red}_A$, $g \in \mathrm{Red}_{\mathbb{N} \to A \to A}$ ve $n \in \mathrm{SN}$ için $R_A\,a\,g\,n \in \mathrm{Red}_A$ olduğunu gösterin. $n$'nin normal biçimindeki $S$ sembollerinin sayısı üzerinde bir tümevarımın içinde $\nu(a) + \nu(g) + \nu(n)$ üzerinde bir tümevarım kullanın ve ikinci tümevarıma nerede ihtiyaç olduğunu söyleyin.
:::

::: exercise exr:stlc-milner {level=4 source=milner1978}
Saf terimleri, $M[x := N]$ terimine indirgenen $\operatorname{let} x = N \operatorname{in} M$ ile genişletin. Bir tip şeması $\forall \alpha_1 \dots \alpha_n.A$ biçimindedir, bir bağlam her değişkene bir tip şeması verir ve kurallar şunlardır: $x$'e şemasının herhangi bir örneğini veren var kuralı, tipler için ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ ve
$$ \dfrac{\Gamma \vdash N : A \quad \Gamma, x : \forall \vec{\alpha}.A \vdash M : B}{\Gamma \vdash \operatorname{let} x = N \operatorname{in} M : B}\ \mathrm{let}, $$
kuralı. Burada $\vec{\alpha}$, $A$'nın $\Gamma$'da serbest olmayan tip değişkenleridir.

1. $\vdash \operatorname{let} i = \lambda x.x \operatorname{in} i\,i : \alpha \to \alpha$ yargısını türetin.
2. Kapalı $N$ için, $\operatorname{let}$ içermeyen $M$ olmak üzere, $\vdash \operatorname{let} x = N \operatorname{in} M : B$ yargısının ancak ve ancak $N$'nin bir tipi varsa ve $\vdash M[x := N] : B$ ise geçerli olduğunu ispatlayın.
3. @alg:stlc-infer algoritmasını $\operatorname{let}$ için genişletin: önce $N$'nin esas tipini çıkarın, serbest değişkenlerini genel yapın ve $M$ içindeki $x$'in her bulunuşuna yeni bir örnek verin. Bu, Milner'ın W algoritmasıdır.
:::
