---
title: Çözümler
source: content/C7-combinatorial-optimization/04-flows-cuts/solutions.md
source_hash: "16e14e67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fcut-opening
1. B, E, H grubu. AB, AH, BC ve DE yolları ondan çıkar: $2 + 3 + 1 + 1 = 7$.
2. En küçük sayı 5'tir, dolayısıyla öbür ikisinden biri de 5 olmalıdır. Ama bunlar 6 ve 8'dir.
3. Her biri 1 azalır. Satır 6, 5, 2, 6, 2, 2, 6 olur. DE yolu, eski sayıları veren kesimlerin her birindedir.
:::

::: answer chk:fcut-program
1. Değer $4 \cdot 0.4 + 2 \cdot 0.4 + 0 + 1 \cdot 0.6 + 3 \cdot 0.6 = 4.8$'dir. $\theta \le 0.4$ için kesim, 6 ile $\{s\}$'dir ve bunun üstünde 4 ile $\{s, a, b\}$'dir. Gerçekten $0.4 \cdot 6 + 0.6 \cdot 4 = 4.8$'dir.
2. $\theta = 0$ için $U_\theta$ kümesi boştur. $s$'yi içermez, dolayısıyla bir $s$-$t$ kesimi değildir.
3. Yalnızca döngüleri vardır. $s$'den $t$'ye giden her yol, değere pozitif bir miktar eklerdi.
:::

::: answer chk:fcut-push-relabel
1. 3\. adım $a$'dan $t$'ye 2 birim iter. O zaman $a$'nın fazlalığı kalmaz ve 4. adımda yeniden etiketlenmez. Daha sonra $b$, $t$'ye 3 birim gönderir ve bir birim kalır. Bu birim, $b$ ile $a$ arasında gidip gelir ve ikisini de yükseltir; sonunda biri $s$'nin üstüne çıkar ve onu oraya gönderir. Değer $2 + 3 = 5$'tir.
2. $s$'den $t$'ye bir yolun $n - 1$ yayı olabilir. $h(s) = n - 1$ ile her yayda bir basamak inebilir. O zaman bir yükseklik fonksiyonu $D_f$'de bir yolu dışlamaz ve sertifika kaybolur.
3. $D_f$'de $s$'ye geri giden bir yolun var olması, yalnızca fazlalığı pozitif olan bir köşe için zorunludur. $h(v) \le 2n - 1$ sınırını bu yol verir.
:::

::: answer chk:fcut-costs
1. Evet. P'den X, Y ve Z'ye 2, 1 ve 2 ton, Q'dan Y ve Z'ye 1 ve 3 ton gönderin. Maliyet $4 + 3 + 12 + 1 + 6 = 26$'dır. Aynı fiyatlar bunu ispatlar, çünkü aynı güzergâhlar kullanılır ve QZ hâlâ doludur.
2. P, X, Q, Z, P döngüsünün maliyeti $2 - 4 + 2 - 6 = -6$'dır. Her yayın boşluğu vardır.
3. Her plan 9 ton taşır ve her ton bir güzergâhtan geçer; dolayısıyla her planın maliyeti 9 artar ve en iyi planlar aynı kalır. Daha uzun yolları olan bir ağda bu yanlıştır. $s$'den $t$'ye, maliyeti 5 olan bir yay ile üç yaylı ve maliyeti 4 olan bir yol alın. Değişiklikten sonra maliyetler 6 ve 7'dir.
:::

::: answer chk:fcut-successive
1. Maliyeti $2 \cdot 3 + 1 \cdot 4 = 10$'dur. $s$'den çıkan yayların kapasiteleri 2 ve 2'dir, dolayısıyla $s$'den en çok 4 birim çıkabilir.
2. En iyi toplam hâlâ 10'dur. İşçiler için 2, 1, 0, işler için 4, 3, 6 sayılarını alın. Dokuz farkın hepsi en çok elemanlar kadardır ve $(4 + 3 + 6) - (2 + 1 + 0) = 10$'dur.
3. Birincisi, $d(v)$ sonsuz olabilir ve bir potansiyel bir sayı olmalıdır. İkincisi, $t$ biter bitmez arama durabilir, çünkü $d(t)$'nin üstündeki hiçbir uzaklığın tam değerine gerek yoktur.
:::

