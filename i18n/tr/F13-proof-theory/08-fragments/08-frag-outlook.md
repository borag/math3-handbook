---
title: Matematiğin ne kadarı sonludur?
source: content/F13-proof-theory/08-fragments/08-frag-outlook.md
source_hash: "72903397"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert sonsuz yöntemleri sonlu olanlarla haklı çıkarmak istedi. $\mathsf{PA}$'nın tamamı için bu olanaksızdır (@sec:hilp-second). Ama sorunun bütün yöntemler için aynı cevabı olması gerekmez. Merdivendeki her teori için şunu sorabiliriz: teoremlerinden hangilerinin sonlu bir ispatı vardır?

## Sonuçta sonlucu olan nedir

Tait tezi, sonlucu yöntemlerin $\mathsf{PRA}$'nın yöntemleri olduğunu söyler (@sec:hilp-pra). Bu bir teorem değildir. Church-Turing tezi gibi, kesin bir teoriyi kesin olmayan bir kavramla karşılaştırır. Onu kabul edersek @thm:frag-parsons ikinci bir anlam kazanır. Biri bütün sayılar üzerinde niceleyiciler ve “şunu sağlayan bir sayı vardır” için tümevarım kullanabilir. Sonuç, $B$ açık olmak üzere $\forall x \, \exists y \, B(x, y)$ biçimindeyse bu yöntemler kaldırılabilir. İspat sonlucu bir ispat olur ve bir program $y$'yi bulur.

