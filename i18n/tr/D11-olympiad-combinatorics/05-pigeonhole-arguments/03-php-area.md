---
title: Geometri ve alan
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/03-php-area.md
source_hash: "331482ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geometride kutular düzlemin parçalarıdır. D1, bir birim kareyi $n^2$ küçük kareye böldü ve $n^2 + 1$ noktadan ikisinin en çok $\sqrt2/n$ uzaklıkta olduğunu buldu (@ex:pig-square-points). Bu kısım aynı bölmeyi daha büyük bir sayıyla kullanır, sonra noktaların yerine alanı koyar.

## Bir karedeki noktalar

::: example ex:php-fifty-one (Elli bir nokta)
Kenarı 1 olan bir karenin içinde elli bir nokta var. O hâlde bunlardan üçü, yarıçapı $\frac17$ olan bir diskin içindedir. Kareyi, @fig:php-square-points içindeki gibi, kenarı $\frac15$ olan $25$ küçük kareye bölün. $51 > 2 \cdot 25$ olduğu için genelleştirilmiş güvercin yuvası ilkesi, en az $\lceil 51/25 \rceil = 3$ noktayı bir küçük karenin içine koyar. O küçük karenin merkezi etrafında köşelerinden geçen diskin yarıçapı köşegenin yarısıdır:
$$ \frac{\sqrt2}{10} \approx 0.1414 < 0.1428 \approx \frac17 . $$
Demek ki aynı merkez etrafında yarıçapı $\frac17$ olan disk, küçük kareyi ve üç noktayı içine alır.
:::

::: figure fig:php-square-points {fig=d11-php-square-points}
Birim karede rastgele elli bir nokta; kare $5 \times 5$ bir ızgaraya bölünmüş. Taralı küçük kare noktalardan en az üçünü içerir ve merkezi etrafındaki yarıçapı $\frac17$ olan çember köşelerinin dışından geçer.
:::

Sayılar uygun olsun diye seçildi. 25 kutuyla, bir kutuya üç noktayı zorlayan en az nokta sayısı 51'dir. $\frac17$ yarıçapı, $\frac{\sqrt2}{10}$'dan biraz büyük yuvarlak bir sayıdır. Bu türden problemlerde kutu sayısını nokta sayısından bulun, sonra bir kutunun problemde adı geçen şeklin içine sığdığını kontrol edin.

## Kutu olarak alan

Noktaların boyutu yoktur ama bölgelerin vardır. Alan, bölgeler için bir güvercin yuvası ilkesi verir: toplam alanı $A$'dan büyük olan parçalar alanı $A$ olan bir bölgenin içindeyse, parçalardan ikisi çakışır. Gerçekten de hiçbir iki parçanın ortak noktası olmasaydı, birleşimlerinin alanı alanlarının toplamı, yani $A$'dan büyük olurdu. Oysa birleşim, alanı yalnızca $A$ olan bölgenin içindedir.

Kafes noktası, düzlemde koordinatları tam sayı olan bir $(a, b)$ noktasıdır. Kafes noktalarının kümesini $\mathbb{Z}^2$ ile yazarız. Tam sayı $a$ ve $b$ için $x = a$ ve $y = b$ doğruları düzlemi birim hücrelere böler. Her hücre bir $[a, a+1) \times [b, b+1)$ birim karesidir ve sol alt köşesinde bir kafes noktası bulunur.

::: theorem thm:php-blichfeldt (Blichfeldt lemması)
$R$, alanı 1'den büyük olan sınırlı bir düzlem bölgesi olsun. O zaman $R$ içinde, $x - y$ bir kafes noktası olacak biçimde birbirinden farklı iki $x$ ve $y$ noktası vardır [@blichfeldt1914].
:::

::: proof
$R$ sınırlı olduğu için birim hücreler onu sonlu sayıda parçaya böler. Her $u$ kafes noktası için $R_u$, $R$'nin sol alt köşesi $u$ olan hücredeki kısmı olsun ve onu $-u$ kadar kaydırın. Kaydırılan $R_u - u$ parçası $[0, 1) \times [0, 1)$ birim hücresinin içindedir ve $R_u$ ile aynı alana sahiptir. Parçaların alanlarının toplamı $R$'nin alanıdır ve bu, hücrenin alanı olan 1'den büyüktür. Bu yüzden kaydırılan iki parça çakışır: $u \ne v$ olan kafes noktaları ve $z \in R_u - u$, $z \in R_v - v$ olan bir $z$ noktası vardır. O zaman $x = z + u$ noktası $R_u$ içindedir, $y = z + v$ noktası $R_v$ içindedir ve ikisi de $R$ içindedir. $u \ne v$ olduğu için farklıdırlar ve $x - y = u - v$ bir kafes noktasıdır.
:::

