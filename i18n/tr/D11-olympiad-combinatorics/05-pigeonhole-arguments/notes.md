---
title: Notlar
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/notes.md
source_hash: "3d5874fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Güvercin yuvası ilkesinin Almancada eski bir adı vardır: Schubfachprinzip, yani çekmece ilkesi. Bu ad P. G. L. Dirichlet'ye dayanır. Dirichlet bu ilkeyi 1842'de gerçek sayıları kesirlerle yaklaşık olarak ifade etmek için kullandı. Bu sonuca Kısım 3'te Minkowski teoremi aracılığıyla yeniden rastlarız. Bu bölümdeki olimpiyat problemleri dört Uluslararası Matematik Olimpiyatı'ndan gelir. 1972'de Toruń'da yapılan 14. olimpiyatın 1. problemi, on sayı problemidir [@imo1972]. 1978'de Bükreş'te yapılan 20. olimpiyatın 6. problemi, 1978 üyeli dernek problemidir [@imo1978]. 1985'te Joutsa'da yapılan 26. olimpiyatın 4. problemi, dördüncü kuvvetler problemidir [@imo1985]. 2001'de Washington'da yapılan 42. olimpiyatın 3. ve 4. problemleri, 21 erkek ve 21 kız problemi ile @exr:php-imo2001-p4 alıştırmasındaki problemdir [@imo2001].

H. Minkowski, dışbükey kümeler ve kafes noktaları üzerine teoremini 1890'larda buldu ve 1896 tarihli kitabı sayıların geometrisine adını verdi [@minkowski1896]. H. F. Blichfeldt lemmasını 1914'te ispatladı [@blichfeldt1914]. Bu lemmayla Minkowski teoreminin ispatı birkaç satıra iner. Blichfeldt de bunu, Minkowski'nin kuadratik formların değerleri üzerindeki sınırlarını iyileştirmek için kullandı.

P. Erdős, A. Ginzburg ve A. Ziv teoremlerini 1961'de üç sayfalık kısa bir makalede yayımladı [@egz1961]. Bu teorem bugün, aynı soruyu başka değişmeli gruplarda soran sıfır toplam teorisinin başlangıcıdır. Devir lemması 1947'de A. Dvoretzky ve Th. Motzkin tarafından, oyların sıralanışı üzerine bir makalede ispatlandı [@dvoretzky1947]. G. N. Raney onu 1960'ta yeniden buldu ve bir kuvvet serisinin tersinin katsayılarını saymak için kullandı [@raney1960].

I. Schur teoremini 1916'da, bir asal modülünde Fermat denklemi üzerine bir sonuca giden bir adım olarak ispatladı [@schur1916]. $S(5) = 160$ değeri, bir SAT çözücüsüyle büyük bir hesaplama gerektirdi ve ispat sertifikası ayrı bir program tarafından denetlendi [@heule2018].

Esther Klein, 1930'ların başında Budapeşte'de beş nokta ve bir dışbükey dörtgen hakkında soru sordu. P. Erdős ve G. Szekeres ona, kaseler ve başlıklar teoremiyle ve @cor:php-convex-polygon sınırıyla cevap verdi [@erdos1935]. Klein ve Szekeres birkaç yıl sonra evlendi ve Erdős bu soruya mutlu son problemi adını verdi. Erdős ve Szekeres, genel konumdaki $2^{n-2} + 1$ noktanın her zaman bir dışbükey $n$-gen içerip içermediğini sordu. Bu, $n \le 6$ için bilinir ve $n = 6$ durumu bir bilgisayar taraması gerektirdi. A. Suk 2017'de $2^{n + o(n)}$ noktanın yeterli olduğunu ispatladı. Soru artık neredeyse çözülmüştür ama kesin sayı hâlâ açıktır.

## Buradan nereye

Bölüm 6, toplamları iki yoldan sayarak hesaplar. Kısım 2'deki ortalamaları işleten adım da budur. Bölüm 9 çizgelerde derecelerin ortalamalarını kullanır, Bölüm 10 ise genel konumdaki noktalara, dışbükey çokgenlere ve alanlara döner. Olasılıksal yöntem, başka bir biçimde bir ortalamadır: bir niceliğin rastgele seçimler üzerindeki ortalaması 1'den küçükse, bir seçim onu 0 yapar.

Blichfeldt lemması ve Minkowski teoremi her boyutta geçerlidir. Bu durumda kafesin hacmi 1 alınır ve 4 yerine $2^n$ çarpanı gelir. Bunlar sayıların geometrisinin ilk teoremleridir ve kareler toplamına, sayı cisimlerinin tersinir elemanlarına ve modern kriptografinin kafeslerine uygulamaları vardır. Erdős, Ginzburg ve Ziv teoremi $n$ elemanlı her sonlu değişmeli grupta geçerlidir. $n$ modülündeki kalan ikililerinin ızgarası için aynı soruyu C. Reiher 2007'de çözdü.

## Başka kitaplar

[@engel1998, Bölüm 4], olimpiyat düzeyinde güvercin yuvası ilkesi problemlerinden oluşan uzun bir derlemedir. Bu problemlerin birçoğu Doğu Avrupa'nın eski olimpiyatlarından alınmıştır. [@zeitz2017], güvercin yuvası ilkesini ekstremal ilkenin yanında ana taktiklerden biri olarak ele alır ve bu bölümün düzeyinde birçok problem içerir.
