---
title: "Beş düzlem"
source: content/G7-algebraic-varieties/11-cubic-surfaces/03-cubs-planes.md
source_hash: "ffc48d97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir doğrudan geçen düzlemler

$S = V(F)$ pürüzsüz bir kübik yüzey olsun. @thm:grsm-lines-surfaces gereğince bir $l$ doğrusu içerir. $l$'den geçen bir $H$ düzlemi, @prop:cubs-plane-sections gereğince, $S$'yi $l$'de ve bir konikte keser. $H$'yi $l$ çevresinde döndürdüğümüzde konik değişir. Hangi düzlemler için konik bir doğru çiftidir?

$x, y, z, w$ koordinatlarını, $l$, $z = w = 0$ olacak biçimde seçelim. $l$ üzerinde $F = 0$ olduğundan $F$'nin her terimi $z$ ya da $w$ içerir. $x$ ve $y$'nin kuvvetlerine göre sıralayalım:
$$ F = ax^2 + bxy + cy^2 + dx + ey + f . $$ {#eq:cubs-sorted}
Burada $a, \dots, f \in k[z, w]$, $0$'dır ya da $a, b, c$'nin derecesi $1$, $d, e$'nin derecesi $2$ ve $f$'nin derecesi $3$ olan formlardır. $l$'den geçen düzlemler şu kümelerdir:
$$ H_{[\lambda : \mu]} = \{ [x : y : \lambda s : \mu s] \} , \qquad [\lambda : \mu] \in \mathbb{P}^1 , $$ {#eq:cubs-pencil}
ve $[x : y : s]$, $l$ doğrusu $s = 0$ olmak üzere, $H_{[\lambda : \mu]}$ içinde koordinatlardır. Kesit şudur:
$$ F(x, y, \lambda s, \mu s) = s \, (ax^2 + bxy + cy^2 + dxs + eys + fs^2) , $$ {#eq:cubs-section}
burada $a, \dots, f$ artık $(\lambda, \mu)$'deki değerleri gösterir. Parantez içindeki çarpan, $H_{[\lambda : \mu]}$'nün *artık koniğidir*.

::: lemma lem:cubs-conic (Bir konik ne zaman bir doğru çiftidir?) {lean="none: Mathlib does not have the criterion that a ternary quadratic form is a product of two linear forms exactly when this determinant vanishes, in every characteristic"}
$q = ax^2 + bxy + cy^2 + dxs + eys + fs^2$, katsayıları $k$ içinde olan bir form olsun ve şunu koyalım:
$$ \Delta(q) = 4acf + bde - ae^2 - cd^2 - fb^2 . $$ {#eq:cubs-delta}
O zaman ancak ve ancak $q$ iki doğrusal formun çarpımı ise $\Delta(q) = 0$'dır. Bu her karakteristikte geçerlidir.
:::

::: proof
*Koordinat değişikliği.* $q'$, $q$'dan, matrisi $M$ olan bir doğrusal yerine koymayla elde edilsin. O zaman $\Delta(q') = (\det M)^2\Delta(q)$ olur. Bu, $a, \dots, f$ ve $M$'nin elemanlarında, tam sayı katsayılı polinomlar arasında bir özdeşliktir. $\mathbb{Q}$ üzerinde geçerlidir, çünkü $2\Delta(q)$ şu simetrik matrisin determinantıdır:
$$ \begin{pmatrix} 2a & b & d \\ b & 2c & e \\ d & e & 2f \end{pmatrix} . $$ {#eq:cubs-hessian}
Demek ki her cisim üzerinde geçerlidir.

*Bir çarpım.* $q$ iki doğrusal formun çarpımı ise uygun koordinatlarda $q = xy$ ya da $q = ax^2$ olur. İki durumda da $\Delta(q) = 0$'dır.

*Karşıtı.* $\Delta(q) = 0$ olsun. $q$'nun ve üç türevinin $0$ olduğu bir $p$ noktası bulmak yeter. O zaman $p$'yi $[0 : 0 : 1]$'e taşırız. Orada $d = e = f = 0$'dır, dolayısıyla $q$ yalnızca $x$ ve $y$'de bir formdur ve $0$'dır ya da iki doğrusal formun çarpımıdır (@prop:pvar-line-hypersurface).

@eq:cubs-hessian matrisi $(x, y, s)$'yi $q$'nun üç türevine gönderir. $\operatorname{char} k \ne 2$ ise determinantı $0$'dır, dolayısıyla türevlerin $0$ olduğu bir $p$ noktası vardır. $2q = xq_x + yq_y + sq_s$ Euler formülü $q(p) = 0$ verir.

$\operatorname{char} k = 2$ olsun. $b = d = e = 0$ ise $q = ax^2 + cy^2 + fs^2$ bir doğrusal formun karesidir, çünkü $k$ karekökleri içerir. Değilse $p = [e : d : b]$ olsun. Üç türev, $by + ds$, $bx + es$, $dx + ey$, $p$'de $0$'dır. Ayrıca $q(e, d, b) = ae^2 + cd^2 + fb^2 + 3bde = \Delta(q) = 0$'dır.
:::

Artık konikler için $\Delta$, düzlemin bir fonksiyonudur. $a, \dots, f$'nin dereceleri gereğince, beş teriminin her biri $0$'dır ya da $\lambda$ ve $\mu$'de $5$ dereceli bir formdur. Örneğin $acf$'nin derecesi $1 + 1 + 3$, $bde$'nin derecesi $1 + 2 + 2$'dir. Demek ki $\Delta \ne 0$ ise $\Delta = 0$ olan en çok beş düzlem vardır. Aynı $l$ doğrusuyla başka koordinatlar, @lem:cubs-conic lemmasının ispatı gereğince, $\Delta$'yı yalnızca $\lambda, \mu$'deki bir doğrusal yerine koymayla ve bir sabit çarpanla değiştirir.

@fig:cubs-five-planes ispatlayacağımız şeyi gösterir.

::: definition def:cubs-tritangent (Üç teğetli düzlem)
Pürüzsüz bir $S$ kübik yüzeyini üç doğruda kesen bir düzleme $S$'nin bir **üç teğetli düzlem**i (tritangent plane) denir.
:::

::: lean def:cubs-tritangent
:::

Üç doğru aynı noktadan geçmiyorsa düzlem, bunların ikisinin kesiştiği üç noktada teğet düzlemdir. Adın nedeni budur.

::: theorem thm:cubs-five-planes (Bir doğrudan geçen beş düzlem) {lean="none: Mathlib has no tritangent planes of a smooth cubic surface with their parameters as zeros of a quintic, so this theorem has no statement there"}
$l$, pürüzsüz bir $S$ kübik yüzeyi üzerinde bir doğru olsun.

1. Tam beş tane üç teğetli düzlem, $H_1, \dots, H_5$, $l$'yi içerir. Bunların parametreleri $\Delta$'nın sıfırlarıdır ve her sıfır basittir.
2. $l_i$ ve $l_i'$, $S$'nin $H_i$ içindeki öteki iki doğrusu olsun. $l_1, l_1', \dots, l_5, l_5'$ on doğrusu birbirinden farklıdır, $l$'yi keserler ve $S$'nin $l$'yi kesen ve $l$'ye eşit olmayan her doğrusu bunlardan biridir.
3. $i \ne j$ ise $l_i$ ve $l_i'$; $l_j$ ile de $l_j'$ ile de kesişmez.
:::

::: proof
*Madde 1.* @lem:cubs-conic ve @prop:cubs-plane-sections gereğince $l$'den geçen üç teğetli düzlemler, $\Delta = 0$ olan düzlemlerdir. $\Delta$ formu $0$'dır ya da $\mathbb{P}^1$ içinde bir sıfırı vardır. Demek ki $\Delta = 0$ olan bir $H$ düzlemi vardır. Koordinatları, $H$, $w = 0$, yani $[\lambda : \mu] = [1 : 0]$ olacak biçimde seçelim. $\Delta$ içinde $\lambda^4\mu$'nün katsayısının $0$ olmadığını öne sürüyoruz. O zaman $\Delta \ne 0$'dır ve sıfır basittir. Bu, her sıfır için geçerli olduğundan beş sıfır vardır.

$H$ düzlemi $l$'yi ve $S$'nin iki doğrusunu daha, $m$ ve $n$'yi içerir. $H$ içinde $l$ doğrusu $z = 0$'dır. $F = F_H(x, y, z) + wQ$ yazalım. $\lambda = 1$ için $\mu^2$ modülünde, yani $z = 1$ ile ve $w^2$ modülünde hesap yapalım.

*Birinci durum: $l$, $m$, $n$ aynı noktadan geçmiyor.* O zaman $x$ ve $y$'yi, $H$ içinde $m$, $x = 0$ ve $n$, $y = 0$ olacak biçimde seçebiliriz. Bir sabite böldükten sonra $F = xyz + wQ$ olur. Demek ki $b_1$ bir sabit olmak üzere $b = z + b_1w$'dir ve $w$; $a$, $c$, $d$, $e$ ve $f$'yi böler. $\Delta$'nın $fb^2$ dışındaki her teriminin, $w$'nin böldüğü iki çarpanı vardır. Demek ki
$$ \Delta \equiv -f_1\lambda^4\mu \pmod{\mu^2} , $$
burada $f_1$, $F$'deki $z^2w$'nin katsayısıdır. $[0 : 0 : 1 : 0]$ noktası $S$ üzerindedir. Orada $F$'nin $x$, $y$, $z$'ye göre türevleri $0$, $w$'ye göre türevi ise $f_1$'dir. $F$ pürüzsüz olduğundan $f_1 \ne 0$'dır.

*İkinci durum: $l$, $m$, $n$ bir $p$ noktasından geçiyor.* $x$ ve $y$'yi, $p = [0 : 1 : 0 : 0]$ olacak ve $H$ içinde $m$, $x = 0$ ve $n$, $x = z$ olacak biçimde seçelim. O zaman $F = xz(x - z) + wQ$ olur. Demek ki $a = z + a_1w$ ve $d = -z^2 + w(\cdots)$'dır ve $w$; $b$, $c$, $e$ ve $f$'yi böler. $\Delta$'nın $w^2$ çarpanı olmayan biricik terimi $cd^2$'dir. Demek ki
$$ \Delta \equiv -c_1\lambda^4\mu \pmod{\mu^2} , $$
burada $c_1$, $F$'deki $y^2w$'nin katsayısıdır. $p$'de $F$'nin $x$, $y$, $z$'ye göre türevleri $0$, $w$'ye göre türevi ise $c_1$'dir. Demek ki $c_1 \ne 0$'dır.

*Madde 2.* İki $H_i$ ve $H_j$ düzleminin yalnızca $l$ ortaktır. Demek ki on doğru birbirinden farklıdır ve her biri, $l$ ile aynı düzlemde bulunduğundan, $l$'yi keser. $m \ne l$, $S$'nin $l$'yi kesen bir doğrusu olsun. $l$ ile $m$'nin $H$ düzlemi $S$'yi $l$'de, $m$'de ve üçüncü bir doğruda keser. Demek ki $H$, $H_i$'lerden biridir ve $m$, $l_i$ ya da $l_i'$'dür.

*Madde 3.* $l_i$ ile $l_j$'nin bir ortak noktası $H_i \cap H_j = l$ içindedir. O zaman $l$, $l_i$ ve $l_j$, $S$'nin aynı noktadan geçen üç doğrusudur. @prop:cubs-three-lines gereğince aynı düzlemde bulunurlar, ama $H_i \ne H_j$'dir. Öteki ikililer için de aynıdır.
:::

::: figure fig:cubs-five-planes {fig=g7-cubs-five-planes width=0.85}
Pürüzsüz bir kübik yüzeyin, ortada çizilmiş bir $l$ doğrusu ve onun beş tane üç teğetli düzlemi. Her düzlem yüzeyin iki doğrusunu daha içerir. Yüzeyin kendisi çizilmemiştir. Farklı düzlemlerdeki doğrular kesişmez.
:::

Demek ki $S$'nin her doğrusu tam on başka doğruyla kesişir.

::: example ex:cubs-fermat-planes (Fermat yüzeyinin bir doğrusu)
$\operatorname{char} k \ne 3$ ve $l$, Fermat yüzeyinin $x + y = z + w = 0$ doğrusu olsun. $y$ ve $w$ yerine $u = x + y$ ve $v = z + w$ kullanalım. $x^3 + y^3 = u(3x^2 - 3ux + u^2)$ olduğundan $u = \lambda s$, $v = \mu s$ düzleminin artık koniği, $x$, $z$, $s$ koordinatlarıyla, şudur:
$$ \lambda(3x^2 - 3\lambda xs + \lambda^2s^2) + \mu(3z^2 - 3\mu zs + \mu^2s^2) = 0 $$ {#eq:cubs-fermat-conic}
$a = 3\lambda$, $b = 0$, $c = 3\mu$, $d = -3\lambda^2$, $e = -3\mu^2$ ve $f = \lambda^3 + \mu^3$ ile şunu elde ederiz:
$$ \Delta = 36\lambda\mu(\lambda^3 + \mu^3) - 27\lambda\mu^4 - 27\lambda^4\mu = 9\lambda\mu(\lambda^3 + \mu^3) . $$
Bu formun beş basit sıfırı vardır: $\lambda = 0$, $\mu = 0$ ve $\omega^3 = 1$ olmak üzere $\lambda = -\omega\mu$. $\mu = 0$ düzlemi $z + w = 0$'dır. $l$'yi ve öteki iki $\omega \ne 1$ küpkökü için $x + \omega y = z + w = 0$ doğrularını içerir.
:::

$H$'nin $S$'yi üç farklı doğruda kestiğini bildikten sonra ispat, $S$'nin pürüzsüzlüğünü yalnızca tek bir noktadaki tek bir türev yoluyla kullanır. $S$'nin $l$ dışında bir tekil noktası varsa $\Delta$, $0$'dır ya da katlı bir sıfırı vardır (@exr:cubs-multiple-root).

::: check chk:cubs-planes
1. $l$, @ex:cubs-fermat-planes örneğindeki doğru olsun. $\operatorname{char} k \ne 2$ ise beş düzleminden hangileri için üç doğru aynı noktadan geçer?
2. $xyz = w^3$ yüzeyi $x = w = 0$ doğrusunu içerir. Bu doğru için $\Delta$ formunu hesaplayın. Sonuç ne söyler?
3. Üç teğetli bir düzlemde üç doğrunun ikisi eşit olabilir mi?
:::
