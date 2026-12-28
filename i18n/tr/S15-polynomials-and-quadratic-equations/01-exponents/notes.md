---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/01-exponents/notes.md
source_hash: "f5da1379"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Büyük sayılar eskidir. Arşimet (yaklaşık MÖ 287-212), Kum Sayıcı adlı kısa bir yapıtında, Yunanlıların düşündüğü biçimiyle bütün evreni kaç kum tanesinin dolduracağını sordu. Yunanca sayı adları “bir miryad miryad”, yani $10^8$ ile bitiyordu. Bu yüzden Arşimet bu sayıdan daha büyük birimler kurdu: $10^8$'i yeni bir birim aldı, sonra bu birimlerden $10^8$ tanesini aldı ve böyle sürdürdü. Tahmini, bugün $10^{63}$ diye yazdığımız sayıdan küçük bir sayıydı. Kendi sisteminde $10^m \cdot 10^n = 10^{m+n}$ çarpım kuralını da sözcüklerle ifade etti [@heath1921v1].

$a^n$ gösterimi çok daha gençtir. Uzun süre yazarlar, bilinmeyenin karesi ve küpü için sözcükler ya da kısaltmalar kullandı. René Descartes, 1637 tarihli Geometri (La Géométrie) adlı kitabında $a^3$, $a^4$ ve $a^5$ yazdı, ama $a^2$ için yine $aa$ yazdı. Pek çok yazar bunu yüz yıl daha sürdürdü [@cajori1928]. Sıfır üs ve negatif üsler bu gösterimden daha önce ortaya çıkar. 1484'te Fransız yazar Nicolas Chuquet, bilinmeyenin kuvvetlerini 0 ve negatif sayı üsleriyle verdi. 1544'te Alman yazar Michael Stifel, 2'nin kuvvetlerini $-3, -2, -1, 0, 1, 2, 3$ üsleriyle art arda yazdı, tıpkı @fig:exp-ladder içindeki gibi. $a^{-n}$ gösterimimizi ve $a^{-n} = \frac{1}{a^n}$ kuralını 1600'lerin ikinci yarısında John Wallis ile Isaac Newton yaygınlaştırdı [@cajori1928].

@sec:exp-zero-negative içindeki fikir, yani eski kurallar doğru kalsın diye yeni bir anlam seçmek, bütün matematiğin bir örüntüsüdür. Buna bazen kalıcılık ilkesi denir. Bu fikirle S10'da karşılaştınız: $(-1)(-1) = 1$ kuralı, dağılma özelliğini koruyan tek seçimdi. Onunla S18'de yeniden karşılaşacaksınız: orada $2^{1/2}$ ifadesine $\sqrt{2}$ anlamı verilir.

## Buradan nereye

Bölüm 2'de kareköklerle hesap yaparız. Bölüm 3'te bir harfin $x^n$ kuvvetleri polinomların yapı taşları olur. Bir polinomun derecesi, içindeki en büyük üstür. Polinomları çarptığımızda derecelerin toplanmasının nedeni de $x^m x^n = x^{m+n}$ çarpım kuralıdır.

S18'de üs herhangi bir gerçek sayı olur. Kitap önce $a > 0$ için $a^{1/n}$ ve $a^{m/n}$ ifadelerine yine $\left(a^m\right)^n = a^{mn}$ kuralını koruyarak anlam verir. Sonra üs değişken olur ve $x \mapsto 2^x$ fonksiyonu, katlanmış kâğıdın katları gibi, eşit zaman adımlarında iki katına çıkan büyümeyi anlatır. Logaritma, kuvvet almanın ters işlemidir: $10^n$ sayısının 10 tabanında logaritması $n$'dir. @fig:exp-scale bu sayıyı ölçeğinin üzerinde gösterir.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993] kuvvetleri birkaç sayfada, çok sayıda kısa problemle işler. Kuvvetlerin son rakamlarıyla ilgili problemleri, buradaki alıştırmalara iyi bir ektir. Rusczyk [@rusczyk2007], yarışmalardan daha zor problemler içeren uzun bir üs bölümü sunar. Jacobs [@jacobs1979], kuralları bilimden ve paradan pek çok örnekle verir. Japonya'nın 9. sınıf kitabı [@kodaira1992b], Bölüm 3 gibi, kuvvetleri polinomlarla yapılan hesapların içinde işler.
