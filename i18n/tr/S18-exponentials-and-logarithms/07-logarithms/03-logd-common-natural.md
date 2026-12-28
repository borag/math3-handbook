---
title: "Hesap makinesindeki iki logaritma"
source: content/S18-exponentials-and-logarithms/07-logarithms/03-logd-common-natural.md
source_hash: "8b94d984"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$b > 0$ ve $b \ne 1$ olan her taban bir logaritma verir. İki taban özeldir. 10 tabanı, sayıları onluk sistemde yazdığımız için kullanışlıdır; Bölüm 6'daki $e$ tabanı ise analizde (türev ve integralde) işleri kolaylaştırır. Hesap makinesinde her birinin kendi tuşu vardır.

## Onluk logaritma

::: definition def:logd-common (Onluk logaritma)
$y > 0$ sayısının 10 tabanına göre logaritmasına $y$'nin **onluk logaritma**sı denir. Bu logaritmaya bayağı logaritma da denir. Taban yazılmadan $\log y$ diye yazarız:
$$\log y = \log_{10} y.$$
:::

10'un tam sayı kuvvetlerinin onluk logaritmaları tam sayıdır: her $k$ tam sayısı için, @prop:logd-cancel gereğince, $\log 10^k = k$. Yani $\log 1000 = 3$, $\log 1 = 0$ ve $\log 0.01 = -2$. 10'un art arda gelen iki tam sayı kuvveti arasındaki bir sayının onluk logaritması, art arda gelen iki tam sayı arasındadır. Örneğin $10 < 50 < 100$ olduğundan $1 < \log 50 < 2$ olur. Hesap makinesi $\log 50 \approx 1.699$ verir.

@fig:logd-common içindeki resim onluk logaritmayı bir ölçek olarak gösterir. $1, 10, 100, 1000$ sayıları eşit uzaklıklarda durur. Aralarındaki sayılar, her adımın sağ ucuna doğru sıkışır.

::: figure fig:logd-common {fig=s18-logd-common width=1}
Onluk logaritma ölçeği. Her $y$ sayısı sol uçtan $\log y$ uzaklığında durur. $1, 10, 100, 1000$ kuvvetleri $0, 1, 2, 3$ noktalarındadır. $2, 3, \ldots, 9$ sayıları $\log 2 \approx 0.301$, $\log 3 \approx 0.477$ ve benzeri noktalarda, gitgide daha sık durur.
:::

$\log$ 2'nin 0.3'ten biraz büyük olduğu hesap makinesi olmadan da bulunabilir. $2^{10} = 1024$, $10^3 = 1000$'den biraz büyüktür. Bu yüzden $2^{10}$, $10^3$'e yakındır ve $2$, $10^{0.3}$'e yakındır. Aslında $10^3 < 2^{10}$ olduğundan $10^{0.3} < 2$ olur (@prop:logd-compare). Demek ki $\log 2$, $0.3$'ten biraz büyüktür.

## Basamak sayısı

Bilimsel gösterim (S15), pozitif bir sayıyı $1 \le a < 10$ ve tam sayı $k$ olmak üzere $a \cdot 10^k$ biçiminde yazar. Onluk logaritma $k$ üssünü okur, böylece bir doğal sayının basamaklarını sayar.

::: proposition prop:logd-digits (Basamak sayısı)
$n \ge 1$ bir doğal sayı olsun ve $k$, $k \le \log n < k + 1$ koşulunu sağlayan doğal sayı olsun. O zaman $n$ tam $k + 1$ basamaklıdır.
:::

::: proof
Bir $n$ doğal sayısı, $10^k \le n < 10^{k+1}$ olduğunda tam $k + 1$ basamaklıdır. $k + 1$ basamaklı en küçük sayı $10^k$'dır, yani 1 ve ardından $k$ tane sıfır. En büyüğü ise $10^{k+1} - 1$'dir. Bu yüzden $k \le \log n < k + 1$ koşulunun $10^k \le n < 10^{k+1}$ koşulunu gerektirdiğini gösterelim.

