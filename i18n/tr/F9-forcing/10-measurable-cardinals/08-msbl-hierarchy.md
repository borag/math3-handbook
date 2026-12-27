---
title: Zorlama ve hiyerarşi
source: content/F9-forcing/10-measurable-cardinals/08-msbl-hierarchy.md
source_hash: "69326d9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ölçülebilir bir kardinal, $\mathbf{V} = \mathbf{L}$ olup olmadığını karara bağlar. CH'yi de karara bağlar mı? 1947'de Kurt Gödel, bu türden yeni aksiyomların bunu yapabileceğini umuyordu [@godel1947]. Ölçülebilir kardinaller için cevap, Cohen'in çalışmasından kısa süre sonra Azriel Lévy ve Robert Solovay'dan geldi [@levysolovay1967] ve bu cevap hayırdır. Bunun nedeni, CH'nin küçük kümeler hakkında bir önerme olması ve onu küçük bir kısmi sıralı kümeyle değiştirebilmemizdir.

## Küçük zorlama büyük kardinalleri korur

::: theorem thm:msbl-levy-solovay (Lévy ve Solovay)
$M$, ZFC'nin sayılabilir geçişken bir modeli olsun. $\kappa$, $M$'de ölçülebilir bir kardinal olsun ve $\mathbb{P} \in M$, $M$'de $|\mathbb{P}| < \kappa$ olan bir kısmi sıralı küme olsun. $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun. O zaman $\kappa$, $M[G]$'de ölçülebilir bir kardinaldir.
:::

::: proof
Bu, kısmın en zor ispatıdır. İlk okumada atlayabilirsiniz.

