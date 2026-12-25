---
title: Oyunun kuralları
source: content/A5-galois-theory/03-ruler-compass/01-rcc-rules.md
source_hash: "42e00eee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S16, cetvel ve pergelin kurallarını koydu (@sec:cns-rules). Verilmiş bazı noktalarla başlarız. Her adım, elimizdeki iki noktadan geçen bir doğru çizer ya da merkezi elimizdeki bir nokta olan ve yarıçapı elimizdeki iki nokta arasındaki uzaklığa eşit olan bir çember çizer. Yeni noktalar, şimdiye kadar çizilen doğru ve çemberlerden ikisinin kesiştiği noktalardır. Cetvelin işareti yoktur ve bir çizim sonlu sayıda adımdan sonra biter.

## Noktalar karmaşık sayılar olarak

Cebiri kullanmak için düzleme koordinatlar koyarız ve $(x, y)$ noktasını $x + iy$ karmaşık sayısıyla özdeşleriz. 0 ve 1 noktalarıyla başlarız. Bu iki nokta bir uzunluk birimini ve bir yönü belirler. Başka hiçbir şey verilmemiştir.

::: definition def:rcc-constructible-number (Çizilebilir sayı)
$z$ noktasına 0 ve 1 noktalarından cetvel ve pergelle sonlu sayıda adımda ulaşılabiliyorsa $z$ karmaşık sayısına **çizilebilir sayı** (constructible number) denir. Bir gerçek sayı, karmaşık sayı olarak çizilebiliyorsa çizilebilirdir.
:::

::: lean def:rcc-constructible-number
:::

Düzlemin ikinci bir eksene ihtiyacı vardır ve onu çizebiliriz. 0 ve 1'den geçen doğru gerçek eksendir, bu doğrunun 0'daki dikmesi ise sanal eksendir (@prop:cns-perpendiculars). Merkezi 0 olan ve 1'den geçen çember, sanal eksenle $i$ ve $-i$ noktalarında kesişir, bu yüzden $i$ çizilebilir bir sayıdır. $z = x + iy$ noktasından iki eksene dikmeler indiririz. Bunlar $x$ ve $iy$ noktalarını verir ve merkezi 0 olan, $iy$'den geçen çember gerçek eksen üzerinde $y$'yi verir. $x$ ve $y$'den $z$'ye dönmek için $x$ noktasında ve $iy$ noktasında dikmeler çizeriz ve bunların kesişim noktasını alırız. Böylece:

::: proposition prop:rcc-coordinates (Koordinatlar) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
$x, y \in \mathbb{R}$ olmak üzere $x + iy$ karmaşık sayısı, ancak ve ancak $x$ ve $y$ gerçek sayıları çizilebilir ise çizilebilirdir. Pozitif bir gerçek sayı, ancak ve ancak S16'daki anlamda çizilebilir bir uzunluk ise çizilebilirdir (@def:cns-constructible).
:::

İkinci cümle doğrudur, çünkü pergel bir uzunluğu herhangi bir yerden gerçek eksen üzerinde 0'dan başlayan doğru parçasına taşır ve geri getirir. Bundan sonra “çizilebilir” sözcüğü, gerçek ve karmaşık sayılar için aynı biçimde, @def:rcc-constructible-number tanımındaki anlamda kullanılır.

## Bir adım ne yapabilir

@fig:rcc-moves içindeki resim, yeni bir nokta elde etmenin üç yolunu gösterir. İki doğru en çok bir noktada kesişir. Bir doğru ile bir çember en çok iki noktada kesişir, iki çember de öyle. Sonraki kısım her resmi bir denkleme çevirir ve derecesini bulur.

::: figure fig:rcc-moves {fig=a5-rcc-moves width=0.95}
Yeni bir nokta elde etmenin üç yolu. Solda: iki doğru bir noktada kesişir. Bu nokta iki doğrusal denklemi çözer. Ortada: bir doğru ile bir çember en çok iki noktada kesişir. Bu noktalar ikinci dereceden bir denklemi çözer. Sağda: iki çember en çok iki noktada kesişir. Denklemleri birbirinden çıkarınca iki noktadan geçen doğru, yani ortak kiriş kalır. Bu yüzden bu durum yine ortadaki durumdur.
:::

## Üç problem

Bu dille Yunanlıların üç problemi [@heath1921v1, Bölüm VII] tek tek sayılar hakkındaki sorulara dönüşür.

1. Küpün hacmini iki katına çıkarmak. Ayrıtı 1 olan bir küpün hacmi 1'dir ve hacmi 2 olan bir küpün ayrıtı $\sqrt[3]{2}$'dir. $\sqrt[3]{2}$ çizilebilir mi?
2. Açıyı üçe bölmek. Bir $\theta$ açısı 0, 1 ve $e^{i\theta}$ noktalarıyla verilir. Her açıyı üçe bölmek için 0, 1 ve $e^{i\theta}$'dan $e^{i\theta/3}$'ü çizmemiz gerekirdi. $\theta = 60^\circ$ için $e^{i\pi/3} = \frac12 + \frac{\sqrt 3}{2}i$ noktası çizilebilirdir. Peki $e^{i\pi/9}$ çizilebilir mi, yani $\cos 20^\circ$ çizilebilir mi?
3. Daireyi kareleştirmek. Yarıçapı 1 olan bir dairenin alanı $\pi$'dir ve kenarı $s$ olan bir karenin alanı $s^2$'dir. $\sqrt\pi$ çizilebilir mi?

Sorular, 0 ve 1'in ürettiği noktalar hakkındadır. Genel bir çizim, $e^{i\theta}$ açısı gibi başka noktalardan da başlayabilir. Sonraki iki kısmın teorisi, $\mathbb{Q}$ yerine başlangıç noktalarının ürettiği cismi koyduğumuzda, herhangi bir sonlu başlangıç noktaları kümesiyle işler (@exr:rcc-trisect-criterion).

::: pitfall pit:rcc-approximate (Yakın, kesin değildir)
$\sqrt[3]{2}$'yi altı ondalık basamağa kadar veren bir çizim küpün hacmini iki katına çıkarmaz. Soru kesin çizimler hakkındadır ve cevap kesin sayılar hakkında bir teoremdir. Rasyonel sayılar çizilebilir olduğundan her gerçek sayı çizilebilir sayıların limitidir. Bu yüzden hiçbir ölçüm kesin bir çizimi iyi bir yaklaşımdan ayıramaz.
:::

::: check chk:rcc-rules
1. $1 + i$ ve $\frac12$ sayılarının çizilebilir olduğunu gösterin.
2. $z$ noktası çizilebilirdir. Karmaşık eşleniği $\bar z$ ile $-z$'nin çizilebilir olduğunu gösterin.
3. İki çemberin denklemleri $x^2 + y^2 = 4$ ve $(x - 2)^2 + y^2 = 4$'tür. Denklemleri birbirinden çıkarın ve ortak kirişi bulun. Çemberler nerede kesişir?
:::