::: answer chk:fcut-mean-cycle
1. 1, 2, 3 döngüsünün ortalaması $-\frac23$, 1, 2, 3, 4 döngüsününki $-\frac24$'tür. Demek ki önce 2 birimle 1, 2, 3 gelir, sonra öbürü boyunca 1 birim sığar. Maliyet $2 \cdot (-2) + 1 \cdot (-2) = -6$'dır.
2. $a$ ve $\bar a$ yaylarının indirgenmiş maliyetleri zıttır. Demek ki bunların en çok biri negatiftir.
3. Bütün ortalamalar 1000 ile çarpılır, dolayısıyla aynı döngüler seçilebilir ve çalışma aynıdır. $\varepsilon$ sayısı 1000 katına çıkar. Tur sayısının sınırı bu çarpanı görmez.
:::

::: answer chk:fcut-gomory-hu
1. Yol H, B, A, C, D, G'dir ve etiketleri 11, 7, 6, 3, 4'tür. Demek ki $\lambda(H, G) = 3$'tür. CD ayrıtı olmadan G'yi içeren parça $\{D, F, G\}$'dir ve bu bir en küçük kesimdir.
2. Etiketleri kendi kapasiteleri olmak üzere, $G$'nin kendisi. $x$ ile $y$ arasındaki en küçük kesim, aralarındaki yolun en ucuz ayrıtını alır. Ağacın iki parçasını bu bir ayrıt verir.
3. Birincisini AH yolu kesin yapar. Uçları $W \setminus U$ ve $U \setminus W$'dedir. İkincisini BC yolu kesin yapar. $U \cap W$'yi iki grubun da dışındaki kasabalarla birleştirir. Farklar $2 \cdot 3 = 6$ ve $2 \cdot 1 = 2$'dir.
:::

::: answer chk:fcut-global
1. Bir sıra F, G, D, C, A, H, B, E'dir. Kümeye olan kapasiteler G için 4, D için 3, C için 2, A için 4, H için 3, B için 8 ve E için 9'dur. Son köşe, 9 ile $\{E\}$ kesimini verir; bu, B ile E arasında bir en küçük kesimdir.
2. Daraltılmış çizgenin her köşesi $G$'nin bir kesimidir, dolayısıyla kapasitesi en az $u(\delta(U))$'dur. Bu, $u(\delta(U))$'yu toplam kapasitenin en çok $2/i$ kesri yapar.
3. $28 \ln 100 = 128.9\dots$ gerekir, dolayısıyla 129 çalışma yeter.
:::

::: answer chk:fcut-computing
1. $D_f$'nin bir olurlu potansiyelini Bellman ve Ford'un algoritmasıyla $O(nm)$ adımda arayın. Bu potansiyel ancak ve ancak akış en ucuzsa vardır. Aksi hâlde algoritma bir negatif döngü bulur.
2. Yaklaşık $933259 / 256831 \approx 3.6$ katı.
3. Akışın değerini ve kesimin kapasitesini. Denetleyici, akışın kapasiteler içinde kaldığını ve korunduğunu da test etmelidir.
:::

## Alıştırmalar

::: solution exr:fcut-dual-four
Dual, $y \ge 0$, $\pi(s) = 0$, $\pi(t) = 1$ ve aşağıdaki kısıtlar altında $3 y_{sa} + y_{sb} + y_{ab} + 2 y_{at} + 3 y_{bt}$ toplamını en küçük yapmaktır:
$$ \pi(a) \le y_{sa}, \quad \pi(b) \le y_{sb}, \quad \pi(b) - \pi(a) \le y_{ab}, \quad 1 - \pi(a) \le y_{at}, \quad 1 - \pi(b) \le y_{bt} . $$
$sa$ üzerinde 3, $sb$ üzerinde 1, $ab$ üzerinde 1, $at$ üzerinde 2 ve $bt$ üzerinde 2 olan akışın değeri 4'tür. $\{s\}$ kesiminin kapasitesi $3 + 1 = 4$'tür, dolayısıyla ikisi de optimaldir.

$\{s, a\}$ kesiminin kapasitesi de $1 + 1 + 2 = 4$'tür. İki kesimin ortalamasını alın: $\pi(a) = \frac12$, $\pi(b) = 1$ ve $y = (\frac12, 1, \frac12, \frac12, 0)$. Değer $\frac32 + 1 + \frac12 + 1 + 0 = 4$'tür. Bu çözüm optimaldir ve bir kesim değildir.
:::

