---
title: Notlar
source: content/A2-advanced-linear-algebra/01-vector-spaces/notes.md
source_hash: "e851f36a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sonlu cisimler önce aritmetik olarak ortaya çıktı. Fermat, Euler ve Gauss bir asal modülüne göre kalanlarla hesap yaptı. 1830'da Évariste Galois bunlara “sanal” kökler ekledi ve $p^n$ elemanlı cisimleri buldu. Almanca Körper olan cisim sözcüğü, dört işlem altında kapalı sayı kümeleri için bu sözcüğü kullanan Richard Dedekind'e aittir. Ernst Steinitz, 1910'da cisimlerin ilk soyut teorisini yazdı [@steinitz1910]. @sec:fld-fields kısmındaki karakteristiği ve asal cismi o tanımladı. @sec:fld-change-of-field kısmındaki gibi, Dedekind'in bir vektör uzayının boyutu olarak zaten görmüş olduğu genişlemenin derecesini de kullandı.

$\mathbb{R}$'nin $\mathbb{Q}$ üzerindeki tabanı 1905'te ortaya çıktı. Georg Hamel, $f(x + y) = f(x) + f(y)$ denkleminin sürekli olmayan çözümlerini bulmak için bu tabanı kullandı [@hamel1905]. Hamel, Zermelo'nun 1904 tarihli iyi sıralama teoremini kullandı. Bu teorem o sırada çok tartışılıyordu. Gregory Moore, seçim aksiyomunun nasıl olağan bir araç hâline geldiğini anlatır [@moore1982]. Max Zorn, maksimum ilkesini 1935'te dört sayfalık bir notta önerdi. Notun amacı, cebirde iyi sıralamaların yerine daha basit bir araç koymaktı [@zorn1935]. Kazimierz Kuratowski 1922'de benzer bir ilke yayımlamıştı, Felix Hausdorff da 1914'te ilişkili bir ilke yayımlamıştı [@hausdorff1914]. Ama lemmaya adını veren, Zorn'un cebirde pek çok kullanımı olan biçimi oldu.

## Buradan nereye

Bölüm 2, bir uzayın bir alt uzaya göre bölümünü, yani $V/W$ uzayını kurar. Bu uzay, seçim gerektirmeyen ve tümleyenin yerini tutan bir yapıdır. Bölüm 3, $\operatorname{Hom}(V, F)$ uzayını, yani dual uzayı inceler. Orada bu bölümdeki sonsuz boyutlu örnekler önem kazanır: $F[x]$ sayılabilir boyutludur, ama $F^{\mathbb{N}}$'nin bir kopyası olan duali öyle değildir. Kesim II, genel bir cisim üzerinde $\operatorname{End}(V)$ içinde çalışır. Bölüm 7'deki rasyonel kanonik biçim, $\mathbb{F}_p$ dâhil her cisim üzerinde geçerlidir. Kule yasası ve sonlu cisimler, A5 Galois Teorisi'nin başlangıç noktasıdır. Sonlu cisimler ayrıca A1'in Kısım 4.7'deki kodları ve kodlama ile kriptografi üzerine sonraki ciltlerdeki kodları taşır. A6'nın konusu olan modüller, skalerleri bir cisimden değil bir halkadan gelen vektör uzaylarıdır. Bu bölümün pek çok sonucu o zaman geçersiz olur ve A6 hangilerinin ayakta kaldığını açıklar.

## Başka kitaplar

[@roman2008, Bölüm 1] en başından itibaren herhangi bir cisim üzerinde çalışır ve tabanların varlığını ve değişmezliğini bizim yaptığımız gibi Zorn lemmasıyla ispatlar. [@halmos1958, Bölüm 1], genel bir cisim üzerindeki uzayların klasik kısa işlenişidir. [@axler2024, Bölüm 3], doğrusal dönüşümler uzayını ve matrisleri, $\mathbb{R}$ ve $\mathbb{C}$ üzerinde, @sec:fld-hom ile aynı biçimde işler. [@lidl1997, Bölüm 2], sonlu cisimler için standart kaynaktır. [@stanley2012, Kısım 1.7], $\mathbb{F}_q^n$ uzayının alt uzaylarını sayar ve Gauss binom katsayılarını binom katsayılarının $q$-analogları olarak gösterir. [@aigner2018, Bölüm 10], Hilbert'in üçüncü probleminin tam çözümünü, @exr:fld-dehn içindeki Dehn değişmeziyle birlikte verir.
