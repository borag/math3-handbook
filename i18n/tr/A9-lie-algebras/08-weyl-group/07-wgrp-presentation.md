---
title: "Bir sunum"
source: content/A9-lie-algebras/08-weyl-group/07-wgrp-presentation.md
source_hash: "11ce29e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Basit yansımalar $W$'yi üretir. Öteki bütün bağıntıların çıkması için, aralarındaki hangi bağıntıları bilmemiz gerekir?

## İki basit yansıma

$i \neq j$ için $m_{ij}$, $s_is_j$'nin $W$'deki mertebesi olsun ve $m_{ii} = 1$ olsun. $s_js_i = (s_is_j)^{-1}$'in mertebesi aynıdır, dolayısıyla $m_{ij} = m_{ji}$'dir. Onu $\langle\alpha_i, \alpha_j\rangle$ tam sayılarından buluruz.

$\theta$, $\alpha_i$ ile $\alpha_j$ arasındaki açı olsun. Her iki yansıma, $\alpha_i$'ye ve $\alpha_j$'ye ortogonal her vektörü sabit bırakır. $\alpha_i$ ile $\alpha_j$'nin düzleminde bunlar iki doğruya göre yansımadır ve doğrular da $\theta$ açısını oluşturur. Demek ki $s_is_j$, bu düzlemin, iki yönden birinde, $2\theta$ açılı bir dönmesidir. @lem:rsys-obtuse gereğince açı dar değildir. @prop:rsys-pairs gereğince $\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle = 4\cos^2\theta$; $0$, $1$, $2$ ya da $3$'tür. Bu, tabloyu verir.

| $\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle$ | $\theta$ | $2\theta$ | $m_{ij}$ |
| --- | --- | --- | --- |
| $0$ | $90^\circ$ | $180^\circ$ | $2$ |
| $1$ | $120^\circ$ | $240^\circ$ | $3$ |
| $2$ | $135^\circ$ | $270^\circ$ | $4$ |
| $3$ | $150^\circ$ | $300^\circ$ | $6$ |