::: solution exr:fcut-preflow-not-flow
1. Burada $n = 3$'tür. Başlangıç $a$'ya 2 birim getirir. 1\. adım $a$'yı 1 yüksekliğine yeniden etiketler ve 2. adım $t$'ye 1 birim iter. Şimdi $at$ doludur ve $a$, $D_f$'de $t$'ye ulaşamaz. $\{s, a\}$ kesiminin kapasitesi 1'dir ve bu kesim en küçüktür, çünkü 1 birim varmıştır. Ama $a$'nın fazlalığı hâlâ 1'dir. Ön akış ancak $a$, 4 yüksekliğine çıkıp bu birimi geri gönderdikten sonra bir akıştır.
2. $U$, $t$'ye ulaşamayan köşelerin kümesi olsun. Bir yükseklik fonksiyonu olduğundan $s$'yi içerir ve $t$'yi içermez. Bütün etkin köşeler $U$'dadır. $a$, $U$'dan dışarıdaki bir köşeye giden bir yay olsun. $a$'nın boşluğu olsaydı ilk köşesi $t$'ye ulaşabilirdi. Demek ki $f(a) = u(a)$'dır. $a$, $U$'ya giren bir yay olsun. $f(a) > 0$ olsaydı ters yayın boşluğu olurdu ve onun $U$'da bulunan ilk köşesi $t$'ye ulaşabilirdi. Demek ki $f(a) = 0$'dır. $U$'nun dışındaki bütün fazlalıkların toplamı $f(\delta^+(U)) - f(\delta^-(U)) = u(\delta^+(U))$'dur. $U$'nun dışında yalnızca $t$'nin fazlalığı 0'dan farklı olabilir. Dolayısıyla $\operatorname{ex}_f(t) = u(\delta^+(U))$'dur. Şimdi $W$ herhangi bir $s$-$t$ kesimi olsun. $W$'nin dışındaki köşelerin fazlalığı negatif değildir. Demek ki
$$ \operatorname{ex}_f(t) \le \sum_{v \notin W} \operatorname{ex}_f(v) = f(\delta^+(W)) - f(\delta^-(W)) \le u(\delta^+(W)) . $$
Demek ki $U$ bir en küçük kesimdir.
:::

::: solution exr:fcut-tree-cut
Bir ağaç bağlantılıdır, dolayısıyla her kesim bir ayrıt içerir ve maliyeti en az en küçük kapasite $q$'dur. Bir ayrıtı çıkarırsanız ağaç iki parçaya ayrılır ve aralarındaki kesim yalnızca bu ayrıtı içerir. Demek ki $\lambda(G) = q$'dur. İki ya da daha çok ayrıtlı bir kesimin maliyeti $q$'dan fazladır, çünkü bütün kapasiteler pozitiftir. Demek ki global en küçük kesimler, kapasitesi $q$ olan tek ayrıtların kesimleridir ve sayıları bu ayrıtların sayısıdır.
:::

::: solution exr:fcut-two-decompositions
Döngü yoktur ve $s$'den $t$'ye dört yol vardır: önce $a$ ya da $b$ üzerinden, sonra $d$ ya da $e$ üzerinden. $x$, $a$ ve $d$ üzerinden giden yoldaki miktar olsun. $ac$ yayı 1 taşır, dolayısıyla $a$ ve $e$ üzerinden giden yolun miktarı $1 - x$'tir. $cd$ yayı 1 taşır, dolayısıyla $b$ ve $d$ üzerinden giden yolunki $1 - x$'tir. O zaman $b$ ve $e$ üzerinden giden yolunki $x$'tir. $0 \le x \le 1$ olan her $x$ bir ayrışım verir. Yalnızca $x = 0$ ve $x = 1$ tam sayılar verir. İki durumda da miktarı 1 olan iki yol vardır.
:::

::: solution exr:fcut-lower-bounds
$f = \ell + g$ yazın. O zaman $0 \le g \le u - \ell$'dir ve $g$'nin arzları şunlar olmalıdır:
$$ b(v) - \ell(\delta^+(v)) + \ell(\delta^-(v)) = b(v) + \operatorname{ex}_\ell(v) . $$
Toplamları yine 0'dır. Maliyet $c(f) = c(\ell) + c(g)$'dir ve $c(\ell)$ sabittir. Demek ki $f$ ancak ve ancak $g$ yeni problemde en ucuzsa en ucuzdur. $g$ için @eq:fcut-slack içinde $g(a) < u(a) - \ell(a)$ koşulu $f(a) < u(a)$, $g(a) > 0$ ise $f(a) > \ell(a)$ demektir. Demek ki kural şudur:
$$ c_\pi(a) \ge 0 \ \text{ şu durumda: } f(a) < u(a) \quad \text{ve} \quad c_\pi(a) \le 0 \ \text{ şu durumda: } f(a) > \ell(a) . $$
:::

