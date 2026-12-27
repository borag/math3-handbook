---
title: "Herhangi bir cisim üzerindeki mutlak değerler"
source: content/T5-local-fields/01-absolute-values/02-labs-definition.md
source_hash: "ff1e3cab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerlemeli cisimler

@def:padl-absolute-value tanımındaki mutlak değerleri kullanıyoruz: $\lvert x \rvert \geq 0$ yalnızca $x = 0$ için $0$'dır, büyüklükler çarpılır ve $\lvert x + y \rvert \leq \lvert x \rvert + \lvert y \rvert$'dir. Üstelik $\lvert x + y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$ ise mutlak değer Arşimetçi değildir. *Aşikâr* mutlak değer için bütün $x \neq 0$'larda $\lvert x \rvert = 1$'dir. Ona izin verilir.

::: definition def:labs-valued-field (Değerlemeli cisim)
Üzerindeki bir $\lvert x \rvert$ mutlak değeriyle birlikte bir $K$ cismine **değerlemeli cisim** (valued field) denir. Mutlak değerinin ilgili özelliği varsa ona Arşimetçi olmayan, Arşimetçi, aşikâr ya da tam denir. Burada *tam*, $K$'nin $\lvert x - y \rvert$ uzaklığı için tam olduğu anlamına gelir.
:::

::: lean def:labs-valued-field
:::

Bir değerlemeli cismin bir alt cismi, aynı mutlak değerle bir değerlemeli cisimdir. Tersine, $\sigma \colon F \to K$ bir cisim homomorfizması olsun. O zaman $\lvert \sigma(x) \rvert$, $F$ üzerinde bir mutlak değerdir, çünkü $\sigma$ birebirdir.

::: example ex:labs-first-list (Bazı değerlemeli cisimler)
- $\lvert x \rvert_\infty$ ile ya da $\lvert x \rvert_p$ ile $\mathbb{Q}$ tam değildir. Tamlamaları $\mathbb{R}$ ve $\mathbb{Q}_p$'dir.
- $\mathbb{Q}(\sqrt 2)$'nin $\mathbb{R}$'nin içine, $\sqrt 2 \mapsto \sqrt 2$ ve $\sqrt 2 \mapsto -\sqrt 2$ ile verilen iki gömmesi vardır. Bunlar iki mutlak değer verir. $1 + \sqrt 2$ sayısının büyüklüğü birincisi için $2.41\dots$, ikincisi için $0.41\dots$'dir.
- Bir $k$ cismi için $k((t))$ cismi, $m \in \mathbb{Z}$ ve $a_n \in k$ olmak üzere $f = \sum_{n \geq m} a_nt^n$ Laurent serilerinden oluşur. $f \neq 0$ için $\operatorname{ord}_0(f)$, $a_n \neq 0$ olan en küçük $n$ olsun. O zaman sabit tutulan bir $c > 1$ ile $\lvert f \rvert = c^{-\operatorname{ord}_0(f)}$, Arşimetçi olmayan bir mutlak değerdir. Cisim tamdır: bir Cauchy dizisinde her katsayı belli bir yerden sonra değişmez.
- $e = 2.718\dots$ olsun; bu sayı aşkındır. $t \mapsto e$ ile verilen $\mathbb{Q}(t) \to \mathbb{R}$ dönüşümü bir gömmedir ve $\lvert f(e) \rvert_\infty$, $\mathbb{Q}(t)$ üzerinde Arşimetçi bir mutlak değerdir. Her aşkın gerçek sayı bir tane verir.
:::

$\mathbb{Q}_p$ ve $\mathbb{F}_q((t))$ cisimleri bütün kitapta geri gelecektir. Karakteristik, mutlak değerler hakkında zaten bir şey belirler.

::: proposition prop:labs-characteristic-p (Mutlak değerler ve karakteristik)
1. Karakteristiği $p > 0$ olan bir cisim üzerindeki hiçbir mutlak değer Arşimetçi değildir.
2. $K$, sonlu bir cismin cebirsel bir genişlemesi olsun. O zaman $K$'nin yalnızca aşikâr mutlak değeri vardır.
3. $K$ Arşimetçi bir değerlemeli cisim olsun. O zaman $K$'nin karakteristiği $0$'dır ve $0 < s \leq 1$ olan ve bütün $x \in \mathbb{Q}$ için $\lvert x \rvert = \lvert x \rvert_\infty^s$ olan tam olarak bir $s$ vardır.
:::

::: proof
1. $n \in \mathbb{Z}$ için $n \cdot 1$ elemanları $\mathbb{F}_p$ cismini oluşturur. Bunların sıfırdan farklı olanı $n^{p - 1} = 1$ eşitliğini sağlar, dolayısıyla $\lvert n \rvert^{p - 1} = 1$ ve $\lvert n \rvert = 1$ olur. Demek ki bütün $n$ tam sayıları için $\lvert n \rvert \leq 1$'dir ve @prop:padl-nonarchimedean testini kullanırız.

