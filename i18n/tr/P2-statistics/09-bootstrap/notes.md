---
title: Notlar
source: content/P2-statistics/09-bootstrap/notes.md
source_hash: "e51523db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bradley Efron, bootstrap yöntemini 1979'da “Bootstrap methods: another look at the jackknife” başlıklı bir makalede tanıttı [@efron1979]. Makale Quenouille ve Tukey'nin jackknife yöntemiyle başlar ve bootstrap'i onu anlamanın bir yolu olarak sunar: jackknife'ın bootstrap'e doğrusal bir yaklaşım olduğu ortaya çıkar [@efron1979, s. 1]. İlk örneği ortancadır. Makalenin üçüncü kısmı, 13 gözlemlik bir örneklem için örneklem ortancasının bootstrap dağılımını @exr:boot-efron-median içindeki binom formülüyle tam olarak hesaplar ve varyansın jackknife kestiriminin tutarlı olmadığını gösterir [@efron1979, Kısım 3]. Seçilen ad, kendini çizmelerinin bağcıklarından çekerek yukarı çıkaran Baron Münchhausen'i anımsatır [@efron2016, Kısım 10.6].

Jackknife daha eskidir. Quenouille, yanlılığın bir gözlemi dışarıda bırakarak kestirimini getirdi ve 1956'da bunu $\frac{1}{n^2}$ mertebesindeki yanlılığı da ortadan kaldıracak biçimde genişletti [@quenouille1956]. Tukey 1958'de aynı hesapların bir standart hatayı da kestirdiğini gördü ve yöntemi, birçok iş için kaba ama elverişli bir araç anlamına gelen jackknife diye adlandırdı [@efron2016, Kısım 10.6].

Teori hızla ardından geldi. 1981'de Bickel ve Freedman, bootstrap'in t-istatistikleri, ampirik ve kantil süreçleri ve von Mises fonksiyonelleri gibi birçok istatistik için asimptotik olarak geçerli olduğunu ispatladı ve karşı örnekler verdi [@bickel1981]. @thm:boot-mean-consistent onların en basit sonucudur, @thm:boot-max-fails ise aynı türden bir karşı örnektir.

## Buradan nereye

Bölüm 10, regresyonda yeniden örnekleme yapar: ya $(x_i, y_i)$ çiftleri ya da artıklar örneklenir. Zaman serisi için bütün blokların yeniden örneklenmesi gerekir, çünkü tek tek çekilişler bağımlılığı bozar. P7, bootstrap'i istatistiksel fonksiyonel diliyle ele alır ve bootstrap-t aralığının kapsama hatasının neden yüzdelik aralığınkinden küçük olduğunu açıklayan Edgeworth açılımlarını içerir. P15'ten P18'e kadar olan ciltler, formüllerin erişemediği yerlerde yeniden örnekleme yapar. Makine öğrenmesinde torbalama (bagging), çok sayıda yeniden örneklem üzerinde uydurulan modellerin öngörülerinin ortalamasını alır ve çapraz doğrulama, jackknife'ın yaptığı gibi verinin bazı kısımlarını dışarıda bırakır.

## Başka kitaplar

Efron ve Hastie (2016), bootstrap'i ve jackknife'ı Bölüm 10'da, bootstrap aralıklarını Bölüm 11'de tarihçe ve çok sayıda örnekle anlatır [@efron2016]. Wasserman (2004), istatistiksel fonksiyonelleri ve bootstrap'i iki kısa bölümde ele alır [@wasserman2004].

## Lean

@thm:boot-distinct-resamples, boyutu $n$ olan çoklu kümelerin `Sym (Fin n) n` tipi için yıldızlar ve çubuklar lemması olan `Sym.card_sym_eq_choose` önermesidir. @thm:boot-max-fails içindeki limit, $t = -1$ için $(1 + \frac tn)^n \to e^t$ sonucunu veren `Real.tendsto_one_add_div_pow_exp` önermesinden çıkar. @thm:boot-mean-consistent ispatında kullanılan güçlü yasa `ProbabilityTheory.strong_law_ae` önermesidir. Mathlib'de Berry-Esseen sınırı yoktur. `Math3/P2/Ch09Bootstrap.lean` modülü, sonlu bir örneklem için bir istatistiğin bootstrap dağılımını tanımlayacak ve @thm:boot-max-fails ile @thm:boot-jackknife-bias önermelerini ispatlayacaktır; @thm:boot-mean-consistent ise bir Berry-Esseen sınırını bekler.
