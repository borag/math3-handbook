---
title: Notlar
source: content/D14-computational-complexity/09-barriers/notes.md
source_hash: "398e12c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

T. Baker, J. Gill ve R. Solovay, $\mathrm{P}$ ve $\mathrm{NP}$ için iki kâhini 1975'te yayımladı [@baker1975]. J. Hartmanis ve J. E. Hopcroft 1976'da, $\mathrm{P} = \mathrm{NP}$ sorusunun görelileştirilmiş bazı biçimlerinin biçimselleştirilmiş kümeler teorisinde cevaplanamayacağını gösterdi [@hartmanis1976].

C. H. Bennett ve Gill rastgele kâhini 1981'de inceledi [@bennettgill1981]. Rastgele bir $A$ için, logaritmik alan sınıfı, $\mathrm{P}^A$, $\mathrm{NP}^A$, $\mathrm{PP}^A$ ve $\mathrm{PSPACE}^A$ sınıflarından her birinin, $1$ olasılıkla, bir sonrakinin öz alt kümesi olduğunu ispatladılar. Ayrıca, böyle sınıflar üzerine bir önermenin, rastgele bir kâhin için $1$ olasılıkla doğruysa kâhinsiz de doğru olduğu sanısını ortaya attılar. @pit:barr-random-oracle, önermenin türünün neden sınırlanması gerektiğini gösterir.

H. Buhrman, L. Fortnow ve T. Thierauf 1998'de, $\mathrm{NEXP}$'in üzerinde yer alan, rastgele bitli bir sınıfın $\mathrm{P/poly}$ içinde olmadığını ispatladı [@buhrmanfortnowthierauf1998]. Belli bir kâhinle bu yanlıştır, dolayısıyla ispat görelileşmez. Aaronson ve Wigderson teoremin cebirselleştiğini gösterir [@aaronsonwigderson2009]. “Cebirselleştirme” terimini ve @sec:barr-algebrization kısmının çoğunu onlar ortaya koydu. Makaleleri ayrıca, @thm:barr-algebrization, Madde 1 için verdiğimiz ispattaki $L_A$ kümesinin çok doğrusal bir genişletmeyle neden kolay olduğunu A. Juma, V. Kabanets, C. Rackoff ve A. Shpilka'nın bir gözlemiyle açıklar.

## Buradan nereye

Bölüm 10, her kâhinle geçerli olmayan ve cebirselleşen bir teorem ispatlar. Devreler ve ispatlar üzerine olan cilt (D24) zayıf devreler için alt sınırlar ispatlar ve @sec:barr-natural ile @sec:barr-ways-around arasındaki kısımları kullanır.

## Başka kitaplar

[@arora2009, Bölüm 3] köşegenleştirme ve kâhinler hakkındadır. [@arora2009, Bölüm 23] doğal ispatları ele alır.
