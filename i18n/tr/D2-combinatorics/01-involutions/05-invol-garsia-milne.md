---
title: İnvolüsyon ilkesi
source: content/D2-combinatorics/01-involutions/05-invol-garsia-milne.md
source_hash: "bac392d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$ ve $B$ işaretli kümelerinin işaretli toplamları aynı olsun ve her birinin yalnızca pozitif sabit noktaları olan bir işaret değiştiren involüsyonu bulunsun. O zaman @thm:invol-signed-sum gereğince iki sabit nokta kümesinin büyüklüğü aynıdır. Ama ispat, bunlar arasında bir dönüşüm vermez. Garsia ve Milne böyle bir dönüşüm kurmanın yolunu buldu [@garsiamilne1981a]. Yöntemleri iki involüsyonu ve bütün kümeler arasındaki bir eşlemeyi alır, sabit noktalar arasında bir eşleme verir.

## İlke

::: theorem thm:invol-garsia-milne (İnvolüsyon ilkesi) {lean="none: the iteration of four maps and its termination is a long proof"}
$A$ ve $B$ sonlu işaretli kümeler olsun. $f: A \to B$, her $a$ için $\operatorname{sgn} f(a) = \operatorname{sgn} a$ koşulunu sağlayan bir eşleme olsun. $\alpha$ ve $\beta$ sırasıyla $A$ ve $B$ kümelerinin, bütün sabit noktaları pozitif olan işaret değiştiren involüsyonları olsun. $a \in \operatorname{Fix} \alpha$ için önce $f$ uygulayın, sonra sırayla $\beta$, $f^{-1}$, $\alpha$, $f$ dönüşümlerini uygulayın. Bu, bir $f$ adımından sonra $\operatorname{Fix} \beta$ içinden bir eleman ilk kez görünene kadar sürer. Bu süreç durur ve $a$'yı o elemana götüren $\Phi$ dönüşümü bir $\operatorname{Fix} \alpha \to \operatorname{Fix} \beta$ eşlemesidir.
:::

Bu yapıya **involüsyon ilkesi** (involution principle) denir. Sembollerle süreç $b_1 = f(a)$ değerini hesaplar, sonra $b_t \notin \operatorname{Fix} \beta$ olduğu sürece $b_{t+1} = f(\alpha(f^{-1}(\beta(b_t))))$ değerini hesaplar.

::: proof
Köşeleri $A$ ve $B$ kümelerinin elemanları olan bir $G$ çizgesi yapın. Bu kümeleri ayrık alın. Her $a \in A$ için $a$ ile $f(a)$ köşelerini bir $f$-ayrıtı ile birleştirin. $a \neq \alpha(a)$ ise $a$ ile $\alpha(a)$ köşelerini, $b \neq \beta(b)$ ise $b$ ile $\beta(b)$ köşelerini birleştirin. $f$ bir eşleme olduğu için her köşe tek bir $f$-ayrıtı üzerindedir. Köşe $\alpha$ ya da $\beta$ için sabit nokta değilse bir ayrıt daha üzerindedir. Böylece sabit noktaların derecesi 1, diğer bütün köşelerin derecesi 2 olur. Bu derecelere sahip sonlu bir çizge, ayrık döngülerin ve yolların birleşimidir. Yolların uç noktaları tam olarak sabit noktalardır.

$a \in \operatorname{Fix} \alpha$ köşesinden başlayın. Tek ayrıtı $f$-ayrıtıdır, bu yüzden yolu izleyen yürüyüş zorunludur: teoremin ifadesindeki gibi $f$, $\beta$, $f^{-1}$, $\alpha$, $f$ ayrıtlarını ve böyle devam eden ayrıtları kullanır. Çizge sonlu olduğundan yürüyüş yolun öbür ucuna, yani bir sabit noktaya ulaşır. Bu ucun $B$ içinde olduğunu gösterelim.

$f$-ayrıtları işareti korur, diğer ayrıtlar işareti değiştirir. Yürüyüş $A$ içinde pozitif bir elemandan başlar. $f$ ve $\beta$ adımlarından sonra $B$ içinde negatif bir elemandadır. $f^{-1}$ adımından sonra $A$ içinde negatif bir elemandadır. $\alpha$ adımından sonra $A$ içinde pozitif bir elemandadır. Yani yürüyüş $A$ içine yalnızca bir $f^{-1}$ adımıyla, negatif elemanlara gelir. $\alpha$ için bir sabit nokta pozitiftir, bu yüzden yürüyüş hiçbir zaman $A$ içinde bitmez. Yürüyüş, bir $f$ adımıyla ulaşılan bir $\beta$ sabit noktasında biter ve bu nokta $\Phi(a)$'dır.

