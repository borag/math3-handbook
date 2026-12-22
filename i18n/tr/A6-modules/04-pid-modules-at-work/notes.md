---
title: Notlar
source: content/A6-modules/04-pid-modules-at-work/notes.md
source_hash: "f8848a35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hermite, 1851'de ikinci dereceden formların indirgenmesi üzerine yazdığı bir makalede, tam sayılardan oluşan bir matrisi unimodüler satır işlemleriyle üçgen bir biçime indirgedi [@hermite1851]. Smith köşegen biçimi on yıl sonra, tam sayılarda doğrusal denklem sistemlerini ve denklikleri incelerken buldu ve değişmez çarpanları minörlerin en büyük ortak bölenlerinin bölümleri olarak verdi [@smith1861]. Frobenius aynı teoremi 1879'da polinom matrisleri için ispatladı ve iki matrisin ne zaman benzer olduğuna karar vermek için kullandı [@frobenius1879]. Bu, @sec:pidm-canonical içindeki yöntemdir. Kaplansky 1949'da hangi halkalarda her matrisin bu türden bir köşegen biçimi olduğunu sordu [@kaplansky1949]. Esas ideal bölgeleri bunların arasındadır ama hepsi değildir.

Baer 1937'de bütün tam sayı dizilerinin grubunun serbest olmadığını ispatladı [@baer1937]. Specker 1950'de bu grubun sayılabilir alt gruplarının serbest olduğunu ve $\mathbb{Z}$'ye giden homomorfizmalarının yalnızca sonlu sayıda terimi gördüğünü buldu [@specker1950].

Kritik grup fizikten geldi. Dhar 1990'da, çok fazla tanesi olan bir noktanın komşularına devrildiği bir kum yığını modelini inceledi [@dhar1990]. Değişmeli özelliği ispatladı, @def:pidm-recurrent içindeki yanma testini buldu ve kalıcı konfigürasyonların, mertebesi indirgenmiş Laplace matrisinin determinantı olan bir grup oluşturduğunu gösterdi. Biggs 1999'da gruba adını verdi, onu Smith normal biçimiyle inceledi ve @exr:pidm-compute içindeki tekerlekler için hesapladı [@biggs1999].

## Buradan nereye

Bölüm 5, değişmeli grupların tensör çarpımlarını değişmez çarpanlarından hesaplar. A7, @thm:proj-steinitz sonucunu her Dedekind bölgesi için ispatlar ve böylece @sec:pidm-beyond içindeki tabloyu tamamlar. T2 bunu tam sayılar halkaları için kullanır. D3 matris-ağaç teoremini ispatlar ve bu bölümün son kısmı onu kritik gruba bağlar.

Mathlib'de [@mathlib2026], `Module.Basis.SmithNormalForm` ve `Submodule.smithNormalForm`, bir esas ideal bölgesi üzerindeki serbest modülün bir alt modüle uyarlanmış bir tabanını verir. Bu, @thm:snf-smith sonucunun içeriğidir. `ZMod.chineseRemainder`, @exr:pidm-lean içindeki halka izomorfizmasıdır ve `Matrix.aeval_self_charpoly` Cayley-Hamilton teoremidir. Hermite normal biçimi ve bir çizgenin kritik grubu henüz Mathlib'de yoktur.

## Başka kitaplar

[@dummitfoote2004, Bölüm 12] yapı teoremini ispatlar ve rasyonel biçimi ile Jordan biçimini ondan türetir; çok sayıda çözülmüş matris içerir. [@godsil2001, Bölüm 14] çip ateşlemeyi, kalıcı durumları ve bir çizgenin kritik grubunu ele alır.
