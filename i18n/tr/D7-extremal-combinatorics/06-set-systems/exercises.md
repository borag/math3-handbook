---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/06-set-systems/exercises.md
source_hash: "590afbbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sset-two-sizes {level=1}
$[4]$ kümesinin alt kümelerinden oluşan ve üyelerinin tam olarak iki farklı büyüklüğü olan Sperner ailelerini düşünün. En büyük üye sayısının 4 olduğunu gösterin. Bu sayıya hangi büyüklük ikilileri için ulaşılır?
:::

::: exercise exr:sset-chains-by-hand {level=1}
1. $\mathcal{P}([3])$ kümesinin kaç simetrik zincir ayrışımı vardır? Bunları listeleyin.
2. $n = 5$ için bir simetrik zincir ayrışımında her uzunluktan kaç zincir vardır? Uzunlukların toplamının 32 olduğunu kontrol edin.
3. @eq:sset-two-chains eşitliğini kullanarak $n = 5$ için $\{5\}$ kümesinden başlayan zinciri bulun.
:::

::: exercise exr:sset-ten-triples {level=1}
1. Metne bakmadan, kolleksikografik sıralamadaki ilk on üçlüyü yazın. Bunlar ikilik tabanda hangi sayıları verir?
2. $\{1, 2, 3\}$ üçlüsünün yeri 1 ise, $\{2, 4, 7\}$ üçlüsünün üçlüler arasındaki yeri kaçtır?
3. Yeri 50 olan üçlü hangisidir?
:::

::: exercise exr:sset-cascade-hundred {level=1}
100 sayısını $k = 4$ için bir kaskat olarak yazın. Büyüklüğü 4 olan 100 kümenin en küçük gölgesi nedir? Kolleksikografik sıralamada yeri 101 olan 4-küme hangisidir?
:::

::: exercise exr:sset-lym-equality {level=2}
$\mathcal{F}$, $[n]$ kümesinin alt kümelerinden oluşan ve @eq:sset-lym için eşitliği sağlayan bir Sperner ailesi olsun. $\mathcal{F}$ ailesinin bütün bir $\binom{[n]}{k}$ düzeyi olduğunu gösterin.

*İpucu.* $k$, bir üyenin en büyük büyüklüğü olsun. @thm:sset-sperner ispatındaki değiştirme argümanını $k$ ve $k - 1$ büyüklükleri için kullanın.
:::

::: exercise exr:sset-divisors {level=2}
Pozitif bir $N$ tam sayısının bölenlerinden oluşan bir kümede hiçbir üye başka bir üyeyi bölmüyorsa bu kümeye *serbest* denir.

1. $N$, $n$ farklı asalın çarpımı olsun. Serbest bir kümenin en büyük büyüklüğü nedir?
2. $N = 360 = 2^3 \cdot 3^2 \cdot 5$ olsun. $N$'nin 24 bölenini, her sayının bir sonrakini böldüğü 6 zincire ayırın. Buradan serbest bir kümenin en büyük büyüklüğünü çıkarın ve böyle bir küme bulun.
:::

::: exercise exr:sset-half {level=2}
$k \ge 1$ ve $n = 2k$ olsun. $[2k]$ içindeki $k$-kümelerin kesişen ailelerinden tam $2^{\binom{2k-1}{k-1}}$ tanesinin en büyük büyüklük olan $\binom{2k-1}{k-1}$ büyüklüğünde olduğunu gösterin. Bunların kaçı yıldızdır? Cevabınızı @sec:sset-computing kısmındaki tabloyla karşılaştırın.
:::

::: exercise exr:sset-any-size {level=2}
$\mathcal{F}$, $[n]$ kümesinin herhangi büyüklükteki alt kümelerinden oluşan kesişen bir aile ve $n \ge 1$ olsun.

1. $\lvert \mathcal{F} \rvert \le 2^{n-1}$ olduğunu gösterin.
2. $[n]$ kümesinin başka hiçbir alt kümesinin $\mathcal{F}$ ailesine eklenemediğini varsayın. $\lvert \mathcal{F} \rvert = 2^{n-1}$ olduğunu gösterin.
3. Madde 2'deki önerme $k$-kümelerin aileleri için neden geçerli değildir? $n = 5$ ve $k = 2$ alın.
:::

::: exercise exr:sset-two-families {level=2}
$\mathcal{A}$ ve $\mathcal{B}$, $[n]$ kümesinin alt kümelerinden oluşan iki aile olsun ve bütün $A \in \mathcal{A}$ ve $B \in \mathcal{B}$ için $A \cap B \ne \emptyset$ olsun.

1. $\lvert \mathcal{A} \rvert + \lvert \mathcal{B} \rvert \le 2^n$ olduğunu gösterin ve buradan $\lvert \mathcal{A} \rvert \cdot \lvert \mathcal{B} \rvert \le 4^{n-1}$ sonucunu çıkarın.
2. Şimdi her iki ailenin bütün üyelerinin büyüklüğü $k$ olsun; burada $n \ge 2k$ ve $k \ge 1$ olsun. Küçük olan ailenin en çok $\binom{n-1}{k-1}$ üyesi olduğunu gösterin.

