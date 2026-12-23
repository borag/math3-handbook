---
title: "Notlar"
source: content/G13-schemes/07-proj/notes.md
source_hash: "2e0bcf6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Serre 1955'te cebirsel kapalı bir cisim üzerindeki projektif uzayda demetlerle çalıştı. Makalesinde $\mathbb{P}^r$ üzerindeki bir fonksiyon, yerel olarak, aynı dereceden iki homojen polinomun bir $P/Q$ kesridir. Polinom halkası üzerindeki dereceli modüller $\mathbb{P}^r$ üzerindeki demetleri verir [@serre1955]. Grothendieck, homojen asalların spektrumunu, derecelendirmesi olan her halka için, *Éléments*'ın ikinci parçasının 2. kısmında tanımladı [@grothendieck1961a]. Aynı parçada projektif morfizmalar (Tanım 5.5.2) ve bunların has olduğu teoremi (Teorem 5.5.3) vardır. Bir kapalı alt şemanın patlatmasını bir Rees cebirinin Proj'u olarak tanımlar (Tanım 8.1.3).

*Éléments*, Teorem 5.6.1'e “Chow lemması” adını verir. Chow'un kendi 1957 makalesi homojen varyetelerin projektif gömmesi üzerinedir [@chow1957]. Projektif olmayan has varyeteleri ilk olarak Nagata buldu: *Éléments*, onun örneklerini Açıklama 5.5.4'te anar. @ex:prj-hironaka örneğinin pürüzsüz üç boyutlu varyetesi, Hironaka'nın karmaşık manifoldların deformasyonları üzerine bir makalesinden gelir [@hironaka1962].

## Buradan nereye

Bölüm 8, her dereceli modüle bir demet eşler ve kapalı alt şemalar ideal demetleri olur. Bölüm 9, $\mathbb{P}^n$'ye giden morfizmaları doğru demetleriyle betimler ve patlatmanın evrensel özelliğini ispatlar. Bölüm 12, her şemadan $\mathbb{P}^n$'ye giden morfizmaları bir funktör olarak betimler. Rees cebiri A7'nin Bölüm 8'indedir. $\bigoplus_n I^n/I^{n + 1}$ dereceli halkası orada tanımlanır ve Bölüm 9'da incelenir; Hilbert polinomu da Bölüm 9'dadır. Yok etme oranın Bölüm 13'ündedir. Projektif varyeteler, Segre gömmesi ve noktaların patlatmaları G7'nin Bölüm 2, 3 ve 9'undadır.

Mathlib'de [@mathlib2026] şema `AlgebraicGeometry.Proj`'dur. @thm:prj-proj teoreminin izomorfizması `Proj.basicOpenIsoSpec`, $\operatorname{Spec} S_0$'a morfizma ise `Proj.toSpecZero`'dur. Kütüphane bu morfizmanın ayrılmış olduğunu ve $S_\bullet$, $S_0$ üzerinde sonlu üreteçli bir cebir ise has olduğunu gösterir. Bir kapalı alt şemanın patlatmasını orada bulamadık.

## Başka kitaplar

Hartshorne, Proj'u Bölüm II, Kısım 2'de kurar ve Kısım 4'te projektif morfizmaların has olduğunu gösterir [@hartshorne1977]. Kısım 7'deki patlatmaları Noether şemaları üzerinde koherent ideal demetlerini kullanır. Vakil'de Proj Bölüm 4'te, patlatmalar Bölüm 22'dedir ve Vakil “projektif”in farklı tanımlarını sık sık karşılaştırır [@vakil2025]. Görtz ve Wedhorn projektif morfizmaları Bölüm 13'te herhangi bir taban üzerindeki kuazi koherent dereceli cebirler için ele alır [@gortzwedhorn2010]. Eisenbud ve Harris projektif şemaların ve $\mathbb{Z}$ üzerindeki patlatmaların birçok resmini çizer [@eisenbudharris2000]. Stacks Project “projektif” ve “H-projektif” adlarını ayrı tutar: ikincisi @def:prj-projective tanımıdır [@stacksproject2026].
