---
title: "Neden işe yarar?"
source: content/C7-combinatorial-optimization/05-weighted-matchings/06-wmat-correct.md
source_hash: "688a2090"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi, bir mükemmel eşleme varsa algoritmanın her zaman bir eşleme ve aynı değerde bir dual çözüm bulduğunu ispatlıyoruz. Üç soru var. Algoritma sonsuza kadar çalışabilir mi? Son eşleme, çiçeklerin içinde de sıkı mıdır? $\varepsilon$'u hiçbir şeyin sınırlamaması ne anlama gelir?

İlk soru özen ister. Maliyetler gerçek sayılardır ve $\varepsilon$ 0 ya da çok küçük olabilir. Bu yüzden dual değerin her turda sabit bir miktar büyüdüğünü söyleyemeyiz. Hiç geri gitmeyen başka bir şeye ihtiyacımız var.

## Bir çiçeğin içinde

Örnekteki $\{a, b, c\}$ çiçeğini hatırlayın. $e$, $b$ ile eşlendiğinde geriye kalan $a, c$ içeride eşlendi. Dışarıdan gelen ayrıt $a$'dan girseydi $b, c$'yi eşleyebilirdik. Bu, çiçeklerin içindeki çiçekler için de geçerlidir.

::: lemma lem:wmat-open (Bir çiçeği açmak) {lean="none: blossoms with nodes are not in Mathlib"}
$B$ bir çiçek ve $v \in V(B)$ olsun. O zaman $V(B)$'nin $v$ dışındaki köşelerinin, yalnızca $B$'nin ve $B$'nin içindeki çiçeklerin döngülerindeki ayrıtları kullanan bir $N$ mükemmel eşlemesi vardır. $B$'nin içindeki bir $B'$ çiçeği ya da $B' = B$ için $N \cap \delta(V(B'))$ kümesinde, $v \in V(B')$ ise hiç ayrıt yoktur, $v \notin V(B')$ ise tam olarak bir ayrıt vardır.
:::

::: proof
$B$'nin içindeki çiçeklerin sayısı üzerinden tümevarım kullanırız. $B_1, \dots, B_k$ bu sırayla döngünün düğümleri ve $v$, $B_1$'de olsun. Döngünün $B_2$ ile $B_3$ arasındaki, $B_4$ ile $B_5$ arasındaki ayrıtlarını ve bu biçimde $B_{k-1}$ ile $B_k$ arasındakine kadar olanları alın. Bu mümkündür, çünkü $k$ tek sayıdır. Şimdi $i \ge 2$ olan her $B_i$ düğümünün bu ayrıtlardan tam olarak biri, bir $v_i \in V(B_i)$ ucuyla vardır. $B_i$ bir çiçekse iddiayı $B_i$ ve $v_i$'ye, ayrıca $B_1$ ve $v$'ye uygulayın. Bütün bu ayrıtların birleşimi $N$'dir.

$N$'nin bir ayrıtı $V(B')$'den yalnızca şu durumlarda çıkar. $B'$, $i \ge 2$ olan bir $B_i$ düğümüyse bu, $v_i$'deki seçilmiş tek ayrıttır. $B' = B_1$ ve $B' = B$ için böyle ayrıt yoktur. $B'$, $B_i$'nin içindeyse ve $v_i$'yi içeriyorsa $V(B_i)$'nin içindeki hiçbir ayrıt ondan çıkmaz, ama $v_i$'deki seçilmiş ayrıt çıkar. $B'$, $v_i$'yi içermiyorsa $V(B_i)$'nin içindeki tam olarak bir ayrıt ondan çıkar. $B_1$ için $v$ köşesinin ayrıtı yoktur. Her durumda sayı iddia edildiği gibidir.
:::

## Teorem

::: theorem thm:wmat-edmonds-weighted (En ucuz mükemmel eşlemeler üzerine Edmonds teoremi) {lean="none: the statement is about an algorithm; Mathlib has no matchings with costs"}
$G$, $n$ köşeli, $m$ ayrıtlı, ilmeği olmayan ve $c$ maliyetleri gerçek sayı olan bir çizge olsun. @alg:wmat-weighted-blossom en çok $n/2 + 1$ evreden sonra durur ve her evrede en çok $3n/2$ tur vardır. Algoritma şu iki cevaptan birini döndürür.

1. Bir $M$ mükemmel eşlemesi ve şu eşitliği sağlayan bir $y$ dual çözümü (@def:wmat-dual):
$$ c(M) = \sum_{v \in V} y_v + \sum_{S \in \mathcal{O}} y_S . $$ {#eq:wmat-equal}
Demek ki $M$ bir en ucuz mükemmel eşlemedir ve $y$ bir optimal dual çözümdür. $y_S > 0$ olan herhangi iki kümeden biri öbürünü içerir ya da ikisinin ortak köşesi yoktur. $n > 0$ ise böyle kümelerin sayısı $n/2$'den azdır.
2. $G - A$'nın köşe sayısı tek olan bileşenlerinin sayısı $\lvert A \rvert$'dan büyük olacak biçimde bir $A$ köşe kümesi. O zaman $G$'nin mükemmel eşlemesi yoktur ve dual değerler sınırsızdır.

Algoritma dual çözümü $O(n^2)$ kez değiştirir ve $O(n^2 (n + m))$ adım sürer. Yalıtılmış köşe yoksa bu $O(n^2 m)$'dir. Bir adım, iki sayının toplanması ya da karşılaştırılması ya da bir tabloya erişimdir.
:::

::: proof
$n > 0$ olsun.

*Değişmezler.* Kısım 5.5'in gösterdiği gibi, $y$'nin değişmesi (I1), (I2) ve (I3)'ü korur. *Büyütme* olayı yalnızca etiketleri değiştirir. *Büzme* için köke doğru giden yollar $X$ düğümünde buluşsun. $X$ düğümü dıştır, çünkü bir iç düğümün yalnızca bir çocuğu vardır, bu yüzden iki yol ilk olarak orada buluşamaz. İki yol da dış düğümlerden $X$'e gider, bu yüzden ikisinin de ayrıt sayısı çifttir. Yeni ayrıtla döngünün ayrıt sayısı tek olur ve ayrıtlarının hepsi sıkıdır. $M$'nin döngü üzerindeki ayrıtları artık içeridedir. $X$'in ebeveynine giden bir $M$ ayrıtı varsa bu ayrıt şimdi $M$'nin yeni çiçekteki ayrıtıdır. Döngünün başka hiçbir düğümünün dışarıdaki bir düğüme giden $M$ ayrıtı yoktur. Demek ki $M$ hâlâ bir eşlemedir. *Artırma* için $M$'nin yeni ayrıtları, ağaçların ayrıtları ve aralarındaki ayrıttır; hepsi sıkıdır. *Açma* için $y_B = 0$ olan bir küme çıkarırız, bu yüzden $y$ bir dual çözüm olarak kalır. $M$'nin ve ağacın yeni ayrıtları $B$'nin döngüsündedir, dolayısıyla sıkıdır.

*Çiçeklerin sayısı.* Her çiçek en az üç düğümü bir düğümde toplar. Bu yüzden en dıştaki düğümlerin sayısını en az 2 azaltır. Bu sayı çiçek yokken $n$'dir ve en az 1'dir. Demek ki her an en çok $(n-1)/2$ çiçek vardır.

*Bir evrenin turları.* En dıştaki düğümü dış olan bir köşeye dış köşe diyelim. Bir evre boyunca bir dış köşe dış kalır: yalnızca iç düğümler açılır ve bir büzme döngünün bütün köşelerini dış yapar. Olayları sayalım.

- Her *büyütme* en az bir köşeyi daha dış yapar.
- Her *büzme* de öyle. Döngü iki dış düğüm arasındaki bir ayrıtla kapanır ve bütün öbür ayrıtları bir dış düğümle bir iç düğümü birleştirir. Bu yüzden üzerinde bir iç düğüm vardır.
- Her *açma*, evre başladığında var olan bir çiçeği açar. Çünkü evre sırasında oluşan bir çiçek dıştır ve köşeleri dış kalır. Bu yüzden bu olaylardan en çok $(n-1)/2$ tane vardır.

Bir evrenin başında en az bir köşe dıştır. Bu yüzden ilk iki türden en çok $n - 1$ olay vardır. Son turla birlikte bu, en çok $(n - 1) + (n-1)/2 + 1 \le 3n/2$ tur verir.

*Evreler.* Bir *artırma* olayı en dıştaki serbest düğümlerin sayısını 2 azaltır ve başka hiçbir olay bu sayıyı değiştirmez. Bu yüzden en çok $n/2$ evre bu biçimde biter ve en çok bir evre hiçbir sınır olmadığı için biter.

*Birinci cevap.* Algoritma, en dıştaki hiçbir düğüm serbest olmadığı için dursun. $M$'nin ayrıtları en dıştaki düğümleri ikişer ikişer birleştirir, bu yüzden en dıştaki her $B$ çiçeğinin, bir $v \in V(B)$ ucuyla, tam olarak bir $M$ ayrıtı vardır. @lem:wmat-open gereğince $M$'yi her çiçeğin içinde tamamlayabiliriz. Bu, $G$'nin bir mükemmel eşlemesini verir. 9. adım onu bulur. (I2) ve (I3) gereğince bütün ayrıtları sıkıdır. Her $B'$ çiçeği için $\delta(V(B'))$'de tam olarak bir ayrıtı vardır. $B'$, dışarıdan gelen ayrıtın $v$ ucunu içeriyorsa bu o ayrıttır, içermiyorsa lemmadaki ayrıttır. (I1) gereğince $y_S > 0$ olan her küme böyle bir $V(B')$'dir. Şimdi @prop:wmat-weak-duality, @eq:wmat-equal eşitliğini ve optimalliği verir. İki çiçekten biri öbürünün içindedir ya da ikisinin ortak köşesi yoktur ve bunlardan en çok $(n-1)/2$ tane vardır.

*İkinci cevap.* $\varepsilon$'u hiçbir şey sınırlamasın. Sınır 3 yoktur, bu yüzden her iç düğüm tek bir köşedir. $A$'yı bu köşeler oluşturur. $X$ bir dış düğüm olsun. $X$'ten çıkan bir ayrıt, sınır 1 olmadığı için ağaçsız bir düğümde, sınır 2 olmadığı için de başka bir dış düğümde bitmez. Demek ki $A$'da biter. $X$'in köşeleri içerideki döngülerle bağlantılıdır. Bu yüzden $G - A$'nın bir bileşenini oluştururlar ve bu bileşenin köşe sayısı tek sayıdır. Her iç düğümün tam olarak bir çocuğu vardır ve her dış düğüm ya bir köktür ya da bir iç düğümün çocuğudur. Bu yüzden dış düğümlerin sayısı, $\lvert A \rvert$ artı ağaçların sayısıdır. Bu, $\lvert A \rvert$'dan büyüktür. Bir mükemmel eşlemede, köşe sayısı tek olan her bileşenin $A$'da kendine ait bir eşe ihtiyacı olurdu. Demek ki mükemmel eşleme yoktur. Bu, @thm:tutte teoreminin kolay yarısıdır.

Burada $y$'nin değişimine her $\varepsilon > 0$ için izin vardır. Değer, her dış düğüm için $\varepsilon$, her iç düğüm için $-\varepsilon$ kadar değişir. Bu yüzden $\varepsilon$ çarpı ağaçların sayısı kadar büyür ve sınırsızdır.

*Süre.* Bir program o andaki en dıştaki düğümlerin bir listesini, her köşenin en dıştaki düğümünü veren bir tabloyu ve her ayrıtın gevşekliğini veren bir tabloyu tutabilir. Bir tur, $\varepsilon$'u bulmak için her ayrıta bir kez, gevşeklikleri değiştirmek için bir kez daha ve her düğüme bir kez bakar. Bir olay etiketleri, listeyi ve en dıştaki düğümlerin tablosunu değiştirir; bu $O(n)$'dir. Demek ki bir tur $O(n + m)$ adım sürer ve $O(n^2)$ tur vardır. Yalıtılmış köşe yoksa $n \le 2m$'dir.
:::

Bütün maliyetler 0 ise birinci cevap bir mükemmel eşleme, ikinci cevap ise Tutte teoremindeki gibi bir $A$ kümesidir. Demek ki ispat Tutte teoremini bir kez daha gösterir. Çizge iki parçalıysa çiçek yoktur, çünkü aynı ağacın iki dış düğümü arasındaki bir ayrıt, uzunluğu tek sayı olan bir döngüyü kapatırdı. O zaman teorem, @thm:wmat-egervary ile aynı şeyi söyler, ama Macar yöntemi her seferinde bir ağaç büyütür.

Teorem ayrıca şunu söyler: $G$'nin bir mükemmel eşlemesi varsa @eq:wmat-primal eşleme programının, her $c$ maliyet vektörü için, elemanları 0 ve 1 olan bir optimal çözümü vardır. Bölüm 6 bunu, bütün mükemmel eşlemeleri doğrusal eşitsizliklerle betimlemek için kullanır.

## Yarımlar

Elle yapılan çalıştırmada bütün sayılar $1/2$'nin katlarıydı ve bunun bir nedeni var.

::: proposition prop:wmat-half-integral (Yarım tam sayılı dual çözümler) {lean="none: the proof follows the steps of the algorithm"}
Bütün maliyetler tam sayı olsun. O zaman bütün $y_v$ ve $y_S$ değişkenleri, @alg:wmat-weighted-blossom algoritmasının her adımında $\frac12$'nin katlarıdır. Demek ki $G$'nin bir mükemmel eşlemesi varsa her $y_v$'nin ve her $y_S$'nin $\frac12$'nin bir katı olduğu bir optimal dual çözüm vardır.
:::

::: proof
Bir $v$ köşesi için $p(v)$, $y_v$'nin ve $v \in S$ olan bütün $y_S$'lerin toplamı olsun. Bu, $v$'den, onu çevreleyen son hendeğin dış kenarına olan uzaklıktır. $u$ ve $v$ en dıştaki farklı düğümlerdeyse bir $uv$ ayrıtının kısıtı $p(u) + p(v) \le c_{uv}$ der.

En dıştaki her serbest düğüm, şimdiye kadar her an serbest bir düğümde bulunmuş bir köşe içerir. Tek bir köşe için bu açıktır; yeni bir serbest çiçek yapan bir büzme de eski kökü onun içine koyar. Böyle bir köşeye *hep serbest* diyelim. Bu köşe her evrenin her turunda dıştır, bu yüzden $p(v)$ sayısı her seferinde $\varepsilon$ kadar büyür. Başlangıçta bütün $y_v$'ler eşittir ve $\frac12$'nin katlarıdır. Demek ki hep serbest olan bütün köşelerin sayısı aynı $q$'dur.

Bir turdan önce bütün değişkenlerin $\frac12$'nin katları olduğunu varsayın. $uv$ sıkı bir ayrıt olsun. Kısıtı $p(u) + p(v) - 2 \sum y_S = c_{uv}$ denklemidir; buradaki toplam, iki ucu da içeren bütün $S$'ler üzerindendir. Demek ki $p(u) + p(v)$ bir tam sayıdır ve $2 p(v)$ de bir tam sayı olduğundan $p(u) - p(v)$ de bir tam sayıdır. Bir ağaçtaki her köşe, ağaçlardan ve döngülerden geçen, sıkı ayrıtlardan oluşan bir yolla kökteki hep serbest bir köşeye bağlıdır. Demek ki bir ağaçtaki bir köşenin her $p(v)$ sayısının $q$'dan farkı bir tam sayıdır.

Şimdi sınırlara bakın. Bir ayrıtın gevşekliği, bir tam sayı eksi $\frac12$'nin katlarının bir toplamıdır, bu yüzden $\frac12$'nin bir katıdır. İki dış düğüm arasındaki bir $uv$ ayrıtı için $p(u)$ ve $p(v)$ sayılarının ikisinin de $q$'dan farkı bir tam sayıdır. Bu yüzden $p(u) + p(v)$'nin $2q$ tam sayısından farkı bir tam sayıdır. $c_{uv} - p(u) - p(v)$ gevşekliği bir tam sayıdır ve yarısı $\frac12$'nin bir katıdır. Bir iç çiçeğin $y_B$ genişliği $\frac12$'nin bir katıdır. Demek ki $\varepsilon$ da $\frac12$'nin bir katıdır ve turdan sonra bütün değişkenler yine $\frac12$'nin katlarıdır.
:::

::: example ex:wmat-half (Tam sayılar yetmez)
İki üçgenli çizgede maliyetler tam sayıdır ve en iyi maliyet 12'dir. Tam sayılardan oluşan bir optimal dual çözüm var mı? Üçgenler arasındaki her ayrıt, her üçgenden bir ayrıtla birlikte, maliyeti 12 olan bir mükemmel eşlemededir. Demek ki 15 ayrıtın her biri bir en ucuz mükemmel eşlemededir ve @prop:wmat-weak-duality gereğince sıkıdır. $a$, $b$, $c$ üçgenlerden biri olsun. $y_S > 0$ olan bir $S$ kümesini *her* en ucuz eşleme tam olarak bir kez geçer. $S$'nin üç köşesi varsa ve $S$ üçgenlerden biri değilse iki üçgeni de böler ve bir en ucuz eşleme onu üç kez geçer. Beş köşeli bir kümenin kesimi, dışarıda bıraktığı $v$ köşesininkiyle aynıdır. Bu yüzden onun değişkenini $y_v$'ye ekleriz ve bir $z_v$ sayısı elde ederiz. Üçgenlerin çevresindeki hendekler $ab$ ayrıtına dokunmaz. Demek ki $z_a + z_b = z_b + z_c = z_a + z_c = 1$ ve $z_a = 1/2$ olur. Bu bir tam sayı değildir, bu yüzden değişkenlerin hepsi tam sayı değildir.
:::

::: check chk:wmat-correct
1. İspat neden dual çözümün değerinin her turda büyüdüğünü söyleyemez?
2. Bir çizgenin 9 köşesi var. Algoritma hangi cevabı verir ve çizge tam çizgeyse $A$ ne olabilir?
3. İspat, yeni çiçeklerin dış olduğunu nerede kullanır?
4. Bir çiçek 7 köşe içeriyor. Kendisi sayılmazsa içinde en çok kaç çiçek olabilir?
:::
