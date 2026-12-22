---
title: Alıştırmalar
source: content/F7-type-theory/01-untyped-lambda/exercises.md
source_hash: "11e66156"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ulc-free-variables {level=1}
Her terim için ağacını çizin, @fig:ulc-tree içindeki gibi her bağlı bulunuşu kendi $\lambda$'sına bağlayın ve serbest değişkenleriyle boyutunu bulun. Terimlerden hangileri kapalıdır?

1. $\lambda x.x y(\lambda y.y x)$
2. $(\lambda x.x x)(\lambda y.y z)x$
3. $x(\lambda x.\lambda y.x z)y$
4. $\lambda x.\lambda y.y(\lambda z.z x)$
:::

::: exercise exr:ulc-reduce-k {level=1}
$(\lambda x.\lambda y.x)a b$ ve $(\lambda x.\lambda y.y)a b$ terimlerini her seferinde bir β-adımı atarak normal biçime indirgeyin. Sonra $S K K a$ terimini normal sırayla indirgeyin. Burada $S$ ve $K$, @sec:ulc-beta-eta içindeki gibidir. $S K K$ teriminin hangi fonksiyon gibi davrandığını söyleyin.
:::

::: exercise exr:ulc-indices {level=1}
1. $\lambda x.\lambda y.x(\lambda z.z y)$, $\lambda x.(\lambda y.y x)(\lambda z.x z)$ ve $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$ terimlerini de Bruijn indislerine çevirin.
2. $\lambda.\lambda.0\,(\lambda.2\,1\,0)$ ve $(\lambda.0\,0)(\lambda.\lambda.1)$ terimlerini adlı terimlere geri çevirin.
:::

::: exercise exr:ulc-alpha {level=1}
Hangi çiftlerin α-denk olduğuna önce @def:ulc-alpha ile, sonra @def:ulc-de-bruijn içindeki çeviriyle karar verin.

1. $\lambda x.\lambda y.x y(\lambda z.z)$ ve $\lambda y.\lambda x.y x(\lambda x.x)$
2. $\lambda x.\lambda y.x y z$ ve $\lambda z.\lambda y.z y x$
3. $\lambda x.x(\lambda x.x)$ ve $\lambda y.y(\lambda x.y)$
4. $\lambda x.\lambda x.x$ ve $\lambda y.\lambda x.x$
:::

::: exercise exr:ulc-rename {level=2}
Her yerine koymayı @def:ulc-substitution ile hesaplayın ve her $\lambda$ için hangi maddenin uygulandığını söyleyin.

1. $(\lambda y.x y)[x := y z]$
2. $(\lambda x.\lambda y.x y z)[z := x y]$
3. $(\lambda y.y(\lambda x.x y))[x := y]$
:::

::: exercise exr:ulc-develop {level=2}
1. Her $M$ terimi için $M \Rightarrow M^*$ olduğunu ispatlayın.
2. $M = \Omega$, $M = (\lambda x.(\lambda y.y x)z)w$ ve $M = (\lambda x.x x x)(\lambda x.x x x)$ için $M^*$ terimini hesaplayın.
3. $M = (\lambda x.x x)(\lambda y.(\lambda z.z)y)$ olsun. $M^*$ teriminin normal biçimde olmadığını ve $M^{**}$ teriminin $M$'nin normal biçimi olduğunu gösterin.
:::

::: exercise exr:ulc-weak-not-strong {level=2}
1. Zayıf normalleşen olup güçlü normalleşen olmayan kapalı bir terim verin.
2. Güçlü normalleşen bir terimin her alt teriminin güçlü normalleşen olduğunu ispatlayın.
3. 2\. maddenin zayıf normalleşen terimler için geçerli olmadığını gösterin.
4. $M N$ terimi zayıf normalleşen olmayacak biçimde güçlü normalleşen $M$ ve $N$ terimleri verin.
:::

::: exercise exr:ulc-eta {level=2}
@prop:ulc-eta-confluent önermesinin ilk iddiasını ispatlayın: $M \to_\eta N_1$ ve $M \to_\eta N_2$ ise $N_1 = N_2$ olur ya da $N_1 \to_\eta P$ ve $N_2 \to_\eta P$ olacak şekilde bir $P$ vardır. Önce bir η-adımının serbest değişkenler kümesini değiştirmediğini gösterin.
:::

::: exercise exr:ulc-substitution-lemma-fails {level=2}
@thm:ulc-substitution-lemma teoreminin $x \notin \operatorname{FV}(L)$ koşulu olmadan yanlış olduğunu bir örnekle gösterin ve ispatın bu koşulu kullanan durumunu bulun.
:::

::: exercise exr:ulc-twenty {level=2 compute=true}
@sec:ulc-strategies içindeki tablonun 5, 13 ve 19. satırlarını elle, hem normal sırayla hem de uygulamalı sırayla indirgeyin ve tablodaki adım sayılarını kontrol edin. Sonra indirgemelerinizi paketin `ulc` komutuyla kontrol edin. Bu komut normal sıranın izini yazdırır, `-a` bayrağıyla da uygulamalı sıranın izini yazdırır.
:::

