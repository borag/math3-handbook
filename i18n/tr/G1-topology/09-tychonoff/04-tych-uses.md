---
title: Kullanımlar
source: content/G1-topology/09-tychonoff/04-tych-uses.md
source_hash: "8091d5d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tychonoff teoremi, sonlu problemlerden oluşan bir ailenin yerine tek bir kompakt uzay koyar. Bir problemin her sonlu parçasının bir çözümü varsa, çözümlerin kapalı kümeleri sonlu kesişim özelliğine sahiptir ve kompaktlık hepsinde bulunan bir nokta verir. Bu kısım yöntemin üç örneğini verir.

## Cantor küpleri ve Hilbert küpü

::: definition def:tych-cantor-cube (Cantor küpü)
Bir $J$ kümesi için, her $j \in J$ için bir kopya olmak üzere ayrık $\{ 0, 1 \}$ uzayının kopyalarının çarpımı olan $\{ 0, 1 \}^J$ uzayına **Cantor küpü** (Cantor cube) denir.
:::

::: lean def:tych-cantor-cube
:::

$\{ 0, 1 \}^J$ içindeki bir nokta bir $J \to \{ 0, 1 \}$ fonksiyonudur, yani $J$'nin bir alt kümesinin gösterge fonksiyonudur. Bir temel açık küme, $J$'nin sonlu sayıda noktasındaki değerleri sabitler.

::: theorem thm:tych-cantor-cube (Cantor küpleri)
Her Cantor küpü kompakt bir Hausdorff uzayıdır. $\{ 0, 1 \}^{\mathbb{N}}$ küpü, $h(a) = \sum_{k \ge 0} 2 a_k 3^{-(k + 1)}$ dönüşümüyle Cantor kümesi $C$'ye homeomorftur.
:::

::: lean thm:tych-cantor-cube
:::

İlk ifade @thm:tych-tychonoff ve @prop:tych-hausdorff-product sonuçlarından çıkar. İkincisi için: @prop:cpt-cantor-digits gereğince $h$, $C$ üzerine birebir örten bir dönüşümdür. $h$ süreklidir, çünkü $a$'nın ilk $n$ koordinatı $h(a)$ değerini $3^{-n}$ hata payıyla belirler. Kompakt bir uzaydan bir Hausdorff uzayı üzerine giden sürekli birebir örten bir dönüşüm homeomorfizmadır (@thm:tcpt-homeomorphism). Ayrıntıları @exr:tych-cantor-set alıştırması istiyor, dönüşümü de @fig:tych-cantor-cube içindeki resim gösteriyor.

::: figure fig:tych-cantor-cube {fig=g1-tych-cantor-cube width=0.9}
0 ve 1 rakamlarıyla yazılan kelimelerin ikili ağacı ve Cantor kümesinin dördüncü adımındaki aralıklar. Renkli $0, 1, 1, 0$ yolu renkli aralığa varır. $\{ 0, 1 \}^{\mathbb{N}}$ içinde ilk dört koordinatı sabitleyen bir temel açık küme, $C$'nin uzunluğu $3^{-4}$ olan bir aralıktaki parçasına gider.
:::

Aynı yöntem $[0, 1]^{\mathbb{N}}$ küpü için de işler. Bu küp @thm:tych-tychonoff gereğince kompakttır. @def:cpt-hilbert-cube içindeki Hilbert küpü $H$, $n \ge 1$ için $0 \le x_n \le 1/n$ olan $x \in \ell^2$ noktalarının kümesidir. $[0, 1]^{\{ 1, 2, \dots \}}$ uzayından $H$ üzerine giden $t \mapsto (t_n / n)_{n \ge 1}$ dönüşümü birebir örtendir. Süreklidir: $\varepsilon > 0$ verildiğinde $\sum_{n > N} n^{-2} < \varepsilon^2 / 2$ olacak şekilde $N$ seçin. O zaman iki görüntünün ilk $N$ koordinatı $\varepsilon / \sqrt{2N}$'den az farklıysa görüntülerin uzaklığı $\varepsilon$'dan küçüktür. @thm:tcpt-homeomorphism gereğince bu bir homeomorfizmadır. Böylece $[0, 1]^{\mathbb{N}}$ üzerindeki çarpım topolojisi bir metrikten gelir ve $H$'nin N3'teki kompaktlığı Tychonoff teoreminin bir özel durumudur. Hangi uzayların topolojisinin bir metrikten geldiğini Bölüm 10 soruyor.

## Sonsuz çizgelerin boyamaları

Bir $G$ çizgesinin bir $V$ köşe kümesi ve bir ayrıt kümesi vardır; her ayrıt, farklı iki köşeden oluşan bir çifttir. $G$'nin bir $k$-boyaması, her $uv$ ayrıtı için $c(u) \ne c(v)$ olan bir $c \colon V \to \{ 1, \dots, k \}$ dönüşümüdür. Bir $F$ köşe kümesi için $F$ üzerindeki alt çizgenin ayrıtları, $G$'nin iki ucu da $F$ içinde olan ayrıtlarıdır. 1951'de N. G. de Bruijn ve P. Erdős, sonsuz çizgelerin yeni bir engel getirmediğini ispatladı [@debruijn1951].

