---
title: "Örneklem ortalamasının yayılımı"
source: content/S22-statistics/08-sampling-distributions/04-sdi-mean.md
source_hash: "4b0767fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Örneklem oranı, sıfırların ve birlerin ortalamasıdır. Birçok soru başka sayılarla ilgilidir: boy, kütle, süre, not. Bunlar için örneklem ortalaması $\bar{x}$ kullanılır. Bu kısımda, Kısım 3'tekiyle aynı yöntemle, örnekleme dağılımının merkezini ve yayılımını buluruz.

## Evrenden tek çekiliş

Bir evrenin $N$ üyesi olsun ve değerleri $v_1, v_2, \ldots, v_N$ olsun. Bölüm 3'te olduğu gibi ortalaması $\mu = \frac{v_1 + \cdots + v_N}{N}$ ve standart sapması $\sigma$, $\frac{(v_1 - \mu)^2 + \cdots + (v_N - \mu)^2}{N}$ sayısının karekökü olur.

::: proposition prop:sdi-one-draw (Tek çekiliş)
$X$, evrenden rastgele çekilen bir üyenin değeri olsun ve her üyenin çekilme olasılığı $\frac{1}{N}$ olsun. O zaman $E(X) = \mu$ ve $\operatorname{Var}(X) = \sigma^2$ olur.
:::

::: proof
$X$, “$k$. üye çekilir” çıktısında $v_k$ değerini alır ve bu çıktının olasılığı $\frac1N$'dir. Bu yüzden $E(X) = \frac{v_1}{N} + \cdots + \frac{v_N}{N} = \mu$ olur. Aynı biçimde $\operatorname{Var}(X) = E\big((X - \mu)^2\big) = \frac{(v_1 - \mu)^2}{N} + \cdots + \frac{(v_N - \mu)^2}{N} = \sigma^2$ olur.
:::

Demek ki Bölüm 3'teki evren ortalaması ve standart sapması, rastgele tek bir çekilişin beklenen değeri ve standart sapmasıdır. Burada $N$ bölenini kullanırız, çünkü evrenin tamamını biliyoruz.

## $n$ çekilişlik bir örneklem

::: theorem thm:sdi-mean (Örneklem ortalamasının merkezi ve yayılımı)
$\bar{x}$, ortalaması $\mu$ ve standart sapması $\sigma$ olan bir evrenden yerine koyarak çekilen $n$ büyüklüğünde rastgele bir örneklemin ortalaması olsun. O zaman şunlar doğrudur:
$$ E(\bar{x}) = \mu \quad \text{ve} \quad \operatorname{SE}(\bar{x}) = \frac{\sigma}{\sqrt{n}} . $$
:::

::: proof
$X_i$, $i$. çekilişin değeri olsun. Çekilişler bağımsızdır, bu yüzden $X_1, \ldots, X_n$ bağımsızdır ve @prop:sdi-one-draw gereğince her birinde $E(X_i) = \mu$ ve $\operatorname{Var}(X_i) = \sigma^2$ olur. Bu durumda $\bar{x} = \frac{1}{n}(X_1 + \cdots + X_n)$ olur. Beklenen değerin doğrusallığından $E(\bar{x}) = \frac{n\mu}{n} = \mu$ bulunur. @thm:sdi-variance-sum ve $\operatorname{Var}(cX) = c^2\operatorname{Var}(X)$ eşitliği gereğince şu eşitlik geçerlidir:
$$ \operatorname{Var}(\bar{x}) = \frac{1}{n^2}(\sigma^2 + \cdots + \sigma^2) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
Standart hata bunun karekökü olan $\frac{\sigma}{\sqrt{n}}$'dir.
:::

Değerleri 0 ve 1 olan, birlerin oranı $p$ olan bir evren için $\mu = p$ ve $\sigma^2 = p(1 - p)^2 + (1 - p)p^2 = p(1 - p)$ olur. Yani @thm:sdi-proportion, @thm:sdi-mean teoreminin sıfırlar ve birler için özel hâlidir. Karekök kuralı ortalamalar için de geçerlidir: örneklem dört katına çıkınca standart hata yarıya iner.

