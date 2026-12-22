---
title: Çözümler
source: content/F7-type-theory/07-dependent-types/solutions.md
source_hash: "25096439"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dept-why
1. `Fin 3` terimi `3`'ü içerir ve `(n : Nat) → Fin (n + 1)` tipinde sonuç tipi `n` argümanına bağlıdır. `Nat → Nat` tipinde bağımlılık yoktur, `(α : Type) → α → α` tipi ise F sistemindeki gibi bir tipe bağlıdır.
2. $\mathrm{cons}\,\mathrm{zero} : \mathrm{Nat} \to \mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
:::

::: answer chk:dept-pi
1. $\mathrm{zero}$ ile $\Pi\mathrm{E}$ kuralı $\mathrm{cons}\,\mathrm{zero} : \mathrm{Nat} \to \mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ verir. $\mathrm{zero} : \mathrm{Nat}$ ve $\mathrm{nil} : \mathrm{Vec}\,\mathrm{zero}$ ile ok durumunu iki kez kullanmak $\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ verir.
2. Hayır. $n$ değişkeni $\mathrm{Vec}\,n \to \mathrm{Nat}$ içinde serbesttir. İç tip $\mathrm{Vec}\,n \to \mathrm{Nat}$ bir oktur.
3. $\mathrm{Vec}\,n$ tipi, $n$ bildirilmeden önce $n$'yi adlandırır. Bu yüzden kendinden önceki bağlamda bir tip değildir.
:::

::: answer chk:dept-sigma
1. $\mathrm{fst}\,(\mathrm{zero}, \mathrm{nil}) : \mathrm{Nat}$ ve $\mathrm{snd}\,(\mathrm{zero}, \mathrm{nil}) : \mathrm{Vec}\,(\mathrm{fst}\,(\mathrm{zero}, \mathrm{nil}))$. Bu tip $\mathrm{Vec}\,\mathrm{zero}$ ile çevrilebilirdir.
2. `PSigma`, `Subtype` ve `Exists`. Bunların her birinde ilk parçanın tipi, `Prop` da olabilen herhangi bir `Sort u` içindedir. `Sigma` ise iki parçanın da `Type` içinde olmasını ister.
:::

::: answer chk:dept-cube
1. $\mathrm{Nat} \to *$ türü, bir tip üzerinden bir türe giden bir Π'dir, bu yüzden $(*, \square)$ kuralını ister. $\lambda P$, $\lambda P2$, $\lambda P\underline{\omega}$ ve $\lambda C$ köşelerinde bu kural vardır.
2. Tip $(* \to *) \to *$ olur ve hem $* \to *$ hem de bu tip $(\square, \square)$ kuralını ister, başka kural istemez. Bu yüzden terimin $\lambda\underline{\omega}$, $\lambda\omega$, $\lambda P\underline{\omega}$ ve $\lambda C$ içinde bir tipi vardır.
3. Bir sıranın tipi ancak bir $s : s'$ aksiyomu onu veriyorsa vardır. Tek aksiyom $* : \square$'dir ve bunun solunda $*$ vardır.
:::

::: answer chk:dept-coc
1. $*$ sırasındadır. $\lambda C$ içinde kurallar $(s_1, s_2, s_2)$ biçimindedir ve $P$ gövdesinin sırası $*$ olduğundan $(\square, *)$ kuralı çarpımı bir tip yapar. Bu, $*$'ın impredikatifliğidir.
2. $A \vee B := \Pi C{:}*.\,(A \to C) \to (B \to C) \to C$.
3. $\mathrm{Eq}\,A : A \to A \to *$ ve bu türdeki iki çarpım da $(*, \square)$ kuralıyla bir tipten bir türe gider.
:::

