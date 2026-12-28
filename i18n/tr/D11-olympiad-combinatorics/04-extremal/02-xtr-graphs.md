---
title: Çizgelerde ekstremal nesneler
source: content/D11-olympiad-combinatorics/04-extremal/02-xtr-graphs.md
source_hash: "68236b18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir çizgenin sonlu sayıda yolu, sonlu sayıda döngüsü ve sonlu sayıda köşesi vardır. Bu yüzden en uzun bir yol vardır, derecesi en büyük bir köşe vardır, derecesi en küçük bir köşe de vardır. Ekstremal ilkenin 2. adımı sonlu bir çizgede kendiliğinden sağlanır ve iş 1. ve 3. adımlardadır. Bu kısımda her çizge, D1 Bölüm 9'daki gibi sonlu bir basit çizgedir ve $\delta(G)$, $G$'nin bir köşesinin en küçük derecesidir.

## En uzun bir yol

$P = v_0 v_1 \dots v_m$, bir $G$ çizgesindeki en uzun bir [[graph-path|yol]] olsun. İlk köşesi $v_0$, seçimden gelen bir özelliğe sahiptir.

::: lemma lem:xtr-end (En uzun bir yolun ucu)
$v_0$'ın her komşusu $P$ yolunun üzerindedir.
:::

::: proof
$w$, $v_0$'ın $P$ üzerinde olmayan bir komşusu olsun. O zaman $w v_0 v_1 \dots v_m$, $m + 1$ ayrıtlı ve $P$'den daha uzun bir yoldur. Bu, $P$'nin seçimiyle çelişir.
:::

::: lean lem:xtr-end
:::

Lemma, derecelerle ilgili bir koşulu uzun bir yola ya da uzun bir [[graph-cycle|döngüye]] dönüştürür. Her köşenin derecesi en az $d$ ise $v_0$'ın en az $d$ komşusu vardır ve hepsi $v_1, \dots, v_m$ arasındadır. Yani $m \ge d$ olur ve $G$'nin en az $d$ ayrıtlı bir yolu vardır. Komşular ayrıca döngüleri de kapatır, @fig:xtr-longest-path bunu gösteriyor.

::: figure fig:xtr-longest-path {fig=d11-xtr-longest-path}
Her köşesinin derecesi en az 3 olan yedi köşeli bir çizge, en uzun yolu $v_0 v_1 \dots v_6$ boyunca çizilmiştir. $v_0$'ın komşuları $v_1$, $v_2$ ve $v_4$'tür ve hepsi yolun üzerindedir. Bunların en uzağı olan $v_4$, uzunluğu 5 olan $v_0 v_1 v_2 v_3 v_4$ gölgeli döngüsünü kapatır.
:::

::: proposition prop:xtr-long-cycle (Uzun bir döngü)
$G$, $\delta(G) = d \ge 2$ olan bir çizge olsun. O zaman $G$'nin uzunluğu en az $d + 1$ olan bir döngüsü vardır.
:::

::: proof
En uzun bir $v_0 v_1 \dots v_m$ yolunu alın. @lem:xtr-end gereğince $v_0$'ın en az $d$ komşusu $v_1, \dots, v_m$ arasındadır. $v_j$, indisi en büyük olan komşu olsun. $d$ komşunun indisleri 1'den $j$'ye kadar $d$ farklı sayıdır, bu yüzden $j \ge d$ olur. $v_0, v_1, \dots, v_j$ köşeleri ve $v_j v_0$ ayrıtı, uzunluğu $j + 1 \ge d + 1$ olan bir döngü oluşturur. Bu bir döngüdür, çünkü $j \ge d \ge 2$ olduğundan en az üç köşesi vardır.
:::

::: lean prop:xtr-long-cycle
:::

