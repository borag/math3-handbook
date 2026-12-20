---
title: Dizgi algoritmaları
source: content/D12-algorithms/10-strings/index.md
source_hash: "0264804b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a^{63}b$ metninde $a^{31}b$ kelimesini arayın. Her konumu deneyen ve ilk uyuşmazlığa kadar harf harf karşılaştıran bir program 1056 karşılaştırma yapar. 33 konumun her birinde b başarısız olmadan önce 31 tane a harfini okur. Metinde hiç geriye gitmeyen bir eşleyici en çok 128 karşılaştırma yapar. Bu sayı metnin uzunluğunun iki katıdır. @fig:str-opening içindeki resim, uzunluğu 1 ile 32 arasında olan örüntüler için iki sayıyı da gösterir.

::: figure fig:str-opening {fig=d12-str-opening width=0.85}
$t = a^{63}b$ metninde $p = a^{m-1}b$ örüntüsünü bulmak için yapılan harf karşılaştırmaları, örüntünün $m$ uzunluğuna göre. Saf eşleyici $n = 64$ ile $m(n - m + 1)$ karşılaştırma yapar. Knuth, Morris ve Pratt eşleyicisi her $m$ için kesik çizgi olan $2n = 128$ değerinin altında kalır.
:::

İkinci eşleyici, karşılaştırmaların zaten gösterdiği bilgiyi kullanır. Bir uyuşmazlıktan sonra uyuşan harfler bilinir ve bunlar örüntünün harfleridir. Bu yüzden program, örüntünün ne kadar kayabileceğini örüntüden önceden hesaplayabilir. Bu tablo önek fonksiyonudur ve örüntünün öneklerinin kenarlıklarından, yani hem önek hem sonek olan kelimelerden gelir. Aynı kenarlıklar bir kelimenin periyotlarını ve iki periyot üzerine Fine ve Wilf teoremini verir.

Bu bölüm iki tür soruyu ele alır. Birincisinde bir metin, tek bir örüntü için bir kez aranır. Saf eşleyici, Karp ve Rabin'in parmak izleri ve Knuth, Morris ve Pratt'ın algoritması bu soruyu yanıtlar. İkincisinde aynı metin birçok kez aranır. O zaman metnin bütün soneklerini bir kez sıralamak kazandırır. Bu, sonek dizisini verir ve onda yapılan bir ikili arama bir örüntüyü $O(m \log n)$ adımda bulur. Sonek dizisi, Bölüm 2'deki gibi taban sıralaması kullanan önek ikiye katlama yöntemiyle kurulur ve komşularının en uzun ortak önekleri doğrusal zamanda bulunur. Bölüm, Lean'de listelerin önekleri, sonekleri ve periyotlarıyla biter.

`examples/D12/strings` Go paketi bölümdeki bütün algoritmaları içerir. Testler, sonuçları standart kütüphaneyle ve küçük alfabeler üzerindeki rastgele metinlerde kaba kuvvetle karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dizgi eşleme problemini ifade etmek, saf eşleyiciyi en kötü durumda ve rastgele metinlerde sınırlamak;
- bir asal modülünde yuvarlanan parmak izlerini hesaplamak ve Rabin-Karp algoritmasının yanlış eşleşme olasılığını sınırlamak;
- bir örüntünün önek fonksiyonunu $O(m)$ adımda hesaplamak ve Knuth-Morris-Pratt algoritmasını en çok $2n$ karşılaştırmayla çalıştırmak;
- bir kelimenin bütün periyotlarını kenarlıklarından bulmak, Fine ve Wilf teoremini ifade etmek ve ispatlamak;
- önek ikiye katlamayla bir sonek dizisi kurmak, onda bir örüntü aramak ve lcp dizisini Kasai ve arkadaşlarının yöntemiyle hesaplamak;
- bir kelimenin farklı alt dizgilerini saymak ve tekrarlanan en uzun alt dizgisini lcp dizisinden bulmak.

## Ön koşullar

D1'den bir alfabe üzerindeki kelimeleri (@def:word) bilmeniz gerekir. Gösterim için okul programlarındaki dizgiler yeterlidir. F1'den en büyük ortak böleni (@def:gcd), asalları (@def:prime), denklikleri (@def:congruence) ve bir asal modülündeki tersleri (@prop:inverse-mod-n) bilmeniz gerekir. P1'den beklenen değeri (@def:expectation-discrete) ve onun doğrusallığını (@thm:linearity-expectation) bilmeniz gerekir. Bu ciltten kelime RAM'i (@def:amz-word-ram), potansiyel yöntemini (@def:amz-potential, @thm:amz-potential-method) ve sayarak sıralama ile taban sıralamasını (@alg:srt-counting-sort, @alg:srt-radix-sort, @prop:srt-radix-correct) bilmeniz gerekir.
