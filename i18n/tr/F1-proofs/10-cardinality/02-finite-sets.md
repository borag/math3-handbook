---
title: Sonlu kümeler
source: content/F1-proofs/10-cardinality/02-finite-sets.md
source_hash: "9da07ba5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kümenin elemanlarını sayarken onları birbiri ardına gösterir ve “bir, iki, üç, dört, beş” dersiniz. Bu sayma, $\{1, 2, 3, 4, 5\}$ kümesinden o kümeye bir birebir örten fonksiyon kurar. Bir arkadaşınız aynı kümeyi başka bir sırayla sayarsa o da beşte durur. Bu sıradan görünür ama bir teoremdir ve bu kısım onu ispatlar. İspat, $n + 1$ nesnenin, ikisi aynı yeri paylaşmadan $n$ yere asla sığmayacağı gerçeğine dayanır.

## Sonlu ve sonsuz kümeler

::: definition def:finite-set (Sonlu küme)
Bir $n \in \mathbb{N}$ için $A \approx \{1, 2, \dots, n\}$ ise $A$ kümesine **sonlu küme** (finite set) denir. $n = 0$ için $\{1, \dots, n\}$ kümesi boş kümedir. Sonlu olmayan bir kümeye **sonsuz küme** (infinite set) denir.
:::

::: lean def:finite-set
:::

Yani $\{a, e, i, o, u\}$ kümesi $\{1, 2, 3, 4, 5\}$ kümesiyle eşgüçlü olduğundan sonludur ve boş küme de sonludur. Bir kümenin sonsuz olduğunu göstermek için onun $\{1, \dots, n\}$ kümelerinin hiçbiriyle eşgüçlü olmadığını göstermelisiniz. Bunu $\mathbb{N}$ için bu kısmın sonunda yapacağız.

## $n + 1$ elemandan $n$ elemana birebir fonksiyon yoktur

::: theorem thm:no-injection-succ ($n + 1$ elemandan $n$ elemana birebir fonksiyon yoktur)
Her $n \in \mathbb{N}$ için $\{1, \dots, n + 1\}$ kümesinden $\{1, \dots, n\}$ kümesine birebir bir fonksiyon yoktur.
:::

::: proof
$n$ üzerinde tümevarım kullanırız (@thm:induction).

Başlangıç adımı, $n = 0$. $\{1\}$ kümesinden $\varnothing$ kümesine hiçbir fonksiyon yoktur, çünkü 1 elemanının bir değeri olmalıdır.

Tümevarım adımı. $n \in \mathbb{N}$ olsun ve $\{1, \dots, n + 1\}$ kümesinden $\{1, \dots, n\}$ kümesine birebir bir fonksiyon olmadığını varsayalım. $f \colon \{1, \dots, n + 2\} \to \{1, \dots, n + 1\}$ fonksiyonunun birebir olduğunu varsayalım. $\{1, \dots, n + 1\}$ kümesinden $\{1, \dots, n\}$ kümesine birebir bir $g$ fonksiyonu kurarız ve bu, hipotezle çelişir. İki durum vardır.

Durum 1: hiçbir $k \leq n + 1$ için $f(k) = n + 1$ değildir. O zaman $g$, $\{1, \dots, n + 1\}$ üzerinde $f$ olsun. Değerleri $\{1, \dots, n\}$ içindedir ve $f$ birebir olduğu için o da birebirdir.

Durum 2: bir $k \leq n + 1$ için $f(k) = n + 1$ olur. $f$ birebir olduğundan bu $k$ tektir ve $f(n + 2) \neq n + 1$ olur. $g$ fonksiyonunu $\{1, \dots, n + 1\}$ üzerinde $g(k) = f(n + 2)$ ve $i \neq k$ için $g(i) = f(i)$ olarak tanımlayın. Yani $g$, $k$ elemanının $n + 2$ elemanının değerini alması dışında $f$'dir. $g$'nin her değeri, $i \neq k$ olan bir $f(i)$ değeridir ve bu değer $n + 1$ değildir. Bu yüzden $g$'nin değerleri $\{1, \dots, n\}$ içindedir. $i \neq j$ iken $g(i) = g(j)$ olsun. $i$ ile $j$'nin hiçbiri $k$ değilse $f(i) = f(j)$ olur, dolayısıyla $i = j$ çıkar ve bu bir çelişkidir. $i = k$ ise $j \leq n + 1$ için $f(n + 2) = g(k) = g(j) = f(j)$ olur, dolayısıyla $j = n + 2$ çıkar ve bu yine bir çelişkidir. $j = k$ durumu aynıdır. Yani $g$ birebirdir.

