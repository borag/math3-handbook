---
title: Selmer grubu ve engeli
source: content/T4-elliptic-curves/05-two-descent/06-tdsc-selmer.md
source_hash: "23bd883d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@alg:tdsc-rank algoritmasının inişi iki sınırla biter: $f \leq r \leq s$. Alt sınır bulunan noktalardan, üst sınır ise her yerel testi geçen örtülerden gelir. Bu kısımda üst sınırın arkasındaki kümeyi ve iki sınır arasındaki boşluğu adlandırıyoruz.

## Selmer grubu

Bu kısım boyunca $E$, tam sayı kökleri olan @eq:tdsc-full-two eğrisidir. $S$ ise @sec:tdsc-candidates kısmındaki gibi $(e_1 - e_2)(e_1 - e_3)(e_2 - e_3)$ çarpımını bölen asalların kümesidir.

::: definition def:tdsc-selmer (2-Selmer grubu)
Örtüsü $C_{d_1, d_2}$ yerel çözülebilir olan, karesiz tam sayılardan oluşan $(d_1, d_2)$ ikililerinin kümesine **Selmer grubu** (Selmer group) denir ve $S^{(2)}(E/\mathbb{Q})$ ile gösterilir.
:::

Üç olgu $S^{(2)}(E/\mathbb{Q})$ kümesini hesaplanabilir kılar. Birincisi, bu bir gruptur. $\mathbb{Q}_p$ üzerinde uygulanan @prop:tdsc-covering-point gereğince, bir ikili ancak ve ancak $\delta$ dönüşümünün $E(\mathbb{R})$ üzerindeki ve her $E(\mathbb{Q}_p)$ üzerindeki görüntüsünde ise $S^{(2)}(E/\mathbb{Q})$ içindedir. Her görüntü bir gruptur, çünkü @thm:tdsc-descent-hom teoreminin ispatı $\mathbb{R}$ ve $\mathbb{Q}_p$ üzerinde de işler. İkincisi, sonludur, çünkü $\mathbb{Q}_p$ üzerinde uygulanan @thm:tdsc-image-finite gereğince ikilileri adaylar arasındadır. Üçüncüsü, @sec:tdsc-local kısmında anılan olgular gereğince yalnızca $S \cup \{2\}$ kümesindeki asallar için test gerekir. Böylece @alg:tdsc-grid algoritması $S^{(2)}(E/\mathbb{Q})$ kümesini kesin olarak hesaplar.

$|S^{(2)}(E/\mathbb{Q})| = 2^{s + 2}$ yazın. $s$ sayısına *Selmer rankı* denir; bu sayı @alg:tdsc-rank algoritmasının üst sınırıdır. $E_6$ için Selmer grubu @prop:tdsc-n6 içindeki sekiz ikiliden oluşur ve $s = 1$ olur.

## Tate-Shafarevich grubu

$C_{d_1, d_2}$ üzerindeki bir rasyonel nokta, $\mathbb{R}$ üzerinde ve her $\mathbb{Q}_p$ üzerinde de bir noktadır. Dolayısıyla $\delta(E(\mathbb{Q}))$ kümesi $S^{(2)}(E/\mathbb{Q})$ içinde yer alır. Bölüm grubu ise her testi geçen ama rasyonel noktası olmayan örtüleri ölçer.

::: definition def:tdsc-sha (Tate-Shafarevich grubunun 2-kısmı)
$S^{(2)}(E/\mathbb{Q})/\delta(E(\mathbb{Q}))$ bölüm grubu Ш$[2]$ ile gösterilir. Bu grup, $E$ eğrisinin Ш ile gösterilen **Tate-Shafarevich grubu**nun (Tate-Shafarevich group) 2-burulmasıdır.
:::

Ш grubunun tamamı, her eğri ve her $n$ için Galois kohomolojisiyle tanımlanır ve T16 bunu kurar. Bu bölüm yalnızca Ш$[2]$ grubuna ihtiyaç duyar. @eq:tdsc-full-two biçimindeki eğriler için yukarıdaki tanım genel tanımla uyuşur [@silverman2009, Bölüm X].

::: theorem thm:tdsc-selmer-sequence (Selmer dizisi)
$E$, tam sayı kökleri olan ve rankı $r$ olan @eq:tdsc-full-two eğrisi olsun. $\delta$ dönüşümü ve bölüm dönüşümü bir tam dizi verir:

$0 \to E(\mathbb{Q})/2E(\mathbb{Q}) \to S^{(2)}(E/\mathbb{Q}) \to$ Ш$[2]$ $\to 0$,

ve $|S^{(2)}(E/\mathbb{Q})|$, Ш$[2]$ grubunun mertebesinin $2^{r + 2}$ katıdır. $S^{(2)}(E/\mathbb{Q})$ içindeki bir ikili, ancak ve ancak örtüsü yerel çözülebilir ve rasyonel noktası yok ise Ш$[2]$ içinde aşikâr olmayan bir elemana gider.
:::

::: proof
$\delta$ dönüşümünün görüntüsü, yukarıda gösterildiği gibi $S^{(2)}(E/\mathbb{Q})$ içindedir. @thm:tdsc-descent-hom gereğince $\delta$ dönüşümünün çekirdeği $2E(\mathbb{Q})$ olur, dolayısıyla $\delta$, $E(\mathbb{Q})/2E(\mathbb{Q})$ üzerinde birebir bir dönüşüm doğurur. Ш$[2]$ üzerine bölüm dönüşümü örtendir ve çekirdeği @def:tdsc-sha gereğince $\delta(E(\mathbb{Q}))$ olur. Böylece dizi tamdır.

Sayım, $|S^{(2)}(E/\mathbb{Q})|$ değerinin $|E(\mathbb{Q})/2E(\mathbb{Q})|$ ile Ш$[2]$ mertebesinin çarpımı olduğunu gösterir ve @thm:tdsc-rank-formula gereğince $|E(\mathbb{Q})/2E(\mathbb{Q})| = 2^{r+2}$ olur. $S^{(2)}(E/\mathbb{Q})$ içindeki bir ikili, ancak ve ancak $\delta(E(\mathbb{Q}))$ içinde ise Ш$[2]$ grubunun birim elemanına gider. @prop:tdsc-covering-point gereğince bu, ancak ve ancak örtüsünün rasyonel noktası varsa olur.
:::

@fig:tdsc-selmer-sequence içindeki resim bu diziyi çizer. Ш$[2]$ grubunun aşikâr olmayan bir elemanı, Hasse ilkesini sağlamayan bir örtüdür. Legendre teoremine göre konikler bunu hiçbir zaman yapmaz; cinsi 1 olan eğriler ise yapabilir.

::: figure fig:tdsc-selmer-sequence {fig=t4-tdsc-selmer-sequence width=0.95}
Üç kutu olarak Selmer dizisi. Sol kutu, rasyonel noktaların karşılık geldiği ikililerden oluşan ve $E(\mathbb{Q})/2E(\mathbb{Q})$ kopyası olan $\delta(E(\mathbb{Q}))$ kümesini tutar. Orta kutu Selmer grubunu, yani her yerel testi geçen ikilileri tutar. Sağ kutu Ш$[2]$ grubunu, yani sol kutu modülünde, rasyonel noktası olmayan yerel çözülebilir örtüleri tutar. Her kutunun altında $E_{17}$ için büyüklüğü yazılıdır.
:::

## 50'ye kadar kongrüent sayılar

@alg:tdsc-rank programı, $n \leq 50$ olan 31 karesiz sayının her biri için $E_n$ üzerinde çalıştırılır. Bunlardan 11'inde, yani $n = 1$, 2, 3, 10, 11, 19, 26, 33, 35, 42 ve 43 için Selmer rankı 0'dır. Dolayısıyla bu eğrilerin rankı 0'dır ve bu $n$ sayıları kongrüent değildir.

Diğer 20 sayı için Selmer rankı 1'dir. Yalnızca $n = 17$, 34 ve 41 için 2'dir. Arama sınırı $B = 100$ ile program dördü dışında hepsi için yeterince nokta bulur, yani $f = s$ olur. Dört boşluk $n = 17$, 23, 37 ve 47 sayılarıdır ve iki türlüdür.