::: answer chk:dept-checking
1. Sonucundaki terim öncülündekiyle aynıdır, bu yüzden terimin biçimi onun ne zaman kullanılacağını söylemez.
2. Bağlamda $x$'in tipi bir Π-tipiyse $x\,y$ ve $A \to A$ çıkaran tip notlu terim. Yalın bir λ yalnızca denetlenebilir.
3. Kapanışı yeni bir $x'$ değişkeni üzerinde çağırır ve $\lambda x'.\,x'$ döndürür.
:::

::: answer chk:dept-lean
1. $\Pi \alpha{:}\mathrm{Type}\,u.\,\Pi n{:}\mathrm{Nat}.\,\Pi m{:}\mathrm{Nat}.\,\mathrm{Vector}\,\alpha\,n \to \mathrm{Vector}\,\alpha\,m \to \mathrm{Vector}\,\alpha\,(n + m)$.
2. ${?}\alpha$, ${?}n$ ve ${?}m$ metadeğişkenlerini çözer ve $\mathrm{Nat}$, $2$ ve $3$ değerlerini bulur. Çekirdek, terimi çözümler yerine konmuş hâlde denetler.
3. Evet. `n + 1 + 0` ifadesi `n + 1` olarak hesaplanır, bu yüzden çevrim kuralı uygulanır.
:::

## Çözümler

::: solution exr:dept-replicate
Tip $\mathrm{replicate} : \Pi n{:}\mathrm{Nat}.\,\mathrm{Nat} \to \mathrm{Vec}\,n$'dir. $\mathrm{succ}\,\mathrm{zero} : \mathrm{Nat}$ olduğundan $\Pi\mathrm{E}$ kuralı $\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero}) : (\mathrm{Nat} \to \mathrm{Vec}\,n)[n := \mathrm{succ}\,\mathrm{zero}]$ verir, bu da $\mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$'dır. $\mathrm{zero} : \mathrm{Nat}$ ile ikinci bir kullanım, bağlı değişken değer kümesinde serbest olmadığından, $\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero} : \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ verir.
:::

::: solution exr:dept-arrow
@prop:dept-arrow gereğince $x$, $B$ içinde serbest değilse $\Pi x{:}A.B$ bir oktur.

1. Ok değildir: $n$, $\mathrm{Vec}\,n$ içinde serbesttir.
2. Oktur: $\mathrm{Nat} \to \mathrm{Nat}$.
3. Oktur: $\mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
4. Ok değildir: $A$, $A \to A$ içinde serbesttir. İç tip $A \to A$ bir oktur.
:::

::: solution exr:dept-pair-projections
$\Sigma\mathrm{E}_1$ gereğince $\mathrm{fst}\,p : \mathrm{Nat}$. $\Sigma\mathrm{E}_2$ gereğince $\mathrm{snd}\,p : (\mathrm{Vec}\,n)[n := \mathrm{fst}\,p] = \mathrm{Vec}\,(\mathrm{fst}\,p)$. $\mathrm{fst}\,(a, b) \to a$ kuralı $\mathrm{fst}\,p \to \mathrm{succ}\,\mathrm{zero}$ verir ve çevrim bir kongrüanstır, bu yüzden $\mathrm{Vec}\,(\mathrm{fst}\,p) \equiv \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
:::

::: solution exr:dept-corner
1. $F\,(F\,X) : *$. $X : *$ üzerindeki soyutlama $(\square, \square)$ kuralıyla $* \to *$ tipini verir ve $F$ üzerindeki soyutlama aynı kuralla $(* \to *) \to * \to *$ verir. En küçük köşe $\lambda\underline{\omega}$'dır.
2. $P\,x \to P\,x : *$, $(*, *)$ ile. $x : A$ üzerindeki soyutlama $(*, \square)$ ile $A \to *$ verir. $A \to *$ tanım kümesinin sırası $\square$ olduğundan $P$ üzerindeki soyutlama $(\square, \square)$ ile $(A \to *) \to A \to *$ verir. En küçük köşe $\lambda P\underline{\omega}$'dır.
3. $\Pi Z{:}*.\,(X \to Y \to Z) \to Z : *$, $(\square, *)$ ile ve iki soyutlama $(\square, \square)$ ile $* \to * \to *$ verir. En küçük köşe $\lambda\omega$'dır.
:::

