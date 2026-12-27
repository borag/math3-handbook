---
title: Basit tipli λ-hesabı
source: content/F7-type-theory/02-simple-types/02-stlc-rules.md
source_hash: "9f6cb212"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım basit tipleri, tipleme bağlamlarını ve tipleme yargısını, onu türeten üç kuralla birlikte tanımlar. Kuralları iki biçimde verir: Church'ün yaptığı gibi her bağlı değişkenin üzerinde bir tip bulunan terimlerle ve Curry'nin yaptığı gibi tipsiz terimlerle. Kısım çarpımlar ve toplamlarla biter.

## Tipler ve bağlamlar

::: definition def:stlc-type (Basit tip)
$o, o', o'', \dots$ temel tiplerinden oluşan bir küme ve $\alpha, \beta, \gamma, \dots$ tip değişkenlerinden oluşan bir küme belirleyin; ikisi de atomdur. Şu iki kuralla kurulan ifadelere **basit tip** (simple type) denir.

1. Her atom bir basit tiptir.
2. $A$ ve $B$ basit tip ise $A \to B$ bir basit tiptir.

$A \to B$, $A$'dan $B$'ye giden fonksiyonların tipidir. Ok sağa doğru gruplanır: $A \to B \to C$, $A \to (B \to C)$ demektir; bu, $A$ tipinde bir argüman alıp $B \to C$ tipinde bir fonksiyon veren fonksiyonların tipidir.
:::

::: lean def:stlc-type
:::

Basit tipler, önerme mantığının formülleri gibi kurulur: atomlar önerme değişkenlerine, ok da tek bağlaca karşılık gelir. Bu yüzden bütün tiplerle ilgili bir iddia [[induction-on-formulas|formüller üzerinde tümevarım]] ile ispatlanır. Bir tip bir ağaçtır ve iki tip, aynı ağaç olduklarında eşittir. Temel tipler, Lean'in `Nat` tipi gibi verilmiş kümeleri temsil eder. Tip değişkenleri herhangi bir tipi temsil eder; bir terimin tipinin hesaplandığı @sec:stlc-inference kısmında bunlara ihtiyaç vardır.

::: definition def:stlc-context (Tipleme bağlamı)
$x_1, \dots, x_n$ değişkenleri birbirinden farklı olan, tipli değişkenlerin $\Gamma = x_1 : A_1, \dots, x_n : A_n$ biçimindeki sonlu bir listesine **tipleme bağlamı** (typing context) denir. $\{ x_1, \dots, x_n \}$ kümesi, $\Gamma$'nın tanım kümesi $\operatorname{dom}(\Gamma)$'dır. $x \notin \operatorname{dom}(\Gamma)$ olan bir değişken için $\Gamma, x : A$ bağlamı, sonuna $x : A$ eklenmiş $\Gamma$'dır. Boş bağlam hiçbir şey yazılmadan gösterilir: $\vdash M : A$, $\emptyset \vdash M : A$ demektir.
:::

::: lean def:stlc-context
:::

Bir bağlam, bir terimin serbest değişkenlerinin tiplerini listeler; tıpkı bir doğal çıkarım ispatının varsayımlarının, ispatın varsaydığı formülleri listelemesi gibi. Her değişken bir kez geçtiği için listenin sırası aşağıdaki kurallar açısından önemli değildir.

## Kurallar

Church biçimindeki terimler, @def:ulc-term tanımındaki saf λ-terimlerinin her bağlı değişkenin üzerinde bir tip bulunan hâlleridir:
$$ M, N ::= x \mid \lambda x{:}A.M \mid M N. $$
Serbest değişkenler, α-denklik, yerine koyma ve β-indirgeme Bölüm 1'deki gibidir ve bir $\lambda$ üzerindeki tip olduğu yerde kalır: $(\lambda x{:}A.M)N \to_\beta M[x := N]$. Bağlı bir değişkeni yeniden adlandırmak onun tipini korur, bu yüzden $\lambda x{:}A.x =_\alpha \lambda y{:}A.y$. Curry biçimindeki terimler, Bölüm 1'deki saf λ-terimlerinin kendisidir.

