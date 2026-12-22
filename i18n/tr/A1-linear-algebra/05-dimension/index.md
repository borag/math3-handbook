---
title: Bağımsızlık, taban ve boyut
source: content/A1-linear-algebra/05-dimension/index.md
source_hash: "c490815f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzayda üç ok alın. Üçüncü ok ilk ikisinin düzleminde yatıyorsa, üç ok yalnızca o düzlemi gerer ve üçüncü ok germeye hiçbir şey katmaz. Üçüncü ok düzlemin dışına bakıyorsa, üç ok bütün uzayı gerer. @fig:dimension-opening iki durumu gösteriyor. İlk durumda liste, germesinin gerek duyduğundan fazla vektör içerir. İkinci durumda hiçbir vektör dışarıda bırakılamaz.

::: figure fig:dimension-opening {fig=a1-dimension-opening width=0.95}
$\mathbb{R}^3$ içinde üç ok. (a) $\mathbf{w}$ oku $\mathbf{u}$ ile $\mathbf{v}$'nin düzleminde yatar, bu yüzden üçü yalnızca düzlemi gerer. (b) $\mathbf{w}$ oku düzlemin dışına bakar ve üçü $\mathbb{R}^3$'ü gerer.
:::

Bu bölüm iki durumu kesin hâle getirir. Bir listede hiçbir vektör diğerlerinin bir bileşimi değilse listeye doğrusal bağımsız denir. Taban ise uzayı geren doğrusal bağımsız bir listedir. Ana teorem, bir uzayın bütün tabanlarının aynı sayıda vektör içerdiğini söyler. Bu sayı uzayın boyutudur: $\mathbb{R}^3$ için 3, $\mathcal{P}_n$ için $n + 1$, rankı $r$ olan $m \times n$ bir matrisin sıfır uzayı için $n - r$. Bir taban her vektöre bir koordinat listesi verir, bu yüzden boyutu $n$ olan her uzay $\mathbb{R}^n$ gibi işler. Bölüm, bir matrisin dört alt uzayı ve boyutlarıyla, ayrıca iki alt uzayın toplamının boyutuyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektör listesinin doğrusal bağımsız olup olmadığına yok etme ile karar vermek;
- değişim lemmasını söylemek ve onu doğrusal bağımsız listelerle geren listelerin uzunluklarını karşılaştırmak için kullanmak;
- geren bir listeden bir alt uzayın tabanını bulmak ve doğrusal bağımsız bir listeyi bir tabana tamamlamak;
- liste, matris ve polinom uzaylarının ve bunların alt uzaylarının boyutunu hesaplamak;
- bir vektörün bir tabandaki koordinatlarını bulmak;
- bir matrisin dört alt uzayının her birinin tabanını ve boyutunu bulmak ve satır rankının neden sütun rankına eşit olduğunu açıklamak;
- iki alt uzayın toplamının boyutunu, kesişimlerinin boyutundan hesaplamak.

## Ön koşullar

Bölüm 1'deki [[span|germe]] kavramına, Bölüm 2'deki [[reduced-echelon-form|indirgenmiş basamak biçimi]], [[rank-of-matrix|rank]] ve [[special-solution|temel çözüm]] kavramlarına, Bölüm 3'teki [[inverse-matrix|ters]] ve [[transpose|devrik]] kavramlarına ihtiyacınız var. Bölüm 4'ten [[vector-space|vektör uzayları]], [[subspace|alt uzaylar]], [[column-space|sütun uzayı]], [[null-space|sıfır uzayı]] ve [[subspace-sum|iki alt uzayın toplamı]] gerekir. Bölüm 2'nin iki sonucu işin büyük bölümünü taşır. Bilinmeyen sayısı denklem sayısından fazla olan bir homojen sistemin sıfırdan farklı bir çözümü vardır (@cor:more-unknowns). Temel çözümler, $A\mathbf{x} = \mathbf{0}$ denkleminin her çözümünü tek bir biçimde verir (@thm:rank-nullity). Bu bölüm, bu cilde eşlik eden ispat cildinden çelişkiyle ispatı ve tümevarımı kullanır.