$U \in M$, $M$'de $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. $M[G]$'de $\kappa$ kümesinin yeni alt kümeleri olabilir, bu yüzden $U$ orada belki bir ultrafiltre değildir. $U$'nun ürettiği filtreyi alırız. $M[G]$'de şöyle tanımlayalım:
$$ W = \{X \subseteq \kappa : A \subseteq X \text{ en az bir küme için: } A \in U\} . $$ {#eq:msbl-generated}
O zaman $\kappa \in W$ ve $\emptyset \notin W$ olur; ayrıca $W$, üst kümeler ve sonlu kesişimler altında kapalıdır. $U$'daki her küme sonsuzdur, bu yüzden $W$ tek elemanlı hiçbir küme içermez.

*$W$ bir ultrafiltredir.* $X \in M[G]$ ve $X \subseteq \kappa$ olsun; $\tau$, $X$ için bir ad olsun. $p \in \mathbb{P}$ için şunları tanımlayalım:
$$ A^1_p = \{\xi < \kappa : p \Vdash \check{\xi} \in \tau\}, \qquad A^0_p = \{\xi < \kappa : p \Vdash \check{\xi} \notin \tau\} . $$ {#eq:msbl-decided}
@thm:fnam-definability gereğince $p \mapsto (A^0_p, A^1_p)$ dönüşümü $M$'dedir. $M$'de şu kümenin yoğun olduğunu gösteririz:
$$ D = \{p \in \mathbb{P} : A^0_p \in U \text{ veya } A^1_p \in U\} $$
$q \in \mathbb{P}$ olsun. @cor:fnam-rules gereğince her $\xi < \kappa$ için $\check{\xi} \in \tau$ önermesini karara bağlayan bir $r \le q$ vardır. Dolayısıyla şu eşitlik geçerlidir:
$$ \kappa = \bigcup_{r \le q} (A^0_r \cup A^1_r) . $$
Bu, en çok $2 \cdot |\mathbb{P}|$ kümenin birleşimidir. $\kappa$ sonsuz bir kardinal olduğu için bu sayı $\kappa$'dan küçüktür. Demek ki bu kümelerden biri $U$'dadır ve onun $r \le q$ koşulu $D$'dedir. $G$ jenerik olduğu için bir $p \in G \cap D$ vardır. $A^1_p \in U$ ise doğruluk teoremi (@thm:fnam-truth) gereğince $A^1_p \subseteq X$ ve $X \in W$ olur. $A^0_p \in U$ ise $A^0_p \subseteq \kappa \setminus X$ ve $\kappa \setminus X \in W$ olur.

*$W$, $\kappa$'dan az sayıda kümenin kesişimi altında kapalıdır.* $M[G]$'de $\gamma < \kappa$ ve $\alpha < \gamma$ için $X_\alpha \in W$ olsun. $M[G]$'deki seçim aksiyomu gereğince $g(\alpha) \subseteq X_\alpha$ olan bir $g : \gamma \to U$ fonksiyonu vardır. $\dot{g}$, $g$ için bir ad olsun ve $p_0 \in G$, $\dot{g}$'nin $\check{\gamma}$'dan $\check{U}$'ya bir fonksiyon olduğunu zorlasın. $g$'yi $M$'de bulamayız ama değerleri için az sayıda aday bulabiliriz. $M$'de şöyle tanımlayalım:
$$ \mathcal{A} = \{A \in U : p \Vdash \dot{g}(\check{\alpha}) = \check{A} \text{ en az bir ikili için: } p \le p_0 \text{ ve } \alpha < \gamma\} . $$
Verilen $p$ ve $\alpha$ için böyle en çok bir $A$ vardır (@lem:fnam-decide). Dolayısıyla $\mathcal{A}$'nın en çok $|\mathbb{P}| \cdot |\gamma| < \kappa$ elemanı vardır. $U$, $M$'de $\kappa$-tam olduğu için $A^* = \bigcap \mathcal{A}$ kümesi $U$'dadır. Doğruluk teoremi gereğince her $\alpha < \gamma$ için $g(\alpha) \in \mathcal{A}$ olur. Demek ki her $\alpha < \gamma$ için $A^* \subseteq g(\alpha) \subseteq X_\alpha$ ve $\bigcap_{\alpha < \gamma} X_\alpha \in W$ olur.

*$\kappa$, $M[G]$'de sayılamaz bir kardinaldir.* $M[G]$'de $\kappa$ ile bir $\gamma < \kappa$ arasında birebir örten bir fonksiyon olsaydı, $\kappa$ tek elemanlı $\gamma$ tane kümenin birleşimi olurdu. Bu kümelerin tümleyenleri $W$'dedir ve kesişimleri boştur; bu, bir önceki adımla çelişir. Demek ki $\kappa$ bir kardinaldir ve $\omega$'dan büyüktür.
:::

Yani küçük bir kısmi sıralı küme $\kappa$'yı görmez. İspat, $\kappa$'yı her koşul için bir parça olacak şekilde böler ve ultrafiltre bu parçalardan birini seçer.

::: corollary cor:msbl-ch (Ölçülebilir kardinaller CH'yi karara bağlamaz)
“Ölçülebilir bir kardinal vardır” aksiyomuyla birlikte ZFC tutarlıysa, şu iki teori de tutarlıdır:

1. “ölçülebilir bir kardinal vardır” ve CH ile birlikte ZFC;
2. “ölçülebilir bir kardinal vardır” ve CH'nin değillemesi ile birlikte ZFC.
:::

::: proof
$\kappa$, $M$'de ölçülebilir olsun. @thm:msbl-inaccessible gereğince $\kappa$, $M$'de erişilemezdir. Teori 1 için $\operatorname{Fn}(\omega_1, 2, \omega_1)^M$ kümesini alın. $M$'de bu kümenin $2^{\aleph_0} < \kappa$ elemanı vardır ve @thm:cnch-force-ch gereğince CH, $M[G]$'de doğrudur. Teori 2 için $\operatorname{Fn}(\omega_2 \times \omega, 2)^M$ kümesini alın. Bu kümenin $\aleph_2 < \kappa$ elemanı vardır ve @thm:cnch-not-ch gereğince CH, $M[G]$'de yanlıştır. @thm:msbl-levy-solovay gereğince $\kappa$ her iki durumda da $M[G]$'de ölçülebilirdir.

Modellerden tutarlılığa geçiş adımı @thm:fnam-consistency ile verilir; burada temel teori, ZFC ve “ölçülebilir bir kardinal vardır” önermesidir. Kısım 5.8 bunu o teoremden sonra açıklar.
:::

Aynı yolla, ölçülebilir bir kardinal, eğer tutarlıysa, $2^{\aleph_0} = \aleph_5$ ile de tutarlıdır.

## Daha büyük kardinaller

Elemanter gömmeler genel bir tarif verir. Kritik noktası $\kappa$ olan bir $j : \mathbf{V} \to M$ gömmesi isteyin ve $M$'nin $\mathbf{V}$'ye daha yakın olmasını isteyin. Ölçülebilir bir kardinal için $V_{\kappa + 1} \subseteq M$ olur ve genel olarak daha iyisi yoktur.

::: definition def:msbl-large (Güçlü kardinaller, Woodin kardinalleri ve süperkompakt kardinaller)
Bütün gömmeler, evrenin geçişken sınıflara elemanter gömmeleridir.

1. Her $\lambda$ ordinali için $\operatorname{crit}(j) = \kappa$, $j(\kappa) > \lambda$ ve $V_\lambda \subseteq M$ olan bir $j : \mathbf{V} \to M$ varsa, $\kappa$'ya *güçlü kardinal* denir.
2. $\delta$ bir kardinalse ve her $f : \delta \to \delta$ için, bütün $\alpha < \kappa$ için $f(\alpha) < \kappa$ olan bir $\kappa < \delta$ ile $\operatorname{crit}(j) = \kappa$ ve $V_{j(f)(\kappa)} \subseteq M$ olan bir $j : \mathbf{V} \to M$ varsa, $\delta$'ya **Woodin kardinali** (Woodin cardinal) denir.
3. Her $\lambda \ge \kappa$ için, $\operatorname{crit}(j) = \kappa$ ve $j(\kappa) > \lambda$ olan ve $M$'nin elemanlarından oluşan her $(a_\alpha)_{\alpha < \lambda}$ dizisinin $M$'de olmasını sağlayan bir $j : \mathbf{V} \to M$ varsa, $\kappa$'ya **süperkompakt kardinal** (supercompact cardinal) denir.
:::

“Bir $j$ vardır” ifadesi sınıflardan söz eder. Ölçülebilir kardinallerde olduğu gibi, ultrafiltrelerden ve ultrafiltre sistemlerinden söz eden eşdeğer biçimler vardır ve bunlar kümedir [@kanamori2003]. Her süperkompakt kardinal güçlüdür. Her süperkompakt kardinal aynı zamanda bir Woodin kardinalidir ve altında birçok Woodin kardinali vardır. Bir Woodin kardinalinin kendisinin ölçülebilir olması gerekmez ama altında birçok ölçülebilir kardinal vardır.

Tekil kardinaller hipotezinin her başarısızlığının arkasında da büyük kardinaller vardır (Kısım 8.8). Menachem Magidor, süperkompakt bir kardinali olan bir modelden başladı ve $\aleph_\omega$'nın güçlü limit kardinal olduğu ve $2^{\aleph_\omega} > \aleph_{\omega + 1}$ olan bir model elde etti [@magidor1977]. İkinci bir makalede daha büyük kardinaller kullandı ve orada GCH ilk kez $\aleph_\omega$'da başarısız olur [@magidor1977a]. Burada bazı büyük kardinaller zorunludur. $\mu$, $2^\mu > \mu^+$ olan tekil bir güçlü limit kardinalse, ölçülebilir kardinalleri olan bir iç model vardır [@mitchell1992].

Bu tarif ne kadar ileri gidebilir? En iyi durum $M = \mathbf{V}$ olurdu. Kenneth Kunen bunun olanaksız olduğunu ispatladı.

::: theorem thm:msbl-kunen (Kunen)
Aşikâr olmayan hiçbir $j : \mathbf{V} \to \mathbf{V}$ elemanter gömmesi yoktur.
:::

@def:msbl-embedding tanımındaki gibi bir formülle tanımlanan bir $j$ için bu, ZFC'nin bir şemasıdır. [@kunen1971] içindeki teorem daha güçlüdür. Yerine koyma aksiyomu $j$'den söz eden formüller için kullanılabiliyorsa, teorem herhangi bir $j$ sınıfına, tanımı olmayan bir sınıfa bile izin verir. @exr:msbl-kunen bu biçimin bir ispatını adım adım verir. Bu biçimin bilinen bütün ispatları seçim aksiyomunu kullanır. Bir formülle tanımlanan bir $j$ için ZF yeterlidir [@suzuki1999]. Tanımı olmayan bir gömmenin, seçim aksiyomu olmadan ZF'nin bir modelinde var olup olamayacağı bilinmemektedir.

## Basamaklar neleri karara bağlar

@fig:msbl-hierarchy merdiveni gösterir, tablo da ilk sonuçları sıralar. *Projektif* kümeler, $\mathbb{R}^n$ uzaylarındaki Borel kümelerinden sonlu sayıda izdüşüm ve tümleyenle elde ettiğimiz kümelerdir. Bölüm 11 bunları tanımlar ve bir oyunun belirlenmiş olmasının ne demek olduğunu söyler. $\mathbf{L}(\mathbb{R})$ sınıfı, @def:cstr-relative tanımındaki sınıftır.

::: figure fig:msbl-hierarchy {fig=f9-msbl-hierarchy width=0.9}
Bu bölümdeki büyük kardinallerin merdiveni. Her basamağın solunda adı, sağında da verdiği şeylerden biri vardır. Hipotez basamaktan basamağa güçlenir. En üstte Kunen'in duvarı vardır.
:::

::: example ex:msbl-ladder (Gerçek sayılar için ilk sonuçlar)

| hipotez | bir sonuç | kaynak |
| --- | --- | --- |
| bir modelde, bir erişilemez kardinal | ZFC'nin, her projektif kümenin Lebesgue ölçülebilir olduğu başka bir modeli | [@solovay1970] |
| bir ölçülebilir kardinal | yalnızca sayılabilir sayıda gerçek sayı $\mathbf{L}$'dedir | @thm:msbl-reals-of-l |
| bir ölçülebilir kardinal | analitik bir kümeyle oynanan her oyun belirlenmiştir | [@martin1970] |
| sonsuz sayıda Woodin kardinali | her projektif oyun belirlenmiştir | [@martinsteel1989] |
| bir süperkompakt kardinal | $\mathbf{L}(\mathbb{R})$'deki her gerçek sayı kümesi Lebesgue ölçülebilirdir | [@shelahwoodin1990] |

İlk satır tutarlılık hakkında bir önermedir: zorlama, yeni modeli verilen modelden kurar. Öbür satırlar $\mathbf{V}$'deki teoremlerdir. Tablodaki hipotezlerin hiçbiri CH'yi karara bağlamaz, çünkü küçük zorlama bunların hepsini korur [@kanamori2003].
:::

Yani büyük kardinaller, basit bir tanımı olan gerçek sayı kümeleri hakkındaki doğal önermeleri gerçekten karara bağlar. CH ise *bütün* gerçek sayı kümelerinden söz eder ve bu listedeki büyük kardinaller orada sessizdir.

## HOD, Ultimate L ve talepkâr kardinaller

Bu son parça çözülmemiş sorular hakkında bilgi verir. Kaynakları 25 Aralık 2026'da kontrol ettik.

$\mathbf{L}$, ölçülebilir bir kardinal için fazla küçüktür ve $\mathbf{L}[U]$'da yalnızca bir tane vardır. $\mathbf{L}$'ye benzeyen, $\mathbf{V}$'ye yakın olan ve $\mathbf{V}$'deki bütün büyük kardinallere sahip bir iç model var mıdır? W. Hugh Woodin'in programı, *Ultimate L* denen böyle bir modeli arar [@woodin2017]. Bu model, @thm:cstr-hod içindeki $\mathbf{HOD}$ sınıfıyla bağlantılıdır. Woodin bir ikilik ispatladı: genişletilebilir denen, yeterince büyük bir kardinalin üstünde $\mathbf{HOD}$, $\mathbf{V}$'ye ya yakındır ya da ondan uzaktır. Onun *HOD sanısı*, kabaca, böyle bir kardinalle birlikte ZFC'nin birinci durumu ispatladığını söyler. Bu sanı çözülmemiştir.

2024'te Juan P. Aguilera, Joan Bagaria ve Philipp Lücke *talepkâr kardinaller*i tanımladı [@aguilerabagarialucke2024]. Talepkâr bir kardinalin $\mathbf{V} \ne \mathbf{HOD}$ olmasını gerektirdiğini belirtiyorlar. Genişletilebilir bir kardinalin üstündeki talepkâr bir kardinalin, ikiliğin ikinci durumunu verdiğini de belirtiyorlar. Demek ki böyle bir kardinal çiftiyle birlikte ZFC tutarlıysa, HOD sanısı yanlıştır. Bu teorinin tutarlılığını, ZF'de seçim aksiyomuyla çelişen bazı büyük kardinallerin tutarlılığından ispatlıyorlar. Bunların tutarlı olup olmadığını kimse bilmiyor. Makale bir ön baskıdır ve kontrol ettiğimiz gün arXiv'deki sayfasında hiçbir dergi adı yoktu.

::: check chk:msbl-hierarchy
1. @thm:msbl-levy-solovay teoreminin ispatında, $\operatorname{Fn}(\omega, \kappa)$ çökertmesi için hangi adım geçersiz olur?
2. $\kappa$, $M$'de ölçülebilir olsun. $n \ge 1$ olsun. Art arda iki jenerik genişlemeyle $M$'den, $\kappa$'nın ölçülebilir olduğu ve $2^{\aleph_0} = \aleph_n$ olan bir modele geçebileceğimizi gösterin.
3. $\kappa$ güçlü bir kardinal olsun. $\lambda = \kappa + 2$ kullanarak $\kappa$'nın altında ölçülebilir bir kardinal olduğunu gösterin.
4. $j : \mathbf{V} \to M$, $\kappa$ üzerindeki bir ultrafiltrenin gömmesi olsun. $j$, süperkompakt kardinal tanımındaki hangi koşulu $\lambda = \kappa$ için sağlar? Bu koşulu $\lambda = \kappa^+$ için sağlar mı?
:::
