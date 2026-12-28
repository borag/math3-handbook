---
title: Dik açılı Artin grupları
source: content/G17-geometric-group-theory/11-cube-complexes/04-spcc-raag.md
source_hash: "c46803e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $\Gamma$, köşe kümesi $V$ olan, ilmeksiz ve çift ayrıtsız sonlu bir çizgedir.

::: definition def:spcc-raag (Dik açılı Artin grubu)
$\Gamma$'nın **dik açılı Artin grubu** (right-angled Artin group) şudur:
$$ A_\Gamma = \langle V \mid [u, v] \text{ her ayrıt için: } uv \text{, çizge: } \Gamma \rangle . $$
:::

Demek ki birbirine bağlı köşeler değişmelidir. Coxeter gruplarının diyagramlarında kabul başkadır: orada iki üreteç, birbirine bağlı *değilse* değişmelidir.

::: example ex:spcc-raags (Dört çizge)
1. Bütün köşeler birbirine bağlıysa $n = |V|$ olmak üzere $A_\Gamma = \mathbb{Z}^n$ olur. Hiç ayrıt yoksa $A_\Gamma$, $F_n$ serbest grubudur.
2. $\Gamma$, köşeleri bu sırayla $a, b, c, d$ olan bir kare olsun. O zaman $a$ ile $c$ bir serbest grup üretir, $b$ ile $d$ de öyle; ayrıca $a, c$ elemanlarının her biri $b, d$ elemanlarının her biriyle değişmelidir. Bağıntılar bir çarpımın bağıntılarıdır, dolayısıyla $A_\Gamma = F_2 \times F_2$ olur.
3. $\Gamma$, aralarında ayrıt bulunmayan $\Gamma_1$, $\Gamma_2$ çizgelerinin birleşimiyse $A_\Gamma = A_{\Gamma_1} * A_{\Gamma_2}$ olur.
4. Kısım 11.1'deki $A$ grubu, dört köşeli yol için $A_\Gamma$'dır.
:::

## İndirgenmiş kelimeler

Bir *harf*, $v \in V$ olmak üzere $v$ ya da $v^{-1}$'dir. İki harfin köşeleri birbirine bağlıysa bu harflere *bağlı* denir; demek ki $v$, $v^{-1}$'e de kendisine de bağlı değildir. Bir *takas*, bir kelimenin birbirine bağlı olan iki komşu harfinin yerlerini değiştirir. Takaslar $w$'den $w'$'ye götürüyorsa $w \sim w'$ yazarız. Hiçbir takas dizisi, $y$ bir harf olmak üzere $y\,y^{-1}$ komşularını içeren bir kelimeye götürmüyorsa kelimeye *indirgenmiş* denir.

::: lemma lem:spcc-cancel (Bir sadeleşme nereden gelir)
Bir $w$ kelimesi ancak ve ancak $p, u, q$ kelimeleri ve $u$'nun her harfine bağlı olan bir $y$ harfi ile $w = p\,y\,u\,y^{-1}q$ ise indirgenmiş değildir.
:::

::: proof
$w$ bu biçimdeyse $y^{-1}$'i takaslarla $u$'nun içinden sola taşıyın. Şimdi takaslar $w$'den, $y\,y^{-1}$ komşularını içeren bir kelimeye götürsün. Bu iki harfi $w$'ye kadar geriye doğru izleriz. Bir takas, köşesi aynı olan iki harfin yerlerini hiçbir zaman değiştirmez, dolayısıyla $w$'de $y$, $y^{-1}$'den önce gelir. $w$'de bunların arasında bulunan bir harf bu yerden ayrılmıştır; demek ki $y$ ile ya da $y^{-1}$ ile takas edilmiştir ve $y$'ye bağlıdır.
:::

::: theorem thm:spcc-normal-form (Normal biçim)
1. Her kelime, takaslarla ve $y\,y^{-1}$ komşularının sadeleştirilmesiyle indirgenmiş bir kelimeye dönüştürülebilir.
2. İki indirgenmiş kelime, ancak ve ancak takaslar birinden öbürüne götürüyorsa $A_\Gamma$'nın aynı elemanını verir.
3. $g$'nin indirgenmiş kelimeleri, $g$'nin en kısa kelimeleridir. Özel olarak, boş olmayan indirgenmiş bir kelime $1$ değildir.
:::

Demek ki harflerin sabit bir sıralaması için her $g$'nin bir *normal biçimi* vardır: indirgenmiş kelimelerinin sözlük sırasında ilk olanı.

::: proof
1\. Bir kelime indirgenmiş değilse takaslar, sadeleşen komşulara götürür. Kelime kısalır, dolayısıyla bu süreç sona erer.

