---
title: "Yarışlar"
source: content/T3-analytic-number-theory/05-primes-in-progressions/07-anpr-races.md
source_hash: "3d9d46ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Asallar iki takım hâlinde koşsun: 4 modülündeki 1 sınıfı ve 3 sınıfı. Limitte sayıların oranı 1'dir. Ama kim öndedir?

| $x$ | $\pi(x; 4, 1)$ | $\pi(x; 4, 3)$ | fark |
| --- | --- | --- | --- |
| $10^3$ | 80 | 87 | 7 |
| $10^4$ | 609 | 619 | 10 |
| $10^5$ | 4783 | 4808 | 25 |
| $10^6$ | 39 175 | 39 322 | 147 |

$\pi(x; q, a)$ sayılarının birkaç sınıf için karşılaştırılmasına **asal sayı yarışı** (prime number race) denir. @fig:anpr-race bu yarışı gösterir.

::: figure fig:anpr-race {fig=t3-anpr-race width=0.95}
$x \le 10^6$ için $\pi(x; 4, 3) - \pi(x; 4, 1)$ farkı. Eksenin üstünde 3 sınıfı öndedir. İki işaret, 1 sınıfının önde olduğu ilk iki aralığı gösterir: $26\,861$'de ve $616\,841$'den başlayarak.
:::

::: example ex:anpr-race (239 asal)
“Önde” için kesin bir kurala ihtiyacımız var. 2'den farklı her $p \le 10^6$ asalından sonra $\pi(p; 4, 1)$ ile $\pi(p; 4, 3)$'ü karşılaştırın. Sayıların eşit olması beraberliktir ve 2 asalı hiçbir takımda değildir. $10^6$'ya kadar 2'den farklı $78\,497$ asal vardır. 3 sınıfı bunların $78\,147$'sinde öndedir, $111$ beraberlik vardır ve 1 sınıfı yalnızca $239$ asalda öndedir.

1 sınıfı ilk kez $p = 26\,861$'de, $1473$ asalla, $1472$ asala karşı öne geçer. Sonraki asal $26\,863$ onun ikizidir ve 3 sınıfındadır, dolayısıyla bu üstünlük yalnızca bir asal boyunca sürer. Sonraki sefer $616\,841$'dedir.
:::

Chebyshev, 3 sınıfının üstünlüğünü 1853'te fark etti ve buna Chebyshev yanlılığı adı verilir. Başka modüller de bunu gösterir. 3 modülünde 2 sınıfı, 2'den $10^6$'ya kadar her asalda öndedir. 8 modülünde 1 sınıfı $10^6$'ya kadar hiçbir zaman önde değildir ve sonda en geride kalan sınıftır. 5 modülünde 2 ve 3 sınıfları $10^6$'ya kadar bütün üstünlükleri paylaşır. Kaybeden sınıflar, içinde kare bulunan sınıflardır.

## Asalların kareleri

