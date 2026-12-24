---
title: Notlar
source: content/G9-differential-topology/09-h-cobordism-theorem/notes.md
source_hash: "07e7ae27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré 1904'te kapalı ve basit bağlantılı bir 3-manifoldun küre olup olmadığını sordu [@poincare1904]. Aynı makalede @ex:hcob-homology-sphere içindeki homoloji küresini kurdu; bu örnek homolojinin yeterli olmadığını gösterir. Elli yıldan uzun bir süre boyunca hiç kimse bu soruyu $2$'den büyük herhangi bir boyutta cevaplayamadı.

Diskle yapılan hile 1944 tarihlidir. Whitney onu her $n$-manifoldu $\mathbb{R}^{2n}$ içine gömmek için kullandı: daldırılmış bir manifoldun çift noktalarını ikişer ikişer yok etti [@whitney1944]. 1960'ta Smale yüksek boyutlar için ispatı buldu. İlk makale bir fonksiyonun kritik noktalarını indekslerine göre sıralar ve boyutu en az $5$ olan bir homotopi küresinin küreye homeomorf olduğunu ispatlar [@smale1961]. İkincisi h-kobordizm teoremini ve bu teoremin diskler ve manifoldların yapısı için sonuçlarını içerir [@smale1962]. Yaklaşık aynı sıralarda Stallings, boyutu en az $7$ olan üçgenlenmiş manifoldlar için başka bir ispat verdi [@stallings1960], Zeeman da bunu $5$ ve $6$ boyutlarına genişletti [@zeeman1961]. Onların ispatlarında küre, yuvarlar tarafından yutulabilen iki kümenin birleşimidir.

Eksik kalan iki boyut daha uzun sürdü. Freedman $4$ boyutundaki topolojik sanıyı 1982'de ispatladı [@freedman1982]. Donaldson birkaç yıl sonra h-kobordizm teoreminin pürüzsüz 4-manifoldlar için yanlış olduğunu gösterdi [@donaldson1987]. Perelman $3$ boyutundaki sanıyı Ricci akışıyla ispatladı [@perelman2002]. $4$ boyutlu her homotopi küresinin $S^4$'e difeomorf olup olmadığı sorusu çözülmemiştir. Aralık 2026 tarihli, hakem denetiminden geçmemiş bir ön baskı, bazılarının difeomorf olmadığını iddia ediyor [@openai2026k].

Temel grubun aşikâr olmadığı durum, Milnor'ın 1961 tarihli örneğiyle başladı [@milnor1961b]. Barden, Mazur ve Stallings s-kobordizm teoremini birbirlerinden bağımsız olarak buldular ve Kervaire'in makalesinin başlığında onların adları vardır [@kervaire1965].

## Buradan nereye

Bölüm 10, $S^7$'ye difeomorf olmayan $7$ boyutlu homotopi küreleri kurar. @thm:hcob-poincare gereğince bunların her biri, bir yapıştırma dönüşümüyle birlikte iki diskten oluşur ve @cor:hcob-diffeomorphic gereğince, denklik bağıntısı h-kobordizm olmak üzere bir grup oluştururlar. Orada $\Sigma \times \mathbb{R}$ çarpımlarıyla da karşılaşacaksınız.

Mathlib [@mathlib2026] genelleştirilmiş Poincaré sanısını istenen bir sonuç olarak ifade eder: bütün boyutlarda topolojik manifoldlar için ve $3$ boyutunda pürüzsüz manifoldlar için. İspatlar eksiktir. Mathlib'de kulplar ve kobordizmler yoktur, bu yüzden bu bölümün teoremi orada az bir çabayla ifade edilemez. @exr:hcob-lean-matrices alıştırmasının çözümü, cebirsel kısmı $2$ boyutlu matrisler için ispatlar.

## Başka kitaplar

Milnor'ın ders notları [@milnor1965b] klasik kaynaktır. Milnor fonksiyonlarla ve gradyan benzeri alanlarla çalışır. Kitabında iki sadeleşme teoremi Kısım 5 ve 6'da, taban değişimi Kısım 7'dedir. Kısım 8, $0$ ve $1$ indekslerini ele alır; Kısım 9'da ise teorem ve sonuçları vardır. Kosinski [@kosinski1993, Bölüm 6-8] kulpları bizim gibi kullanır ve sınırı olan manifoldları da aynı anda ele alır. Burulma ve s-kobordizm teoremi için Milnor'ın derleme makalesini [@milnor1966] okuyun.
