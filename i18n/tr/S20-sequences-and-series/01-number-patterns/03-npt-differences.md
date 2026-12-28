---
title: "Farklar"
source: content/S20-sequences-and-series/01-number-patterns/03-npt-differences.md
source_hash: "ac92205b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir örüntünün kuralını bulmak için her terimden sonrakine olan adımlara bakın. Bu kısımda bu adımlardan yeni bir dizi yaparız ve bu adımların formül hakkında ne söylediğini ispatlarız.

## Farklar dizisi

::: definition def:npt-differences (Farklar)
$a_1, a_2, a_3, \dots$ bir dizi olsun. Bu dizinin **farklar dizisi**, şu eşitlikle tanımlanan $d_1, d_2, d_3, \dots$ dizisidir:
$$ d_n = a_{n+1} - a_n. $$
$(d_n)$ dizisinin farkları, $(a_n)$ dizisinin **ikinci farklar**ıdır.
:::

Bir tablo farkları iyi gösterir. Terimleri bir satıra yazın. Her farkı, onu oluşturan iki terimin arasına ve altına yazın. @fig:npt-table bunu açılış sorusundaki karoların sayıları için yapıyor.

::: figure fig:npt-table {fig=s20-npt-table width=0.85}
$1, 5, 13, 25, 41, 61$ karo sayılarının fark tablosu. Alt satırdaki her sayı, üst satırda sağındaki sayıdan solundaki sayının çıkarılmasıyla bulunur. Birinci farklar 4'er artar ve bütün ikinci farklar 4'tür.
:::

Karo sayılarının birinci farkları $4, 8, 12, 16, 20$, ikinci farkları ise hep 4'tür. $k$ terimli sonlu bir listenin $k - 1$ farkı ve $k - 2$ ikinci farkı vardır. Tablonun her satırı, üstündeki satırdan bir yer daha kısadır.

@fig:npt-rises farkları bir grafikte gösteriyor. $d_n$ farkı, $n$ konumundaki noktadan $n + 1$ konumundaki noktaya olan yükselmedir. $3n + 1$ için bütün yükselmeler 3'tür. $n^2$ için yükselmeler $3, 5, 7, 9, 11$'dir ve her adımda 2 artar.

::: figure fig:npt-rises {fig=s20-npt-rises width=1}
Yükselme olarak farklar. (a) $3n + 1$ dizisinin noktaları her adımda 3 yükselir. (b) $n^2$ dizisinin noktaları 3, 5, 7, 9 ve 11 yükselir, bu yüzden ikinci farkların hepsi 2'dir.
:::

## Sabit farklar

Bütün farklar aynı sayıysa formül doğrusaldır.

::: proposition prop:npt-linear (Sabit farklar)
$(a_n)$ bir dizi ve $d$ bir sayı olsun. Bütün $a_{n+1} - a_n$ farkları, ancak ve ancak her $n \ge 1$ için şu eşitlik sağlanıyorsa $d$'ye eşittir:
$$ a_n = a_1 + (n - 1)d \quad \text{koşul: } n \ge 1. $$
:::

::: proof
Önce her $n$ için $a_n = a_1 + (n - 1)d$ olsun. O zaman
$$ a_{n+1} - a_n = \left(a_1 + nd\right) - \left(a_1 + (n - 1)d\right) = d. $$

Şimdi bütün farkların $d$ olduğunu varsayalım. $a_n$'yi, ilk terim artı $a_n$'ye kadar olan adımlar olarak yazın:
$$ a_n = a_1 + (a_2 - a_1) + (a_3 - a_2) + \dots + (a_n - a_{n-1}). $$
Bu doğrudur, çünkü sağ tarafta $a_1$'den $a_{n-1}$'e kadar her terim bir kez eklenir ve bir kez çıkarılır. Yalnızca $a_n$ kalır. $n - 1$ parantez vardır ve her biri $d$'dir. Böylece $a_n = a_1 + (n - 1)d$ olur.
:::

$a_1 + (n - 1)d$ formülü $dn + (a_1 - d)$ biçimindedir, yani $p = d$ olan $pn + q$ doğrusal formülüdür. Ters yönde, $pn + q$ dizisinin farkları hep $p$'dir. Demek ki bir dizinin farkları ancak ve ancak formülü doğrusalsa sabittir ve noktaların eğimi farktır. Bölüm 2 bu dizileri, yani aritmetik dizileri inceler (@thm:ari-linear).

## Sabit ikinci farklar

Karelerin ikinci farkları 2'dir. Şimdi her ikinci dereceden formülün ikinci farklarının sabit olduğunu gösteriyoruz.

::: proposition prop:npt-quadratic (İkinci dereceden bir formülün farkları)
$p$, $q$ ve $r$ sayılar olsun ve $a_n = pn^2 + qn + r$ olsun. O zaman şu eşitlik geçerlidir:
$$ a_{n+1} - a_n = 2pn + p + q, $$
ayrıca $(a_n)$ dizisinin her ikinci farkı $2p$'dir.
:::

::: proof
$(n + 1)^2 = n^2 + 2n + 1$ açılımını kullanırız:
$$ a_{n+1} - a_n = p(n^2 + 2n + 1) + q(n + 1) + r - (pn^2 + qn + r) = 2pn + p + q. $$
Bu, $n$ cinsinden eğimi $2p$ olan doğrusal bir formüldür. @prop:npt-linear gereğince bu dizinin farklarının hepsi $2p$'dir.
:::

Asıl işe yarayan kısım karşıtıdır. Bir tabloyu formüle çevirir.

