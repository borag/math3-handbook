---
title: Zayıf biçimler ve seçimin bedeli
source: content/F3-set-theory/07-axiom-of-choice/06-cho-weak-forms.md
source_hash: "df487619"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analizdeki birçok ispat, her doğal sayı için bir tane olmak üzere sayılabilir çoklukta seçim yapar. Bu ispatların tam seçim aksiyomuna ihtiyacı yoktur. Bu kısım iki zayıf aksiyomu adlandırır, her birinin neyi ispatladığını söyler ve seçimin bağımsızlığı hakkındaki olguları verir.

::: definition def:cho-countable-choice (Sayılabilir seçim)
Boş olmayan kümelerden oluşan her sayılabilir kümenin bir seçim fonksiyonu olduğunu söyleyen aksiyoma **sayılabilir seçim** (countable choice) aksiyomu denir ve $\mathsf{CC}$ ile gösterilir.
:::

::: lean def:cho-countable-choice
:::

::: definition def:cho-dependent-choice (Bağımlı seçim)
Şunu söyleyen aksiyoma **bağımlı seçim** (dependent choice) aksiyomu denir ve $\mathsf{DC}$ ile gösterilir: $R$, boş olmayan bir $A$ kümesi üzerinde bir bağıntı olsun ve her $x \in A$ için $x \mathrel{R} y$ olacak şekilde bir $y \in A$ bulunsun. O zaman $A$ içinde, her $n$ için $x_n \mathrel{R} x_{n+1}$ olan bir $(x_n)_{n \in \omega}$ dizisi vardır.
:::

::: lean def:cho-dependent-choice
:::

Bağımlı seçimde her seçim, $R$ boyunca yürümek gibi, bir öncekine bağlı olabilir. Seçim aksiyomu $\mathsf{DC}$'yi gerektirir: $A$'nın boş olmayan alt kümeleri için bir $g$ seçim fonksiyonu alın ve $\omega$ üzerinde özyinelemeyle $x_0 = g(A)$ ve $x_{n+1} = g(\{y : x_n \mathrel{R} y\})$ tanımlayın. $\mathsf{DC}$ de $\mathsf{CC}$'yi gerektirir (@exr:cho-dc-cc). @fig:cho-weak-forms üç aksiyomu ve her birinin ispatladığı bir önermeyi gösteriyor.

::: figure fig:cho-weak-forms {fig=f3-cho-weak-forms width=0.8}
Seçim aksiyomu bağımlı seçimi, bağımlı seçim de sayılabilir seçimi gerektirir. Her aksiyomun yanında onun ispatladığı bir önerme vardır: tam aksiyom iyi sıralamaları, Zorn lemmasını ve tabanları verir; bağımlı seçim iyi temellilik için dizilerle yapılan testi verir; sayılabilir seçim sayılabilir birleşimleri verir.
:::

## Sayılabilir birleşimler

F1, Bölüm 10, sayılabilir kümelerin sayılabilir bir birleşiminin sayılabilir olduğunu ispatladı (@prop:card-countable-union). İspat her küme için bir numaralandırma seçer, bu yüzden sayılabilir çoklukta seçim yapar.

::: proposition prop:cho-countable-union (Sayılabilir seçimle sayılabilir birleşimler)
$\mathsf{CC}$'yi varsayın. $(A_n)_{n \in \omega}$ sayılabilir kümeler olsun. O zaman $\bigcup_n A_n$ sayılabilirdir.
:::

::: proof
Boş kümeleri atabiliriz. Her $n$ için, $\omega$'dan $A_n$ üzerine örten fonksiyonların $E_n$ kümesi boş değildir, çünkü $A_n$ sayılabilirdir ve boş değildir. $\mathsf{CC}$ gereğince bir seçim fonksiyonu vardır ve bu fonksiyon her $n$ için bir $f_n \in E_n$ örten fonksiyonu verir. $(n, k) \mapsto f_n(k)$ dönüşümü, $\omega \times \omega$'dan birleşim üzerine bir örten fonksiyondur. Cantor'un eşleme fonksiyonunun tersiyle (@alg:crd-cantor-pairing) bileşkesi alınırsa, $\omega$'dan birleşim üzerine bir $s$ örten fonksiyonu elde edilir. O zaman $x \mapsto \min s^{-1}[\{x\}]$, başka hiçbir seçim gerekmeden birleşimden $\omega$'ya birebir bir fonksiyondur.
:::