::: solution exr:dept-elim-from-proj
$\Gamma, z : \Sigma x{:}A.B \vdash C : s$, $\Gamma, x : A, y : B \vdash c : C[z := (x, y)]$ ve $\Gamma \vdash p : \Sigma x{:}A.B$ olsun. İzdüşümler $\mathrm{fst}\,p : A$ ve $\mathrm{snd}\,p : B[x := \mathrm{fst}\,p]$ verir. Önce $x$ için, sonra $y$ için yerine koyma (@lem:dept-pts-basic) şunu verir:
$$ \Gamma \vdash c[x := \mathrm{fst}\,p, y := \mathrm{snd}\,p] : C[z := (\mathrm{fst}\,p, \mathrm{snd}\,p)]. $$
η-kuralı ve kongrüans gereğince $C[z := (\mathrm{fst}\,p, \mathrm{snd}\,p)] \equiv C[z := p]$. $C$ için öncülde yerine koyma $\Gamma \vdash C[z := p] : s$ verir, böylece çevrim $\Sigma\mathrm{E}$'nin $C[z := p]$ tipini verir. $p = (a, b)$ ikilisi üzerinde terim, izdüşümlerin iki kuralıyla $c[x := a, y := b]$'ye indirgenir. Bu, eleyicinin hesaplama kuralıdır.

η-kuralı olmazsa tip tutmaz. Σ-tipi üzerinde bir $P$ ailesi, $C = P\,z$ ve bir $p$ değişkeni alın. O zaman $P\,(\mathrm{fst}\,p, \mathrm{snd}\,p)$ ve $P\,p$ ayrı normal biçimlerdir, bu yüzden @thm:dept-decidable gereğince çevrilebilir değildirler.
:::

::: solution exr:dept-place
F sistemi $(*, *)$ ile $(\square, *)$ kurallarını içeren $\lambda 2$'dir. $\lambda X{:}*.\,\lambda x{:}X.\,x$ terimi $(\square, *)$ kuralını ister, bu yüzden $\lambda{\to}$ içinde tipi yoktur. $F\omega$ sistemi $(*, *)$, $(\square, *)$ ve $(\square, \square)$ kurallarını içeren $\lambda\omega$'dır. @exr:dept-corner alıştırmasının 3. maddesindeki $\lambda X{:}*.\,\lambda Y{:}*.\,\Pi Z{:}*.\,(X \to Y \to Z) \to Z$ terimi hem $(\square, *)$ hem de $(\square, \square)$ kurallarını ister, bu yüzden $\lambda 2$ ya da $\lambda\underline{\omega}$ içinde tipi yoktur. LF, $(*, *)$ ile $(*, \square)$ kurallarını içeren $\lambda P$'dir. $A : *$ bağlamında $\lambda x{:}A.\,A$ teriminin tipi $A \to *$ olur ve bu tip $(*, \square)$ kuralını ister, bu yüzden $\lambda{\to}$ içinde tipi yoktur. @sec:dept-cube kısmındaki @alg:dept-pts çalıştırması birincisini ve sonuncusunu doğrular.
:::

::: solution exr:dept-conversion
Tipler normal biçimde tutulur, bu yüzden verilen tip tek bir β-adımıyla $\mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero}))$ olur. Terim bir λ ya da ikili değildir, bu yüzden kip değişimi uygulanır ve denetleyici tipini çıkarır. Sabitler kuralı $\mathrm{cons} \Rightarrow \Pi n{:}\mathrm{Nat}.\,\mathrm{Nat} \to \mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n)$ verir. Uygulama kuralı $\mathrm{succ}\,\mathrm{zero} \Leftarrow \mathrm{Nat}$ denetler ve şunu çıkarır:
$$ \mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero}) \Rightarrow \mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero}) \to \mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})). $$
İki uygulama daha $\mathrm{zero} \Leftarrow \mathrm{Nat}$ ve $\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil} \Leftarrow \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ denetler. Sonuncusu @fig:dept-conversion içindeki gibidir. Terimin çıkarılan tipi $\mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero}))$'dır. Dıştaki kip değişimi bunu verilen tiple karşılaştırır. Yazıldığı gibi, verilen tip redeksi içerir, çıkarılan tip içermez. Bu yüzden çevrim kuralının birbirinden farklı iki tiple kullanıldığı yer burasıdır. Diğer bütün kip değişimleri eşit terimleri karşılaştırır.
:::

