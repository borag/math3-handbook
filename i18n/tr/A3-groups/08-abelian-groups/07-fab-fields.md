---
title: Bir cisim üzerinde ve tam sayılar üzerinde
source: content/A3-groups/08-abelian-groups/07-fab-fields.md
source_hash: "55df11cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki Smith biçiminin A2'de bir ikizi vardır. Orada elemanlar tam sayılar yerine polinomlardır. Bu kısım ikisini karşılaştırır. Kitabın geri kalanı bu kısma bağlı değildir.

## $F[x]$ üzerinde Smith biçimi {#sec:fab-fields-link link=A2}

A2, Bölüm 7, bir $F$ cismi üzerindeki kare $M$ matrisini, elemanları $F[x]$ içindeki polinomlar olan $xI - M$ matrisi aracılığıyla inceler. $F[x]$ halkasında kalanlı bölme vardır ve bu bölmede mutlak değerin yerini derece tutar. Bu yüzden @sec:fab-smith kısmındaki algoritma $F[x]$ üzerinde değişmeden çalışır: derecesi en küçük olan bir elemanı seçin, bölün ve tekrarlayın. Sonuç, @def:rcf-smith-form ile verilen $F[x]$ üzerindeki [[smith-form|Smith biçimi]] olur. Köşegende $d_1 \mid d_2 \mid \dots$ koşulunu sağlayan monik polinomlar bulunur. Biçimin tekliği, @prop:fab-smith-minors içindeki gibi minörlerin en büyük ortak bölenleriyle ispatlanır.

$M$ matrisinin [[invariant-factors|değişmez çarpanları]] bu Smith biçiminin köşegen elemanlarıdır ve $M$ matrisinin [[rational-canonical-form|rasyonel kanonik biçimini]] verirler (@thm:rcf-rational-form). $M$ matrisinin [[elementary-divisors|elemanter bölenleri]], değişmez çarpanların ayrıştığı indirgenemez polinomların kuvvetleridir. İki teori satır satır birbirine karşılık gelir.

| $\mathbb{Z}$ üzerinde, bu bölüm | $F[x]$ üzerinde, A2, Bölüm 7 |
| --- | --- |
| sonlu üreteçli bir değişmeli $G$ grubu | $x$'in $M$ olarak etki ettiği $F^n$ uzayı |
| bir $A$ bağıntı matrisi | $xI - M$ matrisi |
| $\det = \pm 1$ olan unimodüler $P$ ve $Q$ | $\det$ değeri sabit ve sıfırdan farklı olan tersinir $P$ ve $Q$ |
| $\mathbb{Z}$ içinde değişmez çarpanlar $d_1 \mid \dots \mid d_t$ | $F[x]$ içinde değişmez çarpanlar $d_1 \mid \dots \mid d_s$ |
| $G \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ | $M$, rasyonel kanonik biçime benzerdir |
| $p^a$ biçiminde elemanter bölenler | elemanter bölenler, indirgenemez polinomların kuvvetleri |
| $\lvert G \rvert = d_1 \cdots d_t$ | $\chi_M = d_1 \cdots d_s$ |
| $G$'nin üssü $d_t$'dir | $M$'nin minimal polinomu $d_s$'dir |

Son satır, sonlu bir değişmeli grubun üssünün ve bir matrisin minimal polinomunun aynı rolü oynadığını söyler: her biri her şeyi sıfırlayan en küçük elemandır. İki sütunun ortak zemini, esas ideal bölgesi üzerindeki modüller teorisidir. Esas ideal bölgesi, her idealin tek bir elemanla üretildiği bir halkadır. $\mathbb{Z}$ ve $F[x]$ böyle halkalardır. A4, Bölüm 9, yapı teoremini böyle bütün halkalar için bir kez ispatlar ve tablonun iki sütunu da bu teoremin özel durumlarıdır.
