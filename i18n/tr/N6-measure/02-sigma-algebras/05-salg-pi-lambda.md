---
title: π-sistemleri ve Dynkin sistemleri
source: content/N6-measure/02-sigma-algebras/05-salg-pi-lambda.md
source_hash: "9962a478"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ölçüyü çoğu zaman yalnızca birkaç kümede, örneğin aralıklarda biliriz ve iki ölçünün $\sigma(\mathcal{C})$ içindeki bütün kümelerde eşit olduğunu göstermek isteriz. İki ölçünün aynı değeri verdiği kümelerin ailesi tümleyenler ve ayrık birleşimler altında kapalıdır, ama her zaman kesişimler altında kapalı değildir. Bu kısım bu kapanış kurallarına uyan aileleri önce dört noktalı bir küme üzerinde inceler ve bu tür sorular için ana araç olan π-λ teoremini ispatlar.

## Çözümlü bir örnek

$X = \{1, 2, 3, 4\}$, $\mu = \delta_1 + \delta_3$ ve $\nu = \delta_2 + \delta_4$ olsun. Her ölçü, $\{1, 2\}$ ve $\{2, 3\}$ kümelerinin her birine $1$, $X$'e $2$ kütle verir. Başka ne çıkar? İki ölçü bir $E$ kümesinde ve $X$'te sonlu değerlerle eşitse, $E^c$ üzerinde de eşittir, çünkü $\mu(E^c) = \mu(X) - \mu(E)$. İki ölçü ayrık $E$ ve $F$ kümelerinde eşitse, $E \cup F$ üzerinde de eşittir. $\{1, 2\}$ ve $\{2, 3\}$ ile başlayınca bu iki kural şu aileyi verir:
$$ \mathcal{D}_0 = \{\emptyset, \ X, \ \{1, 2\}, \ \{3, 4\}, \ \{2, 3\}, \ \{1, 4\}\} . $$
Kurallar bundan fazlasını vermez: $\mathcal{D}_0$ içindeki ayrık çiftler ya birbirinin tümleyenidir ve birleşimleri $X$'tir ya da $\emptyset$ içerir. Ve $\mu$ ile $\nu$ bu altı kümenin hepsinde gerçekten eşittir. Ama $\mu(\{1\}) = 1$ ve $\nu(\{1\}) = 0$ olduğundan, $\sigma(\{1, 2\}, \{2, 3\})$ üzerinde farklıdırlar. Atomlar dört nokta olduğundan bu σ-cebir bütün kuvvet kümesidir. $\mathcal{D}_0$ ailesi $\{1, 2\} \cap \{2, 3\} = \{2\}$ kesişimini içermez.

Başlangıç kümelerine $\{2\}$'yi ekleyin. Şimdi ölçüler $\{2\}$ üzerinde de eşit olmalıdır, sonra $\{1\} = \{1, 2\} \setminus \{2\}$ üzerinde, $\{3\}$ üzerinde ve $\{4\} = X \setminus \{1, 2, 3\}$ üzerinde, yani bütün kümelerde eşit olmalıdır. Kesişimler altında kapalı bir aileyle iki kural bütün $\sigma$'ya ulaşır. Bu kısmın geri kalanı bunun her zaman olduğunu ispatlar.

## İki tür aile

::: definition def:salg-pi-system (π-sistemi)
$X$'in alt kümelerinden oluşan bir $\mathcal{P}$ ailesinde, $A, B \in \mathcal{P}$ olduğunda her zaman $A \cap B \in \mathcal{P}$ oluyorsa, $\mathcal{P}$ ailesine **π-sistemi** (π-system) denir.
:::

::: definition def:salg-dynkin (Dynkin sistemi)
$X$'in alt kümelerinden oluşan bir $\mathcal{D}$ ailesi, aşağıdakiler sağlanıyorsa $X$ üzerinde bir **Dynkin sistemi** (Dynkin system) olur; buna λ-sistemi de denir:

1. $X \in \mathcal{D}$;
2. $E \in \mathcal{D}$ olduğunda her zaman $E^c \in \mathcal{D}$;
3. $E_1, E_2, \dots \in \mathcal{D}$ ayrık olduğunda her zaman $\bigcup_{n=1}^\infty E_n \in \mathcal{D}$.
:::

