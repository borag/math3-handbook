---
title: Hazır mısınız?
source: content/S24-precalculus/00-front/02-s24-are-you-ready.md
source_hash: "6cb06fb0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap S17'deki fonksiyonları ve grafikleri, S18'deki üstel fonksiyonları ve logaritmaları, S19'daki trigonometriyi kullanır. Ayrıca S20'deki dizileri ve toplamları, S21'deki binom teoremini, S23'teki vektörleri ve karmaşık sayıları kullanır. Daha gerilerde S15'teki ikinci dereceden ifadeleri ve S12'deki çemberleri kullanır. Başlamadan önce bu 15 soruyu kâğıt üzerinde çözün. Sonra cevaplarınızı aşağıdaki cevaplarla karşılaştırın. Her cevap, fikri öğreten bölümü söyler. Üçten fazla soruyu kaçırırsanız devam etmeden önce o bölümleri yeniden okuyun.

## Sorular

1. $f(x) = \dfrac{\sqrt{x - 2}}{x - 5}$ fonksiyonunun tanım kümesini bulun.
2. $f(x) = x^2$ ve $g(x) = x + 3$ olsun. $f(g(x))$ ve $g(f(x))$ ifadelerini bulun. Eşit midirler?
3. $x \neq 3$ için $f(x) = \dfrac{2x + 1}{x - 3}$ fonksiyonunun tersini bulun.
4. $y = (x - 2)^2 - 1$ grafiğinin, $y = x^2$ grafiğinden nasıl elde edildiğini anlatın. Tepe noktasını verin.
5. $x^2 - 5x + 6 < 0$ eşitsizliğini çözün.
6. $x^2 + 6x + y^2 - 4y = 12$ çemberinin merkezini ve yarıçapını bulun.
7. $y = \dfrac{2x + 1}{x - 1}$ fonksiyonunun düşey ve yatay asimptotlarını bulun.
8. $3 \cdot 2^x = 48$ denklemini çözün. Sonra $\log_2 x + \log_2 (x - 2) = 3$ denklemini çözün.
9. $e^{2 \ln 3}$ ve $\ln \sqrt{e}$ ifadelerini sadeleştirin.
10. $150^\circ$ açısını radyan olarak yazın. $\sin 150^\circ$ ve $\cos 150^\circ$ değerlerini bulun.
11. $y = 3 \sin 2x$ fonksiyonunun genliğini ve periyodunu bulun.
12. $x$ dar bir açı ve $\sin x = \frac{3}{5}$ olsun. $\cos x$ ve $\cos 2x$ değerlerini bulun.
13. $1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \dots$ ve $\sum_{k=1}^{10} k^2$ toplamlarını bulun.
14. $(x + h)^3$ ifadesini binom teoremiyle açın.
15. $1 + i$ sayısını kutupsal biçimde yazın. Sonra $(1, 2)$ noktasından geçen ve doğrultu vektörü $(3, -1)$ olan doğrunun parametrik denklemlerini verin.

## Cevaplar

1. Kareköklü ifade için $x - 2 \ge 0$ gerekir, kesir için de $x - 5 \neq 0$ gerekir. Tanım kümesi, $x \neq 5$ olmak üzere $x \ge 2$ koşulunu sağlayan sayılardır. S17, Bölüm 1'e bakın.
2. $f(g(x)) = (x + 3)^2 = x^2 + 6x + 9$ ve $g(f(x)) = x^2 + 3$. Eşit değillerdir: $x = 0$ için değerleri 9 ve 3'tür. S17, Bölüm 5'e bakın.
3. $y = \frac{2x + 1}{x - 3}$ denklemini $x$ için çözün: $xy - 3y = 2x + 1$, buradan $x(y - 2) = 3y + 1$ ve $x = \frac{3y + 1}{y - 2}$ olur. Ters fonksiyon, $x \neq 2$ için $f^{-1}(x) = \frac{3x + 1}{x - 2}$ olur. S17, Bölüm 6'ya bakın.
4. $y = x^2$ grafiğini 2 birim sağa ve 1 birim aşağı öteleyin. Tepe noktası $(2, -1)$ olur. S17, Bölüm 2 ve S15, Bölüm 9'a bakın.
5. $x^2 - 5x + 6 = (x - 2)(x - 3)$. Çarpım, çarpanlardan biri negatif ve diğeri pozitif olduğunda negatiftir, yani $2 < x < 3$ için. S17, Bölüm 12'ye bakın.
6. Tam kareye tamamlayın: $(x + 3)^2 + (y - 2)^2 = 12 + 9 + 4 = 25$. Merkez $(-3, 2)$, yarıçap 5'tir. S15, Bölüm 7 ve S12, Bölüm 10'a bakın.
7. Payda $x = 1$ için 0 olur ve pay orada 3'tür, bu yüzden $x = 1$ düşey asimptottur. Büyük $x$ değerleri için bölüm $\frac{2x}{x} = 2$ değerine yakındır, bu yüzden $y = 2$ yatay asimptottur. S17, Bölüm 11'e bakın.
8. $2^x = 16 = 2^4$, yani $x = 4$. İkinci denklemde $\log_2 (x(x - 2)) = 3$ olur, buradan $x^2 - 2x = 8$ ve $x = 4$ ya da $x = -2$ bulunur. Yalnızca $x = 4$ tanım kümesindedir, çünkü $\log_2 x$ için $x > 0$ gerekir. S18, Bölüm 8 ve 9'a bakın.
9. $e^{2 \ln 3} = (e^{\ln 3})^2 = 9$ ve $\ln \sqrt{e} = \ln e^{1/2} = \frac{1}{2}$. S18, Bölüm 6 ve 8'e bakın.
10. $150^\circ = \frac{150}{180} \pi = \frac{5\pi}{6}$. Birim çemberde $\sin 150^\circ = \frac{1}{2}$ ve $\cos 150^\circ = -\frac{\sqrt{3}}{2}$ olur. S19, Bölüm 5 ve 6'ya bakın.
11. Genlik 3, periyot $\frac{2\pi}{2} = \pi$'dir. S19, Bölüm 7'ye bakın.
12. $\cos x = \sqrt{1 - \frac{9}{25}} = \frac{4}{5}$, $x$ dar açı olduğu için pozitiftir. Sonra $\cos 2x = \cos^2 x - \sin^2 x = \frac{16}{25} - \frac{9}{25} = \frac{7}{25}$ olur. S19, Bölüm 8 ve 10'a bakın.
13. Geometrik serinin ilk terimi 1 ve ortak oranı $\frac{1}{2}$'dir, bu yüzden toplamı $\frac{1}{1 - 1/2} = 2$ olur. Ayrıca $\sum_{k=1}^{10} k^2 = \frac{10 \cdot 11 \cdot 21}{6} = 385$. S20, Bölüm 9 ve 11'e bakın.
14. $(x + h)^3 = x^3 + 3x^2 h + 3x h^2 + h^3$. S21, Bölüm 5'e bakın.
15. $|1 + i| = \sqrt{2}$ ve argüman $\frac{\pi}{4}$'tür, bu yüzden $1 + i = \sqrt{2} \left( \cos \frac{\pi}{4} + i \sin \frac{\pi}{4} \right)$ olur. Doğru, her $t$ gerçek sayısı için $x = 1 + 3t$, $y = 2 - t$ ile verilir. S23, Bölüm 8 ve 4'e bakın.
