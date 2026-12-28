---
title: Serbest grupların alt grupları
source: content/A3-groups/11-free-groups/05-pres-nielsen-schreier.md
source_hash: "843387c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F_2$ içinde çift uzunluklu kelimeler, indeksi 2 olan bir $H$ alt grubu oluşturur. Bu alt grup, iki harfin $xy$ çarpımlarıyla üretilir ama bu çarpımlar $(ab)(b^{-1}a) = a^2$ gibi bağıntıları sağlar. $H$'nin üç eleman üzerinde serbest olduğunu ve bir serbest grubun sonlu indeksli her alt grubunun, rankı indeksle belirlenen serbest bir grup olduğunu gösteririz.

## Schreier çizgeleri

$H$, $F_k = F(S)$ grubunun bir alt grubu olsun. Burada $S = \{a_1, \dots, a_k\}$. $H$'nin Schreier çizgesinin her sağ yan küme $Hg$ için bir köşesi vardır ve her $x \in S$ için $Hg$'den $Hgx$'e giden, $x$ etiketli bir oku vardır. $H = \{1\}$ için bu, Cayley çizgesidir. Her köşede her etiketten tek bir ok başlar ve tek bir ok biter, çünkü $x$ ile sağdan çarpma yan kümelerin birebir örten bir dönüşümüdür.

Böylece bir $w$ kelimesi ve bir başlangıç köşesi bir yürüyüş belirler: $x \in S$ harfi için $x$ etiketli oku izleyin, $x^{-1}$ harfi için $x$ etiketli oku geriye doğru geçin. $w$'nin $H$'den başlayan yürüyüşü $Hw$'de biter ve ancak ve ancak $w \in H$ ise $H$'ye döner. Geri dönüş, bir ok boyunca atılan adımın ardından aynı ok boyunca geri atılan adımdır. $w$'nin yürüyüşünde ancak ve ancak $w$ içinde bir $x x^{-1}$ bulunuyorsa geri dönüş vardır. Bu nedenle bir yürüyüşten geri dönüş silmek, kelimesinin bir temel indirgemesidir ve geri dönüşsüz bir yürüyüş indirgenmiş bir kelime okur.

$H$'nin indeksi $n$ olduğunda çizgenin $n$ köşesi ve $nk$ oku vardır. Çizge bağlantılıdır, çünkü her $Hg$ yan kümesine $H$'den $g$'nin yürüyüşüyle ulaşılır. Bir kapsayan ağaç, yönleri yok sayınca $n$ köşenin hepsini döngüsüz birleştiren $n - 1$ oktan oluşan bir kümedir. Onu bulmak için okları teker teker alın ve yeni bir köşeye ulaşan her oku tutun. Her $v$ köşesi için $t_v$, ağaçta $H$'den $v$'ye giden yol boyunca okunan kelime olsun. Ağaçta döngü yoktur, bu yüzden bu yolda geri dönüş yoktur ve $t_H = 1$.

## İndeksi 3 olan bir örnek

$F_2$, $1, 2, 3$ noktaları üzerinde sağdan etki etsin. Burada $a$, 1 ile 2'nin, $b$ ise 2 ile 3'ün yerini değiştirir ve bir kelime soldan sağa harf harf etki eder. $H$, 1'in sabitleyeni olsun. 1'in yörüngesi üç noktalıdır, bu yüzden yörünge-sabitleyen teoremine (@thm:act-orbit-stabilizer) göre $[F_2 : H] = 3$ olur. Yan kümeler $H$, $Ha$ ve $Hab$'dir, çünkü $a$, 1'i 2'ye; $ab$ ise 1'i 3'e götürür. @fig:pres-schreier-graph, Schreier çizgesini $H \xrightarrow{a} Ha \xrightarrow{b} Hab$ ağacıyla çizer. Böylece $t_H = 1$, $t_{Ha} = a$ ve $t_{Hab} = ab$ olur.