::: definition def:stlc-typing (Tipleme yargısı)
$\Gamma \vdash M : A$ biçimindeki bir ifadeye **tipleme yargısı** (typing judgement) denir; bu ifade “$M$, $\Gamma$ bağlamında $A$ tipindedir” diye okunur. Bir yargı, şu üç kuralla kurulan sonlu bir ağacın sonucuysa Church biçimindeki **basit tipli λ-hesabı** (simply typed λ-calculus) içinde türetilebilirdir:
$$ \begin{gathered} \dfrac{}{\Gamma \vdash x : A}\ \mathrm{var}\ (x : A \text{ şunun içinde: } \Gamma) \qquad \dfrac{\Gamma, x : A \vdash M : B}{\Gamma \vdash \lambda x{:}A.M : A \to B}\ {\to}\mathrm{I} \\[1ex] \dfrac{\Gamma \vdash M : A \to B \quad \Gamma \vdash N : A}{\Gamma \vdash M N : B}\ {\to}\mathrm{E} \end{gathered} $$
Burada ${\to}\mathrm{I}$ kuralında $x$, $\operatorname{dom}(\Gamma)$ içinde değildir. Böyle bir ağaç bir tipleme türetimidir. Curry biçiminde $M$ ve $N$ saf λ-terimleridir ve ${\to}\mathrm{I}$ kuralı, $\Gamma, x : A \vdash M : B$ yargısından $\Gamma \vdash \lambda x.M : A \to B$ sonucunu çıkarır. Bir $M$ terimi, bazı $\Gamma$ ve $A$ için $\Gamma \vdash M : A$ türetilebiliyorsa tiplenebilirdir.
:::

::: lean def:stlc-typing
:::

$\Gamma \vdash M : A$ yargısı F2'deki $\vdash$ işaretini kullanır; orada $\Gamma \vdash \varphi$, $\varphi$'nin $\Gamma$'dan türetilebildiğini söyler. Bu eşleşme bir söz oyunu değildir. Bir tipleme türetiminden terimler silinirse kurallar, F2'nin koşullu önerme kurallarına dönüşür: var bir varsayımdır, ${\to}\mathrm{I}$, $\to$ için giriş kuralıdır, ${\to}\mathrm{E}$ ise modus ponens'tir. Kuralların adları buradan gelir ve Bölüm 3 bu eşleşmeyi anlatır.

${\to}\mathrm{I}$ kuralındaki $x \notin \operatorname{dom}(\Gamma)$ koşulu hiçbir şeye mal olmaz, çünkü terimler α-denklik farkıyla alınır: $\lambda x{:}A.M$ teriminin bağlı değişkeni, kural uygulanmadan önce $\operatorname{dom}(\Gamma)$ dışındaki bir değişkene yeniden adlandırılabilir. Böylece $x : o \vdash \lambda x{:}o \to o.x : (o \to o) \to o \to o$ yargısı, $\lambda x'{:}o \to o.x'$ için olan yargı olarak türetilir.

@fig:stlc-rules üç kuralı gösterir. Her kuralda çizginin altında tek bir terim biçimi bulunur, bu yüzden $\Gamma \vdash M : A$ türetiminin son kuralı $M$'nin biçimiyle belirlenir. Kurallar sözdizimi yönlüdür. F4'ün denetleyicisini bir algoritma yapan şey budur. $M$'nin tipini bulmak için $M$'ye uyan tek kuralı uygulayın ve $M$'nin parçalarının tiplerini aynı biçimde bulun.

::: figure fig:stlc-rules {fig=f7-stlc-rules width=1.0}
Basit tipli λ-hesabının üç kuralı. Her kutuda öncüller çizginin üstünde, sonuç altındadır. Sonuçtaki terimin biçimi, yani bir değişken, bir $\lambda$ ya da bir uygulama, kuralı seçer. Sonucun tipi öncüllerin tiplerinden kurulur.
:::