::: exercise exr:ulc-lean-shift {level=2 lean=true}
Lean'de indisli ve adlı değişken içermeyen terimleri `var`, `lam` ve `app` kurucularıyla `Tm` adlı bir tümevarımsal tip olarak tanımlayın. @def:ulc-shift içindeki $\mathrm{shift}^1_c$ kaydırmasını da `Tm.shift (c : Nat) : Tm → Tm` fonksiyonu olarak tanımlayın. $M = 0\,(\lambda.0\,1)$ için $\mathrm{shift}^1_0(M) = 1\,(\lambda.0\,2)$ eşitliğini `rfl` ile kontrol edin. Sonra bir terimin boyutunu tanımlayın ve kaydırmanın boyutu değiştirmediğini ispatlayın.
:::

::: lean exr:ulc-lean-shift
:::

::: exercise exr:ulc-substitution-alpha {level=3}
@thm:ulc-substitution-lemma ispatının başındaki iki olguyu ispatlayın.

1. $x \notin \operatorname{FV}(M)$ ise ağaç olarak $M[x := N] = M$ olur.
2. $M =_\alpha M'$ ise $M[x := N] =_\alpha M'[x := N]$ olur.

Ayrıca $x \in \operatorname{FV}(M)$ olduğunda $\operatorname{FV}(M[x := N]) = (\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N)$ olduğunu ispatlayın.
:::

::: exercise exr:ulc-de-bruijn-proof {level=3}
@thm:ulc-de-bruijn teoreminin 2. maddesini ispatlayın. $M$'nin bağlı değişkenlerini $x$'ten ve $N$'nin serbest değişkenlerinden farklı seçin. $M$'nin bağlı değişkenlerinin adlarından oluşan, uzunluğu $k$ olan her $\Gamma$ listesi için şu ifadeyi $M$ üzerinde tümevarımla ispatlayın: $\ulcorner M[x := N] \urcorner_\Gamma = \ulcorner M \urcorner_{x, \Gamma}[k := \ulcorner N \urcorner]$.
:::

::: exercise exr:ulc-triangle-proof {level=3}
@lem:ulc-parallel lemmasının 3. maddesini ispatlayın: $M \Rightarrow M'$ ve $N \Rightarrow N'$ ise $M[x := N] \Rightarrow M'[x := N']$ olur. Önce $M \Rightarrow M'$ olmasının $\operatorname{FV}(M') \subseteq \operatorname{FV}(M)$ olmasını gerektirdiğini gösterin.
:::

::: exercise exr:ulc-church-rosser-proof {level=3}
$M$ ve $N$ terimlerinin ortak bir indirgenmiş terimi olduğunda $M \downarrow N$ yazın. $\downarrow$ bağıntısının bir denklik bağıntısı olduğunu ve $\to_\beta$ bağıntısını içerdiğini ispatlayın. Buradan @prop:ulc-unique-normal-form önermesinin 1. maddesini çıkarın. Sonra $M =_\beta N$ ve $N$ normal biçimde ise $M \twoheadrightarrow_\beta N$ olduğunu ispatlayın.
:::

::: exercise exr:ulc-nu {level=3}
1. Her düğümün sonlu sayıda çocuğu olan ve kökten başlayan sonsuz yolu bulunmayan bir ağaç sonludur. Bunu ispatlayın.
2. Her $M \in \mathrm{SN}$ için $\nu(M)$ değerinin var olduğunu ve $M \to_\beta N$ olduğunda $\nu(M) > \nu(N)$ olduğunu çıkarın.
3. @fig:ulc-opening içindeki resimden $\nu((\lambda x.x x)((\lambda y.y)z)) = 3$ olduğunu gösterin.
:::

::: exercise exr:ulc-church1941 {level=4 source=church1941}
λI-hesabında $\lambda x.M$ yalnızca $x \in \operatorname{FV}(M)$ olduğunda bir terimdir. Church'ün 1930'lardaki hesabında bu kısıtlama vardı ve kitabı λI-hesabını tam hesabın yanında ele alır [@church1941].

1. $K$'nin bir λI-terimi olmadığını, $I$ ve $\Omega$'nın λI-terimi olduğunu ve $(\lambda x.y)\,\Omega$ teriminin λI-terimi olmadığını gösterin.
2. Bir β-adımının bir λI-terimini bir λI-terimine götürdüğünü ve serbest değişkenler kümesini değiştirmediğini gösterin.
3. λI-hesabında bir β-adımının adımı olan bir alt terimi hiçbir zaman silmediğini gösterin: $(\lambda x.M) N$ bir λI-terimiyse ve $N$'nin sonsuz bir indirgemesi varsa, $M[x := N]$ teriminin de sonsuz bir indirgemesi vardır.
4. @prop:ulc-omega önermesinin 2. maddesindeki terim ile @sec:ulc-strategies içindeki tablonun 6. satırındaki terim zayıf normalleşendir ama güçlü normalleşen değildir. 3. maddeyi kullanarak bunların her birinin neden λI-hesabında izin verilmeyen bir $\lambda$ gerektirdiğini açıklayın.
:::

::: exercise exr:ulc-takahashi {level=4 source=takahashi1995}
Takahashi'nin yöntemi başka kural sistemleri için de işler. Kombinatorik mantığın terimleri, değişkenlerden ve $\mathsf{K}$ ile $\mathsf{S}$ sabitlerinden uygulamayla kurulur. Adımlar, bir terimin herhangi bir yerinde $\mathsf{K} P Q \to P$ ve $\mathsf{S} P Q R \to P R(Q R)$ biçimindedir. Bu terimler için paralel indirgemeyi ve tam açılımı tanımlayın, üçgen özelliğini ispatlayın ve adımların konfluent olduğunu çıkarın.
:::