::: solution exr:fcut-shortest-path
Bir en kısa yol boyunca bir birim, değeri 1 ve maliyeti $\delta(s, t)$ olan bir akıştır. Şimdi $f$, değeri 1 olan herhangi bir akış olsun. @thm:fcut-decomposition gereğince $f$, $s$'den $t$'ye yolların ve döngülerin pozitif miktarlarla bir toplamıdır. Yolların miktarlarının toplamı 1'dir ve her yolun maliyeti en az $\delta(s, t)$'dir. Her döngünün maliyeti en az 0'dır. Demek ki $c(f) \ge \delta(s, t)$'dir.

$D$'de bir $C$ negatif döngüsü varsa, değeri 1 olan bir akışa $C$ boyunca $x$ birim ekleyin. Kapasiteler sonsuzdur, dolayısıyla her $x \ge 0$'a izin verilir ve maliyet sınırsız olarak düşer. En ucuz akış yoktur. Bu, $s$'den $t$'ye giden hiçbir yol $C$ ile karşılaşmasa da doğrudur.
:::

::: solution exr:fcut-vertex-capacities
Her $v \ne s, t$'nin yerine iki köşe, $v'$ ve $v''$ koyun; $v'$'den $v''$'ye, kapasitesi $w(v)$ ve maliyeti $q(v)$ olan bir yay olsun. $v$'ye giren bütün yaylar artık $v'$'ye girer, $v$'den çıkan bütün yaylar artık $v''$'den çıkar. Kapasiteleri ve maliyetleri aynı kalır. Yeni ağdaki bir akış, $D$'deki bir akışla aynı şeydir; burada $v'v''$ yayı $v$'den geçeni taşır. Demek ki köşe kapasiteleri sağlanır ve maliyetler aynıdır.

$k$ ve bütün kapasiteler tam sayıysa yeni ağın verileri tam sayıdır. Değeri $k$ olan bir akış varsa, kapasiteler sonlu olduğundan bir en ucuz akış vardır. @sec:fcut-mean-cycle kısmının sonundaki birinci sonuç gereğince en ucuz akışlardan biri tam değerlidir. Sonsuz bir kapasiteye izin verilirse, sonsuz kapasiteli yaylardan oluşan bir negatif döngüyü de dışlamalıyız.
:::

::: solution exr:fcut-three-numbers
Sayılar bir çizgeden geliyorsa, @eq:fcut-ultra eşitsizliğinden sonraki akıl yürütme, her üç sayının en küçük ikisinin eşit olduğunu gösterir.

Şimdi koşul sağlansın. O zaman sayılardan hangisi en küçük olursa olsun, @eq:fcut-ultra her üç köşe için doğrudur. Tümevarımla $\lambda(x, y)$, tam çizgede $x$'ten $y$'ye giden herhangi bir yoldaki en küçük sayıdan küçük değildir. $T$, tam çizgenin, ayrıtlarındaki $\lambda$ sayılarının toplamı en büyük olan bir kapsayan ağacı olsun. $q$, $T$'de $x$'ten $y$'ye giden yoldaki en küçük sayı olsun. Demek ki $\lambda(x, y) \ge q$'dur. $\lambda(x, y) > q$ ise, sayısı $q$ olan ayrıtı $xy$ ayrıtıyla değiştirin. Bu, toplamı daha büyük olan bir kapsayan ağaç verir; bu bir çelişkidir. Demek ki $\lambda(x, y) = q$'dur.

Çizge olarak, kapasiteleri ayrıtlarının sayıları olmak üzere $T$'yi alın. $x$ ile $y$ arasındaki bir kesim, aralarındaki yolun bir ayrıtını içerir ve $q$ sayılı bir ayrıt tek başına bir kesim verir. Demek ki $x$ ile $y$ arasındaki en küçük kesimin kapasitesi $q = \lambda(x, y)$'dir.
:::

::: solution exr:fcut-star
$1 \le k \le n - 1$ olmak üzere $k$ köşeli bir kümenin kesim kapasitesi $k(n - k)$'dir. $k(n-k) - (n-1) = (k-1)(n-1-k) \ge 0$ olur ve eşitlik yalnızca $k = 1$ ve $k = n - 1$ için geçerlidir. Demek ki her çift için $\lambda(x, y) = n - 1$'dir. Bir Gomory-Hu ağacında her ayrıt bu kapasitede bir kesim gösterir. Demek ki ayrıt çıkarılınca iki parçadan biri tek bir köşedir ve her ayrıtın bir ucunda bir yaprak vardır. $n \ge 3$ köşeli ve bu özelliği taşıyan bir ağaç bir yıldızdır: iki köşenin her birinin iki ya da daha çok komşusu olsaydı, aralarındaki yol yapraksız bir ayrıt içerirdi. Tersine, etiketleri $n - 1$ olan bir yıldız her ayrıt için bir en küçük kesim gösterir. Demek ki tam olarak $n$ Gomory-Hu ağacı vardır, her merkez için bir yıldız.
:::

