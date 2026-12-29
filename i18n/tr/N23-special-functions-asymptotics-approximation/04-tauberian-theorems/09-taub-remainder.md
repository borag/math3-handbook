---
title: "Teoremin vermediği"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/09-taub-remainder.md
source_hash: "44f3ca9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hız yok

@thm:taub-prime-number, $\psi(x) - x$'in $x$ ile karşılaştırıldığında küçük olduğunu söyler. Ne kadar küçük olduğunu söylemez. Bu, anlatımın bir kusuru değildir. Wiener teoreminin ispatında bir $g$ fonksiyonunun yerine $\varepsilon$ hatasıyla $k * u$ koyarız ve $\varepsilon \to 0$ iken $\lVert u \rVert_1$'in büyüklüğü hakkında hiçbir şey söylenmez. Bu büyüklük $\hat k$'nin 0'a ne kadar yaklaştığına bağlıdır ve @sec:taub-prime kısmındaki $K$ çekirdeği için yalnızca $\hat K$'nin sıfırı olmadığını biliyoruz. Demek ki asallar için bir hız, $\zeta$ hakkında, doğru üzerinde sıfırı olmadığı ifadesinden daha çok bilgi gerektirir.

## Denk bir ifade

$\psi(x) \sim x$'ten birçok ifade çıkar. En iyi bilineni Möbius fonksiyonu hakkındadır. $\mu(1) = 1$ olsun; $n$ birbirinden farklı $r$ asalın çarpımıysa $\mu(n) = (-1)^r$, bir asalın karesi $n$'yi bölüyorsa $\mu(n) = 0$ olsun. Değerlerinin toplamı, asal çarpanlarının sayısı çift sayı olan karesiz sayıların, tek sayı olanlar kadar sık olup olmadığını gösterir.

::: proposition prop:taub-mobius (Möbius fonksiyonunun toplamı) {lean="none: Mathlib has no bound for the sums of the Möbius function"}
$M(x) = \sum_{n \le x} \mu(n)$ olsun. O zaman $x \to \infty$ iken $M(x)/x \to 0$ olur.
:::

::: proof
$\psi(x) \sim x$'i kullanırız. $\Lambda$ fonksiyonu $\mu$ ile, içinde $\ln n$ çarpanı olan bir özdeşlikle bağlıdır. Bu özdeşliği $n \le x$ üzerinden toplar ve sonunda logaritmayı kaldırırız.

