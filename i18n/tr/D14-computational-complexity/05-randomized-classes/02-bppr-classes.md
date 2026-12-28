---
title: Para atan makineler
source: content/D14-computational-complexity/05-randomized-classes/02-bppr-classes.md
source_hash: "fb6054f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nondeterministik bir makinenin iki geçiş fonksiyonu vardır ve makine her adımda bunlardan herhangi birini kullanabilir (@def:tihi-ntime). Şimdi seçimi bir para yapar. Makine aynıdır, ama kabul eden yolları yeni bir biçimde sayarız.

::: definition def:bppr-machine (Olasılıksal makine) {lean="none: Mathlib has no machines that toss coins"}
$\delta_0$ ve $\delta_1$ adlı iki geçiş fonksiyonu olan bir makineye **olasılıksal Turing makinesi** (probabilistic Turing machine) denir. Makine $i$. adımdan önce sonucu $r_i \in \{0, 1\}$ olan hilesiz bir para atar ve $\delta_{r_i}$ fonksiyonunu kullanır. Atışlar bağımsızdır. Makinenin her $x$ girdisi ve her para dizisi için en çok $p(|x|)$ adımdan sonra durduğu bir $p$ polinomu varsa, makine *polinom zamanda çalışır*.

Böyle bir $M$ makinesi, uzunluğu $n$ olan bir $x$ girdisi ve bir $r \in \{0, 1\}^{p(n)}$ kelimesi için $M(x, r)$, $M$'nin $x$ üzerinde $r$ rastgele seçimleriyle verdiği cevap olsun. $M$ daha erken durursa $r$'nin geri kalanını kullanmaz. Şöyle tanımlarız:
$$ \Pr[M(x) \text{ kabul eder}] = \frac{\bigl| \{ r \in \{0, 1\}^{p(n)} : M(x, r) \text{ kabul eder} \} \bigr|}{2^{p(n)}} . $$ {#eq:bppr-count}
:::

Demek ki bütün yollarda aynı sayıda para atılır ve bir olasılık, kelimelerin sayımıdır. Daha büyük bir $p$ polinomu aynı sayıyı verir, çünkü o zaman her $r$ kelimesinin uzantılarının sayısı aynıdır. $\delta_0 = \delta_1$ olan bir adımda paranın etkisi yoktur. Makinenin öbür adımlarda *para attığını* söyleriz.

Model üzerine üç not:

- Paralar çalışma sırasında düşer. Yeniden gereken bir sonuç bir çalışma şeridine yazılmalıdır.
- Her biri tam olarak $\frac13$ olasılıklı üç şey arasında bir seçim, sabit bir süre içinde yapılamaz, çünkü $2^p$, $3$'ün katı değildir. Bu yüzden $t$ atışla $2^t$ sayı arasından seçim yaparız.
- Sabit $r$ için makine deterministiktir. $x$ ve $r$ şeritlerinde bulunan deterministik bir makine $M(x, r)$'yi polinom zamanda hesaplayabilir.

## Beş sınıf

Hata yapan bir makinenin bir kümeye karar vermesi ne demektir? Birkaç cevap vardır ve her biri bir sınıf verir.

::: definition def:bppr-classes (Rastgele sınıflar) {lean="none: Mathlib has no classes defined by coins"}
$A \subseteq \{0, 1\}^*$ olsun. Her durumda $M$, polinom zamanda çalışan olasılıksal bir makinedir ve koşul *her* $x$ girdisi için sağlanır.

1. $x \in A$ için $\Pr[M(x) \text{ kabul eder}] \geq \frac12$ ve $x \notin A$ için $\Pr[M(x) \text{ kabul eder}] = 0$ olacak şekilde bir $M$ varsa, $A$ **RP sınıfı**ndadır (class RP). $\mathrm{coRP}$ sınıfı, $\mathrm{RP}$ içindeki kümelerin tümleyenlerinden oluşur.
2. $x \in A$ için $\Pr[M(x) \text{ kabul eder}] \geq \frac23$ ve $x \notin A$ için $\Pr[M(x) \text{ kabul eder}] \leq \frac13$ olacak şekilde bir $M$ varsa, $A$ **BPP sınıfı**ndadır (class BPP).
3. Üçüncü bir durma durumu, yani “?” cevabı olan ve şu iki özelliği taşıyan bir $M$ varsa, $A$ **ZPP sınıfı**ndadır (class ZPP). $M$ hiçbir zaman bir $x \in A$ kelimesini reddetmez ve hiçbir zaman bir $x \notin A$ kelimesini kabul etmez. “?” cevabını en çok $\frac12$ olasılıkla verir.
4. $x \in A$ ancak ve ancak $\Pr[M(x) \text{ kabul eder}] > \frac12$ ise doğru olacak şekilde bir $M$ varsa, $A$ **PP sınıfı**ndadır (class PP).
:::

Harfler *rastgele* (R, randomized), *sınırlı hatalı, olasılıksal* (BP, bounded error, probabilistic), *sıfır hatalı, olasılıksal* (ZP, zero error, probabilistic) ve *polinom zaman* (son P) sözlerinin yerini tutar. Sınıflar J. Gill'in makalesinden gelir [@gill1977]. @fig:bppr-errors koşulları gösterir.

::: figure fig:bppr-errors {fig=d14-bppr-errors width=0.95}
Dört sınıf için, rastgele seçim kelimelerinden cevabı “kabul” olanların oranı. Üstteki şerit $x \in A$ için izin verilen değerleri, alttaki şerit $x \notin A$ için izin verilenleri gösterir. $\mathrm{BPP}$'de iki şerit arasında bir aralık vardır. $\mathrm{PP}$'de şeritler $\frac12$'de buluşur ve bu değer $x \notin A$ durumuna aittir.
:::

::: example ex:bppr-members (İki küme)
$AB = C$ olan $\langle A, B, C \rangle$ tam sayı matrisi üçlülerinin kümesi $\mathrm{coRP}$ içindedir. Freivalds testi bir elemanı her zaman kabul eder ve başka her üçlüyü en az $\frac12$ olasılıkla reddeder.

Mükemmel eşlemesi olan çizgelerin kümesi $\mathrm{RP}$ içindedir. $G$'nin $n$ köşesi olsun. Makine $2^t \geq 2n$ olan en küçük $t$'yi alır ve deneme bölmesiyle büyüklüğü $O(n)$ olan bir $q \geq 2^t$ asalı bulur. Sonra @alg:gmx-tutte-test algoritmasını $0$ ile $2^t - 1$ arasındaki rastgele değerlerle uygular. Bir “evet” her zaman doğrudur. @thm:gmx-schwartz-zippel gereğince bir “hayır” en çok $\frac{n}{2^t} \leq \frac12$ olasılıkla yanlıştır.
:::

Her iki küme de aynı zamanda $\mathrm{P}$ içindedir: birincisi alışılmış çarpımla, ikincisi J. Edmonds'ın bir algoritmasıyla. Ünlü bir örnek asal sayılar kümesiydi. R. Solovay ve V. Strassen 1977'de bu kümenin $\mathrm{coRP}$ içinde olduğunu gösteren bir test buldu [@solovay1977]. 2004'te M. Agrawal, N. Kayal ve N. Saxena kümenin $\mathrm{P}$ içinde olduğunu ispatladı [@agrawal2004].

::: pitfall pit:bppr-average (Girdiler üzerinden bir ortalama)
Hata sınırı her girdi için geçerlidir ve olasılık yalnızca paralar üzerindendir. $100$ girdinin $99$'unda doğru olan deterministik bir programın bu anlamda küçük bir hatası yoktur. Her girdi için hatası $0$ ya da $1$'dir ve bazı girdiler için $1$'dir. Hiçbir tekrar yardımcı olmaz.
:::

## Hiç hata olmadan

$\mathrm{ZPP}$ makineleri hiçbir zaman yanılmaz ama cevap veremeyebilir. Bu sınıfı görmenin ikinci bir yolu vardır: cevap her zaman gelir ve her zaman doğrudur, ama zaman paralara bağlıdır. Bunun için sabit bir süre içinde durmayan makinelere de ihtiyacımız vardır. Böyle bir makine her adımdan önce, sonu gelmeden, bir para atar. $T(x)$, makinenin adımlarının sayısı olsun. $T(x) > t$ olup olmadığı yalnızca ilk $t$ paraya bağlıdır, dolayısıyla bu olayın olasılığı @eq:bppr-count içindeki gibi bir sayımdır.

::: proposition prop:bppr-zpp (ZPP'nin üç biçimi) {lean="none: Mathlib has no classes defined by coins"}
Bir $A \subseteq \{0, 1\}^*$ kümesi için şunlar denktir.

1. $A \in \mathrm{ZPP}$.
2. $A \in \mathrm{RP} \cap \mathrm{coRP}$.
3. Öyle bir olasılıksal makine ve öyle bir $q$ polinomu vardır ki her $x$ girdisi için makine $1$ olasılıkla durur, duran her çalıştırma doğru cevabı verir ve $\mathbb{E}[T(x)] \leq q(|x|)$ olur.
:::

::: proof
*1'den 2'ye.* $M$, $A \in \mathrm{ZPP}$ için bir makine olsun. “?” cevabını “ret” yaparsak, bir $x \in A$ yine en az $\frac12$ olasılıkla kabul edilir ve bir $x \notin A$ hiçbir zaman kabul edilmez. Böylece $A \in \mathrm{RP}$ olur. Bu cevabı “kabul” yaparsak, bir $x \in A$ her zaman kabul edilir ve bir $x \notin A$ en az $\frac12$ olasılıkla reddedilir. Böylece $A \in \mathrm{coRP}$ olur.

*2'den 1'e.* $M_1$, $A \in \mathrm{RP}$ olduğunu göstersin. $M_2$ de $A \in \mathrm{coRP}$ olduğunu göstersin: her $x \in A$ kelimesini her zaman kabul eder ve her $x \notin A$ kelimesini en az $\frac12$ olasılıkla reddeder. İkisini de yeni paralarla çalıştırın. $M_1$ kabul ederse kabul edin. $M_2$ reddederse reddedin. İkisi birden olamaz, çünkü birincisi $x \in A$ olduğunu, ikincisi $x \notin A$ olduğunu gösterir. Bütün öbür durumlarda “?” cevabını verin. Bunun olasılığı $x \in A$ için $M_1$ sayesinde, $x \notin A$ için $M_2$ sayesinde en çok $\frac12$'dir.

*1'den 3'e.* $M$'yi, cevap “?” olmayana kadar, yeni paralarla tekrar tekrar çalıştırın. Bu son cevap doğrudur. $i + 1$ numaralı çalıştırma en çok $2^{-i}$ olasılıkla yapılır. Her çalıştırma, şeritlerin temizlenmesi de içinde olmak üzere, bir $p'$ polinomu için en çok $p'(|x|)$ adım alır. Buna göre
$$ \mathbb{E}[T(x)] \leq \sum_{i \geq 0} 2^{-i} \, p'(|x|) = 2 p'(|x|) , $$
ve hiçbir çalıştırmanın cevap vermeme olasılığı $0$'dır.

*3'ten 1'e.* $q$'nun katsayılarını $0$ ya da daha büyük tam sayılar ve $q(n) \geq n + 1$ alabiliriz. $2 q(|x|)$ adımlık bir saat ekleyin (@lem:tihi-clock). Çalışmayı saat durdurursa cevap “?” olur. Böyle bir çalıştırma $x$ hakkında hiçbir şey söylemez, dolayısıyla bir hata doğmaz. Bütün öbür cevaplar doğrudur. @thm:markov-inequality gereğince
$$ \Pr[T(x) > 2 q(|x|)] \leq \frac{\mathbb{E}[T(x)]}{2 q(|x|)} \leq \frac12 . $$
Saatli makine, bütün para dizilerinde $O(q(|x|))$ adımdan sonra durur.
:::

Yarıda kesilen bir çalıştırmada “?” cevabı önemlidir. Saat bunun yerine “ret” deseydi, makine bazı $x \in A$ kelimelerinde yanılabilirdi ve yalnızca $A \in \mathrm{RP}$ olduğunu gösterirdi.

## P ile PSPACE arasında

$\mathrm{P}$ için bir makine paralarını göz ardı eder, dolayısıyla $\mathrm{P} \subseteq \mathrm{ZPP}$ olur. @prop:bppr-zpp gereğince $\mathrm{ZPP}$, $\mathrm{RP}$ tarafından kapsanır. $\mathrm{RP} \subseteq \mathrm{BPP}$ için makineyi iki kez çalıştırın ve çalıştırmalardan en az biri kabul ederse kabul edin. Bir $x \in A$ en az $\frac34 \geq \frac23$ olasılıkla kabul edilir ve bir $x \notin A$ hiçbir zaman kabul edilmez.

Ayrıca $\mathrm{RP} \subseteq \mathrm{NP}$ olur. Makine paraları tahmin etsin. Ancak ve ancak $\Pr[M(x) \text{ kabul eder}] > 0$ ise en az bir yol $x$'i kabul eder ve bu tam olarak $x \in A$ için böyledir. İki sınıf arasındaki fark, iyi kelimelerin *sayısıdır*: $\mathrm{NP}$ için bir tanesi yeter, $\mathrm{RP}$ için bütün kelimelerin yarısı gerekir.

::: proposition prop:bppr-pp (PP'nin yeri) {lean="none: Mathlib has no classes defined by coins"}
$\mathrm{NP} \subseteq \mathrm{PP} \subseteq \mathrm{PSPACE}$ ve $\mathrm{BPP} \subseteq \mathrm{PP}$.
:::

::: proof
$\mathrm{BPP} \subseteq \mathrm{PP}$ kapsaması tanımlardan çıkar, çünkü $\frac13 \leq \frac12 < \frac23$.

*NP, PP içindedir.* $A \in \mathrm{NP}$ olsun. @prop:tihi-np gereğince nondeterministik bir $N$ makinesi $A$'ya karar verir ve bütün yolları $p(n)$ adım içinde durur. Yeni makine bir $b$ parası atar. $b = 1$ ise kabul eder. $b = 0$ ise $N$'yi, seçimler olarak paraları kullanarak çalıştırır ve $N$'nin bu yolu kabul ederse kabul eder. $2^{p(n)}$ seçim kelimesinden $a$ tanesi kabule götürsün. O zaman
$$ \Pr[\text{kabul}] = \frac12 + \frac{a}{2^{p(n) + 1}} . $$
$x \in A$ için $a \geq 1$ olur ve olasılık $\frac12$'den büyüktür. $x \notin A$ için olasılık tam olarak $\frac12$'dir ve bu bir ret sayılır.

*PP, PSPACE içindedir.* $M$, $A \in \mathrm{PP}$ için $p(n)$ adımlı bir makine olsun. Deterministik bir makine, uzunluğu $p(n)$ olan bütün $r$ kelimelerinin üzerinden geçer. Her kelime için $M(x, r)$'yi aynı hücreler üzerinde çalıştırır ve kabulleri sayar. Kelime, sayaç ve $M$'nin çalışması $O(p(n))$ hücre ister. Sonunda makine, sayaç $2^{p(n) - 1}$'den büyükse kabul eder.
:::

$\mathrm{PP}$'de beraberlik ret sayılır. Bu yüzden tümleyen için bir makine önce beraberlikleri ortadan kaldırmalıdır (@exr:bppr-pp-complement).

$\frac12$ ile $\frac12 + 2^{-p(n)-1}$ arasındaki aralık, polinom sayıda çalıştırmada görülemeyecek kadar küçüktür. $\mathrm{PP}$ ile $\mathrm{BPP}$ arasındaki fark budur ve sonraki kısım bunu kesinleştirir.

::: check chk:bppr-classes
1. $A$ için bir makine her $x \in A$ kelimesini en az $\frac{1}{10}$ olasılıkla, her $x \notin A$ kelimesini $0$ olasılıkla kabul ediyor. $A$, $\mathrm{RP}$ içinde midir?
2. $\mathrm{RP}$, $\mathrm{BPP}$, $\mathrm{ZPP}$ ve $\mathrm{PP}$ sınıflarından hangilerinin tümleyen altında kapalı olduğu tanımdan açıkça görülür?
3. Saati olmayan bir makinenin beklenen zamanı $n^2$'dir ve makine hiçbir zaman yanılmaz. En çok hangi olasılıkla $10 n^2$'den fazla adıma ihtiyaç duyar?
:::