::: solution exr:fcut-machines
Köşeler $s$, $t$ ve her iş için iki köşe, $i'$ ve $i''$'dir. $i'$'den $i''$'ye giden yayın alt sınırı 1, kapasitesi 1'dir. $s$'den her $i'$'ye, her $i''$'den $t$'ye ve $b_i + r_{ij} \le a_j$ ise $i''$'den $j'$'ye yaylar vardır; hepsinin kapasitesi 1'dir. $t$'den $s$'ye giden bir yayın maliyeti 1, kapasitesi iş sayısıdır. Öbür bütün maliyetler 0'dır. Bir en ucuz dolaşım arıyoruz.

Her iş için bir makine bir dolaşım verir, dolayısıyla bir dolaşım vardır; @exr:fcut-lower-bounds ve @sec:fcut-mean-cycle gereğince tam değerli bir en ucuz dolaşım da vardır. $ts$ yayı olmadan ağda döngü yoktur, çünkü işler arasındaki her yayda zaman ileri gider. Demek ki bu yay olmadan dolaşım, $s$'den $t$'ye giden ve miktarı 1 olan yolların toplamıdır. Her yol, bir makinenin işlerinin listesidir ve her iş tam olarak bir yolun üzerindedir. Maliyet yolların sayısıdır. Tersine, makineler için her plan bir dolaşım verir.

Örnekte iş 4, iş 1'den sonra gelebilir, çünkü $10 + 1 \le 11$'dir. İş 3, iş 1'den sonra gelemez, çünkü $11 > 10$'dur ve iş 4, iş 2'den sonra gelemez, çünkü $12 > 11$'dir. Demek ki işler arasında en çok bir yay vardır ve en küçük sayı 3 makinedir.
:::

::: solution exr:fcut-planar
$G' = G + e_0$ olsun. $G$ bağlantılı olduğundan $e_0$, $G'$'nün bir döngüsünün üzerindedir, dolayısıyla $F_1 \ne F_2$'dir.

*Bir kesimden bir yola.* $U$, $s$'yi içersin ve $t$'yi içermesin, $S$ de $U$'nun $G'$'deki kesimi olsun. $S$, $\delta(U)$ ve $e_0$'dan oluşur. Bir yüzün sınırı kapalı bir yürüyüştür. $U$ ile dışarısı arasında çift sayıda kez geçiş yapar. Demek ki $e \in S$ olan $e^*$ dual ayrıtlarının çizgesinde her köşenin derecesi çift sayıdır. $e_0^*$ olmadan tam olarak $F_1^*$ ve $F_2^*$'ın dereceleri tek sayıdır. Bir çizgenin her bileşeninde derecesi tek sayı olan köşelerin sayısı çifttir, dolayısıyla ikisi aynı bileşendedir. Dolayısıyla $\delta(U)$'nun dual ayrıtları $F_1^*$'dan $F_2^*$'a bir yol içerir. Uzunluğu en çok $u(\delta(U))$'dur. Demek ki uzaklık en çok $\lambda(s, t)$'dir.

*Bir yoldan bir kesime.* $F_1^*$'dan $F_2^*$'a, hiçbir köşeye iki kez uğramayan bir en kısa yol alın ve onu $e_0^*$ ile kapatın. Bu, basit bir kapalı eğridir. $e_0$'ı tam olarak bir kez keser, dolayısıyla $s$ ve $t$ onun farklı taraflarındadır. $U$, $s$'nin tarafındaki köşelerin kümesi olsun. $G$'nin $U$'dan dışarıdaki bir köşeye giden bir ayrıtı eğriyi keser, dolayısıyla dual ayrıtı yolun üzerindedir. Demek ki $u(\delta(U))$ en çok yolun uzunluğudur ve $\lambda(s, t)$ en çok uzaklıktır.
:::

::: solution exr:fcut-random-st
$s$ ile $t$ arasındaki bir kesimde her $v_i$'nin maliyeti, $s$'nin tarafındaysa 1, $t$'nin tarafındaysa 3'tür. Demek ki en küçük kesimde bütün $v_i$ köşeleri $s$'nin tarafındadır. Bu kesim tektir ve kapasitesi $n - 2$'dir.

Algoritma onu yalnızca $t$'deki hiçbir ayrıt hiç seçilmezse döndürür. O zaman her daraltma bir $v_i$'yi $s$'nin grubuna alır. $v_i$ köşelerinden $j$ tanesi kaldığında, $s$ ile onlar arasındaki ayrıtların toplam kapasitesi $3j$'dir. $t$'deki ayrıtlarınki toplam $n - 2$'dir. Demek ki sonraki adım şu olasılıkla iyidir:
$$ \frac{3j}{3j + (n - 2)} \le \frac{3j}{3j + j} = \frac34 . $$
$j = n - 2, \dots, 1$ için $n - 2$ adım vardır ve çarpım en çok $(3/4)^{n-2}$'dir.

