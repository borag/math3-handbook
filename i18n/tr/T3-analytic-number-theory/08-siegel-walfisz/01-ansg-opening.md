---
title: "Modül ve aralık"
source: content/T3-analytic-number-theory/08-siegel-walfisz/01-ansg-opening.md
source_hash: "8310192e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küçük bir L-değeri olan bir modül

$\chi_{-163}$ karakteri Bölüm 6'da tehlikeli olandı, çünkü $L(1, \chi_{-163})$ küçüktür. $163$ modülündeki $162$ sınıfın hepsine bakıyoruz. Tablo, sınıflar üzerinden $\psi(x; 163, a)$'nın en küçük ve en büyük değerini ve $\frac{x}{162}$ payına en büyük uzaklığı gösterir.

| $x$ | pay | en küçük | en büyük | en büyük uzaklık |
|---|---|---|---|---|
| $10^3$ | $6.17$ | $0$ | $14.30$ | $8.13$ |
| $10^4$ | $61.73$ | $32.43$ | $96.83$ | $35.10$ |
| $10^5$ | $617.28$ | $525.19$ | $739.16$ | $121.87$ |
| $10^6$ | $6172.84$ | $5768.02$ | $6498.82$ | $404.82$ |

$x = 1000$'de hiçbir asal kuvveti olmayan $28$ sınıf vardır. $x = 10^6$'da bütün sınıfların paya uzaklığı en çok payın $\%7$'sidir. En büyük uzaklık yaklaşık $\sqrt x$ gibi, pay ise $x$ gibi büyür.

@thm:anpr-prime-number, sabit tutulan her $q$ için $\psi(x; q, a) \sim \frac{x}{\varphi(q)}$ olduğunu ispatlar. Sınıfların hemen hemen eşit olmaya başladığı bir $x$ vermez. Böyle bir $x$, $q$'ya bağlıdır ve bu bölümün sorusu nasıl bağlı olduğudur.

## Dört aralık

$\varphi(q)$ sınıf vardır. $\varphi(q) > \pi(x) + 2 \sqrt x$ ise bazılarının $x$'e kadar hiçbir asal kuvveti yoktur. Demek ki eşit pay için en azından $q < x$ gerekir ve teoremler çok daha önce durur.

@fig:ansg-ranges dört sınırı karşılaştırır.

- *Sabit tutulan bir modül.* Bu, Bölüm 5'tir.
- *Logaritmanın bir kuvveti.* Sabit tutulan bir $A$ ile $q \le (\log x)^A$ için Siegel ve Walfisz teoremi her sınıf ve her modül için eşit payı verir.
- *$e^{c \sqrt{\log x}}$'e kadar.* Burada ispat, belki tek bir sayının katları dışında, bütün modüller için işler.
- *Hemen hemen $\sqrt x$'e kadar.* Genelleştirilmiş Riemann hipotezi bütün $q \le x$ için $O(\sqrt x \log^2 x)$ hatasını verir (@cor:anxf-grh-progressions). $\frac{x}{\varphi(q)}$ payı, yaklaşık $\frac{\sqrt x}{\log^2 x}$'e kadar olan $q$'lar için bundan büyüktür.

::: figure fig:ansg-ranges {fig=t3-ansg-ranges width=0.9}
$\log x$ ve $\log q$ için logaritmik ölçeklerle, $q$ modülünün ne kadar büyük olabileceği: $q = x$ doğrusu (düz), $q = \sqrt x$ (kesikli), $q = e^{\sqrt{\log x}}$ (çizgi ve nokta) ve $q = \log^2 x$ (noktalı).
:::

$x = 10^{10}$ için @fig:ansg-ranges içindeki dört fonksiyon $10^{10}$, $10^5$, $121$ ve $530$'dur. Demek ki burada $\log^2 x$, $e^{\sqrt{\log x}}$'ten büyüktür. Büyük $x$ için sıra ancak $x \approx 10^{32}$'de değişir.

## Zorluk nerede

Bölüm 7'nin açık formülü gereğince, $q$ modülüne göre bir L-fonksiyonunun her sıfırı $\psi(x; q, a)$'ya bir dalga ekler. Klasik sıfırsız bölge, biri dışında bütün sıfırları denetler. Gerçek bir karakterin gerçek bir $\beta_1$ sıfırı, hemen hemen payın kendisi kadar büyük olan $\frac{x^{\beta_1}}{\varphi(q)}$ büyüklüğünde bir terim eklerdi. Bu yüzden $\beta_1$ için bir üst sınır gerekir.

Kısım 5.4, $L(1, \chi) \ge \frac{c}{\sqrt q \log q}$ verir ve Bölüm 6'da bu, $\beta_1 \le 1 - \frac{c_1}{\sqrt q \log^3 q}$'ya götürdü. $x^{\beta_1 - 1}$ terimi yalnızca $(1 - \beta_1) \log x$ büyükse küçüktür ve bu sınırla $\sqrt q \log^3 q$, $\log x$'ten çok daha küçük olmalıdır. Demek ki $q$, $A < 2$ olmak üzere bir $(\log x)^A$ kuvvetine kadar çıkabilir, daha öteye değil. Daha büyük $A$ için $L(1, \chi)$'ye, her $q^{-\varepsilon}$ kuvvetinden daha iyi bir sınır gerekir. Siegel teoremi budur.

::: check chk:ansg-opening
1. $x = 10^{100}$ olsun. $\log^2 x$'i ve $e^{\sqrt{\log x}}$'i hesaplayın.
2. $\psi(x; q, a) \sim \frac{x}{\varphi(q)}$, $q = x$ için neden geçerli olamaz?
:::
