---
title: Zorlamanın değiştiremeyeceği şeyler
source: content/F9-forcing/11-descriptive-determinacy/05-dsdt-absoluteness.md
source_hash: "379c3ed2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zorlama, $2^{\aleph_0}$ değerini değiştirir. Riemann hipotezini de çürütebilir mi? Bu kısım, bunu yapamayacağını gösterir. Kısım ZF içinde çalışır ve seçimi kullandığı yerde bunu söyler.

## Gerçek sayılar üzerinde bir niceleyici

$M$, kuvvet kümesi aksiyomu dışındaki ZF aksiyomlarının doğru olduğu geçişken bir sınıf ve $a \in M$ bir gerçek sayı olsun. O zaman $\omega \in M$ olur. Bir programın bir hesaplaması sonlu bir nesnedir, bu yüzden $M$ içindeki bir kişi bizimle aynı sonuçları elde eder. Sayılar üzerindeki niceleyiciler aynı $\omega$ kümesini tarar. Demek ki $M$'nin gerçek sayıları hakkındaki aritmetik bir önerme, ancak ve ancak $\mathbf{V}$ içinde doğruysa $M$ içinde doğrudur. Bu, mutlaklığın kolay durumudur (@cor:absm-sigma-one).

“Bir $y$ gerçek sayısı vardır” niceleyicisi farklıdır. $M$ içinde yalnızca $\mathcal{N} \cap M$ kümesini tarar ve bu küme sayılabilir olabilir. Bir $y$ tanığı belki de $M$'nin dışında mıdır?

::: theorem thm:dsdt-mostowski (Mostowski: bir niceleyici mutlaktır)
$M$, kuvvet kümesi aksiyomu dışındaki ZF aksiyomlarının doğru olduğu geçişken bir sınıf ve $a, x \in M$ gerçek sayılar olsun. $A$, bir programla verilen bir $\Sigma^1_1(a)$ ya da bir $\Pi^1_1(a)$ kümesi olsun. O zaman “$x \in A$” önermesi, ancak ve ancak $x \in A$ ise $M$ içinde doğrudur.
:::

::: proof
$T$, $A$'nın ağacı olsun (@lem:dsdt-tree-form). Bir program $x$ ve $a$'dan $T_x$ ağacına karar verir, bu yüzden $T_x \in M$ olur ve $M$ aynı ağacı hesaplar. @prop:absm-well-founded gereğince “$T_x$ iyi temellidir” önermesi, ancak ve ancak $\mathbf{V}$ içinde doğruysa $M$ içinde doğrudur. $\omega$ üzerinde iyi temelli olmayan bir ağacın bir dalı vardır: her zaman, ağacın geri kalanını iyi temelli olmayan durumda tutan en küçük sonraki sayıyı alırız. Bu, kuvvet kümesi aksiyomu olmadan ZF içinde bir ispattır, bu yüzden $M$ içinde de geçerlidir. Demek ki $T_x$ ağacının, ancak ve ancak $\mathbf{V}$ içinde bir dalı varsa $M$ içinde bir dalı vardır.
:::

Bir yerde bir $y$ tanığı varsa, $M$ içinde de bir tanık vardır. Bu belki başka bir tanıktır. Aksiyomların *sonlu bir listesi* burada ve sonraki teoremde de yeterlidir. Liste için yalnızca iki ispatın kullandığı örneklere ihtiyacımız vardır (@rem:absm-finite-list).

## İki niceleyici

$A$ kümesi $\Sigma^1_2(a)$ olsun. Koanalitik kümeler için normal biçim gereğince $\omega \times \omega \times \omega$ üzerinde, $a$'dan karar verilebilir olan ve şunu sağlayan bir $T$ ağacı vardır:

