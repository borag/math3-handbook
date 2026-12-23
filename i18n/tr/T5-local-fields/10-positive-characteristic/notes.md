---
title: "Notlar"
source: content/T5-local-fields/10-positive-characteristic/notes.md
source_hash: "61adf899"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind 1857'de, bir $p$ asal sayısı modülünde polinomlar arasındaki denklikler üzerine yazdı. Bu makalede polinomlar için karşılıklılık yasasını ifade etti [@dedekind1857]. Artin tezinde, $\mathbb{F}_p(t)$'nin kuadratik genişlemelerini $\mathbb{Q}(\sqrt m)$'yi örnek alarak inceledi [@artin1924]. Onların zeta fonksiyonlarını tanımladı, bunların $p^{-s}$'nin kesirleri olduğunu gördü ve Riemann hipotezinin benzerini birçok durumda kontrol etti. Weil onu bütün eğriler için ispatladı ve kitabı 1948'de çıktı [@weil1948b].

Carlitz etkisini 1935'te buldu [@carlitz1935] ve 1938'de siklotomik polinomların yerini alan polinomları betimledi [@carlitz1938]. Bu makaleleri uzun süre az kişi biliyordu. 1974'te Hayes onları $\mathbb{F}_q(t)$'nin bütün değişmeli genişlemelerini betimlemek için kullandı [@hayes1974]. Aynı yıl Drinfeld daha genel bir kuruluş yayımladı ve Carlitz modülü bir Drinfeld modülünün ilk örneğidir.

Sonlu cisimler üzerindeki formlar üzerine teorem, Artin'in bir sorusunu cevaplar. Chevalley 1935'te $0$'ın biricik sıfır olamayacağını ispatladı [@chevalley1935]. Warning $p$'ye bölünebilmeyi buldu ve makalesi Chevalley'inkinin hemen ardında durur [@warning1935]. Tsen $C_r$ özelliklerini 1936'da tanımladı [@tsen1936]. Lang tezinde onlara yeniden vardı ve @thm:lpos-lang teoremini ispatladı [@lang1952]. $\mathbb{Q}_p$ üzerine sanı yaklaşık otuz yıl ayakta kaldı. Lewis onu kübik formlar için [@lewis1952], Ax ve Kochen sonlu sayıda $p$ dışında bütün $p$'ler için [@axkochen1965] ispatladı ve 1966'da Terjanian'ın bir sayfalık bir notu ona son verdi [@terjanian1966].

## Buradan nereye

Bölüm 11 yerel cisimler üzerindeki kuadratik formları ele alır ve orada her $\mathbb{Q}_p$ için beş değişken yeterlidir. T4'te sonlu bir cisim üzerindeki bir eğrinin zeta fonksiyonu, eliptik eğriler için Riemann hipoteziyle birlikte geri gelir. T6 bütün yerel ve global cisimlerin değişmeli genişlemelerini birlikte ele alır. Birim köklerin cisimleri ve Carlitz'in cisimleri onun iki açık örneğidir. Fontaine ve Wintenberger teoremi, eğmenin uzayları bütün olarak karşılaştırdığı T14'ün başlangıç noktasıdır.

Mathlib'de Chevalley-Warning teoremi tek bir polinom için (`char_dvd_card_solutions`) ve bir aile için (`char_dvd_card_solutions_of_sum_lt`) vardır. $\mathbb{F}_q(t)$'nin sonlu genişlemeleri için `FunctionField` tanımı da vardır [@mathlib2026]. Laurent serileri için Lang teoremi, bu el kitabının Lean metni için yapılmayı bekleyen bir iştir.

## Başka kitaplar

[@rosen2002, Bölüm 1-4] sonlu bir cisim üzerindeki polinomları, onların karşılıklılık yasasını ve L-fonksiyonlarını ele alır; Carlitz'in cisimleri Bölüm 12'dedir. [@serre1979, Bölüm IV], $y^p - y = a$ denklemlerinin sıçramalarını alıştırmalarda içerir. [@serre1973, Bölüm I], Chevalley-Warning teoreminin izlediğimiz ispatını verir. Küçük [@greenberg1969] kitabı çok değişkenli formlar üzerinedir. Onda Ax ve Kochen teoremi ve Terjanian'ın örneği vardır.
