---
title: "Grafikleri birbirinden ayıran özellikler"
source: content/S24-precalculus/01-twelve-functions/05-twf-features.md
source_hash: "a166899a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, kitap boyunca kullandığımız grafik özelliklerini bir araya toplar. Bunlar tanım kümesi ve görüntü kümesi, sıfırlar, simetri, fonksiyonun nerede arttığı, iki doğru arasında kalıp kalmadığı ve çok uzaklarda ne yaptığıdır. Sonra on iki temel fonksiyonun hepsinin özelliklerini sıralar ve bunları @fig:twf-opening içindeki grafikleri adlandırmak için kullanır.

## Sınırlı fonksiyonlar

$\sin x$ fonksiyonunun değerleri $y = -1$ ve $y = 1$ doğruları arasındaki bandın dışına hiç çıkmaz. $x^2$ fonksiyonunun değerleri ise ne kadar geniş olursa olsun her bandın dışına çıkar.

::: definition def:twf-bounded (Sınırlı fonksiyon)
$f(x) \le M$ eşitsizliğini tanım kümesindeki her $x$ için sağlayan bir $M$ sayısı varsa $f$ fonksiyonu üstten sınırlıdır. $f(x) \ge m$ eşitsizliğini tanım kümesindeki her $x$ için sağlayan bir $m$ sayısı varsa $f$ fonksiyonu alttan sınırlıdır. Üstten ve alttan sınırlı olan, yani $|f(x)| \le M$ eşitsizliğini tanım kümesindeki her $x$ için sağlayan bir $M$ sayısı bulunan fonksiyona **sınırlı fonksiyon** denir.
:::

Sınırlı bir fonksiyonun grafiği, $y = -M$ ve $y = M$ doğruları arasındaki yatay bir bandın içinde kalır. @fig:twf-bounded iki sınırlı fonksiyonu ve sınırlı olmayan bir fonksiyonu gösteriyor.

::: figure fig:twf-bounded {fig=s24-twf-bounded width=0.95}
Sinüs $-1 \le y \le 1$ bandında kalır, lojistik fonksiyon da $0 < y < 1$ bandında kalır. $y = x^2$ parabolü $-3 \le y \le 3$ bandının dışına çıkar, başka her bandın da dışına çıkar.
:::

::: example ex:twf-bounded-three (Üç sınırlı fonksiyon)
@sec:twf-waves kısmına göre her $x$ için $|\sin x| \le 1$ ve $|\cos x| \le 1$ olur. @sec:twf-exp-log kısmına göre her $x$ için $0 < L(x) < 1$ olur. Demek ki $\sin x$, $\cos x$ ve lojistik fonksiyon sınırlıdır ve üçünde de $M = 1$ alınabilir.
:::

Bir fonksiyonun sınırlı olmadığını ispatlamak için hiçbir $M$ sayısının işe yaramadığını gösteririz: her $M$ için $|f(x)| > M$ olan bir $x$ buluruz.

::: proposition prop:twf-square-unbounded (Kare fonksiyonu sınırlı değildir)
$x^2$ fonksiyonu alttan sınırlıdır ama üstten sınırlı değildir.
:::

::: proof
Her $x$ için $x^2 \ge 0$ olduğundan $m = 0$ sayısı, $x^2$ fonksiyonunun alttan sınırlı olduğunu gösterir. $M$ herhangi bir sayı olsun ve $x = |M| + 1$ alalım. O zaman $x \ge 1$ olur, dolayısıyla $x^2 \ge x = |M| + 1 > M$ bulunur. Demek ki hiçbir $M$ sayısı, $x^2$ fonksiyonunun bütün değerlerinden büyük değildir.
:::

Aynı türden bir ispat, $x$, $x^3$, $\sqrt{x}$, $e^x$, $\ln x$, $|x|$ ve $\lfloor x \rfloor$ fonksiyonlarının üstten sınırlı olmadığını, $\frac{1}{x}$ fonksiyonunun ise ne üstten ne de alttan sınırlı olduğunu gösterir (@exr:twf-unbounded). On iki temel fonksiyondan yalnızca üçü sınırlıdır: $\sin x$, $\cos x$ ve lojistik fonksiyon.

