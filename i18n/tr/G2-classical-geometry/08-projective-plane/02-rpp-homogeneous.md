---
title: Homojen koordinatlar
source: content/G2-classical-geometry/08-projective-plane/02-rpp-homogeneous.md
source_hash: "50125ac1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Orijinden geçen doğrular modeli, her cisim üzerindeki her vektör uzayı için çalışır. $F$ bir [[field]] ve $V$, $F$ üzerinde sonlu [[dimension]]lu bir [[vector-space]] olsun.

::: definition def:rpp-projective-space (Projektif uzay)
**Projektif uzay** (projective space) $\mathbf{P}(V)$, $V$'nin boyutu $1$ olan alt uzaylarının kümesidir. Noktaları bu alt uzaylardır. Doğruları boyutu $2$ olan alt uzaylardır ve bir nokta, bir doğrunun içinde yer alıyorsa o doğru üzerindedir. $V$'nin boyutu $n + 1$ ise $\mathbf{P}(V)$'nin boyutu $n$'dir ve $\mathbf{P}^n(F)$, $\mathbf{P}(F^{n+1})$ demektir.
:::

::: lean def:rpp-projective-space
:::

$\mathbf{P}^2(F)$'nin bir noktası, sıfırdan farklı bir $v = (x, y, z)$ vektörünün $\lambda v$ katlarının kümesidir. Bunu $[x : y : z]$ diye yazarız. Bunlar A1'deki homojen koordinatlardır (@def:homogeneous-coordinates), şimdi herhangi bir cisim üzerinde. Ortak bir çarpan farkıyla tanımlıdırlar: her $\lambda \ne 0$ için $[x : y : z] = [\lambda x : \lambda y : \lambda z]$ ve $[0 : 0 : 0]$ bir nokta değildir. Gerçek projektif düzlem $\mathbb{RP}^2$, yani @sec:rpp-perspective kısmındaki model olan $\mathbf{P}^2(\mathbb{R})$'dir.

## Doğrular, dualin noktaları olarak

$F^3$'ün boyutu $2$ olan bir alt uzayı, $(a, b, c) \ne 0$ olmak üzere tek bir $ax + by + cz = 0$ denkleminin çözümlerinin kümesidir. İki denklem ancak ve ancak biri ötekinin katı ise aynı alt uzayı verir. Böylece $\mathbf{P}^2(F)$'nin bir doğrusunun da $[a : b : c]$ homojen koordinatları vardır ve $[x : y : z]$ noktası, şu durumda $[a : b : c]$ doğrusu üzerindedir:
$$ax + by + cz = 0.$$
Bu koşul simetriktir: $\mathbf{P}^2(F)$'nin doğruları, $F^3$'ün dual uzayının noktaları olan ikinci bir projektif düzlem oluşturur. @sec:rpp-duality bu simetriye geri döner.

A1'deki vektörel çarpım (@def:cross-product) her cisim üzerinde aynı formülle tanımlanır. @prop:cross-rules içindeki kuralları polinom özdeşlikleridir, bu yüzden her cisim üzerinde geçerlidir. Özellikle $u \cdot (u \times v) = v \cdot (u \times v) = 0$ olur; $u \times v = 0$ eşitliği ise ancak ve ancak $u$ ile $v$ doğrusal bağımlı ise geçerlidir. İkinci olgu her cisim üzerinde geçerlidir. $u \ne 0$ ise, örneğin $u_1 \ne 0$ ve $u \times v = 0$ ise, üç $u_i v_j = u_j v_i$ denklemi gereğince $v = (v_1 / u_1) u$ olur.

::: theorem thm:rpp-join-meet (Birleştirme ve kesişme) {lean="none: this library has not stated it yet"}
$P = [u]$ ve $Q = [v]$, $\mathbf{P}^2(F)$'nin farklı noktaları olsun. $P$ ve $Q$'dan geçen doğru $[u \times v]$'dir. Aynı biçimde, farklı iki $[l]$ ve $[m]$ doğrusunun ortak noktası $[l \times m]$'dir.
:::

::: proof
$P \ne Q$ olduğundan $u$ ve $v$ doğrusal bağımsızdır, dolayısıyla $u \times v \ne 0$. Bu vektör hem $u$'ya hem $v$'ye ortogonaldir, bu yüzden $[u \times v]$ doğrusu $P$ ve $Q$'yu içerir. $u$ ve $v$'nin gerdiği alt uzayın boyutu $2$'dir, dolayısıyla $P$ ve $Q$'dan geçen tek doğru odur. İkinci ifade, rollerin yer değiştirdiği aynı hesaptır: $[l \times m]$ iki doğru üzerinde de yer alır ve $F^3$'ün boyutu $2$ olan iki farklı alt uzayı, boyutu tam $1$ olan bir alt uzayda kesişir.
:::

