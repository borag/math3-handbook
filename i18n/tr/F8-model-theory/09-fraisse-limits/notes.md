---
title: "Notlar"
source: content/F8-model-theory/09-fraisse-limits/notes.md
source_hash: "59998207"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Fraïssé, sıralamaların özelliklerinin bağıntılara genişletilmesi üzerine makalesini 1954'te yayımladı [@fraisse1954]. Erdős ve Rényi 1963'te asimetrik çizgeler üzerine yazdı [@erdosrenyi1963]. Rado, Kısım 9.1'in basamak çizgesini 1964'te kurdu ve her sayılabilir çizgenin onun üretilmiş bir alt çizgesi olduğunu ispatladı [@rado1964].

Henson 1971'de Rado'nun çizgesinin ultrahomojen olduğunu gösterdi. Aynı makalede, her $p \geq 3$ için, $p$ köşeli tam alt çizgesi olmayan ultrahomojen evrensel bir çizge kurdu [@henson1971].

Gurevich sıfır-bir yasasının tarihini anlatır [@gurevich2023]. Glebsky yasayı 1966'da Moskova'daki Uluslararası Matematikçiler Kongresi'nde duyurdu. 1969'da üç öğrencisi Kogan, Liogonky ve Talanov ile birlikte bir ispat yayımladı [@glebskii1969]. Fagin yasayı bağımsız olarak buldu ve 1972'de duyurdu; makalesi 1976'da çıktı [@fagin1976]. Fagin'in ispatı, Gaifman'a atfettiği tam bir teori kullanır [@gaifman1964a].

Lachlan ve Woodrow 1980'de sayılabilir bütün ultrahomojen çizgeleri buldu [@lachlanwoodrow1980]. Cherlin sayılabilir bütün ultrahomojen yönlü çizgeleri buldu [@cherlin1998]. Kechris, Pestov ve Todorcevic 2005'te limitleri topolojik dinamikle birleştirdi [@kechrispestovtodorcevic2005].

## Buradan nereye

Bölüm 12 rastgele çizgenin kararlı olmadığını gösterir. Planlanan F19 cildi, rastgele çizgenin teorisini de içeren bir sınıf olan basit teorileri ele alır. D7 cildinde Bölüm 11, farklı bir limit kavramı olan yoğun çizgelerin limitlerini ele alır.

Kısım 9.7'nin sorusu üzerine yeni çalışmalar henüz hakem incelemesinden geçmemiştir ve bu bölümün hiçbir akıl yürütmesi onları kullanmaz. Carter 28 Kasım 2026'da, her $k$ için, üçgensiz çizgelerin $k$ köşeye ait genişletme aksiyomlarını sağlayan üçgensiz sonlu bir çizge kurduğunu öne süren bir ön baskı yayımladı [@carter2026]. Martinez Lockhart 16 Aralık 2026'da, sonlu bir bağıntı dilinde serbest amalgamlaması olan bir sınıfın her Fraïssé limitinin sözde sonlu olduğunu öne süren bir ön baskı yayımladı [@martinezlockhart2026].

## Başka kitaplar

- Fraïssé kuruluşunun lisansüstü bir kitapta ele alınışı [@hodges1993, Bölüm 7].
- Fraïssé limitlerinin kısa bir anlatımı [@tentziegler2012, Kısım 4.4].
- Ultrahomojen yapılar üzerine, sınıflandırmalarıyla birlikte bir derleme makalesi [@macpherson2011].
- Ultrahomojen çizgelerin listelerini içeren ders notları [@hubicka2019].
- Mathlib kütüphanesinde yaş `FirstOrder.Language.age`, sınıflar `FirstOrder.Language.IsFraisse`, limitin tekliği `FirstOrder.Language.IsFraisseLimit.nonempty_equiv`, @thm:frai-age de `FirstOrder.Language.exists_countable_is_age_of_iff` adıyla bulunur [@mathlib2026].
