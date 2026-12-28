---
title: Teoriler
source: content/F2-logic/09-definability-theories/02-dfn-theories.md
source_hash: "904e02b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6'da teori, herhangi bir cümle kümesiydi (@def:fnd-consistent-theory). İki farklı küme aynı modellere sahip olabilir ve o zaman aynı şeyi söyler. Bu kısım, teori kavramını seçilen aksiyomlardan bağımsız hâle getirir ve bir teorinin her cümleye ne zaman karar verdiğini sorar.

## Çıkarım altında kapalı teoriler

$\mathcal{L}$ dilinin bir $\Sigma$ cümle kümesi için $\operatorname{Cn}(\Sigma)$, $\mathcal{L}$'nin $\Sigma \models \sigma$ olan $\sigma$ cümlelerinin kümesi olsun. $\operatorname{Mod}(\Sigma)$ ise $\Sigma$'nın modellerinin sınıfı olsun. Sağlamlık ve tamlık sayesinde, ancak ve ancak $\Sigma \vdash \sigma$ ise $\Sigma \models \sigma$ olur (@thm:henk-completeness). Yani $\operatorname{Cn}(\Sigma)$, aynı zamanda $\Sigma$'nın türettiği cümlelerin kümesidir.

::: definition def:dfn-theory (Çıkarım altında kapalı teori)
Bir $T$ teorisi, $T \models \sigma$ olan her $\sigma$ cümlesi $T$ içinde yer aldığında, yani $\operatorname{Cn}(T) = T$ olduğunda **çıkarım altında kapalı teori** (deductively closed theory) olarak adlandırılır. Bir $\Sigma$ kümesi, $\operatorname{Cn}(\Sigma) = \operatorname{Cn}(T)$ olduğunda $T$ teorisi için bir *aksiyom* kümesidir.
:::

Her $\Sigma$ için $\operatorname{Cn}(\Sigma)$ kümesi çıkarım altında kapalıdır. $\Sigma$'nın bir modeli $\operatorname{Cn}(\Sigma)$'nın her cümlesini sağlar. Bu yüzden $\Sigma$ ve $\operatorname{Cn}(\Sigma)$ aynı modellere, dolayısıyla aynı sonuçlara sahiptir. Bir teorinin iki aksiyom kümesi aynı modellere sahiptir. Yani çıkarım altında kapalı bir teori, model sınıfıyla belirlenir. Ters yöndeki soru ise hangi yapı sınıflarının bu yolla ortaya çıktığıdır.

::: definition def:dfn-axiomatizable (Aksiyomlaştırılabilir sınıf)
$\mathcal{L}$-yapılarının bir $\mathcal{K}$ sınıfı, bir $\Sigma$ cümle kümesi için $\mathcal{K} = \operatorname{Mod}(\Sigma)$ olduğunda **aksiyomlaştırılabilir sınıf** (axiomatizable class) olarak adlandırılır. Sonlu bir $\Sigma$ yeterliyse sınıf *sonlu aksiyomlaştırılabilir*dir.
:::

Sonlu bir aksiyom kümesi, elemanlarının tümel evetlemesiyle, yani tek bir cümleyle değiştirilebilir. Doğrusal sıralamalar, $\{<\}$ dilinde şu üç cümleyle sonlu aksiyomlaştırılabilir:
$$
\forall x \, \neg (x < x) , \qquad \forall x \, \forall y \, \forall z \, ((x < y \wedge y < z) \to x < z) , \qquad \forall x \, \forall y \, (x < y \vee (x = y \vee y < x)) .
$$
Cisimler, Bölüm 8'deki $F$ kümesiyle sonlu aksiyomlaştırılabilir. Karakteristiği $0$ olan cisimler $\operatorname{Mod}(F \cup \{\neg \chi_n : n \geq 1\})$ sınıfını oluşturur. Bu sınıf aksiyomlaştırılabilirdir ama sonlu aksiyomlaştırılabilir değildir (@exr:lsk-char-zero). Sonlu yapılar sınıfı aksiyomlaştırılabilir değildir (@prop:lsk-finite-not-axiomatizable).