$\{v_i\}$ kesiminin kapasitesi 4'tür ve $n - 2 \ge 5$'tir. Demek ki $s$ ile $t$ arasındaki kesim bir global en küçük kesim değildir ve teorem onun hakkında bir şey söylemez.
:::

::: solution exr:fcut-random-trees
Paketin `TestRandomTrees` testi bu çizgeleri yapar. Bir çizge ancak ve ancak global en küçük kesiminin kapasitesi pozitifse bağlantılıdır. Tablo, on köşeli 1000 bağlantılı çizge için sonuçları gösterir.

| $p$ | farklı etiketler, ortalama | tek bir köşe global en küçük kesimdir |
| --- | --- | --- |
| 0.2 | 6.62 | 734 kez |
| 0.3 | 7.13 | 868 kez |
| 0.5 | 7.66 | 976 kez |

En çok dokuz etiket olabilir. Daha çok ayrıt olduğunda büyük grupların dışarıya birçok ayrıtı vardır ve en zayıf yer hemen hemen her zaman tek bir köşedir.
:::

::: solution exr:fcut-lean-cut
İki yan da bütün $(v, x)$ sıralı ikilileri üzerinden toplamlardır. Demek ki bir ikilinin terimlerini karşılaştırmak yeter. $v$ ve $x$'ten hangilerinin $U$'da ve $W$'de olduğu sorusu için 16 durum vardır. Her durumda iddia $0 \le 0$, $w \le w$, $2w \le 2w$ ve $0 \le w$'den biridir.

```lean
import Mathlib

variable {V : Type*} [Fintype V] [DecidableEq V]

/-- The sum of the weights of the ordered pairs that leave `U`. -/
def cut (w : V → V → ℝ) (U : Finset V) : ℝ :=
  ∑ v, ∑ x, if v ∈ U ∧ x ∉ U then w v x else 0

theorem cut_inter_add_cut_union (w : V → V → ℝ) (hw : ∀ v x, 0 ≤ w v x) (U W : Finset V) :
    cut w (U ∩ W) + cut w (U ∪ W) ≤ cut w U + cut w W := by
  simp only [cut, ← Finset.sum_add_distrib]
  refine Finset.sum_le_sum fun v _ => Finset.sum_le_sum fun x _ => ?_
  have := hw v x
  by_cases h1 : v ∈ U <;> by_cases h2 : v ∈ W <;> by_cases h3 : x ∈ U <;> by_cases h4 : x ∈ W <;>
    simp [h1, h2, h3, h4, this]
```

$w$ simetrikse ve $w(v, x)$, $v$ ile $x$ arasındaki bütün ayrıtların kapasitesiyse, `cut w U` sayısı $u(\delta(U))$'dur.
:::

::: solution exr:fcut-fifo
$\Phi$, etkin bir köşenin en büyük yüksekliği, etkin köşe yoksa 0 olsun. Başta $\Phi = 0$'dır. Bir geçişte her köşe en çok bir kez ele alınır.

*Yeniden etiketlemesiz bir geçiş.* Geçişten sonra etkin olan bütün köşeler, geçiş sırasında bir itme almıştır. $v$'den bir itme $h(v) - 1$ yüksekliğine gider. Demek ki $\Phi$ en az 1 azalır. Geçişten sonra hiçbir köşe etkin değilse bu yine doğrudur, çünkü iten etkin bir köşenin yüksekliği en az 1'dir.

*Yeniden etiketlemeli bir geçiş.* $w$, geçişten sonra etkin olsun ve yüksekliği $\Phi$ olsun. $w$'ye son itmede, $v$'den, $h(v) = h(w) + 1$ idi ve $w$ daha sonra yeniden etiketlenmedi. Geçişin başında $v$ etkindi. Demek ki $h(w)$, $\Phi$'nin eski değeri ile $v$'nin yüksekliğinin bu geçişteki artışının toplamından küçüktür. Dolayısıyla $\Phi$'nin artışı, geçişteki bütün yükseklik artışlarının toplamından büyük değildir.

@thm:fcut-push-relabel teoreminin ispatı gereğince her yükseklik en çok $2n - 1$'dir, dolayısıyla bütün artışlar birlikte $2n^2$'den azdır. Yeniden etiketlemeli geçişler $2n^2$'den azdır. Öbür geçişlerde $\Phi$ en az 1 azalır ve toplamda $2n^2$'den az artar. Demek ki bunlar da $2n^2$'den azdır ve hepsi birlikte en çok $4n^2$ geçiş vardır.

