---
title: Paydada kareköklü ifadeler
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/04-surd-denominators.md
source_hash: "e44b5115"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{1}{\sqrt{2}}$ ondalık olarak kaçtır? Hesap makineleri olmadan önce insanlar 1'i $1.41421356$'ya elle bölmek zorundaydı ve bu uzun bir işti. Oysa $\frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2}$, çünkü $\frac{1}{\sqrt{2}} \cdot \frac{\sqrt{2}}{\sqrt{2}} = \frac{\sqrt{2}}{2}$. $1.41421356$'nın yarısı $0.70710678$'dir ve bunu elle bulmak kolaydır. Paydasında doğal sayı olan bir kesri hesaplamak, karşılaştırmak ve toplamak daha kolaydır.

::: definition def:surd-rationalize (Paydayı rasyonel yapmak)
Bir kesirde **paydayı rasyonel yapmak**, kesri paydası rasyonel bir sayı olan ve paydasında kök bulunmayan bir biçimde yazmaktır.
:::

## Paydada tek kök

Payda $b > 0$ olmak üzere $k\sqrt{b}$ ise payı ve paydayı $\sqrt{b}$ ile çarparız. Değer değişmez, çünkü $\frac{\sqrt{b}}{\sqrt{b}} = 1$ ile çarpmış oluruz. Payda $k\sqrt{b}\sqrt{b} = kb$ olur.

::: example ex:surd-one-root
(a) $\dfrac{6}{\sqrt{3}} = \dfrac{6\sqrt{3}}{\sqrt{3}\sqrt{3}} = \dfrac{6\sqrt{3}}{3} = 2\sqrt{3}$.

(b) $\dfrac{5}{2\sqrt{5}} = \dfrac{5\sqrt{5}}{2 \cdot 5} = \dfrac{\sqrt{5}}{2}$.

(c) $\sqrt{\dfrac{2}{3}} = \dfrac{\sqrt{2}}{\sqrt{3}} = \dfrac{\sqrt{2}\sqrt{3}}{3} = \dfrac{\sqrt{6}}{3}$.

(d) $\dfrac{1}{\sqrt{8}} = \dfrac{1}{2\sqrt{2}} = \dfrac{\sqrt{2}}{4}$. Burada önce $\sqrt{8}$ ifadesini sadeleştiriyoruz. Sonra $\sqrt{2}$ çarpanı yeter ve sayılar küçük kalır.
:::

::: example ex:surd-not-rationalized
$\frac{\sqrt{3}}{\sqrt{12}}$ kesrinin paydasında kök var, yani paydası rasyonel yapılmış değildir. Ama bu kesir aslında rasyonel bir sayıdır: bölüm kuralına göre $\frac{\sqrt{3}}{\sqrt{12}} = \sqrt{\frac{3}{12}} = \sqrt{\frac{1}{4}} = \frac{1}{2}$. Her zaman önce sadeleştirin.
:::

## Paydada toplam

$\frac{1}{\sqrt{3} - 1}$ için ne yapmalı? $\sqrt{3}$ ile çarparsak payda $3 - \sqrt{3}$ olur ve içinde yine kök kalır. Püf noktası, $\sqrt{3} + 1$ ile çarpmaktır. @ex:surd-expand (d) örneğinde böyle bir çarpımın köklerini yitirdiğini görmüştük. Burada,
$$ \left(\sqrt{3} - 1\right)\left(\sqrt{3} + 1\right) = 3 + \sqrt{3} - \sqrt{3} - 1 = 2. $$

::: definition def:surd-conjugate (Eşlenik)
$p$, $q$ ve $r$ rasyonel sayılar olsun; $r > 0$, $q \ne 0$ ve $\sqrt{r}$ irrasyonel olsun. $p + q\sqrt{r}$ ile $p - q\sqrt{r}$ sayılarına **eşlenik** sayılar denir: $p - q\sqrt{r}$ sayısı $p + q\sqrt{r}$ sayısının eşleniğidir. Aynı biçimde $\sqrt{a} + \sqrt{b}$ sayısının eşleniği $\sqrt{a} - \sqrt{b}$ sayısıdır.
:::

