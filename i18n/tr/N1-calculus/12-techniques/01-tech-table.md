---
title: Ters türevlerin bir tablosu
source: content/N1-calculus/12-techniques/01-tech-table.md
source_hash: "26679a89"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Temel teoremin ikinci biçimine (@thm:ftc-second) göre, $f$ fonksiyonu $[a, b]$ üzerinde integrallenebilir ve $G$, $[a, b]$ aralığını içeren bir aralıkta $f$ fonksiyonunun bir ters türeviyse $\int_a^b f = [G]_a^b$ olur. Bu yüzden ters türevlerin bir tablosu, integrallerin bir tablosudur. Okulda böyle bir tablo, öğrenilecek kuralların bir listesidir. Burada her satır bir türev hakkında bir iddiadır ve biz onu ispatlarız. Tablo, Bölüm 16'daki fonksiyonları kullanır: üstel fonksiyon $e^x = \exp x$ (@def:exp), doğal logaritma $\ln$ (@def:log), sinüs ve kosinüs (@def:sin, @def:cos), tanjant ve arktanjant (@def:tan, @def:arctan).

| $f(x)$ | bir ters türev $G(x)$ | aralık | gerekçe |
| --- | --- | --- | --- |
| $x^n$, $n \ge 0$ bir tam sayı | $\dfrac{x^{n+1}}{n+1}$ | $\mathbb{R}$ | @prop:power-rule |
| $x^n$, $n \le -2$ bir tam sayı | $\dfrac{x^{n+1}}{n+1}$ | $(0, \infty)$ ya da $(-\infty, 0)$ | @prop:power-rule |
| $x^r$, $r \ne -1$ bir gerçek sayı | $\dfrac{x^{r+1}}{r+1}$ | $(0, \infty)$ | @eq:elem-xr-derivative |
| $\dfrac1x$ | $\ln \lvert x \rvert$ | $(0, \infty)$ ya da $(-\infty, 0)$ | @thm:elem-log-derivative |
| $e^{ax}$, $a \ne 0$ | $\dfrac{e^{ax}}{a}$ | $\mathbb{R}$ | @thm:exp-derivative |
| $\sin x$ | $-\cos x$ | $\mathbb{R}$ | @thm:sin-cos-derivatives |
| $\cos x$ | $\sin x$ | $\mathbb{R}$ | @thm:sin-cos-derivatives |
| $\dfrac{1}{\cos^2 x}$ | $\tan x$ | $(-\pi/2, \pi/2)$ | @eq:elem-tan-derivative |
| $\dfrac{1}{1 + x^2}$ | $\arctan x$ | $\mathbb{R}$ | @eq:elem-arctan-derivative |
| $\dfrac{1}{\sqrt{1 - x^2}}$ | $\arcsin x$ | $(-1, 1)$ | @exr:elem-arcsin |
| $\ln x$ | $x \ln x - x$ | $(0, \infty)$ | çarpım kuralı |

::: proposition prop:tech-table (Ters türevler tablosu)
Yukarıdaki tablonun her satırında $G$ fonksiyonu, satırın her aralığında $f$ fonksiyonunun bir ters türevidir.
:::

::: proof
Her satırda $G$ fonksiyonunun türevini alırız. Kuvvet kuralı (@prop:power-rule) her $n$ tam sayısı için $(x^{n+1})' = (n + 1) x^n$ verir; bu, $n \ge 0$ için $\mathbb{R}$ üzerinde, $n \le -2$ için 0'dan uzakta geçerlidir. $n + 1 \ne 0$ sayısına böleriz. Bir $r$ gerçek sayısı için @eq:elem-xr-derivative, $(0, \infty)$ üzerinde $(x^{r+1})' = (r + 1) x^r$ verir. $(0, \infty)$ üzerinde @thm:elem-log-derivative ile $\ln' x = 1/x$ olur. $(-\infty, 0)$ üzerinde zincir kuralı (@thm:chain-rule) $\big(\ln(-x)\big)' = \frac{1}{-x} \cdot (-1) = \frac1x$ verir. @thm:exp-derivative ve zincir kuralıyla $(e^{ax})' = a e^{ax}$ olur. Sinüs ve kosinüs satırları @thm:sin-cos-derivatives sonucudur: $(-\cos)' = \sin$ ve $\sin' = \cos$. Tanjant ve arktanjant satırları @eq:elem-tan-derivative ve @eq:elem-arctan-derivative ile gelir. Arksinüs satırı @exr:elem-arcsin alıştırmasının 2. maddesidir. Son satırda çarpım kuralı (@thm:derivative-rules) $(x \ln x - x)' = \ln x + x \cdot \frac1x - 1 = \ln x$ verir.
:::

::: lean prop:tech-table
:::

## Tabloyu genişleten üç kural

Zincir kuralı her satırı bir satır ailesine çevirir.

