---
title: Tuğlalarla inşa etmek
source: content/G9-differential-topology/07-handle-decompositions/01-hndl-opening.md
source_hash: "0220f0e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndeksi $\lambda$ olan bir kritik noktada, homotopi farkıyla, $\lambda$ boyutlu bir hücre eklenir (@thm:mrse-cell). Hücre incedir, manifold ise kalındır. Bu yüzden hücreyi kalınlaştırırız: $n$ boyutunda $\lambda$ indeksi için tuğla $D^\lambda \times D^{n-\lambda}$ çarpımıdır ve $S^{\lambda-1} \times D^{n-\lambda}$ boyunca yapıştırılır.

## Bir yüzey için tuğlalar

$2$ boyutunda üç tuğla vardır. Bir disk $D^0 \times D^2$ masaya konur. Bir şerit $D^1 \times D^1$ iki ucundan, $S^0 \times D^1$ boyunca yapıştırılır. Bir kapak $D^2 \times D^0$ bütün kenarı $S^1$ boyunca yapıştırılır.

Bir disk alın, kenarına bir şerit yapıştırın ve kapaklarla kapatın. @fig:tubn-opening içindeki kâğıt şeritlerde olduğu gibi, şeridi yapıştırmanın iki yolu vardır. Şerit düzse disk ile şerit, iki kenarı olan bir dairesel halka oluşturur. İki kapak onu kapatır ve sonuç $S^2$ küresidir. Şeritte yarım dönüş varsa disk ile şerit, tek bir kenarı olan bir Möbius şeridi oluşturur. Bir kapak onu kapatır ve sonuç projektif düzlemdir.

| Yüzey | Diskler | Şeritler | Kapaklar | $\chi$ |
| --- | --- | --- | --- | --- |
| küre, bir yuvar ve bir kapakla inşa edilmiş | $1$ | $0$ | $1$ | $2$ |
| küre, düz bir şeritle inşa edilmiş | $1$ | $1$ | $2$ | $2$ |
| projektif düzlem | $1$ | $1$ | $1$ | $1$ |
| simit | $1$ | $2$ | $1$ | $0$ |

Euler karakteristiği, disklerin sayısı eksi şeritlerin sayısı artı kapakların sayısıdır. Bu tabloda kürenin iki listesi vardır. İkinci listede bir şerit ve bir kapak fazladır ve bu iki tuğla birbirini sadeleştirir.

## Bu bölümün soruları

1. Yapıştırmanın sonucu neye bağlıdır? Tuğlanın kenarında köşeler vardır ve şeritte dönüşler olabilir. @sec:hndl-handles her iki noktayı da yanıtlar.
2. Hangi manifoldlar inşa edilebilir? Her kompakt manifold inşa edilebilir, çünkü her birinin bir Morse fonksiyonu vardır. @sec:hndl-morse bir kritik noktayı bir tuğlaya, bir tuğlayı da bir kritik noktaya dönüştürür.
3. Sırayı seçebilir miyiz? Önce bütün diskleri, sonra bütün şeritleri yapıştırabilir ve böyle devam edebiliriz (@sec:hndl-order). Yukarıdan okunduğunda bir kapak bir disktir, bir disk de bir kapaktır.
4. Listeyi hangi sayılar betimler? İndeksi $\lambda + 1$ olan her tuğla, indeksi $\lambda$ olan her tuğlanın üzerinden belirli sayıda kez geçer. Bu sayılar matrisler oluşturur ve matrisler homolojiyi bilir (@sec:hndl-complex).
5. Listedeki hangi değişiklikler manifoldu korur? Bir şerit bir başkasının üzerinden kayabilir (@sec:hndl-slides). Bu, bütün kapalı yüzeyleri bulmaya yeter (@sec:hndl-surfaces) ve $3$ ve $4$ boyutlarında iyi bir dildir (@sec:hndl-low).

Disk üzerindeki şerit resmi iki şeyi gizler: yapıştırılan $S^{\lambda-1} \times D^{n-\lambda}$ parçasının $S^{\lambda-1}$ küresi etrafında nasıl döndüğünü ve bu kürenin düğümlü olabileceğini.

::: check chk:hndl-opening
1. Bir diske yan yana iki şerit yapıştırılıyor ve her ikisi de düz. Yüzeyi kaç kapak kapatır ve bu hangi yüzeydir?
2. Bir diske iki düz şerit, uçları kenar boyunca almaşık sırada gelecek şekilde yapıştırılıyor. Sonucun kaç kenarı vardır?
3. $D^\lambda \times D^{n-\lambda}$ uzay olarak nedir? $\lambda$'nın iki değeri için tuğlalar arasındaki fark nedir?
4. Kapak kullanmadan bir dairesel halka ve bir Möbius şeridi inşa edin. Her iki durumda $\chi$ kaçtır?
:::
