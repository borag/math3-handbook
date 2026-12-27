---
title: Çözümler
source: content/F9-forcing/06-independence-of-ch/solutions.md
source_hash: "00d5192e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cnch-opening
1. Yalnız bir tane: $((1, 1), 1)$ ikilisini ekleyin. $0$ sütununda her iki satır da belirlenmiştir ve uyuşur. $2$ sütununda her iki yer de boştur ve bir yeni ikili orada bir fark göstermez.
2. $s$ sonlu bir dizi olsun. $p$ koşullarından, en az bir $\alpha < \kappa$ için $p(\alpha, i) = s(i)$ eşitliğini bütün $i < |s|$ değerlerinde sağlayanların kümesi $M$'dedir. Bu küme yoğundur, çünkü $s$'yi verilen koşulda boş olan bir satıra yazabiliriz. Demek ki $G$ bu kümeyle kesişir.
3. Örneğin “$(g(0, 0), g(0, 1))$ ikilisi nedir?” Dört koşul, $i, j \in \{0, 1\}$ olmak üzere $\{((0, 0), i), ((0, 1), j)\}$ koşullarıdır.
4. Birincisi ve üçüncüsü doğrudur. Birincisi için: $M$'de sayılabilir olan bir ordinal $M[G]$'de de sayılabilirdir, bu yüzden $\omega_1^{M[G]}$ daha küçük değildir. Üçüncüsü için: $\omega_2^M$, sayılabilir $M$ kümesinin bir alt kümesidir. İkincisi $\operatorname{Fn}(\omega, \omega_1^M)$ için yanlıştır.
:::

::: answer chk:cnch-delta-system
1. $\{1, 2, 3\}, \{1, 5, 6\}, \{1, 7, 8\}$ kümeleri, kökü $\{1\}$ olan bir Δ-sistemi oluşturur. $\{1, 2, 3\}$ yerine $\{1, 2, 4\}$ ya da $\{1, 3, 4\}$ de alabiliriz.
2. $\gamma < \omega_1$ olmak üzere $\alpha = \omega^2 \cdot \gamma$ ordinallerini alın. $\alpha < \beta$ bunlardan ikisi ise $\alpha + \omega < \beta$ olur, bu yüzden $B_\alpha \cap B_\beta = \emptyset$. Kök boştur. Bu ailedeki hiçbir sayılamaz Δ-sisteminin kökü boştan farklı değildir, çünkü her nokta kümelerin yalnızca sayılabilir çokluktakinde bulunur.
3. “$R$'den $J$'ye yalnızca sayılabilir çoklukta fonksiyon vardır” cümlesinde.
4. Birincisi bu özelliği taşır, çünkü $J = \omega$ sayılabilirdir. İkincisi, önermenin 2. maddesi gereğince bu özelliği taşımaz. $I = 3$ kümesinin sonlu olması işe yaramaz.
:::

::: answer chk:cnch-cardinals
1. $F(2) = \{1\}$, çünkü $p$, $2$ satırının ilk iki elemanını belirler. $F(5) = \{0, 1, 2, 3\}$, çünkü ilk $1$, $3$ sütunundadır ya da ondan öncedir.
2. $q_b$ koşullarının seçiminde. Teoremde ayrıca sayılabilir çoklukta sayılabilir kümenin birleşiminin sayılabilir olduğunu kullanırız.
3. $F(a)$ kümesinin $M$'de en çok $\aleph_1$ elemanı vardır. $\kappa = \omega_1^M$ için 1. adım başarısız olur, çünkü $\omega_1$'in $\aleph_1$ büyüklüğündeki bir alt kümesi sınırsız olabilir. $\kappa = \omega_2^M$ için adım işe yarar: $\aleph_1$ büyüklüğündeki bir küme, düzenli kardinal $\omega_2$ içinde sınırlıdır. Demek ki bu kısmi sıralı küme $\omega_2^M$'yi ve daha büyük bütün kardinalleri korur.
4. Hayır. $X \in M[G]$, bir $\beta \in M$ ordinali için bir $f: \omega \to \beta$ fonksiyonunun görüntü kümesi olsun. Lemma gereğince $X \subseteq \bigcup_n F(n)$. Bu küme $M$'dedir ve $M$'de sayılabilirdir.
:::

::: answer chk:cnch-theorem
1. $M[G]$, kardinalleri $M$'ninkilerle aynı olan bir ZFC modelidir ve içinde $2^{\aleph_0} \ge \aleph_2$ doğrudur. $2^{\aleph_0} \ge \aleph_7$ bile doğrudur, çünkü $M$'nin $\aleph_7$ tane gerçek sayısı hâlâ oradadır. Demek ki CH, $M$'de olduğu gibi $M[G]$'de de yanlıştır.
2. Görelileştirme ve mutlaklık (Kısım 1.2-1.5), sayılabilir geçişken modeller (Kısım 1.7), kısmi sıralı kümeler ve jenerik filtreler (Bölüm 4) gerekir. Ayrıca adlar, zorlama teoremi ve tutarlılığa geçiş adımı (Bölüm 5) ile Kısım 6.1-6.3 gerekir. Bölüm 2 ve 3 gerekmez. $\mathbf{L}$ modeli yalnızca öbür yarı için kullanılır.
3. $M[G]$'nin gerçek sayıları bizim için sayılabilirdir, çünkü $M[G]$'nin dışında onların bir listesi elimizdedir. $2^{\aleph_0} \ge \aleph_2$ cümlesi, $M[G]$'nin kendisinin, kendi gerçek sayılarının $\omega_1$ uzunluğunda bir listesini içermediğini söyler.
4. Aynı değildirler. İkincisi doğrudur, çünkü “CH ya da $\neg$CH” mantıksal bir doğrudur. Birincisi, ZF tutarlıysa @thm:cnch-independence gereğince yanlıştır.
:::

::: answer chk:cnch-value
1. $\kappa = \omega_9^M$ satır alırız. $M$'de $\aleph_5^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = \aleph_5$ olur. Hausdorff formülü $\aleph_6^{\aleph_0} = \aleph_6 \cdot \aleph_5 = \aleph_6$ eşitliğini, üç adım daha sonra da $\aleph_9^{\aleph_0} = \aleph_9$ eşitliğini verir.
2. Kısmi sıralı küme sayılabilirdir, bu yüzden en çok $2^{\aleph_0} = \aleph_1$ antizinciri vardır ve en çok $\aleph_1^{\aleph_0} = \aleph_1$ güzel ad vardır. Bunların sayısı tam $\aleph_1$'dir, çünkü $M$'deki $x \subseteq \omega$ kümeleri için $\check{x}$ adları güzeldir. Demek ki genişlemede $2^{\aleph_0} = \aleph_1$ olur.
3. $\aleph_{\omega_1}$'in kofinalitesi $\omega_1$'dir ve $\aleph_{\omega_1 + 1}$ düzenlidir. Her ikisi de olanaklıdır. $\aleph_{\omega + \omega}$ ve $\aleph_{\omega_1 + \omega}$ kardinallerinin kofinalitesi $\omega$'dır ve bunlar olanaksızdır.
4. Antizincirlerin sayımında: $\mathbb{P}$'nin sayılabilir bir alt kümesi, bir $\omega \to \mathbb{P}$ fonksiyonunun görüntü kümesidir. ccc olmadan yalnızca en çok $2^\kappa$ antizincir olduğunu biliriz ve süreklilik için $2^\kappa$ sınırını elde ederiz. Bu, $\kappa$'dan büyüktür.
:::

::: answer chk:cnch-force-ch
1. $g_\alpha$ fonksiyonu $M[G]$'nin bir gerçek sayısıdır, bu yüzden 1. madde gereğince $M$'dedir. Doğrudan: $n \in \omega$ olmak üzere bütün $\omega \cdot \alpha + n$ yerlerini belirleyen koşulların kümesi yoğundur ve $G$ bu kümeyle kesişir. Böyle bir koşulun bu yerlerdeki parçası $M$'dedir.
2. $\beta < \omega_1$ için $p_\beta$, $\beta$ üzerinde sabit $0$ değerini alan fonksiyon olsun. Ortak bir genişlemenin tanım kümesi $\omega_1$ olurdu ve bu küme $M$'de sayılabilir değildir.
3. Bir koşul, $\omega_1$'in sayılabilir bir alt kümesinden $2$'ye bir fonksiyondur. $\omega_1 \times 2$ kümesinin sayılabilir bir alt kümesidir. Demek ki en çok $\aleph_1^{\aleph_0} = \aleph_1$ koşul vardır ve bunların sayısı tam $\aleph_1$'dir.
4. $(p_n)$ dizisini ve $a_n$ değerlerini seçebiliriz. Ama $\bigcup_n p_n$ birleşiminin tanım kümesi sonsuz olabilir ve o zaman bu birleşim bir koşul değildir.
:::

