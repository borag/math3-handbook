---
title: Dört renkli sonsuz bir harita
source: content/F8-model-theory/02-compactness-uses/01-cpct-opening.md
source_hash: "762703b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çizgeler hakkında birkaç sözcük yeter. Bir *çizge*, köşelerden oluşan bir $V$ kümesi ile bir ayrıtlar kümesidir; bir ayrıt, farklı köşelerden oluşan bir $\{v, w\}$ ikilisidir. $W \subseteq V$ için $W$ üzerindeki *üretilmiş alt çizgenin* köşeleri $W$, ayrıtları da $W$'nin köşeleri arasındaki bütün ayrıtlardır. $k \geq 1$ olsun. Bir *$k$ renkle boyama*, her ayrıtın iki ucunun rengi farklı olacak biçimde her köşeye $1, \dots, k$ renklerinden birini verir.

## Örüntüsü olan üç çizge

::: example ex:cpct-grids (Bir yol ve iki ızgara)

1. Sonsuz yolun köşeleri $\mathbb{Z}$, ayrıtları $\{n, n + 1\}$'dir. Çift sayıları 1 ile, tek sayıları 2 ile boyayın. Bu, 2 renkle bir boyamadır.
2. Sonsuz ızgaranın köşeleri $\mathbb{Z}^2$'dir ve $(x, y)$, $(x + 1, y)$ ile ve $(x, y + 1)$ ile birleştirilir. $x + y$'nin paritesi 2 renkle bir boyamadır, çünkü her ayrıt boyunca değişir.
3. Her kareye bir köşegen ekleyin: $(x, y)$'yi $(x + 1, y + 1)$ ile de birleştirin. Şimdi $(0, 0)$, $(1, 0)$ ve $(1, 1)$ birbirleriyle birleşiktir, dolayısıyla iki renk yetmez. $x + y$'nin 3 ile bölümünden kalan 3 renkle bir boyamadır, çünkü ayrıtlar boyunca $x + y$ 1 ya da 2 artar.
:::

Burada her köşenin rengini bir formül verir. Örüntüsü olmayan bir çizge için bir formül umamayız. Yalnızca sonlu üretilmiş alt çizgelerin boyamaları olduğunu varsayarız.

## Sonlu parçalardan bütüne

::: theorem thm:cpct-de-bruijn-erdos (De Bruijn ve Erdős)
$k \geq 1$ olsun ve $G$, köşelerinin kümesi herhangi bir $V$ kümesi olan bir çizge olsun. $G$'nin her sonlu üretilmiş alt çizgesinin $k$ renkle bir boyaması varsa $G$'nin de $k$ renkle bir boyaması vardır.
:::

::: proof
$V$ boşsa boyanacak bir şey yoktur. $V$ boş olmasın.

*Adım 1, yeni semboller.* Her $v$ köşesi için bir $c_v$ sabiti ve tekli $P_1, \dots, P_k$ yüklemlerini alın. $P_i(c_v)$'yi “$v$'nin rengi $i$'dir” diye okuyun.

*Adım 2, cümleler.* $\Sigma$ şu cümleleri içersin:

- her $v$ köşesi için $P_1(c_v) \vee \dots \vee P_k(c_v)$;
- her $\{v, w\}$ ayrıtı ve her $i \leq k$ için $\neg (P_i(c_v) \wedge P_i(c_w))$.

*Adım 3, sonlu bir parça.* $\Sigma$'nın sonlu bir parçası yalnızca sonlu sayıda köşenin sabitlerini içerir. $W$, bunların hepsini içeren, boş olmayan sonlu bir küme olsun.

*Adım 4, sonlu parçanın bir modeli.* $W$ üzerindeki üretilmiş alt çizgenin $k$ renkle bir boyamasını alın. Evren $V$, $c_v$'nin değeri $v$, $P_i$ de $W$'nin rengi $i$ olan köşelerinin kümesi olsun. Sonlu parçanın cümleleri yalnızca $W$'nin köşelerinden söz eder ve orada doğrudurlar.

Kompaktlık gereğince (@thm:lsk-compactness) $\Sigma$'nın bir $\mathfrak{M}$ modeli vardır. $v$ köşesine, $\mathfrak{M} \models P_i(c_v)$ olan en küçük $i$'yi verin. Birinci türden cümleler gereğince böyle bir $i$ vardır. İkinci tür gereğince bir ayrıtın iki ucu hiçbir zaman aynı $i$'yi almaz. Demek ki bu, $G$'nin $k$ renkle bir boyamasıdır.
:::

$\mathfrak{M}$ modelinin köşe olmayan elemanları olabilir. Biz yalnızca $c_v$ adlarına bakarız ve her köşenin bir adı vardır.

Dilin $\lvert V \rvert$ tane sabiti vardır ve $V$ sayılamazsa dil de sayılamazdır. Kompaktlık teoremi buna izin verir.

F2 sayılabilir durumu önerme değişkenleriyle ele alır (@ex:psc-four-colors) ve @exr:psc-de-bruijn-erdos genel durumu sorar. $P_i(c_v)$ cümleleri değişkenlerin işini görür. Kısım 2.4'ten başlayarak niceleyicili cümlelere ihtiyacımız olacak ve o zaman önermeler mantığı yetmez.

## Harita

Şimdi $G$, @fig:cpct-opening içindeki gibi, düzleme kesişme olmadan çizilmiş olsun. O zaman her sonlu üretilmiş alt çizge de kesişme olmadan çizilmiştir. *Dört renk teoremi*, bu türden her sonlu çizgenin 4 renkle bir boyaması olduğunu söyler [@appel1977; @robertson1997]. Çok bilgisayar çalışması içeren uzun bir ispatı vardır ve teoremi oradan ispatsız alıyoruz. $k = 4$ ile @thm:cpct-de-bruijn-erdos açılıştaki soruyu cevaplar: sonsuz çizgenin 4 renkle bir boyaması vardır. Bu bölümün başka hiçbir sonucu dört renk teoremini kullanmaz.

## Sonluluk nerede devreye girer

Teorem sonsuz sayıda renk için yanlıştır. $V$ sayılamaz olsun ve herhangi iki köşeyi birleştirin. Her sonlu üretilmiş alt çizge $\mathbb{N}$'den renklerle boyanabilir. Bütün çizgenin $\mathbb{N}$'den renklerle bir boyaması, $V$'den $\mathbb{N}$'ye birebir bir dönüşüm olurdu ve böyle bir dönüşüm yoktur. İspat Adım 2'de bozulur. “$v$'nin rengi $0, 1, 2, \dots$ renklerinden biridir” koşulu sonsuz sayıda formülün tikel evetlemesi olurdu ve bu, birinci mertebeden bir cümle değildir.

::: check chk:cpct-opening

1. İspat bir üçgen ve $k = 3$ için kaç cümle yazar?
2. $\Sigma$'nın bir modelinde $P_i$ ve $P_j$ ayrık olmak zorunda mıdır? İspat bunu nerede ele alır?
3. Bir çizgenin her sonlu üretilmiş alt çizgesinin 3 renkle bir boyaması var, ama bunlardan birinin 2 renkle boyaması yok. Teorem bütün çizge hakkında ne söyler?
:::
