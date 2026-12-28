---
title: "Logaritma almak"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/02-xeq-take-logs.md
source_hash: "147369e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üstel denklemlerin çoğunda iki tarafı aynı tabanla yazamayız. $3 \cdot 2^x = 50$ denkleminde $\frac{50}{3}$ sayısı, yazabileceğimiz bir 2 kuvveti değildir. Bölüm 7, gereken üsse bir ad verdi, Bölüm 8 de onu hesaplamak için kuralları verdi. Bu kısımda bunları $a \cdot b^x = c$ biçimindeki her denklemi çözmek için kullanacağız.

## Bölüm 7 ve 8'den araçlar

Üç bilgiyi hatırlayalım. $b > 0$ ve $b \ne 1$ olsun.

1. $y > 0$ için $\log_b y$ [[logarithm|logaritması]], $b^x = y$ eşitliğini sağlayan tek $x$ sayısıdır (@def:logd-log). Yani $b^{\log_b y} = y$ ve $\log_b \left(b^x\right) = x$ olur. $y \le 0$ için logaritma tanımlı değildir (@prop:logd-cancel ve @thm:logd-exists).
2. [[laws-of-logarithms|Logaritmanın özellikleri]] (@thm:logl-product, @thm:logl-quotient ve @thm:logl-power): $y, z > 0$ ve her gerçek $t$ için $\log_b (yz) = \log_b y + \log_b z$, $\log_b \frac{y}{z} = \log_b y - \log_b z$ ve $\log_b \left(y^t\right) = t \log_b y$.
3. [[change-of-base|Taban değiştirme]] (@thm:logl-change): $\log_b y = \frac{\log y}{\log b} = \frac{\ln y}{\ln b}$. Burada $\log$, 10 tabanındaki [[common-logarithm|onluk logaritma]], $\ln$ ise $e$ tabanındaki [[natural-log|doğal logaritmadır]].

Birinci bilgi, üstel bir denklemi bir cevaba dönüştürür. Üçüncü bilgi, cevabı yalnızca $\log$ ve $\ln$ tuşları olan bir hesap makinesinde ondalık sayıya dönüştürür.

## Ana teorem

::: theorem thm:xeq-solve ($a \cdot b^x = c$ denklemini çözmek)
$a \ne 0$ ve $c$ birer sayı olsun, $b > 0$ ve $b \ne 1$ olsun. $\frac{c}{a} > 0$ ise $a \cdot b^x = c$ denkleminin tek bir çözümü vardır:
$$ x = \log_b \frac{c}{a} = \frac{\log \frac{c}{a}}{\log b}. $$
$\frac{c}{a} \le 0$ ise denklemin çözümü yoktur.
:::

::: proof
İki tarafı $a$'ya bölün ($a \ne 0$). Bu, $b^x = \frac{c}{a}$ denk denklemini verir. @thm:expf-range gereğince $b^x$ ifadesinin her değeri pozitiftir ve her pozitif sayı, $b^x$ ifadesinin değeri olarak yalnız bir kez ortaya çıkar. Bu yüzden $\frac{c}{a} \le 0$ ise çözüm yoktur. $\frac{c}{a} > 0$ ise tek bir çözüm vardır ve logaritmanın tanımına göre bu çözüm $\log_b \frac{c}{a}$ sayısıdır. Taban değiştirme ikinci biçimi verir.
:::

@fig:xeq-undo teoremi bir makine ve onun tersi olarak gösteriyor. $x$ değerinden $a \cdot b^x$ ifadesini hesaplamak için $b$ sayısının $x$. kuvvetini alır, sonra $a$ ile çarparız. Çözmek için ters işlemleri ters sırayla yaparız: önce $a$'ya böler, sonra $b$ tabanında logaritma alırız.

::: figure fig:xeq-undo {fig=s18-xeq-undo width=0.9}
Üst satır, $x$ değerinden $y = a \cdot b^x$ değerini hesaplar. Alt satırda iki adımın ters işlemleri ters sırayla yapılır ve $x = \log_b \frac{y}{a}$ bulunur.
:::

::: example ex:xeq-bacteria
Açılıştaki soru olan $3 \cdot 2^x = 50$ denklemini çözün.

3'e bölün: $2^x = \frac{50}{3}$. Teorem şunu verir:
$$ x = \log_2 \frac{50}{3} = \frac{\log \frac{50}{3}}{\log 2} \approx \frac{1.2218}{0.30103} \approx 4.059. $$
Kültür yaklaşık 4.06 saat sonra 50 bin hücreye ulaşır. Bu, @fig:xeq-opening ile uyumludur: $3 \cdot 2^4 = 48$, 50'den biraz azdır.
:::

Önce tam cevabı, sonra ondalık yaklaşımı yazarız. Tam cevap olan $\log_2 \frac{50}{3}$ çözümün kendisidir. $4.059$ ise bu sayının yaklaşık ondalık gösterimidir; hem kontrol için hem de gerçek hayattaki soru için yararlıdır.

::: example ex:xeq-savings
Yıllık $\%8$ bileşik faizle bankaya yatırılan 5000 lira, $t$ yıl sonra $5000 \cdot 1.08^t$ lira olur. Bu para ne zaman 20 000 lira olur?

