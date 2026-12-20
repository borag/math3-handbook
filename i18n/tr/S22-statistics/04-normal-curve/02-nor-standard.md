---
title: "Standart normal eğri"
source: content/S22-statistics/04-normal-curve/02-nor-standard.md
source_hash: "dd432ee7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:nor-opening içindeki çan, 50 noktasının üzerinde durur ve genişliği, 5 olan standart sapmaya bağlıdır. Bu kısımda en basit çanı ele alıyoruz: 0 noktasının üzerinde duran ve genişliği 1 olan çanı. Bütün öteki çanlar @sec:nor-any kısmında bu çandan elde edilir.

## Formül

::: definition def:nor-standard (Standart normal eğri)
Şu fonksiyonun grafiğine **standart normal eğri** denir:
$$ \varphi(z) = \frac{1}{\sqrt{2\pi}} \, e^{-z^2/2} $$ {#eq:nor-phi}
Burada $z$ bütün gerçek sayıları alır. $\varphi$ harfi Yunan alfabesindeki fi harfidir.
:::

Değişken $x$ değil $z$'dir, çünkü Bölüm 5'te bu eğrinin değişkeni bir z puanıdır. $\varphi(z)$ değerini hesaplamak için $z$'nin karesini alın, yarıya bölün, bu sayının negatifinin [[natural-exponential|doğal üstel fonksiyon]] değerini alın ve $\sqrt{2\pi} \approx 2.5066$ ile bölün. Örneğin,
$$ \varphi(1) = \frac{e^{-1/2}}{\sqrt{2\pi}} \approx \frac{0.6065}{2.5066} \approx 0.2420 . $$

::: remark rem:nor-area-one
Bu eğri hakkındaki iki olgu, analiz bilgisini ve P1'deki olasılığı gerektirir. Bu kitap onları ispatsız kullanır. Birincisi, eğrinin altındaki toplam alan tam olarak 1'dir, yani bu bir yoğunluk eğrisidir. İkincisi, @fig:nor-opening içindeki sütunların ve başka birçok binom dağılımının sütunlarının izlediği eğri budur. Formüldeki $\sqrt{2\pi}$ sayısı alanı 1 yapmak için oradadır. Birinci olguyu dikdörtgenlerle kontrol edebilirsiniz: $[-4, 4]$ üzerindeki genişliği 0.1 olan 80 dikdörtgenin her birinin yüksekliği eğrinin orta noktasındaki yüksekliği olursa, toplam alan 0.99994 çıkar.
:::

## Biçim

| $z$ | 0 | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 | 4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\varphi(z)$ | 0.3989 | 0.3521 | 0.2420 | 0.1295 | 0.0540 | 0.0175 | 0.0044 | 0.0001 |

Tablo, eğrinin hızla düştüğünü gösterir. $z = 3$ noktasında yüksekliği, 0 noktasındaki yüksekliğinin yaklaşık %1'idir. @fig:nor-standard eğriyi $-4$ ile 4 arasında gösteriyor. Şimdi resmin gösterdiği biçimi ispatlıyoruz.

::: figure fig:nor-standard {fig=s22-nor-standard width=0.95}
Standart normal eğri. Tepe noktası $z = 0$ noktasındadır ve yüksekliği 0.399'dur. İki yanda da aynı biçimde düşer ve $z = \pm 3$ noktasının ötesinde neredeyse eksenin üzerindedir. Noktalar, $z = \pm 1$ ve $z = \pm 2$ noktalarındaki yükseklikleri gösterir.
:::

::: theorem thm:nor-shape (Standart normal eğrinin biçimi)
1. Her $z$ için $\varphi(z) > 0$.
2. Her $z$ için $\varphi(-z) = \varphi(z)$: eğri $y$ eksenine göre simetriktir.
3. $\varphi$, $z \ge 0$ için azalır: $0 \le a < b$ ise $\varphi(a) > \varphi(b)$. $z \le 0$ için artar.
4. $\varphi$'nin en büyük değeri $\varphi(0) = \frac{1}{\sqrt{2\pi}} \approx 0.3989$'dur ve her $z \ne 0$ için $\varphi(z) < \varphi(0)$ olur.
:::

::: proof
$2 < e < 3$ olduğundan $e$ sayısı 1'den büyüktür. Bu yüzden @thm:expf-shape, $b = e$ tabanı için geçerlidir: $x \mapsto e^x$ fonksiyonu yalnızca pozitif değerler alır ve artandır.

1. $e^{-z^2/2} > 0$ ve $\sqrt{2\pi} > 0$ olduğundan bölümleri pozitiftir.

2. $(-z)^2 = z^2$ olduğundan $-\frac{(-z)^2}{2}$ ve $-\frac{z^2}{2}$ üsleri eşittir, değerler de eşittir.

3. $0 \le a < b$ olsun. $a < b$ eşitsizliğini $a \ge 0$ ile ve $b > 0$ ile çarpın: $a^2 \le ab < b^2$. Buradan $-\frac{a^2}{2} > -\frac{b^2}{2}$ bulunur. $e^x$ artan olduğundan $e^{-a^2/2} > e^{-b^2/2}$ olur ve $\sqrt{2\pi} > 0$ ile bölmek sıralamayı korur. Şimdi $a < b \le 0$ olsun. O zaman $0 \le -b < -a$ olur, yani az önce ispatladığımıza göre $\varphi(-b) > \varphi(-a)$. 2. maddeye göre bu, $\varphi(b) > \varphi(a)$ demektir, yani $\varphi$, $z \le 0$ için artar.

4. $z \ne 0$ olsun. $z > 0$ ise 3. madde, $a = 0$ ve $b = z$ alınınca, $\varphi(0) > \varphi(z)$ verir. $z < 0$ ise 2. madde ve $-z > 0$ durumu gereğince $\varphi(z) = \varphi(-z) < \varphi(0)$ olur. Son olarak $e^0 = 1$ olduğundan $\varphi(0) = \frac{1}{\sqrt{2\pi}}$.
:::

@prop:nor-symmetric-median önermesine ve 2. maddeye göre standart normal eğrinin ortancası 0'dır. Her simetrik eğride olduğu gibi ortalaması da 0'dır (@rem:nor-mean).

Eğri, 1. madde gereğince eksene hiç değmez. Ama 0'dan uzakta eksene o kadar yakındır ki oradaki alan çok küçüktür. @sec:nor-areas kısmında alanın %0.3'ünden azının $[-3, 3]$ aralığının dışında kaldığını göreceğiz.

::: example ex:nor-compare (Eğrinin yüksekliklerini karşılaştırmak)
Hesap makinesi kullanmadan $\varphi(-1.5)$, $\varphi(0.4)$ ve $\varphi(1.2)$ değerlerini sıralayın. 2. maddeye göre $\varphi(-1.5) = \varphi(1.5)$. 3. maddeye göre $\varphi$, $z \ge 0$ için azalır ve $0.4 < 1.2 < 1.5$. Böylece $\varphi(0.4) > \varphi(1.2) > \varphi(-1.5)$ olur. Tablo ve hesap makinesi de aynı sonucu verir: $0.3683 > 0.1942 > 0.1295$.
:::

::: pitfall pit:nor-not-every-bell (Her çan normal değildir)
Birçok eğri çan biçimindedir. $y = \frac{1}{\pi(1 + z^2)}$ eğrisi simetriktir, 0 noktasında en yüksektir ve iki yanda düşer. Ama çok daha yavaş düşer: $z = 4$ noktasında yüksekliği 0.0187'dir, yani normal eğrinin orada sahip olduğu yüksekliğin yaklaşık 140 katıdır. Demek ki “çan biçimli” olmak yetmez. Normal eğri, @eq:nor-phi formülünün ötelenmiş ve uzatılmış hâlidir.
:::

::: check chk:nor-standard
1. $\varphi(2)$ değerini hesap makinesiyle, dört ondalık basamağa kadar hesaplayın.
2. Hesap makinesi kullanmadan söyleyin: $\varphi(-0.7)$ mi daha büyük, $\varphi(0.9)$ mu? Nedenini yazın.
3. $\varphi(z) = 0.5$ olan bir $z$ sayısı var mı? @thm:nor-shape teoreminin 4. maddesini kullanın.
:::