- $n = 23$, 37 ve 47 için noktalar vardır ama sınırın ötesindedir. $n = 23$ için $(1, 2)$ ikilisine $x = 42025/289$ noktası karşılık gelir ve $u = 205/17$ olur. $n = 37$ için $(-1, -1)$ ikilisine $x = -1764/21025$ noktası, $n = 47$ için $(1, 2)$ ikilisine $x = 16851025/261121$ noktası karşılık gelir.
- $n = 17$ için hiçbir arama başarılı olamaz. Bölüm 11, Tunnell teoremiyle 17'nin kongrüent olmadığını gösterir, dolayısıyla $E_{17}$ eğrisinin rankı 0'dır. Selmer grubunun 16 ikilisi vardır, bu yüzden Ш$[2]$ grubunun mertebesi 4'tür.

Yani $n = 17$ için $E_{17}$ eğrisinin rasyonel noktası olmayan on iki yerel çözülebilir örtüsü vardır. Lind 1940'ta, Reichardt ise 1942'de birbirinden bağımsız olarak, bu bozulmayı gösteren, cinsi 1 olan daha eski bir eğri buldular: $2w^2 = u^4 - 17v^4$ dördüncü derece eğrisi.

## Selmer kübiği

Selmer aynı bozulmayı gösteren bir düzlem kübiği verdi [@selmer1951].

::: proposition prop:tdsc-selmer-cubic (Selmer kübiği)
$\mathbb{P}^2$ içindeki $3x^3 + 4y^3 + 5z^3 = 0$ eğrisinin $\mathbb{R}$ üzerinde ve her $p$ asalı için $\mathbb{Q}_p$ üzerinde noktaları vardır, ama $\mathbb{Q}$ üzerinde noktası yoktur.
:::

Gerçek noktalar @fig:tdsc-selmer-cubic içinde kolayca görülür: her $x = c$ doğrusu eğriyi keser, çünkü $y$ cinsinden gerçek bir kübik denklemin kökü vardır. 60'ı bölmeyen $p$ asalları için, Bölüm 6 tarzında mod $p$ nokta sayımı ve Hensel yükseltmesi bir $p$-adik nokta verir. 2, 3 ve 5 doğrudan kontrollerle ele alınır. Rasyonel nokta olmadığının ispatı $x^3 + y^3 + 60z^3 = 0$ kübiği üzerinde bir inişle yapılır ve bu bölümün kapsamı dışındadır.

::: figure fig:tdsc-selmer-cubic {fig=t4-tdsc-selmer-cubic width=0.7}
$z = 1$ düzleminde Selmer kübiği $3x^3 + 4y^3 + 5 = 0$ eğrisinin gerçek noktaları. Eğri tek bir daldır, $3x^3 + 4y^3 = 0$ doğrusuna asimptottur ve hiçbir rasyonel noktadan geçmez.
:::

## Rank neden zordur

İniş rankı yukarıdan $s$ ile, arama ise aşağıdan $f$ ile sınırlar. $f = s$ olduğunda rank bilinir. $f < s$ olduğunda ya bir nokta eksiktir ya da Ш$[2]$ aşikâr değildir ve iniş hangisi olduğunu söyleyemez. 4 ya da 8 ile yapılan daha ince inişler Ш$[2]$ grubunu daha da ayırabilir, ama her biri yeni bir boşluk bırakabilir.

$\mathbb{Q}$ üzerindeki her eliptik eğrinin rankını hesaplayan bir algoritma bilinmemektedir. Ш her eğri için sonluysa (bu bir sanıdır), sırayla arama yapmak ve daha ileri inmek her zaman sona erer. OpenAI'ın 19 Aralık 2026 tarihli bir ön baskısı, bu grubun bir sayı cismi üzerindeki her eliptik eğri için sonlu olduğunu öne sürüyor [@openai2026dd]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Bölüm 12'deki Birch ve Swinnerton-Dyer sanısı, rankı ve Ш mertebesini $E$ eğrisinin $L$-fonksiyonundan öngörür.

::: check chk:tdsc-selmer
1. $|S^{(2)}(E/\mathbb{Q})| = 32$ ise ve bir arama $\delta(P)$ değeri $\delta(E(\mathbb{Q})_{\mathrm{tors}})$ dışında kalan bir $P$ noktası bulursa, olası ranklar nelerdir?
2. $\delta$ görüntüsü neden her zaman Selmer grubunun içinde kalır?
3. $3x^3 + 4y^3 + 5z^3 = 0$ eğrisinin $z = 1$ ve $x = 0$ ile bir gerçek noktası olduğunu kontrol edin.
:::