İşte $\vdash \lambda f{:}o \to o.\lambda x{:}o.f(f x) : (o \to o) \to o \to o$ yargısının türetimi; $\Gamma$, $f : o \to o, x : o$ bağlamıdır:
$$ \dfrac{\dfrac{\dfrac{\dfrac{}{\Gamma \vdash f : o \to o}\ \mathrm{var} \qquad \dfrac{\dfrac{}{\Gamma \vdash f : o \to o}\ \mathrm{var} \quad \dfrac{}{\Gamma \vdash x : o}\ \mathrm{var}}{\Gamma \vdash f x : o}\ {\to}\mathrm{E}}{\Gamma \vdash f(f x) : o}\ {\to}\mathrm{E}}{f : o \to o \vdash \lambda x{:}o.f(f x) : o \to o}\ {\to}\mathrm{I}}{\vdash \lambda f{:}o \to o.\lambda x{:}o.f(f x) : (o \to o) \to o \to o}\ {\to}\mathrm{I} $$
Alttan okunduğunda her adım, terime uyan tek kuralı alır. İki $\lambda$ için ${\to}\mathrm{I}$ kuralı iki kez kullanılır, bu da $f$ ve $x$'i bağlama taşır. Sonra her uygulama için ${\to}\mathrm{E}$ ve her değişken için var gelir. Türetim, @fig:stlc-opening içinde gösterildiği gibi, terimin ağacının biçimindedir.

::: algorithm alg:stlc-check (Church biçiminde tip denetimi)
Girdi: bir $\Gamma$ bağlamı ve Church biçiminde bir $M$ terimi. Çıktı: bir $A$ için $\Gamma \vdash M : A$ türetimi ya da başarısız olan kural.

1. $M$ bir $x$ değişkeni ise $x$'i $\Gamma$ içinde arayın. $x : A$, $\Gamma$ içindeyse türetim, sonucu $\Gamma \vdash x : A$ olan var kuralıdır. Değilse var kuralında başarısız olun.
2. $M = \lambda x{:}A.P$ ise bu algoritmayla $\Gamma, x : A \vdash P : B$ türetimini bulun; $x$, $\operatorname{dom}(\Gamma)$ içindeyse önce $x$'i yeniden adlandırın. Altına, sonucu $\Gamma \vdash M : A \to B$ olan ${\to}\mathrm{I}$ kuralını ekleyin.
3. $M = P Q$ ise $\Gamma \vdash P : C$ ve $\Gamma \vdash Q : A$ türetimlerini bulun. $C$ bir ok tipi değilse ya da $C = A' \to B$ olup $A' \ne A$ ise ${\to}\mathrm{E}$ kuralında başarısız olun. Aksi hâlde iki türetimi ${\to}\mathrm{E}$ kuralının üstüne koyun; sonuç $\Gamma \vdash P Q : B$ olur.
:::

::: lean alg:stlc-check
:::

Paketteki `Check` fonksiyonu bu algoritmadır. Bağlamı, aynı adlı daha önceki bir öğeyi sonraki öğenin gizlediği bir liste olarak tutar; bu, 2. adımdaki yeniden adlandırmanın etkisini verir. Bu yüzden yazdırılan bir bağlamda bir ad tekrar edebilir ve geçerli olan sonraki öğedir. Her hata, başarısız olan kuralı ve birbirine uymayan tipleri adlandırır.

```go file=examples/F7/stlc/check.go region=stlc-check
// Check finds the type of m in the context g and returns its derivation, or
// an error that names the first rule that cannot be applied.
func Check(g Context, m *Term) (*Deriv, error) {
    d := &Deriv{Ctx: g, Term: m}
    switch m.Kind {
    case Var:
        a, ok := g.lookup(m.Name)
        if !ok {
            return nil, fmt.Errorf("(var) %s is not in the context", m.Name)
        }
        d.Rule, d.Type = "var", a
    case Lam:
        p, err := Check(g.extend(m.Name, m.Ann), m.M)
        if err != nil {
            return nil, err
        }
        d.Rule, d.Type, d.Premises = "→I", Fn(m.Ann, p.Type), []*Deriv{p}
    case App:
        p, err := Check(g, m.M)
        if err != nil {
            return nil, err
        }
        q, err := Check(g, m.N)
        if err != nil {
            return nil, err
        }
        if p.Type.Kind != Arrow {
            return nil, fmt.Errorf("(→E) %s has type %s, not a function type", m.M, p.Type)
        }
        if !TEqual(p.Type.L, q.Type) {
            return nil, fmt.Errorf("(→E) %s needs an argument of type %s, but %s has type %s",
                m.M, p.Type.L, m.N, q.Type)
        }
        d.Rule, d.Type, d.Premises = "→E", p.Type.R, []*Deriv{p, q}
```