::: example ex:sdi-die (25 atışın ortalaması)
Hilesiz bir zarın bir atışı, $1, 2, 3, 4, 5, 6$ evreninden tek bir çekiliştir. Burada $\mu = 3.5$ ve $\sigma^2 = \frac{(2.5^2 + 1.5^2 + 0.5^2) \cdot 2}{6} = \frac{35}{12} \approx 2.917$ olur, yani $\sigma \approx 1.708$. 25 atışın ortalamasının beklenen değeri 3.5 ve $\operatorname{SE}(\bar{x}) = \frac{1.708}{5} \approx 0.342$ olur. Yani tek bir atış sık sık 1 ya da 6 gelse de, 25 atışın ortalaması genellikle yaklaşık 3.2 ile 3.8 arasındadır.
:::

@fig:sdi-dice, bütün toplamların olasılıklarını toplayarak bulunan tam dağılımları gösteriyor. $n = 2$ için eş olasılıklı 36 çift vardır ve $\frac{7}{2}$ ortalaması bunların 6 tanesinden gelir. Tek atışın düz dağılımı, iki atış için bir üçgene, beş atış için neredeyse bir çana dönüşür. Yayılım $\frac{1.708}{\sqrt{n}}$ gibi küçülür.

::: figure fig:sdi-dice {fig=s22-sdi-dice width=1}
Hilesiz bir zarın $n$ atışının ortalamasının tam örnekleme dağılımı: (a) $n = 1$, (b) $n = 2$, (c) $n = 5$. Üçünün de merkezi 3.5'tir. Standart sapmalar yaklaşık 1.71, 1.21 ve 0.76'dır.
:::

## $\sigma$'yı bilmediğimizde

$\frac{\sigma}{\sqrt{n}}$ formülü, bir parametre olan evren standart sapmasını gerektirir. Uygulamada onun yerine örneklem standart sapması $s$'yi koyar ve $\frac{s}{\sqrt{n}}$ kullanırız. Büyük örneklemlerde $s$, $\sigma$'ya yakındır. Küçük örneklemler için düzeltmeyi Bölüm 9 gösterir.

::: example ex:sdi-heights-se (Yine boylar)
@ex:sdi-heights örneğinde 40 öğrencilik bir örneklemde $\bar{x} = 163.2$ cm ve $s = 8.1$ cm bulunmuştu. $\bar{x}$ değerinin standart hatası yaklaşık $\frac{8.1}{\sqrt{40}} \approx 1.28$ cm'dir. Yani örneklemlerin çoğunda örneklem ortalaması, 1200 öğrencinin ortalama boyundan en fazla birkaç santimetre farklıdır, tek tek öğrenciler ise ondan yaklaşık 8 cm farklıdır.
:::

## Yerine koymadan çekmek

Gerçek anketler aynı kişiye iki kez sormaz. O zaman çekilişler tam olarak bağımsız değildir. 2000 öğrencili ve 800 yürüyerek gelen öğrencisi olan bir okulda, çekilen ilk öğrencinin yürüyerek gelen biri olma olasılığı $\frac{800}{2000} = 0.4$'tür. İlki yürüyerek geliyorsa ikincinin de yürüyerek gelme olasılığı $\frac{799}{1999} \approx 0.3997$'dir, yani neredeyse aynıdır. Örneklem evrenin küçük bir parçasıysa çekilişler hemen hemen bağımsızdır ve bu bölümün formülleri gerçeğe yakındır. Yerine koymadan çekince gerçek standart hata biraz daha küçüktür, çünkü hiçbir üye iki kez çıkamaz.

::: pitfall
$\sigma$ ile $\frac{\sigma}{\sqrt{n}}$ değerlerini karıştırmayın. $\sigma$ standart sapması, evrenin tek tek üyelerinin birbirinden ne kadar farklı olduğunu anlatır. $\frac{\sigma}{\sqrt{n}}$ standart hatası ise örneklem ortalamalarının birbirinden ne kadar farklı olduğunu anlatır. Daha büyük bir örneklem standart hatayı küçültür ama $\sigma$'yı değiştirmez.
:::

::: check chk:sdi-mean
1. Bir çiftlikteki elmaların kütleleri için $\mu = 150$ g ve $\sigma = 20$ g olsun. Rastgele çekilen 16 elmanın ortalama kütlesinin beklenen değerini ve standart hatasını bulun.
2. Standart hatanın 2 g olması için 1. sorudaki örneklem ne büyüklükte olmalıdır?
3. Bir evren $0, 0, 1, 1$ olsun ve üyelerin değerleri 0 ve 1 olsun. $\mu$ ve $\sigma$ değerlerini ve yerine koyarak çekilen 2 çekilişin ortalamasının standart hatasını bulun.
:::
