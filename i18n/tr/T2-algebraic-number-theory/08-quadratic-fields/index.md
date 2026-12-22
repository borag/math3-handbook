---
title: "Kuadratik cisimler"
source: content/T2-algebraic-number-theory/08-quadratic-fields/index.md
source_hash: "2f08a12f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi asallar $x^2 + 5y^2$ biçimindedir? $29 = 3^2 + 5 \cdot 2^2$ asalı bu biçimdedir, $41$, $61$, $89$ ve $101$ de öyledir. $3$, $7$, $23$, $43$ ve $47$ asalları, $-5$ bunların her birinin modülünde bir kare olduğu halde, bu biçimde değildir. Onların başka bir biçimi vardır: $2x^2 + 2xy + 3y^2$. Örneğin $7 = 2 + 2 + 3$ ve $23 = 2 \cdot 4 - 2 \cdot 2 \cdot 3 + 3 \cdot 9$'dur. @fig:qfld-opening, asalları $20$ modülündeki sınıflarda gösterir ve iki tür hiçbir zaman aynı sütunda bulunmaz.

::: figure fig:qfld-opening {fig=t2-qfld-opening width=0.95}
$200$'ün altında olan ve $20$ ile aralarında asal olan asallar, her biri $20$ modülündeki kalanının sütununda. Dolu bir nokta bir $x^2 + 5y^2$ asalı, bir kare bir $2x^2 + 2xy + 3y^2$ asalı, küçük bir çarpı ise iki biçimde de olmayan bir asaldır.
:::

$\mathbb{Q}(\sqrt{-5})$ cisminin iki ideal sınıfı vardır ve iki form vardır. Bu bir rastlantı değildir. Bu bölümde bir kuadratik cismin her ideal sınıfına bir ikili kuadratik formlar sınıfı karşılık gelir ve formlar elle listelenebilir. Böylece sınıf grubu, gerçek cisimler için de, sonlu bir tabloya dönüşür. O zaman tablonun çarpımı sütunları açıklar ve denkliklerin nerede durduğunu da gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- her asalın bir kuadratik cisimde nasıl parçalandığını, yalnızca asalın diskriminant modülündeki kalanına bağlı olan bir karakterle söylemek;
- hangi sanal kuadratik cisimlerde norma göre kalanlı bölme olduğuna karar vermek;
- bir ideali bir forma ve bir formu bir ideale dönüştürmek ve sınıf sayısını indirgenmiş formları sayarak bulmak;
- sınıfları formların katsayılarıyla çarpmak;
- bir gerçek kuadratik cismin temel birimini ve dar sınıf sayısını formların devirlerinden hesaplamak;
- bir cinsin formlarının hangi asalları temsil ettiğine cins karakterleriyle karar vermek;
- $n^2 + n + 41$'in $n = 0, \dots, 39$ için neden asal olduğunu açıklamak.

## Ön koşullar

Bu ciltten kuadratik cisimlerin tam sayıları (Bölüm 1), diskriminant (Bölüm 2) ve ideallerin normu ile sınıfları (Bölüm 3) gerekir. Asalların kuadratik cisimlerde parçalanması (Bölüm 4) da gerekir. Bu bölüm, Bölüm 5-7'yi kullanmaz. T1'den [[jacobi-symbol|Jacobi sembolü]] ile birlikte [[quadratic-reciprocity|karesel karşılıklılık]] (Bölüm 4), iki karenin toplamları (Bölüm 6) ve [[pell-equation|Pell denklemi]] (Bölüm 8) gerekir.

Bu bölümde $K$ bir kuadratik cisim, $d$ onun diskriminantı ve $\alpha'$, $\alpha \in K$'nin eşleniğidir. $d < 0$ için $i\sqrt{\lvert d \rvert}$ yerine $\sqrt d$ yazarız; $d > 0$ için $\sqrt d$ pozitif köktür. Bütün formlar, tam sayı katsayılı ikili kuadratik formlardır.