Sınır en iyi olanıdır. $K_{d+1}$ tam çizgesinde her köşenin derecesi $d$'dir ve hiçbir döngünün $d + 1$'den çok köşesi yoktur. $d = 2$ durumunu söylemeye değer: her köşesinin derecesi en az 2 olan bir çizgenin bir döngüsü vardır. Bunun karşıt tersi, D1 Bölüm 11'deki şu olguyu verir: en az iki köşeli bir ağacın derecesi 1 olan bir köşesi vardır. Bir ağaçta en uzun bir yolun ucu böyle bir köşedir.

“En uzun” seçimi 1. adımdı ve bütün işi o yaptı. Başka seçimler işe yaramaz. En uzun bir döngü doğal ilk tahmindir, ama bir döngünün var olduğunu bilmeden en uzun döngü hakkında hiçbir şey bilemeyiz. Yol daha güvenli bir nesnedir, çünkü ayrıtı olan her çizgenin bir yolu vardır.

## Derecesi en büyük bir köşe

::: example ex:xtr-degree-one (Eşit dereceler, ortak komşu yok)
Sonlu bir çizgenin en az bir ayrıtı var ve aynı dereceye sahip hiçbir iki köşenin ortak komşusu yok. Bir köşenin derecesinin 1 olduğunu gösterin.
:::

$v$, derecesi en büyük bir köşe olsun ve $\Delta$, onun derecesi olsun. Çizgenin bir ayrıtı olduğundan $\Delta \ge 1$ olur. $v$'nin $\Delta$ komşusunun ortak komşusu $v$'dir, bu yüzden hipotez gereğince dereceleri hep farklıdır. Bu derecelerin her biri en az 1'dir, çünkü köşe $v$'ye komşudur, ve en çok $\Delta$'dır, çünkü $\Delta$ en büyük derecedir. Yani $\Delta$ farklı sayı, tam olarak $\Delta$ elemanlı $\{1, 2, \dots, \Delta\}$ kümesinin içinde yer alır. Bu sayılar kümeyi doldurur ve komşulardan birinin derecesi 1'dir.

Derecesi en büyük bir köşeyi seçmek iki şeyi birden verdi: çok sayıda komşu ve onların dereceleri için bir üst sınır. Derecesi en küçük bir köşe bunların hiçbirini vermezdi.

## Nasıl seçilir

Bu kısımdaki üç ispat tek bir örüntüyü izler. Bir yapıya ihtiyacımız vardır, örneğin bir döngü ya da derecesi 1 olan bir köşe. Bir anlamda en büyük ya da en küçük olan bir nesne alırız, örneğin en uzun bir yol ya da derecesi en büyük bir köşe. Yapı eksik olsaydı daha iyi bir nesne kurabilirdik, bu ise imkânsızdır. Zor kısım nesneyi tahmin etmektir. Çizgelerde sık işe yarayan bazı tahminler şunlardır:

- en uzun bir yol ya da bir döngünün var olduğu biliniyorsa en uzun bir döngü;
- derecesi en büyük ya da en küçük bir köşe;
- köşelerin, parçalar arasında en çok ayrıt kalacak biçimde iki parçaya bölünmesi;
- içinde hiç ayrıt olmayan en büyük köşe kümesi.

Üçüncü tahmin, Bölüm 3'teki meclis problemini, @exr:mono-parliament, tek satırda çözer. Kamaralar arasında en çok ayrıt olan bölünme istenen özelliğe sahiptir, çünkü aynı kamarada iki ya da daha çok düşmanı olan bir üyeyi taşımak sayıyı artırırdı. Bu, monovaryant ispatının tersten okunmasıdır.

::: check chk:xtr-graphs
1. @fig:xtr-longest-path içinde $v_0$'ın komşusu $v_2$ hangi döngüyü kapatır? Çizgede 5'ten uzun bir döngü var mı?
2. Bir çizgenin $\delta(G) = 1$ özelliği var. En az bir ayrıtlı bir yolu olduğunu gösterin ve hiç döngüsü olmayan bir örnek verin.
3. En az bir ayrıtı olan ve aynı dereceye sahip hiçbir iki köşenin ortak komşusu olmayan bir çizge çizin.
:::
