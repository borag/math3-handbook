---
title: Notlar
source: content/F5-computability/04-partial-recursive/notes.md
source_hash: "c37b1aef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Herbrand 1931'de Gödel'e yazdığı bir mektupta, hesaplanabilir fonksiyonların denklem sistemleriyle tanımlanmasını önerdi. Gödel de 1934 tarihli Princeton derslerinde bu öneriyi kesin hâle getirdi ve bir fonksiyonun değerlerini denklemlerinden türetmek için kurallar verdi [@godel1934]. Kleene 1936'da bu genel özyinelemeli fonksiyonların, Bölüm 3'teki kurallarla en küçük sayı operatörü $\mu$ ile birlikte verildiğini ispatladı. İspatında, bir denklem sisteminden gelen türetimleri sayılarla kodladı. @sec:murec-from-machines da bir programın çalışmalarını aynı biçimde kodlar. Böylece ilk normal biçim teoremini verdi [@kleene1936]. Kısmi fonksiyonlar ve onlarla birlikte bu bölümdeki teorinin biçimi iki yıl sonra geldi: Kleene aramanın sonsuza kadar sürmesine izin verdi.

Church 1936'da, etkili bir yöntemle hesaplanabilen fonksiyonların tam da λ-tanımlanabilir fonksiyonlar, ya da buna denk olarak genel özyinelemeli fonksiyonlar olduğunu önerdi [@church1936a]. Turing, Cambridge'de tek başına çalışarak aynı yıl makinelerini ve hesap yapan bir insanın çözümlemesini verdi [@turing1937]. Post da Turing'inkine yakın bir model tanımladı [@post1936]. Kleene 1943'te bu iddiaya *Church tezi* adını verdi. 1952 tarihli kitabında ise Turing hesaplanabilir fonksiyonların hesaplanabilir fonksiyonlar olduğu iddiası için *Turing tezi*nden de söz etti [@kleene1952]. Ortak ad daha sonra geldi.

Bölüm 1'deki yazmaç makinelerini Minsky ile Shepherdson ve Sturgis tanımladı. Bu yazarlar, makinelerin hesapladığı fonksiyonların tam da kısmi özyinelemeli fonksiyonlar olduğunu ispatladı [@minsky1961; @shepherdson1963]. Gandy, paralel çalışan makineleri de kapsamak için 1980'de mekanizmalara ilişkin ilkelerini ortaya koydu [@gandy1980]. Wolfram, 110 kuralının herhangi bir Turing makinesini simüle edebileceğini bir sanı olarak öne sürmüştü ve Cook bunu ispatladı [@cook2004].

Soare 1996'da, konunun ele aldığı şey neyin hesaplanabileceği olduğundan, ona özyineleme yerine hesaplanabilirlik denmesi gerektiğini savundu. Tezin tarihini bu bakış açısından anlattı [@soare1996]. Bu cilt onun kullanımını izler.

## Buradan nereye

Bölüm 5, λ-hesabını @fig:murec-opening içindeki çembere ekler. Bölüm 6, normal biçimin vaat ettiği evrensel programı yazar ve durma probleminin karar verilemez olduğunu ispatlar. Bölüm 7, programlarla ilgili başka problemleri ona indirger ve Rice teoremini ispatlar. Bölüm 8, @exr:murec-graph içindeki kümeleri, yani kısmi özyinelemeli fonksiyonların tanım kümelerini, hesaplanabilir sayılabilir kümeler olarak inceler ve Kleene'nin özyineleme teoremini ispatlar. Bölüm 9, her kısmi özyinelemeli fonksiyonun grafiğini fonksiyonun terimini izleyerek ve normal biçimi kullanarak bir aritmetik formülle tanımlar. F2'nin @prop:inc-representability olarak ifade ettiği temsil edilebilirliği ispatlar ve Gödel teoremini durma probleminin karar verilemezliğinden çıkarır. Bölüm 14, bir hesaplamanın ne kadar sürdüğünü sorar ve bu bölümdeki tezin yerine polinom zamana ilişkin bir tez koyar.

## Başka kitaplar

[@cutland1980], sınırsız yazmaç makinelerinin hesapladığı fonksiyonların tam da kısmi özyinelemeli fonksiyonlar olduğunu ispatlar. Bir yönde bileşke, özyineleme ve minimizasyon için programlar, öbür yönde çalışmaların bir kodlamasını kullanır. Bu bölüm de aynısını yapar. Kitap, Church tezini Bölüm 3'te tartışır. [@kleene1952], denklem sistemleri ve Turing makineleri için normal biçim teoremini ispatlar ve iki tezi ifade eder. Mathlib, `Nat.Partrec`'i, `eval` ve `evaln` yorumlayıcılarıyla birlikte `Nat.Partrec.Code` kodlarını ve kodlaması olan tipler arasındaki tam fonksiyonlar için `Computable`'ı tanımlar [@mathlib2026]. `Mathlib/Computability/TuringMachine/ToPartrec.lean` dosyası, kısmi özyinelemeli fonksiyonları kendi modeli üzerinden Turing makinelerine derler ve @sec:murec-mathlib bu tanımları okur.