@prop:logd-cancel gereğince $n = 10^{\log n}$ olur. 10 tabanı için sıralama kuralı (@prop:rexp-order-real), $k \le \log n$ eşitsizliğini $10^k \le 10^{\log n} = n$ eşitsizliğine, $\log n < k + 1$ eşitsizliğini de $n < 10^{k+1}$ eşitsizliğine çevirir.
:::

Sözle ifade edersek: $n$'nin basamak sayısı, $\log n$'nin tam kısmının 1 fazlasıdır. Örneğin $\log 365 \approx 2.56$ ve 365 sayısı 3 basamaklıdır. @fig:logd-digits bu kuralı bir merdiven olarak gösterir.

::: figure fig:logd-digits {fig=s18-logd-digits width=0.85}
$n$'nin basamak sayısının $\log n$'ye göre değişimi. $\log n$ bir tam sayıya her ulaştığında, yani $n = 10$, $100$, $1000$ ve $10\,000$ için, basamak sayısı 1 artar. Atlamalar arasında basamak sayısı aynı kalır.
:::

::: example ex:logd-power-digits
$2^{100}$ kaç basamaklıdır? $2 = 10^{\log 2}$ olduğundan, kuvvetin kuvveti kuralı $2^{100} = 10^{100 \log 2}$ verir. Böylece @prop:logd-cancel gereğince $\log 2^{100} = 100 \log 2$ olur. $\log 2 = 0.30103\ldots$ ile $\log 2^{100} = 30.103\ldots$ buluruz. Tam kısım 30'dur, yani $2^{100}$ 31 basamaklıdır. Gerçekten $2^{100} = 1\,267\,650\,600\,228\,229\,401\,496\,703\,205\,376$ olur.
:::

Aynı adımlar, hiçbir ekrana sığmayacak kadar büyük sayıların basamaklarını da sayar. 2024'te bilinen en büyük asal sayı $2^{136\,279\,841} - 1$ idi. Onluk logaritması $136\,279\,841 \cdot \log 2 \approx 41\,024\,319.95$ sayısından biraz küçüktür ve tam kısmı $41\,024\,319$ olur. Yani bu asal sayı $41\,024\,320$ basamaklıdır.

::: pitfall pit:logd-digits-round
Bir öğrenci şöyle der: “$\log 2^{100} \approx 30.1$, o hâlde $2^{100}$ 30 basamaklıdır.” Basamak sayısı, logaritmanın yuvarlanmışı değil, tam kısmının 1 fazlasıdır. 10 sayısının kendisi için $\log 10 = 1$ ve basamak sayısı 2'dir. Kuralı kontrol etmek için küçük durumları sayın.
:::

## Doğal logaritma

::: definition def:logd-natural (Doğal logaritma)
$y > 0$ sayısının $e$ tabanına göre logaritmasına $y$'nin **doğal logaritma**sı denir. Bunu $\ln y$ diye yazarız:
$$\ln y = \log_e y.$$
:::

Yani $\ln y = x$, $e^x = y$ demektir. Özellikle @prop:logd-cancel gereğince $\ln 1 = 0$, $\ln e = 1$ ve her gerçek $x$ için $\ln e^x = x$ olur. Bölüm 6'daki doğal üstel fonksiyon ($\exp x$ diye de yazılır) ile doğal logaritma fonksiyonu birbirinin tersidir. Hesap makinesi $\ln 2 \approx 0.693$, $\ln 3 \approx 1.099$ ve $\ln 10 \approx 2.303$ verir. “ln” harfleri, doğal logaritma anlamındaki Latince *logarithmus naturalis* sözcüklerinin kısaltmasıdır.

## 2 üzeri x'in eğimi

Bölüm 6, $y = e^x$ eğrisinin $(0, 1)$ noktasındaki eğimini bulmuştu: eğim 1'dir. 2 tabanı için $(0, 1)$ noktasından $(h, 2^h)$ noktasına çizilen kirişlerin eğimleri $0.693$'e yaklaşır.

