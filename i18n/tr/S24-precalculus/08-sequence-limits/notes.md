---
title: Notlar
source: content/S24-precalculus/08-sequence-limits/notes.md
source_hash: "a49d41d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kökler için indirgeme bağıntıları, limit fikrinden daha eskidir. İskenderiyeli Heron, birinci yüzyılda *Metrica* adlı kitabında 720'nin karekökünün nasıl bulunacağını açıklar. Bir tahminle 720'nin bu tahmine bölümünün ortalamasını alır ve daha iyi bir değer elde etmek için bunu yineler [@heath1921]. Ondan bin yıldan fazla daha eski bir Babil kil tableti, 60 tabanında yazılmış olarak $\sqrt2$ değerini altı ondalık basamağa kadar doğru verir ve yöntem o zamana kadar uzanıyor olabilir. Arşimet, milattan önce üçüncü yüzyılda çemberi 6, 12, 24, 48 ve 96 kenarlı çokgenler arasına aldı ve $3\frac{10}{71} < \pi < 3\frac17$ buldu [@heath1921]. Limitten hiç söz etmedi: bir dairenin alanının verilen bir değerden ne büyük ne de küçük olabileceğini çelişkiyle ispatladı. Yunanlılar buna tüketme yöntemi diyordu.

Leonhard Euler, $e$ sayısını sonsuz büyük bir $i$ için $\left(1 + \frac1i\right)^i$ değeri olarak yazdı ve 1748 tarihli *Introductio* adlı kitabında onu $1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots$ serisine açtı [@euler1748]. $e$'nin irrasyonel olduğunu 1737'de sürekli kesirlerle zaten göstermişti. @thm:sql-e-irrational teoreminin kısa ispatı genellikle Joseph Fourier'ye atfedilir ve 1815'te basılmıştır [@maor1994].

Limitin tanımı uzun zaman aldı. Augustin-Louis Cauchy, 1821 tarihli *Cours d'analyse* adlı kitabında limiti, bir değişkenin istenildiği kadar yaklaştığı bir değer olarak tanımladı ve ispatlarında eşitsizlikler kullandı [@cauchy1821]. Bernard Bolzano 1817'de benzer bir fikir kullanmıştı. “Yaklaşmak” ile ilgili her ifadenin eşitsizliklerle değiştirildiği, $\varepsilon$ ve $N$ içeren biçim, Karl Weierstrass'ın 1860'larda Berlin'de verdiği derslerle standart hâle geldi. 1872 dolaylarında Richard Dedekind ve Georg Cantor, gerçek sayıları @thm:sql-monotone için gereken tamlığı ispatlayan bir biçimde tanımladılar [@stillwell2010].

## Buradan nereye

Sonraki iki bölüm, her adımda söylemeden dizilerin limitlerini kullanır. Bölüm 9 bir eğrinin eğimini kesen doğruların eğimlerinin limiti olarak bulur, Bölüm 10 ise bir eğrinin altındaki alanı dikdörtgen toplamlarının limiti olarak bulur. N1 Analiz, gerçek sayıların tamlığından başlar, @thm:sql-monotone teoremini bundan ispatlar ve fonksiyonların limitlerini, sürekliliği, türevleri ve integralleri bu bölümün tanımı üzerine kurar. @prop:sql-ratio önermesindeki oran testi, seriler için oran testine dönüşür ve büyüme merdiveni, serilerin terimlerini karşılaştırmak için bir araç olur. @sec:sql-tables kısmındaki indirgeme bağıntıları, yinelemenin incelenmesine ve Newton yönteminin özel bir durumu olan Heron yöntemi gibi yöntemlerin hızının incelenmesine götürür.

## Başka kitaplar

Simmons [@simmons1981] ve Axler [@axler2012], analizden önce dizileri ve limitlerini birçok örnekle ele alır. Wu [@wu2020c], bu bölümün düzeyinde özenli tanımlar ve ispatlar verir. Rusczyk [@rusczyk2009], indirgeme bağıntılı diziler ve limitler üzerine problemler içerir. Gelfand, Glagoleva ve Shnol [@gelfand1990b], bir fonksiyonun davranışının grafiğinden nasıl okunacağını gösterir ve bu, örümcek ağı çizimlerine yardımcı olur. Abbott [@abbott2015], limit tanımından başlayan ve bu bölümün teoremlerini eksiksiz ispatlayan bir ilk analiz kitabıdır. Maor [@maor1994] $e$ sayısının hikâyesini, Stillwell [@stillwell2010] ise limitin ve gerçek sayıların hikâyesini anlatır.
