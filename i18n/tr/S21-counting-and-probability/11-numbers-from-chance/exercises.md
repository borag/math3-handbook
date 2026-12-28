---
title: Alıştırmalar
source: content/S21-counting-and-probability/11-numbers-from-chance/exercises.md
source_hash: "1d96b78f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rvr-diff {level=1}
İki zar atılıyor ve $D$, büyük sayıdan küçük sayının çıkarılmasıyla bulunan farktır. İki zar aynı sayıyı gösterirse $D = 0$ olur. $D$'nin olasılık dağılımının tablosunu yapın ve $E(D)$'yi bulun.
:::

::: exercise exr:rvr-missing {level=1}
Bir $X$ rastgele değişkeni 0, 1, 2 ve 3 değerlerini sırasıyla 0.1, 0.3, $p$ ve 0.2 olasılıklarıyla alıyor. $p$, $P(X \ge 2)$, $E(X)$, $\operatorname{Var}(X)$ ve $X$'in standart sapmasını bulun.
:::

::: exercise exr:rvr-spinner {level=1}
Bir çark üç parçadan oluşuyor. Çark 1. parçada $\frac{1}{2}$ olasılıkla durur ve 1 lira öder, 2. parçada $\frac{1}{3}$ olasılıkla durur ve 3 lira öder, 3. parçada $\frac{1}{6}$ olasılıkla durur ve 12 lira öder. Beklenen kazancı bulun. Bir oyunun bedeli 4 liradır. Bir oyuncunun oyun başına beklenen kârını bulun.
:::

::: exercise exr:rvr-scale {level=1}
Bir $X$ rastgele değişkeni için $E(X) = 4$ ve $\operatorname{Var}(X) = 9$ olsun. $E(3X - 2)$, $\operatorname{Var}(3X - 2)$, $3X - 2$'nin standart sapmasını ve $E(X^2)$'yi bulun.
:::

::: exercise exr:rvr-four-faces {level=1}
Dört yüzlü bir zar 1, 2, 3 ya da 4 gösterir ve her biri $\frac{1}{4}$ olasılıkla gelir. Zarın gösterdiği sayının ortalamasını, varyansını ve standart sapmasını bulun.
:::

::: exercise exr:rvr-red {level=1}
Bir torbada 3 kırmızı ve 2 mavi bilye var. İlk bilye geri konmadan iki bilye çekiliyor ve $X$, çekilen kırmızı bilyelerin sayısıdır. $X$'in olasılık dağılımının tablosunu yapın ve $E(X)$'yi bulun. Sonra $E(X)$'yi iki gösterge değişkeniyle yeniden bulun.
:::

::: exercise exr:rvr-max-var {level=2}
İki zardaki büyük olan sayı $M$'nin varyansını ve standart sapmasını bulun. @ex:rvr-max ve @ex:rvr-max-mean örneklerinden yararlanın.
:::

::: exercise exr:rvr-insurance {level=2}
Bir şirket bir poliçeyi 5000 liraya satıyor. 0.02 olasılıkla poliçe sahibine 200 000 lira ödüyor, aksi hâlde hiçbir şey ödemiyor. Şirketin bir poliçeden elde ettiği kârın ortalamasını ve standart sapmasını bulun. Şirket böyle 1000 poliçe satıyor ve ödemeler bağımsızdır. Toplam kârın ortalamasını ve standart sapmasını bulun.
:::

::: exercise exr:rvr-same-mean {level=2}
A oyunu $\frac{1}{2}$ olasılıkla 10 lira öder. B oyunu $\frac{1}{20}$ olasılıkla 100 lira öder. Aksi hâlde her iki oyun da hiçbir şey ödemez. İki oyunun beklenen kazancının aynı olduğunu gösterin ve standart sapmalarını karşılaştırın.
:::

::: exercise exr:rvr-heads-pairs {level=2}
Bir madenî para 10 kez atılıyor. Bir turadan hemen sonra yine tura gelen yerlerin beklenen sayısını bulun. Örneğin TTTYT dizisinde böyle iki yer vardır.
:::