Her iki durumda da bir çelişki elde ederiz. O hâlde $f$ yoktur ve önerme $n + 1$ için geçerlidir.
:::

::: lean thm:no-injection-succ
:::

İkinci durum ispatın kalbidir. $k$ elemanı en üstteki $n + 1$ değerini kullanır, biz de $k$'ye onun yerine son eleman $n + 2$'nin değerini veririz ve $n + 2$'yi bırakırız. Böylece en üstteki değer boşta kalır ve problem bir küçülür.

::: corollary cor:card-no-injection (Daha küçük bir kümeye birebir fonksiyon yoktur)
$m > n$ ise $\{1, \dots, m\}$ kümesinden $\{1, \dots, n\}$ kümesine birebir bir fonksiyon yoktur.
:::

::: proof
Böyle bir $f$ fonksiyonu olsaydı, $n + 1 \leq m$ olduğundan $f$'nin $\{1, \dots, n + 1\}$ kümesine kısıtlaması birebir olurdu. Bu, @thm:no-injection-succ ile çelişir.
:::

::: lean cor:card-no-injection
:::

## Eleman sayısı

::: corollary cor:card-well-defined (Sonlu bir kümenin büyüklüğü iyi tanımlıdır)
$A \approx \{1, \dots, m\}$ ve $A \approx \{1, \dots, n\}$ ise $m = n$ olur.
:::

::: proof
@prop:card-equinumerous-equivalence ile $\{1, \dots, m\} \approx \{1, \dots, n\}$ olur. $m \neq n$ olduğunu, diyelim $m > n$ olduğunu varsayalım. O zaman $\{1, \dots, m\}$ kümesinden $\{1, \dots, n\}$ kümesine bir birebir örten fonksiyon birebirdir ve bu, @cor:card-no-injection ile çelişir. $m < n$ durumu, ters fonksiyonla aynıdır.
:::

::: lean cor:card-well-defined
:::

::: definition def:cardinality-finite (Sonlu bir kümenin eleman sayısı)
$A$ sonlu bir küme olsun. $A \approx \{1, \dots, n\}$ olan tek $n \in \mathbb{N}$ sayısı, $A$'nın eleman sayısıdır veya **kardinalite**sidir (cardinality). Bunu $\lvert A \rvert = n$ diye yazarız.
:::

::: lean def:cardinality-finite
:::

Bu, Bölüm 4'teki $\lvert A \rvert$ gösterimidir ve artık bir tanımı vardır. Bir kümeyi saymak, $\{1, \dots, n\}$ kümesinden ona bir birebir örten fonksiyon kurmaktır ve @cor:card-well-defined, aynı kümenin her sayımının aynı $n$ sayısını verdiğini söyler. İki sonlu küme, @prop:card-equinumerous-equivalence gereğince ancak ve ancak eleman sayıları aynıysa eşgüçlüdür.

Teoremin yaygın bir biçimi de vardır. 10 mektubu 9 göze koyarsanız bir göze iki mektup düşer. @fig:pigeonhole en küçük ilginç durumu gösteriyor.