`ExampleCheck`, @fig:stlc-opening içindeki terimi ve tipi olmayan iki terimi denetler. Türetim, sonuç önce gelecek ve her öncül kendi sonucunun altında, bir adım içeride olacak şekilde yazdırılır; kural her satırın başında parantez içindedir:

```text
(→I) ⊢ λf:o → o.λx:o.f(fx) : (o → o) → o → o
  (→I) f:o → o ⊢ λx:o.f(fx) : o → o
    (→E) f:o → o, x:o ⊢ f(fx) : o
      (var) f:o → o, x:o ⊢ f : o → o
      (→E) f:o → o, x:o ⊢ fx : o
        (var) f:o → o, x:o ⊢ f : o → o
        (var) f:o → o, x:o ⊢ x : o
 <nil>
(→E) x has type o, not a function type
(→E) x needs an argument of type o, but x has type o → o
```

`<nil>` satırı, ilk terimin boş hatasıdır. Son iki satır, $\lambda x{:}o.x x$ ve $\lambda x{:}o \to o.x x$ terimlerinin hatalarıdır. $x$'e hangi tip verilirse verilsin, @sec:stlc-why içinde tartışıldığı gibi bu iki hatadan biri ortaya çıkar. Paketin `stlc` komutu, okuyucunun yazdığı bir terim üzerinde denetleyiciyi çalıştırır; `examples` içinde çalıştırılan `go run ./F7/stlc/cmd/stlc 'λf:o->o.λx:o.f(fx)'` yukarıdaki türetimi yazdırır.

## Church ve Curry

Church biçiminde bir terim, bağlı değişkenlerinin tiplerini taşır ve bir sonraki kısımdaki @prop:stlc-unique-type, bu terimin verilmiş bir bağlamda en çok bir tipi olduğunu ispatlar. Curry biçiminde bir terimin birçok tipi olabilir. Church biçimindeki bir $M$ teriminin silmesi $|M|$, tipleri kaldırılmış saf terimdir: $|x| = x$, $|\lambda x{:}A.M| = \lambda x.|M|$ ve $|M N| = |M|\,|N|$. Kurallar birebir eşleştiği için Church biçiminde bir türetimin her terimi silindiğinde Curry biçiminde bir türetim elde edilir. Tersine, $\Gamma \vdash P : A$ için Curry biçiminde bir türetim, $|M| = P$ ve $\Gamma \vdash M : A$ olan Church biçiminde bir $M$ terimi verir: $P$'nin her $\lambda x$ soyutlamasının üzerine, türetimin ${\to}\mathrm{I}$ kuralının $x$'e verdiği tipi yazın. Yani Curry biçimindeki yargılar, Church biçimindekilerin silmeleridir.

@fig:stlc-church-curry bir terimi iki biçimde gösterir. Curry biçimindeki terimin tipi, tip değişkenleriyle $\alpha \to \beta \to \alpha$'dır ve her tipi $A \to B \to A$ biçimindedir. Lean, Church biçiminde çalışır: `fun (x : Nat) => x` içinde bağlı değişkenin tipi terimin parçasıdır. Ama Lean, `fun x => x + 1` örneğindeki gibi kullanıcının tipi yazmamasına da izin verir; o zaman ayrıntılandırıcı tipi bulur, tıpkı @sec:stlc-inference kısmının Curry biçimindeki terimler için yaptığı gibi. Bölüm 5, bir Church biçimindeki terimin birim fonksiyonun bütün $A \to A$ tiplerinin yerine aynı anda geçmesini sağlayan $\forall \alpha.\,A$ tiplerini ekler.

::: figure fig:stlc-church-curry {fig=f7-stlc-church-curry width=1.0}
İki biçimde tek terim. Solda, Church biçiminde $\lambda x{:}o.\lambda y{:}o \to o.x$ teriminin tek bir tipi vardır: $o \to (o \to o) \to o$. Sağda, Curry biçiminde onun silmesi olan $\lambda x.\lambda y.x$ teriminin en genel tipi $\alpha \to \beta \to \alpha$'dır, yani @sec:stlc-inference anlamında esas tipidir. Her tipi, $\alpha$ ve $\beta$ yerine tipler konarak elde edilir. Soldaki Church tipi, $\alpha := o$, $\beta := o \to o$ durumudur.
:::