$$ x \in A \iff \text{öyle bir } y \in \mathcal{N} \text{ vardır ki } T_{x, y} \text{ iyi temellidir} , $$ {#eq:dsdt-sigma-two}

burada $T_{x, y}$, $(x \restriction \operatorname{len}(t), y \restriction \operatorname{len}(t), t) \in T$ olan $t$'lerin kümesidir. $T_{x, y}$ kümesi $\omega$ üzerinde bir ağaçtır. Onun iyi temelli olduğunu söylemek için yine bütün gerçek sayılara ihtiyacımız vardır. İşin püf noktası, bunun için de bir tanık kullanmaktır: ağaçtan ordinallere giden ve daha uzun düğümlere daha küçük değerler veren bir dönüşüm. Böyle bir dönüşüm bir ordinal dizisidir. Demek ki $y$'yi ve dönüşümü aynı ağaçta *birlikte* arayabiliriz (@fig:dsdt-shoenfield).

$t_0, t_1, t_2, \dots$, $\omega^{<\omega}$ kümesinin tekrarsız ve bütün $i$'ler için $\operatorname{len}(t_i) \le i$ olan hesaplanabilir bir listesi olsun. $\delta \ge 1$ bir ordinal olsun. $\omega \times \delta$ üzerindeki $S^\delta_x$ ağacı, aynı $n$ uzunluğundaki dizilerden oluşan bir $(u, h)$ ikilisini şu koşul sağlanırsa içerir:

$$ h(i) < h(j) \quad \text{şu koşulu sağlayan bütün } i, j < n \text{ için: } t_i, t_j \in T_{x, u} \text{ ve } t_i \text{ şunun öz uzantısıdır: } t_j . $$ {#eq:dsdt-shoenfield-tree}

Burada “$t_i \in T_{x, u}$”, $(x \restriction \operatorname{len}(t_i), u \restriction \operatorname{len}(t_i), t_i) \in T$ demektir. Bu anlamlıdır, çünkü $\operatorname{len}(t_i) \le i < n$ olur.

::: figure fig:dsdt-shoenfield {fig=f9-dsdt-shoenfield width=0.95}
Ordinaller üzerindeki ağaç. Solda: iyi temelli bir $T_{x, y}$ ağacının sonlu bir parçası, düğümlerinin $t_i$ adlarıyla. Sağda: aynı düğümler, $h(i)$ ordinallerinin yüksekliğinde. $S^\delta_x$ ağacının bir dalı, $y$'yi ve bütün bu ordinalleri yazar.
:::

::: lemma lem:dsdt-shoenfield-tree (Yeni ağacın dalları)
1. $(y, h)$, $S^\delta_x$ ağacının bir dalıysa $T_{x, y}$ iyi temellidir.
2. $T_{x, y}$ iyi temelliyse ve ranklarının hepsi $\delta$'dan küçükse, öyle bir $h$ vardır ki $(y, h)$, $S^\delta_x$ ağacının bir dalıdır.
:::

::: proof
1. $T_{x, y}$ ağacının sonsuz bir dalı, $h(i)$ ordinallerinden oluşan sonsuz bir azalan dizi verirdi.
2. $h(i)$, $t_i$'nin $T_{x, y}$ içindeki rankı, yani $t_i$'nin $T_{x, y}$ içindeki bütün öz uzantılarının ranklarından büyük olan en küçük ordinal olsun. $t_i \notin T_{x, y}$ ise $h(i) = 0$ olsun.
:::

::: theorem thm:dsdt-shoenfield (Shoenfield)
$M \subseteq N$, kuvvet kümesi aksiyomu dışındaki ZF aksiyomlarının doğru olduğu geçişken sınıflar olsun. $N$ içinde sayılabilir olan her ordinalin $M$'nin bir elemanı olduğunu varsayalım. $a, x \in M$ gerçek sayılar ve $A$, bir programla verilen bir $\Sigma^1_2(a)$ ya da bir $\Pi^1_2(a)$ kümesi olsun. O zaman “$x \in A$” önermesi, ancak ve ancak $N$ içinde doğruysa $M$ içinde doğrudur.
:::

::: proof
Bir $\Sigma^1_2(a)$ kümesi olan $A$'yı ele almak yeterlidir. $T$, onun @eq:dsdt-sigma-two içindeki ağacı olsun.

*$M$'den $N$'ye.* $y \in M$, $M$ içinde bir tanık olsun. Demek ki “$T_{x, y}$ iyi temellidir” önermesi $M$ içinde doğrudur. @prop:absm-well-founded gereğince bu önerme $\mathbf{V}$ içinde, dolayısıyla $N$ içinde de doğrudur. Demek ki $y$, $N$ içinde bir tanıktır.

*$N$'den $M$'ye.* $y \in N$, $T_{x, y}$ iyi temelli olacak şekilde olsun. $N$ içinde çalışırız. $T_{x, y}$ ağacının düğümlerinin rankları bir $\delta$ ordinali oluşturur: her rankla birlikte daha küçük bütün ordinaller de rank olarak ortaya çıkar. (Ağaç boşsa $\delta = 1$ alırız.) Ağaç sayılabilirdir, bu yüzden $\delta$, $N$ içinde sayılabilirdir. @lem:dsdt-shoenfield-tree gereğince $S^\delta_x$ ağacının bir dalı vardır.

Varsayım gereğince $\delta \in M$ olur. Demek ki $S^\delta_x \in M$ olur, çünkü $M$ bu sonlu diziler kümesini $x$, $a$ ve $\delta$'dan aynı sonuçla oluşturabilir. Bu ağacın $N$ içinde bir dalı vardır, bu yüzden iyi temelli değildir. @prop:absm-well-founded gereğince bu, $M$ içinde de doğrudur. Düğümler, iyi sıralı bir kümenin elemanlarından oluşan sonlu dizilerdir. Demek ki her zaman, ağacın geri kalanını iyi temelli olmayan durumda tutan olabilecek en küçük sonraki adımı alırsak $M$ içinde bir dal buluruz. $(y', h')$ bu dal olsun. O zaman $y' \in M$ olur ve $M$ içinde @lem:dsdt-shoenfield-tree gereğince $T_{x, y'}$ ağacı $M$ içinde iyi temellidir. Demek ki $y'$, $M$ içinde bir tanıktır.
:::

Bu olguya **Shoenfield mutlaklığı** (Shoenfield absoluteness) denir. $M$ içindeki kişi $y$'yi bilmez. Ama elinde $\delta$ ordinali vardır, bu yüzden $S^\delta_x$ ağacında arama yapabilir ve *başka* bir $y'$ tanığı bulur.

Ordinaller hakkındaki varsayım, her zaman karşılaştığımız iki durumda doğrudur:

- $N = \mathbf{V}$ ve $M$ bir iç modeldir, örneğin $M = \mathbf{L}$;
- $M$ sayılabilir geçişken bir modeldir ve $N = M[G]$ olur, çünkü $M$ ve $M[G]$ aynı ordinallere sahiptir.

Sayılabilir geçişken bir $M$ modeli ve $N = \mathbf{V}$ için doğru değildir. Orada ispatın ilk yarısı yine işler, bu yüzden $\Sigma^1_2$ önermeleri $M$'den $\mathbf{V}$'ye yukarı çıkar. Aşağı inmeleri ise gerekmez. ZFC'nin sayılabilir geçişken bir modeli olduğunu varsayalım ve $M$, bunlardan $M \cap \mathbf{Ord}$ ordinali olabilecek en küçük olan bir model olsun. “Tanım kümesi $\omega$ olan iyi temelli bir ZFC modelini kodlayan bir gerçek sayı vardır” cümlesi $\Sigma^1_2$ cümlesidir ve $\mathbf{V}$ içinde doğrudur. $M$ içinde ise yanlıştır: böyle bir modelin çöküşü, $M$ içinde ZFC'nin sayılabilir geçişken bir modeli olurdu ve ordinali daha küçük olurdu.

## Sonuçlar

::: corollary cor:dsdt-arithmetic (Ek aksiyomlarla ispatlar)
$\psi$, parametresiz bir aritmetik cümle ya da bir $\Sigma^1_2$ cümlesi ya da bir $\Pi^1_2$ cümlesi olsun.

1. ZFC, $\mathbf{V} = \mathbf{L}$ ile birlikte $\psi$'yi ispatlıyorsa, ZF $\psi$'yi ispatlar.
2. ZFC, $\neg \mathrm{CH}$ ile birlikte $\psi$'yi ispatlıyorsa, ZFC $\psi$'yi ispatlar.
:::

::: proof
1. ZFC'nin cümleleri ve $\mathbf{V} = \mathbf{L}$, ZF'nin $\mathbf{L}$ hakkındaki teoremleridir (@thm:cstr-minimal, @thm:gchl-choice). Demek ki ZF, $\psi$'nin $\mathbf{L}$ içinde doğru olduğunu ispatlar. $\mathbf{L}$ ve $\mathbf{V}$ için @thm:dsdt-shoenfield gereğince $\psi$'yi ispatlar. Aritmetik bir $\psi$ için teoreme ihtiyacımız yoktur: $\mathbf{L}$ ve $\mathbf{V}$ aynı sayılara sahiptir.
2. $\psi$'nin bir ispatı, ZFC aksiyomlarının sonlu bir $\Delta$ listesini ve $\neg \mathrm{CH}$'yi kullanır. ZFC içinde çalışırız ve $\psi$'nin yanlış olduğunu varsayarız. Aksiyomların her sonlu listesi için, bu aksiyomların doğru ve $\psi$'nin yanlış olduğu sayılabilir geçişken bir $M$ modeli vardır (@cor:absm-ctm-parameters). Liste yeterince uzunsa, $\Delta$ ve $\neg \mathrm{CH}$'nin doğru olduğu bir $M[G]$ jenerik genişlemesi vardır (@thm:fnam-zfc, @thm:cnch-not-ch). Demek ki $\psi$, $M[G]$ içinde doğrudur. $M$ ve $M[G]$ modelleri aynı ordinallere sahiptir. @thm:dsdt-shoenfield gereğince $\psi$, $M$ içinde doğrudur, bu bir çelişkidir.
:::

Madde 2, zorlayabildiğimiz başka önermeler için, örneğin Martin aksiyomu için aynı biçimde işler. GCH, $\mathbf{L}$ içinde doğru olduğundan (@thm:gchl-gch), madde 1 GCH'yi de ispatlardan kaldırır. Ayrıca analizin birçok önermesi $\Pi^1_2$ önermesidir: her $x$ gerçek sayısı için aritmetik bir özelliği olan bir $y$ gerçek sayısının var olduğunu söylerler.

::: example ex:dsdt-riemann (Fermat ve Riemann)
Fermat teoremi, bütün $x, y, z \ge 1$ ve $n \ge 3$ tam sayıları için $x^n + y^n \ne z^n$ olduğunu söyler. Demek ki hesaplanabilir bir testin hiçbir zaman başarısız olmadığını söyler. Bu, tek bir “her” niceleyicisi olan aritmetik bir önermedir.

Riemann hipotezi bir fonksiyonun karmaşık sıfırlarından söz eder. Ama aynı zamanda böyle bir önermeye denktir. $d(n)$, $n$'nin bölenlerinin toplamı olsun, $H_n = 1 + \tfrac{1}{2} + \dots + \tfrac{1}{n}$ olsun ve $R_n = H_n + e^{H_n} \log H_n$ olsun. Lagarias'ın bir teoremi gereğince Riemann hipotezi ancak ve ancak şu koşul sağlanıyorsa doğrudur:
$$ d(n) \le R_n \quad \text{şu koşuldaki bütün sayılar için: } n \ge 1 $$ {#eq:dsdt-riemann}
[@lagarias2002]. Bir program her $n$ ve $k$ için $|r_{n, k} - R_n| \le 2^{-k}$ olan bir $r_{n, k}$ rasyonel sayısı hesaplar. Demek ki @eq:dsdt-riemann şunu söyler: bütün $n$ ve $k$ için $d(n) \le r_{n, k} + 2^{-k}$ olur.

*Bundan ne çıkar.* Biri Riemann hipotezini $\mathbf{V} = \mathbf{L}$ ile, ya da CH ile, ya da bir jenerik filtreyle ispatlarsa, ZF içinde bir ispat vardır. Hiçbir zorlama argümanı ZFC'nin ona karar vermediğini gösteremez, çünkü $M$ ve $M[G]$ onun hakkında her zaman aynı görüştedir. *Bundan ne çıkmaz.* Hipotezin ispatlanabilir olup olmadığı sorusu hakkında hiçbir şey öğrenmeyiz. Hipotez yanlışsa, bazı $n$ ve $k$ değerleri bunu gösterir ve ZF onun yanlış olduğunu ispatlar.
:::

::: example ex:dsdt-changes (Üç niceleyici fazladır)
“Her gerçek sayı $\mathbf{L}$ içindedir” cümlesi $\Pi^1_3$ cümlesidir (@exr:dsdt-real-in-l). $M$, ZFC'nin ve $\mathbf{V} = \mathbf{L}$'nin sayılabilir geçişken bir modeli olsun. Cümle $M$ içinde doğrudur. $G$, $M$ üzerinde $\operatorname{Fn}(\omega, 2)$ için jenerik olsun. O zaman $M[G]$, @ex:fnam-cohen-name içindeki yeni gerçek sayıyı içerir ve $\mathbf{L}^{M[G]} = \mathbf{L}^M = M$ olur, çünkü $M$ ve $M[G]$ aynı ordinallere sahiptir. Demek ki cümle $M[G]$ içinde yanlıştır. Zorlama, bir $\Pi^1_3$ cümlesinin doğruluk değerini değiştirir.
:::

::: check chk:dsdt-absoluteness
1. Bir $x$ gerçek sayısı hakkındaki “$x$ hesaplanabilir bir dizidir” önermesi: ZF'nin geçişken modelleri için mutlak mıdır?
2. $M$ sayılabilir geçişken bir model ve $B$, $M$ içinde bir kodu olan bir Borel kümesi olsun. Hangi teorem, $M$ ve $M[G]$'nin “$B$ boştur” önermesi üzerinde aynı görüşte olduğunu söyler?
3. @thm:dsdt-shoenfield için verilen ispatta neden $S^{\omega_1}_x$ ağacının $M$ içinde ve $N$ içinde aynı ağaç olduğunu söylemiyoruz?
4. ZFC tutarlıysa, CH ZFC içinde bir $\Pi^1_2$ cümlesine denk midir?
:::