$\mathbb{R}$'nin $(a, b]$ aralıkları ve boş küme bir π-sistemi oluşturur, $(-\infty, x]$ yarı doğruları da öyle. Yukarıdaki $\mathcal{D}_0$ ailesi bir Dynkin sistemidir ama π-sistemi değildir. Her σ-cebir hem π-sistemi hem Dynkin sistemidir. Bir Dynkin sistemi öz farklar altında kapalıdır: $A \subseteq B$ ve ikisi de $\mathcal{D}$ içindeyse, $B^c$ ile $A$ ayrıktır, dolayısıyla $B^c \cup A \in \mathcal{D}$ ve $B \setminus A = (B^c \cup A)^c \in \mathcal{D}$ olur.

::: lemma lem:salg-pi-dynkin (π-sistemi olan bir Dynkin sistemi)
π-sistemi olan bir Dynkin sistemi bir σ-cebirdir.
:::

::: proof
$\mathcal{D}$ hem Dynkin sistemi hem π-sistemi olsun ve $E_1, E_2, \dots \in \mathcal{D}$ alalım. $F_1 = E_1$ ve $F_n = E_n \cap E_1^c \cap \dots \cap E_{n-1}^c$ kümeleri, tümleyenler ve kesişimler sayesinde $\mathcal{D}$ içindedir. Bunlar ayrıktır ve birleşimleri, @prop:salg-subadditive ispatındaki gibi, $E_n$ kümelerinin birleşimiyle aynıdır. Dolayısıyla $\bigcup_n E_n = \bigcup_n F_n \in \mathcal{D}$.
:::

Dynkin sistemlerinin kesişimi, @lem:salg-intersection ispatındaki gibi bir Dynkin sistemidir. Bu yüzden her $\mathcal{C}$ ailesi, onu içeren bütün Dynkin sistemlerinin kesişimi olan en küçük bir $d(\mathcal{C})$ Dynkin sisteminin içinde yer alır. Çözümlü örnekte $d(\{\{1, 2\}, \{2, 3\}\}) = \mathcal{D}_0$'dır.

## π-λ teoremi

::: theorem thm:salg-pi-lambda (π-λ teoremi)
$\mathcal{P}$ bir π-sistemi, $\mathcal{D}$ da $X$ üzerinde $\mathcal{P} \subseteq \mathcal{D}$ olan bir Dynkin sistemi olsun. O zaman $\sigma(\mathcal{P}) \subseteq \mathcal{D}$ olur. Özellikle $d(\mathcal{P}) = \sigma(\mathcal{P})$.
:::

İspat, @fig:salg-pi-lambda içindeki gibi iki adımda $d(\mathcal{P})$'nin bir π-sistemi olduğunu gösterir. O zaman $d(\mathcal{P})$, @lem:salg-pi-dynkin gereğince bir σ-cebirdir.

::: figure fig:salg-pi-lambda {fig=n6-salg-pi-lambda width=0.95}
π-λ teoreminin ispatındaki aileler. $\mathcal{P}$ π-sistemi en küçük Dynkin sistemi $d(\mathcal{P})$'nin içindedir, o da $\mathcal{P}$'yi içeren her $\mathcal{D}$ Dynkin sisteminin içindedir. İki adım, $d(\mathcal{P})$'nin kesişimler altında kapalı olduğunu gösterir. Böylece o bir σ-cebirdir ve $\sigma(\mathcal{P})$'ye eşittir.
:::

::: proof
$d = d(\mathcal{P})$ yazalım.

Adım 1. $B \in \mathcal{P}$ seçin ve $\mathcal{D}_B$, $A \cap B \in d$ olan $A$ kümelerinin ailesi olsun. $\mathcal{P}$ bir π-sistemi olduğundan bu aile $\mathcal{P}$'yi içerir. Bu aile bir Dynkin sistemidir. Önce $X \cap B = B \in d$. Sonra $A \in \mathcal{D}_B$ ise $A^c \cap B = B \setminus (A \cap B)$, $d$'nin iki elemanının öz farkıdır, dolayısıyla $d$ içindedir. Son olarak $A_n \in \mathcal{D}_B$ ayrıksa $\left(\bigcup_n A_n\right) \cap B = \bigcup_n (A_n \cap B)$, $d$'nin elemanlarının ayrık birleşimidir. $d$, $\mathcal{P}$'yi içeren en küçük Dynkin sistemi olduğundan $d \subseteq \mathcal{D}_B$ elde ederiz. Yani her $A \in d$ ve $B \in \mathcal{P}$ için $A \cap B \in d$.