## Çarpımlar ve toplamlar

İki tip biçimi daha, $A \times B$ ve $A + B$, ikilileri ve iki durum arasında seçimi ekler. Bunlar Lean'in `A × B` ve `A ⊕ B` tipleridir (`Prod` ve `Sum`) ve Bölüm 3'te tümel evetleme ile tikel evetleme olurlar. Terimler şunlardır:
$$ M ::= \dots \mid \langle M, N \rangle \mid \operatorname{fst} M \mid \operatorname{snd} M \mid \operatorname{inl}_B M \mid \operatorname{inr}_A M \mid \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2, $$
Son biçimde $x$, $N_1$ içinde ve $y$, $N_2$ içinde bağlıdır. Kurallar şunlardır:
$$ \dfrac{\Gamma \vdash M : A \quad \Gamma \vdash N : B}{\Gamma \vdash \langle M, N \rangle : A \times B}\ {\times}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : A \times B}{\Gamma \vdash \operatorname{fst} M : A}\ {\times}\mathrm{E}_1 \qquad \dfrac{\Gamma \vdash M : A \times B}{\Gamma \vdash \operatorname{snd} M : B}\ {\times}\mathrm{E}_2 $$
$$ \begin{gathered} \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \operatorname{inl}_B M : A + B}\ {+}\mathrm{I}_1 \qquad \dfrac{\Gamma \vdash M : B}{\Gamma \vdash \operatorname{inr}_A M : A + B}\ {+}\mathrm{I}_2 \\[8pt] \dfrac{\Gamma \vdash M : A + B \quad \Gamma, x : A \vdash N_1 : C \quad \Gamma, y : B \vdash N_2 : C}{\Gamma \vdash \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 : C}\ {+}\mathrm{E} \end{gathered} $$
Ayrıca dört indirgeme adımı daha vardır; her biri, giriş kuralının kurduğu şeyi ayırmanın bir yoludur:
$$ \begin{gathered} \operatorname{fst} \langle M, N \rangle \to M, \qquad \operatorname{snd} \langle M, N \rangle \to N, \\ \operatorname{case} (\operatorname{inl}_B M) \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \to N_1[x := M], \end{gathered} $$
ve aynısı $\operatorname{inr}_A M$ ile $N_2[y := M]$ için geçerlidir. $\operatorname{inl}_B M$ üzerindeki $B$ tipi, toplamın $M$ teriminin göstermediği öbür yarısıdır. Bununla her Church biçimindeki terimin yine en çok bir tipi olur. Çarpım toplamdan daha sıkı bağlanır, ikisi de oktan daha sıkı bağlanır; bu yüzden $o \times o \to o + o$, $(o \times o) \to (o + o)$ demektir.

Paketin ayrıştırıcısı bu biçimleri okur; $\operatorname{inl}_B M$ için `inl[B] M` yazılır. `Check` fonksiyonunda her kural için bir durum vardır. `ExampleParse`, bir ikilinin iki yarısının yerini değiştiren fonksiyonu ve bir toplamın iki yanının yerini değiştiren fonksiyonu denetler:

```text
λp:o × o.⟨snd p, fst p⟩ : o × o → o × o <nil>
λs:o + o.case s of inl x ⇒ inr[o] x | inr y ⇒ inl[o] y : o + o → o + o <nil>
```

Bu bölümün teoremleri yalnızca ok için ifade edilir ve ispatlanır; fikirleri taşıyan budur. @exr:stlc-products alıştırması, @sec:stlc-properties ve @sec:stlc-tait kısımlarındaki ispatları çarpımlara genişletir.

::: check chk:stlc-rules
1. $\vdash \lambda x{:}o.\lambda y{:}o \to o.y x : o \to (o \to o) \to o$ yargısının tipleme türetimini yazın.
2. $x : o \to o \vdash x x : o$, $\ f : o \to o \vdash \lambda x{:}o.f x : o \to o$ ve $\ \vdash \lambda x{:}o.\lambda x{:}o \to o.x : o \to (o \to o) \to o$ yargılarından hangileri türetilebilirdir?
3. $|M| = \lambda x.x$ ve $\vdash M : (o \to o) \to o \to o$ olan, Church biçiminde bir $M$ terimi verin.
:::
