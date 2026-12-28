---
title: Komütatörler
source: content/A15-finite-group-theory/02-p-groups/02-pgrp-commutators.md
source_hash: "21343480"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grupta $xy$ ve $yx$ çarpımları farklı olabilir. $[x, y] = xyx^{-1}y^{-1}$ komütatörü bu farktır, çünkü $xy = [x, y]\,yx$ olur. Bir $p$-grubunda bu fark kesin bir anlamda küçüktür: bir komütatör, içine konan elemanlardan bir katman aşağıda bulunur. Bunu kullanmak için komütatörlerle hesap kurallarına ihtiyacımız vardır.

## Kurallar

::: lemma lem:pgrp-commutator-rules (Bir komütatörün içindeki çarpımlar) {lean="none: a calculation in any group"}
Bir grubun bütün $x, y, z$ elemanları için aşağıdaki özdeşlikler geçerlidir.
$$
[y, x] = [x, y]^{-1}, \qquad [xy, z] = x[y, z]x^{-1} \cdot [x, z], \qquad [x, yz] = [x, y] \cdot y[x, z]y^{-1} .
$$
:::

::: proof
Birinci özdeşlik açıktır. İkincisi için sağ tarafı açık yazın:
$$
x\,(yzy^{-1}z^{-1})\,x^{-1} \cdot xzx^{-1}z^{-1} = xyzy^{-1}x^{-1}z^{-1} = [xy, z] .
$$
Üçüncüsü ilk ikisinden ya da aynı hesapla çıkar.
:::

Demek ki komütatör neredeyse çift doğrusal bir dönüşümdür. Tek bozucu etken $x$ ve $y$ ile eşlemelerdir ve bunlar daha küçük bir alt grup modülünde kaybolur. Sıradaki özdeşlik, $AB - BA$ ile matrislerde Jacobi özdeşliğinin oynadığı rolü oynar. P. Hall ile Witt'in adlarını taşır.

::: lemma lem:pgrp-hall-witt (Hall ve Witt özdeşliği) {lean="none: a calculation in any group, which the tactic group of Mathlib can do"}
Bir grubun bütün $x, y, z$ elemanları için
$$
x\,[y, [x^{-1}, z]]\,x^{-1} \cdot z\,[x, [z^{-1}, y]]\,z^{-1} \cdot y\,[z, [y^{-1}, x]]\,y^{-1} = 1 .
$$
:::

::: proof
Plan, üç çarpanın her birini, birinin $v$'si bir sonrakinin $u$'su olacak biçimde bir $uv^{-1}$ olarak yazmaktır. $f(x, y, z) = xyx^{-1}zx$ olsun. $[x^{-1}, z] = x^{-1}zxz^{-1}$ ile birinci çarpan
$$
x \cdot y\,(x^{-1}zxz^{-1})\,y^{-1}\,(zx^{-1}z^{-1}x) \cdot x^{-1} = (xyx^{-1}zx)\,(z^{-1}y^{-1}zx^{-1}z^{-1}) = f(x, y, z)\, f(z, x, y)^{-1} .
$$
Son adım için $f(z, x, y) = zxz^{-1}yz$'nin tersini alın. İkinci çarpan, birincisinde $x, y, z$ yerine $z, x, y$ konulunca ortaya çıkar. Demek ki $f(z, x, y)\,f(y, z, x)^{-1}$'dir. Aynı biçimde üçüncüsü $f(y, z, x)\,f(x, y, z)^{-1}$'dir. Üçünün çarpımı 1'dir.
:::

## Alt grupların komütatörleri

$H$ ve $K$ alt grupları için $[H, K]$, $h \in H$ ve $k \in K$ olan bütün $[h, k]$'lerin ürettiği alt grup olsun. Birinci kural gereğince $[H, K] = [K, H]$'dir. $H$ ve $K$, $G$'de normalse $[H, K]$ de normaldir, çünkü $[h, k]$'nin bir eşleniği eşleniklerin komütatörüdür.

::: lemma lem:pgrp-three-subgroups (Üç alt grup lemması) {lean="none: Mathlib has a version with trivial commutators, and the tie is not made yet"}
$A, B, C$, $G$'nin alt grupları olsun ve $N \trianglelefteq G$ olsun. $[A, [B, C]]$, $[B, [C, A]]$, $[C, [A, B]]$ gruplarından ikisi $N$'nin içindeyse üçüncüsü de içindedir.
:::

Bu, **üç alt grup lemması**dır (three subgroups lemma). Üç grup, $A$, $B$ ve $C$'nin devirli bir değiştirilmesiyle birbirinden ortaya çıkar, bu yüzden bir durumu ele almak yeter.

::: proof
İlk iki grubun $N$'nin içinde olduğunu varsayalım. @lem:pgrp-hall-witt içinde $x \in B$, $y \in A$ ve $z \in C$ alın. Birinci çarpan $[A, [B, C]]$'nin bir elemanının, ikinci çarpan $[B, [C, A]]$'nın bir elemanının eşleniğidir. İkisi de $N$'dedir. Demek ki üçüncü çarpan $N$'dedir ve dolayısıyla $[z, [y^{-1}, x]] \in N$ olur.