::: answer chk:cnch-cohen-reals
1. Birincisi ve üçüncüsü ince ağaçtır: $s$'den $s1111$'e ya da $s11$'e gidin. İkincisi bir ağaçtır ama ince değildir, çünkü $0$'ın bütün genişlemelerini içerir.
2. $c'$ için evet. $T \in M$ ince olsun. Bir koşul $c'$ dizisinin sonlu sayıda terimini belirler. Bu terimleri bir $t \notin T$ dizisine genişletiriz ve $t$'yi çift yerlere yazarız. Böylece yoğunluk gereğince $c' \notin [T]$ olur. $c''$ için hayır: bütün tek yerlerinde $0$ olan diziler $M$'de ince bir ağaç oluşturur ve $c''$ bu ağacın bir dalıdır.
3. Ölçü $2^{-6}$'dır. $I_5$'ten önce $0 + 1 + 2 + 3 + 4 + 5 = 15$ yer vardır, bu yüzden ispat, $|s| = 21$ olmak üzere $2^{15} = 32768$ tane $N_s$ kümesi kullanır.
4. $h(n) = \max(h_1(n), h_2(n))$ olsun. Bu fonksiyon $M[c]$'dedir. @prop:cnch-no-dominating önermesinin 2. maddesi gereğince $M$'nin bütün fonksiyonlarına baskın değildir. Demek ki bir $f \in M$, sonsuz sayıda $n$ için $f(n) > h(n)$ eşitsizliğini sağlar.
:::

::: answer chk:cnch-symmetric
1. $\pi(q) = \{((1, 0), 1), ((0, 0), 0), ((2, 5), 1)\}$. İki koşul bağdaşmaz, çünkü $(0, 0)$ yerinde farklıdırlar. İspat $n$'yi yalnızca $q$'da *boş* olan bir $n'$ satırıyla değiş tokuş eder.
2. $\{2, 7\}$ ve $\{0, 1, 2\}$. İkinci ad için: $\{0, 1, 2\}$ kümesini küme olarak koruyan bir permütasyon adı kendisine taşır, $0$'ı $3$'e gönderen bir permütasyon ise taşımaz. Bir $E$ desteği, her $\pi \in \operatorname{fix}(E)$ permütasyonu $\{0, 1, 2\}$ kümesini koruyacak biçimde olmalıdır. $i \in \{0, 1, 2\}$, $E$'de olmayan bir sayı olsun ve $E$'de olmayan bir $k \ge 3$ alın. $i$ ile $k$'nin değiş tokuşu $\operatorname{fix}(E)$'dedir ve adı değiştirir. Demek ki $E$ üçünü de içerir.
3. Değer bu kümedir. Adın desteği yoktur: her sonlu $E$ için $E$'nin dışında bir çift ve bir tek sayı vardır ve bunların değiş tokuşu adı değiştirir.
4. Hayır. $\dot{a}_n \in \operatorname{dom}(\dot{A})$ adlarının desteği $\emptyset$ değildir. Demek ki $\dot{A}$'nın bir desteği vardır ama $\dot{A}$ *kalıtsal* simetrik değildir.
:::

::: answer chk:cnch-computing
1. İlk ikilide, yani $\{1, 2\}, \{1, 3\}$ ikilisinde. Kök $\{1\}$'dir ve $F_R$ listesi $\{1, 2\}, \{1, 3\}, \{1, 4\}$ kümelerini içerir. Bunların kalan kısımları ayrıktır.
2. $035, 045, 125, 145, 235$ üçlülerinin kalan kısımları $03, 04, 12, 14, 23$'tür. Bunlar $0 - 3 - 2 - 1 - 4 - 0$ döngüsünü oluşturur.
3. $(9^2 - 7^2) \cdot 3^2 = 32 \cdot 9 = 288$.
4. $2^m$. Böyle bir koşul her sütundaki iki elemanı da belirler ve bu iki eleman eşittir. Bir sütunun bir elemanı eksikse, onu satırlar farklı olacak biçimde seçebiliriz.
:::

## Alıştırmalar

::: solution exr:cnch-chain
$\{1, 2\}, \{3, 4\}, \{5, 6\}$ kümeleri ikişer ikişer ayrıktır. Demek ki kökü boş olan bir Δ-sistemi oluştururlar.

Üç üyeli bir sistemin kökü boştan farklı olamaz: kökün bir noktası bütün üyelerde bulunur, oysa her nokta yedi kümenin en çok ikisinde bulunur. Demek ki böyle bir sistemin üyeleri ikişer ikişer ayrıktır ve $k$ üye için $2k$ nokta gerekir. $8$ nokta vardır, bu yüzden $k \le 4$. $\{1, 2\}, \{3, 4\}, \{5, 6\}, \{7, 8\}$ kümeleri $4$'ün olanaklı olduğunu gösterir.
:::

::: solution exr:cnch-countable-family
1. $B_n = \{0, \dots, n\}$ ve $i < j < k$ olsun. O zaman $B_i \cap B_j = B_i$ ve $B_j \cap B_k = B_j$. Bu kümeler farklıdır, bu yüzden üç küme bir Δ-sistemi değildir.
2. @lem:cnch-delta-system ispatını, “sayılamaz” yerine “sonsuz” ve “sayılabilir” yerine “sonlu” koyarak izleriz. Yalnızca $n + 1$ olanaklı büyüklük vardır. Demek ki kümelerin sonsuz çokluktakinin büyüklüğü aynıdır ve hepsinin büyüklüğünün $n$ olduğunu varsayabiliriz. $n$ üzerinde tümevarım kullanırız. $n = 0$ için $J = I$ alın.

   $n > 0$ olsun. Bir $x$ noktası sonsuz sayıda $A_i$'de bulunuyorsa, $x$'i bu kümelerden çıkarın, tümevarım hipotezini kullanın ve $x$'i köke koyun. Her nokta yalnızca sonlu sayıda $A_i$'de bulunuyorsa, $i_0, i_1, i_2, \dots$ indislerini birbiri ardına seçin. $A_{i_0} \cup \dots \cup A_{i_{k - 1}}$ kümesi sonludur, bu yüzden yalnızca sonlu sayıda $A_i$ onunla kesişir. Demek ki öyle bir $i_k$ vardır ki $A_{i_k}$ ondan ayrıktır. $A_{i_k}$ kümeleri ikişer ikişer ayrıktır ve boştan farklıdır; $J = \{i_k : k \in \omega\}$ de sonsuzdur.

   Sınır ilk adımda kullanılır. Sonlu sayıda sonlu kümenin birleşimi sonludur. Bütün büyüklükler olanaklıysa, 1. maddede olduğu gibi her büyüklük yalnızca bir kez ortaya çıkabilir.
:::

::: solution exr:cnch-collapse-antichain
$\alpha < \omega_1$ olmak üzere $\{(0, \alpha)\}$ koşulları ikişer ikişer bağdaşmaz ve bunların sayısı $\aleph_1$'dir.

İkinci antizincir için $\{0, 1\}$'den $\omega_1$'e bütün fonksiyonları, yani $\alpha, \beta < \omega_1$ olmak üzere $\{(0, \alpha), (1, \beta)\}$ koşullarını alın. Bunların farklı olan ikisi $0$'da ya da $1$'de farklıdır, bu yüzden bağdaşmazlar. Sayıları $\aleph_1 \cdot \aleph_1 = \aleph_1$'dir. Antizincir maksimaldir: her $p$ koşulu, $\{0, 1\} \subseteq \operatorname{dom}(q)$ olan bir $q$ koşuluna genişletilebilir ve $q$, $q \restriction \{0, 1\}$ koşulunu genişletir. Demek ki $p$ bir üyeyle bağdaşır.

Bir koşul, $\omega \times \omega_1$ kümesinin sonlu bir alt kümesidir. Bu kümenin büyüklüğü $\aleph_1$'dir ve $\aleph_1$ sonlu alt kümesi vardır. Demek ki bütün kısmi sıralı kümenin büyüklüğü $\aleph_1$'dir.
:::

::: solution exr:cnch-aleph-three
$\omega_3^M$ kardinali $M$'de düzenlidir, bu yüzden kofinalitesi sayılamazdır ve GCH, $M$'de $\aleph_3^{\aleph_0} = \aleph_3$ eşitliğini verir (@prop:cof-gch-powers önermesinin 3. maddesi). @thm:cnch-continuum gereğince $M[G]$'de $2^{\aleph_0} = \aleph_3$ olur.