1. $G$ bir aralıkta $f$ fonksiyonunun bir ters türeviyse ve $a \ne 0$ ise, $\frac1a G(ax + b)$ fonksiyonu, $ax + b$ değerinin bu aralıkta olduğu $x$ kümesi üzerinde $f(ax + b)$ fonksiyonunun bir ters türevidir.
2. $g$ türevlenebilir ve bir aralıkta hiç sıfırı yoksa, $\ln \lvert g \rvert$ fonksiyonu orada $g'/g$ fonksiyonunun bir ters türevidir. Gerekçe, $1/x$ satırı ve zincir kuralıdır.
3. $g$ bir aralıkta türevlenebilirse ve $r \ne -1$ ise, $g^{r+1}/(r + 1)$ fonksiyonu $g^r g'$ fonksiyonunun bir ters türevidir; $r$ tam sayı değilse $g > 0$ olmalıdır.

Üçüncü kural, tersten okunan değişken değiştirmedir (@thm:substitution); diğer ikisi de öyledir. Kısmi integrasyon (@thm:integration-by-parts) bir satır daha verir: $\ln x = 1 \cdot \ln x$ için $g' = 1$ alın. O zaman şunu elde ederiz:
$$ \int_1^x \ln t \, dt = \big[ t \ln t \big]_1^x - \int_1^x t \cdot \frac1t \, dt = x \ln x - x + 1 , $$
ve tablonun son satırını bilmiyorsanız onu bu yolla bulursunuz.

::: example ex:tech-table (Tablodan integraller)
1. $a = 2$ ile kural 1'e göre $\int_0^1 e^{2x} \, dx = \big[ \tfrac12 e^{2x} \big]_0^1 = \tfrac12 (e^2 - 1) \approx 3.1945$.
2. $a = 2$ ile kural 1'e ve arktanjant satırına göre $\int_0^{1/2} \frac{dx}{1 + 4x^2} = \big[ \tfrac12 \arctan(2x) \big]_0^{1/2} = \tfrac12 \arctan 1 = \frac\pi8$ olur, çünkü Bölüm 16'ya göre $\arctan 1 = \pi/4$.
3. $g(x) = 1 + x^2$ ile kural 2'ye göre $\int_0^1 \frac{x}{1 + x^2} \, dx = \tfrac12 \big[ \ln(1 + x^2) \big]_0^1 = \tfrac12 \ln 2 \approx 0.3466$.
4. $(-\pi/2, \pi/2)$ üzerinde pozitif olan $g = \cos$ ile kural 2'ye göre $-\ln(\cos x)$ fonksiyonu orada $\tan x = \sin x / \cos x$ fonksiyonunun bir ters türevidir. Böylece $\int_0^{\pi/4} \tan x \, dx = -\ln \cos(\pi/4) = \ln \sqrt 2 = \tfrac12 \ln 2$ olur; $\cos(\pi/4) = 1/\sqrt 2$ eşitliği Bölüm 16'dan gelir.
5. $g(x) = 1 + x^3$ ve $r = \tfrac12$ ile kural 3'e göre $\int_0^2 x^2 \sqrt{1 + x^3} \, dx = \tfrac13 \cdot \tfrac23 \big[ (1 + x^3)^{3/2} \big]_0^2 = \tfrac29 (27 - 1) = \tfrac{52}{9}$.
:::

::: pitfall pit:tech-different-forms
İki yöntem birbirinden farklı görünen ters türevler verebilir. $2 \sin x \cos x$ için, $g = \sin$ ile kural 3 $\sin^2 x$ verir, $g = \cos$ ile kural 3 ise $-\cos^2 x$ verir. İkisi de doğrudur. Aralarındaki fark $\sin^2 x + \cos^2 x = 1$ sabitidir (@prop:sin-sq-add-cos-sq) ve @prop:antiderivatives-differ-by-constant bunun böyle olması gerektiğini söyler. Hata aramadan önce iki cevabın bir sabitle farklı olup olmadığına bakın.
:::

## Ters türevi için formül olmayan fonksiyonlar

Her sürekli fonksiyonun bir ters türevi vardır: kendi integral fonksiyonu (@cor:ftc-antiderivative-exists). Ama bu ters türev, tablodaki fonksiyonlarla kurulmuş bir formül olmak zorunda değildir. Joseph Liouville 1830'larda $e^{-x^2}$, $\sin x / x$ ve $1/\ln x$ fonksiyonlarının, rasyonel fonksiyonlardan, $\exp$, $\ln$ ve trigonometrik fonksiyonlardan ve bunların terslerinden toplam, çarpım, oran ve bileşkeyle kurulan bir ters türevi olmadığını ispatladı. Bunu ispatlamayacağız. Bu sonuç, bu bölümün yöntemlerinin bir sınırı olduğunu gösterir. Böyle fonksiyonların bazı integrallerini başka yollarla hesaplarız; @sec:tech-gaussian kısmında $e^{-x^2}$ fonksiyonunun bütün doğru üzerindeki integrali böyle hesaplanır. Bölüm 13 diğerlerini sayısal olarak hesaplar.

::: check chk:tech-table
1. $\int_0^1 \frac{dx}{2x + 1}$ ve $\int_0^{\pi/2} \cos(2x) \, dx$ integrallerini hesaplayın.
2. $\mathbb{R}$ üzerinde $\frac{e^x}{1 + e^x}$ fonksiyonunun bir ters türevini bulun.
3. $\ln \lvert x \rvert$ fonksiyonu neden $[-1, 1]$ üzerinde $1/x$ fonksiyonunun bir ters türevi değildir?
:::
