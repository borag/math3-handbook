---
title: "λ-küpü"
source: content/F7-type-theory/07-dependent-types/04-dept-cube.md
source_hash: "2c605626"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$ ifadesinde bir tip bir terime bağlıdır. $\forall X.X \to X$ ifadesinde bir terim argüman olarak bir tip alır. $\lambda X.X \to X$ ise bir tip operatörüdür, yani tiplerden tiplere giden bir fonksiyondur. Bu üç bağımlılık yönü, bir Π-tipi oluşturmanın üç yoludur. Bunları tek bir kural kümesiyle ifade etmek için tipler ve terimler aynı sözdizimini paylaşır ve tipleri sıralar sınıflandırır: $*$ tiplerin sırasıdır, $\square$ ise $*$'ın sırasıdır.

::: definition def:dept-pts (Saf tip sistemi)
Bir **saf tip sistemi** (pure type system), sıralardan oluşan bir $\mathcal{S}$ kümesiyle, $s_1, s_2 \in \mathcal{S}$ olmak üzere $s_1 : s_2$ biçimindeki aksiyomların bir $\mathcal{A}$ kümesiyle ve $s_1, s_2, s_3 \in \mathcal{S}$ olmak üzere $(s_1, s_2, s_3)$ kurallarının bir $\mathcal{R}$ kümesiyle verilir. Terimleri şunlardır:
$$ t ::= x \mid s \mid \Pi x{:}t.t \mid \lambda x{:}t.t \mid t\,t $$
β-kuralı $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$ ve @def:ulc-beta-eta içindeki β-eşitliği $=_\beta$ geçerlidir. Tipleme kuralları şunlardır:
$$ \dfrac{}{\vdash s_1 : s_2}\ \mathrm{axiom}\ (s_1 : s_2 \in \mathcal{A}) \qquad \dfrac{\Gamma \vdash A : s}{\Gamma, x : A \vdash x : A}\ \mathrm{start} \qquad \dfrac{\Gamma \vdash t : C \quad \Gamma \vdash A : s}{\Gamma, x : A \vdash t : C}\ \mathrm{weakening} $$
$$ \begin{gathered} \dfrac{\Gamma \vdash A : s_1 \quad \Gamma, x : A \vdash B : s_2}{\Gamma \vdash \Pi x{:}A.B : s_3}\ \mathrm{product}\ ((s_1, s_2, s_3) \in \mathcal{R}) \\[8pt] \dfrac{\Gamma, x : A \vdash b : B \quad \Gamma \vdash \Pi x{:}A.B : s}{\Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \mathrm{abstraction} \end{gathered} $$
$$ \dfrac{\Gamma \vdash f : \Pi x{:}A.B \quad \Gamma \vdash a : A}{\Gamma \vdash f\,a : B[x := a]}\ \mathrm{application} \qquad \dfrac{\Gamma \vdash t : A \quad \Gamma \vdash B : s \quad A =_\beta B}{\Gamma \vdash t : B}\ \mathrm{conversion} $$
Burada $s, s_1, s_2, s_3 \in \mathcal{S}$ ve start ile weakening kurallarında $x$ değişkeni $\Gamma$ içinde bildirilmemiştir. $(s_1, s_2)$ kuralı $(s_1, s_2, s_2)$ demektir.
:::

::: lean def:dept-pts
:::

Çevrim kuralı, @sec:dept-pi kısmında açıkça yazılmadan kullanılan kuraldır. **λ-küpü** (λ-cube), $\mathcal{S} = \{*, \square\}$, $* : \square$ aksiyomu, $(*, *)$ kuralı ve $(\square, *)$, $(*, \square)$, $(\square, \square)$ kurallarının herhangi bir alt kümesiyle elde edilen sekiz saf tip sisteminden oluşan ailedir. $(*, *)$ kuralı basit tipli hesabın $A \to B$ tiplerini oluşturur, $(\square, *)$ kuralı ise F sisteminin $\Pi X{:}*.A$ tiplerini oluşturur. $(*, \square)$ kuralı $\mathrm{Vec}$ gibi bir ailenin $\mathrm{Nat} \to *$ türünü oluşturur, $(\square, \square)$ kuralı ise tip operatörlerinin $* \to *$ türünü oluşturur. @fig:dept-cube sekiz köşeyi gösteriyor.

::: figure fig:dept-cube {fig=f7-dept-cube width=1.0}
λ-küpü; $\lambda{\to}$ ön alt sol köşededir. Her ok bir kural ekler: yukarı $(\square, *)$, sağa $(*, \square)$, geriye $(\square, \square)$. F sistemi $\lambda 2$'dir, F$\omega$ sistemi (tip operatörlü F sistemi) $\lambda\omega$'dır, @sec:dept-pi kısmındaki Π-tipleri $\lambda P$'yi verir ve $\lambda C$'de dört kuralın hepsi vardır.
:::

@fig:dept-pts üç sistemi veri olarak veriyor. Lean bir saf tip sistemi değildir, ama sıraları ve Π-tipleri bu örüntüyü izler.

::: figure fig:dept-pts {fig=f7-dept-pts width=1.0}
Üç saf tip sistemi, $\mathcal{S}$ sıraları, $\mathcal{A}$ aksiyomları ve $\mathcal{R}$ kuralları tabloları olarak. Basit tipli hesap ile $\lambda C$ yalnızca kurallarıyla ayrılır. Lean'de sıralar $\mathrm{Prop}$ üzerinde bir kule oluşturur ve $(s, \mathrm{Prop}, \mathrm{Prop})$ kuralı, bir önermeye giden her Π-tipini $\mathrm{Prop}$ içinde tutar.
:::

::: lemma lem:dept-pts-basic (Her saf tip sisteminin özellikleri) {lean="none: this library has only generation for a Π-type, not for the other forms of a term, and not Π-injectivity"}
Her saf tip sisteminde şunlar geçerlidir.

1. Yerine koyma: $\Gamma, x : A, \Delta \vdash t : C$ ve $\Gamma \vdash a : A$ ise $\Gamma, \Delta[x := a] \vdash t[x := a] : C[x := a]$ olur.
2. Üretim: $\Gamma \vdash t : C$ ise $t$'nin dış biçimine karşılık gelen aksiyom, start, product, abstraction ya da application kuralının öncülleri bazı sıralar ve tipler için geçerlidir. $C$ tipi, o kuralın sonucundaki tipe β-eşittir.
3. Tipler tiplidir: $\Gamma \vdash t : C$ ise $C$ bir sıradır ya da bir $s$ sırası için $\Gamma \vdash C : s$ olur.
4. Π-birebirliği: $\Pi x{:}A.B =_\beta \Pi x{:}A'.B'$ ise $A =_\beta A'$ ve $B =_\beta B'$ olur.
:::

::: proof
Madde 1 için türetim üzerinde tümevarım yapın. Her kural, yerine koymadan sonra aynı kurala dönüşür. $x$'in kendisi için olan start kuralının yerine ise $\Delta[x := a]$ ile zayıflatılmış $\Gamma \vdash a : A$ türetimi konur.

Madde 2 için: $\Gamma \vdash t : C$ türetimi $t$'nin dış biçimine ait kuralla ve onu izleyen weakening ve conversion adımlarıyla biter. Weakening adımları öncüllere taşınır, conversion adımları ise $C$'yi β-eşit tutar.

Madde 3 için türetim üzerinde tümevarım yapın. $C = B[x := a]$ olan application durumunda tümevarım hipotezi $\Gamma \vdash \Pi x{:}A.B : s$ verir, üretim $\Gamma, x : A \vdash B : s_2$ verir ve yerine koyma $\Gamma \vdash B[x := a] : s_2$ verir.

Madde 4 için: Church-Rosser teoremi (@thm:ulc-church-rosser) aynı ispatla geçerlidir, çünkü $\Pi$ yalnızca fazladan bir bağlayıcıdır. $\Pi x{:}A.B$ ifadesinin bir indirgemesi $A$ ve $B$ içinde kalır, bu yüzden ortak indirgenmiş terim $\Pi x{:}A_2.B_2$ biçimindedir ve $A \twoheadrightarrow_\beta A_2$, $A' \twoheadrightarrow_\beta A_2$, $B \twoheadrightarrow_\beta B_2$, $B' \twoheadrightarrow_\beta B_2$ geçerlidir.
:::

::: theorem thm:dept-subject-reduction (Özne indirgemesi) {lean="none: the proof needs the injectivity of Pi types, which needs the confluence of beta reduction, and the proof is long"}
Her saf tip sisteminde $\Gamma \vdash t : C$ ve $t \to_\beta t'$ ise $\Gamma \vdash t' : C$ olur.
:::

::: proof
Türetim üzerinde tümevarımla, bağlamdaki bir $\Gamma \to_\beta \Gamma'$ adımının $\Gamma' \vdash t : C$ verdiğini de ispatlarız. Redeks bir öncülün ya da $\Gamma$'nın içindeyse tümevarım hipotezi ve aynı kural uygulanır, sonucun tipi değişmişse bir conversion adımı onu geri getirir.

Kalan durum, $t = (\lambda x{:}A.b)\,a$ terimi redeks ve $t' = b[x := a]$ iken application kuralıdır. Öncüller $\lambda x{:}A.b : \Pi x{:}A'.B'$ ve $a : A'$ yargılarıdır ve $C = B'[x := a]$ olur. Üretim, $\Gamma, x : A \vdash b : B$ ve $\Pi x{:}A.B =_\beta \Pi x{:}A'.B'$ olmak üzere $\Gamma \vdash \Pi x{:}A.B : s$ verir. Π-birebirliği gereğince $A =_\beta A'$ ve $B =_\beta B'$ olur. Üretim $\Gamma \vdash A : s_1$ verir, bu yüzden conversion $\Gamma \vdash a : A$ verir ve yerine koyma $\Gamma \vdash b[x := a] : B[x := a]$ verir. $\Pi x{:}A'.B'$ için madde 3, 2 ve 1, $\Gamma \vdash C : s_2$ verir. $B[x := a] =_\beta C$ olduğundan conversion $\Gamma \vdash b[x := a] : C$ verir.
:::

::: theorem thm:dept-cube (λ-küpü) {lean="none: this library has only the types of the three terms in the systems with the rule, not the claim that the eight systems differ"}
1. Küpün iki sisteminin kural kümeleri $\mathcal{R} \subseteq \mathcal{R}'$ ise $\mathcal{R}$ ile türetilebilen her yargı $\mathcal{R}'$ ile de türetilebilir. Yani @fig:dept-cube içindeki her ok bir kapsamadır.
2. $A : *$ bağlamında, $\lambda B{:}*.\,\lambda x{:}B.x$ teriminin bir tipi ancak ve ancak sistemde $(\square, *)$ kuralı varsa vardır. Aynı biçimde $\lambda x{:}A.A$ teriminin bir tipi ancak ve ancak $(*, \square)$ kuralı varsa, $\lambda B{:}*.\,B \to B$ teriminin bir tipi ise ancak ve ancak $(\square, \square)$ kuralı varsa vardır. Böylece sekiz sistem, sekiz farklı terim kümesini tipler.
:::

::: proof
Madde 1 geçerlidir, çünkü $\mathcal{R}$ ile yapılan bir türetim yalnızca $\mathcal{R}'$ kurallarını kullanır. Madde 2 için ilk terimi ele alırız, diğer ikisi benzerdir. $(\square, *)$ varsa terimin tipi $\Pi B{:}*.\,B \to B$ olur, çünkü $(*, *)$ kuralı $A : *, B : *$ bağlamında $B \to B : *$ verir.

Tersine, $A : * \vdash \lambda B{:}*.\,\lambda x{:}B.x : C$ olsun. Üretim, $\Gamma = A : *, B : *$ içinde $\lambda x{:}B.x$ için bir $D$ tipi ve $A : * \vdash \Pi B{:}*.D : s$ verir, sonra $A : * \vdash * : s_1$, $\Gamma \vdash D : s_2$ ve bir $(s_1, s_2, s_3)$ kuralı verir. $*$ için üretim $s_1 =_\beta \square$ verir, dolayısıyla $s_1 = \square$ olur, çünkü farklı normal terimler β-eşit değildir. İç λ için üretim $D =_\beta B \to B$ verir ve Church-Rosser ile özne indirgemesinden $\Gamma \vdash B \to B : s_2$ çıkar. $B \to B$'nin iki parçasının da sırası $*$'dır ve küpün $(*, *)$ ile başlayan tek kuralı $(*, *, *)$ olduğundan $s_2 = *$ olur. Demek ki $(\square, *)$ kuralı sistemdedir.
:::

::: algorithm alg:dept-pts (Bir saf tip sistemi için tip çıkarımı)
Girdi: bir sistemin sıraları, aksiyomları ve kuralları, bir bağlam ve bir $t$ terimi. Çıktı: $t$'nin bir tipi ya da başarısız olan ilk kural.

1. $t$ bir $s$ sırasıysa, $s : s' \in \mathcal{A}$ koşulunu sağlayan $s'$ sırasını döndürün ya da “aksiyom yok” hatasıyla başarısız olun.
2. $t$ bir değişkense, bağlamdaki tipini döndürün.
3. $t = \Pi x{:}A.B$ ise $A$'nın $s_1$ sırasını, $x : A$ eklenmiş bağlamda $B$'nin $s_2$ sırasını çıkarın, her ikisini de normalleştirme farkıyla. $(s_1, s_2, s_3) \in \mathcal{R}$ ise $s_3$'ü döndürün, değilse “kural yok” hatasıyla başarısız olun.
4. $t = \lambda x{:}A.b$ ise $x : A$ bildirimini ekleyin, $b$'nin $B$ tipini çıkarın, 3. adımla $\Pi x{:}A.B$'nin bir sırası olduğunu kontrol edin ve $\Pi x{:}A.B$ tipini döndürün.
5. $t = f\,a$ ise $f$'nin tipini $\Pi x{:}A.B$ biçimine normalleştirin, $a$'nın $A'$ tipini çıkarın, $A$ ile $A'$ tiplerinin normal biçimlerini karşılaştırın ve $B[x := a]$ tipini döndürün.
:::

::: lean alg:dept-pts
:::

Adımlar üretimi izler ve normalleştirme @sec:dept-checking kısmındaki yöntemi kullanır. `pts.go` içindeki 3. adım şöyledir:

```go file=examples/F7/dept/pts.go region=dept-pts
case *Pi:
    s1, err := r.sortOf(env, t.A)
    if err != nil {
        return nil, err
    }
    env2, done := r.bind(env, t.X, Eval(env, t.A))
    defer done()
    s2, err := r.sortOf(env2, t.B)
    if err != nil {
        return nil, err
    }
    if s3, ok := r.spec.Rules[[2]string{s1, s2}]; ok {
        return &VSort{s3}, nil
    }
    return nil, fmt.Errorf("no rule (%s, %s)", s1, s2)
```

`dept -cube` komutu, @thm:dept-cube içindeki üç test terimini ve $(*, *)$ için sıradan birim fonksiyon $\lambda x{:}A.x$ terimini sekiz köşede çalıştırır. Burada `λω_`, $\lambda\underline{\omega}$ yerine yazılmıştır:

```text
rule  (*,*) (□,*) (*,□) (□,□)
λ→    yes   no    no    no
λ2    yes   yes   no    no
λω_   yes   no    no    yes
λω    yes   yes   no    yes
λP    yes   no    yes   no
λP2   yes   yes   yes   no
λPω_  yes   no    yes   yes
λC    yes   yes   yes   yes
```

$\lambda{\to}$ içinde çok biçimli birim fonksiyon 3. adımda `no rule (□, *)` hatasıyla başarısız olur.

::: proposition prop:dept-system-f (F sistemi λ2'dir) {lean="none: the translation needs one sequence of indices for the type variables and the term variables of System F, and the proof is long"}
F sisteminin (@def:sysf-typing) tiplerini ve terimlerini şöyle çevirin: $\forall X.A \mapsto \Pi X{:}*.A$, $y$ yeni olmak üzere $A \to B \mapsto \Pi y{:}A.B$, $\Lambda X.M \mapsto \lambda X{:}*.M$ ve $M\,[A] \mapsto M\,A$. $M$'nin çevirisini $M'$ ile gösterin. F sisteminde $\Gamma \vdash M : A$ ise, $\Gamma'$ bağlamını ve $\Gamma$, $M$ ya da $A$ içinde serbest olan her tip değişkeni için ilk kullanımından önce gelen bir $X : *$ bildirimini listeleyen her $\Theta$ bağlamı için $\lambda 2$ içinde $\Theta \vdash M' : A'$ olur.
:::

::: proof
Önce, $A$'nın serbest tip değişkenleri $\Theta$ içinde bildirilmişse $\Theta \vdash A' : *$ olduğunu $A$ üzerinde tümevarımla gösterin: değişken için start ve weakening, ok için $(*, *)$, $\forall X.A$ için $(\square, *)$ kullanılır.

Şimdi türetim üzerinde, bütün bu $\Theta$ bağlamları için tümevarım yapın. var, ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ kuralları sırasıyla start ile weakening, abstraction ve application kurallarına dönüşür. ${\forall}\mathrm{I}$ için $X \notin \operatorname{FTV}(\Gamma)$ olmak üzere $\Gamma \vdash M : A$ olsun. O zaman $\Theta, X : *$ gereken biçimde bir bağlamdır, çünkü $\Gamma'$ içindeki hiçbir tip $X$'i kullanmaz. Tümevarım hipotezi $\Theta, X : * \vdash M' : A'$ verir ve abstraction $\Theta \vdash \lambda X{:}*.M' : \Pi X{:}*.A'$ verir. ${\forall}\mathrm{E}$ için birinci iddia $\Theta \vdash B' : *$ verir, application kuralı $\Theta \vdash M'\,B' : A'[X := B']$ verir ve $A'[X := B']$, $A[X := B]$'nin çevirisidir.
:::

Karşıtı da geçerlidir [@barendregt1992].

::: check chk:dept-cube
1. $\mathrm{Nat} \to *$ türü hangi kuralı gerektirir ve hangi köşelerde bu kural vardır?
2. $A : *$ bağlamında $\lambda F{:}* \to *.\,F\,A$ teriminin hangi köşelerde bir tipi vardır?
3. $* : \square$ aksiyomu neden $\square$'e bir tip vermez?
:::
