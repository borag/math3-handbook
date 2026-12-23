---
title: "Notlar"
source: content/T5-local-fields/03-hensels-lemma/notes.md
source_hash: "1c70d0c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hensel $p$-adik sayıları 1897'de tanıttı [@hensel1897] ve cebirlerini 1908 tarihli kitabında işledi [@hensel1908]. Adını taşıyan lemma orada çarpanlara ayrılışlar için geçer: $p$'nin, bir resültanta göre yeterince yüksek bir kuvveti modülünde çarpanlara ayrılan bir polinom $\mathbb{Q}_p$ üzerinde de çarpanlara ayrılır. Düşünce daha eskidir. Gauss, *Disquisitiones*'in bastırmadığı bir kısmında, $p$ modülündeki çarpanlara ayrılışları $p$'nin kuvvetlerine yükseltti [@frei2007].

Rychlík yalnızca $\mathbb{Q}_p$ cisimleriyle değil, genel olarak tam değerlemeli cisimlerle çalıştı [@rychlik1924]. Krull 1932'de genel değerlemeleri inceledi [@krull1932]. Bu çerçevede tamlık doğru koşul değildir ve lemmanın kendisi bir halkanın bir özelliği oldu. Azumaya bu özelliği olan halkalara Hensel'in adını verdi [@azumaya1951]. Nagata, verilen bir yerel halkanın üstündeki en küçük Hensel halkasını kurdu ve onu cebirin bir aracı yaptı [@nagata1962]. Schmidt ise daha 1933'te, denk olmayan ve aşikâr olmayan iki mutlak değer için tam olan bir cismin ayrılabilir kapalı olduğunu göstermişti [@schmidt1933].

Zassenhaus 1969'da $\mathbb{Z}$ üzerindeki polinomları iki katına çıkan duyarlıkla yükseltmelerle çarpanlarına ayırmayı önerdi [@zassenhaus1969]. Çarpımlar arasında aramanın süresi kötü durumlarda üstel olarak büyür. Lenstra, Lenstra ve Lovász'ın kafes yöntemi bu engeli 1982'de kaldırdı [@lenstralenstralovasz1982]. Kısa vektörler için aynı algoritma bugün sayı teorisinin başka birçok alanında kullanılır.

## Buradan nereye

Bölüm 4 birim kökleri basamak olarak kullanır ve birimler grubunu betimler. Bölüm 5'te @cor:lhen-ends, bir mutlak değerin sonlu bir genişlemeye genişlemesini verir ve Newton çokgeni onu inceltir. Bölüm 6 dallanmamış genişlemeleri @prop:lhen-roots-of-unity ve basit köklerin yükseltilmesiyle sınıflandırır. Bölüm 12, bir kuadratik formun $\mathbb{Q}_p$'de bir sıfırı olup olmadığına sonlu sayıda denklikle karar verir. @exr:lhen-selmer-small içindeki denklem, bütün $\mathbb{Q}_p$'lerdeki ve $\mathbb{R}$'deki sıfırların her zaman bir rasyonel sıfır vermediğini gösterir.

Hensel halkaları, étale topolojide geometrinin yerel halkalarıdır. Değişmeli cebirde onlar için yaklaşım teoremleri vardır: iyi varsayımlar altında, tamlamada bir çözümü olan bir denklem sisteminin Hensel halkasında da bir çözümü vardır.

## Başka kitaplar

[@neukirch1999, Bölüm II, Kısım 4 ve 6] lemmayı tam cisimler ve Hensel cisimleri için ispatlar. İki uçtaki katsayıları kullanışımız onu izler. [@cassels1986, Bölüm 4 ve 6] denklemlere birçok uygulama içerir. [@serre1973, Bölüm II] $\mathbb{Z}_p$ üzerinde birkaç bilinmeyeni, kuadratik formları göz önünde tutarak ele alır.

Mathlib'de $\mathbb{Z}_p$ için Newton biçimi `hensels_lemma` olarak ve `HenselianLocalRing` sınıfı vardır. Bir ideali olan bir halka için olan `HenselianRing` sınıfının tam halkalar için örneği vardır [@mathlib2026]. `HenselianLocalRing.TFAE` teoremi köklerle verilen tanımları karşılaştırır. Çarpanlarla olan biçim kullandığımız sürümde yoktur, dolayısıyla @thm:lhen-factorization ve @thm:lhen-henselian teoreminin 2. maddesi bu el kitabının Lean metni için açık görevlerdir.