$M$'de $\omega_1$ ile $M$'nin gerçek sayılarının kümesi arasında birebir örten bir fonksiyon vardır. Bu fonksiyon $M[G]$'dedir ve $\omega_1$ orada da aynıdır. Demek ki $M[G]$'nin gerçek sayılarından tam $\aleph_1$ tanesi $M$'dedir. $M$'de olmayanlar yalnızca $\aleph_2$ ya da daha az olsaydı, $M[G]$'nin en çok $\aleph_1 + \aleph_2 = \aleph_2$ gerçek sayısı olurdu. Demek ki $\aleph_3$ gerçek sayı $M$'de değildir.
:::

::: solution exr:cnch-power-omega-one
$M$ ile $M[G]$'nin kardinalleri aynıdır. @thm:cnch-continuum gereğince $M[G]$'de $2^{\aleph_0} = \aleph_2$ olur, bu yüzden $2^{\aleph_1} \ge \aleph_2$.

Öbür yön için $M$'de $\omega_1$'in alt kümelerinin güzel adlarını sayarız. $\aleph_2$ koşul vardır ve her antizincir sayılabilirdir. Demek ki en çok $\aleph_2^{\aleph_0} = \aleph_2$ antizincir vardır. $\omega_1$'in bir alt kümesi için bir güzel ad, uzunluğu $\omega_1$ olan bir antizincir dizisidir. Demek ki en çok $\aleph_2^{\aleph_1}$ güzel ad vardır ve bu sayı, $\aleph_1 < \operatorname{cf} \aleph_2$ olduğundan @prop:cof-gch-powers önermesinin 3. maddesi gereğince $\aleph_2$'dir. @prop:fnam-nice-names gereğince $\omega_1$'in $M[G]$'deki her alt kümesi bu adlardan birinin değeridir. Adların listesi $M$'dedir, bu yüzden $M[G]$'de $\omega_2$'den $\mathcal{P}(\omega_1)$ üzerine örten bir dönüşüm vardır.

*$2^{\aleph_2}$'nin değeri.* Aynı yolla, $M$'deki GCH gereğince $\omega_2$'nin alt kümeleri için en çok $\aleph_2^{\aleph_2} = \aleph_3$ güzel ad vardır. Demek ki $M[G]$'de $2^{\aleph_2} \le \aleph_3$ olur ve Cantor teoremi gereğince $2^{\aleph_2} = \aleph_3$.
:::

::: hint exr:cnch-aleph-omega-rows
$M[G]$'de $2^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} \ge \kappa^{\aleph_0}$ olur.
:::

::: solution exr:cnch-aleph-omega-rows
1. $\mu$, $M$'nin $\kappa^{\aleph_0}$ dediği kardinal olsun. Kardinaller $M$'de ve $M[G]$'de aynıdır.

   *En çok $\mu$.* $M$'de $\kappa$ koşul, en çok $\mu$ antizincir ve $\omega$'nın alt kümeleri için en çok $\mu^{\aleph_0} = \mu$ güzel ad vardır. @thm:cnch-continuum ispatındaki gibi, $M[G]$'de $2^{\aleph_0} \le \mu$ olur.

   *En az $\mu$.* $M[G]$'de çalışırız. @thm:cnch-not-ch gereğince $2^{\aleph_0} \ge \kappa$. Demek ki $2^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} \ge \kappa^{\aleph_0}$; buradaki son kuvvet $M[G]$'nin kuvvetidir. $\omega$'dan $\kappa$'ya bütün fonksiyonların kümesi, $M$'de olan fonksiyonları içerir ve bunların sayısı $\mu$'dür. Demek ki $\kappa^{\aleph_0} \ge \mu$.
2. 1\. madde gereğince $\aleph_\omega^{\aleph_0}$'ı $M$'de hesaplarız. Bu en az $2^{\aleph_0} = \aleph_{\omega + 5}$'tir. En çok $\aleph_{\omega + 5}^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = \aleph_{\omega + 5}$'tir. Demek ki $M[G]$'de $2^{\aleph_0} = \aleph_{\omega + 5}$ olur: yeni satırlar sürekliliği değiştirmez.
:::

::: hint exr:cnch-perfect-set
$\operatorname{Fn}(2^{< \omega}, 2^{< \omega})$ koşulları, $2^{< \omega}$ ağacının her düğümüne sonlu bir kelime yazan bir $d$ fonksiyonu verir. Bir $y$ dalı boyunca kelimeleri okuyun ve aralarına $y$'nin basamaklarını yazın.
:::

::: solution exr:cnch-perfect-set
*Jenerik bir $d$ fonksiyonu.* $\mathbb{Q} = \operatorname{Fn}(2^{< \omega}, 2^{< \omega})$ olsun. Bu kısmi sıralı küme ve $\operatorname{Fn}(\omega, 2)$, $M$'de sayılabilirdir ve her ikisinde de her koşulun bağdaşmayan iki genişlemesi vardır. $M$'de uygulanan @thm:fpos-countable-atomless gereğince $\omega^{< \omega}$'nın her iki kısmi sıralı kümeye yoğun gömmeleri vardır. İki kez kullanılan @prop:fnam-dense-embedding gereğince $\mathbb{Q}$ üzerinde, $M$ üzerinde jenerik olan ve $M[H] = M[c]$ eşitliğini sağlayan bir $H$ filtresi vardır. $d = \bigcup H$ olsun. Bu, $2^{< \omega}$'dan $2^{< \omega}$'ya bir fonksiyondur.

*Ağaç.* $s \in 2^n$ için $w(s)$ şu sonlu kelime olsun:
$$ w(s) = d(\emptyset)\; s(0)\; d(s \restriction 1)\; s(1)\; d(s \restriction 2) \dots s(n - 1)\; d(s) . $$
$s \subseteq s'$ ise $w(s) \subseteq w(s')$ olur. $w(s0)$ ve $w(s1)$ kelimeleri $w(s)0$ ve $w(s)1$ ile başlar, bu yüzden bağdaşmazlar. $T \in M[c]$, $w(s)$ kelimelerinin bütün başlangıç parçalarının kümesi olsun. Bu bir ağaçtır ve her elemanı bir $w(s)$'nin başlangıç parçasıdır, bu yüzden $T$'de bağdaşmayan $w(s0)$ ve $w(s1)$ genişlemeleri vardır. Demek ki $T$ mükemmeldir.

*Dallar.* $x \in [T]$ olsun. Her $n$ için, bir $s \in 2^n$ dizisinin $w(s)$ kelimesi $x$'in başlangıç parçasıdır. Bunu görmek için $n$ üzerinde tümevarım kullanın. $n = 0$ durumu doğrudur, çünkü $T$'nin her uzun elemanı $d(\emptyset)$ ile başlar. $s \in 2^n$ olmak üzere $w(s) \subseteq x$ ise, $x$'in sonraki $i$ basamağı $w(si) \subseteq x$ verir, çünkü $T$'nin $w(s)i$ ile başlayan her uzun elemanı $w(si)$ ile başlar.

*Her dal bir Cohen gerçek sayısıdır.* $S \in M$ ince bir ağaç olsun. $D$, $p \in \mathbb{Q}$ koşullarından, iki özelliği taşıyan bir $n$'nin var olduğu koşulların kümesi olsun. $p$ koşulu $d$'yi uzunluğu en çok $n$ olan bütün dizilerde belirler ve $p$'nin $s \in 2^n$ için verdiği $w(s)$ kelimelerinin hepsi $S$'nin dışındadır. $D$ kümesi $M$'dedir. Yoğun olduğunu gösterelim. $p$ bir koşul olsun. $n$'yi $\operatorname{dom}(p)$'deki her dizinin uzunluğundan büyük seçin. $p$'yi, uzunluğu $n$'den küçük olan ve $p$'nin tanımlı olmadığı bütün dizilere $\emptyset$ değeriyle genişletin. Şimdi $2^n$ tane $s \in 2^n$ dizisinin her biri için $w(s)$ kelimesi, son parçası $d(s)$ dışında bilinir. $S$ ince olduğundan $d(s)$'yi $w(s) \notin S$ olacak biçimde seçebiliriz. Yeni koşul $D$'dedir.

Demek ki $H$, $D$ ile kesişir. $n$ bu koşulun sayısı olsun. Her $x \in [T]$, bir $s \in 2^n$ için $w(s)$ ile başlar ve $w(s) \notin S$. Demek ki $x \notin [S]$. Bu, her ince $S \in M$ için doğrudur ve @thm:cnch-cohen-real gereğince $x$, $M$ üzerinde bir Cohen gerçek sayısıdır.
:::

