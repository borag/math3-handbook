---
title: "Notlar"
source: content/A10-homological-algebra/12-derived-categories/notes.md
source_hash: "1c4263a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Grothendieck, 1961'deki yerel kohomoloji seminerinden sonra bütün şemalar için bir dualite teorisi istiyordu ve bunun için gereken homolojik cebir yoktu. Öğrencisi Verdier onu 1963'te türetilmiş ve üçgenlenmiş kategorilerle sağladı [@weibel1999]. Tezin tamamı çok daha sonra basıldı [@verdier1996]. Grothendieck, Hartshorne'un 1963 ve 1964'te Harvard'da yürüttüğü bir seminer için dualite üzerine notlar yazdı. Seminerin ders notları [@hartshorne1966], türetilmiş kategoriler için yaygın bir ilk kaynak oldu. 1966 ve 1967'nin cebirsel geometri seminerinde Grothendieck, genel bir Riemann-Roch teoremi için mükemmel kompleksleri kullandı [@weibel1999].

1978'de Bernstein, Gelfand ve Gelfand, dereceli modüllerin iki farklı Abel kategorisinin aynı sınırlı türetilmiş kategoriye sahip olduğunu buldu. Demek ki kalp belirlenmiş değildir ve bu bir sürprizdi [@weibel1999]. @def:dcat-t-structure tanımındaki t-yapıları, Beilinson, Bernstein ve Deligne'in pervers demetler üzerine çalışmasından gelir [@beilinsonbernsteindeligne1982].

Uzun süre yazarların çoğu, çözülümleri bilindiği için, bir yandan sınırlı kompleksler kullandı. 1988'de Spaltenstein, tanımını J. Bernstein'a atfettiği K-injektif komplekslerle, sınırsız olanları çözdü [@spaltenstein1988]. Bökstedt ve Neeman dönüşüm teleskopunu topolojiden aldı ve onu, sayılabilir direkt toplamları olan her üçgenlenmiş kategoride oluşturdu; @thm:dcat-unbounded için ispatımız budur [@bokstedtneeman1993]. Spaltenstein'ın çalışmasını ancak kendi makaleleri dizildikten sonra duyduklarını yazarlar.

## Buradan nereye

Bölüm 13 funktörleri türetilmiş kategorilere genişletir. $\mathbf{R}F$ ve $\mathbf{L}F$'yi tanımlamak için @thm:dcat-injectives ve @thm:dcat-unbounded teoremlerini kullanır ve iki halkanın ne zaman aynı türetilmiş kategoriye sahip olduğunu sorar. @thm:dcat-perfect teoremindeki mükemmel kompleksler bu sorunun aracıdır.

Planlanan G14 cildi (Şemaların Kohomolojisi), bir şema üzerindeki modül demetlerinin türetilmiş kategorisini kullanır.

Mathlib [@mathlib2026] `DerivedCategory`'yi, herhangi bir Abel kategorisi için, komplekslerin kuazi izomorfizmalardaki yerelleştirilmesi olarak tanımlar. $\operatorname{Ext}$'i de kaydırmalar arasındaki bir morfizma grubu olarak tanımlar, dolayısıyla orada @thm:dcat-ext tanıma yakındır. K-injektif kompleksler `CochainComplex.IsKInjective` sınıfıdır, t-yapıları da `CategoryTheory.Triangulated.TStructure`'dır.

## Başka kitaplar

[@gelfandmanin2003] türetilmiş kategorileri merkezine alır ve t-yapılarını ispatlarla ele alır. [@weibel1994] son bölümünde sınırlı durumu ve modüller için sınırsız durumu işler. [@kashiwaraschapira2006] Grothendieck kategorileriyle çalışır ve orada K-injektif çözülümlerin varlığını ispatlar. [@verdier1996], kurmayı bütün ayrıntısıyla okumak için hâlâ iyi bir yerdir.
