---
title: Çevre açı teoremi
source: content/S16-euclidean-geometry/08-circle-theorems/03-cir-inscribed.md
source_hash: "6b29b392"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çemberin $A$ ve $B$ noktaları, çemberi $AB$ doğrusunun iki tarafında kalan iki parçaya ayırır. Çember üzerindeki açılardan söz etmek için bu parçalara ad verir ve onlara bir ölçü atarız.

::: definition def:cir-arc (Yay ve ölçüsü)
$A$ ve $B$, merkezi $O$ olan bir çemberin iki noktası olsun. $A$ ve $B$ noktaları, çemberin $AB$ doğrusunun bir tarafında kalan noktalarıyla birlikte bir $AB$ **yay**ı oluşturur. Öbür taraftaki noktalar ikinci $AB$ yayını verir.

$AB$ bir çap ise iki yay da yarım çemberdir ve her birinin ölçüsü $180^\circ$'dir. Aksi hâlde $AB$ doğrusunun $O$'dan uzak tarafındaki yay küçük yaydır ve ölçüsü $\angle AOB$'dir. $O$'nun bulunduğu taraftaki yay büyük yaydır ve ölçüsü $360^\circ - \angle AOB$'dir.
:::

İki yaydan hangisini kastettiğimizi söylemek için üzerinde bir nokta adlandırırız: $ACB$ yayı, $C$'yi içeren $AB$ yayıdır. İki $AB$ yayının ölçüleri, bir noktanın çevresindeki açılar gibi toplamda $360^\circ$ eder.

::: definition def:cir-inscribed-angle (Çevre açı)
$A$, $B$ ve $C$, bir çemberin üç noktası olsun. $\angle ACB$ açısı bir **çevre açı**dır. Bu açı, $C$'yi içermeyen $AB$ yayını görür.
:::

$\angle AOB$ merkez açısı ile $\angle ACB$ çevre açısı aynı $AB$ kirişine bakar: biri merkezden, biri çemberden. Teorem bu iki açının nasıl ilişkili olduğunu söyler.

::: theorem thm:cir-inscribed (Çevre açı teoremi)
$A$, $B$ ve $C$, merkezi $O$ olan bir çemberin üç noktası olsun ve $O$ noktası $AB$ doğrusu üzerinde olmasın.

(a) $C$ ve $O$, $AB$ doğrusunun aynı tarafındaysa $\angle ACB = \tfrac{1}{2} \angle AOB$ olur.

(b) $C$ ve $O$, $AB$ doğrusunun farklı taraflarındaysa $\angle ACB = 180^\circ - \tfrac{1}{2} \angle AOB$ olur.

Her iki durumda da bir çevre açı, gördüğü yayın ölçüsünün yarısına eşittir.
:::

Son cümle (a) ve (b) maddelerinden çıkar. (a) maddesinde açı, $O$'dan uzak taraftaki yayı, yani ölçüsü $\angle AOB$ olan küçük yayı görür. (b) maddesinde ölçüsü $360^\circ - \angle AOB$ olan büyük yayı görür ve bunun yarısı $180^\circ - \tfrac{1}{2}\angle AOB$'dir.

## İspat

$D$, $C$'den geçen çapın öbür ucu olsun; böylece $O$, $CD$'nin orta noktasıdır. (a) maddesini üç durumda ispatlarız: merkez $\angle ACB$ açısının bir kolu üzerindedir, açının içindedir ya da dışındadır (@fig:cir-inscribed).

::: figure fig:cir-inscribed {fig=s16-cir-inscribed width=1.0}
Çevre açı teoreminin üç durumu. (a) $O$ merkezi $CB$ kolu üzerindedir ve $\angle AOB$, $OAC$ ikizkenar üçgeninin bir dış açısıdır. (b) Merkez $\angle ACB$ açısının içindedir; üç ikizkenar üçgenin taban açıları $x$, $y$ ve $z$'dir. (c) Merkez açının dışındadır; $D$, $C$'den geçen çapın öbür ucudur.
:::

