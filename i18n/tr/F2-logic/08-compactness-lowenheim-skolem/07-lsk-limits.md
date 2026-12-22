---
title: Birinci mertebeden mantığın söyleyemedikleri
source: content/F2-logic/08-compactness-lowenheim-skolem/07-lsk-limits.md
source_hash: "b79d03ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kompaktlık ve Löwenheim-Skolem teoremleri birinci mertebeden mantık hakkında olgulardır ve ona sınırlar koyar. Modelleri tam olarak belli bir özelliğe sahip yapılar olan bir cümle kümesi varsa, yapıların bu özelliğine *birinci mertebeden aksiyomlaştırılabilir* denir. Bu kısım birinci mertebeden aksiyomlaştırılamayan özellikleri bir araya getirir, sonra bu özellikleri ifade edebilen ama bunun bedelini ödeyen bir mantığa bakar.

## Dört özellik

Sonluluk birinci mertebeden aksiyomlaştırılamaz (@prop:lsk-finite-not-axiomatizable). İspatta $\lambda_n$ cümleleri eklendi ve kompaktlık kullanıldı. Aynı örüntü sıralama için de işe yarar. Bir küme üzerindeki $<$ doğrusal sıralamasında boş olmayan her alt kümenin bir en küçük elemanı varsa bu sıralamaya *iyi sıralama* denir. $\mathbb{N}$'nin sıralaması bir iyi sıralamadır; $\mathbb{Z}$'nin sıralaması değildir, çünkü $\mathbb{Z}$'nin en küçük elemanı yoktur.

::: proposition prop:lsk-well-order-not-axiomatizable (İyi sıralama birinci mertebeden değildir)
$\mathcal{L} = \{ < \}$ olsun. Modelleri tam olarak iyi sıralı kümeler olan, $\mathcal{L}$ cümlelerinden oluşan bir $T$ kümesi yoktur.
:::

::: proof
$T$'nin modellerinin iyi sıralamalar olduğunu varsayalım. Yeni $c_0, c_1, c_2, \dots$ sabit sembolleri ekleyelim ve $T' = T \cup \{ c_{n + 1} < c_n : n \in \mathbb{N} \}$ olsun. $T'$'nin sonlu bir alt kümesi, bir $m$ için yalnızca $c_0, \dots, c_m$ sabitlerinden söz eder. $T$'nin bir modeli olan $(\mathbb{N}, <)$ içinde $k \leq m$ için $c_k$'yi $m - k$ olarak, öbür sabitleri $0$ olarak yorumlayalım. O zaman $k < m$ için $c_{k + 1} < c_k$ doğrudur, dolayısıyla bu yapı sonlu alt kümenin bir modelidir. @thm:lsk-compactness gereğince $T'$'nin bir $\mathfrak{A}$ modeli vardır. Sabitler çıkarılınca $\mathfrak{A}$, $T$'nin bir modelidir, yani bir iyi sıralamadır. Ama $\{ c_n^{\mathfrak{A}} : n \in \mathbb{N} \}$ kümesi boş değildir ve en küçük elemanı yoktur, çünkü her $n$ için $c_{n + 1}^{\mathfrak{A}} < c_n^{\mathfrak{A}}$ olur. Bu bir çelişkidir.
:::

Standart doğal sayılar da belirlenemez. @prop:lsk-nonstandard-n gereğince, $\mathfrak{N}$ içinde doğru olan her birinci mertebeden cümle kümesi, $\mathfrak{N}$ ile izomorf olmayan sayılabilir bir yapıda da doğrudur. Bu yüzden hiçbir birinci mertebeden teori, doğru cümlelerin hepsinin teorisi bile, $\mathfrak{N}$'yi izomorfizma farkıyla betimleyemez. Dördüncü özellik bağlantılılıktır: ayrıtlar için tek bir ikili bağıntı sembolü olan dilde, modelleri bağlantılı çizgeler olan hiçbir cümle kümesi yoktur. @exr:lsk-connected alıştırması bunu, “$c$'den $d$'ye uzunluğu $n$ olan bir yol yoktur” diyen cümlelerle ispatlar. @fig:lsk-limits içindeki resim dört akıl yürütmeyi bir araya getirir.

::: figure fig:lsk-limits {fig=f2-lsk-limits width=0.95}
Birinci mertebeden aksiyomlaştırılamayan dört özellik ve her biri için kompaktlık akıl yürütmesinin eklediği yeni cümleler. Yeni kümenin her sonlu parçasının bu özelliğe sahip bir modeli vardır, bütün kümenin modeli ise bu özelliğe sahip değildir.
:::