::: theorem thm:tych-de-bruijn-erdos (de Bruijn ve Erdős teoremi)
$G$ bir çizge ve $k \ge 1$ olsun. Her sonlu köşe kümesi üzerindeki alt çizgenin bir $k$-boyaması varsa, $G$'nin bir $k$-boyaması vardır.
:::

::: proof
$\{ 1, \dots, k \}$ kümesine ayrık topolojiyi verin. Tüm $V \to \{ 1, \dots, k \}$ dönüşümlerinin $X = \{ 1, \dots, k \}^V$ uzayı @thm:tych-tychonoff gereğince kompakttır. Sonlu bir $F$ köşe kümesi için $C_F$, $F$ üzerindeki kısıtlaması $F$ üzerindeki alt çizgenin bir boyaması olan dönüşümlerin kümesi olsun. $c \in C_F$ olup olmadığı yalnızca $v \in F$ olan sonlu sayıdaki $c(v)$ değerine bağlıdır. Bu yüzden $C_F$ temel açık kümelerin bir birleşimidir ve tümleyeni de öyledir: $C_F$ kapalıdır. Boş değildir, çünkü $F$ üzerindeki alt çizgenin bir boyaması, $F$ dışında herhangi değerler verilerek $V$'ye genişletilebilir. Sonlu $F_1, \dots, F_n$ kümeleri için $C_{F_1 \cup \dots \cup F_n} \subseteq C_{F_1} \cap \dots \cap C_{F_n}$ olur, dolayısıyla $C_F$ kümeleri sonlu kesişim özelliğine sahiptir. @thm:tcpt-fip gereğince bir $c$ hepsinin içindedir. Her $uv$ ayrıtı için $c \in C_{\{ u, v \}}$ olması $c(u) \ne c(v)$ verir. Yani $c$, $G$'nin bir $k$-boyamasıdır.
:::

::: lean thm:tych-de-bruijn-erdos
:::

@fig:tych-colouring içindeki resim, teoremin uygulandığı bir çizgeyi gösteriyor. Boyaması elle kolayca bulunur, ama sayılamaz çoklukta köşesi olan bir çizge için adım adım bir yöntem yoktur ve işi kompaktlık yapar.

::: figure fig:tych-colouring {fig=g1-tych-colouring width=0.95}
Sonsuz bir üçgen şeridi. Sonlu alt çizgelerinin 3-boyamaları vardır, bu yüzden teoreme göre bütün şeridin de bir 3-boyaması vardır. Renkler renkli dolu bir nokta, siyah bir nokta ve içi boş bir nokta olarak çizilmiştir. Kesikli kutu, sonlu bir $F$ köşe kümesini işaretler. Şeridin boyaması $C_F$ kapalı kümesinin içindedir.
:::

Kompakt uzayların çarpımları aynı türden başka sonuçlar da verir. Fonksiyonel analizde Cilt N7, Banach-Alaoglu teoremini ispatlar: normlu bir uzayın dual uzayındaki kapalı birim yuvar, zayıf-$*$ topolojisi için kompakttır. İspatı, yuvarı uzayın her vektörü için bir tane olmak üzere kompakt aralıkların bir çarpımının kapalı bir alt kümesi olarak yerleştirir.

## Mantığın kompaktlık teoremi {#sec:tych-link-f2 link=F2}

F2, [[propositional-compactness|kompaktlık teoremi]]ni ispatladı: bir $\Gamma$ [[propositional-formula|önerme formülleri]] kümesi [[finitely-satisfiable|sonlu sağlanabilir]] olduğunda [[satisfiable-formula|sağlanabilir]]dir. Bu kısmın yöntemi, herhangi büyüklükteki herhangi bir [[propositional-variable|önerme değişkenleri]] kümesi $P$ için bir ispat verir. Bir [[truth-assignment|doğruluk ataması]], $\{ 0, 1 \}^P$ Cantor küpünün bir noktasıdır. Bir $\varphi$ formülünün sonlu sayıda değişkeni vardır, bu yüzden bir atamanın $\varphi$'yi sağlayıp sağlamadığı yalnızca sonlu sayıda koordinata bağlıdır. Dolayısıyla $\varphi$'yi sağlayan atamaların $M(\varphi)$ kümesi hem açık hem kapalıdır. $\Gamma$ sonlu sağlanabilirse, $\varphi \in \Gamma$ olan $M(\varphi)$ kapalı kümeleri sonlu kesişim özelliğine sahiptir. Küp @thm:tych-cantor-cube gereğince kompakttır, bu yüzden bir atama hepsinin içindedir ve $\Gamma$'yı sağlar.

::: check chk:tych-uses
1. Gösterge fonksiyonu, $a_0 = 1$ ve $a_2 = 0$ değerlerini sabitleyen $\{ 0, 1 \}^{\mathbb{N}}$ temel açık kümesinde olan $\mathbb{N}$ alt kümelerinden iki tanesini verin.
2. @thm:tych-de-bruijn-erdos ispatında $C_F$ neden boş değildir?
3. Üç köşeli döngünün 2-boyaması yoktur. $k = 2$ için hangi $C_F$ kümesi boştur?
:::
