---
title: "Çemberler ve hendekler"
source: content/C7-combinatorial-optimization/05-weighted-matchings/04-wmat-dual.md
source_hash: "45c9c72c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki vadide, her birinde üçer tane olmak üzere altı köy var. Bir vadinin içinde iki köyün arası 1 km, bir vadiden öbürüne giden yol ise 10 km'dir. Üç çift ne kadar yol gitmek zorundadır? Bir vadideki köylerin sayısı tek sayıdır, bu yüzden bir çiftin karşıya geçmesi gerekir. En iyi eşleştirmede bir çift karşıya geçer ve her vadide bir çift kalır. Bunun maliyeti $10 + 1 + 1 = 12$'dir.

Şimdi bunu çemberlerle ispatlamaya çalışın. Köyleri $a, b, c$ olan bir vadide şunlar gerekir:
$$ y_a + y_b \le 1, \qquad y_b + y_c \le 1, \qquad y_a + y_c \le 1 . $$
Üç kuralı toplayın: üç yarıçapın toplamı en çok $3/2$'dir. Demek ki altı çemberin hepsinin toplamı en çok 3'tür. Çemberler yalnızca üç çiftin en az 3 km gittiğini ispatlayabilir. Bu, 12'den çok uzaktır.

## Fark nereden geliyor?

Doğrusal program aynı farkı görür. @fig:wmat-triangles içindeki sol resimde olduğu gibi, bir vadinin içindeki her ayrıta $1/2$ değerini, karşıya geçen her ayrıta 0 değerini verin. Her köyde değerlerin toplamı 1'dir. Demek ki bu $x$, bir mükemmel eşlemenin bütün denklemlerini sağlar ve maliyeti $6 \cdot \frac12 = 3$'tür.

::: figure fig:wmat-triangles {fig=c7-wmat-triangles width=0.95}
Sol: her düz ayrıtın değeri 1/2'dir ve maliyet 3'tür. Üçgenler arasındaki noktalı ayrıtların her birinin maliyeti 10'dur. Sağ: her köyün yarıçapı 1/2 olan bir çemberi vardır ve genişliği 9 olan bir hendek üçgenlerden birini çevreler. Kalın ayrıtlar, maliyeti 12 olan bir eşlemedir. Resim ölçekli değildir.
:::