::: figure fig:pres-schreier-graph {fig=a3-pres-schreier-graph width=0.85}
$a = (1\ 2)$ ve $b = (2\ 3)$ için 1 noktasının sabitleyeni $H$'nin Schreier çizgesi. Düz oklar bir kapsayan ağaç oluşturur. Kesikli her ok ağacın dışındadır ve $H$'nin $t_v x t_{v'}^{-1}$ serbest üretecini taşır.
:::

Çizgenin $3 \cdot 2 = 6$ oku vardır, bunların 2'si ağaçtadır. Öbür 4 okun her biri, $v$'den $v'$'ye gidiyorsa ve etiketi $x$ ise, $t_v x t_{v'}^{-1}$ elemanını verir:
$$ a \cdot a \cdot 1 = a^2, \qquad 1 \cdot b \cdot 1 = b, \qquad ab \cdot b \cdot a^{-1} = a b^2 a^{-1}, \qquad ab \cdot a \cdot (ab)^{-1} = a b a b^{-1} a^{-1} . $$
Bunların her biri 1 noktasını sabit tutar, bu yüzden $H$ içindedir. Sonraki sonuç, $H$'nin bu dört eleman üzerinde serbest olduğunu gösterir.

## Nielsen ve Schreier teoremi

@thm:pres-universal içindeki, her sembolü elemanına götüren $F(B) \to H$ homomorfizması bir izomorfizma ise, bir grubun $H$ alt grubuna $B \subseteq H$ tabanıyla serbest denir. Yani $B$, $H$'yi üretir ve $B$'nin sembolleriyle yazılmış boş olmayan hiçbir indirgenmiş kelime $1$ vermez.

::: theorem thm:pres-nielsen-schreier (Nielsen-Schreier teoremi)
Bir serbest grubun her alt grubu serbesttir.
:::

::: lean thm:pres-nielsen-schreier
:::

Schreier, teoremi bu genellikte ispatladı [@schreier1927]. Nielsen ise bunu daha önce sonlu üreteçli alt gruplar için ispatlamıştı. Biz bunu $F_k$ içindeki sonlu indeksli alt gruplar için, açık bir tabanla ispatlarız.

::: proposition prop:pres-schreier-index (Schreier indeks formülü)
$H$, $F_k$ içinde indeksi $n$ olan bir alt grup olsun. $H$'nin Schreier çizgesinin bir kapsayan ağacını seçin. Ağacın dışında kalan ve $v$'den $v'$'ye giden, $x$ etiketli her $e$ oku için $\gamma_e = t_v x t_{v'}^{-1}$ yazın. O zaman $H$, tabanı $\gamma_e$'ler olan serbest bir gruptur. Özellikle $H$, şu rankta serbesttir:
$$ n(k - 1) + 1 . $$ {#eq:pres-schreier-rank}
:::

::: proof
Ağacın dışında $nk - (n - 1) = n(k - 1) + 1$ ok vardır.

*$\gamma_e$'ler $H$ içindedir.* $t_v$'nin $H$'den başlayan yürüyüşü $v$'de biter, $e$ oku $v'$'ye götürür ve $t_{v'}^{-1}$ yeniden $H$'ye götürür.

*$\gamma_e$'ler $H$'yi üretir.* $w = x_1 \cdots x_m \in H$ olsun ve $v_0 = H, v_1, \dots, v_m = H$ onun yürüyüşünün köşeleri olsun. $t_{v_0} = t_{v_m} = 1$ olduğu için şu eşitlik geçerlidir:
$$ w = (t_{v_0} x_1 t_{v_1}^{-1}) (t_{v_1} x_2 t_{v_2}^{-1}) \cdots (t_{v_{m-1}} x_m t_{v_m}^{-1}) . $$
Bu ifadede iç çarpanlar sadeleşir. $v_{i-1}$'den $v_i$'ye atılan adıma bakın. $x_i \in S$ ise adım, $v_{i-1}$'den $v_i$'ye giden bir $e$ oku boyunca ilerler. $x_i = s^{-1}$ ise adım, $v_i$'den $v_{i-1}$'e giden ve $s$ etiketli bir $e$ okunu geriye doğru geçer. $e$ ağacın dışındaysa çarpan, birinci durumda $\gamma_e$, ikinci durumda $\gamma_e^{-1}$ olur. $e$ ağacın içindeyse, $e$'nin bir ucuna giden ağaç yolu, öbür ucuna giden ağaç yolunun ardından $e$ gelmesiyle elde edilir, bu yüzden çarpan $1$ olur. Dolayısıyla $w$, $\gamma_e$'lerin ve terslerinin bir çarpımıdır.

*Bağıntı yok.* $\gamma_{e_1}^{\epsilon_1} \cdots \gamma_{e_m}^{\epsilon_m}$, sembollerle yazılmış boş olmayan indirgenmiş bir kelime olsun. Yani $m \geq 1$ olsun ve $e_{i+1} = e_i$ hiçbir zaman $\epsilon_{i+1} = -\epsilon_i$ ile birlikte gelmesin. Bu kelimenin $F_k$ içindeki değeri, $H$'den başlayan kapalı bir yürüyüşün kelimesidir. Yürüyüş $e_1, \dots, e_m$ oklarını sırayla, $\epsilon_i$ yönlerinde geçer ve iki geçiş arasında ağaç yollarını izleyerek $H$ üzerinden gider. İki geçiş arasındaki her parçadaki geri dönüşleri silin. Ağaçta geri dönüşsüz bir yürüyüş, uçları arasındaki yoldur. Bu yüzden her parça, $i$-inci geçişin bittiği yerden sonrakinin başladığı yere giden $P_i$ ağaç yolu olur. $P_0 e_1 P_1 \cdots e_m P_m$ yürüyüşünde geri dönüş yoktur: bir $P_i$ içinde yoktur, bir ağaç oku ile ağacın dışındaki bir ok arasında yoktur ve $P_i$ boş olduğunda $e_i$ ile $e_{i+1}$ arasında da kelimedeki koşul gereğince yoktur. Bu yürüyüşün kelimesi, $\gamma_{e_1}^{\epsilon_1} \cdots \gamma_{e_m}^{\epsilon_m}$ ifadesinin indirgenmiş biçimidir ve $m \geq 1$ geçişin harflerini içerir. Dolayısıyla çarpım $1$ değildir.
:::

İndeksi 3 olan örnek için @eq:pres-schreier-rank, $3(2 - 1) + 1 = 4$ verir. Bu, yukarıda bulunan dört üreteçtir. @fig:pres-rank-formula, rankı indekse karşı çizer.

::: figure fig:pres-rank-formula {fig=a3-pres-rank-formula width=0.65}
$F_k$ içinde indeksi $n$ olan bir alt grubun $n(k - 1) + 1$ rankı, $k = 2, 3, 4$ ve $n = 1, \dots, 6$ için. Her $k$ için noktalar, $n = 0$'da rank 1'den geçen bir doğru üzerindedir.
:::

Formülün şaşırtıcı bir sonucu vardır. $F_2$'nin indeksi $n$ olan bir alt grubu $n + 1$ rankında serbesttir, bu yüzden $F_2$, her $m \geq 2$ için $F_m$'nin bir kopyasını içerir. Bir alt grubun, bütün gruptan daha çok üretece ihtiyacı olabilir. $\mathbb{Z}^k$ için bu olamaz: alt gruplarının rankı en çok $k$'dir (@thm:fab-subgroup-free). $F_2$'nin komütatör alt grubu sonsuz indekslidir ve sonsuz rankta serbesttir (@exr:pres-commutator-infinite).

İspat, sonluluğu yalnızca okları saymak için kullanır. $F_k$ içindeki sonsuz indeksli bir alt grubun Schreier çizgesi sayılabilirdir ve $H$'den başlayan bir genişlik öncelikli arama yine de bir kapsayan ağaç bulur. Bu ağaçla aynı ispat, alt grubun serbest olduğunu gösterir. Topoloji rafı Schreier çizgesini bir çember buketinin örtü uzayı olarak ele alır ve bu, ikinci bir ispat verir.

::: check chk:pres-nielsen-schreier
1. $F_3$ içinde indeksi 5 olan bir alt grubun rankı kaçtır?
2. $F_2$'nin, rankı 4 olan serbest bir sonlu indeksli alt grubu olabilir mi? Rankı $10$ olan olabilir mi? Hangi ranklar ortaya çıkar?
3. @fig:pres-schreier-graph içinde, bunun yerine $H$'den $Ha$'ya giden $a$ okunu ve $Hab$'den $Ha$'ya giden $b$ okunu içeren ağacı seçin. Dört serbest üreteci bulun.
:::