$5000 \cdot 1.08^t = 20\,000$ denklemi $1.08^t = 4$ verir, buradan
$$ t = \log_{1.08} 4 = \frac{\log 4}{\log 1.08} \approx \frac{0.60206}{0.033424} \approx 18.01. $$
@fig:xeq-savings içindeki resimde görüldüğü gibi yatırılan para yaklaşık 18 yılda dört katına çıkar. Aynı cevap yatırılan her miktar için geçerlidir, çünkü bu miktar ilk adımda sadeleşir.
:::

::: figure fig:xeq-savings {fig=s18-xeq-savings width=0.65}
Yatırılan para, bin lira cinsinden: $5 \cdot 1.08^t$, $t = \log_{1.08} 4 \approx 18.01$ yıl sonra 20 değerindeki doğruya ulaşır.
:::

Taban $e$ olduğunda doğal logaritma en kısa araçtır.

::: example ex:xeq-natural
$t$ yıl cinsinden olmak üzere, bir nüfus $P(t) = 800 \cdot e^{0.05t}$ kuralına göre büyüyor. Nüfus ne zaman 2000 olur?

$800 \cdot e^{0.05t} = 2000$ denkleminden $e^{0.05t} = 2.5$ bulunur, buradan $0.05t = \ln 2.5$ ve $t = 20 \ln 2.5 \approx 18.33$ yıl elde edilir.
:::

## İki tarafın logaritmasını almak

Teorem tek bir kuvvet ister. Tabanları farklı iki kuvvet olduğunda iki tarafın logaritmasını alırız. $\log$ yalnızca pozitif sayılar için tanımlı olduğundan, bunu yalnızca iki taraf da pozitifken yaparız. $y = z$ ise $\log y = \log z$ olur. $\log y = \log z$ ise $y = 10^{\log y} = 10^{\log z} = z$ olur. Bu yüzden bu adım denk bir denklem verir.

::: example ex:xeq-two-bases
$2^x = 3^{x - 1}$ denklemini çözün.

İki taraf da pozitiftir. Onluk logaritmayı alın ve üçüncü özelliği kullanın:
$$ x \log 2 = (x - 1) \log 3. $$
Bu, $x$ için birinci dereceden bir denklemdir. $x$ içeren terimleri toplayın: $x \left(\log 3 - \log 2\right) = \log 3$, buradan
$$ x = \frac{\log 3}{\log 3 - \log 2} = \frac{\log 3}{\log 1.5} \approx \frac{0.47712}{0.17609} \approx 2.710. $$
@fig:xeq-two-bases kesişme noktasını gösteriyor.
:::

::: figure fig:xeq-two-bases {fig=s18-xeq-two-bases width=0.65}
$y = 2^x$ ve $y = 3^{x - 1}$ eğrileri, ikisinin de yaklaşık 6.54 olduğu $x \approx 2.710$ noktasında bir kez kesişir. Bu noktanın sağında $3^{x - 1}$ daha hızlı büyür.
:::

::: example ex:xeq-ratio
$2 \cdot 3^x = 5 \cdot 2^x$ denklemini çözün.

İki tarafı pozitif olan $2 \cdot 2^x$ sayısına bölün: $\frac{3^x}{2^x} = \left(\frac{3}{2}\right)^x = \frac{5}{2}$. Şimdi teorem tek bir kuvvete uygulanır:
$$ x = \log_{1.5} 2.5 = \frac{\log 2.5}{\log 1.5} \approx 2.260. $$
:::

@ex:xeq-ratio örneğindeki yöntem çoğu zaman daha kısadır: $x$ içeren bütün kuvvetleri tek bir kuvvet olarak bir tarafta toplayın, sonra @thm:xeq-solve teoremini kullanın.

::: pitfall pit:xeq-multiply-bases ($a$ ile $b$'yi birleştirmek)
Mai, $3 \cdot 2^x = 50$ denklemini çözerken $6^x = 50$ yazıyor. Ama $3 \cdot 2^x$ ifadesi $6^x$ değildir. Üs yalnızca 2'ye aittir. $x = 2$ için $3 \cdot 2^2 = 12$ ama $6^2 = 36$'dır. Önce $a$'ya, yani 3'e bölün.
:::

::: pitfall pit:xeq-log-of-sum (Bir toplamın logaritması)
$2^x + 2^x = 12$ denkleminden $x \log 2 + x \log 2 = \log 12$ elde edilmez, çünkü $\log (y + z) = \log y + \log z$ eşitliği genel olarak doğru değildir. Önce toplayın: $2 \cdot 2^x = 12$, buradan $2^x = 6$ ve $x = \log_2 6 \approx 2.585$ bulunur.
:::

::: check chk:xeq-take-logs
1. $4 \cdot 3^x = 100$ denklemini çözün. Tam cevabı ve ondalık bir yaklaşımı verin.
2. $7 \cdot 0.9^x = -14$ denklemini çözün.
3. $5^x = 2^{x + 3}$ denklemini çözün.
4. Bir çay $T(t) = 20 + 70 e^{-0.04t}$ ile soğuyor, $t$ dakika cinsinden. Çay ne zaman 50 santigrat dereceye iner?
:::