::: solution exr:dept-exists-snd
1. Bir ikinci izdüşüm, $(\exists n{:}\mathrm{Nat}.\,P\,n) \to \mathrm{Nat}$ tipinde bir $w$ terimi için $\mathrm{snd}' : \Pi h{:}(\exists n{:}\mathrm{Nat}.\,P\,n).\,P\,(w\,h)$ terimi olurdu. Bu terim, $h$'nin tanığında $P$'nin bir ispatını verecekse $w$ tanığı döndürmelidir: $w\,\langle n, q\rangle = n$. Yani $w$ bir birinci izdüşümdür. $P\,n := \mathrm{True}$ için @prop:dept-exists, $w\,\langle n, \mathrm{trivial}\rangle = n$ olan hiçbir $w$ bulunmadığını gösterir. Dolayısıyla ikinci izdüşümün tipi oluşturulamaz.
2. İleti, `Exists.casesOn` özyineleyicisinin yalnızca `Prop` içine eleme yapabildiğini söyler. @sec:dept-sigma kısmındaki `Exists` kısıtlamasını uygular: eleyicisi yalnızca bir önerme olan $C$ tipindeki terimleri verir. Burada $C$, önerme olmayan `Nat`'tır.
3. İspat `fun ⟨n, hn⟩ => ⟨n, by omega⟩` biçimindedir. Tanık, bir önermenin ispatını kurmak için kullanılır ve eleyici buna izin verir.
:::

::: solution exr:dept-leibniz
Şunu tanımlayalım:
$$ \mathrm{sym} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda y{:}A.\,\lambda h{:}\mathrm{Eq}\,A\,x\,y.\ h\,(\lambda z{:}A.\,\mathrm{Eq}\,A\,z\,x)\,(\mathrm{refl}\,A\,x). $$
$A : *, x : A, y : A$ bağlamında $\mathrm{Eq}\,A\,x\,y$ tipi $\Pi P{:}A \to *.\,P\,x \to P\,y$ tipine çevrilir. $Q := \lambda z{:}A.\,\mathrm{Eq}\,A\,z\,x$ özelliğinin tipi $A \to *$ olur. Böylece $h\,Q : Q\,x \to Q\,y$ olur ve bu, β ile $\mathrm{Eq}\,A\,x\,x \to \mathrm{Eq}\,A\,y\,x$ tipine çevrilir. $\mathrm{refl}\,A\,x : \mathrm{Eq}\,A\,x\,x$ olduğundan gövdenin tipi $\mathrm{Eq}\,A\,y\,x$ olur ve soyutlamalar alıştırmadaki tipi verir. Lean'de aynı terim `fun h => h (fun z => Leibniz z x) (Leibniz.refl x)` biçimindedir.
:::

::: solution exr:dept-nbe-hand
Serbest $y$ değişkeni nötr $y$ değerine gönderilir. $\lambda x\,y.\,x$ değerlendirmesi bir kapanış verir. Argümanın değerlendirmesi nötr $y$'yi verir ve çağrı, $x$ nötr $y$'ye gönderilmiş hâlde $\lambda y.\,x$ gövdesini değerlendirir. Değer, $\lambda y.\,x$ için, $x$'in serbest $y$ olduğu bir $c$ kapanışıdır. Geri okuma $y$'nin kullanımda olduğunu görür, bu yüzden yeni $y'$ adını alır ve $c$'yi nötr $y'$ üzerinde çağırır. $x$ gövdesi nötr $y$'yi verir ve bu $y$ olarak geri okunur. Sonuç $\lambda y'.\,y$'dir. $y$ adıyla sonuç, birim fonksiyon olan $\lambda y.\,y$ olurdu: bağlı değişken serbest olanı yakalardı (@def:ulc-substitution).
:::