::: pitfall pit:twf-growing-bounded (Artmak, sınırsız olmakla aynı şey değildir)
Bir fonksiyon bütün sayı doğrusunda artabilir ve yine de sınırlı olabilir. Lojistik fonksiyon her adımda büyür ve 1'i hiç geçmez. Bir fonksiyon sınırsız olup yavaş da büyüyebilir: $\ln x$ o kadar yavaş büyür ki $\ln x = 20$ için $x = e^{20} \approx 485$ milyon gerekir, ama sonunda her sınırı aşar. Bir fonksiyonun sınırlı olup olmadığına karar vermek için yöne değil, bir banda bakın.
:::

## Uç davranış

S17'de bir polinomun [[end-behaviour|uç davranışı]], grafiğinin her uçta yukarı mı aşağı mı gittiğini söylüyordu. On iki temel fonksiyonda daha çok olasılık vardır. Sağda, $x$ sınırsız büyürken on iki grafiğin her biri dört şeyden birini yapar. Bunlar @fig:twf-ends içinde gösterilmiştir.

1. Sınırsız büyüyebilir; $x$, $x^2$, $x^3$, $\sqrt{x}$, $e^x$, $\ln x$, $|x|$ ve $\lfloor x \rfloor$ böyledir.
2. $c \neq 0$ olmak üzere bir $y = c$ yatay doğrusuna yaklaşabilir; lojistik fonksiyon $y = 1$ doğrusuna böyle yaklaşır.
3. $x$ eksenine yaklaşabilir; $\frac{1}{x}$ böyledir.
4. Salınabilir ve hiçbir doğruya yaklaşmayabilir; $\sin x$ ve $\cos x$ böyledir.

Birinci durum için $x \to \infty$ iken $f(x) \to \infty$ yazarız. İkinci ve üçüncü durum için $x \to \infty$ iken $f(x) \to c$ yazarız. Bölüm 8 bu sözleri diziler için daha belirgin kılar, N1 Analiz ise onları kesin hâle getirir.

::: figure fig:twf-ends {fig=s24-twf-ends width=1.0}
Bir grafiğin sağda bitmesinin dört yolu: sınırsız büyümek, yatay bir doğruya yaklaşmak, $x$ eksenine yaklaşmak ya da salınmak.
:::

Solda, $x$ negatif sayılara doğru çok uzaklaşırken aynı dört durum görülür. Orada $x$, $x^3$ ve $\lfloor x \rfloor$ sınırsız azalır, $x^2$ ve $|x|$ sınırsız büyür, $e^x$ ve lojistik fonksiyon 0'a yaklaşır, $\frac{1}{x}$ 0'a aşağıdan yaklaşır ve dalgalar salınmayı sürdürür. $\sqrt{x}$ ve $\ln x$ fonksiyonlarının sol ucu yoktur, çünkü negatif $x$ için tanımlı değildirler. $\ln x$ için ilginç yer tanım kümesinin kenarıdır: $x$ sağdan 0'a yaklaşırken $\ln x$ sınırsız azalır.

## Özellikler tablosu

Tablo, on iki temel fonksiyonun hepsinin özelliklerini sıralar. “$x \to \infty$ iken” sütunu sağdaki uç davranışı verir.

| $f(x)$ | tanım kümesi | görüntü kümesi | sıfırlar | simetri | sınırlı | $x \to \infty$ iken |
| --- | --- | --- | --- | --- | --- | --- |
| $x$ | tüm $x$ | tüm $y$ | 0 | tek | hayır | $\to \infty$ |
| $x^2$ | tüm $x$ | $y \ge 0$ | 0 | çift | hayır | $\to \infty$ |
| $x^3$ | tüm $x$ | tüm $y$ | 0 | tek | hayır | $\to \infty$ |
| $\frac{1}{x}$ | $x \neq 0$ | $y \neq 0$ | yok | tek | hayır | $\to 0$ |
| $\sqrt{x}$ | $x \ge 0$ | $y \ge 0$ | 0 | hiçbiri | hayır | $\to \infty$ |
| $e^x$ | tüm $x$ | $y > 0$ | yok | hiçbiri | hayır | $\to \infty$ |
| $\ln x$ | $x > 0$ | tüm $y$ | 1 | hiçbiri | hayır | $\to \infty$ |
| $\sin x$ | tüm $x$ | $-1 \le y \le 1$ | $k\pi$ | tek | evet | salınır |
| $\cos x$ | tüm $x$ | $-1 \le y \le 1$ | $\frac{\pi}{2} + k\pi$ | çift | evet | salınır |
| $\lvert x \rvert$ | tüm $x$ | $y \ge 0$ | 0 | çift | hayır | $\to \infty$ |
| $\lfloor x \rfloor$ | tüm $x$ | tam sayılar | $0 \le x < 1$ | hiçbiri | hayır | $\to \infty$ |
| $L(x)$ | tüm $x$ | $0 < y < 1$ | yok | hiçbiri | evet | $\to 1$ |

