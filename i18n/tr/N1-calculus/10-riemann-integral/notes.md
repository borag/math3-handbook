---
title: Notlar
source: content/N1-calculus/10-riemann-integral/notes.md
source_hash: "aa046f4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Arşimet, MÖ üçüncü yüzyılda bir parabol diliminin alanını buldu. Dilimi üçgenlerle doldurdu ve çifte çelişkiyle ispatla alanın en büyük üçgenin alanının üçte dördünden ne fazla ne de eksik olmadığını gösterdi [@heath1921]. Bu tüketme yöntemi @sec:ri-area içindeki fikirdir: alanı, alanları bilinen iki şekil kümesinin arasına sıkıştırın. Gottfried Wilhelm Leibniz, $\int$ işaretini 1675 tarihli bir el yazmasında, ince şeritlerin toplamını anlatan “summa” sözcüğünün uzun bir S harfi olarak yazdı. Leibniz ve Newton için integral türevin tersiydi ve hangi fonksiyonların integralinin olduğunu sormadılar.

Augustin-Louis Cauchy, 1823 yılında École polytechnique'teki derslerinde, sürekli bir fonksiyonun integralini sol uçları etiket alarak $\sum f(x_{k-1}) \, \Delta x_k$ toplamlarının limiti olarak tanımladı. İntegrali ters türevden önce tanımlayan ve limitin var olduğunu ispatlayan ilk kişi oydu. İspatında düzgün sürekliliği adını anmadan kullandı ve ispat ancak Heine'nin 1872 tarihli çalışmasından sonra tamamlandı. 1821 tarihli *Cours d'analyse* adlı kitabı, limit tanımıyla zemini hazırlamıştı [@cauchy1821].

Bernhard Riemann 1854 tarihli Habilitation tezini trigonometrik seriler üzerine yazdı ve tez ancak 1868'de, ölümünden sonra basıldı [@oconnor1998r]. Hangi fonksiyonların bu tür serilerin toplamı olduğunu sormak için süreksiz fonksiyonların integrallerine ihtiyaç duydu. Her tür etikete izin verdi, integrali incelik 0'a yakınsarken toplamların limiti olarak tanımladı ve parçalar üzerindeki salınımları kullanan, @thm:riemann-criterion içindekine yakın bir ölçüt ifade etti. Ayrıca paydası çift olan her rasyonel noktada süreksiz olan integrallenebilir bir fonksiyon verdi. Gaston Darboux, 1875'te alt ve üst toplamları ile alt ve üst integrali ortaya koydu ve @exr:ri-darboux-mesh içindeki teoremi ispatladı [@darboux1875]. Bizim tanımımız Darboux'nunkidir ve @thm:riemann-sums-converge bunun Riemann'ınkiyle uyuştuğunu gösterir.

Henri Lebesgue, 1902 tarihli tezinde aralıklar yerine kümeleri ölçtü ve daha geniş bir integral kurdu [@lebesgue1902]. Aynı çalışmada @rem:ri-lebesgue içindeki ölçütü ispatladı. [@bressoud2008], bu tarihi, her adımı zorunlu kılan problemlerle birlikte anlatır.

## Buradan nereye

Bölüm 11 analizin temel teoremini ispatlar: $f$'nin $a$'dan $x$'e integrali, sürekli bir $f$'nin bir ters türevidir ve bir integral, herhangi bir ters türevin değişimidir. Bu, bu bölümdeki integrali Bölüm 7'deki türevle bağlar ve bu bölümün toplamlarla tahmin ettiği integrallerin çoğunu hesaplar. Bölüm 12, integrali limitlerle sınırsız fonksiyonlara ve sonsuz aralıklara genişletir. Bölüm 13, Taylor teoremindeki kalanın integral biçimi için ağırlıklı ortalama değer teoremini (@prop:ri-weighted-mean-value) kullanır. Bölüm 14, fonksiyon limitlerinin integralleri için @exr:ri-change-one-point ile salınım lemmasını kullanır. Bölüm 16 logaritmayı bir integral olarak tanımlar: $\ln x = \int_1^x dt/t$. Ölçü ve integrasyon cildi Lebesgue integralini kurar, Lebesgue ölçütünü ispatlar ve Riemann integralinin özel bir durum olduğunu gösterir.

## Başka kitaplar

[@abbott2015, Bölüm 7], integrali bizim yaptığımız gibi alt ve üst toplamlarla tanımlar ve bir projede Lebesgue ölçütüyle biter. [@spivak2008, Bölüm 13], aynı tanımı çok sayıda alıştırma ve alan problemi üzerine uzun bir tartışmayla verir. [@rudin1976, Bölüm 6], toplamlarda bir ağırlık fonksiyonu bulunan Riemann-Stieltjes integralini tanımlar ve bu bölümün teoremlerini bu çerçevede ispatlar. [@bressoud2008], Riemann'ı tanımına götüren Fourier serisi sorularından başlar.