::: example ex:rpp-join-meet (Bir birleştirme ve bir kesişme)
$[1 : 0 : 1]$ ve $[0 : 1 : 1]$ noktalarından geçen doğru $[1 : 0 : 1] \times [0 : 1 : 1] = [-1 : -1 : 1]$, yani $x + y = z$ doğrusudur. $z = 1$ haritasında bu doğru $x + y = 1$'dir. $y = 0$ ve $y = z$ doğruları, yani $[0 : 1 : 0]$ ve $[0 : 1 : -1]$, $[0 : 1 : 0] \times [0 : 1 : -1] = [-1 : 0 : 0] = [1 : 0 : 0]$ noktasında kesişir. Bu iki doğru haritada paraleldir ve yatay doğruların sonsuzdaki noktasında kesişir.
:::

::: theorem thm:rpp-collinear-det (Doğrusal noktalar) {lean="none: this library has not stated it yet"}
$\mathbf{P}^2(F)$'nin $[u]$, $[v]$, $[w]$ noktaları ancak ve ancak satırları $u$, $v$, $w$ olan [[determinant]] $0$ ise aynı doğru üzerindedir. Dual olarak, $[l]$, $[m]$, $[n]$ doğruları ancak ve ancak satırları $l$, $m$, $n$ olan determinant $0$ ise aynı noktadan geçer.
:::

::: proof
Determinant ancak ve ancak $u$, $v$, $w$ doğrusal bağımlı ise, yani boyutu $2$ olan bir alt uzayda bulunuyorlarsa $0$'dır. Böyle bir alt uzay, üç noktayı da içeren bir doğrudur. İkinci ifade, birincinin dual düzlem için yazılmış hâlidir.
:::

$u$ ve $v$ bağımsız olduğunda determinant, @prop:triple-product önermesindeki gibi $(u \times v) \cdot w$ karma çarpımıdır. Yani bu test, $w$'nin $u \times v$ doğrusu üzerinde olduğunu söyler.

## Afin haritalar

$z \ne 0$ olan $[x : y : z]$ noktalarının, $z = 1$ olan tek bir temsilcisi vardır. Bu noktalar $F^2$'nin bir kopyasını oluşturur, geri kalanlar ise $z = 0$ doğrusunu oluşturur.

::: definition def:rpp-affine-chart (Afin harita)
$\mathbf{P}^2(F)$'nin $z \ne 0$ **afin harita**sı (affine chart), $(x, y) \mapsto [x : y : 1]$ ile verilen $F^2 \to \mathbf{P}^2(F)$ dönüşümüdür. Görüntüsü, $z = 0$ doğrusunun tümleyenidir; bu doğru haritanın sonsuzdaki doğrusudur. $x \ne 0$ ve $y \ne 0$ haritaları aynı biçimde tanımlanır.
:::

::: lean def:rpp-affine-chart
:::

Harita, $F^2$'nin $ax + by + c = 0$ doğrusunu $[a : b : c]$ doğrusunun içine gönderir; bu doğrunun sonsuzdaki doğru üzerinde bir noktası daha vardır: $[b : -a : 0]$. $F^2$'nin paralel doğrularının $(a, b)$ çiftleri orantılıdır, bu yüzden bu noktayı paylaşırlar. Böylece $\mathbf{P}^2(F)$ düzlemi, $F^2$'nin @def:rpp-point-at-infinity tanımındaki genişletilmiş düzlemidir. Bir noktanın en az bir koordinatı sıfırdan farklı olduğundan üç harita $\mathbf{P}^2(F)$'yi örter, bu yüzden $\mathbf{P}^2(F)$'nin hiçbir noktası özel değildir.

::: example ex:rpp-chart-change (İki haritada bir konik)
$z \ne 0$ haritasında $xy = 1$ hiperbolünün homojen denklemi $xy = z^2$'dir. Hiperbol $z = 0$ doğrusunu $xy = 0$ olan yerde, yani $[1 : 0 : 0]$ ve $[0 : 1 : 0]$ noktalarında keser. Bunlar, iki asimptotunun sonsuzdaki noktalarıdır. $x \ne 0$ haritasında, $x = 1$ alınınca aynı eğri $y = z^2$'dir; $(y, z) = (0, 0)$ noktasından geçen bir paraboldür.
:::

::: check chk:rpp-homogeneous
1. $\mathbf{P}^2(\mathbb{Q})$'de $[1 : 2 : 3]$ ve $[1 : 1 : 1]$ noktalarından geçen doğruyu bulun.
2. $[1 : 0 : 1]$, $[2 : 1 : 3]$ ve $[0 : 1 : 1]$ noktaları aynı doğru üzerinde midir?
3. $z \ne 0$ haritasında $2x - 3y + 5 = 0$ doğrusunun sonsuzdaki noktasını bulun.
:::
