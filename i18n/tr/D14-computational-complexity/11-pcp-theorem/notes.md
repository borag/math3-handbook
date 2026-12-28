---
title: Notlar
source: content/D14-computational-complexity/11-pcp-theorem/notes.md
source_hash: "ebe418f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

L. Babai, L. Fortnow, L. Levin ve M. Szegedy 1991'de, hesaplamaların polilogaritmik zamanda kontrol edilmesi üzerine yazdı [@babaietal1991]. S. Arora ve S. Safra, $\mathrm{NP}$'yi, logaritmik sayıda parayla ve logaritmadan daha yavaş büyüyen sayıda bitle kontrol edilen ispatlarla nitelendirdi [@arorasafra1998]. Buna dayanarak Arora, C. Lund, R. Motwani, M. Sudan ve Szegedy sabit sayıda bite ulaştı [@aroraetal1998]. İki dergi makalesi 1998 tarihlidir. Böyle ispatlarla yaklaşımın zorluğu arasındaki bağlantı U. Feige, S. Goldwasser, L. Lovász, Safra ve Szegedy'den gelir [@feigeetal1996]. Doğrusallık testi M. Blum, M. Luby ve R. Rubinfeld'e aittir [@blumlubyrubinfeld1993]. M. Bellare, D. Coppersmith, J. Håstad, M. Kiwi ve Sudan, testin reddetme olasılığını Fourier katsayılarıyla uzaklığa bağladı [@bellareetal1996].

2007'de I. Dinur, aralık büyütmeyle ispatı yayımladı [@dinur2007]. Makalesi kısa ispatlar da verir: $3$-SAT için $\log_2(n \cdot \mathrm{polylog}(n))$ paralı ve sabit sayıda sorulu bir doğrulayıcı. Büyüklüğü $n$ olan devreler için, uzunluğu $n \cdot \mathrm{polylog}(n)$ olan ve $\mathrm{polylog}(n)$ soruyla kontrol edilen ispatlar E. Ben-Sasson ve Sudan'ın bir makalesindedir [@bensassonsudan2008]. Atama sınayıcıları I. Dinur ve O. Reingold'dan gelir [@dinurreingold2006].

## Buradan nereye

Bölüm 12, @cor:pcpg-max-three-sat sonucundan başlar ve bir çözüme ne kadar iyi yaklaşılabileceğini sorar.

## Başka kitaplar

[@arora2009, Bölüm 11] PCP teoremini ve yaklaşımın zorluğunu tanıtır; aynı kitabın 22. bölümü Fourier dönüşümüyle ispatlar verir. J. Radhakrishnan ve Sudan, Dinur'un ispatı üzerine bir derleme yazdı [@radhakrishnansudan2007].
