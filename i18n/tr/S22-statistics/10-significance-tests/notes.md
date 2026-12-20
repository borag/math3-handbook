---
title: Notlar
source: content/S22-statistics/10-significance-tests/notes.md
source_hash: "caf2ff78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

John Arbuthnot (1667-1735) Londra'da bir hekim ve yazardı. 1710'da Royal Society'ye, Londra'da 1629 ile 1710 arasında doğan erkek ve kız çocuklarına dair bir makale gönderdi [@arbuthnot1710]. 82 yılın her birinde kızlardan fazla erkek doğmuştu ve o, bunu şansın açıklayamayacağını savundu. MacTutor arşivi bunu belki de ilk resmî anlamlılık testi olarak adlandırır [@oconnor2005ar]. Arbuthnot dinî bir sonuç çıkardı: dünyayı yöneten “Sanat'tır, Şans değil”. @ex:tst-arbuthnot örneğindeki hesap, onun savının modern biçimidir.

Ronald Fisher (1890-1962) 1919'dan itibaren Rothamsted tarım istasyonunda çalıştı [@oconnor2003fi]. 1925 tarihli Statistical Methods for Research Workers adlı kitabı, anlamlılık testlerini bilim insanları için bir araç hâline getirdi [@fisher1925]. Normal eğri hakkında şunu yazdı: “P = .05, yani 20'de 1 olan değer 1.96'dır, yani yaklaşık 2”. Sözüne şöyle devam etti: “bu noktayı, bir sapmanın anlamlı sayılıp sayılmayacağına karar verirken bir sınır olarak almak uygundur”. Bu bölümdeki 0.05 düzeyi bu cümleden gelir. Fisher, 1935 tarihli The Design of Experiments kitabında ikinci bölümü çay testiyle açtı. Bölüm şöyle başlar: “Bir HANIM, sütlü çay dolu bir fincanı tadarak, fincana önce sütün mü yoksa çay deminin mi konduğunu ayırt edebildiğini söylüyor” [@fisher1935]. Onun tasarımı @fig:tst-opening ile gösterilen tasarımdı: 8 fincan, her türden 4 tane, rastgele bir sırada.

Fisher p-değerini bir kanıt ölçüsü olarak kullandı. Jerzy Neyman ve Egon Pearson ise bir testi bir karar kuralı olarak gördü [@neyman1933]. Şöyle yazdılar: “H0'ı reddedersek, doğruyken reddediyor olabiliriz”. Cümle şöyle sürer: “H0'ı kabul edersek, yanlışken kabul ediyor olabiliriz”. Bunlara “birinci türden hatalar” ve “ikinci türden hatalar” dediler ve birinci hatanın olasılığı sabitken gücü en yüksek olan testi seçtiler. Fisher ile Neyman bu iki görüş üzerinde yıllarca tartıştı [@lehmann1993]. Bu bölümdeki testler ikisini birleştirir: Fisher'ın p-değerini, Neyman ve Pearson'ın düzeyi ve hataları ile bir araya getirir.

## Buradan nereye

Bölüm 11, insanların istatistikle yaptığı hataları bir araya getirir ve p-değerinin $H_0$'ın doğru olma olasılığı olarak okunması bunlardan biridir. $P(\text{veri} \mid H_0)$ ile $P(H_0 \mid \text{veri})$ arasındaki bağ, S21'deki gibi bir koşullu olasılık sorusudur. Olasılık ve istatistik üzerine sonraki ciltler merkezî limit teoremini ispatlar; bu teorem, bu bölümdeki normal p-değerlerini limitte kesin kılar. Bu ciltler ayrıca $t$ testini, iki ortalama için testi ve ki-kare testini türetir ve Neyman ile Pearson'ın testlerinin en yüksek güce sahip olduğunu ispatlar.

## Başka kitaplar

Freedman, Pisani ve Purves [@freedman2007], anlamlılık testlerini bilet kutularıyla açıklar ve bir p-değerinin neyi göstermediği konusunda birçok uyarı verir. Diez, Çetinkaya-Rundel ve Barr [@diez2019], Kısım 3'teki gibi testlere simülasyonlarla başlar ve birçok gerçek veri kümesi sunar.