*1. durum: merkez bir kol üzerindedir.* $O$, $CB$ ışını üzerinde olsun. $CB$ doğrusu çemberi yalnızca $C$ ve $B$ noktalarında keser (@cor:cir-line-twice), dolayısıyla $B = D$ olur ve $O$, $C$ ile $B$ arasındadır. $OAC$ üçgeninde $OA = OC$ olduğundan @thm:cgr-base-angles gereği $\angle OAC = \angle OCA$ olur; bu açı $x$ olsun. $\angle AOB$ açısı, $OAC$ üçgeninin $O$'daki bir dış açısıdır; bu yüzden @cor:pll-exterior-angle gereği $\angle AOB = x + x = 2x$ olur. $\angle ACB = \angle ACO = x$ olduğundan $\angle ACB = \tfrac{1}{2}\angle AOB$ buluruz.

1\. durum, iki kez daha kullanacağımız bir sonuç verir. Çemberin $C$ ve $D$'den farklı her $X$ noktası için
$$\angle XCD = \tfrac{1}{2} \angle XOD. \qquad (*)$$

*2. durum: merkez açının içindedir.* İç bölgenin tanımına göre $O$, $CA$ doğrusunun $B$'nin bulunduğu tarafındadır ve $CB$ doğrusunun $A$'nın bulunduğu tarafındadır. (a) maddesinin varsayımına göre $O$ aynı zamanda $AB$ doğrusunun $C$'nin bulunduğu tarafındadır. Yani $O$, $ABC$ üçgeninin üç açısının her birinin içindedir ve Aksiyom 4 (c) gereği bunların her biri iki açının toplamıdır. $OBC$, $OCA$ ve $OAB$ üçgenleri ikizkenardır; taban açıları @fig:cir-inscribed (b) içindeki gibi $x$, $y$ ve $z$ olsun. O zaman
$$\angle A = y + z, \qquad \angle B = z + x, \qquad \angle C = x + y.$$
$ABC$'nin iç açıları toplamı $180^\circ$'dir (@thm:pll-angle-sum); dolayısıyla $2x + 2y + 2z = 180^\circ$ ve $x + y = 90^\circ - z$ olur. $OAB$'nin iç açıları toplamı $\angle AOB = 180^\circ - 2z$ verir. Böylece
$$\angle ACB = x + y = 90^\circ - z = \tfrac{1}{2}\angle AOB.$$

*3. durum: merkez açının dışındadır.* Önce $A$ ve $B$'nin $CD$ doğrusunun aynı tarafında olduğunu gösterelim. Olmadığını varsayalım. O zaman $AB$ doğru parçası $CD$ doğrusunu bir $Y$ noktasında keser. $Y$, $A$ ile $B$ arasında olduğu için @lem:cir-inside gereği çemberin içindedir; bu durumda yine @lem:cir-inside gereği $Y$, $C$ ile $D$ arasındadır. Yani $Y$, $CO$ ışını üzerindedir. Ama $Y$, $A$ ile $B$ arasındadır; bu yüzden @lem:prf-ray-one-side gereği $\angle ACB$ açısının içindedir ve $CY$ ışınının $C$ dışındaki her noktası, aralarında $O$ da olmak üzere, açının içindedir. Bu, durumun varsayımıyla çelişir.

$\angle ACD$ ve $\angle BCD$ açıları eşit değildir; yoksa $CA$ ve $CB$ ışınları aynı ışın olurdu (Aksiyom 4 (b)). Noktaları, @fig:cir-inscribed (c) içindeki gibi $\angle BCD < \angle ACD$ olacak biçimde adlandıralım. $CA$ ve $CB$ ışınları $CD$ doğrusunun aynı tarafındadır; bu yüzden açıölçer aksiyomu gereği $CB$ ışını $\angle ACD$ açısının içindedir ve $(*)$ gereği şunu buluruz:
$$\angle ACB = \angle ACD - \angle BCD = \tfrac{1}{2}\angle AOD - \tfrac{1}{2}\angle BOD,$$
Aynı biçimde $\angle BOD < \angle AOD$ olur ve $A$ ile $B$, $CD$ doğrusu olan $OD$ doğrusunun aynı tarafındadır. Böylece $OB$ ışını $\angle AOD$ açısının içindedir ve $\angle AOD - \angle BOD = \angle AOB$ olur. Bu, $\angle ACB = \tfrac{1}{2}\angle AOB$ verir ve (a) ispatlanmış olur.

