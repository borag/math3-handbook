---
title: Notlar
source: content/D1-discrete-mathematics/14-ramsey/notes.md
source_hash: "6d342977"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

F. P. Ramsey teoremini 1930'da, bir mantık problemi olan bir formül sınıfı için karar problemi üzerine yazdığı bir makalede bir lemma olarak ispatladı [@ramsey1930]. Aynı yıl 26 yaşında öldü. Teorem, P. Erdős ve G. Szekeres'in 1935 tarihli bir makalesiyle yaygın olarak bilinir oldu [@erdos1935]. Onlar teoremi düzlemdeki noktalar bağlamında yeniden buldu ve Kısım 2'deki $R(s, t) \le \binom{s + t - 2}{s - 1}$ sınırını ispatladı. Altı kişilik parti problemi 1950'lerde bir yarışma sorusu olarak ortaya çıktı. A. W. Goodman, 1959'da tek renkli üçgenleri saydı [@goodman1959].

1947'de Erdős, $R(k, k) > 2^{k/2}$ alt sınırını sayma yoluyla ispatladı [@erdos1947]. Bu kısa makale, çoğu zaman Bölüm 15'teki olasılıksal yöntemin başlangıcı sayılır. R. E. Greenwood ve A. M. Gleason, 1955'te $R(3, 4) = 9$, $R(3, 5) = 14$, $R(4, 4) = 18$ ve $R(3, 3, 3) = 17$ değerlerini hesapladı [@greenwood1955]. Sonraki değerler için bilgisayarlar gerekti: B. McKay ve S. Radziszowski 1995'te $R(4, 5) = 25$ olduğunu ispatladı. S. Radziszowski, bilinen bütün küçük Ramsey sayılarının ve sınırlarının bir derlemesini tutuyor [@radziszowski2026]. Bu derlemenin en yeni girdileri arasında V. Angeltveit ve B. McKay'in $R(5, 5) \le 46$ sınırı da var [@angeltveit2024].

I. Schur teoremini 1916'da denklikler için ispatladı [@schur1916], B. L. van der Waerden ise kendi teoremini 1927'de ispatladı [@waerden1927]. İkisi de Ramsey'in makalesinden önce gelir. Sonraki çalışmalar, bu üç sonucun tek bir teoriye ait olduğunu gösterdi. R. L. Graham, B. L. Rothschild ve J. H. Spencer'ın kitabı bu teorinin standart kaynağıdır [@graham1990].

## Buradan nereye

$R(k, k)$ için $\sqrt{2}^{\,k}$ ile $4^k$ arasındaki aralık, kombinatoriğin merkezî sorularından biridir. M. Campos, S. Griffiths, R. Morris ve J. Sahasrabudhe, üst sınırın tabanını 4'ün altına indirdi [@campos2026]. Bu, 1935'ten beri elde edilen ilk üstel kazanımdır. Alt sınır hâlâ rastgele boyamalardan gelir ve ona yaklaşan hiçbir açık inşa yoktur.

Bilgisayarlar küçük durumları çözer. M. Heule, bir SAT çözücüsüyle $S(5) = 160$ olduğunu ispatladı [@heule2018] ve $R(4, 5) = 25$ ispatı büyük bir arama oldu. Bu tür ispatlar, bir hesaplamaya nasıl güveneceğimiz sorusunu doğurur. Biçimsel ispat denetleyicileri bu soruyu yanıtlamaya yardım eder.

Ramsey teorisi çizgelerin çok ötesine uzanır. E. Szemerédi 1975'te, pozitif yoğunluklu her tam sayı kümesinin istenildiği kadar uzun aritmetik diziler içerdiğini ispatladı. Bu, van der Waerden teoreminin çok daha güçlü bir biçimidir. B. Green ve T. Tao 2004'te asalların istenildiği kadar uzun aritmetik diziler içerdiğini ispatladı. Mantıkta J. Paris ve L. Harrington 1977'de, sonlu Ramsey teoreminin doğru olan ama Peano aritmetiğinde ispatlanamayan bir çeşidini buldu.

## Başka kitaplar

D. B. West'in çizge teorisi ders kitabında Kısım 8.3, Ramsey sayılarını birçok alıştırmayla işler [@west2001]. M. Aigner ve G. M. Ziegler, Erdős'ün sayma ispatını ve bu türden başka kısa ispatları sunar [@aigner2018]. Graham, Rothschild ve Spencer'ın kitabı Ramsey teorisini derinlemesine ele alır; Schur ve van der Waerden teoremlerini ve birçok genellemeyi içerir [@graham1990].