::: lean prop:cho-countable-union
:::

@fig:cho-countable-union ispatın ızgarasını gösteriyor. Sayılabilir çoklukta $f_n$ numaralandırması, sayılabilir çoklukta seçimdir. Onlar olmadan ZF bu ispatı yapamaz: Bölüm 6, ZF tutarlıysa ZF'nin bu önermeyi ispatlamadığını belirtmişti [@jech2003].

::: figure fig:cho-countable-union {fig=f3-cho-countable-union width=0.6}
@prop:cho-countable-union önermesinin ispatı. $n$. satır, sayılabilir seçimin seçtiği $f_n$ numaralandırmasıyla $A_n$ kümesini sıralar. Yol, birleşimi Cantor'un eşleme fonksiyonunun sırasıyla köşegen köşegen sıralar.
:::

## Azalan diziler

Bölüm 4, iyi temelli bir bağıntının sonsuz azalan bir dizisi olmadığını ispatladı ve karşıtının bir seçim ilkesine ihtiyaç duyduğunu söyledi (@def:tfr-well-founded, @exr:tfr-descending). Bu ilke bağımlı seçimdir.

::: proposition prop:cho-descending (İyi temelli bağıntılar ve azalan diziler)
$\mathsf{DC}$'yi varsayın. Bir $A$ kümesi üzerindeki bir $R$ bağıntısı, ancak ve ancak $A$ içinde her $n$ için $x_{n+1} \mathrel{R} x_n$ olan bir $(x_n)$ dizisi yoksa iyi temellidir.
:::

::: proof
$R$ iyi temelliyse, böyle bir dizinin terimlerinden oluşan kümenin minimal elemanı olmazdı, bu yüzden böyle bir dizi yoktur. Tersine, $R$ iyi temelli olmasın. O zaman boş olmayan bir $S \subseteq A$ kümesinin minimal elemanı yoktur: her $x \in S$ için $y \mathrel{R} x$ olan bir $y \in S$ vardır. $\mathsf{DC}$'yi $S$ ve “$x \mathrel{R'} y$ ancak ve ancak $y \mathrel{R} x$” bağıntısına uygulayın. Bu, her $n$ için $x_{n+1} \mathrel{R} x_n$ olan bir dizi verir.
:::

::: lean prop:cho-descending
:::

## Seçimin bağımsızlığı

Seçim aksiyomu ZF'nin bir teoremi midir, yoksa değillemesi mi? ZF tutarlıysa hiçbiri. Gödel 1938'de ZF'nin seçimi çürütmediğini gösterdi: ZF tutarlıysa ZFC de tutarlıdır [@godel1938]. Cohen 1963'te zorlamayı icat etti ve ZF tutarlıysa ZF'nin seçimi ispatlamadığını da göstermek için onu kullandı [@cohen1963]. F9, zorlamanın hikâyesini anlatır.

Seçimin tuhaf görünen sonuçları vardır. Banach ve Tarski 1924'te seçimle, uzaydaki dolu bir topun sonlu sayıda parçaya kesilebileceğini ve bu parçaların izometrilerle bir araya getirilerek aynı büyüklükte iki top oluşturabileceğini ispatladı [@banachtarski1924]. Parçalar ölçülebilir küme olmadığı için hacimleri yoktur ve bu sonuç hacim ölçüsüyle çelişmez. Cebir ve analizin birçok teoremi seçimi kullanır. Moore'un kitabı bu tartışmanın tarihini anlatır [@moore1982].

::: check chk:cho-weak-forms
1. Her ispat seçimin hangi biçimine ihtiyaç duyar? Birincisi, boş olmayan $n$ kümenin her birinden bir nokta seçmek. İkincisi, boş olmayan $A_n$ kümeleri için $x_n \in A_n$ dizisi. Üçüncüsü, minimal elemanı olmayan bir kümede $x_0 > x_1 > \dots$ dizisi.
2. $A_n = \{2n, 2n + 1\}$ olsun. $\bigcup A_n$ kümesinin sayılabilir olduğunun ispatı $\mathsf{CC}$'ye ihtiyaç duyar mı?
3. $A_n$, $\mathbb{R}$ içinde $n + 2$ sayısının iki karekökünden oluşan küme olsun. $(A_n)$ ailesi için hiçbir aksiyom kullanmadan bir seçim fonksiyonu verin.
:::
