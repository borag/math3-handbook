---
title: Notlar
source: content/F3-set-theory/01-paradoxes-axioms/notes.md
source_hash: "5dbba6ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Russell, paradoksunu Frege'ye Haziran 1902 tarihli bir mektupla gönderdi. Frege'nin cevabı, paradoksun aritmetiğinin temelini sarstığını kabul eder. İki mektup da van Heijenoort'un kaynak kitabında çevrilmiştir [@vanheijenoort1967]. Kitapta ayrıca Cantor'un Dedekind'e yazdığı 1899 tarihli mektup da vardır. Cantor orada, küme olan “tutarlı” çokluklarla, elemanları bir çelişkiye düşmeden tek bir nesne olarak bir araya getirilemeyen “tutarsız” çoklukları birbirinden ayırır. Russell'ın kendi cevabı, Lean'in tip teorisinin atası olan 1908 tarihli tipler teorisiydi [@russell1908].

Zermelo diğer cevabı verdi. 1904'te, seçim aksiyomuna açıkça başvurarak, her kümenin iyi sıralanabileceğini ispatladı [@zermelo1904]. İspat eleştiri topladı ve 1908'de Zermelo bir aksiyom listesiyle karşılık verdi [@zermelo1908; @kanamori2012]: genişleme, temel kümeler, ayırma, kuvvet kümesi, birleşim, seçim ve sonsuzluk. Ayırma aksiyomu “belirli” özellikleri kullanıyordu. Zermelo bu kavramı kesin hâle getirmedi. Skolem 1922'de bu özellikleri birinci mertebeden mantığın formülleri olarak okumayı önerdi; @def:zfc-separation bu biçimdedir [@kanamori2012].

Fraenkel 1921'de Zermelo'nun aksiyomlarının $\{Z_0, \mathcal{P}(Z_0), \mathcal{P}(\mathcal{P}(Z_0)), \dots\}$ kümesini vermediğini fark etti. Burada $Z_0$, sonsuzluk aksiyomundaki sonsuz kümedir. 1922 tarihli makalesinde değiştirme aksiyomunu önerdi [@fraenkel1922]. Skolem de aynı boşluğa 1922'de dikkat çekti. Kanamori bu tarihi ve Fraenkel ile Zermelo arasındaki mektupları değiştirme üzerine yazdığı derlemede izler [@kanamori2012]. @exr:zfc-fraenkel, Zermelo'nun aksiyomlarının bir modelini kurar ve bu modelde söz konusu küme bulunmaz.

Mirimanoff 1917'de, $\in$ boyunca her iniş sonlu olduğunda bir kümeye olağan küme dedi. Olağan kümelerden oluşan bir kümenin olağan olduğunu ispatladı ve olağan kümelerin bir küme oluşturmadığı sonucuna vardı [@mirimanoff1917] (@exr:zfc-mirimanoff). Ayrıca bugün Bölüm 10'daki kümülatif hiyerarşi dediğimiz yapıyı da tanımladı [@kanamori2012]. Zermelo'nun 1930 tarihli aksiyomları hem değiştirmeyi hem de temeli içine alan ilk aksiyomlardı. Bu yüzden @def:zfc-zfc içindeki ZFC listesi orada tanınabilir [@zermelo1930; @kanamori2012].

Ackermann'ın kalıtsal sonlu kümeleri doğal sayılarla kodlaması, küme teorisinin tutarlılığı üzerine 1937 tarihli makalesindendir [@ackermann1937].

## Buradan nereye

Bölüm 2, bu bölümün aksiyomlarından sıralı ikilileri, bağıntıları, fonksiyonları ve doğal sayıları kurar ve $\omega$'nın tümevarımı sağladığını ispatlar. Bölüm 3 ile 5 arası ordinalleri kurmak için değiştirmeyi kullanır. Bölüm 4 ise temel aksiyomunu $\in$-tümevarımı ilkesine dönüştürür. Bölüm 7 seçim aksiyomunu denkleriyle karşılaştırır. Bölüm 10, $\mathrm{HF}$'nin $V_\omega$ aşaması olduğu $V_\alpha$ kümülatif hiyerarşisini kurar ve her kümenin bir rankı olduğunu gösterir. Bölüm 11 `ZFSet`'e ve Lean'in tip teorisine döner.

## Başka kitaplar

P. Halmos'un *Naive Set Theory* kitabı [@halmos1960], ilk bölümlerinde aksiyomları gayriresmî bir üslupla tek tek tanıtır. H. Enderton'ın *Elements of Set Theory* kitabı [@enderton1977] aynı aksiyomları bu bölümün düzeyinde ele alır. K. Kunen'in *Set Theory* kitabı [@kunen2011] aksiyomları birinci mertebeden mantığın formülleri olarak verir ve onların modellerine geçer.