::: corollary cor:card-pigeonhole (Güvercin yuvası ilkesi)
$A$ ve $B$, $\lvert A \rvert > \lvert B \rvert$ olan sonlu kümeler olsun. O zaman her $f \colon A \to B$ fonksiyonunda $f(a) = f(a')$ olan iki farklı $a \neq a'$ elemanı vardır.
:::

::: proof
$m = \lvert A \rvert$ ve $n = \lvert B \rvert$ olsun ve $u \colon \{1, \dots, m\} \to A$ ile $v \colon B \to \{1, \dots, n\}$ birebir örten fonksiyonlarını alın. $f$ birebir olsaydı, @prop:comp-injective ile $v \circ f \circ u$, $\{1, \dots, m\}$ kümesinden $\{1, \dots, n\}$ kümesine birebir bir fonksiyon olurdu ve $m > n$ olurdu. Bu, @cor:card-no-injection ile çelişir.
:::

::: lean cor:card-pigeonhole
:::

Bu önerme **güvercin yuvası ilkesi**dir (pigeonhole principle). Bu ilke, “daha büyük bir kümeden birebir fonksiyon yoktur” önermesinin sonlu kümeler için olan sürümüdür ve şaşırtıcı görünen birçok kullanımı vardır.

::: figure fig:pigeonhole {fig=f1-pigeonhole width=0.55}
Beş elemanlı bir kümeden dört elemanlı bir kümeye bir fonksiyon. İki ok her zaman aynı elemanda biter; burada bunlar renkli çizilen, 2'den ve 5'ten çıkan oklardır.
:::

::: example ex:card-pigeonhole-socks (Çoraplar ve doğum günleri)
1. Bir çekmecede siyah, beyaz ve gri çoraplar var. Karanlıkta dört çorap alırsanız bunların ikisi aynı renkte olur: “çoraptan renge” fonksiyonu 4 elemanlı bir kümeden 3 elemanlı bir kümeye gider.
2. 367 kişilik bir grupta iki kişinin doğum günü aynıdır, çünkü bir yılda en çok 366 gün vardır.
3. Herhangi 6 tam sayı arasında ikisinin farkı 5'e bölünür. “Tam sayıdan 5'e bölümündeki kalana” fonksiyonu 6 tam sayıdan $0, 1, 2, 3, 4$ kalanlarına gider. Kalanı aynı $r$ olan iki tam sayı $5q + r$ ve $5q' + r$'dir ve farkları $5(q - q')$'dür.
:::

::: example ex:card-pigeonhole-points (Bir karede beş nokta)
Kenarı 2 olan bir kareye beş nokta koyun. O zaman bunlardan ikisinin arasındaki uzaklık en çok $\sqrt{2}$'dir. Kareyi kenarı 1 olan dört kareye bölün. Dört küçük karede beş nokta vardır: güvercin yuvası ilkesine göre iki nokta aynı küçük karededir ve kenarı 1 olan bir karenin iki noktası arasındaki uzaklık en çok bu karenin köşegeni olan $\sqrt{2}$'dir. (Bir kesme doğrusu üzerindeki nokta iki küçük karededir; onu bunlardan birine verin.)
:::

## Sonlu kümelerin alt kümeleri

::: proposition prop:card-subset-finite (Sonlu kümelerin alt kümeleri)
$A$ sonlu bir küme ve $S \subseteq A$ olsun. O zaman $S$ sonludur ve $\lvert S \rvert \leq \lvert A \rvert$ olur. $\lvert S \rvert = \lvert A \rvert$ ise $S = A$ olur.
:::

::: proof
Önce $A = \{1, \dots, n\}$ olsun. $n$ üzerinde tümevarım kullanırız. $n = 0$ için tek alt küme $S = \varnothing = A$'dır ve 0 elemanı vardır.

Önermenin $\{1, \dots, n\}$ için geçerli olduğunu varsayalım ve $S \subseteq \{1, \dots, n + 1\}$ olsun. $n + 1 \notin S$ ise $S \subseteq \{1, \dots, n\}$ olur. Hipoteze göre $S$ sonludur ve $\lvert S \rvert \leq n < n + 1$ olur. $n + 1 \in S$ ise $S' = S \setminus \{n + 1\}$ olsun; bu, $\{1, \dots, n\}$ kümesinin bir alt kümesidir. Hipoteze göre $S'$ sonludur ve $k = \lvert S' \rvert \leq n$ olur. Birebir örten bir $b \colon \{1, \dots, k\} \to S'$ fonksiyonu alın ve onu $b(k + 1) = n + 1$ ile genişletin. Genişletilmiş fonksiyon $\{1, \dots, k + 1\}$ kümesinden $S$ kümesine birebir örtendir, dolayısıyla $\lvert S \rvert = k + 1 \leq n + 1$ olur. $\lvert S \rvert = n + 1$ ise birinci durum imkânsızdır, ikinci durumda ise $k = n$ olur, dolayısıyla hipoteze göre $S' = \{1, \dots, n\}$ ve $S = \{1, \dots, n + 1\}$ olur.

Şimdi $A$, $\lvert A \rvert = n$ olan herhangi bir sonlu küme olsun ve $u \colon A \to \{1, \dots, n\}$ birebir örten bir fonksiyon olsun. O zaman $u$, $S$ kümesinden $\{1, \dots, n\}$ kümesinin $u(S)$ alt kümesine birebir örten bir fonksiyon verir. İlk adıma göre $u(S)$ sonludur ve en çok $n$ elemanı vardır, dolayısıyla $S$ de öyledir. $\lvert S \rvert = n$ ise $u(S) = \{1, \dots, n\}$ olur ve $u$ birebir örten olduğundan $S = A$ olur.
:::

::: lean prop:card-subset-finite
:::

::: proposition prop:card-finite-proper-subset (Sonlu bir küme öz alt kümelerinden büyüktür)
Sonlu bir küme, kendisinin hiçbir öz alt kümesiyle eşgüçlü değildir.
:::

::: proof
$A$ sonlu ve $S \subsetneq A$ olsun. @prop:card-subset-finite gereğince $S$ sonludur ve $\lvert S \rvert \leq \lvert A \rvert$ olur; eşitlik ise $S = A$ verirdi. Yani $\lvert S \rvert < \lvert A \rvert$ olur ve @cor:card-well-defined ile $S \not\approx A$ olur.
:::

::: lean prop:card-finite-proper-subset
:::

::: proposition prop:card-nat-infinite (Doğal sayılar sonsuz bir küme oluşturur)
$\mathbb{N}$ kümesi sonsuzdur. Daha genel olarak, birebir bir $f \colon \mathbb{N} \to A$ fonksiyonu varsa $A$ kümesi sonsuzdur.
:::

::: proof
$n \mapsto n + 1$ fonksiyonu, @ex:card-hilbert-hotel örneğindeki gibi, $\mathbb{N}$ kümesinden onun öz alt kümesi $\mathbb{N} \setminus \{0\}$ kümesine birebir örten bir fonksiyondur. $\mathbb{N}$ sonlu olsaydı bu, @prop:card-finite-proper-subset ile çelişirdi. İkinci önerme için $f$, $\mathbb{N}$ kümesinden $A$ kümesinin $f(\mathbb{N})$ alt kümesine birebir örten bir fonksiyondur. $A$ sonlu olsaydı @prop:card-subset-finite gereğince $f(\mathbb{N})$ sonlu olurdu, $\mathbb{N}$ de öyle olurdu.
:::

::: lean prop:card-nat-infinite
:::

Yani $\mathbb{Z}$, $\mathbb{Q}$ ve $\mathbb{R}$ sonsuzdur, çünkü her biri $\mathbb{N}$ kümesini içerir. 1888'de Richard Dedekind, @prop:card-finite-proper-subset önermesini tersine çevirip bir tanım olarak kullandı: bir küme, kendisinin bir öz alt kümesiyle eşgüçlü olduğunda sonsuzdur. İki tanım uyuşur, ama bizim anlamımızdaki her sonsuz kümenin $\mathbb{N}$'nin bir kopyasını içerdiğinin ispatı, seçim aksiyomunun bir biçimini gerektirir (@exr:card-infinite-countable-subset).

::: pitfall pit:card-pigeonhole-direction
Güvercin yuvası ilkesi, bir yuvanın iki güvercin aldığını söyler. Hangi yuva olduğunu söylemez ve her yuvanın bir güvercin aldığını da söylemez. 5 güvercin ve 4 yuva varken yuvaların üçü boş olabilir.
:::

::: pitfall pit:card-finite-counting
“Elemanları tek tek sayın” bir kümenin sonlu olduğunun ispatı değildir, çünkü sayma durmalıdır. Bir küme, bir $\{1, \dots, n\}$ kümesiyle arasında birebir örten bir fonksiyon varsa sonludur. Örneğin asal sayılar kümesinin ilk milyon elemanını sayabilirsiniz, ama @thm:infinitely-many-primes gereğince böyle bir fonksiyon yoktur.
:::

::: check chk:card-finite
1. @thm:no-injection-succ ispatının hangi adımı, $f(n + 2) \neq n + 1$ olduğunu göstermek için $f$'nin birebir olduğunu kullanır?
2. Güvercin yuvası ilkesiyle, herhangi 13 kişiden ikisinin aynı ayda doğduğunu gösterin.
3. $\{n^2 \mid n \in \mathbb{N}\}$ kümesi neden sonsuzdur?
:::
