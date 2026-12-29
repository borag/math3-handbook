---
title: Notlar
source: content/F8-model-theory/08-omitting-types/notes.md
source_hash: "11a61461"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ryll-Nardzewski 1959'da, sayılabilir bir dilde tam bir teorinin, ancak ve ancak her değişken sayısı için denklik farkıyla sonlu sayıda formül varsa $\aleph_0$-kategorik olduğunu ispatladı [@ryllnardzewski1959]. Engeler ve Svenonius teoremi aynı yıl, bağımsız olarak buldu [@engeler1959; @svenonius1959]. Vaught bu öyküyü 1961 tarihli makalesinde anlatır ve Ehrenfeucht'un ispatı basitleştirdiğini ekler [@vaught1961].

Vaught'un aynı makalesinde, sayılabilir çoklukta tip için tip atlama teoremi vardır. Vaught teoremi Ehrenfeucht'a atfeder ve ispatı, Henkin'in tamlık teoremi ispatının bir değişikliği olarak betimler. Makale sayılabilir homojen, evrensel ve doygun modelleri de tanımlar ve hiçbir tam teorinin tam olarak iki sayılabilir modeli olmadığını ispatlar. Son kısmı, Raphael Robinson'ın 1957'de sorduğu bir sorudan başlar. Ehrenfeucht'un üç sayılabilir modeli olan teorisini ve tam olarak $n$ sayılabilir modeli olan teorileri verir.

Morley 1970'te sayılabilir modellerin sayısının en çok $\aleph_1$ ya da tam olarak $2^{\aleph_0}$ olduğunu ispatladı [@morley1970]. Shelah, Harrington ve Makkai 1984'te Vaught sanısını $\omega$-kararlı teoriler için ispatladı [@harringtonmakkaishelah1984].

MacDowell ve Specker uç genişleme teoremini 1961'de, Vaught'un makalesiyle aynı ciltte yayımladı [@macdowellspecker1961]. Gaifman'ın $\mathsf{PA}$'nın modelleri ve tipleri üzerine uzun makalesi çok daha ileri gider [@gaifman1976].

## Vaught sanısının durumu

2026'nın sonunda üç ön baskı Vaught sanısının yanlış olduğunu ileri sürer. Hiçbiri hakem incelemesinden geçmemiştir ve 27 Aralık 2026'da yalnızca özetlerini ve onlarla birlikte basılan ifadeleri okuduk.

1. 10 Ekim 2026'da Ackerman, Freer ve Knight, $L_{\omega_1, \omega}$ sonsuz mantığında, tam olarak $\aleph_1$ sayılabilir modeli olan ve izomorf olmayan sayılabilir modellerden oluşan mükemmel bir kümesi olmayan bir cümle bulduklarını ileri sürdü. İspatı bir ispat asistanının, Lean'in, kontrol ettiğini söylüyorlar [@ackermanfreerknight2026b].
2. Baldwin, Conant, Freitag, Harrison-Trainor ve Terry, 14 Aralık 2026 tarihli 2. sürümde, sonsuz mantıktaki bir karşıt örneğin birinci mertebeden mantığa aktarıldığını ileri sürüyor. O zaman Ackerman, Freer ve Knight'ın çalışmasıyla birlikte sanı birinci mertebeden teoriler için geçerli olmazdı. Yazarlar metnin bazı kısımlarını yapay zekânın yazdığını söylüyor [@baldwinconantfreitag2026].
3. 15 Aralık 2026'da Ackerman, Freer ve Knight kısa bir birinci mertebeden karşıt örnek ileri sürdü: çizgelerin, tam olarak $\aleph_1$ sayılabilir modeli olan ve ikişer ikişer izomorf olmayan sayılabilir modellerden oluşan boş olmayan mükemmel bir kümesi olmayan küçük, karar verilebilir ve tam bir teorisi. Bunun bir Lean ispatının Comparator aracıyla kontrol edildiğini ve metnin çoğunu yapay zekânın yazdığını söylüyorlar [@ackermanfreerknight2026].

Sabit bir dilin sayılabilir modelleri gerçek sayılarla kodlanabilir; o zaman modellerden oluşan mükemmel bir küme, yalıtılmış noktası olmayan, boş olmayan kapalı bir kod kümesidir. Sanının daha güçlü biçimi şöyle der: $T$'nin sayılamaz çoklukta sayılabilir modeli varsa, ikişer ikişer izomorf olmayan sayılabilir modellerden oluşan mükemmel bir kümesi vardır. Böyle bir kümenin $2^{\aleph_0}$ elemanı vardır. Bu biçim süreklilik hipotezine bağlı değildir ve iddialar, doğruysa, onu çürütür. Kısım 8.8'deki biçim farklıdır. Süreklilik hipotezi geçerliyse $\aleph_1 = 2^{\aleph_0}$ olur ve $\aleph_1$ sayılabilir modeli olan bir teori o biçimle uyuşur. Böyle bir teori o biçimi yalnızca süreklilik hipotezi geçerli değilse çürütür.

## Buradan nereye

Bölüm 9, rastgele çizge gibi $\aleph_0$-kategorik yapıları sonlu yapıların limitleri olarak kurar. Bölüm 10 Morley rankını ve $\omega$-kararlı teorileri tanımlar. Bölüm 11, sayılamaz büyüklüklerde kategoriklik üzerine Morley teoremini ispatlar ve Kısım 8.4'ün anlayışıyla, kümeler üzerinde asal modelleri kullanır.

## Başka kitaplar

- “Realizing and omitting types” bölümü [@marker2002, Bölüm 4].
- “Countable models” bölümü [@tentziegler2012, Bölüm 4].
- $\mathsf{PA}$'nın modelleri üzerine bir ders kitabı [@kaye1991].
