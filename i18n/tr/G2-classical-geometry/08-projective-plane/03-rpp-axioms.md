---
title: Aksiyomlar ve sonlu düzlemler
source: content/G2-classical-geometry/08-projective-plane/03-rpp-axioms.md
source_hash: "27188ae0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{P}^2(F)$ düzleminin, yalnızca noktaları, doğruları ve gelişi kullanan üç özelliği vardır. Bölüm 1'de geliş geometrileri için yapıldığı gibi bunları aksiyom olarak alırız.

::: definition def:rpp-projective-plane (Projektif düzlem)
Bir **projektif düzlem** (projective plane), bir nokta kümesi, bir doğru kümesi ve “$P$ noktası $\ell$ doğrusu üzerindedir” bağıntısından oluşur ve şu koşulları sağlar:

- P1: birbirinden farklı herhangi iki nokta tek bir doğru üzerindedir;
- P2: birbirinden farklı herhangi iki doğru tek bir noktada kesişir;
- P3: hiçbir üçü bir doğru üzerinde olmayan dört nokta vardır.

Bir **sonlu projektif düzlem** (finite projective plane), sonlu sayıda noktası olan bir projektif düzlemdir.
:::

::: lean def:rpp-projective-plane
:::

Bir projektif düzlem, @def:hax-incidence-geometry anlamında bir geliş geometrisidir, çünkü aşağıdaki @thm:rpp-counts her doğrunun en az üç noktası olduğunu gösterir. P2 gereğince paralel doğruları yoktur. $\mathbf{P}^2(F)$ düzlemi @thm:rpp-join-meet gereğince P1 ve P2'yi sağlar. P3 için $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$ ve $[1 : 1 : 1]$ noktalarını alın: bunların herhangi üçünün determinantı $\pm 1$ olduğundan, @thm:rpp-collinear-det gereğince hiçbir üçü doğrusal değildir.

## Mertebe ve sayımlar

::: theorem thm:rpp-counts (Bir projektif düzlemde sayımlar)
Bir projektif düzlemde bütün doğruların nokta sayısı aynıdır. Bu sayı sonluysa onu $n + 1$ ile gösterin. O zaman $n \ge 2$ olur ve:

1. her nokta $n + 1$ doğru üzerindedir;
2. $n^2 + n + 1$ nokta vardır;
3. $n^2 + n + 1$ doğru vardır.
:::

::: proof
$A$, $B$, $C$, $D$, P3'teki dört nokta olsun. Önce $AB$ doğrusunun bir üçüncü noktası olduğunu gösterelim. $AB$ ve $CD$ doğruları P2 gereğince bir $E$ noktasında kesişir. $E = A$ ise $A$, $CD$ üzerindedir ve $A$, $C$, $D$ doğrusal olur, bu yanlıştır. Aynı biçimde $E \ne B$.

Şimdi $\ell \ne m$ iki doğru olsun. İkisinin de üzerinde olmayan bir $X$ noktası bulalım. $A$, $B$, $C$, $D$ noktalarından biri ikisinin de üzerinde değilse onu alın. Değilse dördünün her biri $\ell$ ya da $m$ üzerindedir. İki doğrunun her biri bu noktalardan en çok ikisini içerir, bu yüzden her biri tam iki tanesini içerir ve hiçbir nokta ikisinin de üzerinde değildir. $\ell = AB$ ve $m = CD$ diyelim. $X$, $AC$ ve $BD$ doğrularının ortak noktası olsun. $X$, $AB$ üzerinde olsaydı $AB$ ile $AC$'nin ortak noktası olan $A$ olurdu ve o zaman $A$, $BD$ üzerinde olurdu. Bu yanlıştır ve aynı biçimde $X$, $CD$ üzerinde değildir.

$\ell$ üzerindeki bir $P$ noktası için $XP$ doğrusu $m$'yi tek bir $P'$ noktasında keser. $m$'den $\ell$'ye uygulanan aynı kural $P \mapsto P'$ dönüşümünü geri alır, bu yüzden bu dönüşüm $\ell$'den $m$'ye birebir örtendir. Demek ki bütün doğruların nokta sayısı aynıdır, $n + 1$'dir ve ilk adım gereğince $n + 1 \ge 3$ olur.

