---
title: Vaught sanısı
source: content/F8-model-theory/08-omitting-types/08-omty-vaught.md
source_hash: "6047fe56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buraya kadar $I(T, \aleph_0)$'ın $1$, $3$ ya da $\aleph_0$ olabildiğini ve hiçbir zaman $2$ olmadığını gördük. Bu kısım, tiplerin sayısının $\aleph_0$ ile $2^{\aleph_0}$'ın kesin olarak arasında bir değer almadığını ispatlar. Sonra Morley'nin bir teoremini ve Vaught'un açık bir sorusunu ifade eder.

## Sayılabilir ya da gerçek sayılar kadar çok tip

Teorem, tam olmayan teoriler için de geçerlidir. İspat, bunlara izin veren @lem:omty-binary-tree lemmasını kullanır.

::: theorem thm:omty-number-of-types (Az sayıda ya da gerçek sayılar kadar çok tip)
$\mathcal{L}$ sayılabilir bir dil, $T$, bir modeli olan bir $\mathcal{L}$-cümleleri kümesi ve $n \geq 1$ olsun. O zaman $S_n(T)$ sayılabilirdir ya da $|S_n(T)| = 2^{\aleph_0}$ olur.
:::

::: proof
$\aleph_0$ formül vardır ve bir tip bir formül kümesidir, dolayısıyla $|S_n(T)| \leq 2^{\aleph_0}$ olur. $S_n(T)$'nin sayılamaz olduğunu varsayalım. Sayılamaz bir $[\varphi]$ temel kümesine *geniş* diyelim. $W$, geniş olmayan temel kümelerin birleşimi olsun. Bunlardan sayılabilir çoklukta vardır, dolayısıyla $W$ @thm:crd-union-bound gereğince sayılabilirdir.

$[\varphi]$ geniş olsun. O zaman $[\varphi] \setminus W$ iki $p \neq q$ tipi içerir. $\psi \in p \setminus q$ alın; o zaman $\neg\psi \in q$ olur. $[\varphi \wedge \psi]$ kümesi $p \notin W$'yi içerir, dolayısıyla geniştir ve $[\varphi \wedge \neg\psi] \ni q$ da aynı akıl yürütmeyle geniştir.

$\varphi_\emptyset$, $x_1 = x_1$ formülü olsun; böylece $[\varphi_\emptyset] = S_n(T)$ geniştir. $[\varphi_s]$ genişse $\psi$'yi yukarıdaki gibi alın ve $\varphi_{s0} = \varphi_s \wedge \psi$ ile $\varphi_{s1} = \varphi_s \wedge \neg\psi$ olsun. Her $[\varphi_s]$ geniştir, dolayısıyla boş değildir ve içindeki bir tip $T$'nin en az bir modelinde gerçeklenir, dolayısıyla $T \cup \{\exists x \, \varphi_s\}$'nin bir modeli vardır. @lem:omty-binary-tree lemmasının öbür iki koşulu $\varphi_{s0}$ ve $\varphi_{s1}$'in seçimi gereğince sağlanır. Demek ki $|S_n(T)| = 2^{\aleph_0}$ olur.
:::

“Geniş” sözcüğü yalnızca bu ispatın bir aracıdır. Küçük olmayan bir teori için teorem sayılabilir modellerin sayısını verir.

::: corollary cor:omty-not-small (Küçük değilse gerçek sayılar kadar çok model)
$\mathcal{L}$ sayılabilir bir dil ve $T$, sonsuz modelleri olan tam bir $\mathcal{L}$-teorisi olsun. $T$ küçük değilse $I(T, \aleph_0) = 2^{\aleph_0}$ olur.
:::

::: proof
En az bir $S_n(T)$ sayılamazdır, dolayısıyla @thm:omty-number-of-types gereğince $|S_n(T)| = 2^{\aleph_0}$ olur. $\kappa = I(T, \aleph_0)$ olsun ve $|I| = \kappa$ olmak üzere $i \in I$ için $\mathfrak{M}_i$, her izomorfizma sınıfından bir sayılabilir model olsun.