Buna göre $2 + 3\sqrt{5}$ sayısının eşleniği $2 - 3\sqrt{5}$, $\sqrt{3} - 1 = -1 + \sqrt{3}$ sayısının eşleniği $-1 - \sqrt{3}$ ve $\sqrt{7} - \sqrt{2}$ sayısının eşleniği $\sqrt{7} + \sqrt{2}$ sayısıdır. İşaret yalnızca kareköklü kısmın önünde değişir. $\sqrt{3} - 1$ için $\sqrt{3} + 1$ sayısını da kullanabiliriz: bu, eşleniğin $-1$ katıdır ve aynı işi görür.

::: example ex:surd-not-conjugate
$-2 - 3\sqrt{5}$ sayısı $2 + 3\sqrt{5}$ sayısının eşleniği değildir: iki işaret de değişmiştir, yani bu sayı onun ters işaretlisidir. $\left(2 + 3\sqrt{5}\right)\left(-2 - 3\sqrt{5}\right) = -\left(2 + 3\sqrt{5}\right)^2 = -49 - 12\sqrt{5}$ çarpımında hâlâ kök vardır.
:::

::: proposition prop:surd-conjugate-product (Kareköklü bir ifade ile eşleniğinin çarpımı)
$p$, $q$ ve $r$ rasyonel sayılar olsun ve $r \ge 0$ olsun. O zaman
$$ \left(p + q\sqrt{r}\right)\left(p - q\sqrt{r}\right) = p^2 - q^2 r, $$
ve bu sayı rasyoneldir. $\sqrt{r}$ irrasyonelse ve $p$ ile $q$'nun ikisi birden 0 değilse bu sayı 0 değildir.
:::

::: proof
Dağılma özelliğiyle açarız:
$$ \left(p + q\sqrt{r}\right)\left(p - q\sqrt{r}\right) = p^2 - pq\sqrt{r} + pq\sqrt{r} - q^2\left(\sqrt{r}\right)^2 = p^2 - q^2 r. $$
Ortadaki terimler birbirini götürür. Sonuç, rasyonel sayılardan çarpma ve çıkarmayla elde edildiği için rasyoneldir. Şimdi $\sqrt{r}$ irrasyonel olsun ve $p^2 - q^2 r = 0$ olsun. $q \ne 0$ ise $r = \frac{p^2}{q^2}$ olur, dolayısıyla @prop:surd-sqrt-square gereği $\sqrt{r} = \left|\frac{p}{q}\right|$ bulunur. Bu rasyonel bir sayıdır, oysa $\sqrt{r}$ irrasyoneldir. O hâlde $q = 0$ olur ve bu durumda $p^2 = 0$ eşitliği $p = 0$ verir.
:::

@fig:surd-conjugate, ispatın arkasındaki özdeşliği $x > y$ pozitif sayıları için gösteriyor: $(x + y)(x - y) = x^2 - y^2$. Bu özdeşliği, yani iki kare farkını, Bölüm 4 ayrıntılı olarak inceler.

::: figure fig:surd-conjugate {fig=s15-surd-conjugate width=0.9}
(a) Kenarı $x$ olan bir kareden köşesinden kenarı $y$ olan bir kare kesilince $x^2 - y^2$ alanı kalır. (b) Koyu şeridi kesip çevirin ve açık kısmın sağ ucuna koyun. Sonuç, kenarları $x + y$ ve $x - y$ olan bir dikdörtgendir. Yani $(x + y)(x - y) = x^2 - y^2$. $x = \sqrt{3}$ ve $y = 1$ için $\left(\sqrt{3} + 1\right)\left(\sqrt{3} - 1\right) = 2$ bulunur.
:::