(1) $P$ bir nokta olsun. $AB$, $AC$, $BC$ doğrularından biri $P$'yi içermez: üçü de $P$'yi içerseydi $AB$ ve $AC$ doğruları $A$ ve $P$'yi paylaşırdı, yani $P = A$ olurdu ve aynı biçimde $P = B$ olurdu. $\ell$ böyle bir doğru olsun. $P$'den geçen her doğru $\ell$'yi tek bir noktada keser ve $\ell$ üzerindeki her $Q$ noktası $PQ$ doğrusunu verir. Böylece $P$'den geçen doğrular, $\ell$ üzerindeki $n + 1$ nokta ile eşleşir.

(2) $P$ dışındaki her nokta, $P$'den geçen $n + 1$ doğrudan tam olarak birinin üzerindedir ve bu doğruların her biri $P$ dışında $n$ nokta içerir. Bu yüzden $1 + (n + 1)n = n^2 + n + 1$ nokta vardır.

(3) Bir noktadan ve ondan geçen bir doğrudan oluşan ikilileri sayın. $L$ doğru varsa bu, $L(n + 1) = (n^2 + n + 1)(n + 1)$ verir.
:::

::: lean thm:rpp-counts
:::

::: definition def:rpp-order (Bir projektif düzlemin mertebesi)
Sonlu sayıda noktası olan bir **projektif düzlemin mertebesi** (order of a projective plane), @thm:rpp-counts içindeki $n$ sayısıdır, yani bir doğru üzerindeki nokta sayısından bir eksiktir.
:::

::: lean def:rpp-order
:::

$q$ elemanlı bir $\mathbb{F}_q$ cismi için $\mathbf{P}^2(\mathbb{F}_q)$ düzleminin bir doğrusu, boyutu $2$ olan bir alt uzaydır. Bu alt uzayın $q^2 - 1$ sıfırdan farklı vektörü vardır ve her noktanın bunlardan $q - 1$ tanesi vardır, bu yüzden doğrunun $q + 1$ noktası vardır. Böylece $\mathbf{P}^2(\mathbb{F}_q)$ düzleminin mertebesi $q$'dur ve $q^2 + q + 1$ noktası vardır.

::: proposition prop:rpp-fano (Fano düzlemi) {lean="none: the proof is long and is left to a later pass"}
$\mathbf{P}^2(\mathbb{F}_2)$ düzleminin yedi noktası ve yedi doğrusu vardır. Doğruları, $\mathbb{F}_2^3$ içindeki sıfırdan farklı vektörlerin $\{ u, v, u + v \}$ üçlüleridir ve düzlem, @fig:hax-fano içindeki resimde gösterilen **Fano düzlemi** (Fano plane) ile izomorftur. Mertebesi $2$ olan her projektif düzlem ona izomorftur.
:::

::: proof
$\mathbb{F}_2$ üzerinde sıfırdan farklı tek skaler $1$'dir, bu yüzden noktalar sıfırdan farklı yedi vektördür. $u$ ve $v$'den geçen doğru $\{ 0, u, v, u + v \}$ alt uzayıdır, yani noktaları $u$, $v$ ve $u + v$'dir. @fig:rpp-fano, yedi vektörü Bölüm 1'deki Fano düzleminin üzerine, yedi doğrusunun her biri böyle bir üçlü olacak biçimde yerleştirir. Son ifade @exr:rpp-order-two alıştırmasının konusudur.
:::

::: figure fig:rpp-fano {fig=g2-rpp-fano width=0.45}
$\mathbf{P}^2(\mathbb{F}_2)$ olarak Fano düzlemi. Her nokta, üç ikili rakamla yazılmış, $\mathbb{F}_2^3$ içindeki sıfırdan farklı bir vektördür. Üç nokta ancak ve ancak vektörlerinin toplamı $0$ ise doğrusaldır: çember $011$, $101$ ve $110$ noktalarını içerir.
:::

Hangi sayılar projektif düzlemlerin mertebesidir? $\mathbf{P}^2(\mathbb{F}_q)$ sayesinde her $q$ asal kuvveti bir mertebedir. Richard Bruck ve Herbert Ryser 1949'da bir koşul ispatladılar [@bruck1949]. $n$ sayısının 4'e bölümünden kalan 1 ya da 2 olsun. Mertebesi $n$ olan bir düzlem varsa $n$ iki karenin toplamıdır. Bu yüzden mertebesi $6$ olan bir düzlem yoktur. $10$ mertebesi bu testi geçer ve Clement Lam'ın 1991'de bildirdiği uzun bir bilgisayar taraması, mertebesi $10$ olan bir düzlemin olmadığını gösterdi [@lam1991]. Mertebesi $12$ olan bir düzlemin olup olmadığı bilinmiyor.

