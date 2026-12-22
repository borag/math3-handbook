---
title: Türev
source: content/N1-calculus/07-derivative/index.md
source_hash: "a7b0a86b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taş durgun halden düşüyor. $t$ saniye sonra yaklaşık $s(t) = 5t^2$ metre düşmüş olur. $1$ ile $1 + h$ zamanları arasında $s(1 + h) - s(1) = 10h + 5h^2$ metre düşer, bu yüzden bu zaman aralığındaki ortalama hızı saniyede $10 + 5h$ metredir. $h = 0.1$ için bu değer $10.5$, $h = 0.001$ için $10.005$ olur. $h$, 0'a yakınsarken ortalama hızlar 10'a yakınsar ve 10'a taşın 1 anındaki hızı deriz. Aynı limitin bir resmi de vardır. Ortalama hız, $s$ fonksiyonunun grafiğinin iki noktasından geçen doğrunun eğimidir. İkinci nokta birinciye yaklaştıkça bu doğru teğet doğruya dönüşür. @fig:der-secant-to-tangent bunu başka bir fonksiyon için gösteriyor.

::: figure fig:der-secant-to-tangent {fig=n1-secant-to-tangent width=0.8}
$f(x) = x^2/4 + \tfrac12$ fonksiyonunun grafiği ve $h = 2, 1, \tfrac12$ için $P = (1, f(1))$ ile $Q_h = (1 + h, f(1 + h))$ noktalarından geçen doğrular. Eğimleri $\tfrac12 + h/4$ olup sırasıyla $1$, $\tfrac34$ ve $\tfrac58$ eder. $h \to 0$ iken eğimler $\tfrac12$'ye yakınsar ve doğrular, $P$ noktasındaki, renkli çizilen teğet doğruya dönüşür.
:::

Hız ve eğim, ikisi de Bölüm 5'teki türden limitlerdir ve fark bölümünün tanımlı olmadığı bir noktada alınır. Bu bölüm türevi böyle bir limit olarak tanımlar ve onu kuvvetler, polinomlar, rasyonel fonksiyonlar ve kökler için hesaplar. Sonra türevlenebilir bir fonksiyonun, $h$ adımına göre küçük kalan bir hatayla teğet doğrusuna yakın olduğunu gösterir. Sonraki ciltler türevin bu biçimini çok değişkenli fonksiyonlara genişletir. Ardından toplam, çarpım, bölüm ve bileşke kuralları gelir ve zincir kuralının tam bir ispatı verilir, sonra ters fonksiyonun türevi kuralı gelir. Bölüm, yüksek mertebeden türevlerle ve $k$ tane sürekli türevi olan fonksiyonların $C^k$ sınıflarıyla biter. $\exp$, $\sin$ ve $\cos$ fonksiyonlarının türevleri Bölüm 16'daki tanımları gerektirir. Burada bu fonksiyonlar yalnızca işaretli örneklerde görünür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir türevi tanımdan hesaplamak ve $|x|$ gibi bir fonksiyonun hangi noktalarda türevinin olmadığına karar vermek;
- bir noktanın yakınında türevlenebilir bir fonksiyonu, teğet doğrusu artı adıma göre küçük bir hata olarak yazmak ve bunu değerleri tahmin etmek için kullanmak;
- toplam, çarpım, bölüm ve bileşke kurallarını ve ters fonksiyonun türevi kuralını ispatlamak ve kullanmak;
- yüksek mertebeden türevleri hesaplamak ve $x|x|$ gibi bir fonksiyonun hangi $C^k$ sınıfında olduğuna karar vermek.

## Ön koşullar

Bölüm 5'ten fonksiyonun limitini (@def:function-limit), tek yönlü limitleri (@def:one-sided-limit), toplam, çarpım ve oranın limitleri için kuralları (@prop:cont-limit-algebra) ve fonksiyonlar için sıkıştırma teoremini (@prop:cont-squeeze) bilmeniz gerekir. Aynı bölümden sürekliliği (@def:continuous-at), dizilerle ifadesini (@thm:sequential-criterion) ve sürekli bir fonksiyonun bir noktanın yakınında işaretini koruduğu bilgisini (@prop:cont-sign) bilmeniz gerekir. Bölüm 6'dan kesin monoton fonksiyonları (@def:strictly-monotone) ve bunların terslerinin sürekliliğini (@thm:continuous-inverse) bilmeniz gerekir. Karekökler ve $n$. dereceden kökler Bölüm 1'dekilerdir (@thm:reals-nth-root). Tümevarımla ispat ve binom teoremi F1, Bölüm 7'dekilerdir.
