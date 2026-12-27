---
title: Notlar
source: content/D7-extremal-combinatorics/03-bipartite-turan/notes.md
source_hash: "5354a793"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

P. Erdős bu türden ilk problemle 1938'de karşılaştı [@erdos1938a]. $n$'ye kadar olan doğal sayılardan, ikişer ikişer çarpımlarının hepsi farklı olacak şekilde en çok kaç tane seçilebileceğini sordu. Bunun için $C_4$ içermeyen bir çizgenin ayrıt sayısını sınırladı. K. Zarankiewicz matrisler hakkındaki sorusunu 1951'de sordu. T. Kővári, V. T. Sós ve P. Turán bu soruyu 1954'te @sec:zara-matrix kısmındaki sınırla yanıtladı [@kovari1954], I. Reiman da $s = t = 2$ için eşitlik durumunu 1958'de buldu [@reiman1958].

W. G. Brown, $K_{3,3}$ için doğru mertebeyi 1966'da, sonlu bir cisim üzerindeki bir uzayda bulunan kürelerden elde etti [@brown1966]. Otuz yıl sonra J. Kollár, L. Rónyai ve T. Szabó her $s$ için işe yarayan norm çizgelerini tanımladı [@kollar1996], N. Alon, Rónyai ve Szabó da 1999'da bunları iyileştirdi [@alonronyai1999].

J. A. Bondy ve M. Simonovits çift döngüler için sınırı 1974'te yayımladı ve makalelerinde @lem:zara-ab-paths yer alır [@bondysimonovits1974]. İspatın @sec:zara-even-cycles kısmındaki biçimi J. Verstraëte'ninkine yakındır [@verstraete2000]. C. T. Benson'ın çizgeleri 1966 tarihlidir [@benson1966], @sec:zara-wenger kısmındaki inşa ise R. Wenger'in 1991 tarihli makalesinden alınmıştır [@wenger1991].

## Buradan nereye

$C_4$ içermeyen çizgeler Bölüm 12'de yeniden karşımıza çıkar. O bölüm, $n$ etiketli köşe üzerindeki bu türden bütün çizgeleri sayar ve @sec:zara-reiman kısmındaki en büyük çizge cevabın ölçeğini verir. Kombinatorik geometri cildi (D23) birim uzaklıkları ve doğrular üzerindeki noktalara ilişkin benzer sayımları ele alır. Tasarımlar ve sonlu geometri cildi (D19) projektif düzlemleri ele alır. B. Bukh ve D. Conlon'ın rastgele polinom denklemleri yöntemi, D4'teki silme yöntemini cebirsel geometriyle birleştirir [@bukhconlon2018].

## Başka kitaplar

Z. Füredi ve M. Simonovits'in derleme makalesi [@furedisimonovits2013], birçok çözülmemiş problemi ve tarihçesiyle bütün konunun standart kaynağıdır. Y. Zhao [@zhao2023, Bölüm 1] Kővári, Sós ve Turán'ın sınırını ispatlar, $K_{2,2}$, $K_{3,3}$ ve $K_{s,t}$ için çizgeler inşa eder ve çift döngüleri, Wenger'in noktaları ve doğrularıyla da, ele alır.

Mathlib, `zarankiewicz` fonksiyonunu `Zarankiewicz.lean` dosyasında tanımlar; bu dosya `Mathlib/Combinatorics/SimpleGraph/Extremal` içindedir [@mathlib2026]. Tanım iki parçalı çizgelerden söz eder ve $K_{s,t}$'nin her kopyasını yasaklar. Bu yüzden @pit:zara-order ile açıklandığı gibi, $s \ne t$ için değeri bizimkinden küçük olabilir, $s = t$ için ise iki fonksiyon eşittir. `two_mul_extremalNumber_le_zarankiewicz_symm` ve `zarankiewicz_le_extremalNumber` teoremleri, @prop:zara-graphs içindeki iki maddenin bu fonksiyon için olan hâlleridir. Kullandığımız sürümde Kővári, Sós ve Turán'ın sınırı, norm çizgesi ve çift döngüler için bir sınır yoktur. @exr:zara-lean, @thm:zara-reiman için en küçük ilginç durumu elle ispatlar.