Dolduran olmayan bir itmeden sonra köşenin fazlalığı 0'dır ve ele alınması biter. Demek ki her geçişte böyle en çok $n$ itme vardır, bütün geçişlerde ise en çok $4n^3$. Teoremin ispatı, dolduran itmeler, yeniden etiketlemeler ve listelerdeki yürüyüşler için $O(nm)$ adım sayar. Hepsi birlikte $O(nm + n^3)$ eder.
:::

::: solution exr:fcut-tree-separation
Politop, boş olmayan her $U$ kümesi için $\lvert U \rvert - x(E[U]) \ge 1$ ister. $p(v) = 1 - \frac12 x(\delta(v))$ alın. Verilen eşitlik şunu gösterir:
$$ \lvert U \rvert - x(E[U]) = \sum_{v \in U} p(v) + \tfrac12 x(\delta(U)) . $$
$G$'nin köşeleriyle ve iki yeni köşe, $s$ ve $t$ ile bir ağ kurun. $G$'nin her $e$ ayrıtı, kapasitesi $\frac12 x_e$ olan zıt yönlü iki yay olur. $p(v) \ge 0$ ise $v$'den $t$'ye, kapasitesi $p(v)$ olan bir yay vardır. $p(v) < 0$ ise $s$'den $v$'ye, kapasitesi $-p(v)$ olan bir yay vardır. $\{s\} \cup U$ kesiminin kapasitesi şudur:
$$ \tfrac12 x(\delta(U)) + \sum_{v \in U,\ p(v) \ge 0} p(v) + \sum_{v \notin U,\ p(v) < 0} (-p(v)) = \lvert U \rvert - x(E[U]) + q , $$
Burada $q = \sum_{p(v) < 0} (-p(v))$, $U$'ya bağlı değildir.

$U$ kümesi boş olmamalıdır. Bunun için her $r$ köşesi için, $s$'den $r$'ye, kapasitesi öbürlerinin hepsinin toplamından büyük olan bir yay ekleyin ve bir en küçük kesim hesaplayın. Onda $r$, $U$'dadır ve yeni yay sayılmaz. Bunlar $n$ hesaptır. Ortaya çıkan en küçük $\lvert U \rvert - x(E[U])$ değeri 1'den küçükse, onun $U$'su bozulan bir eşitsizlik verir. Aksi hâlde $x$ politoptadır.
:::

::: solution exr:fcut-alpha-cuts
$\delta(U)$, kapasitesi en çok $\alpha \lambda(G)$ olan bir kesim olsun. Burada $G$ bağlantılı olduğundan $\lambda(G) > 0$'dır. Çizgenin $i > r$ köşesi varken bunların her biri $G$'nin bir kesimidir ve kapasitesi en az $\lambda(G)$'dir. Demek ki toplam kapasite en az $i \lambda(G)/2$'dir ve sonraki adım $\delta(U)$'yu en çok $2\alpha/i = r/i$ olasılıkla bozar. Kesim, $r$ köşe kalana kadar en az şu olasılıkla sağ kalır:
$$ \prod_{i=r+1}^{n} \frac{i - r}{i} = \frac{(n-r)!\, r!}{n!} = \binom nr^{-1} . $$
Şimdi son $r$ köşenin $2^{r-1} - 1$ kesiminden birini, her birini aynı olasılıkla, seçin. Demek ki sabit $\delta(U)$ kesimi en az $1/\bigl((2^{r-1} - 1)\binom nr\bigr)$ olasılıkla sonuçtur. Farklı kesimler farklı sonuçlardır ve olasılıkların toplamı en çok 1'dir. Demek ki böyle en çok $(2^{r-1} - 1)\binom nr$ kesim vardır. $2^{r-1} \le r!$ olduğundan bu en çok $r!\, \frac{n^r}{r!} = n^{2\alpha}$'dır. $r = 2$ için @thm:fcut-karger teoremini geri elde ederiz.
:::