*Alt sınır.* Her $p \in S_n(T)$, bir $\mathfrak{N}$ modelinde bir $a$ sıralısıyla gerçeklenir ve $T$ tam olduğundan bu model sonsuzdur. @thm:mstr-downward gereğince $a$ sıralısı $\mathfrak{N}$'nin sayılabilir bir elemanter alt yapısının içindedir ve bu alt yapı bir $\mathfrak{M}_i$'ye izomorftur. Demek ki $\mathfrak{M}_i$, $p$'yi gerçekler. Her $\mathfrak{M}_i$ en çok $\aleph_0$ tip gerçekler: $M_i^n$'deki her sıralı için bir tane. @thm:crd-union-bound gereğince $2^{\aleph_0} \leq \kappa \cdot \aleph_0$ olur. $\kappa$ sayılabilir olsaydı $\kappa \cdot \aleph_0 \leq \aleph_0$ olurdu; bu yanlıştır. Demek ki $\kappa$ sonsuzdur, @thm:crd-hessenberg gereğince $\kappa \cdot \aleph_0 = \kappa$ ve $\kappa \geq 2^{\aleph_0}$ olur.

*Üst sınır.* Her sayılabilir sonsuz model, evreni $\mathbb{N}$ olan bir yapıya izomorftur. $k$-li bir bağıntı sembolünün yorumu $\mathbb{N}^k$'nin bir alt kümesidir; $k$-li bir fonksiyon sembolününki ise grafiğidir, yani $\mathbb{N}^{k+1}$'in bir alt kümesidir. Demek ki her sembolün en çok $2^{\aleph_0}$ yorumu vardır. $\mathbb{N}$ üzerinde bir yapı, sayılabilir $\mathcal{L}$ kümesinden bu yorumlara bir fonksiyondur, dolayısıyla @prop:crd-power-laws önermesinin 2. ve 4. maddeleri gereğince bunların sayısı en çok $(2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = 2^{\aleph_0}$'dır. Demek ki $\kappa \leq 2^{\aleph_0}$ olur.
:::

@thm:omty-never-two ile birlikte bu sonuç geriye küçük teorileri bırakır. Onlar için $\mathfrak{M}_{\mathrm{pr}}$ ve $\mathfrak{M}_{\mathrm{sat}}$ vardır ve Kısım 8.5'teki gibi her sayılabilir model bunların arasındadır.

## Morley'nin teoremi ve sanı

Morley, sayılabilir modellerin sayısı $2^{\aleph_0}$ değilse en çok $\aleph_1$ olduğunu ispatladı. Onun teoremini ispatsız ifade ederiz. İspat, bu kitabın geliştirmediği sonsuz mantığı ve betimleyici küme teorisini kullanır.

::: theorem thm:omty-morley-aleph-one (Morley)
$\mathcal{L}$ sayılabilir bir dil ve $T$ tam bir $\mathcal{L}$-teorisi olsun. O zaman $I(T, \aleph_0) \leq \aleph_1$ ya da $I(T, \aleph_0) = 2^{\aleph_0}$ olur [@morley1970].
:::

Sayılabilir bir dildeki her tam $T$ teorisi için $I(T, \aleph_0) \leq \aleph_0$ ya da $I(T, \aleph_0) = 2^{\aleph_0}$ olduğu ifadesine **Vaught sanısı** (Vaught's conjecture) denir. Vaught bu soruyu 1961'de sordu [@vaught1961]. Süreklilik hipotezi geçerliyse $\aleph_1 = 2^{\aleph_0}$ olur ve Morley'nin teoremi ifadeyi verir. Demek ki sorunun yalnızca süreklilik hipotezi geçerli olmadığında bir içeriği vardır.

Shelah, Harrington ve Makkai sanıyı Bölüm 10'un $\omega$-kararlı teorileri için ispatladı [@harringtonmakkaishelah1984]. Bu kitapta Vaught sanısı bir sanı olarak kalır. 2026'nın sonlarında yayımlanan ön baskılar, daha güçlü bir biçiminin yanlış olduğunu ileri sürer. Bu bölümün notları hangi biçim olduğunu söyler ve bu iddiaların durumunu verir.

::: check chk:omty-vaught

1. Sayılabilir bir dilde, $|S_1(T)| = 2^{\aleph_0}$ olan ve tam olmayan bir $T$ cümle kümesi verin.
2. @cor:omty-not-small ispatı $T$'nin tam olduğunu nerede kullanır?
3. @thm:omty-morley-aleph-one neden Vaught'un sorusunu cevaplamaz?
:::
