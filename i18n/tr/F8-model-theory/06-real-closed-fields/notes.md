---
title: "Notlar"
source: content/F8-model-theory/06-real-closed-fields/notes.md
source_hash: "88a3e42e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Sturm, denklemlerin sayısal çözümü hakkındaki incelemesini 1829'da Paris Akademisi'nde okudu ve inceleme 1835'te yayımlandı [@sturm1835]. İnceleme, bir polinomun bir aralıktaki gerçek köklerini bir polinomlar dizisinin işaret değişimleriyle sayar. Bu, @thm:rcfm-sturm teoremidir ve dizi onun adını taşır.

Hilbert 1888'de, pozitif yarı tanımlı formların, formların karelerinin toplamı olarak gösterilmesi üzerine yazdı [@hilbert1888]. @prop:rcfm-motzkin önermesindeki Motzkin polinomu, bu türden, polinomların karelerinin toplamı olmayan, pozitif yarı tanımlı bir polinomdur. Hilbert'in on yedinci problemi, rasyonel fonksiyonların karelerinin yetip yetmediğini sorar.

Artin ile Schreier 1927'de gerçek cisimlerin cebirsel inşası üzerine yazdı [@artinschreier1927]. Kısım 6.2-6.5 bu konuyu ele alır. Aynı ciltte Artin, pozitif yarı tanımlı fonksiyonların karelere ayrılması üzerine yazdı [@artin1927b] ve @thm:rcfm-hilbert onun teoremidir. Artin ile Schreier'in aynı ciltteki ikinci bir makalesinin başlığı, gerçek kapalı cisimlerin bir karakterizasyonunu anar [@artinschreier1927b]. @exr:rcfm-artin-schreier, gerçek kapalı cisimlerin bir karakterizasyonunu ispatlar.

Tarski, gerçek sayılar üzerindeki elemanter cebirin ve geometrinin her ifadesine karar veren bir yordam buldu. Bu, 1948'de bir RAND raporu olarak yayımlandı; ikinci baskı 1951 tarihlidir [@tarski1951]. Seidenberg 1954'te elemanter cebir için yeni bir karar yöntemi yayımladı [@seidenberg1954]. Cohen 1969'da gerçek ve $p$-sel cisimler için karar yordamları verdi [@cohen1969].

Collins 1975'te silindirik cebirsel ayrışımı ortaya koydu [@collins1975]. Bölüm 13, tanımlanabilir kümeleri daha genel bir çerçevede hücrelere ayırır. Davenport ile Heintz 1988'de gerçek niceleyici elemenin çift üstel olduğunu gösterdi [@davenportheintz1988]; bu, @thm:rcfm-doubly-exponential teoremidir.

Pfister 1967'de pozitif yarı tanımlı fonksiyonların kareler toplamı olarak gösterilmesi üzerine yazdı [@pfister1967]. @thm:rcfm-pfister onun sınırını, $n$ değişken için $2^n$ kareyi ifade eder.

Üstel fonksiyonlu $\mathbb{R}$ cisminin teorisi karar verilebilir midir? Bu soru sık sık Tarski'ye atfedilir. Bu bölümün yöntemi onu cevaplamaz: @prop:rcfm-growth gereğince üstel fonksiyon yarı cebirsel değildir. Macintyre ile Wilkie 1996'da, Schanuel sanısı doğruysa teorinin karar verilebilir olduğunu ispatladı [@macintyrewilkie1996] ve Wilkie 1997'de bu bağlantıya geri döndü [@wilkie1997]. OpenAI'ın 9 Aralık 2026 tarihli ve hakem incelemesinden geçmemiş bir ön baskısı, sanının bir ispatını verdiğini öne sürüyor [@openai2026j]. Onun Lean ispatının bağımsız kontrolleri, biçimsel ifadenin ön baskının öne sürdüğü şeyi söyleyip söylemediği sorusunu çözmez [@sutherland2026schanuel].

## Buradan nereye

Bölüm 13, bu bölümün tanımlanabilir kümelerinin geometrisini daha genel bir çerçevede, o-minimal yapılarda verir. @cor:rcfm-line sonucundan başlar. Planlanan C32 cildi, polinomların karelerinin toplamlarını yarı tanımlı programlarla bulur. Kısım 6.8, bu yöntemin Motzkin polinomu için ne yapabildiğini söyler. Planlanan F18 cildi, üstel fonksiyonlu cisim gibi, $\mathbb{R}$ üzerindeki daha büyük yapıları inceler.

## Başka kitaplar

- Model teorisi üzerine bir lisansüstü ders kitabında gerçek kapalı cisimler ve niceleyicilerin elenmesi; sıralı cisimlerin cebiri ekte [@marker2002, Kısım 3.3 ve Ek B].
- Sıralı cisimler ve gerçek kapalı cisimler, yarı cebirsel kümeler, bir aktarım aracı olarak Tarski-Seidenberg teoremi ve Hilbert'in on yedinci problemi [@bochnakcosteroy1998, Bölüm 1, 2, 5 ve 6].
- Algoritmalar açısından gerçek kapalı cisimler [@basupollackroy2006, Bölüm 2].
- `IsFormallyReal` ve `IsRealClosed` sınıfları ve `Mathlib/Algebra/Polynomial/Sturm/Sequence.lean` dosyasındaki `Polynomial.sturmSeq` dizisi [@mathlib2026]. Bu dosyada dizi hakkında lemmalar vardır. Dosyada @thm:rcfm-sturm teoreminin hiçbir biçimi yoktur ve bu sürümün başka hiçbir dosyası `sturmSeq` kullanmaz.
