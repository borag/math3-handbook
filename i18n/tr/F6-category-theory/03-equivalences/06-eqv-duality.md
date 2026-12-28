---
title: Dualiteler
source: content/F6-category-theory/03-equivalences/06-eqv-duality.md
source_hash: "0ad35b57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En yararlı denkliklerin bazıları okları ters çevirir. Bir uzay ve onun duali, bir küme ve onun kuvvet kümesi, bir grup ve onun karakterleri: her durumda bir yöndeki dönüşüm, öbür yönde bir dönüşüm verir.

## Dual denklikler

::: definition def:eqv-dual (Dual denklik)
$\mathcal{C}$ ile $\mathcal{D}$ arasında bir $\mathcal{C}^{\mathrm{op}} \simeq \mathcal{D}$ kategorilerin denkliğine **dual denklik** (dual equivalence) denir. O zaman $\mathcal{C}$ ve $\mathcal{D}$ dual denk (dually equivalent) kategorilerdir.
:::

::: lean def:eqv-dual
:::

Açık yazılırsa dual denklik, $1_{\mathcal{C}} \cong G \circ F$ ve $1_{\mathcal{D}} \cong F \circ G$ doğal izomorfizmalarıyla birlikte $F \colon \mathcal{C} \to \mathcal{D}$ ve $G \colon \mathcal{D} \to \mathcal{C}$ kontravaryant funktörlerinden oluşan bir çifttir. İki kontravaryant funktörün bileşkesi kovaryanttır, bu yüzden iki bileşke de olağan anlamda funktördür. Ölçüte göre bir kontravaryant funktör ancak ve ancak her $\mathcal{C}(X, Y) \to \mathcal{D}(F(Y), F(X))$ dönüşümü birebir örten ise ve $\mathcal{D}$'nin her nesnesi bir $F(X)$ ile izomorf ise bir dual denkliğin parçasıdır.

## Sonlu boyutlu uzaylar

::: theorem thm:eqv-dual-vect (Dual uzay bir dualitedir)
$V \mapsto V^{*}$, $T \mapsto T'$ funktörü, $\mathsf{FinVect}_K$'nin kendisiyle bir dual denkliğidir. Yani $\mathsf{FinVect}_K^{\mathrm{op}} \simeq \mathsf{FinVect}_K$ olur.
:::

::: proof
$D \colon \mathsf{FinVect}_K^{\mathrm{op}} \to \mathsf{FinVect}_K$ dual uzay funktörü olsun ve ters aday olarak, öbür yönde kontravaryant bir funktör diye okunan $D$'nin kendisini alalım. İki bileşke de $V$'yi $V^{**}$'ye ve $T$'yi $T''$'ye gönderir. $E_V \colon V \to V^{**}$ değerlendirme dönüşümleri @thm:fnt-double-dual gereğince doğaldır ve sonlu boyutta izomorfizmadır (A2, @thm:dual-double-dual). Dolayısıyla $E$, $\mathsf{FinVect}_K$ üzerindeki funktörler için $1 \Rightarrow D \circ D^{\mathrm{op}}$ doğal izomorfizmasıdır. Karşıt kategoride okunursa $E_V^{-1}$ tersleri, $\mathsf{FinVect}_K^{\mathrm{op}}$ üzerinde $1 \Rightarrow D^{\mathrm{op}} \circ D$ doğal izomorfizmasını verir. @fig:eqv-dual-vect, $E$'nin doğallık karesini gösterir.
:::

::: lean thm:eqv-dual-vect
:::

Doğrusal cebirin iki yönü burada buluşur. Bölüm 2, $\mathbb{Q}$ üzerinde hiçbir $V \to V^{*}$ izomorfizma ailesinin doğal olmadığını gösterdi (@thm:fnt-no-natural-dual). Teorem farklı bir şey söyler: kategori kendi karşıtına denktir ve denklik dual uzay funktörüdür. Bir $U \subseteq V$ alt uzayı bir $V^{*} \to U^{*}$ bölüm dönüşümüne gider, birebir bir dönüşüm örten bir dönüşüme gider ve $T$'nin çekirdeği $T'$'nin koçekirdeğine karşılık gelir.