$m_{ij} = 2$ için iki yansıma birbiriyle değişmelidir. Genel olarak $m = m_{ij}$ ile $(s_is_j)^m = e$ bağıntısı şunu söyler:
$$ \underbrace{s_is_js_i\cdots}_{m \text{ harf}} = \underbrace{s_js_is_j\cdots}_{m \text{ harf}} . $$ {#eq:wgrp-braid}
Gerçekten, $(s_is_j)^m$, $2m$ harfli, harfleri dönüşümlü bir kelimedir. Son $m$ harfinin tersleriyle birbiri ardına çarpın. $s_i^2 = s_j^2 = e$ olduğundan bu, @eq:wgrp-braid eşitliğinin sağ tarafını verir. Hesap başka hiçbir bağıntı kullanmaz, dolayısıyla bu bağıntıları sağlayan elemanların ürettiği her grupta geçerlidir.

$m_{ij} = 6$ değeri yalnızca $\alpha_i$ ve $\alpha_j$, $\Phi$'nin bir $G_2$ parçasının tabanı olduğunda ortaya çıkar. Bunu görmek için $a$ ve $b$, $\alpha_i$ ve $\alpha_j$ boyunca, $(a, b) = -\tfrac12\sqrt3$ olan birim vektörler olsun. Üçüncü bir basit kökün ikisine birden ortogonal olmadığını varsayın. Bunun $\alpha_j$'ye ortogonal olmadığını varsayabiliriz ve birim vektörü $c$ olsun. O zaman $(b, c) \leq -\tfrac12$ ve $(a, c) \leq 0$'dır. $v = \sqrt3a + 2b + c$ olsun. O zaman $(v, v) = 8 + 4\sqrt3(a, b) + 4(b, c) + 2\sqrt3(a, c) \leq 8 - 6 - 2 = 0$'dır, dolayısıyla $v = 0$'dır. Basit kökler bağımsız olduğundan bu olanaksızdır. $a$ ile $b$'nin yerleri değiştirilerek yapılan aynı hesap, $\alpha_i$'ye ortogonal olmayan bir basit kökü dışlar. Demek ki öteki bütün basit kökler $\alpha_i$'ye ve $\alpha_j$'ye ortogonaldir. Böyleleri varsa @prop:rsys-irreducible-base önermesinin ispatına göre $\Phi$ bir ortogonal birleşimdir ve parçalardan birinin tabanı $\alpha_i, \alpha_j$'dir. Açısından ötürü bu parça $G_2$'dir.

## Teorem

::: theorem thm:wgrp-presentation (Weyl grubunun bir sunumu) {lean="none: Mathlib does not show that the Weyl group of a root system is a Coxeter group"}
$s_1, \dots, s_\ell$, $\Phi$'nin bir tabanının basit yansımaları olsun. O zaman $W$'nin sunumu şudur:
$$ W \cong \langle x_1, \dots, x_\ell \mid (x_ix_j)^{m_{ij}} \text{ şunların her biri için: } 1 \leq i \leq j \leq \ell \rangle , $$ {#eq:wgrp-presentation}
ve $x_i$, $s_i$'ye karşılık gelir. Sayılar $m_{ii} = 1$'dir ve $i \neq j$ için $m_{ij}$ sayısı, $\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle$; $0$, $1$, $2$ ya da $3$ olduğunda sırasıyla $2$, $3$, $4$ ya da $6$'dır.
:::

$G$, sunumu bu olan grup (@def:pres-presentation) olsun ve $G$'nin üreteçleri için de $x_i$ yazın. $i = j$ olan bağıntı sözcüğü $x_i^2$'dir, dolayısıyla $x_i^{-1} = x_i$'dir ve $G$'nin her elemanı, $x_i$'lerdeki bir kelimenin çarpımıdır. Bir $a = (i_1, \dots, i_k)$ kelimesi için $X(a) = x_{i_1}\cdots x_{i_k} \in G$ olsun. Bağıntılar $W$'de $s_i$'ler için geçerlidir. Demek ki @thm:pres-universal teoremine dayanan von Dyck teoremi (@thm:pres-dyck) gereğince $\varphi(x_i) = s_i$ olan bir $\varphi : G \to W$ homomorfizması vardır. @thm:wgrp-generated gereğince örtendir. Birebir olduğunu göstermemiz gerekir.

::: proof
*Adım 1. $a$ ve $b$, $W$'nin aynı elemanının en kısa kelimeleri ise $X(a) = X(b)$'dir.* Bunun yanlış olduğunu varsayın. Harf sayısı $k$ olabildiğince küçük olan bir $a, b$ karşıt örneği seçin ve $w$ çarpım olsun. O zaman $k \geq 1$'dir. $w$'nin, son harfi aynı olan iki en kısa kelimesinin $X$'i aynıdır. Bunu görmek için son $i$ harfini atın. Geriye $ws_i$'nin, $k - 1$ harfli bir en kısa kelimeler çifti kalır ve $k$'nin seçimi gereği bunların $X$'leri aynıdır. Aynısı, ilk harfi aynı olan iki en kısa kelime için de geçerlidir.

$a = (i_1, \dots, i_k)$ olsun ve $j$, $b$'nin son harfi olsun. Şunu gösteririz:
$$ a' = (i_2, \dots, i_k, j) \text{ şunun en kısa bir kelimesidir: } w, \text{ ve } X(a') = X(b) \neq X(a) . $$ {#eq:wgrp-rotate}
$j$, $w$'nin en kısa bir kelimesinin son harfi olduğundan $\ell(ws_j) < \ell(w)$'dir, dolayısıyla $w\alpha_j$ negatiftir. @lem:wgrp-deletion lemmasının 1. maddesine göre $ws_j$, $a$'nın tek bir harfi atılmış hâlinin çarpımıdır. $j$'yi sona ekleyin: bu, $w$'nin $k$ harfli bir kelimesidir, dolayısıyla en kısa bir kelimedir. Son harfi $b$'ninkiyle aynıdır, dolayısıyla $X$'i $X(b)$'dir. Atılan harf birinci harf olmasaydı yeni kelimenin ilk harfi $a$'nınkiyle aynı olurdu ve $X$'i $X(a)$ olurdu. Bu, $X(a) \neq X(b)$ ile çelişir. Demek ki atılan harf $i_1$'dir ve yeni kelime $a'$'dür.

$i = i_k$ koyun. Şimdi $a', a$ da $k$ harfli bir karşıt örnektir ve $a$'nın son harfi $i$'dir. Demek ki ona @eq:wgrp-rotate uygulayabilir ve $X(a'') = X(a)$ olan $a'' = (i_3, \dots, i_k, j, i)$'yi elde ederiz. Sonraki çift $a'', a'$'dür ve $(i_4, \dots, i_k, j, i, j)$'yi verir. $k$ ve $k + 1$ adım sonra $a$'nın harfleri bitmiştir. Elimizde $i$ ve $j$'den oluşan, $k$ harfli, harfleri dönüşümlü iki kelime vardır. Biri $i$ ile, öteki $j$ ile biter. İkisi de $w$'nin en kısa kelimeleridir ve $X$'leri farklıdır. $a$ ve $b$'nin son harfi aynı olmadığından burada $i \neq j$'dir.

Harfleri dönüşümlü iki kelimenin $W$'deki çarpımı aynıdır. Birinci kelimenin ardından ters sırada gelen ikinci kelime, $2k$ harfli, çarpımı $e$ olan, harfleri dönüşümlü bir kelimedir. Demek ki $(s_is_j)^k = e$'dir ve $m_{ij}$, $k$'yi böler. $k > m_{ij}$ ise $k \geq 2m_{ij}$'dir ve harfleri dönüşümlü her iki kelime, çarpımı $e$ olan, yan yana $2m_{ij}$ harf içerir. Demek ki en kısa bir kelime değildir. Demek ki $k = m_{ij}$'dir. O zaman iki kelime, @eq:wgrp-braid eşitliğinin iki tarafıdır ya da ters sırada bu taraflardır. $G$'nin bağıntıları gereğince $X$'leri aynıdır; bu bir çelişkidir.

*Adım 2. Her $b$ kelimesi için, $W$'deki çarpımı aynı olan ve $X(a) = X(b)$ olan bir en kısa $a$ kelimesi vardır.* Harf sayısı $k$ üzerinden tümevarım kullanırız. $k = 0$ için $a = b$ alın. Son harfi $i$ olan $b = (b', i)$ olsun. Tümevarımla, çarpımı $b'$'nünkiyle aynı $w'$ olan ve $X(a') = X(b')$ olan bir en kısa $a'$ kelimesi vardır. $\ell(w's_i) = \ell(w') + 1$ ise $(a', i)$ en kısa bir kelimedir ve $X(a', i) = X(b)$'dir. Aksi hâlde $a$, $w's_i$'nin en kısa bir kelimesi olsun. $\ell(w') - 1$ harfi vardır. Demek ki $(a, i)$, $w'$'nün en kısa bir kelimesidir ve 1. adıma göre $X(a)x_i = X(a')$'dür. Demek ki $X(b) = X(a')x_i = X(a)x_i^2 = X(a)$'dır.

*Adım 3.* $g = X(b)$, $\varphi$'nin çekirdeğinde olsun. O zaman $b$ kelimesinin $W$'deki çarpımı $e$'dir. $e$'nin biricik en kısa kelimesi boş kelimedir. 2. adıma göre $g = X(b)$ boş çarpım olan $e$'dir. Demek ki $\varphi$ birebirdir.
:::

İspat, kök sistemini yalnızca bir yerde kullandı: değişim özelliğinde. 2. adım ayrıca her kelimenin, başka hiçbir şey olmadan, bağıntılarla kısaltılabileceğini gösterir.

## Örnekler

::: example ex:wgrp-rotate (İki kelime çifti üzerinde 1. adım)
1\. adımın, $a$ ve $b$'den yeni bir kelimeye götüren ilk hamlesini izleriz.

$A_2$'de $a = (1, 2, 1)$ ve $b = (2, 1, 2)$ alın; demek ki $j = 2$'dir. O zaman $ws_2 = s_1s_2s_1s_2 = s_2s_1$, $a$'nın ilk harfi atılmış hâlinin çarpımıdır. $2$'yi sona ekler ve @eq:wgrp-rotate biçimindeki $a' = (2, 1, 2)$'yi elde ederiz. Her iki kelime, $k = m_{12} = 3$ harfle, zaten harfleri dönüşümlüdür. Demek ki $x_1x_2x_1 = x_2x_1x_2$ bağıntısı gereğince $X$'leri aynıdır.

$A_3$'te $a = (2, 1, 3)$ ve $b = (2, 3, 1)$ alın; demek ki $j = 1$'dir. O zaman $ws_1 = s_2s_1s_3s_1 = s_2s_3$, $a$'nın ikinci harfi atılmış hâlinin çarpımıdır. $1$'i sona ekler ve $(2, 3, 1)$ kelimesini elde ederiz. İlk harfi $a$'nınkiyle, son harfi $b$'ninkiyle aynıdır. Daha kısa kelimeler için 1. adım geçerlidir, dolayısıyla $X$'i hem $X(a)$'ya hem $X(b)$'ye eşittir. Bu, ispatın bir karşıt örnek için dışladığı durumdur. Bu çiftte tek bir bağıntı yeter: $x_1x_3 = x_3x_1$.
:::

::: example ex:wgrp-presentation-a2 ($A_2$ ve düzlem)
$A_2$ için sunum $\langle x_1, x_2 \mid x_1^2, x_2^2, (x_1x_2)^3\rangle$'tür. $r = x_1x_2$ ve $s = x_2$ ile bu, dihedral grubun @prop:pres-dihedral önermesindeki $\langle r, s \mid r^3, s^2, (sr)^2\rangle$ sunumu olur. Burada $x_1 = rs$'dir ve $x_1^2 = (rs)^2$, $(sr)^2$'ye eşleniktir. @fig:wgrp-cayley-a2 içindeki resimde $(x_1x_2)^3$ bağıntısı altıgenin çevresinde tek bir turdur. $B_2$ ve $G_2$ için $3$ üssü $4$ ve $6$ olur ve mertebesi $8$ ve $12$ olan dihedral grupları elde ederiz (@exr:pres-two-reflections).
:::

::: example ex:wgrp-presentation-an (Simetrik grup)
$A_n$ için bağıntılar $x_i^2$, $(x_ix_{i+1})^3$ ve $j \geq i + 2$ için $(x_ix_j)^2$'dir. Teoreme göre bu, $x_i$, $i$ ve $i + 1$ komşularının yer değiştirmesi olmak üzere, $S_{n+1}$'in bir sunumudur. İkinci tür bağıntı $x_ix_{i+1}x_i = x_{i+1}x_ix_{i+1}$ der, üçüncüsü ise birbirinden uzak yer değiştirmelerin birbiriyle değişmeli olduğunu söyler.
:::

Bir sunum, homomorfizmaları tanımlamayı kolaylaştırır. $s_i$ üreteçlerinden bir $H$ grubuna giden bir dönüşüm ancak ve ancak görüntüler bağıntıları sağlıyorsa bir $W \to H$ homomorfizmasına genişler (@thm:pres-dyck). Örneğin $H = \{1, -1\}$ alın ve her $s_i$'yi $-1$'e gönderin. Bütün $m_{ij}$ üsleri çift sayıda harfle ortaya çıkar, dolayısıyla bağıntılar geçerlidir. Homomorfizma $w \mapsto (-1)^{\ell(w)} = \det w$'dir.

Sunumu bu biçimde olan gruplar, $m_{ij} = m_{ji}$ olan herhangi $m_{ij} \geq 2$ sayıları için anlamlıdır ve bağıntıların bazıları bulunmayabilir de. Bunların sonlu olması gerekmez ve genel olarak bizim anlamımızda bir kök sistemleri yoktur. Geometrik grup teorisi cildi olan G25 bunları ele alır. Mertebesi $2$ olan elemanların ürettiği gruplar arasında onları değişim özelliği karakterize eder.

::: check chk:wgrp-presentation
1. $B_3$ için ve $D_4$ için bütün $m_{ij}$'leri yazın.
2. Hangi $W(B_2) \to \{1, -1\}$ homomorfizmaları vardır? $A_2$ için hangileri vardır?
3. $x_1x_3x_2x_3x_2$ kelimesini kısaltmak için $S_4$'ün bağıntılarını kullanın.
:::