Yarımlı çözüm neyi yanlış yapıyor? Hiçbir çift $S = \{a, b, c\}$ vadisinden çıkmıyor. Bir mükemmel eşleme bunu yapamaz. O, $S$'nin üç köyünü örter ve $S$'nin içindeki her çift bunlardan ikisini örter. Bu yüzden $S$ ile kalanlar arasındaki ayrıtlarının sayısı tek sayıdır, dolayısıyla en az 1'dir. Genel olarak, bir $S$ köşe kümesi için, tam olarak bir ucu $S$'de olan ayrıtların kümesine $\delta(S)$ yazarız. Bu küme $S$'nin *kesimi*dir. $\lvert S \rvert$ tek sayıysa $\delta(S)$'ye **tek pariteli kesim** (odd cut) denir. Her $M$ mükemmel eşlemesi şunu sağlar:
$$ \lvert M \cap \delta(S) \rvert \ge 1 \qquad \text{şu kümeler için: } S \text{ (köşe sayısı tek sayı)} . $$ {#eq:wmat-odd-cut}

Primal programın yeni bir kısıtı, dual programın yeni bir bilinmeyenidir. $S$ kümesinin bilinmeyeni bir $y_S \ge 0$ sayısıdır. Onu bir *hendeğin* genişliği olarak görebilirsiniz: $S$'nin bütün köylerini ve çemberlerini çevreleyen bir su halkası. $S$'nin içindeki bir yol hendeği geçmez. $S$'den çıkan bir yol onu geçmek zorundadır, bu yüzden iki yarıçapın toplamından $y_S$ kadar daha uzundur.

Örnekte her köy için $y_v = 1/2$ ve $S$'nin çevresinde genişliği 9 olan bir hendek alın. Bir vadideki bir yol $\frac12 + \frac12 = 1$ km'dir. Karşıya geçen bir yol $\frac12 + 9 + \frac12 = 10$ km'dir. Her eşleştirme altı çemberin hepsinden çıkar ve hendeği en az bir kez geçer. Demek ki en az $6 \cdot \frac12 + 9 = 12$ km'dir. Bu, 12'nin en iyi değer olduğunu ispatlar.

## Dual program

::: definition def:wmat-dual (Köşe sayısı tek olan kümelerle dual) {lean="none: Mathlib has no linear program for matchings"}
$G = (V, E)$, maliyetleri $c \in \mathbb{R}^E$ olan bir çizge olsun. $\mathcal{O}$, $\lvert S \rvert$ tek sayı ve $\lvert S \rvert \ge 3$ olan bütün $S \subseteq V$ kümelerinin ailesi olsun. *Eşleme programının* her ayrıt için bir $x_e$ bilinmeyeni vardır ve program şudur:
$$ \min \sum_{e \in E} c_e x_e \quad \text{kısıtlar:} \quad x(\delta(v)) = 1 \ (v \in V), \quad x(\delta(S)) \ge 1 \ (S \in \mathcal{O}), \quad x \ge 0 . $$ {#eq:wmat-primal}
Dualinin her köşe için serbest bir $y_v$ bilinmeyeni ve her $S \in \mathcal{O}$ için bir $y_S \ge 0$ bilinmeyeni vardır:
$$ \max \sum_{v \in V} y_v + \sum_{S \in \mathcal{O}} y_S \quad \text{kısıtlar:} \quad \sum_{v \in e} y_v + \sum_{S \in \mathcal{O} : e \in \delta(S)} y_S \le c_e \quad (e \in E) . $$ {#eq:wmat-dual}
:::

Burada $x(\delta(v))$, $x_e$'nin $v$'deki ayrıtlar üzerinden toplamıdır ve $v \in e$, $v$'nin $e$'nin bir ucu olduğu anlamına gelir. Bu dual @prop:pldy-duality ile elde edilir. Daha önceki gibi, @eq:wmat-dual içindeki kısıtı eşitlikse bir ayrıta *sıkı* deriz. İki tarafın farkı onun *gevşekliğidir*.

Özel durumlar üzerine dört açıklama:

- Paralel ayrıtların her birinin kendi bilinmeyeni ve kendi kısıtı vardır. Dual için bunların yalnızca en ucuzu önemlidir.
- $n$ çift sayıysa $S$ ile $V \setminus S$'nin kesimi aynıdır. Bu yüzden dualin bir kesim için iki değişkeni olabilir ve bir vadinin çevresindeki hendek öbürünün çevresinde de bir hendektir.
- $n$ tek sayıysa ve $n \ge 3$ ise $V$'nin kendisi $\mathcal{O}$'dadır. Kesimi boştur ve $0 \ge 1$ kısıtı yanlıştır. Bu doğrudur, çünkü çizgenin mükemmel eşlemesi yoktur. Dualde hiçbir ayrıt $y_V$'yi sınırlamaz, bu yüzden değerlerin üst sınırı yoktur.
- Dualin her zaman bir çözümü vardır: $y_S = 0$ ve bütün $y_v$'ler için aynı küçük sayıyı alın.

Köşe sayısı tek olan çok sayıda küme vardır. Sekiz kasaba için $\mathcal{O}$'da $2^7 - 8 = 120$ küme vardır. Ama değişkenlerin çoğu 0 olabilir ve bir ispatın yalnızca öbürlerini vermesi gerekir. Kısım 5.6'da $n/2$'den az hendeğin yettiğini göreceğiz.

::: proposition prop:wmat-weak-duality (Eşlemeler için zayıf dualite) {lean="none: a version for simple graphs is an exercise of this chapter"}
$x$, @eq:wmat-primal kısıtlarını, $y$ de @eq:wmat-dual kısıtlarını sağlasın. O zaman
$$ \sum_{e \in E} c_e x_e \ge \sum_{v \in V} y_v + \sum_{S \in \mathcal{O}} y_S . $$ {#eq:wmat-weak}
Özel olarak, her $M$ mükemmel eşlemesinin maliyeti en az her dual çözümün değeri kadardır. İkisi ancak ve ancak $M$'nin her ayrıtı sıkıysa ve $y_S > 0$ olan her $S$ için $M$'nin $\delta(S)$'de tam olarak bir ayrıtı varsa eşittir. Bu durumda $M$ bir en ucuz mükemmel eşlemedir ve $y$ bir optimal dual çözümdür.
:::

::: proof
$e$ ayrıtının kısıtını $x_e \ge 0$ ile çarpın ve bütün ayrıtlar üzerinden toplayın. Sonra toplamların sırasını değiştirin:
$$ \sum_e c_e x_e \ge \sum_e x_e \Bigl( \sum_{v \in e} y_v + \sum_{S : e \in \delta(S)} y_S \Bigr) = \sum_v y_v\, x(\delta(v)) + \sum_S y_S\, x(\delta(S)) . $$
Burada $x(\delta(v)) = 1$'dir. Ayrıca $x(\delta(S)) \ge 1$ ve $y_S \ge 0$'dır. Demek ki sağ taraf en az $\sum_v y_v + \sum_S y_S$'dir.

$M$ bir mükemmel eşleme olsun. Geliş vektörü (@def:pldy-incidence-vector) $x(\delta(v)) = 1$ koşulunu, @eq:wmat-odd-cut gereğince de tek pariteli kesimlerin kısıtlarını sağlar. Demek ki eşitsizlik $M$ için geçerlidir. İlk adım, ancak ve ancak $x_e = 1$ olan her ayrıt sıkıysa eşitliktir. Son adım, ancak ve ancak $y_S > 0$ olan her $S$ için $x(\delta(S)) = 1$ ise eşitliktir. İki değer eşitse hiçbir mükemmel eşleme $M$'den daha ucuz değildir ve hiçbir dual çözümün değeri $y$'ninkinden büyük değildir.
:::

Demek ki aynı değerde bir dual çözümle birlikte bir mükemmel eşleme tam bir ispattır ve kontrolü kolaydır. Kısım 5.9'daki denetleyici için gereken yalnızca budur. Önerme, böyle bir ikilinin her zaman var olduğunu söylemez. Bunu Edmonds teoremi söyler ve sonraki kısmın algoritması onun ispatıdır.

## Düzlemde

Köşeler düzlemin noktaları olsun ve bir çiftin maliyeti bir doğru parçası boyunca ölçülen uzaklığı olsun. Hiçbir $y_v$'nin negatif olmadığını ve hendeği olan herhangi iki kümeden birinin öbürünü içerdiğini ya da ikisinin ortak noktasının olmadığını varsayın. O zaman dual çözüm gerçek bir resimdir. Çemberler örtüşmez ve bir hendek, $S$'deki noktaların çemberlerini sabit bir genişlikle çevreler. Bir hendek bir başkasının içindeyse dıştaki, içtekini çevreler. @fig:wmat-moats içinde bir hendek var.

::: figure fig:wmat-moats {fig=c7-wmat-moats width=0.9}
Düzlemde sekiz nokta; her noktanın çevresinde bir disk, disklerin üçünün çevresinde de bir hendek, yani kenarı kesikli olan açık renkli bölge var. Kalın çizgiler en ucuz eşlemedir. Her kalın çizgi yalnızca disklerden ve hendekten geçer; hendek bir kez geçilir.
:::

Hiçbir iki bölge örtüşmez. Bu yüzden iki nokta arasındaki her çizgi, uçlarının çevresindeki bölgelerden kestiği parçaların toplamı kadar ya da ondan uzun olmak zorundadır. Eşlemenin çizgilerinin bölgeler arasında boşta kalan parçası yoktur, çünkü bu çizgiler sıkıdır. Demek ki bu eşleme en iyisidir.

::: example ex:wmat-unbounded (Mükemmel eşleme yok)
Bir $z$ köşesinin üç komşusu $a, b, c$ olsun ve başka ayrıt olmasın. Bütün maliyetler 1'dir. Üç komşudan yalnızca biri $z$'nin eşi olabilir. Dualde $t \ge 0$ olan bir $t$ sayısıyla $y_z = 1 - t$ ve $y_a = y_b = y_c = t$ koyun. Her ayrıt her $t$ için sıkıdır. Değer $1 - t + 3t = 1 + 2t$'dir ve bunun üst sınırı yoktur. Bu özelliği olan bir dual program, primal programın çözümünün olmadığını söyler.
:::

::: pitfall pit:wmat-inside (Bir hendeği hangi ayrıtlar öder?)
İki ucu da $S$'de olan bir ayrıt $y_S$ için ödemez, hiçbir ucu $S$'de olmayan bir ayrıt da ödemez. Yalnızca $\delta(S)$ kesimindeki ayrıtlar öder. Kısım 5.7'de en büyük ağırlığı arıyoruz. Orada kümelerin rolü terstir: bir küme, onun *içindeki* ayrıtlar için sayılır.
:::

::: check chk:wmat-dual
1. İki üçgenin de $s$ ve $t$ genişliğinde birer hendeği var ve bütün yarıçaplar $1/2$. Bu, hangi $s$ ve $t$ için bir optimal dual çözümdür?
2. İki üçgenin ayrıtlarına $x_e = 1/2$ koyun. Bu $x$ hangi tek pariteli kesim kısıtlarını ihlal eder?
3. $n = 4$ olsun. Üç köşeli kümeler dualde neden işe yaramaz?
4. İki parçalı bir çizgede Kısım 5.2'nin yöntemi bir optimal dual çözüm bulur. Bu çözümde hangi $S$ kümeleri için $y_S > 0$'dır?
:::