::: figure fig:eqv-dual-vect {fig=f6-eqv-dual-vect width=0.8}
Dual uzay okları ters çevirir. Üstte: $T \colon V \to W$ doğrusal dönüşümü. Ortada: onun duali $T' \colon W^{*} \to V^{*}$. Altta: değerlendirme dönüşümleri vurgu renginde olan $T'' \colon V^{**} \to W^{**}$. Program iki elemanlı cisim üzerinde, $V = K^2$ ve $W = K^3$ ile çalışır. $T \mapsto T'$ eşlemesinin $64$ tane $V \to W$ doğrusal dönüşümü ile $64$ tane $W^{*} \to V^{*}$ doğrusal dönüşümü arasında birebir örten olduğunu ve her biri için $T'' \circ E_V = E_W \circ T$ olduğunu kontrol eder.
:::

## Sonlu kümeler ve Boole cebirleri

Bir Boole cebiri, $\wedge$ ve $\vee$ işlemleri, bir $b \mapsto b'$ tümleyeni ve $0$ ile $1$ elemanlarıyla donatılmış bir $B$ kümesidir. $\wedge$ ve $\vee$ işlemleri birleşmeli ve değişmelidir, birbirleri üzerine dağılır ve $b \vee 0 = b \wedge 1 = b$, $b \vee b' = 1$ ve $b \wedge b' = 0$ sağlanır. $\cap$, $\cup$, tümleyen, $\varnothing$ ve $X$ ile birlikte $\mathcal{P}(X)$ kuvvet kümesi ana örnektir. Bir kümenin alt kümelerinin yalnızca bu işlemleri kullanan bütün yasaları aksiyomlardan çıkar. $b \le c$ sırası $b \wedge c = b$ demektir. Boole cebirlerinin bir homomorfizması $\wedge$, $\vee$, tümleyeni, $0$'ı ve $1$'i korur. Sonlu Boole cebirlerinin ve homomorfizmalarının kategorisi $\mathsf{FinBool}$ olsun.

Bir $f \colon X \to Y$ dönüşümü, $f^{-1} \colon \mathcal{P}(Y) \to \mathcal{P}(X)$ ters görüntüsünü verir ve $f^{-1}$ kesişimleri, birleşimleri ve tümleyenleri korur. Bu, Bölüm 2'deki kontravaryant kuvvet kümesi funktörüdür, şimdi değerleri $\mathsf{FinBool}$ içindedir.

::: theorem thm:eqv-boolean (Sonlu kümeler ve sonlu Boole cebirleri) {lean="none: this library has the functor, but not the proof that it is an equivalence"}
$\mathcal{P} \colon \mathsf{FinSet} \to \mathsf{FinBool}$, $X \mapsto \mathcal{P}(X)$, $f \mapsto f^{-1}$ kontravaryant funktörü bir dual denkliktir. Yani $\mathsf{FinSet}^{\mathrm{op}} \simeq \mathsf{FinBool}$.
:::

::: proof
*Tam ve sadık.* $X$ ve $Y$ sonlu kümeler, $h \colon \mathcal{P}(X) \to \mathcal{P}(Y)$ bir homomorfizma olsun. $x \ne x_1$ için $\{x\} \cap \{x_1\} = \varnothing$ ve $h(\varnothing) = \varnothing$ olduğundan, $x \in X$ için $h(\{x\})$ kümeleri ikişer ikişer ayrıktır. $X$, noktalarının sonlu birleşimi olduğundan bunların birleşimi $h(X) = Y$'dir. Demek ki her $y \in Y$ tek bir $h(\{x\})$ kümesinde bulunur ve $f(y) = x$ alırız. O zaman $h(S)$, $x \in S$ için $h(\{x\})$ kümelerinin birleşimidir, bu da $\{y : f(y) \in S\} = f^{-1}(S)$'dir. Yani $h = f^{-1}$. $f^{-1}(\{x\}) = h(\{x\})$ olduğundan $f$ dönüşümü $h$ tarafından belirlenir. Dolayısıyla $f \mapsto f^{-1}$, $Y \to X$ dönüşümlerinden $\mathcal{P}(X) \to \mathcal{P}(Y)$ homomorfizmalarına birebir örten bir fonksiyondur.