@eq:anpr-log-l gereğince $L(s, \chi)$ fonksiyonları asal kuvvetlerini sayar ve $p^k$'nin ağırlığı $\frac1k$'dir. Şunlar olsun:
$$ \Pi(x; q, a) = \sum_{\substack{p^k \le x \\ p^k \equiv a \, (q)}} \frac1k , \qquad N_q(a) = \text{şu koşulu sağlayan } b \text{ sınıflarının (modül } q \text{) sayısı: } b^2 \equiv a . $$ {#eq:anpr-weighted}

::: proposition prop:anpr-squares (Asalların kareleri nerededir)
$\gcd(a, q) = 1$ olsun. $x \to \infty$ için
$$ \Pi(x; q, a) - \pi(x; q, a) = \frac{N_q(a)}{\varphi(q)} \cdot \frac{\sqrt x}{\log x} + o_q\Big( \frac{\sqrt x}{\log x} \Big) . $$ {#eq:anpr-squares}
:::

::: proof
Sol taraf, $\frac1k$'nin, $k \ge 2$ ve $p^k \equiv a$ olan $p^k \le x$ kuvvetleri üzerinden toplamıdır. $k = 2$ için bunlar $p^2 \equiv a$ olan $p \le \sqrt x$ asallarıdır, yani $b^2 \equiv a$ olan $N_q(a)$ tane $b$ sınıfındaki asallardır. Böyle her $b$, $q$ ile aralarında asaldır. @thm:anpr-prime-number gereğince bunların katkısı $\frac12 \sum_{b^2 \equiv a} \pi(\sqrt x; q, b) = \frac{N_q(a)}{2 \varphi(q)} \cdot \frac{\sqrt x}{\log \sqrt x} \, (1 + o_q(1))$'dir ve $\log \sqrt x = \frac12 \log x$'tir. Sabit tutulan bir $k \ge 3$ için en çok $x^{1/k} \le x^{1/3}$ kuvvet vardır ve yalnızca $k \le \frac{\log x}{\log 2}$ olan $k$'ler ortaya çıkar. Demek ki bu terimlerin toplamı en çok $\frac{x^{1/3} \log x}{\log 2}$'dir ve bu, $o\big( \frac{\sqrt x}{\log x} \big)$'tir.
:::

4 modülünde $N_4(1) = 2$ ve $N_4(3) = 0$'dır. Demek ki asalların kareleri 1 sınıfına $\frac{\sqrt x}{\log x}$ kadar fazla koyar, 3 sınıfına ise hiçbir şey koymaz. Genel olarak $N_q(a)$'nın $q$ ile aralarında asal sınıflar üzerinden toplamı $\varphi(q)$'dur, dolayısıyla ortalama 1'dir. İçinde kare bulunan bir sınıf için, $q \ge 3$ ise $N_q(a) \ge 2$'dir ve öbür sınıflarda bu sayı 0'dır.

Bu, niçin yanlılığın bir nedenidir? Bölüm 7, $\psi(x; q, a)$'yı $L(s, \chi)$ fonksiyonlarının sıfırlarıyla yazacak ve $\Pi(x; q, a)$ kısmi toplamayla ondan çıkacak. Orada 1 ve 3 sınıflarının rolleri, işaret değiştiren terimler dışında, eşittir. Bu yüzden $\Pi(x; 4, 1)$ ile $\Pi(x; 4, 3)$'ün sırayla öne geçmesi beklenir. O zaman $\pi(x; 4, 1)$ yaklaşık $\frac{\sqrt x}{\log x}$ kadar geridedir. Tablo karşılaştırır.

| $x$ | $\pi(x; 4, 3) - \pi(x; 4, 1)$ | $\frac{\sqrt x}{\log x}$ | $\Pi(x; 4, 3) - \Pi(x; 4, 1)$ |
| --- | --- | --- | --- |
| $10^3$ | 7 | $4.6$ | $1.9$ |
| $10^4$ | 10 | $10.9$ | $-2.6$ |
| $10^5$ | 25 | $27.5$ | $-8.4$ |
| $10^6$ | 147 | $72.4$ | $61.3$ |

Son sütunda her iki işaret de vardır. @fig:anpr-bias içinde asalların ölçeklenmiş farkı, 0'ın değil, 1 yüksekliğinin çevresinde hareket eder.

::: figure fig:anpr-bias {fig=t3-anpr-bias width=0.95}
$\pi(x; 4, 3) - \pi(x; 4, 1)$ farkının $\frac{\sqrt x}{\log x}$'e oranı; $x$ ekseni logaritmiktir. 1 yüksekliğindeki kesikli doğru, karelerin @prop:anpr-squares önermesindeki payıdır.
:::

::: pitfall pit:anpr-bias
@prop:anpr-squares, asalların kareleri üzerine bir teoremdir. 3 sınıfının zamanın büyük bölümünde önde olduğunu ispatlamaz. Sıfırlardan gelen terimler de $\frac{\sqrt x}{\log x}$ büyüklüğünde olabilir ve bu bölümdeki hiçbir şey onları denetlemez.
:::

## Bilinenler

Üç teoremi ispatsız ifade ediyoruz. İlk ikisi 4 modülündeki yarış üzerinedir.

*Her ikisi de sonsuz kez öne geçer.* Littlewood 1914'te $\pi(x; 4, 3) - \pi(x; 4, 1)$ farkının sonsuz kez işaret değiştirdiğini ispatladı [@littlewood1914; @granvillemartin2006].

*Yanlılık.* Rubinstein ve Sarnak'ın teoreminin [@rubinsteinsarnak1994] iki varsayımı vardır ve Aralık 2026 itibarıyla ikisinin de hakem değerlendirmesinden geçmiş bir ispatı yoktur. Birincisi genelleştirilmiş Riemann hipotezidir: $L(s, \chi)$ fonksiyonlarının $0 < \sigma < 1$ olan bütün sıfırları için $\sigma = \frac12$'dir. İkincisi: ilkel bir $\chi$ için $L(\frac12 + i\gamma, \chi) = 0$ olan $\gamma \ge 0$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsızdır. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, birinci varsayımı öne sürüyor, ama ikincisini öne sürmüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Her iki varsayım altında, $\pi(x; 4, 3) > \pi(x; 4, 1)$ olan bütün $x$'lerin $E$ kümesinin logaritmik yoğunluğu $\lim_{X \to \infty} \frac{1}{\log X} \int \frac{dx}{x} = 0.9959\ldots$'dur; burada integral, $E$'deki $x \le X$'ler üzerindendir. Demek ki 1 sınıfı zamanın pozitif bir payında öndedir, ama bu pay küçüktür. [@granvillemartin2006] böyle yarışların bir derlemesidir.

*İlk asal.* Bir sınıfın ilk koşucusunu ne kadar beklemeliyiz? $p(q, a)$, $q$ modülündeki $a$ sınıfının en küçük asalı, $P(q)$ da $\gcd(a, q) = 1$ olan $p(q, a)$'ların en büyüğü olsun.

| $q$ | $\varphi(q)$ | $P(q)$ | $\frac{\log P(q)}{\log q}$ |
| --- | --- | --- | --- |
| $10$ | 4 | 19 | $1.28$ |
| $100$ | 40 | 487 | $1.34$ |
| $1000$ | 400 | 13 921 | $1.38$ |
| $10^4$ | 4000 | 477 461 | $1.42$ |

Linnik 1944'te, iki mutlak $A$ ve $C$ sabitiyle, bütün $q$'lar için $P(q) \le C q^A$ olduğunu ispatladı [@linnik1944]. $A = 5.5$ alınabilir [@heathbrown1992], $A = 5.2$ de alınabilir [@xylouris2009]. Tablo, gerçeğin çok daha küçük olduğunu düşündürür.

::: check chk:anpr-races
1. 12 modülündeki hangi sınıflar 3'ten büyük asalların karelerini içerir? 12 modülündeki yarışta hangi sınıfın en geride kalmasını beklersiniz?
2. 4 modülündeki yarışta 1 sınıfı, $p \equiv 3 \pmod 4$ olan bir $p$ asalında öne geçebilir mi?
3. $\Pi(30; 4, 1)$ ve $\Pi(30; 4, 3)$'ü hesaplayın.
:::