::: solution exr:dept-compute
`examples` klasöründen komutlar `go run ./F7/dept/cmd/dept -check "λn v. cons n zero v" -type "Π(n : Nat). Vec n → Vec (succ n)"` ve bunun `-check "(one, cons zero zero nil)" -type "Σ(n : Nat). Vec n"` ile yazılmış hâlidir. Π örneği 17 satır yazdırır: 6 denetleme, 7 çıkarım ve 4 çevrim adımı. İlk satırları şunlardır:

```text
check λn. λv. cons n zero v ⇐ Π(n : Nat). Vec n → Vec (succ n)
  check λv. cons n zero v ⇐ Vec n → Vec (succ n)
    check cons n zero v ⇐ Vec (succ n)
      infer cons n zero v ⇒ Vec (succ n)
```

Σ örneği 19 satır yazdırır: 6 denetleme, 8 çıkarım ve 5 çevrim adımı. Beşinci ve altıncı satırları şunlardır:

```text
  check cons zero zero nil ⇐ Vec (succ zero)
    infer cons zero zero nil ⇒ Vec (succ zero)
```

İkililer kuralı ikinci parçayı $(\mathrm{Vec}\,n)[n := \mathrm{one}] = \mathrm{Vec}\,\mathrm{one}$ tipine karşı denetler. $\mathrm{one}$'ın değeri tanımının değeridir, bu yüzden tip $\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ olarak yazdırılır ve son çevrim adımı bunu çıkarılan tiple karşılaştırır. Tip, δ-kuralıyla değişti.
:::

::: solution exr:dept-sr-sigma
İspat üç olgu kullanır; bunların ispatları @lem:dept-pts-basic lemmasındaki ispatlar gibidir. Üretim: $\Gamma \vdash (a, b) : C$ ise bazı $A'$ ve $B'$ için $\Gamma \vdash a : A'$, $\Gamma \vdash b : B'[x := a]$ ve $C \equiv \Sigma x{:}A'.B'$; $\Gamma \vdash \mathrm{fst}\,p : C$ ise $C \equiv A$ olmak üzere $\Gamma \vdash p : \Sigma x{:}A.B$; $\Gamma \vdash \mathrm{snd}\,p : C$ ise aynısı $C \equiv B[x := \mathrm{fst}\,p]$ ile. Birebirlik: $\Sigma x{:}A.B \equiv \Sigma x{:}A'.B'$ ifadesi $A \equiv A'$ ve $B \equiv B'$ verir, çünkü @thm:dept-decidable gereğince ikisinin ortak bir indirgenmiş terimi bir Σ-tipidir.

$\Gamma \vdash \mathrm{fst}\,(a, b) : C$ olsun. Üretim, $C \equiv A$ olmak üzere $\Gamma \vdash (a, b) : \Sigma x{:}A.B$ verir, sonra $\Sigma x{:}A'.B' \equiv \Sigma x{:}A.B$ olmak üzere $\Gamma \vdash a : A'$ verir. Birebirlik $A' \equiv A \equiv C$ verir. Tipler tipli olduğundan $C$ tiplidir, böylece çevrim $\Gamma \vdash a : C$ verir.

$\Gamma \vdash \mathrm{snd}\,(a, b) : C$ olsun. Daha önceki gibi, $B' \equiv B$ ve $C \equiv B[x := \mathrm{fst}\,(a, b)]$ olmak üzere $\Gamma \vdash b : B'[x := a]$. $\mathrm{fst}\,(a, b) \to a$ ve $\equiv$ bir kongrüans olduğundan $B'[x := a] \equiv B[x := a] \equiv C$ olur ve çevrim $\Gamma \vdash b : C$ verir. Bir terimin içindeki adımlar, β-eşitliği yerine $\equiv$ kullanılarak @thm:dept-subject-reduction ispatındaki gibi ele alınır.
:::

