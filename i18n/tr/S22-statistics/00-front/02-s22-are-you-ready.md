---
title: Hazır mısınız?
source: content/S22-statistics/00-front/02-s22-are-you-ready.md
source_hash: "181c106e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap S13'teki veri gösterimlerini ve özetlerini, S20'deki $\Sigma$ işaretli toplamları, S14'teki doğruları, S18'deki $e$ sayısını ve S21'deki olasılığı kullanır. Başlamadan önce bu 15 soruyu kâğıt üzerinde çözün. Sonra cevaplarınızı aşağıdaki cevaplarla karşılaştırın. Her cevap, fikri öğreten bölümü belirtir. Üçten fazla soruyu kaçırırsanız devam etmeden önce o bölümleri yeniden okuyun.

## Sorular

1. 3, 8, 1, 9, 4, 7 verisinin ortalamasını ve ortancasını bulun.
2. 2, 4, 5, 7, 8, 10, 12, 15 verisinin alt çeyreğini, üst çeyreğini ve çeyrekler açıklığını bulun.
3. Küçük bir firmadaki maaşların ortalaması 52 bin lira, ortancası 41 bin liradır. Dağılımın sağa mı, sola mı çarpık olması daha olasıdır? Bir gerekçe verin.
4. Bir okul, 800 öğrencisinin okula nasıl geldiğini öğrenmek istiyor. Satranç kulübündeki 30 öğrenciye soruyor. Bu örneklemin neden yanlış bir tablo çizebileceğine iki gerekçe yazın.
5. $\sum_{i=1}^{4} (2i - 1)$ ve $\sum_{i=1}^{3} i^2$ değerlerini hesaplayın.
6. $(2, 5)$ ve $(6, 13)$ noktalarından geçen doğrunun eğimini bulun ve denklemini yazın.
7. Bir saçılım grafiği 20 öğrencinin boyunu ve kulaç uzunluğunu gösteriyor ve eğilim doğrusu yukarı doğru gidiyor. Bu, boyu uzun bir öğrenci hakkında size ne söyler?
8. $\sqrt{\dfrac{0.25 \cdot 0.75}{300}}$ değerini hesaplayın.
9. $e^{-2}$ değerini üç ondalık basamağa kadar hesaplayın. $e^{-x^2/2}$ hangi $x$ sayısı için en büyüktür ve neden?
10. $y = f\left(\frac{x - 3}{2}\right)$ grafiği, $y = f(x)$ grafiğine göre nasıl yerleşir?
11. İki hilesiz zar atılıyor. Toplamın 7 olma olasılığını bulun.
12. 10 kitaptan 3 kitabı kaç yolla seçebilirsiniz?
13. 200 kişilik bir grupta 50 kişi sigara içiyor. Sigara içenlerin 15'inde öksürük var, içmeyenlerin de 15'inde öksürük var. Bir kişi sigara içiyorsa öksürüğü olma olasılığını bulun. Sonra bir kişinin öksürüğü varsa sigara içme olasılığını bulun.
14. Bir oyun 0.2 olasılıkla 10 lira ödüyor, aksi hâlde hiçbir şey ödemiyor. Ödemenin beklenen değerini bulun.
15. Hilesiz bir madenî para 4 kez atılıyor. Tam 2 kez tura gelme olasılığını bulun. Para 100 kez atılırsa beklenen tura sayısı kaçtır?

## Cevaplar

1. Ortalama $\frac{3 + 8 + 1 + 9 + 4 + 7}{6} = \frac{32}{6} \approx 5.33$'tür. Sıralanmış veri 1, 3, 4, 7, 8, 9'dur, bu yüzden ortanca $\frac{4 + 7}{2} = 5.5$'tir. S13, Bölüm 3'e bakın.
2. Alt yarı 2, 4, 5, 7'dir, bu yüzden $Q_1 = \frac{4 + 5}{2} = 4.5$. Üst yarı 8, 10, 12, 15'tir, bu yüzden $Q_3 = \frac{10 + 12}{2} = 11$. Çeyrekler açıklığı $11 - 4.5 = 6.5$'tir. S13, Bölüm 4'e bakın.
3. Sağa çarpıktır. Birkaç büyük maaş ortalamayı yukarı çeker ama ortancayı oynatmaz. Bu yüzden ortalama ortancadan büyüktür. S13, Bölüm 2 ve 3'e bakın.
4. Tek bir kulübün öğrencileri bütün öğrencilere benzemez: örneğin okuldan sonra geç saatlere kadar kalabilir ve farklı bir yolla gidip gelebilirler. Ayrıca öğrenciler rastgele seçilmedi, bu yüzden seçim bazı grupları kayırabilir. S13, Bölüm 6'ya bakın.
5. $1 + 3 + 5 + 7 = 16$ ve $1 + 4 + 9 = 14$. S20, Bölüm 6'ya bakın.
6. Eğim $\frac{13 - 5}{6 - 2} = 2$'dir. Doğru $y - 5 = 2(x - 2)$, yani $y = 2x + 1$'dir. S14, Bölüm 4'e bakın.
7. Boyu uzun öğrencilerin kulacı da daha büyük olma eğilimindedir. Bu, her uzun boylu öğrencinin kulacının büyük olduğunu söylemez, yalnızca eğilimin bu yönde olduğunu söyler. S14, Bölüm 9'a bakın.
8. $\frac{0.1875}{300} = 0.000625$ ve $\sqrt{0.000625} = 0.025$. S15, Bölüm 2'ye bakın.
9. $e^{-2} \approx 0.135$. $-\frac{x^2}{2}$ üssü hiçbir zaman pozitif değildir ve yalnızca $x = 0$ için 0'dır. $e^t$ fonksiyonu artan olduğu için $e^{-x^2/2}$, $x = 0$ noktasında en büyüktür ve orada 1'dir. S18, Bölüm 6'ya bakın.
10. $f$ grafiğini $y$ ekseninden uzaklaşacak biçimde 2 çarpanıyla uzatın, sonra 3 birim sağa öteleyin. S17, Bölüm 2'ye bakın.
11. Eş olasılıklı 36 çıktı vardır ve bunların 6'sında toplam 7'dir: $(1, 6), (2, 5), \ldots, (6, 1)$. Olasılık $\frac{6}{36} = \frac{1}{6}$'dir. S21, Bölüm 7'ye bakın.
12. $\binom{10}{3} = \frac{10 \cdot 9 \cdot 8}{3 \cdot 2 \cdot 1} = 120$. S21, Bölüm 3'e bakın.
13. $\frac{15}{50} = 0.3$. Toplamda $15 + 15 = 30$ kişinin öksürüğü vardır ve bunların 15'i sigara içer, bu yüzden ikinci olasılık $\frac{15}{30} = 0.5$'tir. İki olasılık farklıdır. S21, Bölüm 8'e bakın.
14. $10 \cdot 0.2 + 0 \cdot 0.8 = 2$ lira. S21, Bölüm 11'e bakın.
15. $\binom{4}{2}\left(\frac{1}{2}\right)^4 = \frac{6}{16} = \frac{3}{8}$. 100 atışta beklenen tura sayısı $100 \cdot \frac{1}{2} = 50$'dir. S21, Bölüm 12'ye bakın.
