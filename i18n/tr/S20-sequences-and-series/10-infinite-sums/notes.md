---
title: Notlar
source: content/S20-sequences-and-series/10-infinite-sums/notes.md
source_hash: "a27f68a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Elealı Zenon MÖ 490 dolaylarında doğdu. Kitabı kayıptır ve hareket üzerine paradoksları bize esas olarak Aristoteles ve onu yorumlayan yazarlar aracılığıyla ulaşır. @sec:inf-zeno kısmındaki Dikotomi ve Aşil bu paradokslardan ikisidir. Augustin-Louis Cauchy'nin sistemine dayanan bugünkü cevap şudur: @def:inf-sum tanımındaki anlamıyla $\frac12 + \frac14 + \dots = 1$ olur, $1 - 1 + 1 - \dots$ gibi bir serinin ise toplamı yoktur. Filozoflar bunun Zenon'un sorusunun her yönünü cevaplayıp cevaplamadığını hâlâ tartışır [@huggett2024].

Nicole Oresme (1323-1382) Paris'te okudu ve 1377'de Lisieux piskoposu oldu [@oconnor2003o]. 1350 dolaylarında yazdığı Öklid'in Geometrisi Üzerine Sorular adlı eserinde sonsuz serileri inceledi. Oranı 1'den küçük bir geometrik serinin toplamını ispatsız verdi ve harmonik serinin toplamı olmadığını ispatladı. Bir ayak uzunluğundan başladı, ona yarım ayak, sonra üçte bir ayak, sonra dörtte bir ayak ekledi ve bunu sonu gelmeden sürdürdü. Parçaları @thm:inf-oresme teoremindeki gibi grupladı. Her grup yarım ayaktan büyüktür, bu yüzden bütün sonsuzdur [@mazet2003, s. 35 ile 36 arası ve 70 ile 71 arası].

Leonhard Euler (1707-1783), harmonik seri hakkında 1734'te bir makale yazdı ve makale 1740'ta basıldı. $H_n - \ln n$ farkının, bugün $\gamma \approx 0.5772$ diye yazılan bir sabitin yakınında yerleştiğini gösterdi ve bu sabiti beş ondalık basamağa kadar hesapladı [@euler1740]. 1735'te $1 + \frac14 + \frac19 + \dots = \frac{\pi^2}{6}$ olduğunu buldu. Bu problem Jacob, Johann ve Daniel Bernoulli'yi yenmişti. Leibniz, Stirling ve de Moivre de üzerinde çalışmış ama sonuç alamamıştı [@oconnor1998e]. @fig:inf-timeline içindeki resim, bu üç kişiyi zaman çizgisine yerleştiriyor.

::: figure fig:inf-timeline {fig=s20-inf-timeline width=0.9}
Bu bölümdeki kişilerin zaman çizgisi. Elealı Zenon MÖ 490 dolaylarında doğdu, Nicole Oresme Öklid Üzerine Sorular adlı eserini 1350 dolaylarında yazdı, Leonhard Euler 0.5772 sabitini 1734'te buldu ve Basel problemini 1735'te çözdü.
:::

## Başka kitaplar

Abbott, analiz kitabına bu bölümün sorularıyla başlar ve bir serinin toplamını burada olduğu gibi kısmi toplamlarıyla tanımlar [@abbott2015]. Knopp'un klasik kitabı, çok sayıda test ve örnekle sonsuz serilerin tam bir teorisini verir [@knopp1990]. Havil, harmonik serinin ve $0.5772$ sabitinin hikâyesini anlatır [@havil2003].

## Buradan nereye

Bölüm 11, toplamı olan her $a + ar + ar^2 + \dots$ geometrik serisinin toplamını bulur ve bunu devirli ondalık gösterimler ile sonsuza kadar süren ödemeler için kullanır. N1 Analiz, bir dizinin limitini @def:inf-sum tanımındaki hata payıyla tanımlar, @thm:inf-bounded teoreminin kullandığı gerçek sayıların tamlığını ispatlar ve seriler için başka testler verir. N3 Gerçek Analiz, bazı serilerin terimleri yeni bir sıraya konunca istenen herhangi bir toplamın elde edilebileceğini gösterir; @pit:inf-brackets bu tuhaf gerçeğe işaret eder.