::: solution exr:dept-decidable-go
$A$ ve $B$, değerleri $a$ ve $b$ olan tipli tipler olsun. Değerlendirme her serbest değişkeni kendisine, her tanımlı sabiti tanımının değerine gönderir. Bu bir δ-adımıdır, bu yüzden @prop:dept-nbe, δ eklenmiş hâliyle geçerlidir: ispat bir δ-adımını bir β-adımı gibi ele alır. $A$ ve $B$ terimleri @rem:dept-sn-hypothesis hipotezi gereğince güçlü normalleşendir. Bu yüzden `Quote` onların normal biçimlerini döndürür. `used` kümesi kapsamdaki her adı tutar, bu yüzden yeni adlar yakalamaya yol açmaz ve `Alpha` sonuçları bağlı adlar farkıyla karşılaştırır. @thm:dept-decidable teoreminin 2. maddesi gereğince `conv`, ancak ve ancak $A \equiv B$ ise evet yanıtını verir.

İkinci kısım için $\Omega = (\lambda x.\,x\,x)\,(\lambda x.\,x\,x)$ olmak üzere $(\lambda x.\,y)\,\Omega$ terimini alın. Normal biçimi $y$'dir, ama `Eval` önce $\Omega$ argümanını hesaplar ve bu hesap durmaz. Başarısız olan adım @prop:dept-nbe ispatındaki sonlanmadır: kapanış çağrıları terimden başlayan sonsuz bir indirgeme oluşturur. Terim güçlü normalleşen olmadığından bu mümkündür.
:::

::: solution exr:dept-bidir-annotate
$t^\dagger$, tanım kümeleri çıkarılmış ve tip notları eklenmiş $t$ olsun. Uygulanan her λ ya da izdüşümü alınan her ikili $u$, $T$ tipiyle $(u' : T')$ olur. Burada $u'$, içinde aynı değişiklikler yapılmış $u$'dur ve $T'$, $T$'nin normal biçimidir. Normal biçimdeki bir tip hiçbir zaman λ ya da ikili değildir, çünkü bunların tipleri sıra değil Π-tipleri ve Σ-tipleridir. Yani $T'$ bir sıra, bir Π-tipi, bir Σ-tipi ya da bir nötr terimdir ve @thm:dept-bidirectional teoreminin 2. maddesinin ispatı, sırasını çıkardığını gösterir.

$t$ üzerinde tümevarımla, her $A' \equiv A$ için $\Gamma \vdash t : A$ ifadesinin $\Gamma \vdash t^\dagger \Leftarrow A'$ verdiğini ispatlarız. Ayrıca $t$ bir λ ya da ikili değilse $t^\dagger$'nin $A$ ile çevrilebilir bir tip çıkardığını da ispatlarız. Değişkenler, λ, ikililer, sıralar, Π-tipleri ve Σ-tipleri durumları @thm:dept-bidirectional teoreminin 2. maddesinin ispatındakilerdir. $f$ bir λ değilken $f\,u$ uygulaması için tümevarım hipotezi $f^\dagger$ için bir tip çıkarır ve durum nötr terim gibi ilerler. $f$, $T$ tipinde bir λ ise $f^\dagger = (f' : T')$ olur. Burada $T'$ bir sıra çıkarır ve $T' \equiv T$ olduğundan tümevarım hipotezi $f' \Leftarrow T'$ denetler. Böylece tip notu kuralı bir Π-tipi olan $T'$'yi çıkarır ve uygulama kuralı daha önceki gibi uygulanır. Tip notlu bir ikilinin izdüşümleri de Σ-tipleriyle aynı biçimde ele alınır. Kip değişimi sonra denetleme için iddiayı verir.
:::