2\. Takaslar elemanı değiştirmez. Karşıtı için $R$, indirgenmiş kelimelerin $\sim$ altındaki $[w]$ sınıflarının kümesi olsun. $A_\Gamma$'nın $R$ üzerinde etki etmesini sağlarız. Bir $u$ kelimesi için $w \sim xu$ ise $w$, $x$ harfi *ile başlar* deriz.

*Bir harfi silmek.* $v \in V$ olsun. Bir takasta köşesi $v$ olan harfler sıralarını korur. Demek ki $w \sim w'$ ise ve her iki kelimeden köşesi $v$ olan ilk harfi silersek sonuçlar yine denktir. Özel olarak $xu \sim xu'$ olması $u \sim u'$ olmasını gerektirir.

*Bir $x$ harfinin etkisi.* $w$ indirgenmiş olsun. $w \sim x^{-1}u$ ise $x \cdot [w] = [u]$ olsun. Gördüğümüz gibi bu, $u$'ya bağlı değildir ve $u$ indirgenmiştir. $w$, $x^{-1}$ ile başlamıyorsa $x \cdot [w] = [xw]$ olsun. $xw$'nin indirgenmiş olduğunu gösterelim. Aksi hâlde @lem:spcc-cancel içindeki gibi $xw = p\,y\,u\,y^{-1}q$ olur. $w$ indirgenmiş olduğu için $p$ kelimesi boştur. Demek ki $y = x$ ve $w = u\,x^{-1}q \sim x^{-1}u\,q$ olur, bu bir çelişkidir.

*Tersler.* $x^{-1} \cdot (x \cdot [w]) = [w]$ eşitliği geçerlidir. Birinci durumda $x^{-1}u$ indirgenmiş olduğu için $u$, $x$ ile başlamaz. Demek ki $x^{-1} \cdot [u] = [x^{-1}u] = [w]$ olur. İkinci durumda $x^{-1} \cdot [xw] = [w]$ olur. Demek ki $x$ birebir örten bir fonksiyon olarak, $x^{-1}$ de onun tersi olarak etki eder.

*Bağıntılar.* $x$ ve $y$ birbirine bağlı harfler olsun. $x \cdot (y \cdot [w]) = y \cdot (x \cdot [w])$ olduğunu gösterelim.

- $w$ ne $x^{-1}$ ile ne de $y^{-1}$ ile başlasın. $yw \sim x^{-1}u$ ise her ikisinden köşesi $y$'nin köşesi olan ilk harfi silin. Bu, $w$'nin $x^{-1}$ ile başladığını gösterir, bu bir çelişkidir. Demek ki $x \cdot (y \cdot [w]) = [xyw]$ olur. Aynı şekilde öbür taraf $[yxw]$'dir ve bunlar eşittir.
- $w \sim x^{-1}u$ olsun ve $w$, $y^{-1}$ ile başlamasın. O zaman $x^{-1}y^{-1} \sim y^{-1}x^{-1}$ olduğu için $u$, $y^{-1}$ ile başlamaz. Demek ki $y \cdot (x \cdot [w]) = [yu]$ olur. Öbür yandan $yw \sim yx^{-1}u \sim x^{-1}yu$ olur, dolayısıyla $x \cdot (y \cdot [w]) = [yu]$ olur. $x$ ile $y$'nin yer değiştirdiği durum da aynıdır.
- $w \sim x^{-1}u \sim y^{-1}u'$ olsun. Son iki kelimeden köşesi $y$'nin köşesi olan ilk harfi silin. Bu, bir $u_0$ kelimesi için $u' \sim x^{-1}u_0$ verir. Demek ki $y \cdot [w] = [x^{-1}u_0]$ ve $x \cdot (y \cdot [w]) = [u_0]$ olur. Ayrıca $x^{-1}u \sim y^{-1}x^{-1}u_0 \sim x^{-1}y^{-1}u_0$ olur, dolayısıyla $u \sim y^{-1}u_0$ olur. Buradan $y \cdot (x \cdot [w]) = [u_0]$ elde edilir.

@thm:pres-dyck gereğince $A_\Gamma$ grubu $R$ üzerinde etki eder. $w = x_1 \cdots x_k$ indirgenmiş olsun. Hiçbir $x_{i+1} \cdots x_k$ son parçası $x_i^{-1}$ ile başlamaz, dolayısıyla $w$ elemanı boş kelimenin sınıfını $[w]$'ye gönderir. İki indirgenmiş kelime aynı elemanı veriyorsa sınıfları eşittir.