*Madde 2 için ipucu.* @sec:sset-kruskal-katona kısmının sonundaki, @thm:sset-ekr için verilen ikinci ispatı izleyin.
:::

::: exercise exr:sset-seven-pairs {level=2}
$k = 2$ olsun. İkililerden oluşan bir aile bir çizgedir ve gölgesi, bir ayrıtı olan köşelerin kümesidir.

1. 7 ikilinin en küçük gölgesi nedir? Bunu $\partial_2(7)$ ile karşılaştırın.
2. İzomorfizma farkıyla, 7 ayrıtlı kaç çizge buna ulaşır?
3. 7 ayrıtlı bir çizgenin en çok kaç üçgeni olabilir? @thm:sset-kruskal-katona teoremini üçlüler için kullanın.
:::

::: exercise exr:sset-cube-equality {level=2}
$\mathcal{A}$, $n$-küpün köşelerinden oluşan, boş olmayan ve @eq:sset-edges için eşitliği sağlayan bir küme olsun. $\mathcal{A}$ kümesinin bir alt küpün köşe kümesi olduğunu gösterin: öyle $B \subseteq C \subseteq [n]$ kümeleri vardır ki $\mathcal{A} = \{A : B \subseteq A \subseteq C\}$ olur.

*İpucu.* @eq:sset-entropy içinde hangi $b$ için $g(b) = 0$ olur? Bunu küpün $n$ yönünün her biri için yapın.
:::

::: exercise exr:sset-shatters-nothing {level=2}
1. $[n]$ kümesinin alt kümelerinden oluşan hangi aileler, büyüklüğü 1 olan hiçbir kümeyi parçalamaz?
2. Bir doğru üzerinde $n$ farklı nokta alın. Boş küme de sayılmak üzere, kapalı bir aralıkla bu noktaların kaç farklı alt kümesini kesip ayırabilirsiniz? 3 noktalı hiçbir kümenin parçalanmadığını gösterin ve bulduğunuz sayıyı @eq:sset-sauer ile karşılaştırın.
:::

::: exercise exr:sset-no-long-chain {level=3}
$1 \le k \le n + 1$ olsun. $\mathcal{F}$, $[n]$ kümesinin alt kümelerinden oluşan ve hepsi farklı $k + 1$ tane $F_0 \subset F_1 \subset \dots \subset F_k$ kümesini içermeyen bir aile olsun.

1. $\sum_{F \in \mathcal{F}} \binom{n}{\lvert F \rvert}^{-1} \le k$ olduğunu gösterin.
2. Buradan, $\lvert \mathcal{F} \rvert$ sayısının en çok, $\binom{n}{i}$ binom katsayılarından ($0 \le i \le n$) en büyük $k$ tanesinin toplamı kadar olduğunu ve bunun olabilecek en iyi sınır olduğunu çıkarın.
3. $x_1, \dots, x_n \ge 1$ gerçek sayılar olsun. Yarı açık bir $[a, a + k)$ aralığının, her $S \subseteq [n]$ için ayrı sayılan $\sum_{i \in S} x_i$ toplamlarından en çok bu sayıda içerdiğini gösterin.
:::

::: exercise exr:sset-lovasz-steps {level=3}
$1 \le j \le k$ olsun. $k$-kümelerden oluşan bir $\mathcal{F}$ ailesi için $\partial^j \mathcal{F}$, $\mathcal{F}$ ailesinin bir üyesinin içinde bulunan bütün $(k-j)$-kümelerin ailesi olsun.

1. $x \ge k$ bir gerçek sayı olmak üzere $\lvert \mathcal{F} \rvert = \binom{x}{k}$ olsun. $\lvert \partial^j \mathcal{F} \rvert \ge \binom{x}{k-j}$ olduğunu gösterin.
2. $G$, $\binom{x}{2}$ ayrıtlı bir çizge olsun; burada $x \ge 2$ gerçek bir sayıdır. $2 \le r \le x$ koşulunu sağlayan her $r$ için, $G$'nin $r$ köşeli en çok $\binom{x}{r}$ tam alt çizgesi olduğunu gösterin.
3. Bir çizgenin 100 ayrıtı var. Madde 2 üçgen sayısı için ne verir? @thm:sset-kruskal-katona ne verir?
:::

::: exercise exr:sset-ekr-ratio {level=3}
$k \ge 1$ ve $n \ge 2k$ olsun. *Kneser çizgesi*nin köşeleri $[n]$ içindeki $k$-kümelerdir ve bunlardan ikisi ayrıksa birleştirilir. Özdeğerleri şunlardır:
$$ (-1)^j \binom{n-k-j}{k-j} \quad \text{şu değerler için: } j = 0, 1, \dots, k . $$
Bunu ispatlamadan kullanabilirsiniz.