::: solution exr:dept-fomega
$F\omega$ sisteminin türleri $K ::= * \mid K \to K$, tipleri $A ::= X \mid A \to A \mid \forall X{:}K.\,A \mid \lambda X{:}K.\,A \mid A\,A$ ve terimleri $x$, $\lambda x{:}A.\,t$, $t\,u$, $\Lambda X{:}K.\,t$ ve $t\,A$'dır. Türler üzerinde $|*| = *$ ve $|K \to K'| = |K| \to |K'|$; tipler üzerinde $|X| = X$, $|A \to B| = |A| \to |B|$, $|\forall X{:}K.\,A| = \Pi X{:}|K|.\,|A|$, $|\lambda X{:}K.\,A| = \lambda X{:}|K|.\,|A|$ ve $|A\,B| = |A|\,|B|$; terimler üzerinde $|\Lambda X{:}K.\,t| = \lambda X{:}|K|.\,|t|$, $|t\,A| = |t|\,|A|$ tanımlanır ve terimlerin değişkenleri, λ'sı ve uygulaması için aynı durumlar geçerlidir. $F\omega$ bağlamı, bildirim bildirim eşlenir.

Türetimler üzerinde tümevarımla: aksiyom ve $(\square, \square)$ kuralıyla $\vdash |K| : \square$; $\Theta \vdash A : K$ ifadesi $|\Theta| \vdash |A| : |K|$ verir, $\forall$ için $(\square, *)$, $\to$ için $(*, *)$ ve $\lambda X{:}K$ için $(\square, \square)$ kuralıyla; ve $\Theta; \Gamma \vdash t : A$ ifadesi $|\Theta|, |\Gamma| \vdash |t| : |A|$ verir. Eşleme yerine koymayla değişmelidir, $|A[X := B]| = |A|[X := |B|]$, bu yüzden tiplerin bir β-adımı bir β-adımına eşlenir. Bir tipi β-eşit bir tipe çeviren $F\omega$ kuralı böylece çevrim kuralına eşlenir ve $t\,B$ durumu, uygulama kuralıyla $|t|\,|B| : |A|[X := |B|] = |A[X := B]|$ verir.
:::

::: solution exr:dept-coquand1988
1. $t$ kapalı ve normal olsun ve $\vdash t : \bot$ geçerli olsun. Kapalı olduğundan $t$ bir değişken ya da nötr terim değildir. Tipleri sıra olduğundan sıra ya da çarpım da değildir, oysa $\bot$ bir sıradan başka bir normal biçimdir. Yani $t = \lambda C{:}D.\,u$. Üretim ve Π-birebirliği $D \equiv *$ ve $C : * \vdash u : C$ verir ve ikisi de normal olduğundan $D = *$. Şimdi $u$ normaldir. $C$ bir çarpımla çevrilebilir olmadığından $u$ bir λ değildir. $C$ bir sıra olmadığından sıra ya da çarpım da değildir. Yani $u$ nötrdür ve başı tek değişken olan $C$'dir. $C : *$ bir çarpım olmadığından $u = C$ olur ve o zaman $C : * \vdash C : C$ için $* \equiv C$ gerekir, bu da sağlanmaz. Herhangi bir $t$ için $\vdash t : \bot$ ise @thm:dept-coc-sn gereğince $t$'nin normal biçimi vardır ve @thm:dept-subject-reduction gereğince bu normal biçimin tipi $\bot$ olur. Yani hiçbir kapalı terimin tipi $\bot$ değildir ve $\lambda C$ tutarlıdır.
2. Madde 1'deki gibi, $\Pi X{:}*.\,X \to X$ tipinde kapalı normal bir $t$, $X : * \vdash u : X \to X$ olmak üzere $\lambda X{:}*.\,u$ biçimindedir. Nötr bir $u$'nun başı $*$ tipindeki $X$ olurdu ve bu $X \to X$ ile çevrilebilir değildir. Yani $X : *, x : X \vdash v : X$ olmak üzere $u = \lambda x{:}X.\,v$. $v$ bir λ, sıra ya da çarpım değildir, bu yüzden başı $X$ ya da $x$ olan bir nötr terimdir. İki tip de çarpım olmadığından $v$, $X$ ya da $x$'tir ve yalnızca $x$'in tipi $X$'tir. Tek kapalı normal terim $\lambda X{:}*.\,\lambda x{:}X.\,x$'tir.
:::