::: solution exr:cnch-null-sets
1. $T$'nin ince olduğunu gösterelim. İnce değilse, bir $s$'nin bütün genişlemeleri $T$'dedir ve @lem:cnch-nowhere-dense ispatı gereğince $N_s \subseteq [T]$ olur. O zaman $N_s$ sıfır ölçülüdür. $x \mapsto \sum_n x(n) 2^{-n-1}$ dönüşümü $N_s$'yi uzunluğu $2^{-|s|}$ olan kapalı bir aralığın üzerine gönderir ve sıfır ölçülü kümeleri sıfır ölçülü kümelere gönderir. Bu, @thm:leb-interval-not-null ile çelişir. Demek ki $T$ incedir ve @thm:cnch-cohen-real gereğince $c \notin [T]$.
2. $I_n$, @prop:cnch-ground-null ispatındaki bloklar olsun. $Z_n$, $x \in 2^\omega$ dizilerinden, $x(k) = 0$ eşitliğini bütün $k \in I_n$ için sağlayanların kümesi olsun ve $H$ şöyle tanımlansın:
   $$ H = \bigcap_m \bigcup_{n \ge m} Z_n . $$
   $Z_n$ kümesi, $N_s$ kümelerinin sonlu bir birleşimidir ve bunların ölçülerinin toplamı $2^{-(n + 1)}$'dir. Demek ki $\bigcup_{n \ge m} Z_n$, toplamı $2^{-m}$ olan $N_s$ kümeleriyle örtülür ve $H$ sıfır ölçülüdür. $m$ numaralı üyesi bu sonlu $s$ kelimelerinin bir listesi olan dizi $M$'dedir, çünkü orada tanımlanır. Kod budur. Şimdi $c \in H$ olur: her $m$ için, $p$ koşullarından, en az bir $n \ge m$ için $p(k) = 0$ eşitliğini bütün $k \in I_n$ değerlerinde sağlayanların kümesi yoğundur ve $M$'dedir.

   Demek ki “kodu $M$'de olan hiçbir sıfır ölçülü kümede değildir” önermesi Cohen gerçek sayıları için yanlıştır. Bu öbür özelliği taşıyan gerçek sayılara $M$ üzerinde *rastgele gerçek sayılar* denir. Bunlar başka bir kısmi sıralı kümeden gelir.
:::

::: solution exr:cnch-ch-stays
$M$'deki birebir örten bir $\omega \times \omega \to \omega$ fonksiyonu, $M$'de $\operatorname{Fn}(\omega \times \omega, 2)$ ile $\operatorname{Fn}(\omega, 2)$ arasında bir izomorfizma verir. Demek ki $M[c]$, @exr:cnch-aleph-omega-rows alıştırmasındaki gibi, $\kappa = \omega$ ile elde edilen bir genişlemedir. O alıştırmanın 1. maddesi gereğince $M[c]$'nin $2^{\aleph_0}$'ı, $M$'nin $\aleph_0^{\aleph_0}$ dediği kardinaldir ve bu, $M$'nin $2^{\aleph_0}$'ıdır.

CH $M$'de doğruysa, $M$'de ve $M[c]$'de $2^{\aleph_0} = \aleph_1$ olur ve $\aleph_1$ her ikisinde aynı kardinaldir. $2^\omega \cap M$ kümesinin $M[c]$'deki büyüklüğü, $M$'deki birebir örten bir fonksiyon sayesinde $\aleph_1 = 2^{\aleph_0}$'dır. Bu küme @prop:cnch-ground-null gereğince sıfır ölçülüdür. Demek ki eski gerçek sayılar bütün gerçek sayılar kadar çoktur ve sıfır ölçülü bir küme oluştururlar.
:::

::: hint exr:cnch-stationary
$\alpha$'yı $C$'nin $\alpha$'dan büyük en küçük elemanına gönderen fonksiyona yaklaşın.
:::

::: solution exr:cnch-stationary
@thm:cnch-ccc-cardinals gereğince $\omega_1$, $M$'de ve $M[G]$'de aynı ordinaldir.

1. $M[G]$'de $f(\alpha)$, $\alpha < \omega_1$ için $C$'nin $\alpha$'dan büyük en küçük elemanı olsun. @lem:cnch-approximation gereğince öyle bir $F \in M$ vardır ki $f(\alpha) \in F(\alpha) \subseteq \omega_1$ olur ve $F(\alpha)$, $M$'de sayılabilirdir. $M$'de çalışırız. $\omega_1$'in sayılabilir bir alt kümesi sınırlıdır, bu yüzden $F(\alpha)$'nın bütün elemanlarından büyük bir $h(\alpha) < \omega_1$ vardır. $D$ şu küme olsun:
   $$ D = \{\delta < \omega_1 : \delta > 0 \text{ bir limit ordinaldir ve } h(\alpha) < \delta \text{, şunların her biri için: } \alpha < \delta\} . $$
   $D$'nin elemanlarının $\omega_1$'den küçük olan bir supremumu $D$'dedir. Demek ki $D$ kapalıdır. $D$'nin sınırsız olduğunu görmek için $\delta_0 < \omega_1$ olsun. $\delta_{n + 1} > \delta_n$ ordinalini, $\alpha \le \delta_n$ olan bütün $h(\alpha)$'lardan büyük seçin. Bu olanaklıdır, çünkü bunlar sayılabilir çoklukta ordinaldir. O zaman $\sup_n \delta_n \in D$ olur. Demek ki $D$, $M$'de bir club'dır. $M[G]$'de de bir club'dır, çünkü $\omega_1$'de kapalı ve sınırsız olmak, $D$ ile $\omega_1$'in bir $\Delta_0$ özelliğidir.

   $\delta \in D$ olsun. $\alpha < \delta$ için $\alpha < f(\alpha) < h(\alpha) < \delta$ ve $f(\alpha) \in C$ olur. Demek ki $C$, $\delta$'da sınırsızdır ve $C$ kapalı olduğundan $\delta \in C$. Buradan $D \subseteq C$ çıkar.
2. $C \in M[G]$, $\omega_1$'de bir club olsun. $D$'yi 1. maddeden alın. $S$, $M$'de durağan olduğundan $S \cap D$ kümesi boş değildir. Demek ki $S \cap C$ boş değildir.
:::

::: hint exr:cnch-diamond
Bir $A \subseteq \omega_1$ kümesi ve bir $C$ club'ı için adlar verildiğinde, $p_0 \ge p_1 \ge \dots$ dizisini, $q = \bigcup_n p_n$ koşulu $A \cap \delta$'yı bilecek ve $\delta \in C$ olduğunu zorlayacak biçimde kurun; burada $\delta$, $\operatorname{dom}(q) \subseteq \delta$ olan bir limit ordinaldir. $q$'ya hâlâ ne ekleyebilirsiniz?
:::

::: solution exr:cnch-diamond
@thm:cnch-force-ch teoreminin 1. maddesi gereğince $\omega_1$, $M$'de ve $M[G]$'de aynıdır. $(A_\alpha)$ dizisi $g$'den tanımlanır, bu yüzden $M[G]$'dedir ve $A_\alpha \subseteq \alpha$ olur. $A \subseteq \omega_1$ olsun ve $C$, $\omega_1$'de bir club olsun; her ikisi de $M[G]$'de olsun. $A \cap \delta = A_\delta$ eşitliğini sağlayan bir $\delta \in C$ arıyoruz.

$\dot{A}$ ve $\dot{C}$ bu iki kümenin adları olsun ve $p \in G$, $\dot{A} \subseteq \check{\omega}_1$ olduğunu ve $\dot{C}$'nin $\check{\omega}_1$'de bir club olduğunu zorlasın. $r \le p$ olsun. $r$'nin altında bir koşul kurarız.

*İki küçük adım.* $M$'de çalışırız. $q \le p$ ve $\beta < \omega_1$ olsun.

- $q' \Vdash \dot{A} \cap \check{\beta} = \check{a}$ olacak biçimde $q' \le q$ ve $a \in M$ vardır. $H$, $q \in H$ olan bir jenerik filtre olsun. $\dot{A}_H \cap \beta$ kümesi sayılabilir bir ordinalin alt kümesidir. Bu yüzden $M$'deki birebir örten bir fonksiyon onu $\omega$'dan ya da bir doğal sayıdan $2$'ye bir fonksiyona çevirir ve teoremin 1. maddesi gereğince bu fonksiyon $M$'dedir. Demek ki bir $q' \in H$ koşulu, bir $a \in M$ için $\dot{A} \cap \check{\beta} = \check{a}$ olduğunu zorlar ve bu koşulu $q$'nun altında alabiliriz.
- $\beta < \gamma < \omega_1$ ve $q' \Vdash \check{\gamma} \in \dot{C}$ olacak biçimde $q' \le q$ ve $\gamma$ vardır. Bu doğrudur, çünkü $p$, $\dot{C}$'nin sınırsız olduğunu zorlar.