::: exercise exr:rvr-birthday {level=2}
Bir sınıfta 23 öğrenci var ve her doğum günü, diğerlerinden bağımsız olarak, 365 eş olasılıklı günden biridir. Doğum günü aynı olan öğrenci çiftlerinin beklenen sayısını bulun. Cevabı @thm:eql-birthday ile karşılaştırın.
:::

::: exercise exr:rvr-bridge {level=2}
52 kartlık bir desteden 13 kartlık bir el dağıtılıyor. Elde bulunan as, kupa ve resimli kart (vale, kız ve papaz) sayılarının beklenen değerlerini bulun.
:::

::: exercise exr:rvr-boxes {level=2}
Beş bilye 5 kutuya atılıyor. Her bilye, diğerlerinden bağımsız olarak rastgele bir kutuya gidiyor. Boş kalan kutuların beklenen sayısını bulun.
:::

::: exercise exr:rvr-own-var {level=3}
@ex:rvr-own-cards örneğinde her $n \ge 2$ için $\operatorname{Var}(X) = 1$ olduğunu gösterin. $n = 5$ için cevabı 44, 45, 20, 10, 0 ve 1 sayılarıyla kontrol edin.
:::

::: exercise exr:rvr-best-guess {level=3}
$X$ bir rastgele değişken, $c$ bir sayı olsun. Şunu ispatlayın:
$$ E\big((X - c)^2\big) = \operatorname{Var}(X) + \big(E(X) - c\big)^2. $$
Hangi $c$ sayısı, $X$'in $c$'den uzaklığının karesinin ortalamasını en küçük yapar?
:::

::: exercise exr:rvr-two-indicators {level=3}
$A$ ve $B$ olaylar olsun ve $P(A) = p$, $P(B) = q$ olsun. Şunu ispatlayın:
$$ \operatorname{Var}(I_A + I_B) = p(1 - p) + q(1 - q) + 2\big(P(A \cap B) - pq\big). $$
Kuralı tek bir madenî para için kontrol edin: $A$ olayı “tura”, $B$ olayı “yazı” olsun.
:::

::: exercise exr:rvr-records {level=4}
$1, 2, \dots, n$ sayıları rastgele bir sırayla bir sıraya diziliyor. Bir sayı, sırada kendinden önceki bütün sayılardan büyükse rekordur. İlk sayı her zaman bir rekordur. Rekorların beklenen sayısının $1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{n}$ olduğunu ispatlayın. Kuralı $n = 3$ için 6 sıralamanın listesiyle kontrol edin.
:::

::: exercise exr:rvr-chebyshev {level=4}
(a) $X$ negatif değer almayan bir rastgele değişken olsun ve $a > 0$ olsun. $P(X \ge a) \le \frac{E(X)}{a}$ olduğunu ispatlayın.

(b) $X$'in standart sapması $\sigma > 0$ olsun ve $k > 0$ olsun. (a)'yı $\big(X - E(X)\big)^2$ rastgele değişkenine uygulayarak şunu ispatlayın:
$$ P\big(|X - E(X)| \ge k\sigma\big) \le \frac{1}{k^2}. $$

(c) İki zarın toplamı $S$ için (b)'nin iki tarafını $k = 2$ için karşılaştırın.
:::

## Konuşalım

1. “Rastgele değişken” adı neden tuhaf bir addır? Daha iyi bir ad bulun ve seçiminizi açıklayın.
2. Kendi kartını alan öğrencilerin beklenen sayısı her sınıf büyüklüğü için 1'dir. Tam olarak bir öğrencinin kendi kartını alma olasılığı $\frac{1}{2}$'den küçüktür. Bu iki ifade nasıl birlikte doğru olabilir?
3. İki yatırımın beklenen kazancı aynı, ama birinin standart sapması çok daha büyük. Gelecek yıl ihtiyacınız olan para için hangisini seçerdiniz? 40 yıl sonra ihtiyacınız olan para için hangisini?
4. Proje. 10 kartı 1'den 10'a kadar numaralayın. Kartları karıştırın, bir sıraya dizin ve kendi yerinde duran kartları sayın. Bunu 50 kez yapın ya da işi sınıfta paylaşın. 50 sayımınızın ortalamasını ve standart sapmasını bulun ve bunları @ex:rvr-own-cards örneğindeki ve @exr:rvr-own-var alıştırmasındaki 1 ve 1 değerleriyle karşılaştırın.