## Afinden projektife ve geri

@def:rpp-point-at-infinity ile tanımlanan genişletilmiş düzlem, iki tür düzlemi birbirine bağlar.

::: theorem thm:rpp-affine-completion (Afin ve projektif düzlemler) {lean="none: the proof is long and is left to a later pass"}
1. Her afin düzlem $A$ için genişletilmiş düzlem $\bar{A}$ bir projektif düzlemdir. $A$'nın mertebesi $n$ ise $\bar{A}$'nın mertebesi $n$'dir.
2. $\ell$, bir $\Pi$ projektif düzleminin bir doğrusu olsun. $\ell$ üzerinde olmayan noktalar ve $\ell$'den farklı $m$ doğrularının bu noktalara kısıtlanmış hâlleri bir afin düzlem oluşturur ve onun genişletilmiş düzlemi $\Pi$'ye izomorftur.
:::

::: proof
(1) P1'i kontrol edelim. $A$'nın iki noktası $P$, $Q$, $\overline{PQ}$ doğrusu üzerindedir. $\bar{A}$'nın onlardan geçen başka bir doğrusu, $P$ ve $Q$'nun $m$ üzerinde olduğu bir $\bar{m}$ olurdu, yani $m = PQ$ olurdu. $A$'nın bir $P$ noktası ve bir paralellik sınıfı $c$, $c$ sınıfındaki ve $P$'den geçen $m$ doğrusunun $\bar{m}$'si üzerindedir. Paralellik aksiyomu gereğince böyle tek bir doğru vardır. Sonsuzdaki iki nokta yalnızca sonsuzdaki doğru üzerindedir, çünkü her $\bar{m}$'nin sonsuzdaki noktası tektir.

P2 için $\bar{\ell} \ne \bar{m}$ olsun. $\ell \parallel m$ ise yalnızca sınıflarında kesişirler. Değilse $A$'nın bir noktasında kesişirler ve sınıfları farklıdır. $\bar{\ell}$ doğrusu sonsuzdaki doğruyu yalnızca $\ell$'nin sınıfında keser. P3 için $X$, $Y$, $Z$, $A$'nın doğrusal olmayan üç noktası olsun. $Z$'den geçen $XY$'ye paralel doğru ile $Y$'den geçen $XZ$'ye paralel doğru bir $W$ noktasında kesişir, çünkü $XY$'ye ve $XZ$'ye paralel olan doğrular birbirine paralel olamaz. Kısa bir kontrol, $W$'nin $XY$, $XZ$, $YZ$ doğrularının hiçbirinin üzerinde olmadığını gösterir. $A$'nın mertebesi $n$ ise her doğrunun $n$ noktası vardır ve bir nokta daha kazanır, bu yüzden $\bar{A}$'nın mertebesi $n$'dir. Madde 2 @exr:rpp-affine-minus-line alıştırmasının konusudur.
:::

Sonlu afin düzlemler ve sonlu projektif düzlemler çiftler hâlinde gelir: mertebesi $n$ olan bir projektif düzlem, ancak ve ancak mertebesi $n$ olan bir afin düzlem varsa vardır.

::: example ex:rpp-moulton-plane (Moulton düzlemi)
Moulton düzleminin noktaları $\mathbb{R}^2$'nin noktalarıdır. Doğruları düşey doğrular ve eğimi $m \ge 0$ olan olağan doğrulardır. Eğimi negatif olan bir doğru, $x$ eksenini kestiği yerde kırılır: $m < 0$ ve her $a$ için, $y \ge 0$ iken $y = m(x - a)$, $y \le 0$ iken $y = (m/2)(x - a)$ koşullarını sağlayan noktaların kümesi bir doğrudur. Forest Ray Moulton 1902'de bunun bir afin düzlem olduğunu gösterdi [@moulton1902]. Genişletilmiş düzlemi bir projektif düzlemdir ve @thm:rpp-moulton onun hiçbir $F$ cismi için $\mathbf{P}^2(F)$ olmadığını gösterir.
:::

::: check chk:rpp-axioms
1. $\mathbf{P}^2(\mathbb{F}_5)$ düzleminin bir doğrusunda kaç nokta vardır ve düzlemde kaç nokta vardır?
2. @fig:rpp-fano içindeki resimde $100$ ve $011$ noktalarını hangi doğru içerir ve üçüncü noktası nedir?
3. Bir afin düzlemin $25$ noktası var. Genişletilmiş düzleminin kaç noktası ve kaç doğrusu vardır?
:::