::: solution exr:fcut-hu
1. $U$ iki çifti de ayırsın. Birinci mal değerini $\delta(U)$'dan geçirmelidir, ikincisi de öyle. Demek ki değerlerin toplamı en çok $\sum_{e \in \delta(U)} (\lvert f_1(e) \rvert + \lvert f_2(e) \rvert) \le u(\delta(U))$'dur.
2. $\lambda_i = \lambda(s_i, t_i)$ olsun. $\lambda_1 \ge M$ ise $k_2 = 0$'dır. Aksi hâlde $k_1 = \lambda_1 < M$'dir ve $M \le \lambda_1 + \lambda_2$ olduğunu gösteriyoruz. $U$, $s_1$ ile $t_1$ arasında bir en küçük kesim olsun. $s_2$ ile $t_2$'yi ayırmaz, çünkü kapasitesi $M$'den küçüktür. Gerekirse tümleyenini alın; öyle ki $s_2, t_2 \notin U$ olsun. $W$, $s_2$ ile $t_2$ arasında bir en küçük kesim olsun. $s_1$ ile $t_1$'i ayırıyorsa $M \le \lambda_2$'dir. Aksi hâlde $s_1, t_1 \notin W$ varsayabiliriz. O zaman $U \cup W$ iki çifti de ayırır. $\delta(U \cup W)$'nin her ayrıtı $\delta(U)$'da ya da $\delta(W)$'dedir. Demek ki $M \le \lambda_1 + \lambda_2$'dir.
3. Her ayrıtın yerine zıt yönlü iki yay koyun. $s_1$'e kapasitesi $k_1$ ve $s_2$'ye kapasitesi $k_2$ olan yayları bulunan bir $s$ kaynağı ile $t_1$'den kapasitesi $k_1$ ve $t_2$'den kapasitesi $k_2$ olan yaylar alan bir $t$ kuyusu ekleyin. Her $\{s\} \cup U$ kesiminin kapasitesinin en az $k_1 + k_2$ olduğunu gösteriyoruz. $i$ çiftindeki yeni yaylar, $s_i \in U$ ve $t_i \notin U$ ise 0, öbür bütün durumlarda en az $k_i$ ekler. İki çift de en az $k_i$ ekliyorsa işimiz bitmiştir. Yalnızca 1 numaralı çift 0 ekliyorsa $u(\delta(U)) \ge \lambda_1 \ge k_1$'dir ve 2 numaralı çift $k_2$ ekler. Yalnızca 2 numaralı çift 0 ekliyorsa 2. madde gereğince $u(\delta(U)) \ge \lambda_2 \ge k_2$'dir ve 1 numaralı çift $k_1$ ekler. İkisi de 0 ekliyorsa $U$ iki çifti de ayırır ve $u(\delta(U)) \ge M = k_1 + k_2$ olur. Demek ki değeri $k_1 + k_2$ olan bir akış vardır. Bütün yeni yayları doldurur. Aynı ayrıt üzerinde zıt yönlerde gideni birbirinden çıkarın. Bu, $\lvert f(e) \rvert \le u(e)$ olan $f$'yi verir. $s_2$ ve $t_2$ adlarının yerlerini değiştirirsek ispatta hiçbir şey değişmez ve bu, $g$'yi verir.
4. $f_1 = \frac12(f + g)$ ve $f_2 = \frac12(f - g)$ olsun. $f$'de $s_2$ köşesi $k_2$ gönderir, $g$'de $k_2$ alır. Demek ki $f_1$, $s_1$'den $t_1$'e $k_1$ getirir ve ikinci çiftinki birbirini götürür. Aynı biçimde $f_2$, $s_2$'den $t_2$'ye $k_2$ getirir ve birinci çiftinki birbirini götürür. Her ayrıt için
$$ \lvert f_1(e) \rvert + \lvert f_2(e) \rvert = \max(\lvert f(e) \rvert, \lvert g(e) \rvert) \le u(e) . $$
Demek ki $k_1 + k_2 = M$ toplamına ulaşılır. Tam sayı kapasitelerde $M$, $k_1$ ve $k_2$ tam sayıdır ve $f$ ile $g$ tam değerli olabilir. Demek ki $f_1$ ve $f_2$, $\frac12$'nin katlarıdır.

   Tam değerli akışlar yetmez. Bir $a, b, c, d$ döngüsü ile $s_1 a$, $s_2 b$, $t_1 c$, $t_2 d$ olmak üzere dört ayrıt daha alın; hepsinin kapasitesi 1 olsun. İki mal için de döngünün her yanından $\frac12$ gönderin. Döngünün her ayrıtı doludur ve iki değer de 1'dir. Demek ki $M = 2$'dir, çünkü her kaynaktan en çok 1 birim çıkabilir. Birinci malın değeri 1 olan tam değerli bir akışı, döngünün ya $b$'deki iki ayrıtını ya da $d$'deki iki ayrıtını kullanır. O zaman ikinci mal $b$'den çıkamaz ya da $d$'ye ulaşamaz. Demek ki tam değerli akışlar yalnızca 1 toplamına ulaşır.
:::
