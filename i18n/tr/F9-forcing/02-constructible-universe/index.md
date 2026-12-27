---
title: İnşa edilebilir evren L
source: content/F9-forcing/02-constructible-universe/index.md
source_hash: "b5c86d90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_3$ kümesinin $0$, $1 = \{0\}$, $\{1\}$ ve $2 = \{0, 1\}$ olmak üzere dört elemanı vardır, dolayısıyla 16 alt kümesi vardır. Her alt kümeyi bir formülle adlandırabilir miyiz? @fig:cstr-opening bunu alt kümelerin 14'ü için, yedi formül ve onların değillemeleriyle yapar.

::: figure fig:cstr-opening {fig=f9-cstr-opening width=0.95}
$V_3$'ün 16 alt kümesi, sekiz çift hâlinde. Her satırda dört nokta $0$, $1$, $\{1\}$ ve $2$'nin yerine geçer, içi dolu noktalar ise alt kümenin elemanlarıdır. Formül soldaki alt kümeyi, değillemesi de sağdaki tümleyeni seçer. Bir formül okura bırakılmıştır.
:::

Sonsuz kümeler için cevap değişir. Kümülatif hiyerarşinin $V_{\omega + 1}$ aşaması $V_\omega$'nın bütün alt kümelerini içerir ve bunların sayısı formüllerin sayısından fazladır. Burada “bütün” ne demektir? Kümeler teorisinin aksiyomları bunu açık bırakır ve bu, süreklilik hipotezini karara bağlamamalarının bir nedenidir.

Kurt Gödel “bütün” sözcüğüne daha dar bir anlam verdi. Yeni bir aşama yalnızca bir formülün adlandırabildiği alt kümeleri alır. Bu kurala uyan aşamalar $L_0, L_1, L_2, \dots$ aşamalarıdır ve bütün ordinaller boyunca sürerler. Bu bölüm onların birleşimi olan $\mathbf{L}$'yi kurar ve bunun ZF'nin bir modeli olduğunu gösterir. $\mathbf{L}$'nin başka hiçbir iç modelde bulunmayan bir özelliği de vardır: iç modellerin her birinin içinde kapsanır.

Kısım 2.1, $V_3$'ün her alt kümesi için bir formül, $V_\omega$'nın ise böyle bir formülü olmayan bir alt kümesini bulur. Kısım 2.2 tanımlanabilir alt kümelerin kümesini tanımlar, Kısım 2.3 ise aşamaları kurar. Kısım 2.4, ZF aksiyomlarını $\mathbf{L}$ içinde ispatlar. Kısım 2.5, her iç modelin aynı $\mathbf{L}$'yi bulduğunu gösterir. Kısım 2.6, $\mathbf{L}$'nin aşamalarını diğer bütün geçişken kümelerden ayıran bir cümle verir. Kısım 2.7, verilen bir kümeyi inşaya ekler. Kısım 2.8, kümeleri ordinallerle adlandırır ve seçim aksiyomunun bir modelini elde eder. Kısım 2.9'da bir program sonlu kümelerin tanımlanabilir alt kümelerini bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir geçişken kümenin verilen bir alt kümesini tanımlayan bir formül yazmak;
- verilen bir kümenin $\mathbf{L}$'nin hangi aşamasında ortaya çıktığını söylemek;
- ZF'nin her aksiyomunu $\mathbf{L}$ içinde, ayırma aksiyomu için yansımayı kullanarak ispatlamak;
- $\mathbf{L}$'nin inşasının neden her iç modelde aynı sınıfı verdiğini ve $\mathbf{V} = \mathbf{L}$'nin neden ZF'ye göre tutarlı olduğunu açıklamak;
- geçişken kümeler arasında bir $L_\delta$ aşamasını bir cümleyle tanımak;
- $\mathbf{L}[A]$'yı $\mathbf{L}(A)$'dan ayırt etmek;
- seçim aksiyomunun $\mathbf{HOD}$ içinde doğru olduğunu ve ZF'ye göre tutarlı olduğunu ispatlamak;
- sonlu bir kümenin tanımlanabilir alt kümelerini bir programla bulmak.

## Ön koşullar

Bölüm 1'e ihtiyacınız var: görelileştirme, aksiyomların geçişken bir sınıfta test edilmesi (@prop:absm-axiom-tests) ve özyineleme ile sağlamanın mutlaklığı (@thm:absm-recursion, @prop:absm-recursive-notions). F2'den [[definable-set|tanımlanabilir kümeler]] (@def:dfn-definable) ve Tarski'nin doğruluk üzerine teoremi (@thm:inc-tarski) gerekir. F3'ten ordinaller, kardinaller ve yansıma ilkesi (@thm:cum-reflection) gerekir.