Derecesi en az $1$ olan ve katsayıları $K$ içinde bulunan her polinomun $K$ içinde bir kökü varsa, $K$ cismine *cebirsel olarak kapalı* denir. Her $n \geq 1$ için bu tek bir cümledir:
$$
\alpha_n = \forall y_0 \, \cdots \, \forall y_{n - 1} \, \exists x \, (x^n + y_{n - 1} \cdot x^{n - 1} + \cdots + y_1 \cdot x + y_0 = 0) ,
$$
Burada $x^k$, $k$ tane $x$ çarpanının çarpımının kısaltmasıdır. Baş katsayıya bölebileceğimiz için monik bir polinom yeterlidir. $\mathrm{ACF}$, cebirsel olarak kapalı cisimlerin teorisi olan $\operatorname{Cn}(F \cup \{\alpha_n : n \geq 1\})$ olsun. Bir $p$ asalı için $\mathrm{ACF}_p = \operatorname{Cn}(\mathrm{ACF} \cup \{\chi_p\})$ ve $\mathrm{ACF}_0 = \operatorname{Cn}(\mathrm{ACF} \cup \{\neg \chi_n : n \geq 1\})$ olsun. Cebirin temel teoremi gereğince $\mathbb{C}$ cismi $\mathrm{ACF}_0$ için bir modeldir.

## Bir yapının teorisi

::: definition def:dfn-theory-of-structure (Bir yapının teorisi)
Bir $\mathfrak{A}$ yapısı için, $\mathfrak{A} \models \sigma$ olan bütün $\mathcal{L}$ cümlelerinin $\operatorname{Th}(\mathfrak{A})$ kümesine $\mathfrak{A}$ **yapının teorisi** (theory of a structure) denir. Yapıların bir $\mathcal{K}$ sınıfı için $\operatorname{Th}(\mathcal{K})$, $\mathcal{K}$'nin her üyesinde doğru olan cümlelerin kümesidir.
:::

::: lean def:dfn-theory-of-structure
:::

Bölüm 8 $\operatorname{Th}(\mathfrak{A})$'yı zaten kullanmıştı. Bu küme çıkarım altında kapalıdır: $\operatorname{Th}(\mathfrak{A}) \models \sigma$ ise $\operatorname{Th}(\mathfrak{A})$'nın bir modeli olan $\mathfrak{A}$, $\sigma$'yı sağlar. Dolayısıyla $\sigma \in \operatorname{Th}(\mathfrak{A})$ olur. Aynı biçimde $\operatorname{Th}(\mathcal{K})$ da çıkarım altında kapalıdır. $\mathcal{K} = \operatorname{Mod}(\Sigma)$ ise $\operatorname{Th}(\mathcal{K}) = \operatorname{Cn}(\Sigma)$ olur.

## Tam teoriler

::: definition def:dfn-complete-theory (Tam teori)
Bir $T$ teorisi, bir modele sahipse ve $\mathcal{L}$ dilinin her $\sigma$ cümlesi için $T \models \sigma$ ya da $T \models \neg \sigma$ ise **tam teori** (complete theory) olarak adlandırılır.
:::

::: lean def:dfn-complete-theory
:::

Tam bir teori, modelleri hakkında bir cümlenin sorabileceği hiçbir soruyu açık bırakmaz. Çıkarım altında kapalı tam bir teori, her $\sigma$ cümlesi için $\sigma$ ve $\neg \sigma$ cümlelerinden tek birini içerir.

::: proposition prop:dfn-th-complete (Bir yapının teorisi tamdır)
Her $\mathfrak{A}$ yapısı için $\operatorname{Th}(\mathfrak{A})$ teorisi tamdır.
:::

::: proof
$\mathfrak{A}$ yapısı $\operatorname{Th}(\mathfrak{A})$ için bir modeldir. @def:fol-satisfaction gereğince her $\sigma$ cümlesi için $\mathfrak{A} \models \sigma$ ya da $\mathfrak{A} \models \neg \sigma$ olur. Yani $\sigma$ ya da $\neg \sigma$ cümlesi $\operatorname{Th}(\mathfrak{A})$ içinde yer alır ve $\operatorname{Th}(\mathfrak{A})$ onu gerektirir.
:::

::: lean prop:dfn-th-complete
:::

::: proposition prop:dfn-complete-iff-equivalent (Tam teoriler ve elemanter denklik)
$T$ bir modele sahip olsun. O zaman $T$, ancak ve ancak herhangi iki modeli elemanter denk ise tamdır. Bu durumda $T$'nin her $\mathfrak{A}$ modeli için $\operatorname{Cn}(T) = \operatorname{Th}(\mathfrak{A})$ olur.
:::