Her yolun iki ucu vardır. Bu yüzden $\operatorname{Fix} \alpha$ içinde başlayan yollar $\operatorname{Fix} \beta$ içinde biter. Aynı akıl yürütme $B$ tarafından yapılırsa $\operatorname{Fix} \beta$ içinde başlayan her yolun $\operatorname{Fix} \alpha$ içinde bittiği görülür. Böylece yollar iki sabit nokta kümesini eşler ve $\Phi$ bir eşlemedir. Tersi aynı yolu geriye yürür.
:::

İspat ayrıca hiçbir adımın tekrar etmediğini gösterir: yürüyüş bir yolu izler, bu yüzden her elemanı en çok bir kez ziyaret eder. Bu yüzden adım sayısı en çok $\lvert A \rvert$ olur, ama yine de büyük olabilir.

## Bir örnek

Elle izleyebileceğiniz küçük bir durum alalım. $A$ ve $B$, ikisi de $[5]$ kümesinin en çok iki elemanlı alt kümelerinin kümesi olsun ve işaret $(-1)^{\lvert S \rvert}$ olsun. $A$ üzerinde $\alpha$, @prop:invol-alternating-binomial içindeki gibi 5'i ekleyip çıkarsın. $B$ üzerinde $\beta$ aynı biçimde 1'i ekleyip çıkarsın. $\alpha$'nın sabit noktaları $\{1, 2, 3, 4\}$ kümesinin altı tane 2 elemanlı alt kümesidir. $\beta$'nın sabit noktaları $\{2, 3, 4, 5\}$ kümesinin altı tane 2 elemanlı alt kümesidir. $f$ her elemana 5 modülünde 2 eklesin; değerler $1, \dots, 5$ olarak alınsın. $f$ eleman sayısını korur, bu yüzden işareti de korur.

$\{3, 4\} \in \operatorname{Fix} \alpha$ ile başlayın. $f$ bunu $\{5, 1\}$ yapar. Bu küme 1'i içerir, bu yüzden $\beta$ için sabit değildir. Süreç şöyle sürer:
$$ \{3, 4\} \xrightarrow{\;f\;} \{1, 5\} \xrightarrow{\;\beta\;} \{5\} \xrightarrow{\;f^{-1}\;} \{3\} \xrightarrow{\;\alpha\;} \{3, 5\} \xrightarrow{\;f\;} \{2, 5\} . $$
$\{2, 5\}$ kümesinin iki elemanı vardır ve 1'i içermez, bu yüzden $\beta$ için sabittir ve $\Phi(\{3, 4\}) = \{2, 5\}$ olur. @fig:invol-garsia-milne içindeki resim bu zinciri gösterir.

::: figure fig:invol-garsia-milne {fig=d2-invol-garsia-milne width=0.8}
$\{3, 4\}$ kümesinden başlayan involüsyon ilkesi zinciri; $A$ kümesinin elemanları üst satırda, $B$ kümesininkiler alt satırdadır. $f$ ve $f^{-1}$ adımları satırlar arasında geçiş yapar, involüsyonlar satırlar boyunca ilerler. Daire içine alınan başlangıç ve bitiş, $\alpha$ ve $\beta$ için sabit noktalardır.
:::

$\alpha$'nın altı sabit noktasından üçü için $f(a)$ zaten $\beta$ için sabittir ve $\Phi(a) = f(a)$ olur. Diğer üçü için zincir, $\{3, 4\}$ örneğindeki gibi bir tur daha uzar. @exr:invol-gm-table alıştırması tablonun tamamını ister.

## İlkenin kullanıldığı yerler

Örnek, doğrudan bir eşlemenin kolayca görülebileceği kadar küçüktür. İlke, iki işaretli toplam üreteç fonksiyon özdeşliklerinden geldiğinde ve sabit nokta kümeleri aralarında görünür bir dönüşüm bulunmayan bölüntü aileleri olduğunda önem kazanır. Garsia ve Milne ilkeyi, Bölüm 5'te verilen Rogers-Ramanujan özdeşliklerinin ilk eşleme yoluyla ispatını bulmak için kurdu [@garsiamilne1981]. Eşlemeleri uzundur ama her adım açıktır, bu yüzden bir program onu çalıştırabilir.

İlke, işaret değiştiren involüsyonlarla yapılan bir ispatın her zaman bir eşleme içerdiğini gösterir. İki işaretli toplam eşlemeler ve involüsyonlar sayesinde eşitse, sabit noktalar arasında bir eşleme vardır ve hesaplanabilir. Bu, involüsyonları cebire tercih etmek için güçlü bir nedendir: cebir sayıların eşitliğini ispatlar, involüsyonlar ise aynı eşitliği dönüşümlerle ispatlar.

::: check chk:invol-garsia-milne
1. Örnekte $\Phi(\{1, 2\})$ ve $\Phi(\{2, 4\})$ değerlerini hesaplayın.
2. İspatta yürüyüş neden başlangıcından başka bir $\alpha$ sabit noktasında bitemez?
:::