::: solution exr:dept-barendregt1992
Türler üzerinde her $K$ türü için $|K| = *$ olur, bu yüzden $P : K$ değişkeni bir $P : *$ tip değişkeni olur. Bir $B$ tipi üzerinde tümevarımla, bir $t$ terimi için $|B[x := t]| = |B|$ olur, çünkü eşleme tiplerdeki terimleri siler. Terimler üzerinde $t$ üzerinde tümevarımla $|t[x := u]| = |t|[x := |u|]$ olur.

1. Bir tipte bir β-adımı, ya bir ailenin argümanı içindeki bir terim redeksini, ya da bir ailenin $(\lambda x{:}A.B)\,t \to B[x := t]$ redeksini daraltır. Eşleme ilkini siler. İkinci durumda iki taraf da birinci olgu gereğince $|B|$'ye eşlenir. Bir Π-tipinin bir parçası içindeki adım, tümevarımla $|A| \to |B|$'nin hiçbir parçasını değiştirmez. Yani bir β-adımı görüntüyü değiştirmez ve adımlarla üretilen $\equiv$ de değiştirmez.
2. Türetim üzerinde tümevarımla, bir $A$ tipinin $|\Gamma| \vdash |A| : *$ verdiği iddiasıyla birlikte. $\Gamma, x : A \vdash b : B$ olan soyutlama kuralı için tümevarım hipotezi $\lambda x{:}|A|.\,|b| : |A| \to |B|$ verir. $f : \Pi x{:}A.B$ ve $a : A$ olan uygulama kuralı için $|f|\,|a| : |B|$ verir ve $|B[x := a]| = |B|$. Terim değişkenlerini silinmiş tipleriyle start kuralı ve weakening korur. Çevrim kuralı için madde 1, $|A| = |B|$ verir.
3. $(\lambda x{:}A.\,t)\,u \to t[x := u]$ adımı $(\lambda x{:}|A|.\,|t|)\,|u| \to |t|[x := |u|] = |t[x := u]|$ adımına eşlenir. $\mathrm{Nat} : *, \mathrm{Vec} : \mathrm{Nat} \to *, \mathrm{zero} : \mathrm{Nat}$ bağlamında $\lambda v{:}(\lambda n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n)\,\mathrm{zero}.\,v \to \lambda v{:}\mathrm{Vec}\,\mathrm{zero}.\,v$ adımı hiçbir adıma eşlenmez: iki taraf da $\lambda v{:}\mathrm{Vec}.\,v$'ye eşlenir.
:::

::: solution exr:dept-lean-sigma
```lean
def p : (n : Nat) × Fin (n + 1) := ⟨3, 2⟩
example : p.fst = 3 := rfl
example : p.snd = 2 := rfl
```

`p.snd` terimi, $\Sigma\mathrm{E}_2$ kuralı gereğince `Fin (p.fst + 1)` tipindedir. Yani ikinci ifade bu tipte bir eşitliktir ve `2` sayısı `Fin (p.fst + 1)` tipinde bir terim olarak ayrıntılandırılır. İki ispat da `rfl`'dir, bu yüzden çekirdek her birine çevrimle karar verir. `p`'yi δ-kuralıyla açar ve ikilinin izdüşümünü daraltır. O zaman `p.fst` `3` olur ve `2`'nin tipi, `Fin 4` olarak hesaplanan `Fin (3 + 1)` olur.
:::