3\. Madde 1 gereğince $g$'nin her kelimesi, $g$'nin daha uzun olmayan indirgenmiş bir kelimesine götürür. Madde 2 gereğince $g$'nin bütün indirgenmiş kelimelerinin uzunluğu aynıdır. Boş kelime, kendi sınıfındaki yegâne kelimedir.
:::

::: corollary cor:spcc-subgroups (Alt gruplar ve burulma)
1. $\Delta$, $\Gamma$'nın dolu bir alt çizgesi olsun: bazı köşeler ve $\Gamma$'nın bunlar arasındaki bütün ayrıtları. $A_\Gamma$'nın $\Delta$'nın köşeleri tarafından üretilen alt grubu $A_\Delta$'dır.
2. $A_\Gamma$'nın $1$ dışında sonlu mertebeli elemanı yoktur.
:::

::: proof
1\. Köşelerin içerilmesi bir $A_\Delta \to A_\Gamma$ homomorfizması verir. $1$ olmayan bir elemanın indirgenmiş bir kelimesini alın. Bu kelimenin iki harfi ancak ve ancak $\Gamma$'da bağlıysa $\Delta$'da bağlıdır. Demek ki kelime $\Gamma$ için de indirgenmiştir ve görüntü $1$ değildir.

2\. $g \neq 1$ olsun. Eşlenik elemanların mertebesi aynıdır, dolayısıyla $g$, indirgenmiş kelimeleri kendi eşlenik sınıfında en kısa olan bir eleman olsun. $w$, $g$'nin indirgenmiş bir kelimesi olsun. Bütün $k \geq 1$ için $w^k$'nin indirgenmiş olduğunu gösterelim. O zaman $g^k \neq 1$ olur.

@lem:spcc-cancel içindeki gibi $w^k = p\,y\,u\,y^{-1}q$ olduğunu varsayalım. Bu iki harf $w$'nin aynı kopyasında değildir. Aralarında bütün bir kopya bulunuyorsa $u$, $y$ harfini içerir, ama $y$ kendisine bağlı değildir. Demek ki komşu kopyalardadırlar: $y$, $w$'nin $m$ numaralı yerinde, $y^{-1}$ ise $n$ numaralı yerindedir. $n > m$ ise $u$, ikinci kopyanın $m$ numaralı yerini, yani yine bir $y$ harfini içerir. Demek ki $n < m$ olur ve $s$ ile $t$'nin bütün harfleri $y$'ye bağlı olmak üzere $w = t\,y^{-1}r\,y\,s$ olur. O zaman $w \sim y^{-1}\,t\,r\,s\,y$ olur. Demek ki $g$, daha kısa bir kelimesi olan $t\,r\,s$ elemanına eşleniktir. Bu bir çelişkidir.
:::

## Salvetti kompleksi

$(\mathbb{R}/\mathbb{Z})^V$, $\Gamma$'nın her köşesi için bir çemberi olan simit olsun. Bu, bir $o$ köşesi ve her $\sigma \subseteq V$ alt kümesi için bir küpü olan bir küp kompleksidir: açık küpün noktalarının koordinatları $v \in \sigma$ için $(0, 1)$ aralığındadır, öbürleri için $0$'dır. $\Gamma$'nın bir *kliği*, herhangi ikisi birbirine bağlı olan köşelerden oluşan bir kümedir. Boş küme ve tek köşeler kliktir.

::: definition def:spcc-salvetti (Salvetti kompleksi)
$S_\Gamma$ **Salvetti kompleksi** (Salvetti complex), $(\mathbb{R}/\mathbb{Z})^V$'nin $\Gamma$'nın kliklerine karşılık gelen küplerinin birleşimidir.
:::

Bu kompleksin her $v \in V$ için bir $v$ ilmeği, $\Gamma$'nın her ayrıtı için bir karesi ve her üçgeni için bir $3$-küpü vardır. $c_k$, $k$ köşeli kliklerin sayısı ise Euler karakteristiği $\chi(S_\Gamma) = \sum_k (-1)^kc_k$ olur. Dört köşeli yol için bu $1 - 4 + 3 = 0$'dır ve @fig:spcc-salvetti köşenin linkini gösterir.

::: proposition prop:spcc-salvetti (Salvetti kompleksinin özellikleri)
1. $\pi_1(S_\Gamma) = A_\Gamma$ olur ve $v$ ilmeği $v$ üretecini verir.
2. $S_\Gamma$ pozitif olmayan eğriliklidir. Evrensel örtüsü $X_\Gamma$ büzülebilir bir CAT(0) uzayıdır ve $A_\Gamma$ onun üzerinde geometrik olarak etki eder.
3. $A_\Gamma$'nın bir $\mathbb{Z}^m$ alt grubu ancak ve ancak $\Gamma$'nın $m$ köşeli bir kliği varsa vardır.
:::

