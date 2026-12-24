---
title: Notlar
source: content/G9-differential-topology/07-handle-decompositions/notes.md
source_hash: "dce376da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kulplar ilk olarak $3$ boyutta ortaya çıktı. Heegaard, 1916'da Fransızca olarak yayımlanan 1898 tarihli tezinde, bir 3-manifoldu kulplu iki cisme ayırır [@heegaard1916]. Poincaré 1904'te, $S^3$'ün homolojisine sahip olan ama $S^3$ olmayan bir manifoldu betimlemek için cinsi $2$ olan böyle bir ayrışım kullandı [@poincare1904]. Dehn, bir düğümün çevresindeki dolu simidi küreden çıkarıp başka bir biçimde geri yapıştırdı ve böylece bu türden birçok manifold buldu [@dehn1910]. Bu, bir düğüm üzerinde cerrahidir. 1933'te Reidemeister ve Singer, aynı manifoldun iki ayrışımının, her ikisine de standart çiftler eklememizden sonra denk hâle geldiğini ispatladı [@reidemeister1933; @singer1933].

1960 ve 1961'de cerrahi, küresel modifikasyonlardan söz eden Wallace'ın [@wallace1960] ve Milnor'ın [@milnor1961] çalışmalarında bütün boyutlar için bir yöntem oldu. Aynı yıllarda Smale, bir fonksiyonun kritik noktalarını indekslerine göre sıraladı ve bunların çiftlerini yok etti. Bu, $5$ ve daha yüksek boyutlar için Poincaré sanısını verdi [@smale1961]. 1962 tarihli makalesi manifoldları kulplardan kurar ve kaydırmalar matrisleri değiştirir [@smale1962]. Milnor'ın ders notları aynı sonuçları fonksiyonlarla ve gradyan benzeri alanlarla ispatlar [@milnor1965b].

Lickorish ve Wallace, küredeki halkalar üzerinde cerrahinin her kapalı yönlendirilmiş 3-manifoldu verdiğini iki farklı ispatla gösterdi [@lickorish1962; @wallace1960]. Kirby, halkalar arasındaki hamleleri 1978'de buldu [@kirby1978].

## Buradan nereye

Bölüm 8 cerrahiyi ve onun izini kullanır. İki manifold ancak ve ancak cerrahiler onları birbirine bağlıyorsa kobordanttır ve yönlendirmeler varken imza bir engeldir. Bölüm 9, @sec:hndl-complex kısmındaki matrislerin kulpları yok etmek için ne zaman yeterli olduğunu sorar. $W$, uçları basit bağlantılı olan, $n \geq 6$ boyutlu, basit bağlantılı bir kobordizm olsun ve $2 \leq \lambda \leq n - 4$ olsun. O zaman yalnızca @prop:hndl-standard-pair içindeki standart çift değil, elemanı $\pm 1$ olan bir $\lambda$-kulp ile bir $(\lambda+1)$-kulp da yok edilebilir. Bölüm 10, @ex:hndl-e8 içindekine benzer bir manifoldu $8$ boyutta kurar. Bu manifoldun sınırı, başka bir pürüzsüz yapıya sahip bir küredir.

Mathlib'de [@mathlib2026] determinantlar ve bir esas ideal bölgesi üzerinde Smith normal biçimi vardır. $E_8$'in Cartan matrisi de determinantıyla birlikte vardır. Manifoldların bir sınır boyunca yapıştırılması yoktur, bu yüzden orada kulplar hakkında hiçbir önerme yazılamaz. @exr:hndl-lean-matrices alıştırmasının çözümü, bu bölümden matrisler hakkında iki olguyu ispatlar.

## Başka kitaplar

Kosinski [@kosinski1993, Bölüm 6 ve 7] kulpları, onların sırasını ve sadeleşmesini bütün boyutlarda, köşelere özen göstererek ele alır. Milnor [@milnor1965b, Kısım 4-6] fonksiyonlarla çalışır: Kısım 4 kritik noktaları sıraya koyar, Kısım 5 ve 6 ise bunların çiftlerini yok eder. @thm:hndl-rearrangement için verdiğimiz ispat onunkine yakındır. Matsumoto [@matsumoto2002], $4$ boyutta da olmak üzere, birçok kulp ve kaydırma çizer. Gompf ve Stipsicz [@gompfstipsicz1999, Bölüm 4 ve 5], 4-manifoldların resimleri için başvurulacak kitaptır.
