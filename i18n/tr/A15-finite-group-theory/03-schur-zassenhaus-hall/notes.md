---
title: Notlar
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/notes.md
source_hash: "bc50a9cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Schur'un projektif temsiller üzerine 1904 tarihli makalesi, mertebesi indeksiyle aralarında asal olan merkezî bir alt grup için bir tümleyen verir [@schur1904]. Zassenhaus genel teoremi 1937 tarihli ders kitabına yazdı. Varlığı Schur'a atfetti ve $N$ ya da $G/N$ çözülebilirken eşlenikliği ispatladı [@zassenhaus1937]. 1963'ün tek mertebeli gruplar teoremi bu varsayımı kaldırdı [@feitthompson1963]. Gaschütz, değişmeli normal $p$-alt grupları üzerine teoremini 1952'de, sonlu grupların genişlemeleri üzerine bir makalede yayımladı [@gaschutz1952].

P. Hall 1928'de, $m$ ile $n$ aralarında asalken mertebesi $mn$ olan çözülebilir bir grubun mertebesi $m$ olan bir alt grubu olduğunu ispatladı. Bunların hepsinin eşlenik olduğunu da ispatladı [@hall1928]. Karşıt 1937'de, tümevarımın başlangıcı olarak Burnside teoremiyle geldi [@hall1937]. Bir yıl sonra Sylow sistemleri üzerine makalesi çıktı [@hall1938]. Üç çözülebilir alt grup üzerine lemma, Wielandt'ın 1960'ta yayımladığı bir teoremin özel durumudur [@wielandt1960].

Huppert'in 1954 tarihli makalesi sonlu grupların maksimal alt grupları hakkındadır ve @thm:schz-huppert ona atfedilir [@huppert1954]. Carter kendi alt gruplarını 1961'de buldu [@carter1961]. Glauberman lemması 1964 tarihlidir [@glauberman1964].

## Buradan nereye

Aralarında asal etki, bu kitabın geri kalanında günlük bir araçtır. Bölüm 5 onu, bir grubun ne zaman normal bir $p$-tümleyeni olduğuna karar vermek için kullanır. Bölüm 6'da bir Frobenius grubu, mertebeleri aralarında asal olan bir yarı direkt çarpımdır ve çekirdek değişmeliyken tümleyenini @thm:schz-abelian bulur. Bölüm 11, @thm:schz-conjugacy ve @lem:schz-glauberman ifadelerindeki çözülebilirlik varsayımlarını kaldıran tek mertebeli gruplar teoreminin ispatına bakar. A10, @thm:schz-abelian ve @thm:schz-gaschutz teoremlerini $H^1$ ve $H^2$ gruplarıyla açıklar. Birincisi tümleyenlerin sınıflarını, ikincisi bir tümleyenin önündeki engeli betimler.

## Başka kitaplar

[@isaacs2008, Bölüm 3] tümleyenleri, Hall alt gruplarını ve aralarında asal etkiyi, Hall alt gruplarını aralarında asal etkiden önce vererek ele alır. [@kurzweil2004, Bölüm 3, 6 ve 8] daha kısadır ve gruplar üzerinde etki eden gruplara bütün bir bölüm ayırır. [@huppert1967, Bölüm I ve VI], Sylow sistemleri, Carter alt grupları ve süperçözülebilir gruplarla en uzun anlatımdır. [@aschbacher2000, Bölüm 6] özlüdür. Algoritmalar için bkz. [@holt2005].

Mathlib'de Schur-Zassenhaus teoreminin varlık kısmı `Subgroup.exists_right_complement'_of_coprime` olarak vardır; aynısı, tümleyen öbür tarafta olacak biçimde de vardır [@mathlib2026]. Tümleyenlerin eşlenikliği, Hall alt grupları, aralarında asal etki, Carter alt grupları ve süperçözülebilir gruplar orada yoktur.
