---
title: "Bütün eşlemeler"
source: content/C7-combinatorial-optimization/06-matching-polytope/04-mpol-matching.md
source_hash: "f8fc7579"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir üçgenin dört eşlemesi vardır: boş küme ve üç tek ayrıtı. Ayrıtlar için $x_1, x_2, x_3$ koordinatlarıyla bunlar 0, $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ noktalarıdır. Çizgenin köşelerindeki koşullar, her çift için $x_i + x_j \le 1$'dir. Bu koşullar hangi köşeyi ekler?

Üçünü de eşitlik yapın. Bu $(\frac12, \frac12, \frac12)$ verir. @fig:mpol-triangle içindeki sol resim, politopu bu beşinci köşeyle gösteriyor. $x_1 + x_2 + x_3 \le 1$ eşitsizliği, bir üçgende bir eşlemenin en çok bir ayrıtının olduğunu söyler. Beşinci köşeyi kesip atar ve kalan, eşleme politopudur.

::: figure fig:mpol-triangle {fig=c7-mpol-triangle width=0.95}
Sol: bir üçgen için $x_i + x_j \le 1$ olan $x \ge 0$ noktaları. Üç yarımlı köşe dolu bir karedir. Sağ: boyalı $x_1 + x_2 + x_3 = 1$ düzlemi bu köşeyi kesip atmıştır. Geriye kalan, dört eşlemenin örtüsüdür.
:::

## Çiçek eşitsizlikleri