*Her sonlu Boole cebiri bir kuvvet kümesidir.* $B$ sonlu olsun. Bir atom, $B \setminus \{0\}$ kümesinin minimal bir elemanıdır. $A$ atomların kümesi ve $h(b) = \{a \in A : a \le b\}$ olsun. Bir $a$ atomu ve herhangi bir $b$ için $a \wedge b \le a$ olduğundan $a \wedge b$ elemanı $0$ ya da $a$'dır. $a \wedge b = 0$ ise $a = a \wedge (b \vee b') = a \wedge b'$ olur. Yani $a$, $b$'nin ya da $b'$'nin altındadır ve $b \wedge b' = 0$ olduğundan ikisinin birden altında değildir. Dolayısıyla $h(b') = A \setminus h(b)$. Ayrıca ancak ve ancak $a \le b$ ve $a \le c$ ise $a \le b \wedge c$ olur, bu yüzden $h(b \wedge c) = h(b) \cap h(c)$. De Morgan yasasıyla $h$, $\vee$'yu da korur ve $h(0) = \varnothing$, $h(1) = A$'dır. Böylece $h$, $B \to \mathcal{P}(A)$ homomorfizmasıdır.

$B$ sonlu olduğundan, $b \ne 0$ olan her elemanın altında bir atom vardır. $b \ne c$ ise $b \wedge c' \ne 0$ ya da $c \wedge b' \ne 0$ olur, yoksa $b \le c \le b$ olurdu. $b \wedge c'$'nin altındaki bir atom $h(b)$ içindedir ve $h(c)$ içinde değildir, bu yüzden $h$ birebirdir. $S \subseteq A$ için $s$, $S$'nin birleşimi (join) olsun. $a \wedge t$ elemanı $0$'dır ya da hem $a$'ya hem $t$'ye eşittir, bu yüzden $S$ içinde olmayan bir $a$ atomu her $t \in S$ ile $0$'da kesişir. Dağılma özelliğiyle $a \wedge s = 0$ olur ve $h(s) = S$'dir. Böylece $h$, $B \cong \mathcal{P}(A)$ izomorfizmasıdır ve $\mathcal{P}$ her nesneye izomorfizma farkıyla ulaşır.
:::

Demek ki sonlu bir Boole cebirinin $2^n$ elemanı vardır ve bir $\mathcal{P}(X) \to \mathcal{P}(Y)$ homomorfizması tek bir $Y \to X$ dönüşümünün ters görüntüsüdür. Bunlardan $|X|^{|Y|}$ tane vardır. @fig:eqv-boolean bir tanesini gösterir.

::: figure fig:eqv-boolean {fig=f6-eqv-boolean width=0.85}
$f(1) = f(2) = a$ ve $f(3) = b$ olan $f \colon \{1, 2, 3\} \to \{a, b\}$ dönüşümünün ters görüntüsü. Solda: kare olarak $\mathcal{P}(\{a, b\})$ Boole cebiri. Sağda: küp olarak $\mathcal{P}(\{1, 2, 3\})$. Vurgu renkli oklar $\{a\}$'yı $\{1, 2\}$'ye ve $\{b\}$'yi $\{3\}$'e gönderir. Program $f^{-1}$'in bir homomorfizma olduğunu kontrol eder ve $\mathcal{P}(\{a, b\})$'den $\mathcal{P}(\{1, 2, 3\})$'e giden bütün homomorfizmaları sayar: her $\{1, 2, 3\} \to \{a, b\}$ dönüşümü için bir tane olmak üzere $2^3 = 8$ tanedir.
:::

Alt kümeler bit maskeleri olarak yazılırsa ters görüntü kısa bir döngüdür. $S$ maskesinin $f(i)$ biti 1 ise, $f^{-1}(S)$ maskesinin $i$ biti 1 olur.

::: algorithm alg:eqv-boolean (Bit maskelerinde ters görüntü)
1. $\{0, \dots, n - 1\}$ kümesinin her $S$ alt kümesi için, $0$'dan $2^n - 1$'e kadar bir maske olarak
2. | $0$'dan $m - 1$'e kadar her $i$ için
3. | | $f(i) \in S$ ise $i$'yi $f^{-1}(S)$ içine koyun
:::

::: lean alg:eqv-boolean
:::