Bu, $z$'nin $G/N$ içindeki sınıfının $[y^{-1}, x]$'in sınıfıyla değişmeli olduğunu söyler. $y \in A$ ve $x \in B$ olan $[y^{-1}, x]$ elemanları $[A, B]$'yi üretir. Demek ki $z$'nin sınıfı, $[A, B]$'nin her elemanının sınıfıyla değişmelidir ve $[C, [A, B]] \le N$ olur.
:::

Lemmanın alt gruplardan söz etmesinin nedeni son adımdır. Özdeşlik yalnızca bir üreteçle olan komütatörleri verir, geri kalanını bir elemanın merkezleyeni yapar.

A3'teki [[lower-central-series|alt merkezî seriyi]] hatırlayın: $\gamma_1(G) = G$ ve $\gamma_{i+1}(G) = [G, \gamma_i(G)]$. $\gamma_{c+1}(G) = 1$ ve $\gamma_c(G) \ne 1$ ise bir grup, sınıfı $c$ olan nilpotent bir gruptur. Grup açıkça belliyse $\gamma_i$ yazarız.

::: theorem thm:pgrp-lower-central (Alt merkezî seride komütatörler) {lean="none: not in Mathlib in this form"}
Her $G$ grubu ve bütün $i, j \ge 1$ için $[\gamma_i(G), \gamma_j(G)] \le \gamma_{i+j}(G)$ olur.
:::

::: proof
Bütün $j$'ler için aynı anda, $i$ üzerine tümevarım kullanalım. $i = 1$ için bu, $\gamma_{j+1}$'in tanımıdır. İfadenin $i$ için geçerli olduğunu varsayalım. $[\gamma_j, \gamma_{i+1}] = [\gamma_j, [G, \gamma_i]]$'nin $N = \gamma_{i+j+1}$'in içinde olduğunu göstermek istiyoruz. @lem:pgrp-three-subgroups gereğince öbür iki gruba bakmak yeter. Tümevarımla
$$
[G, [\gamma_i, \gamma_j]] \le [G, \gamma_{i+j}] = \gamma_{i+j+1}, \qquad [\gamma_i, [\gamma_j, G]] = [\gamma_i, \gamma_{j+1}] \le \gamma_{i+j+1} .
$$
:::

::: example ex:pgrp-derived-length (Türetilmiş seri çok daha kısadır)
$G^{(0)} = G$ ve $G^{(k+1)} = [G^{(k)}, G^{(k)}]$ olsun. Teorem, tümevarımla $G^{(k)} \le \gamma_{2^k}$ verir: $k$ için geçerliyse $G^{(k+1)} \le [\gamma_{2^k}, \gamma_{2^k}] \le \gamma_{2^{k+1}}$ olur. Demek ki sınıfı $c < 2^k$ olan bir grupta $G^{(k)} = 1$'dir. Komütatör alt grubu değişmeli olmayan bir grubun sınıfı en az 4'tür. Mertebesi $2^{10}$ olan $U_5(\mathbb{F}_2)$ birim üst üçgensel grubu böyle bir gruptur. @exr:pgrp-unitriangular gereğince sınıfı 4'tür.
:::

Serinin adımlarının ne kadar büyük olabileceğini de bilmemiz gerekir. Kurallar, komütatörün çarpan grupları üzerinde çift doğrusal olduğunu gösterir.

::: lemma lem:pgrp-lower-factors (Alt merkezî çarpanların üreteçleri) {lean="none: not in Mathlib"}
$(x\gamma_2, y\gamma_{i+1}) \mapsto [x, y]\gamma_{i+2}$ dönüşümü $G/\gamma_2 \times \gamma_i/\gamma_{i+1}$ üzerinde iyi tanımlıdır ve iki değişkeninde de toplamsaldır. Değerleri $\gamma_{i+1}/\gamma_{i+2}$'yi üretir. Özellikle $G$, $x$ ve $y$ tarafından üretiliyorsa $\gamma_2/\gamma_3$, $[x, y]$'nin sınıfı tarafından üretilir.
:::

::: proof
$x, x' \in G$ ve $y, y' \in \gamma_i$ olsun. @lem:pgrp-commutator-rules gereğince $[xx', y] = x[x', y]x^{-1}[x, y]$'dir. $[x', y]$ elemanı $\gamma_{i+1}$'dedir ve bir eşleme onu yalnızca $\gamma_{i+2}$'deki bir çarpan kadar değiştirir. Demek ki $[xx', y]$ ile $[x, y][x', y]$'nin sınıfı aynıdır. Aynı biçimde $[x, yy']$ ile $[x, y][x, y']$'nün sınıfı aynıdır. $x' \in \gamma_2$ ise @thm:pgrp-lower-central gereğince $[x', y] \in [\gamma_2, \gamma_i] \le \gamma_{i+2}$ olur. $y' \in \gamma_{i+1}$ ise $[x, y'] \in \gamma_{i+2}$ olur. Demek ki dönüşüm iyi tanımlıdır. $[x, y]$ komütatörleri tanım gereği $\gamma_{i+1}$'i üretir.