$U$ tek sayıda köşesi olan bir küme olsun. Bir eşlemenin iki ucu da $U$'da olan en çok $(\lvert U \rvert - 1)/2$ ayrıtı vardır. Demek ki her eşleme şunu sağlar:
$$ x(E[U]) \le \frac{\lvert U \rvert - 1}{2} \qquad \text{köşe sayısı tek olan her küme için: } U \subseteq V . $$ {#eq:mpol-blossom}
Buna $U$'nun **çiçek eşitsizliği** (blossom inequality) denir. Tek köşeli bir küme için $0 \le 0$ der. $U$ üzerinden $x(\delta(v)) \le 1$ eşitsizliklerinin toplamının yarısı yalnızca $x(E[U]) \le \lvert U \rvert / 2$ verir. Köşe sayısı tek olan bir küme için çiçek eşitsizliği sağ tarafı aşağı yuvarlar. Bölüm 7 bu adımdan bir yöntem yapar.

::: theorem thm:mpol-matching-polytope (Edmonds: eşleme politopu) {lean="none: Mathlib has no polytopes of matchings in general graphs"}
$G = (V, E)$ ilmeği olmayan bir çizge olsun. O zaman $\operatorname{M}(G)$, şu koşulları sağlayan bütün $x \in \mathbb{R}^E$'lerin kümesidir:
$$ x \ge 0, \qquad x(\delta(v)) \le 1 \ (v \in V), \qquad x(E[U]) \le \tfrac12 (\lvert U \rvert - 1) \ (U \subseteq V \text{, köşe sayısı tek}) . $$ {#eq:mpol-matching-system}
:::

Düşünce, her serbest köşeye bir eş vermektir. Çizgenin ikinci bir kopyasını alın ve @fig:mpol-two-copies içindeki gibi her köşeyi kopyasıyla birleştirin.

::: figure fig:mpol-two-copies {fig=c7-mpol-two-copies width=0.8}
Beş köşeli bir çizgenin iki kopyası ve her köşe ile kopyası arasında kesikli bir ayrıt. Kalın ayrıtlar, çizgenin bir eşlemesi, onun kopyası ve serbest köşenin iki kopyası arasındaki ayrıttır. Bunlar bir mükemmel eşleme oluşturur.
:::

::: proof
Her eşleme sistemi sağlar, eşlemelerin her karışımı da öyle. Şimdi $x$ sistemi sağlasın. $\widehat{G}$; $G$'den, her $v$ için bir $v'$ köşesi ve her $e$ için bir $e'$ ayrıtı olan bir $G'$ kopyasından ve bütün $v \in V$ için $vv'$ ayrıtlarından oluşsun. Şunları koyun:
$$ \widehat x_e = \widehat x_{e'} = x_e, \qquad \widehat x_{vv'} = 1 - x(\delta(v)) . $$
Hiçbir değer negatif değildir ve $\widehat{G}$'nin her köşesindeki toplam 1'dir. Tek pariteli kesimleri kontrol edelim. $\widehat{G}$'nin köşe sayısı tek olan bir kümesi, $A, B \subseteq V$ ve $\lvert A \rvert + \lvert B \rvert$ tek sayı olmak üzere $W = A \cup B'$ biçimindedir. $v$ köşesi $A$ ve $B$'den tam olarak birindeyse $vv'$ ayrıtı bu kümenin kesimindedir. Demek ki
$$ \widehat x(\delta(W)) = x(\delta(A)) + x(\delta(B)) + \sum_{v \in A \mathbin{\triangle} B} \bigl( 1 - x(\delta(v)) \bigr) . $$ {#eq:mpol-two-cuts}
$A \setminus B$ ve $B \setminus A$ kümelerinden birinin köşe sayısı tektir, çünkü büyüklüklerinin toplamı tek sayıdır. Ona $C$ diyelim. $\delta(C)$'deki her ayrıt $\delta(A)$'dadır ya da $\delta(B)$'dedir. Bunu görmek için $C = A \setminus B$ olsun ve $pq$, $p \in C$ ve $q \notin C$ olan bir ayrıt olsun. $q \notin A$ ise ayrıt $\delta(A)$'dadır. $q \in A$ ise $q \in B$ ve $p \notin B$'dir, bu yüzden ayrıt $\delta(B)$'dedir. $C = B \setminus A$ durumu aynıdır. @eq:mpol-two-cuts içindeki toplamda yalnızca $C$'nin terimlerini tutarız. Bu şunu verir:
$$ \widehat x(\delta(W)) \ge x(\delta(C)) + \lvert C \rvert - \sum_{v \in C} x(\delta(v)) = \lvert C \rvert - 2 x(E[C]) \ge 1 . $$
Burada $C$ üzerinden toplam, $C$'nin içindeki her ayrıtı iki kez, $\delta(C)$'nin her ayrıtını bir kez sayar ve son adım $C$'nin çiçek eşitsizliğidir.

Demek ki $\widehat x$, $\widehat{G}$ için @thm:mpol-edmonds teoreminin sistemini sağlar ve $\widehat{G}$'nin mükemmel eşlemelerinin bir karışımıdır. $\widehat{G}$'nin bir mükemmel eşlemesinin $G$'de bulunan ayrıtları $G$'nin bir eşlemesini oluşturur. Demek ki $x$, $G$'nin eşlemelerinin bir karışımıdır.
:::

Bir üçgen için $\widehat{G}$ çizgesi @sec:mpol-opening içindeki prizmadır. Üç yarımlı nokta $h$ noktasına, üçgenin çiçek eşitsizliği de iki üçgen arasındaki kesime dönüşür.

## Dualde tam sayılar

Teorem gereğince bir eşlemenin en büyük ağırlığı bir doğrusal programın optimumudur. Dualinin her köşe için bir $y_v \ge 0$ sayısı ve $\lvert U \rvert \ge 3$ olan, köşe sayısı tek her küme için bir $z_U \ge 0$ sayısı vardır. Bu, şunun minimumudur:
$$ \sum_{v \in V} y_v + \sum_U \frac{\lvert U \rvert - 1}{2}\, z_U \quad \text{kısıtlar:} \quad y_u + y_v + \sum_{U \ni u, v} z_U \ge w_e \ \text{ her ayrıt için: } e = uv . $$ {#eq:mpol-matching-dual}
@cor:wmat-max-weight, tam sayı olan ağırlıklar için her $y_v$'nin $\frac12$'nin bir katı olduğu bir optimal çözüm buldu. Daha iyisini yapabiliriz.

::: theorem thm:mpol-cunningham-marsh (Cunningham ve Marsh) {lean="none: Mathlib has no totally dual integral systems"}
$G$ ilmeği olmayan bir çizge olsun. @eq:mpol-matching-system sistemi tümüyle dual tam sayılıdır: elemanları tam sayı olan her $w$ satırı için @eq:mpol-matching-dual programının tam sayılardan oluşan bir optimal çözümü vardır.
:::

::: proof
$\nu(w)$, bir eşlemenin en büyük ağırlığı olsun. Zayıf dualite gereğince @eq:mpol-matching-dual programının minimumu en az $\nu(w)$'dir. Bu yüzden değeri $\nu(w)$ olan tam sayılı bir çözüme ihtiyacımız var. Böyle bir çözümü olmayan bir $(G, w)$ ikilisinin bulunduğunu varsayın ve $\lvert V \rvert + \lvert E \rvert + \sum_e \lvert w_e \rvert$'si en küçük olan birini alın. $w_e \le 0$ olan bir ayrıt $\nu(w)$'yi değiştirmez ve kısıtı her zaman geçerlidir. Demek ki her ayrıt için $w_e \ge 1$'dir. Ayrıca $G$ bağlantılıdır ve bir ayrıtı vardır.

*Durum 1: bir $v$ köşesini her en ağır eşleme örter.* $v$'deki her ayrıtın ağırlığını 1 düşürün ve sonuca $w'$ deyin. En ağır eşlemeler tam olarak 1 kaybeder; bütün öbürlerinin ağırlığı önceden en çok $\nu(w) - 1$'di. Demek ki $\nu(w') = \nu(w) - 1$'dir. $(G, w')$ ikilisi daha küçüktür ve değeri $\nu(w')$ olan tam sayılı bir çözümü vardır. $y_v$'ye 1 ekleyin. Bu, $w$ için değeri $\nu(w)$ olan tam sayılı bir çözümdür ve bu bir çelişkidir.

*Durum 2: her köşe için onu örtmeyen bir en ağır eşleme vardır.* Şimdi *bütün* ayrıtlar için $w'_e = w_e - 1 \ge 0$ olsun. $w'(M)$ ağırlığı en büyük olan bütün eşlemeler arasından ayrıt sayısı en büyük olanlara bakın ve onlara *iyi* deyin. İyi bir $M$ eşlemesi, $\lvert N \rvert \le \lvert M \rvert$ olan her $N$ eşlemesi için şunu sağlar:
$$ w(N) = w'(N) + \lvert N \rvert \le w'(M) + \lvert M \rvert = w(M) . $$ {#eq:mpol-good}
İyi bir eşleme mükemmel değildir: öyle olsaydı @eq:mpol-good, mükemmel olmayan her $N$ için kesin eşitsizlik olurdu ve her en ağır eşleme mükemmel olurdu; bu, Durum 2'nin varsayımına aykırıdır.

İyi bir $M$'nin tam olarak bir köşeyi serbest bıraktığını varsayın. O zaman $n$ tek sayıdır, hiçbir eşlemenin $\lvert M \rvert = (n-1)/2$'den çok ayrıtı yoktur ve @eq:mpol-good, $\nu(w) = \nu(w') + (n-1)/2$ verir. $w'$ için tam sayılı bir çözüm alın ve $z_V$'ye 1 ekleyin. Yine $w$ için değeri $\nu(w)$ olan tam sayılı bir çözüm elde ederiz.

Demek ki her iyi eşleme en az iki köşeyi serbest bırakır. İyi bir $M$ ve $G$'deki uzaklığı olabilecek en küçük olan iki serbest $u, v$ köşesi seçin. Uzaklık en az 2'dir. Çünkü bir $uv$ ayrıtı $M$'ye eklenebilirdi; $w'$ ağırlığı düşmezdi ve bir ayrıt daha olurdu. $t$, $u$'dan $v$'ye giden bir en kısa yolun bir iç köşesi olsun. $t$, $u$'ya ve $v$'ye, bu ikisinin birbirine olduğundan daha yakındır, bu yüzden $M$, $t$'yi örter. Varsayım gereğince $w$ için bir $N$ en ağır eşlemesi $t$'yi örtmez.

$P$, ayrıt kümesi $M \mathbin{\triangle} N$ olan çizgede $t$'nin bileşeni olsun. Bu, $t$'de $M$'nin bir ayrıtıyla başlayan bir yoldur ve ayrıtları sırayla $M$'de ve $N$'dedir. $M_P$ ve $N_P$, $P$'nin $M$'deki ve $N$'deki ayrıtları olsun. İki eşlemede de $P$ üzerindeki iki kümenin yerini değiştirirsek $N$, $w$ için daha ağır olamaz ve $M$, $w'$ için daha ağır olamaz: $w(M_P) \le w(N_P)$ ve $w'(N_P) \le w'(M_P)$. İki eşitsizliği toplayın. Her ayrıtta $w = w' + 1$ olduğundan bu, $\lvert M_P \rvert \le \lvert N_P \rvert$ verir. Ama $P$, $M$'nin bir ayrıtıyla başlar, bu yüzden $\lvert M_P \rvert \ge \lvert N_P \rvert$'dir. O hâlde sayılar eşittir ve o zaman birinci eşitsizlik $w'(M_P) \le w'(N_P)$ der, dolayısıyla bunlar da eşittir. Demek ki $M' = M \mathbin{\triangle} P$ eşlemesi iyidir. $t$'yi serbest bırakır. $u$ ve $v$ köşeleri $M$'de serbesttir, bu yüzden her biri ancak $P$'nin bir ucu olabilir. Yolun $t$'den başka bir ucu vardır, bu yüzden $M'$ ayrıca $u$'yu ya da $v$'yi serbest bırakır. Bu ikilinin uzaklığı $u, v$'ninkinden küçüktür ve bu bir çelişkidir.
:::

@thm:pldy-tdi gereğince, sağ tarafı tam sayılı olan tümüyle dual tam sayılı bir sistemin yalnızca tam sayılı köşeleri vardır. Demek ki bu ispat @thm:mpol-matching-polytope teoremini iki kopya olmadan ikinci kez verir.

::: pitfall pit:mpol-which-system (Teorem tek bir biçim hakkındadır)
Aynı politop için farklı bir sistemin bu özelliği olmayabilir. @eq:mpol-system içindeki tek pariteli kesimlerle *mükemmel* eşlemeler için, tam sayı olan maliyetler dualde yarımları zorunlu kılabilir. Oyuncular için bir üçgenin üç ayrıtı her optimal dual çözümde sıkıdır, bu yüzden her köşenin sayısı $\frac12$'dir. Ayrıca @eq:mpol-matching-dual programının optimal çözümlerinin hepsi tam sayılı değildir: ağırlığı 1 olan tek bir ayrıt için $y = (\frac12, \frac12)$ da optimaldir.
:::

## Tutte-Berge formülü

Bütün ayrıtlara 1 ağırlığını verin. O zaman $\nu(w)$, bir eşlemenin $\nu(G)$ en büyük büyüklüğüdür. Tam sayılı bir çözüm neye benzer? $A$, $y_v \ge 1$ olan köşelerin kümesi, $\mathcal{U}$ da $z_U \ge 1$ olan kümelerin ailesi olsun. $A$'da ucu olmayan her ayrıt $\mathcal{U}$'nun bir kümesinin içindedir. Değer için şu geçerlidir:
$$ \nu(G) \ge \lvert A \rvert + \sum_{U \in \mathcal{U}} \Bigl\lfloor \frac{\lvert U \rvert}{2} \Bigr\rfloor . $$ {#eq:mpol-berge-dual}
Şimdi ailenin ortak köşesi olan iki $X, Y$ kümesinin yerine, olabildiğince sık, birleşimlerini koyun. Birleşimin en çok $\lvert X \rvert + \lvert Y \rvert - 1$ köşesi vardır ve bütün $a, b$ tam sayıları için $\lfloor \frac{a + b - 1}{2} \rfloor \le \lfloor \frac a2 \rfloor + \lfloor \frac b2 \rfloor$'dir. Demek ki toplam büyümez. Sonunda kümelerin ortak köşesi yoktur ve $G - A$'nın ayrıtı olan her $K$ bileşeni bunlardan birinin içindedir. Demek ki toplam, en az $G - A$'nın bütün bileşenleri üzerinden $\sum_K \lfloor \lvert K \rvert / 2 \rfloor$ kadardır. $\operatorname{odd}(G - A)$, köşe sayısı tek olan bileşenlerin sayısı olsun. O zaman
$$ \nu(G) \ge \lvert A \rvert + \sum_K \Bigl\lfloor \frac{\lvert K \rvert}{2} \Bigr\rfloor = \frac{n + \lvert A \rvert - \operatorname{odd}(G - A)}{2} . $$
Öte yandan, bir eşlemenin bir ucu $A$'da olan en çok $\lvert A \rvert$ ayrıtı ve $K$'de en çok $\lfloor \lvert K \rvert / 2 \rfloor$ ayrıtı vardır. Demek ki sağ taraf, her $A$ kümesi için, bir üst sınırdır da. Bu, Tutte-Berge formülüdür (@thm:gmat-tutte-berge).

::: check chk:mpol-matching
1. Bir üçgenin köşelerinden birine asılı dördüncü bir köşe var. $U$ üçgen olmak üzere çiçek eşitsizliğini yazın.
2. Beş köşeli bir döngünün her ayrıtının ağırlığı 1. Dualin tam sayılı bir optimal çözümünü bulun.
3. İki kopyalı ispatta $A = B$ alın. $A \cup B'$'nün köşe sayısı tek midir?
4. İki üçgen bir köşeyi paylaşıyor. 1 ağırlıkları için tam sayılı bir optimal dual çözüm ve $A$ kümesini bulun.
:::
