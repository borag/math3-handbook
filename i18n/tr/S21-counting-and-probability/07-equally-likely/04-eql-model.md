---
title: "İyi bir model seçmek"
source: content/S21-counting-and-probability/07-equally-likely/04-eql-model.md
source_hash: "8b857d4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki zar atılıyor ve toplamlarına bakıyoruz. Toplam, 2'den 12'ye kadar olan 11 sayıdan biridir. $P(\text{toplam } 7) = \frac{1}{11}$ midir? Hayır: 11 toplamın listesi bir örnek uzaydır ama çıktıları eş olasılıklı değildir. 2 toplamı için $(1, 1)$ gerekir, 7 toplamı için ise altı çift vardır. $\frac{|A|}{|\Omega|}$ formülü, ancak çıktılar gerçekten eş olasılıklıysa doğru sonuç verir. Bu kısım çıktıların eş olasılıklı olup olmadığını nasıl kontrol edeceğinizi ve olmadıklarında ne yapacağınızı gösterir.

## Eş olasılıklı çıktılar simetriden gelir

Bu bölümdeki her deneyde çıktılar simetri nedeniyle eş olasılıklıdır. Bir zarın altı yüzü aynı şekildedir, bu yüzden hiçbir yüzün ötekilere üstünlüğü yoktur. İyi karıştırılmış bir destedeki kartlar rastgele bir sıradadır, bu yüzden hiçbir elin de ötekilere üstünlüğü yoktur. İki zarın 36 çifti eş olasılıklıdır, çünkü kırmızı zarın her yüzü eş olasılıklıdır ve mavi zarın sonucu kırmızı zara bağlı değildir. Bu son gerekçeyi Bölüm 9 kesinleştirir.

Toplamlar eş olasılıklı değildir. @fig:eql-sums her toplam için çiftleri sayar. $s$ toplamının $6 - |s - 7|$ çifti vardır, bu yüzden olasılıklar 2 için $\frac{1}{36}$ değerinden 7 için $\frac{6}{36}$ değerine çıkar ve 12 için yeniden $\frac{1}{36}$ değerine iner.

::: figure fig:eql-sums {fig=s21-eql-sums width=0.85}
İki zarın 2'den 12'ye kadar olan her toplam için çift sayısı, bir sütun grafiği olarak. Sütunlar 1'den 6'ya çıkar ve yeniden 1'e iner. 11 toplam eş olasılıklı değildir.
:::

::: example ex:eql-three-dice (Üç zarla dokuz ya da on)
Üç zar atılıyor. 9 toplamı, her biri 1, 2, 3, 4, 5 ya da 6 olan üç sayının toplamı olarak, terimler azalan sırada olmak üzere altı biçimde yazılabilir: $6 + 2 + 1$, $5 + 3 + 1$, $5 + 2 + 2$, $4 + 4 + 1$, $4 + 3 + 2$ ve $3 + 3 + 3$. 10 toplamı da altı biçimde yazılabilir: $6 + 3 + 1$, $6 + 2 + 2$, $5 + 4 + 1$, $5 + 3 + 2$, $4 + 4 + 2$ ve $4 + 3 + 3$. 9 ve 10 eş olasılıklı mıdır?

Hayır. Eş olasılıklı çıktılar, $6^3 = 216$ sıralı üçlüdür. $6 + 2 + 1$ yolu $3! = 6$ üçlüden, $5 + 2 + 2$ yolu 3 üçlüden, $3 + 3 + 3$ ise 1 üçlüden gelir. 9 toplamı için sayılar $6 + 6 + 3 + 3 + 6 + 1 = 25$ eder. 10 için $6 + 3 + 6 + 6 + 3 + 3 = 27$ eder. Böylece $P(9) = \frac{25}{216}$ ve $P(10) = \frac{27}{216}$ olur. Üç zarı çok kez atan oyuncular, 10'un 9'dan biraz daha sık geldiğini görebilir.
:::

::: pitfall pit:eql-unordered (Sırasız sonuçlar nadiren eş olasılıklıdır)
İki madenî para atın. Mai şöyle diyor: “Üç sonuç var: iki tura, iki yazı ya da her birinden bir tane. O hâlde her birinden bir tane gelme olasılığı $\frac{1}{3}$.” Bu üç sonuç eş olasılıklı değildir. Paralara birinci ve ikinci adını verirsek TT, TY, YT ve YY çıktıları eş olasılıklıdır ve “her birinden bir tane” olayı $\{\mathrm{TY}, \mathrm{YT}\}$ kümesidir, olasılığı $\frac{1}{2}$ olur. Nesneler birbirine benzese bile onlara yine de ad ya da renk verin. Paralar, bizim onları ayırt edemediğimizi bilmez.
:::

## Olasılık modelleri

Bazı deneylerde hiç simetri yoktur. Bir raptiye sivri ucu yukarı ya da aşağı gelebilir ve bu iki çıktıyı eş olasılıklı yapan hiçbir şey yoktur. Hileli bir zar bir yüzü kayırır. Bu durumlarda her çıktıya kendi olasılığını veririz: S13 Bölüm 8'deki gibi çok sayıda [[trial|deneme]] verisinden ya da fiziksel bir nedenden.