::: proof
$T$ tam olsun ve $\mathfrak{A}$ ile $\mathfrak{B}$, $T$'nin modelleri olsun. Bir $\sigma$ cümlesi için $T \models \sigma$ ise iki yapı da $\sigma$'yı sağlar. $T \models \neg \sigma$ ise hiçbiri sağlamaz. Yani aynı cümleleri sağlarlar ve $\mathfrak{A} \equiv \mathfrak{B}$ olur.

Tersine, $T$'nin herhangi iki modeli elemanter denk olsun ve bir $\mathfrak{A}$ modeli seçelim. $\operatorname{Cn}(T)$'nin her cümlesi $\mathfrak{A}$ içinde geçerlidir, dolayısıyla $\operatorname{Cn}(T) \subseteq \operatorname{Th}(\mathfrak{A})$ olur. $\mathfrak{A} \models \sigma$ olsun. $T$'nin her $\mathfrak{B}$ modeli için $\mathfrak{B} \equiv \mathfrak{A}$ olduğundan $\mathfrak{B} \models \sigma$ olur. Böylece $T \models \sigma$ ve $\operatorname{Th}(\mathfrak{A}) \subseteq \operatorname{Cn}(T)$ olur. Artık $\operatorname{Cn}(T) = \operatorname{Th}(\mathfrak{A})$ ve bu teori @prop:dfn-th-complete gereğince tamdır.
:::

::: lean prop:dfn-complete-iff-equivalent
:::

Doğrusal sıralamaların teorisi tam değildir. En küçük bir eleman olduğunu söyleyen $\exists x \, \forall y \, (x = y \vee x < y)$ cümlesi $(\mathbb{N}, <)$ içinde doğru, $(\mathbb{Z}, <)$ içinde yanlıştır. Cisimlerin teorisi de tam değildir: $\chi_2$, $\mathbb{F}_2$ içinde geçerlidir ve $\mathbb{Q}$ içinde geçerli değildir. @fig:dfn-theory-models bu iki durumu gösteriyor.

::: figure fig:dfn-theory-models {fig=f2-dfn-theory-models width=0.95}
Solda: tam bir $T$ teorisinin modelleri. Bunların izomorf olması gerekmez ama hepsi aynı cümleleri sağlar, bu yüzden elemanter denk yapılardan oluşan tek bir sınıf oluştururlar. Sağda: doğrusal sıralamaların teorisinin modelleri. En küçük bir eleman olduğunu söyleyen $\sigma$ cümlesi onları iki sınıfa ayırır, bu yüzden ne $\sigma$ ne de $\neg \sigma$ aksiyomlardan çıkar.
:::

Tam bir teorinin ikinci bir özelliği daha vardır ve F5 bunu kesinleştirir. Bir program elemanlarını birbiri ardına yazdırıyorsa, bir cümle kümesine *listelenebilir* diyelim. $T$, listelenebilir bir aksiyom kümesine sahip tam bir teori olsun. Her türetim sonlu bir nesne olduğundan, bir program aksiyomlardan yapılan tüm türetimleri listeleyebilir. Verilen bir $\sigma$ için program, $\sigma$ ya da $\neg \sigma$ cümlesinin bir türetimi görünene kadar bekler. $T$'nin tamlığı ve @thm:henk-completeness gereğince bunlardan biri mutlaka görünür. Böylece bir program her $\sigma$ için $T \models \sigma$ olup olmadığına karar verir.

::: remark rem:dfn-complete-decidable (Tam teoriler karar verilebilirdir)
Sayılabilir bir dilde, listelenebilir bir aksiyom kümesine sahip tam bir teori karar verilebilirdir: bir program her cümle için onun bir sonuç olup olmadığına karar verir. F5 bunu sonlu diller için, programların kesin bir tanımıyla ispatlar.
:::

::: check chk:dfn-theories
1. $\mathcal{L} = \{<\}$ olsun. Boş cümle kümesi çıkarım altında kapalı mıdır? $\operatorname{Cn}(\emptyset)$ nedir?
2. $\operatorname{Th}(\mathbb{Z}, <)$ tam mıdır? Doğrusal sıralamaların teorisi tam mıdır?
3. $T \subseteq T'$ olsun; burada $T$ tamdır ve $T'$ bir modele sahiptir. $\operatorname{Cn}(T') = \operatorname{Cn}(T)$ olduğunu gösterin.
:::