::: lean thm:php-blichfeldt
:::

@fig:php-blichfeldt ispatı çizer. Elipsin alanı yaklaşık $1.81$'dir ve ızgara onu altı parçaya böler. Tek bir hücreye kaydırılınca parçalar hücrenin bazı kısımlarını birkaç kez örter.

::: figure fig:php-blichfeldt {fig=d11-php-blichfeldt}
Solda: birim hücrelerden oluşan ızgara üzerinde, alanı yaklaşık $1.81$ olan ve altı parçaya bölünmüş bir elips. Sağda: kafes vektörleriyle tek bir hücreye kaydırılmış altı parça, iki kat büyük çizilmiş. Parçalar çakışır ve işaretli $z$ noktası ikisinin içindedir. Elipsin $z$'ye kayan $x$ ve $y$ noktaları $(1, 0)$ kafes vektörü kadar farklıdır.
:::

Lemmanın ikinci bir biçimi vardır. $R$'yi $-y$ kadar kaydırın. Kaydırılan bölge $0 = y - y$ ve $x - y$ kafes noktalarını içerir. Demek ki alanı 1'den büyük bir bölge, iki kafes noktasını örtecek biçimde kaydırılabilir. 1 sınırı en iyi olandır: $[0, 1) \times [0, 1)$ birim hücresinin alanı 1'dir. Hücrenin herhangi iki noktasının farkı, iki koordinatı da $-1$ ile $1$ arasında olan ve ikisi birden 0 olmayan bir vektördür, yani bir kafes noktası değildir.

## Minkowski teoremi

Bir $R$ bölgesi, herhangi iki noktasıyla birlikte bunların arasındaki doğru parçasını da içeriyorsa dışbükey olur. Her $p$ noktasıyla birlikte $-p$ noktasını da içeriyorsa orijine göre simetriktir. Orijin merkezli bir disk, orijin merkezli bir kare ve orijin merkezli bir elips dışbükey ve simetriktir.

::: theorem thm:php-minkowski (Düzlemde Minkowski teoremi)
$R$, alanı 4'ten büyük, orijine göre simetrik, sınırlı ve dışbükey bir düzlem bölgesi olsun. O zaman $R$ orijinden başka bir kafes noktası içerir [@minkowski1896].
:::

::: proof
$\frac12 R$, $p$ noktası $R$ içinde olan bütün $\frac12 p$ noktalarının bölgesi olsun. Alanı $R$'nin alanının dörtte biridir, yani 1'den büyüktür. @thm:php-blichfeldt gereğince $\frac12 R$, farkı bir $w$ kafes noktası olan, birbirinden farklı iki $\frac12 p$ ve $\frac12 q$ noktası içerir. Burada $p$ ve $q$, $R$ içindedir ve simetri nedeniyle $-q$ da öyledir. $p$ ile $-q$'nun orta noktası $\frac12 p - \frac12 q = w$'dir ve dışbükeylik nedeniyle $R$ içindedir. $\frac12 p \ne \frac12 q$ olduğu için $w$ kafes noktası orijin değildir.
:::

::: lean thm:php-minkowski
:::

$\lvert x \rvert < 1$ ve $\lvert y \rvert < 1$ olan bütün $(x, y)$ noktalarının açık karesinin alanı 4'tür ve tek kafes noktası orijindir. Demek ki 4 sınırı en iyi olandır. İspat üç şeyi birleştirir: iki noktanın varlığı için Blichfeldt lemmasını, $q$'yu $-q$'ya çevirmek için simetriyi, orta nokta almak için dışbükeyliği. Her biri gereklidir; @chk:php-area bunu sorar.

Minkowski teoremi noktaları değil, sayıları incelemek için kullandı. $x$ ve $y$ cinsinden eşitsizliklerle tanımlanan bir bölge, $x$ ve $y$ tam sayı olan bir nokta içerir ve bu nokta eşitsizlikleri tam sayılarla sağlar. @exr:php-dirichlet-minkowski bu yolla, D1 Bölüm 4'teki Dirichlet yaklaşım teoreminin (@thm:dirichlet-approximation) bir biçimini, $\frac{1}{N+1}$ yerine $\frac1N$ sınırıyla ispatlar.

::: check chk:php-area
1. @ex:php-fifty-one içindeki argümanla, bir birim karedeki kaç nokta, bunlardan dördünü yarıçapı $\frac17$ olan bir diskin içinde olmaya zorlar?
2. Alanı 4'ten büyük, orijine göre simetrik ama dışbükey olmayan ve orijinden başka kafes noktası içermeyen sınırlı bir bölge verin.
3. Alanı 4'ten büyük, orijine göre simetrik olmayan ve hiç kafes noktası içermeyen sınırlı bir dışbükey bölge verin.
:::