*Adım 1.* Her $n \ge 1$ için
$$ \sum_{d \mid n} \mu(d) \, \Lambda \Big( \frac nd \Big) = -\mu(n) \ln n . $$ {#eq:taub-mobius-identity}
0 olmayan terimlerde, $j \ge 1$ ile bir $p$ asalı için $\frac nd = p^j$'dir. Demek ki sol taraf $\sum_p \ln p \sum_{j=1}^{a} \mu(\frac{n}{p^j})$'dir; burada $p$, $n$'yi bölen asalları tarar ve $p^a$, $p$'nin $n$'yi bölen en büyük kuvvetidir. $n$ karesizse her $a$, 1'dir ve $\mu(\frac np) = -\mu(n)$'dir. Toplam $-\mu(n) \sum_p \ln p = -\mu(n) \ln n$'dir. $n$ karesiz değilse sağ taraf 0'dır. $p$, $m$'yi bölmemek üzere $n = p^a m$ olsun. $a \ge 2$ için yalnızca $j = a$ ve $j = a - 1$ sıfırdan farklı terimler verebilir ve bunlar $\mu(m) + \mu(pm) = 0$'dır. $a = 1$ için tek terim $\mu(m)$'dir ve $m$ karesiz değildir, dolayısıyla bu 0'dır.

*Adım 2.* $R(y) = \psi(y) - \lfloor y \rfloor$ olsun. @eq:taub-mobius-identity eşitliğini $n = de$ ile $n \le x$ üzerinden toplar ve şunu elde ederiz:
$$ \sum_{n \le x} \mu(n) \ln n = -\sum_{d \le x} \mu(d) \psi \Big( \frac xd \Big) = -\sum_{d \le x} \mu(d) \Big\lfloor \frac xd \Big\rfloor - \sum_{d \le x} \mu(d) R \Big( \frac xd \Big) , \qquad x \ge 1 . $$
$\sum_{d \mid n} \mu(d)$ toplamı $n = 1$ için 1, $n > 1$ için 0'dır; çünkü $n > 1$ için, sabit bir $p \mid n$ asalını içermeyen her karesiz $d$'yi $pd$ ile eşleştirebiliriz. $n \le x$ üzerinden toplar ve $\lfloor \frac xd \rfloor$'li toplamın 1 olduğunu görürüz.

@lem:taub-chebyshev gereğince $y > 0$ için $|R(y)| \le 3y$'dir. @thm:taub-prime-number gereğince her $\varepsilon > 0$ için, $y \ge Y$ iken $|R(y)| \le \varepsilon y$ olan bir $Y \ge 1$ vardır. $x \ge Y$ için son toplamı $d = \frac xY$'de böleriz. $\sum_{d \le x} \frac1d \le 1 + \ln x$ ve $\sum_{x/Y < d \le x} \frac1d \le 1 + \ln Y$ ile
$$ \Big| \sum_{n \le x} \mu(n) \ln n \Big| \le 1 + \varepsilon x (1 + \ln x) + 3x (1 + \ln Y) . $$

*Adım 3.* $M(x) \ln x$ ile karşılaştırırız. $\ln \frac xt$, $t$'ye göre azaldığından
$$ \Big| M(x) \ln x - \sum_{n \le x} \mu(n) \ln n \Big| \le \sum_{n \le x} \ln \frac xn \le \int_0^x \ln \frac xt \, dt = x . $$
Demek ki $x \to \infty$ iken $\frac{|M(x)|}{x}$'in üst limiti en çok $\varepsilon$'dur ve $\varepsilon$ keyfîdir.
:::

| $x$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- |
| $M(x)$ | $1$ | $2$ | $-23$ | $-48$ | $212$ |

::: remark rem:taub-mobius-converse (Ters yön)
$M(x) = o(x)$ ifadesi de $\psi(x) \sim x$'i gerektirir ve ispatı yalnızca elementer toplamlar kullanır [@montgomeryvaughan2007, Kısım 8.1]. Bu yüzden iki ifadeye denk denir. İkisi de $\sum \frac{\mu(n)}{n} = 0$'a da denktir. @exr:taub-mobius-sum alıştırmasında bu eşitliği $M(x) = o(x)$'ten değil, Lambert yöntemi için bir Tauber teoreminden ispatlarız.
:::

## Hata terimleri ve sıfırsız bölgeler

Bu parça sonuçları ifade eder ve hiçbirini ispatlamaz. 27 Aralık 2026'daki bilgiyi anlatır. $\psi(x) - x$ için bir sınır, $\operatorname{Re} s = 1$ doğrusunun solunda $\zeta$'nın sıfırının olmadığı bir bölgeden gelir. $|\tau| \ge 3$ ile $s = \sigma + i\tau$ yazarız.

- *Klasik bölge.* $\zeta$'nın $\sigma \ge 1 - \frac{C}{\ln |\tau|}$ olan hiçbir sıfırının olmadığı bir $C > 0$ sabiti vardır. Bu, de la Vallée Poussin'e kadar gider [@vallee1899] ve bir $C' > 0$ sabitiyle $\psi(x) - x = O \big( x \, e^{-C' \sqrt{\ln x}} \big)$ verir. Mossinghoff, Trudgian ve Yang 2024'te $C = \frac{1}{5.558691}$ alınabileceğini ispatladı [@mossinghofftrudgianyang2024].
- *Vinogradov ve Korobov'un bölgesi.* 1958'de bulundu [@vinogradov1958; @korobov1958] ve büyük $|\tau|$ için, hakem değerlendirmesinden geçmiş bir ispatı olan en iyi biçimdir. Ford, sabitleri açıkça verilmiş bir biçim verdi [@ford2002b]. 2024 tarihli makalede $\sigma \ge 1 - \frac{1}{55.241 \, (\ln |\tau|)^{2/3} (\ln \ln |\tau|)^{1/3}}$ vardır [@mossinghofftrudgianyang2024]. Asal sayı teoremindeki hata, bir $C'' > 0$ sabitiyle $O \big( x \exp( -C'' (\ln x)^{3/5} (\ln \ln x)^{-1/5} ) \big)$ olur.
- *Bir yüksekliğe kadar sıfırlar.* Platt ve Trudgian'ın kesin bir bilgisayar hesabına göre $\zeta$'nın $0 < \sigma < 1$ ve $0 < \tau \le 3 \cdot 10^{12}$ olan bütün sıfırlarında $\sigma = \frac12$'dir [@platttrudgian2021].

Bundan sonraki iddialar ön baskılardadır. 27 Aralık 2026'da hiçbiri hakem değerlendirmesinden geçmemiştir ve bu bölümde hiçbir şey onlara bağlı değildir.

- Bellotti, Trudgian ve Yang (23 Mart 2026), $|\tau| \ge 3$ için klasik bölgeyi $C = \frac{1}{4.896}$ ile öne sürer [@bellottitrudgianyang2026].
- Fiori ve Jaskari (19 Eylül 2026, ikinci sürüm 8 Ekim 2026), bütün $x \ge 21$'ler için $|\psi(x) - x|$'in Vinogradov ve Korobov türünden, sabitleri açıkça verilmiş bir sınırını öne sürer [@fiorijaskari2026].
- OpenAI'ın 30 Eylül 2026 tarihli bir ön baskısı, $\zeta$'nın $\sigma > \frac78$ olan hiçbir sıfırının olmadığını öne sürer [@openai2026m]. OpenAI'ın 11 Aralık 2026 tarihli daha sonraki bir ön baskısı, Riemann hipotezini, yani $\zeta$'nın $\sigma > \frac12$ olan hiçbir sıfırının olmadığını öne sürer [@openai2026da].

$\beta < 1$ olan bir $\sigma > \beta$ yarı düzleminde sıfır yoksa her $\varepsilon > 0$ için, $\varepsilon$ ve $\beta$'ya bağlı bir sabitle $\psi(x) - x = O(x^{\beta + \varepsilon})$ olur. Bu türden hiçbir bölgenin hakem değerlendirmesinden geçmiş bir ispatı yoktur.

::: check chk:taub-remainder
1. @eq:taub-mobius-identity eşitliğini $n = 6$, $n = 12$ ve $n = 8$ için kontrol edin.
2. $Q(x)$, karesiz $n \le x$ sayılarının sayısı olsun. @prop:taub-mobius ve @ex:taub-squarefree yardımıyla, asal çarpanlarının sayısı çift sayı olan karesiz $n \le x$ sayılarının sayısının $(\frac{3}{\pi^2} + o(1)) x$ olduğunu çıkarın.
3. Bütün $y \ge Y$'ler için $|\psi(y) - y| \le \varepsilon y$ olduğunu varsayın. $x \to \infty$ iken ispattan $|M(x)|/x$ için hangi sınır çıkar?
:::
