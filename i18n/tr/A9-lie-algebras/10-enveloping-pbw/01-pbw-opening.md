---
title: "L'nin ardındaki birleşmeli cebir"
source: content/A9-lie-algebras/10-enveloping-pbw/01-pbw-opening.md
source_hash: "59bd469b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün modüller için tek bir kural

Bir $L$ Lie cebiri üzerindeki bir $V$ modülü, tek bir kurala uyan bir $\rho \colon L \to \operatorname{End}(V)$ doğrusal dönüşümü verir:
$$ \rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x) \qquad (x, y \in L) . $$ {#eq:pbw-rule}
Sol taraf $L$'nin parantezini kullanır. Sağ taraf $\operatorname{End}(V)$'nin çarpımını kullanır ve bu çarpım $L$'de yoktur.

Bölüm 2'de hep böyle çarpımlarla hesap yaptık. $ef = fe + h$ kuralı $\mathfrak{sl}_2$'nin her modülünde geçerlidir. $[e, f^k] = kf^{k-1}(h - k + 1)$ de öyledir (@lem:sltw-commutation) ve $c = ef + fe + \tfrac12 h^2$, her modülde $e$, $h$ ve $f$ ile değişmelidir (@prop:sltw-c-central). İspatların hiçbiri modüle bakmadı. Yalnızca parantezleri ve birleşme özelliğini kullandılar. Demek ki bunlar tek bir cebirde yapılan hesaplardır; bu cebirde $e$, $h$ ve $f$ birer semboldür ve geçerli kurallar yalnızca parantezlerin zorunlu kıldıklarıdır.

## Bu kuralı sağlayan cebir

Bu cebiri kuralım. $T(L)$ tensör cebiriyle başlarız (@def:talg-tensor-algebra). İçinde $L$'nin elemanlarını serbestçe çarpabiliriz ve aralarında hiçbir kural geçerli değildir. @thm:talg-universal gereğince $\rho$ doğrusal dönüşümü bir $T(L) \to \operatorname{End}(V)$ cebir homomorfizmasına genişler. @eq:pbw-rule gereğince bu homomorfizma,
$$ x \otimes y - y \otimes x - [x, y] \qquad (x, y \in L) $$ {#eq:pbw-relators}
elemanlarının her birini $0$'a gönderir. Demek ki bunların ürettiği $J$ idealinin tamamını $0$'a gönderir. $U(L) = T(L)/J$ bölüm cebiri, her $V$ modülü için, $V$ üzerinde etki eder.

Bütün parantezler $0$ ise @eq:pbw-relators içindeki elemanlar $x \otimes y - y \otimes x$'tir. O zaman bölüm cebiri $S(L)$ simetrik cebiridir (@def:talg-symmetric-algebra). $L$'nin bir $x_1, \dots, x_n$ tabanı için bu, $n$ değişkenli polinom cebiridir. Genel olarak $U(L)$, polinomların deforme edilmiş bir biçimidir: iki harfin yer değiştirmesinin bedeli bir parantezdir.

::: example ex:pbw-affine ($[x, y] = y$ olan cebir)
$L$'nin, $[x, y] = y$ olan bir $x, y$ tabanı olsun. $U(L)$'de $xy = yx + y = y(x + 1)$'dir. Demek ki $x$, $y$'yi geçerken $x + 1$ olur: her $g$ polinomu için
$$ x\, y^b = y^b (x + b), \qquad g(x)\, y^b = y^b g(x + b) $$ {#eq:pbw-affine}
geçerlidir. Örneğin $x^2y = y(x + 1)^2 = yx^2 + 2yx + y$'dir. @eq:pbw-affine gereğince $x$ ve $y$ harflerinin her çarpımı $y^b x^a$ tek terimlilerinin bir bileşimidir.
:::

## Ne kadar büyüktür?

Örnek bir soruyu açık bırakır. $y^bx^a$ tek terimlileri $U(L)$'de doğrusal bağımsız mıdır? $J$ ideali büyüktür: bütün $u, v \in T(L)$ için $u(x \otimes y - y \otimes x - [x, y])v$'yi içerir. Elemanları birleşip, kimsenin beklemediği düşük dereceli bir bağıntı verebilir. Derecesi $1$ olan bir bağıntı en kötü durum olurdu, çünkü o zaman $L$'nin bir $x \neq 0$ elemanı $U(L)$'de $0$ olurdu ve her modülde $0$ olarak etki ederdi.

Parantez bir Lie parantezi olmadığında bu gerçekten olur.

::: example ex:pbw-no-jacobi (Jacobi özdeşliği gereklidir)
$M$'nin tabanı $x, y, z$ olsun ve $M$ üzerinde $[x, y] = x$, $[y, z] = 0$ ve $[z, x] = y$ ile verilen çift doğrusal, alterne bir parantez bulunsun. Jacobi toplamı şudur:
$$ [x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0 + [y, y] + [z, x] = y , $$
dolayısıyla $M$ bir Lie cebiri değildir. $A$, $T(M)$'nin @eq:pbw-relators elemanlarına göre bölüm cebiri olsun. Birleşmeli bir cebirde komütatör Jacobi özdeşliğini sağlar. Demek ki $y$'nin $A$'daki görüntüsü $0$'dır. O zaman $x = [x, y]$'nin görüntüsü de $0$'dır. Üç boyutlu $M$ uzayı, $z$'nin gerdiği doğruya küçülür ve $A = k[z]$'dir.
:::

Demek ki bölüm cebirinin büyüklüğü Jacobi özdeşliğine bağlıdır. Bölümün geri kalanı iki soru sorar. $L$, $U(L)$'nin içinde midir? $U(L)$'nin bir tabanı nedir? Kısım 10.4 ikisini de cevaplar: bir Lie cebiri için beklenmedik bir bağıntı hiçbir zaman ortaya çıkmaz.

::: check chk:pbw-opening
1. $L$, @ex:pbw-affine örneğindeki gibi olsun. $xyx$'i ve $x^2y^2$'yi $y^bx^a$ tek terimlilerinin bileşimleri olarak yazın.
2. Boyutu $1$ olan $L = k$ Lie cebiri için $U(L)$ hangi cebirdir?
3. @ex:pbw-no-jacobi örneğinde, @eq:pbw-rule kuralına uyan, sıfırdan farklı bir $\rho \colon M \to k$ doğrusal dönüşümü bulun.
:::