2. $x \in K$ sıfırdan farklı olsun. Sonlu bir cisim üzerinde cebirseldir, dolayısıyla bir $q$ için $q$ elemanlı sonlu bir cismin içindedir. O zaman $x^{q - 1} = 1$ ve, $\lvert x \rvert$ pozitif bir gerçek sayı olduğundan, $\lvert x \rvert = 1$ olur.

3. 1\. madde gereğince karakteristik $0$'dır, dolayısıyla $\mathbb{Q} \subseteq K$'dir. Tam sayılar üzerindeki test yalnızca $\mathbb{Q}$'yu görür, dolayısıyla $\mathbb{Q}$'ya kısıtlama da Arşimetçidir ve özel olarak aşikâr değildir. @thm:padl-ostrowski gereğince bu kısıtlama $0 < s \leq 1$ ile $\lvert x \rvert_\infty^s$'dir. $s$ sayısını $\lvert 2 \rvert = 2^s$ belirler.
:::

::: lean prop:labs-characteristic-p
:::

## Yerler

$K$ üzerindeki iki mutlak değer, biri ötekinin bir kuvvetiyse, yani bir $s > 0$ sayısıyla $\lvert x \rvert_1 = \lvert x \rvert_2^s$ ise denktir (@def:padl-place). Bu tanımda hiçbir şey bir sayı cismi gerektirmez.

::: definition def:labs-place (Yer)
$K$ üzerindeki aşikâr olmayan denk mutlak değerlerin bir sınıfına $K$'nin bir yeri, yani bir **cismin yeri** (place of a field) denir. Bir $v$ yeri için, sınıftaki bir mutlak değeri $\lvert x \rvert_v$ ile yazarız. Sonsuz sayıdaki seçimden hangisinin alındığı önemliyse metin hangisini aldığını söyler.
:::

::: lean def:labs-place
:::

Bir sayı cismi için bunlar [[place-of-number-field|sayı cisminin yerleridir]]. Aşikâr mutlak değerin sınıfının yalnız bir üyesi vardır ve bu sınıf bir yer değildir. Tam sayılar üzerindeki test $\lvert x \rvert$ için ve $\lvert x \rvert^s$ için aynı cevabı verir, dolayısıyla bir yerin Arşimetçi olduğunu ya da olmadığını söylemek anlamlıdır.

Yer, “yakın” sözcüğünün ne demek olduğunu söylemenin bir yoludur. @prop:padl-equivalent gereğince aşikâr olmayan iki mutlak değer ancak ve ancak aynı diziler $0$'a yakınsıyorsa aynı yere aittir. O zaman açık kümeleri de aynıdır, çünkü biri için açık olan bir yuvar, öteki için başka bir yarıçapla bir açık yuvardır.

::: pitfall pit:labs-powers (Hangi kuvvetlere izin verilir)
$\lvert x \rvert$ bir mutlak değerse $0 < s \leq 1$ için $\lvert x \rvert^s$ de bir mutlak değerdir. $s > 1$ için bu yalnızca Arşimetçi olmayan durumda güvence altındadır. Demek ki Arşimetçi olmayan bir yerin sınıfı bütün kuvvetleri içerir. Arşimetçi bir yerin sınıfında üslerin bir en büyük değeri vardır. $\mathbb{Q}$ için bu en büyük üs alışılmış mutlak değere aittir.
:::

Bir cismin kaç yeri olabilir? Sonlu bir cismin hiç yeri yoktur, onun cebirsel bir genişlemesinin de yoktur. $\mathbb{Q}$ cisminin sayılabilir sayıda yeri vardır. $\mathbb{Q}(t)$ için sayılamaz sayıda yer vardır. Farklı iki $a$ ve $b$ aşkın gerçek sayısı, denk olmayan $\lvert f(a) \rvert_\infty$ ve $\lvert f(b) \rvert_\infty$ mutlak değerlerini verir. Birincinin ikincinin $s$-inci kuvveti olduğunu varsayın. $f = 2$ sabiti $s = 1$ olduğunu gösterir ve o zaman bütün $q \in \mathbb{Q}$ için $\lvert a - q \rvert_\infty = \lvert b - q \rvert_\infty$ olur. $a$'ya yakın $q$ için bu olanaksızdır.

::: check chk:labs-definition
1. $\mathbb{F}_2(t)$ üzerinde aşikâr olmayan bir mutlak değer verin. @prop:labs-characteristic-p önermesinin 2. maddesi bunu neden yasaklamaz?
2. Bir $K$ cismi üzerindeki bir mutlak değer için $\lvert 2 \rvert = \frac32$'dir. Arşimetçi midir? $\lvert 3 \rvert$ nedir?
3. $K$ üzerindeki bir mutlak değer için $\lvert 3 \rvert = \frac12$'dir. $\lvert 2 \rvert$, $\lvert 6 \rvert$ ve $\lvert \frac{5}{9} \rvert$ değerlerini bulun.
:::