$x$ ve $y$, $G$'yi üretiyorsa $\gamma_2/\gamma_3$, $[x, x] = 1$, $[y, y] = 1$, $[x, y]$ ve $[y, x] = [x, y]^{-1}$'in sınıfları tarafından üretilir.
:::

Sonuç göründüğünden daha güçlüdür. İki üreteçli bir grubun komütatör alt grubunun çok sayıda üretece ihtiyacı olabilir, ama ilk çarpanı olan $\gamma_2/\gamma_3$ her zaman devirlidir.

## Sınıfı iki olan gruplar

$G' \le Z(G)$ ise kurallardaki eşlemeler hiçbir şey yapmaz. O zaman $[x, y]$ iki değişkeninde de toplamsaldır ve kuvvetler kolay hesaplanır.

::: proposition prop:pgrp-class-two (Sınıf ikide kuvvetler) {lean="none: not in Mathlib"}
$G$, $G' \le Z(G)$ olan bir grup olsun. Bütün $x, y \in G$ ve bütün $n, m \ge 0$ için
$$
[x^m, y^n] = [x, y]^{mn}, \qquad (xy)^n = x^ny^n\,[y, x]^{n(n-1)/2} .
$$
:::

::: proof
Bütün komütatörler merkezî olduğundan birinci formül @lem:pgrp-commutator-rules ile çıkar. İkincisi $n = 0$ için açıktır. $c = [y, x]$ olsun, bu merkezî bir elemandır. O zaman $y^nx = [y^n, x]\,xy^n = c^n\,xy^n$ olur. Formül $n$ için geçerliyse
$$
(xy)^{n+1} = x^ny^n c^{n(n-1)/2}\,xy = x^n (y^nx)\,y\,c^{n(n-1)/2} = x^{n+1}y^{n+1}\,c^{n(n-1)/2 + n} ,
$$
ve $n(n-1)/2 + n = (n+1)n/2$'dir.
:::

$p = 2$ ile tek sayı olan $p$ arasındaki farkı $n(n-1)/2$ üssü yaratır. Tek sayı olan $p$ için $p(p-1)/2$ sayısı $p$'nin bir katıdır. $p = 2$ için ise 1'dir.

::: example ex:pgrp-odd-and-two (p. kuvvet dönüşümü)
$p$ tek sayı olsun ve $P$, bütün $x, y$ için $[x, y]^p = 1$ olan, sınıfı 2 olan bir grup olsun. O zaman $(xy)^p = x^py^p$ olur, dolayısıyla $x \mapsto x^p$ bir homomorfizmadır. Bu, $p = 2$ için yanlıştır. $D_4$'te iki $\sigma$ ve $\sigma'$ yansıması için $\sigma^2 = \sigma'^2 = 1$'dir. Eksenleri 45 derecelik açıyla kesişiyorsa çarpım 90 derecelik bir dönmedir ve $(\sigma\sigma')^2 = [\sigma', \sigma]$, 1 değildir.
:::

Daha büyük sınıf için daha çok terimli bir formül vardır. P. Hall şunu ispatladı:
$$
(xy)^n = x^n y^n c_2^{\binom n2} c_3^{\binom n3} \cdots c_n^{\binom nn} \qquad \text{burada } c_i \in \gamma_i(\langle x, y \rangle)
$$
[@hall1934]. Bütün $x, y$ için $(xy)^p$ elemanı, $x^py^p$ ile $\langle x, y \rangle$'nin komütatör alt grubunun elemanlarının $p$. kuvvetlerinden oluşan bir çarpımın çarpımıysa bir $p$-grubuna *düzenli* denir. Sınıfı $p$'den küçük olan her $p$-grubu düzenlidir, çünkü o zaman $p$, ortaya çıkan bütün binom katsayılarını böler. İki olguyu da ispatsız ifade ediyoruz ve hiçbir yerde kullanmıyoruz. Bunlar için [@huppert1967, Bölüm III] kaynağına bakın.

::: check chk:pgrp-commutators
1. $x = y$ için $[xy, z]$'yi, $[x, z]$ ile bir eşleniğin çarpımı olarak yazın. $[x, z]$, $x$ ile değişmeliyse $[x^2, z]$ nedir?
2. $H$, $G$'nin $[H, G] \le Z(G)$ olan bir alt grubu olsun. $[G', H] = 1$ olduğunu gösterin.
3. $x$ ve $y$, sınıfı 2 olan bir grubun $x^4 = y^4 = 1$ ve $[x, y]^2 = 1$ olan elemanları olsun. $xy$'nin olanaklı en büyük mertebesi nedir?
:::