Simetri sütununu okuyun. Tek fonksiyonlar $x$, $x^3$, $\frac{1}{x}$ ve $\sin x$ fonksiyonlarıdır. Çift fonksiyonlar $x^2$, $\cos x$ ve $|x|$ fonksiyonlarıdır. Diğer beşi ne tektir ne çifttir, ama lojistik fonksiyonda @prop:twf-logistic önermesindeki yarım dönüş simetrisi vardır.

Fonksiyonlardan altısı bütün tanım kümesinde artar: $x$, $x^3$, $\sqrt{x}$, $e^x$, $\ln x$ ve $L(x)$. $x^2$ ve $|x|$ fonksiyonları $x \le 0$ için azalır, $x \ge 0$ için artar. $\frac{1}{x}$ fonksiyonu iki kolunun her birinde azalır. Tam değer fonksiyonu hiçbir yerde azalmaz. Dalgalar sonsuza kadar inip çıkar.

## Bir grafiği adlandırmak

Bir grafiği adlandırmak için on ikiden yalnızca birinde bulunan özellikleri arayın. Bazı sorular işi çabuk görür:

1. Grafik $y$ ekseninin yalnızca bir yanında mı tanımlı? O zaman $\sqrt{x}$ ya da $\ln x$ fonksiyonudur ve $\ln x$ negatif değerler alır.
2. Grafik sıçrıyor mu ya da iki kolu var mı? O zaman $\lfloor x \rfloor$ ya da $\frac{1}{x}$ fonksiyonudur.
3. Salınıyor mu? O zaman $\sin x$ ya da $\cos x$ fonksiyonudur ve 0'daki değer hangisi olduğunu söyler.
4. Bir bandın içinde kalıp artıyor mu? O zaman lojistik fonksiyondur.
5. Geri kalanlar için simetriyi, köşeyi ve orijin yakınındaki biçimi kullanın.

::: example ex:twf-opening (Açılıştaki on iki grafik)
@fig:twf-opening içinde (a) ve (k) grafikleri salınır. (a) grafiği orijinden geçer, bu yüzden $\sin x$ fonksiyonudur. (k) grafiğinin tepesi $y$ ekseni üzerindedir, bu yüzden $\cos x$ fonksiyonudur. (c) ve (j) grafikleri yalnızca $y$ ekseninin sağındadır. (c) grafiği negatif değerler alır ve $x$ eksenini orijinden uzakta keser, bu yüzden $\ln x$ fonksiyonudur. (j) grafiği $\sqrt{x}$ fonksiyonudur. (h) grafiği sıçrar, bu yüzden $\lfloor x \rfloor$ fonksiyonudur. (e) grafiğinin iki kolu vardır, bu yüzden $\frac{1}{x}$ fonksiyonudur. (f) grafiği artar ve 0 ile 1 arasında kalır: lojistik fonksiyondur. (i) grafiği artar, $x$ ekseninin üstünde kalır ve $y$ eksenini 1'de keser: $e^x$ fonksiyonudur. (d) grafiğinin bir köşesi vardır, bu yüzden $|x|$ fonksiyonudur. Son üç grafikten (g) çift fonksiyonun grafiğidir, bu yüzden $x^2$ fonksiyonudur. (b) ve (l) grafikleri tek fonksiyonların grafikleridir. (b) grafiği orijinde yataydır, bu yüzden $x^3$ fonksiyonudur. (l) grafiği $y = x$ doğrusudur.
:::

::: check chk:twf-features
1. On iki temel fonksiyondan hangileri alttan sınırlıdır ama üstten sınırlı değildir?
2. On iki temel fonksiyondan hangileri her gerçek değeri alır?
3. Şu özellikleri olan temel fonksiyonu adlandırın: tanım kümesi tüm $x$ sayılarıdır, çifttir, sınırlı değildir ve grafiğinin bir köşesi vardır.
4. $\frac{1}{1 + x^2}$ fonksiyonu sınırlı mıdır? Grafiğini içeren bir band verin.
:::