```go file=examples/F6/equiv/equiv.go region=boolean
out := make([]int, 1<<n)
for S := range out {
    for i, v := range f {
        if S&(1<<v) != 0 {
            out[S] |= 1 << i // i is in f^{-1}(S) when f(i) is in S
        }
    }
}
```

`TestInverseImageIsABooleanMap` testi, üç noktadan ikiye giden $f = (0, 0, 1)$ dönüşümünü alır. Tablonun tümleyenleri, birleşimleri ve kesişimleri koruduğunu, $\varnothing$'yi $\varnothing$'ye ve bütün kümeyi bütün kümeye gönderdiğini kontrol eder.

## Sonlu değişmeli gruplar

Sonlu bir değişmeli $A$ grubu için karakter grubu, @exr:fnt-character-dual içindeki gibi $\widehat{A} = \operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$ grubudur.

::: proposition prop:eqv-finite-abelian (Sonlu değişmeli gruplar kendilerine dualdir) {lean="none: Mathlib gives the double dual bijection for one finite abelian group but has no category of finite abelian groups, no dual functor and no natural double dual isomorphism, and building these is long"}
$A \mapsto \widehat{A}$ kontravaryant funktörü, sonlu değişmeli grupların kategorisinin kendisiyle dual denkliğidir.
:::

::: proof
@exr:fnt-character-dual gereğince $A \mapsto \widehat{A}$, sonlu değişmeli gruplardan kendilerine giden bir kontravaryant funktördür ve $A \to \widehat{\widehat{A}}$ dönüşümleri, birim funktörden bileşkeye bir doğal izomorfizma oluşturur. Bu, $K$ yerine $\mathbb{Q}/\mathbb{Z}$ konarak @thm:eqv-dual-vect teoreminin ispatıdır.
:::

Uzaylarda olduğu gibi, her sonlu değişmeli grup için değişmez çarpanları aracılığıyla $A \cong \widehat{A}$ olur ama böyle bir izomorfizmanın hiçbiri doğal değildir (@exr:fnt-character-dual).

## Üç ünlü dualite

Bu kısmın dualitelerinin büyük sürümleri vardır ve her biri kendi alanının ana teoremidir. Burada yalnızca adları anılır ve ispatlanmazlar.

1. *Stone.* Her Boole cebiri, hem kapalı hem açık kümelerden oluşan bir tabanı olan kompakt bir Hausdorff uzayının hem kapalı hem açık alt kümelerinin cebirine izomorftur. Boole cebirleri bu uzaylara dual denktir [@stone1936; @stone1937]. Sonlu bir Boole cebiri için uzay, atomlarının sonlu ayrık uzayıdır; bu da @thm:eqv-boolean teoremidir.
2. *Gelfand.* Birimli değişmeli $C^{*}$-cebirleri, $X \mapsto C(X, \mathbb{C})$ ile kompakt Hausdorff uzaylarına dual denktir.
3. *Pontryagin.* Yerel kompakt değişmeli gruplar, değerleri çember içinde olan karakterler aracılığıyla kendilerine dual denktir. Sonlu bir grup için bunlar @prop:eqv-finite-abelian içindeki karakterlerdir, çünkü $\mathbb{R}/\mathbb{Z}$ çemberinin sonlu mertebeli elemanları $\mathbb{Q}/\mathbb{Z}$'yi oluşturur ve sonlu bir grubun karakteri değerlerini bunların arasından alır.

Her durumda bir uzay, üzerindeki fonksiyonların bir cebiriyle betimlenir; uzayların bir dönüşümü ise onun doğurduğu ve öbür yöne giden cebir dönüşümüyle betimlenir.

::: check chk:eqv-duality
1. @thm:eqv-dual-vect dualitesinde birebir bir doğrusal dönüşüm neye dönüşür? Sıfır uzayı neye dönüşür?
2. $\mathcal{P}(\{1, 2\})$'den $\mathcal{P}(\{1, 2, 3\})$'e kaç Boole cebiri homomorfizması vardır? $\mathcal{P}(\{1, 2, 3\})$'den $\mathcal{P}(\{1, 2\})$'ye kaç tane vardır?
3. $2$ elemanlı Boole cebirine hangi sonlu küme karşılık gelir? $1$ elemanlı olana hangisi karşılık gelir?
:::
