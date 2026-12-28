---
title: Yeterince iyi mi?
source: content/D14-computational-complexity/12-hardness-of-approximation/01-inap-opening.md
source_hash: "6428d198"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç kişinin her birinin, kendisi için fazla zor olan bir problemi var.

- Birincisi bir çanta hazırlıyor. Her öğenin bir ağırlığı ve bir değeri var ve çanta belirli bir ağırlık taşıyor. Bu, [[knapsack-problem|sırt çantası problemidir]].
- İkincisi bir çizgenin köşelerini iki tarafa ayırıyor. Taraflar arasında çok sayıda ayrıt olması isteniyor. Bu, [[max-cut|MAX-CUT]] problemidir.
- Üçüncüsü, aralarındaki uzaklıklar verilen $n$ şehirden geçen bir tur planlıyor. Bu, [[travelling-salesman-problem|gezgin satıcı problemidir]].

Her problemin karar biçimi aynıdır: değeri en az $k$ olan bir çözüm ya da uzunluğu en çok $k$ olan bir tur var mıdır? Üç soru da $\mathrm{NP}$-tamdır (çanta ve tur için @cor:ckl-knapsack-partition ve @cor:ckl-tsp, kesim için @thm:inap-apx-hard ispatı). Demek ki $\mathrm{P} \neq \mathrm{NP}$ ise üç kişiden hiçbiri, bütün girdiler için hızlı bir yöntemle en iyi çözümü bulamaz. Karar problemi olarak birbirlerinin aynısı gibi görünürler.

Şimdi üçü de daha azını istiyor. Çözümün en iyisi olması gerekmiyor, ama değeri hakkında bir sözle birlikte gelmesi gerekiyor.

*Çanta.* Siz bir hata söylüyorsunuz, diyelim $\%1$. O zaman hızlı bir algoritma, en büyük değerin en az $\%99$'una ulaşan bir yerleştirme bulur. Daha küçük bir hata için algoritma daha çok zaman ister, ama her $\varepsilon > 0$ hatasına ulaşılabilir (@prop:inap-knapsack).

*Kesim.* Bütün ayrıtların yarısı kolaydır: köşeleri birer birer, önceki köşelere giden ayrıtlardan daha çoğunu kestikleri tarafa koyun. Hiçbir kesimin bütün ayrıtlardan fazlası yoktur, dolayısıyla bu, en iyisinin en az yarısıdır. Kısım 12.8, bir küre üzerindeki vektörlerle $\%87.8$'e ulaşır. Ama $\mathrm{P} \neq \mathrm{NP}$ ise, hiçbir hızlı algoritmanın söz veremeyeceği, $\%100$'ün altında bir sayı vardır.

*Tur.* Burada hiçbir söz verilemez. Uzaklıklar keyfî ise ve $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir hızlı algoritma uzunluğu en iyisinin en çok yüz katı, hatta bir milyon katı olan turlar bulamaz (@prop:inap-tsp).

@fig:inap-scale bu problemleri ve başka birkaçını bir doğru üzerine koyar. Sayı, en iyi değerin ulaşılan oranıdır. Küçük değerlerin iyi olduğu bir problem için ters yönde böleriz: en küçük uzunluğun iki katı uzunlukta bir tur $\frac12$ oranına ulaşır.

Farkı yaratan nedir? $\mathrm{NP}$-tamlık tek bir adımla ilgilidir: $k$ değeri ya da $k - 1$ değeri. Alışılmış indirgemeler yalnızca bu adımı korur. $\%1$ yanılan bir algoritma onu görmez. Böyle bir algoritmayı dışlamak için, değerleri arasında geniş bir aralık olan iki örnek grubuna götüren bir indirgeme gerekir. Bölüm 11'deki [[pcp-theorem|PCP teoremi]], $3$-CNF formülleri için ilk aralığı verir (@cor:pcpg-max-three-sat). Bu bölümde aralığı problemden probleme taşıyor ve yol boyunca genişletiyoruz.

::: check chk:inap-opening
1. MAX-CUT için bir algoritma her zaman, en büyük ayrıt sayısının en az $\frac{9}{10}$'u kadar ayrıtı olan bir kesim döndürüyor. $k$ bu en büyük sayı olsun. Hangi $k$ için en iyi bir kesim bulduğu kesindir?
2. Bir algoritma en küçük uzunluğun en çok iki katı uzunlukta turlar buluyor. Bu, @fig:inap-scale içindeki doğru üzerinde en iyi değerin hangi oranıdır?
3. “Uzunluğu en çok $k$ olan bir tur var mıdır?” sorusunun bütün $k$'ler için cevabı neden en iyi turun uzunluğunu verir?
:::