*(b) maddesi.* Şimdi $C$ ve $O$, @fig:cir-far-side içindeki gibi $AB$ doğrusunun farklı taraflarındadır. $CO$ doğru parçası, Aksiyom 3 gereği $AB$ doğrusunu bir $X$ noktasında keser. $X$, $C$ ile $O$ arasında olduğundan $OX < OC = r$ olur; yani $X$ çemberin içindedir ve @lem:cir-inside gereği $A$ ile $B$ arasındadır. Böylece $X$, hem $\angle ACB$ hem de $\angle AOB$ açısının içindedir. $D$ noktası, $CO$ ışını olan $CX$ ışını üzerindedir; dolayısıyla $D$ de $\angle ACB$ açısının içindedir ve $(*)$ gereği şunu buluruz:
$$\angle ACB = \angle ACD + \angle DCB = \tfrac{1}{2}\angle AOD + \tfrac{1}{2}\angle DOB.$$
$OD$ ışını $OC$ ışınının zıttıdır ve $X$, $OC$ üzerindedir. Bu yüzden $\angle AOD$ ile $\angle AOX$ komşu bütünler açılardır; $\angle DOB$ ile $\angle XOB$ de öyledir. Dolayısıyla şunu buluruz:
$$\angle AOD + \angle DOB = (180^\circ - \angle AOX) + (180^\circ - \angle XOB) = 360^\circ - \angle AOB,$$
ve $\angle ACB = 180^\circ - \tfrac{1}{2}\angle AOB$ olur.

::: figure fig:cir-far-side {fig=s16-cir-far-side width=0.42}
\(b) maddesi: $C$ ve $O$, $AB$'nin farklı taraflarındadır. $CO$ doğru parçası $AB$'yi $X$'te keser ve $\angle ACB = \tfrac{1}{2}\angle AOD + \tfrac{1}{2}\angle DOB$ olur.
:::

::: pitfall pit:cir-one-case (Tek bir şekil için ispat)
Pek çok kitap çevre açı teoremini 2. durumun şekliyle ispatlar ve orada durur. 2. durumdaki ikizkenar üçgenler 3. durumda işe yaramaz: merkez $ABC$ üçgeninin içinde değildir ve üçgenin açıları taban açılarının toplamı değildir. Tek bir şekilden çizilen ispat yalnızca o şekildeki konumları kapsar. Bir ispatı bitirmeden önce, @pit:cgr-all-isosceles içindeki gibi, noktaların başka bir sırada durup duramayacağını sorun.
:::

## İki sonuç

$O$ noktası $AB$ doğrusu üzerindeyse $AB$ kirişi bir çaptır ve teorem uygulanmaz. Bu durumun kendi sonucu vardır. Öklid'de bu, *Elemanlar*'ın III. Kitabının 31. önermesidir. Birçok ülkede Tales teoremi diye anılır, ama Türkiye'de Tales teoremi Bölüm 6'daki temel orantı teoremidir.

::: corollary cor:cir-semicircle (Yarım çemberdeki açı)
(a) $AB$ bir çemberin çapıysa ve $C$ çemberin başka bir noktasıysa $\angle ACB = 90^\circ$ olur.

(b) Tersine, $\angle ACB = 90^\circ$ ise $C$, çapı $AB$ olan çemberin üzerindedir.
:::

\(a) maddesini @fig:cir-same-arc (b), sonraki sonucu ise @fig:cir-same-arc (a) gösterir.

::: figure fig:cir-same-arc {fig=s16-cir-same-arc width=0.85}
(a) $C$ ve $D$'deki açılar aynı $AB$ yayını görür, bu yüzden eşittir. (b) Çapı gören çevre açı: $AB$ bir çaptır ve $\angle ACB = 90^\circ$'dir.
:::

