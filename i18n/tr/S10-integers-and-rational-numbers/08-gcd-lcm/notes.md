---
title: Notlar
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/notes.md
source_hash: "10125130"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid'in yöntemi *Elemanlar*'ın VII. Kitabı'nda yer alır. 1. Önerme bu yöntemi, iki sayının “birbirine göre asal” olup olmadığına karar vermek için kullanır; biz buna aralarında asal deriz. 2. Önerme ise iki sayının en büyük ortak ölçüsünü bulmak için kullanır; biz buna en büyük ortak bölen deriz [@joyce1996d]. Öklid, @sec:euclids-method içindeki ilk kısımda olduğu gibi, küçük sayıyı büyük sayıdan tekrar tekrar çıkarır.

::: note {for=history}
Biliyor musunuz? Öklid'in yöntemi, 1, 1, 2, 3, 5, 8, 13, 21, ... listesinde yan yana olan iki sayı için çok adım gerektirir. Bu listedeki her sayı, kendinden önceki iki sayının toplamıdır. $\operatorname{EBOB}(21, 13)$ hesabını deneyin: son bölüm dışındaki bütün bölümler 1'dir ve yöntem 6 bölme işlemi gerektirir. 13'e 8'lik bir dikdörtgen için @fig:gcl-squares içindeki karelerin kenar uzunlukları 8, 5, 3, 2, 1 ve 1'dir.
:::

## Buradan nereye

Bölüm 9, negatif kesirleri en sade hâle getirmek için en büyük ortak böleni, onları toplamak için de en küçük ortak katı kullanır. S15'te aynı düşünceler ifadeler için de geçerlidir: $6x^2$ ve $9x$ ifadelerinin en büyük ortak çarpanı $3x$'tir. F1'de Öklid'in yöntemi geriye doğru işletilerek $\operatorname{EBOB}(a, b)$, $a \times x + b \times y$ biçiminde yazılır; burada $x$ ve $y$ tam sayıdır. Bu da Bölüm 7'deki asal sayılarla ilgili özelliğin ispatına ve modüler aritmetiğe götürür.

## Başka kitaplar

Rusczyk ve ortak yazarları [@rusczyk2011], otobüsler, dişliler ve karolarla en büyük ortak bölen ve en küçük ortak kat üzerine birçok problem sunar. Kodaira [@kodaira1992] her ikisini de bulmak için asal çarpanlara ayırmayı kullanır. Hardy ve Wright [@hardy2008], sonraki çalışmalar için Öklid'in yöntemini ve bu yöntemin teorisini verir. Stillwell [@stillwell2010], Öklid'in yöntemini sayı teorisinin tarihi içinde ele alır. Van de Walle ve diğerleri [@vandewalle2019], ortak çarpanların ve ortak katların resimlerle nasıl öğretileceğini tartışır.