::: theorem thm:npt-second (Sabit ikinci farklar)
$(a_n)$, bütün ikinci farkları $s$ sayısına eşit olan bir dizi olsun. O zaman öyle $q$ ve $r$ sayıları vardır ki her $n \ge 1$ için şu eşitlik sağlanır:
$$ a_n = \frac{s}{2}\,n^2 + qn + r \quad \text{koşul: } n \ge 1. $$
:::

::: proof
$b_n = a_n - \frac{s}{2}n^2$ olsun. $(b_n)$ dizisinin bir farkı, $(a_n)$ dizisinin bir farkından $\left(\frac s2 n^2\right)$ dizisinin bir farkının çıkarılmasıdır, çünkü
$$ b_{n+1} - b_n = \left(a_{n+1} - a_n\right) - \left(\tfrac s2 (n + 1)^2 - \tfrac s2 n^2\right). $$
Aynı nedenle $(b_n)$ dizisinin bir ikinci farkı, $(a_n)$ dizisinin bir ikinci farkından $\left(\frac s2 n^2\right)$ dizisinin bir ikinci farkının çıkarılmasıdır. Birincisi varsayımımız gereği $s$'dir, ikincisi @prop:npt-quadratic gereğince $2 \cdot \frac s2 = s$'dir. Böylece $(b_n)$ dizisinin bütün ikinci farkları 0'dır.

İkinci farkların 0 olması, $(b_n)$ dizisinin bütün birinci farklarının aynı sayı olması demektir. Bu sayıya $e$ deyin. @prop:npt-linear gereğince $b_n = b_1 + (n - 1)e = en + (b_1 - e)$ olur. Böylece $a_n = \frac s2 n^2 + en + (b_1 - e)$ ve $q = e$, $r = b_1 - e$ alırız.
:::

İspat aynı zamanda bir yöntemdir. Terimlerden $\frac s2 n^2$'yi çıkarın ve geriye kalanın doğrusal kuralını bulun.

::: example ex:npt-tiles (Açılıştaki karolar)
Karo sayıları $1, 5, 13, 25, 41, \dots$ ve ikinci farkları 4'tür. İkinci farkların 4 kalmaya devam ettiğini varsayın. Formülü ve 100. şekildeki karo sayısını bulun.

Burada $s = 4$ olduğu için $2n^2$'yi çıkarırız. $a_n - 2n^2$ sayıları $1 - 2 = -1$, $5 - 8 = -3$, $13 - 18 = -5$ ve $25 - 32 = -7$'dir. Farklarının hepsi $-2$'dir, bu yüzden $a_n - 2n^2 = -1 + (n - 1)(-2) = -2n + 1$ olur. Böylece
$$ a_n = 2n^2 - 2n + 1, \qquad a_{100} = 20\,000 - 200 + 1 = 19\,801. $$
:::

Örnek, ikinci farkların 4 kaldığını varsaydı. Karolar için formülü bir resimle ispatlayabiliriz. $n$. şekildeki karoları satranç tahtası gibi boyayın. Dört köşe karosuyla aynı renkteki karolar, her satırında $n$ karo olan, $n$ satırlık eğik bir kare oluşturur. Öbür renkteki karolar, her satırında $n - 1$ karo olan, $n - 1$ satırlık eğik bir kare oluşturur. Böylece $n$. şekilde her $n$ için $n^2 + (n - 1)^2 = 2n^2 - 2n + 1$ karo vardır.

İkinci bir yöntem üç terim ve üç bilinmeyen kullanır. $a_n = pn^2 + qn + r$ iken ilk üç terim üç denklem verir.

::: example ex:npt-system
İkinci dereceden bir formülü olan bir dizi $3, 8, 15, \dots$ ile başlıyor. Formülü bulun.

$p + q + r = 3$, $4p + 2q + r = 8$ ve $9p + 3q + r = 15$ olmalıdır. İkinci denklemden birinciyi, üçüncüden ikinciyi çıkarın: $3p + q = 5$ ve $5p + q = 7$. Yeniden çıkarın: $2p = 2$, yani $p = 1$. O zaman $q = 2$ ve $r = 0$ olur. Formül $a_n = n^2 + 2n$'dir ve $a_4 = 24$'tür.
:::

@ex:npt-system içindeki çıkarmalar, tablonun farklarının başka bir biçimde görünmesidir: $5$ ve $7$ birinci farklardır, $2 = 2p$ ise ikinci farktır.

::: pitfall pit:npt-constant-check (Satırın tamamına bakın)
$1, 2, 4, 8, 16, \dots$ dizisinin farkları $1, 2, 4, 8, \dots$ olur, yani aynı sayılar yeniden çıkar. İkinci farklar da $1, 2, 4, \dots$ olur ve tablonun hiçbir satırı sabit değildir. Bu yüzden 2'nin kuvvetlerine hiçbir ikinci dereceden formül uymaz. @thm:npt-second teoremini kullanmadan önce, ikinci farklar satırının yalnızca ilk iki sayısının değil, tamamının sabit olduğunu kontrol edin.
:::

::: check chk:npt-differences
1. $2, 7, 14, 23, 34$ dizisinin farklarını ve ikinci farklarını yazın.
2. İkinci farkları aynı kalıyorsa, 1. sorudaki dizinin formülünü bulun.
3. Bir dizinin farklarının hepsi $-4$ ve $a_1 = 30$. $a_n$ ve $a_{20}$ değerlerini bulun.
4. $a_n = 5n^2 - n + 7$ dizisinin ikinci farklarını tablo kullanmadan hesaplayın.
:::