::: proof
(a) $O$ merkezi $AB$'nin orta noktasıdır; bu yüzden $\angle ACB$ açısının içindedir ve $\angle ACB = \angle ACO + \angle OCB$ olur (@fig:cir-same-arc (b)). $OAC$ ve $OBC$ üçgenleri ikizkenardır; dolayısıyla $\angle ACO = \angle A$ ve $\angle OCB = \angle B$ olur. Böylece $\angle ACB = \angle A + \angle B$ olur. $\angle A + \angle B + \angle ACB = 180^\circ$ iç açılar toplamıyla birlikte bu, $2\angle ACB = 180^\circ$ verir.

(b) $M$, $AB$'nin orta noktası olsun. Cetvel aksiyomu gereği, $MC$ ışınının zıttı olan ışın üzerinde $ME = MC$ olan bir $E$ noktası vardır. $ACBE$ dörtgeninin $AB$ ve $CE$ köşegenleri $M$'de birbirini ortalar; bu yüzden @thm:pgm-tests (c) gereği bu dörtgen bir paralelkenardır. Bir dik açısı olan paralelkenarın dört açısı da diktir (@thm:pgm-properties); yani $ACBE$ bir dikdörtgendir. @thm:pgm-rectangle-rhombus (a) gereği köşegenleri eşittir: $CE = AB$. Böylece $MC = \tfrac{1}{2}CE = \tfrac{1}{2}AB = MA$ olur ve $C$, merkezi $M$, yarıçapı $MA$ olan çemberin üzerindedir.
:::

\(b) maddesi, bir dik üçgenin hipotenüsünün orta noktasının üç köşeye eşit uzaklıkta olduğunu söyler. Bir marangoz, yarım çember biçimindeki bir kesimi gönyeyle dener. Gönyenin köşesi kesime girer ve iki kolu kesimin iki ucundan geçer. (b) maddesine göre köşe, bu iki ucu çap kabul eden çemberin üzerindedir. Köşe eğrinin her yerine değiyorsa kesim gerçek bir yarım çemberdir.

::: corollary cor:cir-same-arc (Aynı yayı gören açılar)
$A$, $B$, $C$ ve $D$ bir çemberin dört noktası olsun ve $C$ ile $D$, $AB$ doğrusunun aynı tarafında olsun. O zaman $\angle ACB = \angle ADB$ olur.
:::

::: proof
$AB$ bir çapsa @cor:cir-semicircle gereği iki açı da $90^\circ$'dir. Değilse ve $C$ ile $D$, $O$'nun bulunduğu yandaysa @thm:cir-inscribed (a) gereği iki açı da $\tfrac{1}{2}\angle AOB$'dir. Öbür yandalarsa @thm:cir-inscribed (b) gereği ikisi de $180^\circ - \tfrac{1}{2}\angle AOB$'dir.
:::

Bu, baştaki soruyu cevaplar. @fig:cir-opening içinde $C_1$, $C_2$ ve $C_3$ noktaları $AB$'nin bir tarafındadır; bu yüzden $AB$'yi aynı açıyla görürler. $D$ noktası öbür taraftadır ve onun açısı $180^\circ$'den bunların açısının çıkarılmasıyla bulunur.

::: example ex:cir-angles (Açıları bulmak)
Merkezi $O$ olan bir çemberde $AB$ kirişi için $\angle AOB = 100^\circ$ olsun. Büyük yay üzerindeki bir $C$ noktası $\angle ACB = 50^\circ$ verir; küçük yay üzerindeki bir $D$ noktası $\angle ADB = 180^\circ - 50^\circ = 130^\circ$ verir. Ters yönde: bir $PQ$ kirişinin küçük yayını gören bir çevre açı $35^\circ$ ise $PQ$'nun merkez açısı $70^\circ$'dir.
:::

::: check chk:cir-inscribed
1. $AB$ kirişinin merkez açısı $\angle AOB = 140^\circ$ olsun. $C$ büyük yay üzerindeyken ve $C$ küçük yay üzerindeyken $\angle ACB$ açısını bulun.
2. $AB$ bir çaptır, $C$ çemberin üzerindedir ve $\angle CAB = 34^\circ$'dir. $\angle ABC$ açısını bulun.
3. İspatın 3. durumunda, 2. durumdaki üç ikizkenar üçgeni neden kullanamayız?
:::