Adım 2. $A \in d$ seçin ve $\mathcal{D}^A$, $C \cap A \in d$ olan $C$ kümelerinin ailesi olsun. Adım 1'den dolayı bu aile $\mathcal{P}$'yi içerir. Adım 1'in argümanı, $B$ yerine $A$ alınarak, bunun bir Dynkin sistemi olduğunu gösterir. Dolayısıyla $d \subseteq \mathcal{D}^A$, yani her $A, C \in d$ için $C \cap A \in d$.

Böylece $d$ bir π-sistemidir ve @lem:salg-pi-dynkin gereğince bir σ-cebirdir. $d$, $\mathcal{P}$'yi içerir, dolayısıyla $\sigma(\mathcal{P}) \subseteq d \subseteq \mathcal{D}$. $\sigma(\mathcal{P})$ kendisi $\mathcal{P}$'yi içeren bir Dynkin sistemi olduğundan, ayrıca $d \subseteq \sigma(\mathcal{P})$.
:::

Uygulamada **π-λ teoremi** (π-λ theorem) tek bir kalıpta kullanılır. $\sigma(\mathcal{P})$'nin bütün kümelerinin bir özelliğe sahip olduğunu göstermek için, özelliğe sahip kümelerin bir Dynkin sistemi oluşturduğunu ve bir $\mathcal{P}$ π-sisteminin kümelerinin bu özelliğe sahip olduğunu gösterin. İlk adım genellikle kolaydır, çünkü tümleyenler ve ayrık birleşimler ölçüler altında iyi davranır. Sonraki kısım bu kalıbı ölçülerin tekliği için kullanır ve çarpımlara ilişkin Bölüm 7 gibi sonraki bölümler onu yeniden kullanır.

## Kuralları sonlu bir kümede test etmek

Sonlu bir kümede sayılabilir ayrık birleşimler sonlu birleşimlerdir ve ayrık kümelerin sonlu bir birleşimi her adımda iki kümeyi birleştirerek kurulabilir. Dolayısıyla sonlu bir küme üzerinde $X$'i içeren ve tümleyenler altında kapalı bir aile, iki ayrık elemanın birleşimi altında kapalıysa bir Dynkin sistemidir. Herhangi iki elemanın birleşimi altında kapalıysa bir cebirdir, dolayısıyla bir σ-cebirdir.

::: algorithm alg:salg-classify (Sonlu bir ailenin hangi kapanış kurallarına uyduğu)
1. girdi: sonlu bir $X$ kümesinin alt kümelerinden oluşan bir $\mathcal{F}$ ailesi
2. $\mathcal{F}$ içindeki her $A, B$ çifti için $A^c$, $A \cap B$ ve $A \cup B$ kümelerinin $\mathcal{F}$ içinde olup olmadığını test edin
3. bütün kesişimler testi geçerse $\mathcal{F}$ bir π-sistemidir
4. $X \in \mathcal{F}$ ise ve bütün tümleyenler ile $A \cap B = \emptyset$ olan bütün birleşimler testi geçerse $\mathcal{F}$ bir Dynkin sistemidir
5. $X \in \mathcal{F}$ ise ve bütün tümleyenler ile bütün birleşimler testi geçerse $\mathcal{F}$ bir σ-cebirdir
:::

```go file=examples/N6/sigma/sigma.go region=classify
pi, compl, disj, union := true, true, true, true
for a := range in {
    if !in[full&^a] {
        compl = false
    }
    for b := range in {
        if !in[a&b] {
            pi = false
        }
        if !in[a|b] {
            union = false
            if a&b == 0 {
                disj = false
            }
        }
    }
}
dynkin := in[full] && compl && disj
algebra := in[full] && compl && union
```

Paketin testi, $\mathcal{D}_0$'ın bir Dynkin sistemi olduğunu ama π-sistemi olmadığını ve $\sigma(\{1, 2\}, \{2, 3\})$ ailesinin $16$ elemanı olduğunu kontrol eder. $m$ elemanla testin maliyeti $m^2$ aramadır.

::: check chk:salg-pi-lambda
1. $\mathbb{R}$'nin $a \le b$ olan $[a, b]$ aralıklarının ailesi bir π-sistemi midir? Onu bir π-sistemi yapmak için bir küme ekleyin.
2. $X = \{1, 2, 3, 4\}$ olsun. $d(\{\{1, 2\}, \{1, 3\}\})$ ailesini bulun ve bir σ-cebir olmadığını kontrol edin.
3. İki elemanın birleşimi altında kapalı bir Dynkin sisteminin bir σ-cebir olduğunu gösterin.
:::