| $h$ | 1 | 0.5 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|---|
| $\frac{2^h - 1}{h}$ | 1 | 0.828 | 0.718 | 0.696 | 0.6934 |

Doğal logaritma bu sayıyı açıklar. $2 = e^{\ln 2}$ olduğundan, 2'nin her kuvveti $e$'nin bir kuvvetidir: $2^h = \left(e^{\ln 2}\right)^h = e^{h \ln 2}$. Böylece $2^x$ grafiği, $e^x$ grafiğinin yatay olarak $\frac{1}{\ln 2} \approx 1.44$ katına uzatılmış hâlidir ve $(0, 1)$ noktasındaki eğimi, $e^x$ eğrisinin aynı noktadaki eğiminin $\ln 2$ katıdır. Sonraki önerme bunu, $h = \frac{1}{kc}$ için çizilen kirişlerle kesin olarak gösterir.

::: proposition prop:logd-slope (b üzeri x'in (0, 1) noktasındaki kirişleri)
$b > 1$ ve $c = \ln b$ olsun. $k \ge 2$ olan her doğal sayı için $h = \frac{1}{kc}$ olsun. O zaman şu eşitsizlik geçerlidir:
$$c < \frac{b^h - 1}{h} < c \cdot \frac{k}{k - 1}.$$
:::

::: proof
@prop:logd-cancel gereğince $b = e^c$ olur. $c \le 0$ olsaydı, sıralama kuralı $b = e^c \le e^0 = 1$ verirdi. Bu yüzden $c > 0$ ve $h > 0$ olur. Kuvvetin kuvveti kuralı $b^h = e^{ch} = e^{1/k}$ verir. $\frac{1}{k}$ adımıyla @prop:enum-chord önermesi şunu verir:
$$1 + \frac{1}{k} < e^{1/k} < \frac{k}{k - 1}.$$
1 çıkarın: $\frac{1}{k} < b^h - 1 < \frac{1}{k - 1}$. $h = \frac{1}{kc}$ sayısına bölün, bu $kc$ ile çarpmak demektir: $c < \frac{b^h - 1}{h} < \frac{kc}{k - 1}$.
:::

$k$ büyüdükçe $\frac{k}{k-1}$ çarpanı 1'e yaklaşır ve iki sınır da $\ln b$'ye yaklaşır. Böylece $y = b^x$ eğrisinin $(0, 1)$ noktasındaki eğimi $\ln b$ olur: Bölüm 6'nın söz verdiği gibi 2 tabanı için yaklaşık $0.693$, 3 tabanı için yaklaşık $1.099$. @fig:logd-slope kirişleri gösterir. N1 Analiz, $h$ yalnızca bu değerleri alarak değil, 0'a nasıl yaklaşırsa yaklaşsın, kirişlerin eğimlerinin aynı limite yaklaştığını ispatlar.

::: figure fig:logd-slope {fig=s18-logd-slope width=0.85}
$y = 2^x$ eğrisinde $(0, 1)$ noktasından $h = 1$, $\frac{1}{2}$ ve $\frac{1}{4}$ noktalarına çizilen kirişler. Eğimleri $1$, $0.83$ ve $0.76$'dır. $(0, 1)$ noktasından geçen kesikli doğrunun eğimi $\ln 2 \approx 0.693$'tür. Doğru, eğriye $(0, 1)$ noktasında teğettir.
:::

::: check chk:logd-common-natural
1. $\log 100\,000$, $\log 0.001$, $\ln e^5$ ve $\ln 1$ değerlerini hesaplayın.
2. $\log 4321$ hangi iki doğal sayı arasındadır? 4321 kaç basamaklıdır?
3. $\log 3 \approx 0.4771$ verildiğine göre $3^{50}$ kaç basamaklıdır?
4. $\ln 10$, $\log 10$'dan büyük müdür, küçük müdür? Bir gerekçe verin.
:::