::: definition def:eql-model (Olasılık modeli) {lean="none: the school name for a probability mass function on a finite sample space, a nonnegative weight on each outcome with sum 1"}
Olasılık modeli, sonlu bir $\Omega$ örnek uzayı ile her $\omega$ çıktısı için bir $p(\omega) \ge 0$ sayısından oluşur ve $p(\omega)$ sayılarının toplamı 1'dir. Bir $A$ olayının olasılığı, $A$ içindeki $\omega$ çıktıları üzerinden $p(\omega)$ değerlerinin toplamıdır:
$$ P(A) = \sum_{\omega \in A} p(\omega). $$
:::

$N$ çıktının her birinin $p(\omega) = \frac{1}{N}$ olduğu durumda toplam, $\frac{1}{N}$ değerine eşit $|A|$ terim içerir, bu yüzden $P(A) = \frac{|A|}{N}$ olur. @sec:eql-space içindeki tanım, eş olasılıklı çıktıların özel durumudur.

::: theorem thm:eql-model-rules (Her modelde geçerli kurallar)
Her olasılık modelinde $0 \le P(A) \le 1$, $P(\varnothing) = 0$ ve $P(\Omega) = 1$ olur. Toplama kuralı, tümleyen kuralı ve $P(A \cup B) = P(A) + P(B) - P(A \cap B)$ kuralı, bütün $A$ ve $B$ olayları için geçerlidir.
:::

::: proof
$\varnothing$ üzerindeki toplamın hiç terimi yoktur, bu yüzden 0'dır ve $\Omega$ üzerindeki toplam tanım gereği 1'dir. Her $p(\omega)$ en az 0 olduğu için $P(A) \ge 0$ olur. $\Omega$ üzerindeki toplam, $A$ üzerindeki toplamın bütün terimlerini ve en az 0 olan daha fazla terim içerdiği için $P(A) \le P(\Omega) = 1$ olur. $A$ ve $B$ ayrık ise $A \cup B$ içindeki her çıktı bunlardan tam birindedir. Böylece $A \cup B$ üzerindeki toplam, $A$ üzerindeki toplama ve $B$ üzerindeki toplama ayrılır, bu da toplama kuralıdır. Tümleyen kuralı, @thm:eql-complement içindeki gibi toplama kuralından çıkar. Herhangi $A$ ve $B$ için $A \cup B$ birleşimi, ayrık $A$ ve $B \cap A^c$ olaylarının birleşimidir ve $B$ de ayrık $A \cap B$ ve $B \cap A^c$ olaylarının birleşimidir. Böylece $P(A \cup B) = P(A) + P(B \cap A^c) = P(A) + P(B) - P(A \cap B)$ olur.
:::

Böylece @sec:eql-rules içindeki kurallar eş olasılıklı çıktılara bağlı değildir. Bundan sonra bunları her modelde kullanırız.

::: example ex:eql-loaded (Hileli bir zar)
Bir zar, altı gelme olasılığı 0.25 olacak biçimde hileli yapılmıştır; diğer beş yüz eş olasılıklıdır. O hâlde diğer her yüzün olasılığı $\frac{1 - 0.25}{5} = 0.15$ olur. Çift sayı gelme olasılığı $p(2) + p(4) + p(6) = 0.15 + 0.15 + 0.25 = 0.55$ ve en çok 4 olan bir sayı gelme olasılığı $4 \cdot 0.15 = 0.6$ olur.
:::

## Simetri bizi uzun bir sayımdan kurtarır

::: example ex:eql-second-card (İkinci kart)
Karıştırılmış bir desteden iki kart dağıtılıyor. İkinci kartın as olma olasılığı kaçtır?

Uzun yol: çıktılar, farklı iki kartın $52 \cdot 51$ sıralı çiftidir. İkinci kart as ise 4 asın herhangi biri olabilir ve birinci kart diğer 51 kartın herhangi biridir. Bu yüzden olasılık $\frac{4 \cdot 51}{52 \cdot 51} = \frac{4}{52} = \frac{1}{13}$ olur.

Kısa yol: karıştırılmış bir deste, her kartı ikinci sıraya, birinci sıraya koyduğu olasılıkla koyar. Bu yüzden ikinci kart, birinci kartla aynı olasılıkla, yani $\frac{4}{52}$ olasılıkla as olur.
:::

Kısa yol çoğu zaman insanları şaşırtır. Birinci kart görülmediği için hiçbir şeyi değiştirmez. Birinci kartı görürsek ne olacağını Bölüm 8 sorar.

::: check chk:eql-model
1. İki madenî para atılıyor. 4 çıktılı bir örnek uzayla tam olarak bir tura gelme olasılığını bulun.
2. İki zarın toplamının 4 olma olasılığını ve en az 10 olma olasılığını bulun.
3. Bir çark 1'i 0.5, 2'yi 0.3 ve 3'ü 0.2 olasılıkla gösteriyor. Tek sayı gelme olasılığını bulun.
4. Karıştırılmış bir desteden on kart dağıtılıyor. Onuncu kartın kupa olma olasılığını bulun.
:::