::: figure fig:spcc-salvetti {fig=g17-spcc-salvetti width=0.8}
Köşeleri $a, b, c, d$ olan yol için $S_\Gamma$'nın köşesinin linki. $\Gamma$'nın her köşesi için iki köşesi ve $\Gamma$'nın her ayrıtı için dört ayrıtı, yani $8$ köşesi ve $12$ ayrıtı vardır. $\Gamma$'nın her ayrıtı dört ayrıtlı bir ilmek verir ve hiç üçgen yoktur.
:::

::: proof
1\. Kareler, $uv$ ayrıtları için $[u, v]$ kelimeleri boyunca yapıştırılır. Boyutu en az $3$ olan hücreler grubu değiştirmediği için (@thm:cw-two-skeleton) iddia @prop:cw-presentation ile aynıdır.

2\. $o$'dan başlayan yönlü ayrıtlar, $v \in V$ için $v^+$ ($v$ ilmeği) ve $v^-$ (bunun tersi) ayrıtlarıdır. $\sigma$'nın küpünün bir köşesi, her $v \in \sigma$ için bir $\varepsilon_v$ işaretinin seçimidir. Bu, köşeleri $v^{\varepsilon_v}$, $v \in \sigma$ olan simpleksi verir. Demek ki bir simpleksin köşeleri farklıdır ve $\sigma$'yı ve işaretleri belirler. Link bir simpleksel komplekstir. İki $u^\varepsilon$ ve $v^\delta$ köşesi ancak ve ancak $u$ ile $v$ $\Gamma$'da birbirine bağlıysa bağlıdır. Bu yüzden herhangi ikisi birbirine bağlı olan köşelerden oluşan bir kümede $\Gamma$'nın her köşesi için en çok bir işaret bulunur ve $\Gamma$'nın bu köşeleri bir klik oluşturur. Demek ki bu küme bir simpleksin köşelerinin kümesidir ve link bir bayrak kompleksidir. Şimdi @cor:spcc-cover sonucunu kullanın. $S_\Gamma$ uzayı kompakttır, dolayısıyla etki @cor:qiso-universal-cover gereğince geometriktir.

3\. $m$ köşeli bir $\Delta$ kliği, @cor:spcc-subgroups gereğince $A_\Delta = \mathbb{Z}^m$ verir. Tersine $\mathbb{Z}^m \leq A_\Gamma$ olsun. @prop:catz-geometric gereğince elemanları yarı basittir. Demek ki @thm:catz-flat-torus gereğince $E^m$'nin $X_\Gamma$ içine bir izometrik gömmesi vardır. $F$ bunun görüntüsü olsun. İçi $F$ ile kesişen küpler arasında $C$, en büyük $k$ boyutuna sahip olsun ve $z \in F$, $C$'nin içinde bir nokta olsun. $z$ yakınında $X_\Gamma$ uzayı, $C$'nin ve $C$'yi yüz olarak bulunduran küplerin içlerindeki noktalardan oluşur. Bu sonuncular $F$ ile kesişmez. Demek ki $F$'nin $z$ çevresindeki küçük bir yuvarı $C$'nin içindedir ve bu, $E^m$'nin $E^k$ içine izometrik olarak gömülmüş bir yuvarıdır. Buradan $m \leq k$ elde edilir. $C$ küpü $k$ köşeli bir kliğe karşılık gelir ve bu köşelerin $m$ tanesi bir klik oluşturur.
:::

$X_\Gamma$'nın ayrıtları ve kareleri, sunumun Cayley kompleksini oluşturur (@thm:wmet-cayley-complex). Bunun içindeki bir ayrıt yolu bir kelimedir ve @thm:spcc-normal-form gereğince bu yol ancak ve ancak kelime indirgenmişse olabildiğince kısadır. @lem:spcc-cancel içindeki $y$ ve $y^{-1}$ ayrıtları aynı hiperdüzlemi keser, çünkü $u$'nun her harfi $y$'yi bir kare boyunca taşır. Bu, @thm:spcc-hyperplanes teoreminin ikinci maddesinin $X_\Gamma$ için bir yönüdür.

::: check chk:spcc-raag
1. $a, b, c, d$ yolunun grubunda $a\,c\,a^{-1}$, $b\,a\,c\,b^{-1}$, $a\,d\,b\,a^{-1}$ kelimelerinden hangileri indirgenmiştir?
2. $\Gamma$, bir üçgen ile bu üçgenin bir köşesine bağlı bir köşeden daha oluşsun. $\chi(S_\Gamma)$'yı ve $\mathbb{Z}^m \leq A_\Gamma$ olan en büyük $m$'yi verin.
:::