Bu adım sonlucu yöntemlerle bile yapılabilir. @thm:frag-parsons ispatı, türetimleri türetimlere çeviren ilkel özyinelemeli bir kuraldır: önce serbest kesmeler gider, sonra tanık lemması, aksiyomlardan sona doğru $\mathsf{PRA}$'da bir ispat kurar. Kuralın işlediği, karar verilebilir bir ifade için türetimler üzerinde tümevarımla gösterilir. Demek ki bu, $\mathsf{PRA}$'da bir ispattır ve
$$ \mathsf{PRA} \vdash \mathrm{Con}_{\mathsf{PRA}} \rightarrow \mathrm{Con}_{\mathsf{I}\Sigma_1} . $$ {#eq:frag-finitary-reduction}
geçerlidir. Hilbert'in istediği, matematiğin küçük bir parçası için, budur: sonlucu teori güvenliyse büyük teori de güvenlidir. $\mathsf{PRA}$'nın, $\mathsf{I}\Sigma_1$'in tutarlı olduğunu ispatladığını söylemez. $\mathsf{I}\Sigma_2$ için böyle bir sonuç yoktur, çünkü $\mathsf{I}\Sigma_2$, $\mathrm{Con}_{\mathsf{I}\Sigma_1}$'i ispatlar.

## Bedava bir ilke daha

$\mathsf{I}\Sigma_1$'den fazlasına izin verip yine sonlucu kalabilir miyiz? Merdivendeki bir sonraki teori $\mathsf{B}\Sigma_2$'dir. Fonksiyonları $\mathsf{I}\Sigma_1$'inkilerden büyük olabilirdi, ama değildir.

::: theorem thm:frag-paris-friedman (Basit cümleler için koleksiyon bedavadır) {lean="none: Mathlib has no fragments of arithmetic"}
$n \ge 0$ olsun. $\mathsf{B}\Sigma_{n + 1}$'in ispatladığı her $\Pi_{n + 2}$ cümlesi $\mathsf{I}\Sigma_n$'nin bir teoremidir.
:::

Bu teoremi ispatlamıyoruz. Ona çoğu zaman Paris-Friedman teoremi denir ve bu bölümün notları tarihi hakkında daha fazlasını söyler. Modellerle ispatlar [@pariskirby1978] ve serbest kesmesi olmayan bir ispatı alıp tanıkların yerine sınırlar bulan bir ispat [@buss1998fragments] vardır.

$n = 1$ için teorem $\Pi_3$ cümlelerinden söz eder. Bütün $\forall x \, \exists y \, B$ cümlelerini kapsar. Demek ki $\mathsf{B}\Sigma_2$'nin ispatlanabilir biçimde tam fonksiyonları $\mathsf{I}\Sigma_1$'inkilerle aynıdır ve bu cümleler için o da sonlucudur. Bu yararlıdır, çünkü sonlu sayıda durumu olan birçok akıl yürütme, örneğin sonlu sayıda kutudaki sonsuz sayıda nesne için bir güvercin yuvası ilkesi, $\mathsf{B}\Sigma_2$'yi gerektirir.

Teorem, @sec:frag-principles kısmında verilen bir sözü de yerine getirir.

::: proof {of=thm:frag-strict}
*İkinci yarı, @thm:frag-paris-friedman teoreminden.* $\mathsf{B}\Sigma_{n + 1}$'in $\mathsf{I}\Sigma_{n + 1}$'in tamamını ispatlamadığını gösteririz. Önce $n \ge 1$ olsun. $\mathrm{Con}_{\mathsf{I}\Sigma_n}$ cümlesi $\Pi_1$'dir ve $\mathsf{I}\Sigma_{n + 1}$ onu ispatlar (@thm:frag-consistency). $\mathsf{B}\Sigma_{n + 1}$'in de onu ispatladığını varsayalım. Aynı zamanda bir $\Pi_{n + 2}$ cümlesi olduğundan $\mathsf{I}\Sigma_n$ onu ispatlar. Bu, @thm:frag-consistency teoreminin 2. maddesiyle çelişir.

Şimdi $n = 0$ olsun. Bütün $x$'ler için $2^x$'in var olduğu cümlesi $\Pi_2$'dir. $\mathsf{I}\Sigma_1$ onu ispatlar (@ex:frag-power-formula). $\mathsf{B}\Sigma_1$ onu ispatlasaydı $\mathsf{I}\Sigma_0$ da ispatlardı. Bölüm 9 bunun böyle olmadığını gösterir.
:::

## Harita

@fig:frag-map içinde Bölüm 1, 4 ve 8'in aritmetik teorileri vardır.

::: figure fig:frag-map {fig=f13-frag-map width=1.0}
Aritmetik teorileri; en güçlüsü en üsttedir. Resim her biri için hangi fonksiyonların tam olduğunu ispatladığını söyler. Boyalı bantta bunlar aynıdır. Sağ taraftaki bir ok, bir teoriden, tutarlı olduğunu ispatladığı bir teoriye götürür.
:::

Bu haritada üç şey anımsanmaya değer. $\mathsf{PRA}$'dan $\mathsf{B}\Sigma_2$'ye giden yolun $\forall x \, \exists y \, B$ cümleleri için bedeli yoktur. $\mathsf{I}\Sigma_n$'den $\mathsf{I}\Sigma_{n + 1}$'e her basamağın bedeli ordinallerde bir üsteldir ve kazancı bir tutarlılık ispatıdır. $\mathsf{PA}$ da son bir basamak değil, bütün basamakların birleşimidir.

Her gün kullandığımız matematik nerededir? Bu bölümün teorileri sayılardan ve kodlar aracılığıyla sonlu nesnelerden söz eder. Limitler ya da sonsuz ağaçlar hakkında bir teoremi yerleştirmek için sayı kümelerine ihtiyacımız vardır. Bölüm 10 onları ekler. Orada $\mathsf{RCA}_0$ taban teorisinin sayısal gücü $\mathsf{I}\Sigma_1$'inkidir ve analizin $\mathsf{RCA}_0$'ın çok ötesine geçen bir parçası yine de $\forall x \, \exists y \, B$ biçiminde yeni bir cümle ispatlamaz. Demek ki başlıktaki sorunun cevabı “sanıldığından fazlası”dır ve bu bölümün sonuçlarıyla cevap kesinleştirilebilir.

::: check chk:frag-outlook

1. Bu kısımdaki hangi ifade bir tezdir ve neden kimse onu bir teorem olarak ispatlayamaz?
2. Biri şöyle diyor: “@eq:frag-finitary-reduction gereğince $\mathsf{PRA}$, $\mathsf{I}\Sigma_1$'in tutarlılığını ispatlar.” Yanlış olan nedir?
3. $\mathsf{B}\Sigma_2$, Ackermann fonksiyonunun tam olduğunu ispatlar mı?
:::