$p + q\sqrt{r}$ paydasını rasyonel yapmak için payı ve paydayı onun eşleniğiyle çarparız. Önerme, yeni paydanın rasyonel ve 0'dan farklı olduğunu söyler.

::: example ex:surd-conjugate
(a) $\dfrac{1}{\sqrt{3} - 1} = \dfrac{\sqrt{3} + 1}{\left(\sqrt{3} - 1\right)\left(\sqrt{3} + 1\right)} = \dfrac{\sqrt{3} + 1}{3 - 1} = \dfrac{\sqrt{3} + 1}{2}$.

(b) $\dfrac{4}{3 + \sqrt{5}} = \dfrac{4\left(3 - \sqrt{5}\right)}{9 - 5} = 3 - \sqrt{5}$.

(c) $\dfrac{\sqrt{2}}{\sqrt{6} + \sqrt{2}} = \dfrac{\sqrt{2}\left(\sqrt{6} - \sqrt{2}\right)}{6 - 2} = \dfrac{\sqrt{12} - 2}{4} = \dfrac{2\sqrt{3} - 2}{4} = \dfrac{\sqrt{3} - 1}{2}$.

(d) $\dfrac{1 + \sqrt{2}}{1 - \sqrt{2}} = \dfrac{\left(1 + \sqrt{2}\right)^2}{1 - 2} = -\left(3 + 2\sqrt{2}\right) = -3 - 2\sqrt{2}$.
:::

\(a) şıkkını ondalık gösterimle kontrol edelim. Sol taraf $\frac{1}{0.7320508} \approx 1.3660$, sağ taraf $\frac{2.7320508}{2} \approx 1.3660$ eder. İkisi uyuşuyor.

::: pitfall pit:surd-conjugate-sign (Payda her zaman pozitif mi olur?)
Hayır, bu bir hata da değildir. @ex:surd-conjugate (d) örneğinde yeni payda $1 - 2 = -1$ olur. Negatif payda sorun değildir; işaretini öne alırız. Kaçınılacak hata, işareti yalnızca paydada değiştirmektir: pay da aynı eşlenikle çarpılmalıdır.
:::

## Kareköklü ifadeleri eşlenikle karşılaştırmak

Eşlenik, birbirine yakın kareköklü ifadeleri karşılaştırmaya da yardım eder.

::: example ex:surd-compare-conjugate
$\sqrt{11} - \sqrt{10}$ mu, $\sqrt{10} - \sqrt{9}$ mu daha büyüktür? Her $\sqrt{n + 1} - \sqrt{n}$ farkı pozitiftir ve onu $\frac{\sqrt{n + 1} + \sqrt{n}}{\sqrt{n + 1} + \sqrt{n}} = 1$ ile çarparız:
$$ \sqrt{n + 1} - \sqrt{n} = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt{n}} = \frac{1}{\sqrt{n + 1} + \sqrt{n}}. $$
$n = 10$ için $\sqrt{11} + \sqrt{10}$ paydası, $n = 9$ için $\sqrt{10} + \sqrt{9}$ paydasından büyüktür. Büyük payda daha küçük bir kesir verir. Yani $\sqrt{11} - \sqrt{10} < \sqrt{10} - \sqrt{9}$.
:::

Bu örnek @fig:surd-graph ile gösterilen durumu açıklar. $\sqrt{n + 1} - \sqrt{n}$ adımları $n$ büyüdükçe küçülür, bu yüzden $y = \sqrt{x}$ grafiği gitgide daha yavaş yükselir.

::: check chk:surd-denominators
1. Paydaları rasyonel yapın: $\dfrac{10}{\sqrt{5}}$, $\dfrac{3}{2\sqrt{6}}$, $\dfrac{1}{\sqrt{12}}$.
2. $5 - 2\sqrt{3}$ sayısının eşleniğini yazın ve ikisinin çarpımını hesaplayın.
3. $\dfrac{2}{\sqrt{5} + 1}$ kesrinin paydasını rasyonel yapın.
:::