1. En küçük özdeğer hangisidir?
2. @eq:sset-ekr sınırını [[ratio-bound|oran sınırı]] (@thm:gmx-ratio-bound) yardımıyla çıkarın.
3. $a_1, \dots, a_n$, toplamı 0 olan gerçek sayılar olsun. $a_x$ sayılarının hepsi birden 0 değilse, $f(S) = \sum_{x \in S} a_x$ fonksiyonunun $j = 1$ için bir özvektör olduğunu gösterin.
:::

::: exercise exr:sset-complexes {level=3}
$[n]$ üzerinde bir *simpleksel kompleks*, $[n]$ kümesinin alt kümelerinden oluşan ve $\emptyset$ kümesini içeren bir $\mathcal{K}$ aşağı kümesidir. $f_i$, bunun $i$ elemanlı üyelerinin sayısı olsun.

1. $f_0 = 1$ olsun ve $f_1, \dots, f_r$ pozitif tam sayılar olsun. Sayıları bunlar olan ve büyüklüğü $r$'den büyük hiçbir üyesi olmayan bir simpleksel kompleksin, ancak ve ancak $1 \le i < r$ için $\partial_{i+1}(f_{i+1}) \le f_i$ ise, en az bir $n$ için var olduğunu gösterin.
2. 5 noktası, 9 ayrıtı, 7 üçgeni ve büyüklüğü 4 olan 2 üyesi bulunan bir simpleksel kompleks var mıdır? Peki 5 noktası, 9 ayrıtı ve 8 üçgeni bulunan bir simpleksel kompleks?
:::

::: exercise exr:sset-kk-equality {level=4 source=mors1985}
$k \ge 2$ olsun ve $m \ge 1$ sayısının kaskadı @eq:sset-cascade ile verilsin. Büyüklüğü $k$ olan $m$ kümeden oluşan bir ailenin gölgesinin $\partial_k(m)$ üyesi varsa bu aileye *ekstremal* denir. Bütün ekstremal aileler, elemanların adları farkıyla eşitse $m$ sayısı $k$ için *katıdır* deriz. M. Mörs bütün katı sayıları buldu [@mors1985]. Bu alıştırma cevabın bir parçasını verir.

1. Bütün $a \ge k$ tam sayıları için, $m = \binom{a}{k}$ sayısının katı olduğunu gösterin.
2. Bütün $a > k$ tam sayıları için, $m = \binom{a}{k} - 1$ sayısının katı olduğunu gösterin.
3. $m$'nin kaskadında $s = 1$ olsun ve $q = a_2 - a_1$ olsun. İlk $m + q$ kümenin gölgesinin, ilk $m$ kümenin gölgesiyle aynı büyüklükte olduğunu gösterin.
4. $s = 1$ olsun ve $m$'nin Madde 2'deki biçimde olmadığını varsayın. $m$'nin katı olmadığını gösterin.
:::

::: exercise exr:sset-count-families {level=2 compute=true}
1. $[6]$ içindeki üçlüler arasından, en büyük büyüklükteki bütün kesişen aileleri bulan bir program yazın. Kaç tane vardır?
2. Bunları elemanların adlarına göre gruplayın: $[6]$ kümesinin bir permütasyonu bir aileyi öbürüne götürüyorsa iki aile aynı tiptendir. Kaç tip vardır? En az sayıda aile içeren iki tipi betimleyin.
3. Tiplerden birinde her eleman tam 5 üçlüdedir. Bu tipten kaç aile vardır?
:::

::: exercise exr:sset-lean-sperner {level=2 lean=true}
Mathlib'de Sperner teoremi, sonlu bir tip üzerindeki sonlu kümelerin sonlu bir kümesi için `IsAntichain.sperner` adıyla bulunur.

1. 4 elemanlı bir kümenin alt kümelerinden oluşan bir Sperner ailesinin en çok 6 üyesi olduğunu Lean'de ispatlayın.
2. 6 sayısına ulaşıldığını Lean'de ispatlayın.
:::

## Konuşalım

1. $\{1, 2, 3, 4\}$ kümesinin, aralarında kapsama olmayan en çok 6 alt kümesinin seçilebilmesinin nedenini bir arkadaşınıza açıklayın. Yalnızca dört elemanın 24 sıralamasını kullanın.
2. Katona'nın çemberi, Lubell'in zincirleri ve kaydırmaların hepsi bir aile için bir sınır ispatlar. Bu yöntemlerden hangileri en büyük ailelerin hangileri olduğunu da söyler? Her durumda başka neye ihtiyacınız vardır?
3. Bir kaydırma bilgi kaybettirebilir: $123, 145, 246$ ailesi bir yıldızın parçası olur. Bir ailenin her kaydırmada korunan bir özelliğini ve bir kaydırmanın bozabileceği bir özelliğini verin.
4. Küçük proje: $m = 10, 20, 30, 40$ için $[8]$ içinde $m$ rastgele üçlü seçin ve gölgenin büyüklüğünü $\partial_3(m)$ ile karşılaştırın. Sonra kaydırmaları birbiri ardına uygulayın ve her adımdan sonra gölgenin büyüklüğünü çizin.