*Dizi.* $p_0 = r$ olsun ve $\delta_0 < \omega_1$, $\operatorname{dom}(r) \subseteq \delta_0$ olacak biçimde olsun. $p_n$ ve $\delta_n$ verilmişse iki adımı kullanın. Şunu sağlayan bir $p_{n + 1} \le p_n$, bir $a_n$ kümesi ve bir $\gamma_n > \delta_n$ ordinali elde ederiz:
$$ p_{n + 1} \Vdash \dot{A} \cap \check{\delta}_n = \check{a}_n \wedge \check{\gamma}_n \in \dot{C} . $$
$\delta_{n + 1} < \omega_1$, $\gamma_n$'den ve $\operatorname{dom}(p_{n + 1})$'in bütün elemanlarından büyük olsun. $M$'deki seçim aksiyomuyla bütün dizi $M$'dedir.

$q = \bigcup_n p_n$, $\delta = \sup_n \delta_n = \sup_n \gamma_n$ ve $a = \bigcup_n a_n$ olsun. @lem:cnch-union-condition gereğince $q$, bütün $p_n$'lerin altında bir koşuldur. $\dot{A} \cap \check{\delta} = \check{a}$ olduğunu zorlar. $\dot{C}$'nin $\check{\delta}$'da sınırsız olduğunu zorlar, bu yüzden $q \Vdash \check{\delta} \in \dot{C}$. Ayrıca $\operatorname{dom}(q) \subseteq \delta$, bu yüzden $q$, $\xi < \delta$ olmak üzere $\delta + \xi$ yerlerinde hiçbir şeyi belirlemez. Oraya $a$'yı yazarız; $q^*$ şu olsun:
$$ q^* = q \cup \{(\delta + \xi, 1) : \xi \in a\} \cup \{(\delta + \xi, 0) : \xi \in \delta \setminus a\} . $$
Bu bir koşuldur, çünkü $\delta$ sayılabilirdir. $q^* \in G$ ise $A_\delta = a = A \cap \delta$ ve $\delta \in C$ olur.

Her $r \le p$ koşulunun altında böyle bir $q^*$ olduğunu gösterdik. Demek ki bu koşulların kümesi $p$'nin altında yoğundur. Bu küme @thm:fnam-definability gereğince $M$'dedir ve $G$, @prop:fpos-dense-below gereğince onunla kesişir. Demek ki $\{\alpha < \omega_1 : A \cap \alpha = A_\alpha\}$, $M[G]$'nin her $C$ club'ı ile kesişir ve orada durağandır. Bu, $M[G]$'deki her $A \subseteq \omega_1$ için doğrudur, bu yüzden $(A_\alpha)$ bir elmas dizisidir.
:::

::: solution exr:cnch-no-list
1. $E \subseteq \omega$ sonlu olsun. Farklı $n, n' \notin E$ sayılarını alın ve $\pi$ bunları değiş tokuş etsin. O zaman $\pi \in \operatorname{fix}(E)$. $\pi \dot{\ell}$ adının $(\operatorname{op}(\check{n}, \dot{a}_{n'}), \mathbb{1})$ elemanı vardır. $\dot{\ell}$ adının ise birinci parçası $\check{n}$ olan yalnız bir elemanı vardır ve bu $(\operatorname{op}(\check{n}, \dot{a}_n), \mathbb{1})$'dir. Demek ki $\pi \dot{\ell} \ne \dot{\ell}$ ve $E$ bir destek değildir.

   Bu, listenin *bir adının* $\mathrm{HS}$'de olmadığını gösterir. Listenin başka birçok adı vardır ve bunlardan biri simetrik olabilir. @thm:cnch-no-choice ispatı bunların hepsini aynı anda dışlar.
2. @lem:cnch-hs gereğince $A \in N$. $f: \omega \to A$ fonksiyonunun $N$'de olduğunu ve görüntü kümesinin sonsuz olduğunu varsayalım. $N$'de $h(k)$'yi, $f(m) \notin \{h(0), \dots, h(k - 1)\}$ koşulunu sağlayan en küçük $m$ için $f(m)$ değeri olarak tanımlarız. O zaman $h$, $\omega$'dan $A$'ya birebir bir fonksiyondur ve $N$'dedir, çünkü $N$ bir ZF modelidir. Bu, @thm:cnch-no-choice ile çelişir.
3. Böyle bir dizinin $N$'de olduğunu varsayalım. $\omega$'nın iki farklı $a, b$ alt kümesi karşılaştırılabilir: farklı oldukları en küçük sayı $b$'ye aitse $a < b$ olsun. Bu, $\mathcal{P}(\omega)$ üzerinde seçim kullanmadan tanımlanan bir tam sıralamadır. Demek ki $N$, sonlu $F_0$ kümesinin elemanlarını artan sırada, sonra $F_1$'inkileri yazabilir ve böyle devam edebilir. Sonuç, $\omega$'nın bir alt kümesinden $A$ üzerine örten bir fonksiyondur. $A$ sonsuz olduğundan, $\omega$'dan $A$'ya görüntü kümesi sonsuz olan bir fonksiyon elde ederiz. Bu, 2. madde ile çelişir.
:::

::: hint exr:cnch-continuity
$a \subseteq \omega$ kümesini $\sum_{n \in a} 2 \cdot 3^{-n-1}$ sayısına gönderin. $A$'nın görüntüsü, birebir dizisi olmayan sonsuz ve sınırlı bir gerçek sayılar kümesidir.
:::

