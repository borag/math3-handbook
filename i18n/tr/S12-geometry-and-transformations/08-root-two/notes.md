---
title: Notlar
source: content/S12-geometry-and-transformations/08-root-two/notes.md
source_hash: "db426564"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Babil kâtipleri $\sqrt{2}$ için iyi bir değeri yaklaşık 4000 yıl önce biliyordu. YBC 7289 tableti bu değeri yaklaşık altı basamakla verir [@oconnor2000py]. Ama tabletlerde, bu değerin tam olup olamayacağını soran hiçbir şey yoktur.

Bu soruyu Yunanlılar sordu. Pisagor'un izleyicileri, iki uzunluğun oranının her zaman iki doğal sayının oranı olduğuna inanıyordu. M.Ö. 400'lü yıllarda bir ara, bunlardan biri bir karenin köşegeni ile kenarının böyle bir orana sahip olmadığını buldu. Yunanlılar bu iki uzunluğa “ortak ölçüsü olmayan” uzunluklar dediler: ne kadar küçük olursa olsun hiçbir küçük uzunluk, ikisinin de içine bir doğal sayı kadar kez sığmaz. Sonraki yazarlar, Hippasos adlı bir Pisagorcunun bu gerçeği açıklayınca denizde boğulduğuna dair bir hikâye anlatır. Hikâye doğru olmayabilir. Aristoteles, @sec:irr-proof içinde okuduğunuz tek ve çift sayılarla yapılan ispatı anlatır [@heath1921v1].

@sec:irr-doubled-square içindeki alanı iki katına çıkan kare, Platon'un *Menon* diyaloğundan gelir. Platon ikinci bir diyalog olan *Theaitetos*'ta, öğretmeni Kyreneli Theodoros'un $\sqrt{3}$, $\sqrt{5}$ ve $\sqrt{17}$'ye kadar olan öbür köklerin irrasyonel olduğunu tek tek ispatladığını söyler. Theodoros'un genel bir sonucu yoktu. Genç öğrencisi Theaitetos bunun üzerine bütün durumları bir arada kapsayan bir kural aradı [@oconnor1999th]. @thm:irr-whole-root böyle bir kuraldır.

::: note {for=history}
Biliyor musunuz? $\pi$'nin irrasyonel olduğunun ispatı, $\sqrt{2}$ için yapılan ispattan çok daha zordur. İlk ispatı Johann Heinrich Lambert 1768 tarihli bir makalede verdi [@oconnor2004l]. Ivan Niven 1947'de tek sayfalık kısa bir ispat buldu ama bu ispat sonraki kitapların analizini kullanır [@niven1947].
:::

Simon Stevin 1585'te ondalık kesirleri önerdi. Ondalık gösterimler sayı doğrusunun her noktasına, irrasyonel noktalara da, bir ad verdi. Ama gerçek sayıların açık bir tanımı ancak 1800'lerde geldi. Richard Dedekind tanımını 1858'de buldu ve 1872'de yayımladı [@oconnor2005a; @dedekind1872]. Yola, @fig:irr-closer içindeki gibi kesirler arasındaki boşluklardan çıktı.

## Buradan nereye

Bölüm 9 Pisagor bağıntısını ispatlar. Bu bağıntı her dikdörtgenin köşegenini verir ve bu uzunlukların birçoğu irrasyoneldir. Bölüm 10 koordinat düzlemindeki noktalar arasındaki uzaklıkları bulur ve bunlar çoğu zaman $\sqrt{13}$ gibi köklerdir. S15'te aynı ispat birçok kökün kareköklü ifade olduğunu gösterir ve kareköklü ifadelerin kuralları @prop:irr-sum sonucunu kullanır. Cebir üzerine sonraki bir kitap, denklemlerin rasyonel kökleri için genel bir test ispatlar. Analiz kitapları gerçek sayıları rasyonel sayılardan kurar ve sayı doğrusunun boşluk içermediğini ispatlar.

Lean kütüphanesi Mathlib'de bir $x$ gerçek sayısı, bir rasyonel sayının görüntüsü olmadığında `Irrational x` olur. `irrational_sqrt_two` teoremi @thm:irr-root-two sonucudur ve `irrational_sqrt_natCast_iff`, @thm:irr-whole-root sonucundaki gibi, $\sqrt{n}$ sayısının ancak ve ancak $n$ bir kare olmadığında irrasyonel olduğunu söyler [@mathlib2026].

## Başka kitaplar

Kodaira [@kodaira1992b], irrasyonel sayıları Japon programının 9. sınıfında karekökle birlikte tanıtır. Hardy ve Wright [@hardy2008], çok daha ileri gitmek isteyen okurlar için $\sqrt{2}$'nin irrasyonel olduğuna dair birkaç ispat ve kökler için genel teoremi verir.
