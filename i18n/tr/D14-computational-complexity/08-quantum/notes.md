---
title: Notlar
source: content/D14-computational-complexity/08-quantum/notes.md
source_hash: "c8b2b566"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

R. P. Feynman'ın, fiziğin bilgisayarlarla simülasyonu üzerine makalesi 1982 tarihlidir [@feynman1982]. Kopyalanamazlık teoremi aynı yıldandır [@wootterszurek1982]. D. Deutsch 1985'te evrensel bir kuantum bilgisayarı betimledi [@deutsch1985]. L. K. Grover'ın algoritması 1996 tarihlidir [@grover1996].

SIAM Journal on Computing dergisinin 1997 tarihli bir sayısı bu bölümün arkasındaki beş makaleyi içerir: E. Bernstein ve U. Vazirani'nin kuantum karmaşıklık teorisi üzerine makalesi [@bernsteinvazirani1997], Simon'ınki [@simon1997], Shor'unki [@shor1997], C. H. Bennett, Bernstein, G. Brassard ve Vazirani'ninki [@bennett1997a] ve Adleman, DeMarrais ve Huang'ınki [@adlemandemarrais1997]. Bernstein ve Vazirani $\mathrm{BPP} \subseteq \mathrm{BQP} \subseteq \mathrm{P}^{\mathrm{\#P}}$ olduğunu ispatladı. L. Fortnow ve J. Rogers 1999'da, $\mathrm{BQP}$ içindeki bir kâhinin $\mathrm{PP}$'yi büyütmediğini ve belirli bir kâhinle, polinom hiyerarşisi sonsuz olduğu hâlde, $\mathrm{P} = \mathrm{BQP}$ olduğunu ispatladı [@fortnowrogers1999].

24 Eylül 2026 tarihli, hakem denetiminden geçmemiş bir ön baskıda OpenAI, sabit derinlikli kuantum devreleri için bir alt sınır iddia ediyor [@openai2026at]. Devrelerin polinom sayıda kübiti, bir kübit üzerindeki bütün kapıları ve herhangi sayıda girdisi olan Toffoli kapıları vardır. İddia, bunların pariteyi hiçbir sabit pozitif avantajla hesaplayamadığıdır. Bu kitaptaki hiçbir ispat bunu kullanmaz.

## Buradan nereye

Bölüm 9, hangi ispatların her kâhinle geçerli olduğunu sorar. @cor:bqpc-simon-oracle ve @cor:bqpc-np-oracle içindeki iki kâhin ve @thm:bqpc-pp içindeki yollar bunun örnekleridir. Shor ve Grover algoritmaları ve hataları düzelten devreler C38 Kuantum Hesaplama cildine aittir.

## Başka kitaplar

[@arora2009, Bölüm 10] kuantum hesaplama hakkındadır. [@nielsenchuang2010] kitabında Bölüm 4 kuantum devrelerini, Kısım 4.4'te ölçümle birlikte, Bölüm 6 ise aramayı ve alt sınırını ele alır. [@kitaev2002] kitabı klasik ve kuantum hesaplamayı birlikte ele alır. Üçü de karmaşık genlikler kullanır.