::: solution exr:cnch-continuity
$N$'de çalışırız. $a \subseteq \omega$ için $r(a) = \sum_{n \in a} 2 \cdot 3^{-n-1}$ olsun. Bu, $[0, 1]$'in bir noktasıdır ve $r$ fonksiyonu birebirdir: $n$, $a$ ile $a'$'nün farklı olduğu en küçük sayı ise, $r(a)$ ile $r(a')$ arasındaki fark en az $2 \cdot 3^{-n-1} - \sum_{k > n} 2 \cdot 3^{-k-1} = 3^{-n-1}$'dir. Demek ki $B = r[A]$, $[0, 1]$'in sonsuz bir alt kümesidir ve $\omega$'dan $B$'ye birebir bir fonksiyon yoktur.

*Bir yığılma noktası.* $J_0 = [0, 1]$ olsun. $J_n$, $B$'nin sonsuz sayıda noktasını içeren kapalı bir aralık ise, onu iki yarıya bölün. En az bir yarı $B$'nin sonsuz sayıda noktasını içerir. Sol yarı içeriyorsa $J_{n + 1}$ sol yarı, içermiyorsa sağ yarı olsun. Bu, seçim gerektirmez. $b$, bütün $J_n$'lerin ortak noktası olsun. O zaman $b$'nin çevresindeki her açık aralık bir $J_n$ içerir, bu yüzden $B$'nin sonsuz sayıda noktasını içerir.

*Fonksiyon.* $B' = B \setminus \{b\}$ olsun. $x \in B'$ için $f(x) = 1$, bütün diğer $x$'ler için $f(x) = 0$ olsun. O zaman $f(b) = 0$ olur ve $b$'nin her komşuluğunda $f(x) = 1$ olan bir $x$ vardır. Demek ki $f$, $b$'de sürekli değildir.

*Diziler.* $x_n \to b$ olsun. Sonsuz sayıda $n$ için $x_n \in B'$ olduğunu varsayalım. Bu $x_n$'ler, $B'$'de limiti $b \notin B'$ olan bir dizi oluşturur. Bu dizinin yalnızca sonlu sayıda değeri olsaydı, bir değer sonsuz kez ortaya çıkardı ve bu değer limit olurdu. Demek ki sonsuz sayıda değeri vardır. Tekrarlar atılınca $\omega$'dan $B$'ye birebir bir fonksiyon olur, oysa böyle bir fonksiyon yoktur. Demek ki sonlu sayıda $n$ dışında bütün $n$'ler için $x_n \notin B'$ ve $f(x_n) \to 0 = f(b)$ olur.

*Seçimin kullanımı.* Alışılmış ispat, $b$'de sürekli olmayan bir fonksiyon alır. Demek ki bir $\varepsilon > 0$ ve her $n$ için, $|x - b| < 1 / (n + 1)$ ve $|f(x) - f(b)| \ge \varepsilon$ koşullarını sağlayan $x$ noktalarının kümesi boştan farklıdır. İspat sonra bu kümelerin her birinden bir $x_n$ *seçer*. Bu, gerçek sayı kümeleri için sayılabilir seçimdir. $N$'de bizim fonksiyonumuz bunun başarısız olduğunu gösterir.
:::

::: hint exr:cnch-one-real
$x$ için bir güzel ad kaç satır kullanır?
:::

::: solution exr:cnch-one-real
$\mathbb{P} = \operatorname{Fn}(\kappa \times \omega, 2)$ olsun ve $\nu = \bigcup_n \{\check{n}\} \times C_n$, $\nu_G = x$ olan bir güzel ad olsun (@prop:fnam-nice-names). $M$'de çalışırız. Her $C_n$ bir antizincirdir, bu yüzden sayılabilirdir. Her koşul sonludur. Demek ki $\bigcup_n C_n$'nin koşullarında yalnızca sayılabilir çoklukta satır ortaya çıkar. $S \subseteq \kappa$, $M$'de bütün bu satırları içeren sayılabilir sonsuz bir küme olsun.

*$G$'nin $S$'deki parçası.* $\mathbb{P}_S = \operatorname{Fn}(S \times \omega, 2)$ ve $G_S = G \cap \mathbb{P}_S$ olsun. Bu, $\mathbb{P}_S$ üzerinde bir filtredir, çünkü iki üyesinin birleşimi sonludur ve $\bigcup G$'nin içindedir. $M$ üzerinde jeneriktir: $D \in M$, $\mathbb{P}_S$'de yoğun olsun ve $D'$, $p \in \mathbb{P}$ koşullarından $S \times \omega$'daki parçası $D$'de olanların kümesi olsun. O zaman $D' \in M$. $p \in \mathbb{P}$ için, $p$'nin $S \times \omega$'daki parçasının altında bir $q \in D$ alın. O zaman $p \cup q$ bir fonksiyondur ve $D'$'dedir. Demek ki $D'$ yoğundur ve bir $p \in G \cap D'$ vardır. Bunun $S \times \omega$'daki parçası $p$'den daha zayıftır, bu yüzden $G$'dedir ve $G_S \cap D$'dedir.

*Gerçek sayı.* $n \in x$, ancak ve ancak $C_n \cap G \ne \emptyset$ ise doğrudur ve $C_n \subseteq \mathbb{P}_S$ kapsamasından dolayı bu, $C_n \cap G_S \ne \emptyset$ olmasına denktir. Demek ki $x \in M[G_S]$.

*Bir Cohen gerçek sayısı.* $e: \omega \to S \times \omega$, $M$'de birebir örten bir fonksiyon olsun. Bu fonksiyon $M$'de $\operatorname{Fn}(\omega, 2)$ ile $\mathbb{P}_S$ arasında bir izomorfizma verir. Demek ki $c = (\bigcup G_S) \circ e$, $M$ üzerinde bir Cohen gerçek sayısıdır ve $M[c] = M[G_S]$ olur. Buradan $x \in M[c]$ çıkar.
:::

::: solution exr:cnch-aleph-omega-one
1. $M$'de çalışırız. $f: \omega \to \kappa$ olsun. Her $n$ için $f(n) < \omega_{\alpha_n}$ olan en küçük $\alpha_n < \omega_1$ ordinalini alın. Sayılabilir çoklukta sayılabilir ordinalin supremumu sayılabilirdir. Demek ki bu supremum bir $\alpha < \omega_1$ ordinalidir ve $f$, $\omega$'dan $\omega_\alpha$'ya bir fonksiyondur. Demek ki $\omega$'dan $\kappa$'ya her fonksiyon, $\alpha < \omega_1$ olmak üzere bütün $\omega \to \omega_\alpha$ fonksiyonlarının oluşturduğu $\aleph_1$ kümeden birindedir. GCH gereğince bu kümelerin her birinin en çok $\aleph_\alpha^{\aleph_\alpha} = 2^{\aleph_\alpha} = \aleph_{\alpha + 1} < \kappa$ elemanı vardır. Birleşim sınırı (@thm:crd-union-bound) gereğince $\kappa^{\aleph_0} \le \aleph_1 \cdot \kappa = \kappa$.
2. @thm:cnch-continuum gereğince, $M$ üzerinde $\operatorname{Fn}(\kappa \times \omega, 2)$ kümesinde jenerik bir $G$ için $M[G]$'de $2^{\aleph_0} = \kappa$ olur. Kardinaller ve $\omega_1$ her iki modelde aynıdır, bu yüzden $M[G]$'de $\kappa = \omega_{\omega_1}$. Şimdi @cor:cnch-values ispatındaki gibi modellerden tutarlılığa geçeriz: @thm:gchl-consistency gereğince GCH ile birlikte ZFC tutarlıdır ve @thm:fnam-consistency teoreminin bu taban teori için olan biçimini kullanırız. $\aleph_{\omega_1}$ kardinali tekildir, çünkü kofinalitesi $\omega_1$'dir.
3. *En az.* $M[G]$'de $2^{\aleph_1} \ge 2^{\aleph_0} = \aleph_{\omega_1}$ olur. @cor:cof-cof-power gereğince $\operatorname{cf} 2^{\aleph_1} > \aleph_1$ ve $\operatorname{cf} \aleph_{\omega_1} = \omega_1$. Demek ki $2^{\aleph_1} \ne \aleph_{\omega_1}$ ve $2^{\aleph_1} \ge \aleph_{\omega_1 + 1}$.

   *En çok.* $M$'de $\omega_1$'in alt kümelerinin güzel adlarını sayarız. En çok $\kappa^{\aleph_0} = \kappa$ antizincir, dolayısıyla en çok $\kappa^{\aleph_1} \le \kappa^\kappa = 2^\kappa$ güzel ad vardır. GCH gereğince bu, $\kappa^+ = \aleph_{\omega_1 + 1}$'dir.
:::

::: hint exr:cnch-linear-order
2\. madde için $p$ iki adın eşit olduğunu zorlasın ve yalnızca $E_1 \cup E_2$'nin satırlarını kullanın. $\pi, \pi' \in \operatorname{fix}(E_1 \cap E_2)$ ve $\pi(p), \pi'(p) \in G$ olduğunu varsayın. $\pi \sigma_1$ ile $\pi' \sigma_1$'in değerinin aynı olduğunu gösterin: $E_2 \setminus E_1$'i yeni satırlara taşıyın. 3. madde için $(\sigma, t)$ ikililerinin yörüngelerini numaralandırın; burada $t$, görüntü kümesi $\sigma$'nın desteği olan sonlu bir sayı dizisidir.
:::

::: solution exr:cnch-linear-order
1. $p \restriction E$'nin $\varphi(\bar{\tau})$'yu zorlamadığını varsayalım. O zaman $\neg \varphi$ için @lem:cnch-truth-n lemmasının 1. maddesi gereğince $q \Vdash_N \neg \varphi(\bar{\tau})$ olan bir $q \le p \restriction E$ vardır. $F$, $E$'nin dışında olup $p$'de ortaya çıkan satırların sonlu kümesi olsun. $E \cup F$'nin dışında, satırları $q$'da boş olan aynı sayıda sayı seçin. $\pi \in \operatorname{fix}(E)$, $F$'yi bu sayıların kümesiyle değiş tokuş etsin. Lemmanın 3. maddesi gereğince $\pi(p) \Vdash_N \varphi(\bar{\tau})$. $\pi(p)$ ve $q$ koşulları bağdaşır: $E$'nin satırlarında $\pi(p)$ koşulu $p \restriction E \subseteq q$'dur, $\pi(p)$'nin diğer satırlarında ise $q$ boştur. Ortak bir genişleme $\varphi(\bar{\tau})$'yu ve $\neg \varphi(\bar{\tau})$'yu zorlar, bu da olanaksızdır.
2. $\sigma_1, \sigma_2 \in \mathrm{HS}$ adlarının destekleri $E_1$ ve $E_2$ olsun ve her ikisinin değeri $x$ olsun. $E = E_1 \cap E_2$, $F_1 = E_1 \setminus E$ ve $F_2 = E_2 \setminus E$ olsun. Bir $p \in G$, $\sigma_1 = \sigma_2$ olduğunu zorlar. 1. madde gereğince $p$'de yalnızca $E_1 \cup E_2$'nin satırlarının ortaya çıktığını varsayabiliriz.

   *İddia.* $\pi, \pi' \in \operatorname{fix}(E)$ ve $\pi(p), \pi'(p) \in G$ ise $(\pi \sigma_1)_G = (\pi' \sigma_1)_G$ olur. Bunu ispatlamak için, $F_2$'den $\omega \setminus (E \cup \pi[F_1] \cup \pi'[F_1])$ kümesine öyle bir birebir $h$ fonksiyonu ararız ki her $n \in F_2$ için $p$'nin $n$ satırı $g$'nin $h(n)$ satırının bir parçası olsun. Böyle bir $h$ vardır, çünkü verilen sonlu kümenin dışındaki bazı satırlarda bu örüntüyü taşıyan koşullar yoğundur. $\rho \in \mathcal{G}$, $E$ üzerinde özdeşlik, $F_1$ üzerinde $\pi$'ye ve $F_2$ üzerinde $h$'ye eşit olsun. $\eta \in \mathcal{G}$, $E$ üzerinde özdeşlik, $F_1$ üzerinde $\pi'$'ye ve $F_2$ üzerinde $h$'ye eşit olsun. Sonlu bir küme üzerindeki birebir bir fonksiyon $\mathcal{G}$'nin bir elemanına genişler, bu yüzden $\rho$ ve $\eta$ vardır. Şimdi $\rho(p) \in G$ olur: $E$'nin ve $\pi[F_1]$'in satırlarında $\pi(p)$'ye eşittir ve $h(n)$ satırları bu biçimde seçilmiştir. Aynı yolla $\eta(p) \in G$.

   @lem:cnch-truth-n lemmasının 3. maddesi gereğince $\rho(p) \Vdash_N \rho \sigma_1 = \rho \sigma_2$ ve $\eta(p) \Vdash_N \eta \sigma_1 = \eta \sigma_2$. $\pi$ ve $\rho$ permütasyonları $E_1$ üzerinde aynıdır. Demek ki $\rho^{-1} \pi \in \operatorname{fix}(E_1)$ ve $\pi \sigma_1 = \rho \sigma_1$. Aynı yolla $\pi' \sigma_1 = \eta \sigma_1$ olur; $\rho$ ve $\eta$, $E_2$ üzerinde aynı olduğundan $\rho \sigma_2 = \eta \sigma_2$ olur. Hepsi birlikte şunu verir:
   $$ (\pi \sigma_1)_G = (\rho \sigma_1)_G = (\rho \sigma_2)_G = (\eta \sigma_2)_G = (\eta \sigma_1)_G = (\pi' \sigma_1)_G . $$
   Bu, iddiayı ispatlar. $\pi'$'yü özdeşlik alınca, $\pi(p) \in G$ olan her $\pi \in \operatorname{fix}(E)$ için $(\pi \sigma_1)_G = x$ olduğunu görürüz.

   *Ad.* $\mu$, $(\theta, r)$ ikililerinden, $(\theta, t) \in \pi \sigma_1$, $r \le t$ ve $r \le \pi(p)$ olacak biçimde $\pi \in \operatorname{fix}(E)$ ve $t \in \mathbb{P}$ bulunanların hepsinin kümesi olsun. Bu, $M$'de bir addır ve tanım kümesi $\mathrm{HS}$'nin içindedir. $\rho \in \operatorname{fix}(E)$ ise $\rho \mu = \mu$ olur, çünkü $\pi$ ile birlikte $\rho \pi$ de $\operatorname{fix}(E)$'dedir. Demek ki $E$, $\mu$'nün bir desteğidir ve $\mu \in \mathrm{HS}$. $\mu_G$ değeri, $\pi(p) \in G$ olan $\pi \in \operatorname{fix}(E)$ permütasyonları için $(\pi \sigma_1)_G$ kümelerinin birleşimidir. Bunların hepsi $x$'tir ve $\pi$ özdeşlik olabilir. Demek ki $\mu_G = x$.

   *En küçük destek.* $e(x)$, $x$'in bir adının, eleman sayısı olanaklı en küçük olan bir desteği olsun. $E'$, $x$'in bir adının desteği ise, $e(x) \cap E'$ de öyledir. Bu kümenin eleman sayısı $e(x)$'inkinden az değildir. Demek ki $e(x) \subseteq E'$.
3. $\tau \in \mathrm{HS}$ olmak üzere $X = \tau_G$ olsun. $M$'deki yerine koyma aksiyomu gereğince, $\mathrm{HS}$'deki adlardan oluşan ve şu özelliği taşıyan bir $S_0 \in M$ kümesi vardır. $\sigma \in \operatorname{dom}(\tau)$ ve $p \in \mathbb{P}$ olsun ve $E \subseteq \omega$ sonlu olsun. Desteği $E$ olan bir $\mu \in \mathrm{HS}$ için $p \Vdash_N \sigma = \mu$ ise, bu, desteği $E$ olan bir $\mu \in S_0$ için de doğrudur. $S = \{\pi \mu : \pi \in \mathcal{G},\ \mu \in S_0\}$ olsun. O zaman @lem:cnch-truth-n lemmasının 1. maddesi gereğince her $x \in X$ için, $x$'in bir adının her $E$ desteğine karşılık, $x$'in $S$'de de desteği $E$ olan bir adı vardır.

   $Q \in M$, $\sigma \in S$ olan ve $t$'nin, görüntü kümesi $\sigma$'nın bir desteği olan farklı sayılardan oluşan sonlu bir dizi olduğu $(\sigma, t)$ ikililerinin kümesi olsun. $\mathcal{G}$ grubu, @lem:cnch-hs lemmasının 1. maddesi gereğince $Q$ üzerinde $\pi(\sigma, t) = (\pi \sigma, \pi \circ t)$ ile etki eder. $M$'de yörüngeleri bir $\alpha$'dan küçük $\xi$ ordinalleriyle numaralandırırız. $O_\xi$, numarası $\xi$ olan yörünge olsun.

   *Bir yörünge $t$'nin bir fonksiyonudur.* $(\sigma, t)$ ve $(\sigma', t)$ aynı yörüngede olsun. O zaman bir $\pi$ için $\sigma' = \pi \sigma$ ve $\pi \circ t = t$ olur. Demek ki $\pi$, $t$'nin, $\sigma$'nın bir desteği olan görüntü kümesini sabit bırakır ve $\sigma' = \sigma$ olur.

   Uzunluğu $k$ olan $t$ için $a_t = (a_{t(0)}, \dots, a_{t(k - 1)})$ ve $\dot{a}_t = \{(\operatorname{op}(\check{\imath}, \dot{a}_{t(i)}), \mathbb{1}) : i < k\}$ olsun. Bu, $a_t$'nin $\mathrm{HS}$'de bir adıdır ve $\pi \dot{a}_t = \dot{a}_{\pi \circ t}$ olur. $\dot{K}$ şu olsun:
   $$ \dot{K} = \{(\operatorname{op}(\operatorname{op}(\dot{a}_t, \check{\xi}), \sigma), \mathbb{1}) : \xi < \alpha,\ (\sigma, t) \in O_\xi\} . $$
   Her $\pi \in \mathcal{G}$, $\dot{K}$'yi kendi üzerine gönderir, çünkü her yörüngeyi kendi üzerine gönderir. Demek ki $\dot{K} \in \mathrm{HS}$. $K = \dot{K}_G \in N$ olsun. O zaman $(\sigma, t) \in O_\xi$ için $K(a_t, \xi) = \sigma_G$ olur. Bu bir fonksiyondur: satırlar ikişer ikişer farklıdır, bu yüzden $a_t$, $t$'yi belirler ve $t$ ile $\xi$, $\sigma$'yı belirler. $E$, bir $x \in X$'in bir adının desteği ise, desteği bu ve değeri $x$ olan bir $\sigma \in S$ alın ve $t$, $E$'nin bir listesi olsun. $(\sigma, t)$ ikilisi bir $O_\xi$ yörüngesindedir ve $K(a_t, \xi) = x$ olur.
4. $N$'de çalışırız. $x \in X$ için $K(s, \xi) = x$ olan $(s, \xi)$ ikililerini ele alın. $s$'nin terimlerinin kümesi, $x$'in bir adının bir $E$ desteği için $\{a_n : n \in E\}$'dir. 2. madde gereğince bu sonlu kümeler arasında bir en küçüğü vardır, o da $u(x) = \{a_n : n \in e(x)\}$'dir ve 3. madde gereğince ortaya çıkar. $\xi(x)$, $u(x)$'in bir $s$ listesi için $K(s, \xi) = x$ olacak biçimdeki en küçük $\xi$ olsun. $u(x)$ kümesinin yalnızca sonlu sayıda tekrarsız listesi vardır. $A$ kümesinin, @exr:cnch-no-list çözümündeki tam sıralaması vardır. Demek ki sonlu $u(x)$ kümesinin listelerinin bir sözlük sıralaması vardır. $s(x)$, $K(s, \xi(x)) = x$ olan ilk $s$ listesi olsun.

   $x \mapsto (s(x), \xi(x))$ fonksiyonu $N$'de $K$ ve $X$'ten tanımlanır, bu yüzden $N$'dedir. Birebirdir, çünkü $x = K(s(x), \xi(x))$.

   $A^{< \omega} \times \alpha$ kümesinin bir tam sıralaması vardır: önce ordinalleri, sonra dizilerin uzunluklarını, sonra da dizileri farklı oldukları ilk terime göre karşılaştırın. Demek ki $X$'in $N$'de bir tam sıralaması vardır.
5. Bir tam sıralama, bir iyi sıralamadan daha azdır. $A$ kümesinin, gerçek sayılardan oluşan bir küme olarak bir tam sıralaması vardır, ama $N$'de bir iyi sıralaması yoktur. Kullandığımız en küçük elemanlar vardır, çünkü sonlu kümelerde ve ordinal kümelerinde alınmışlardır. $A$'nın boştan farklı keyfî bir alt kümesinden bir eleman seçmek için bir tam sıralama hiçbir kural vermez.
:::

::: solution exr:cnch-largest
1. `Largest` fonksiyonu şu büyüklükleri verir.

   | nokta | 3 | 4 | 5 | 6 | 7 |
   |---|---:|---:|---:|---:|---:|
   | ikili | 3 | 4 | 5 | 6 | 6 |
   | üçlü | | 4 | 6 | 10 | |

   $3$ ve $6$ nokta için en büyük ikili aileleri bir üçgen ve iki üçgendir. @sec:cnch-delta-system kısmının başı gereğince, nokta sayısı ne olursa olsun $6$'dan fazla ikili olanaklı değildir.
2. Az nokta üzerindeki bir ailenin seçebileceği küme sayısı daha azdır. $20$ üçlü, farklı noktalar üzerinde iki kopya gerektirir: yalnızca $6$ nokta varken ikinci kopyaya yer yoktur. $6$ nokta için $10$ değerine @eq:cnch-ten içindeki on üçlüyle ulaşılır.

   Kontrol için, `Delta(Twenty(), 3)` “yok” cevabını verir. Noktaların $\binom{12}{3} = 220$ üçlüsü vardır ve bunların $200$ tanesi ailede değildir. Bunların her biri için `Delta`, yeni üçlüyü de içeren ailede üç üye bulur. Bunu elle de görebiliriz. Yeni üçlünün iki kopyada üç noktası vardır, bu yüzden bunların ikisi aynı kopyadadır. Bir kopyadaki her nokta ikilisi tam iki üyede bulunur. Bu iki üye ve yeni üçlü bir Δ-sistemi oluşturur ve bunun kökü o ikilidir.

   Demek ki hiçbir üçlü eklenemez. Bu, $20$'nin en büyük sayı olduğunu göstermez: genişletilemeyen bir aile en büyük ailelerden biri olmak zorunda değildir. Sınır, Abbott ve Gardner'ın teoremidir.
:::

::: solution exr:cnch-lean
```lean
import Mathlib.Data.Finset.Card

example (F : Finset (Finset ℕ)) (h2 : ∀ A ∈ F, A.card = 2) (h7 : 7 ≤ F.card) :
    ∃ A ∈ F, ∃ B ∈ F, ∃ C ∈ F, A ≠ B ∧ A ≠ C ∧ B ≠ C ∧
      A ∩ B = A ∩ C ∧ A ∩ B = B ∩ C := by
  by_cases h : ∃ x, 2 < (F.filter (x ∈ ·)).card
  · -- three pairs with a common point
    obtain ⟨x, hx⟩ := h
    have key : ∀ A ∈ F, ∀ B ∈ F, x ∈ A → x ∈ B → A ≠ B → A ∩ B = {x} := by
      intro A hA B hB hxA hxB hne
      refine (Finset.eq_of_subset_of_card_le (by simp [hxA, hxB]) ?_).symm
      by_contra hc
      rw [Finset.card_singleton, not_le] at hc
      have hAB := Finset.eq_of_subset_of_card_le
        (Finset.inter_subset_left (s₁ := A) (s₂ := B)) (by rw [h2 A hA]; omega)
      have hBA := Finset.eq_of_subset_of_card_le
        (Finset.inter_subset_right (s₁ := A) (s₂ := B)) (by rw [h2 B hB]; omega)
      exact hne (hAB.symm.trans hBA)
    obtain ⟨A, B, C, hA, hB, hC, hAB, hAC, hBC⟩ := Finset.two_lt_card_iff.mp hx
    rw [Finset.mem_filter] at hA hB hC
    have e1 := key A hA.1 B hB.1 hA.2 hB.2 hAB
    have e2 := key A hA.1 C hC.1 hA.2 hC.2 hAC
    have e3 := key B hB.1 C hC.1 hB.2 hC.2 hBC
    exact ⟨A, hA.1, B, hB.1, C, hC.1, hAB, hAC, hBC, e1.trans e2.symm, e1.trans e3.symm⟩
  · -- each pair meets at most three pairs, with itself
    simp only [not_exists, not_lt] at h
    have meet : ∀ A ∈ F, (F.filter (fun B => ¬ Disjoint A B)).card ≤ 3 := by
      intro A hA
      obtain ⟨a, b, -, hab⟩ := Finset.card_eq_two.mp (h2 A hA)
      have ha : a ∈ A := by simp [hab]
      have hb : b ∈ A := by simp [hab]
      have hsub : F.filter (fun B => ¬ Disjoint A B) ⊆
          F.filter (a ∈ ·) ∪ F.filter (b ∈ ·) := by
        intro B hB
        simp only [hab, Finset.mem_filter, Finset.mem_union, Finset.disjoint_insert_left,
          Finset.disjoint_singleton_left] at hB ⊢
        tauto
      have hboth : 0 < (F.filter (a ∈ ·) ∩ F.filter (b ∈ ·)).card :=
        Finset.card_pos.mpr ⟨A, by simp [hA, ha, hb]⟩
      have := Finset.card_le_card hsub
      have := Finset.card_union_add_card_inter (F.filter (a ∈ ·)) (F.filter (b ∈ ·))
      have := h a
      have := h b
      omega
    have ne : ∀ A ∈ F, ∀ B, Disjoint A B → A ≠ B := by
      rintro A hA B hAB rfl
      have := h2 A hA
      simp_all
    obtain ⟨A, hA⟩ := Finset.card_pos.mp (show 0 < F.card by omega)
    obtain ⟨B, hB, hB'⟩ := Finset.exists_mem_notMem_of_card_lt_card
      ((meet A hA).trans_lt (show 3 < F.card by omega))
    have hAB : Disjoint A B := by simpa [hB] using hB'
    obtain ⟨C, hC, hC'⟩ := Finset.exists_mem_notMem_of_card_lt_card
      (((Finset.card_union_le _ _).trans (Nat.add_le_add (meet A hA) (meet B hB))).trans_lt
        (show 3 + 3 < F.card by omega))
    have hABC : Disjoint A C ∧ Disjoint B C := by simpa [hC] using hC'
    refine ⟨A, hA, B, hB, C, hC, ne A hA B hAB, ne A hA C hABC.1, ne B hB C hABC.2, ?_, ?_⟩
    · rw [Finset.disjoint_iff_inter_eq_empty.mp hAB, Finset.disjoint_iff_inter_eq_empty.mp hABC.1]
    · rw [Finset.disjoint_iff_inter_eq_empty.mp hAB, Finset.disjoint_iff_inter_eq_empty.mp hABC.2]
```

İspatta metindeki iki durum vardır. Bir $x$ noktası ikiden fazla üyede bulunuyorsa, bunlardan üçünü alın. `key` gereğince bunların herhangi ikisinin kesişimi $\{x\}$'tir: kesişimin iki elemanı olsaydı, her iki kümeye de eşit olurdu. Her nokta en çok iki üyede bulunuyorsa, `meet`, `F`'nin en çok üç üyesinin bir `A` üyesiyle kesiştiğini gösterir; `A`'nın kendisi de bunların arasındadır. $A = \{a, b\}$ için bu üyeler $a$'yı ya da $b$'yi içerir ve `A` her iki listede de sayılır. Demek ki $2 + 2 - 1 = 3$. $3 < 7$ olduğundan bu listenin dışında bir `B` vardır. $3 + 3 < 7$ olduğundan `A` ile `B`'nin listelerinin dışında bir `C` vardır. Üç küme ikişer ikişer ayrıktır ve bütün kesişimler boştur.
:::