Her durumda özellik, evrenin bütün alt kümelerinden ya da bütün sonlu uzunluklardan aynı anda söz eder. Bir iyi sıralama, her boş olmayan alt kümede bir en küçük eleman ister. Standart sayılar, $0$'ı içeren ve $S$ altında kapalı olan en küçük kümedir. Birinci mertebeden bir formül yalnızca elemanlar üzerinde niceleme yapar ve kompaktlık, yeni cümlelerin modeli her sonlu sınırın ötesine itmesini sağlar.

## İkinci mertebeden mantık

*İkinci mertebeden mantıkta* evren üzerindeki bağıntılar için $X, Y, \dots$ değişkenleri ve bunlar üzerinde niceleyiciler de vardır. Bir yapı bu değişkenleri, argüman sayısı uygun olan bütün bağıntılarla yorumlar. İkinci mertebeden mantık dört özelliğin her birini söyleyebilir. Örneğin Peano'nun tümevarım aksiyomu,
$$ \forall X \, \bigl( (X(0) \wedge \forall x \, (X(x) \to X(S(x)))) \to \forall x \, X(x) \bigr) , $$
$0$'ı içeren ve $S$ altında kapalı olan her kümenin bütün evren olduğunu söyler. $S$'nin birebir olduğunu ve $0$'ın $S$'nin bir değeri olmadığını söyleyen aksiyomlarla birlikte, bu cümlenin her modeli $(\mathbb{N}, 0, S)$ ile izomorftur. Sonluluk ise evrenden kendisine giden her birebir fonksiyonun örten olduğunu söyleyen cümledir. Burada bir fonksiyonun grafiği olan ikili bağıntı için bir $F$ değişkeni kullanılır.

Bedel kompaktlıktır. $\mathrm{Fin}$, sonluluğun ikinci mertebeden cümlesi olsun. $\{ \mathrm{Fin} \} \cup \{ \lambda_n : n \geq 1 \}$ kümesinin her sonlu alt kümesinin bir modeli vardır, bütün kümenin ise yoktur. Demek ki ikinci mertebeden mantıkta kompaktlık bozulur. O zaman tamlık da bozulur. İkinci mertebeden cümleler için $T \models \sigma$ iken $T \vdash \sigma$ olmasını sağlayan, sonlu türetimli bir ispat sistemi olduğunu varsayalım. @thm:lsk-compactness teoreminin ispatı yine işlerdi, çünkü o ispat yalnızca tamlığı ve türetimlerin sonluluğunu kullandı. Öyleyse böyle bir ispat sistemi yoktur. Aşağı doğru Löwenheim-Skolem teoremi de bozulur, çünkü $\mathfrak{R}$'nin en küçük üst sınır özelliği ikinci mertebeden bir cümledir ve @ex:lsk-countable-reals bu cümlenin modellerinin sayılabilir olmadığını gösterir.

## Lindström teoremi

Birinci mertebeden mantık bir dengedir: ikinci mertebeden mantıktan daha az şey söyler ve karşılığında kompaktlığa ve Löwenheim-Skolem teoremlerine sahiptir. Lindström bu dengenin tam olduğunu gösterdi [@lindstrom1969]. Lindström bir mantığı genel olarak, izomorfizmayla uyumlu bir sağlama bağıntısı olan bir cümleler sınıfı diye tanımladı. Bir mantık, birinci mertebeden mantığın söyleyebildiği her şeyi söylesin. Ayrıca kompaktlık teoremi ve, sonsuz modeli olan her cümlenin sayılabilir bir modeli olması biçiminde, aşağı doğru Löwenheim-Skolem teoremi bu mantıkta doğru olsun. Lindström teoremi, böyle bir mantığın birinci mertebeden mantıktan fazlasını söyleyemeyeceğini söyler. Kesin ifade ve bir ispat [@ebbinghaus2021] kaynağındadır.

::: check chk:lsk-limits
1. @prop:lsk-well-order-not-axiomatizable ispatında, $c_0, \dots, c_3$ sabitlerini içeren sonlu alt küme için $c_0$, $c_1$, $c_2$ ve $c_3$ yorumlarını yazın.
2. En küçük elemanı olan doğrusal sıralamalar sınıfı birinci mertebeden aksiyomlaştırılabilir mi? Bir cümle verin ya da neden aksiyomlaştırılamadığını açıklayın.
3. @thm:lsk-compactness teoreminin ispatının hangi adımı ikinci mertebeden mantıkta bozulur?
:::
