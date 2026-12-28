---
title: "Kuralların geçerliliği sürer"
source: content/S18-exponentials-and-logarithms/03-real-exponents/03-rexp-laws.md
source_hash: "3c4db1c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$b^x$ ifadesini gerçek $x$ için, sıralama kuralı doğru kalacak biçimde kurduk. Peki üs kuralları da doğru kalır mı? $2^{\sqrt{2}} \cdot 2^{\sqrt{2}}$ sayısı $2^{2\sqrt{2}}$ sayısına eşit midir? Bu kısımda S15'teki bütün kuralların gerçek üsler için de geçerli olduğunu, @sec:rexp-squeeze kısmındaki sıkıştırmanın aynısıyla ispatlayacağız.

## Gerçek üsler için sıralama kuralı

Sayı doğrusunun bir özelliğine ihtiyacımız var: birbirinden farklı iki gerçek sayının arasında her zaman bir rasyonel sayı vardır. $x < y$ için ikisinin tam ortasındaki $m = \frac{x + y}{2}$ sayısını alın ve $m$'nin ondalık yazılışını $k$ basamak sonra kesin. Kesilen sayı bir kesirdir ve $m$'den farkı $\frac{1}{10^k}$ sayısından küçüktür. $k$ yeterince büyükse bu sayı $x$ ile $y$ arasında kalır.

::: proposition prop:rexp-order-real (Gerçek üsler için sıralama kuralı)
$b > 1$ olsun ve $x < y$ gerçek sayılar olsun. O zaman $b^x < b^y$ olur.
:::

::: proof
$x < r < s < y$ olacak biçimde $r$ ve $s$ rasyonel sayılarını seçin. @def:rexp-real-power gereği $x \le r$ olduğundan $b^x \le b^r$ olur. Aynı biçimde $b^s \le b^y$ olur. @prop:rexp-order gereği $b^r < b^s$ olur. Hepsini birleştirirsek $b^x \le b^r < b^s \le b^y$ bulunur.
:::

Demek ki $b > 1$ için bütün gerçek sayılar üzerinde $x \mapsto b^x$ fonksiyonu artandır. Ayrıca her $x$ için $b^x > 0$ olur: $r \le x$ olan bir rasyonel $r$ için $b^x \ge b^r > 0$ olur.

## Çarpım kuralı

::: theorem thm:rexp-laws (Gerçek üsler için üs kuralları)
$a > 0$ ve $b > 0$ olsun, $x$ ve $y$ gerçek sayılar olsun. O zaman şu eşitlikler ve $\left(\frac{a}{b}\right)^x = \frac{a^x}{b^x}$ geçerlidir:
$$b^x \cdot b^y = b^{x + y}, \qquad \frac{b^x}{b^y} = b^{x - y}, \qquad \left(b^x\right)^y = b^{xy}, \qquad (ab)^x = a^x b^x.$$
:::

Birinci kuralı $b > 1$ için bütün ayrıntılarıyla, ikinci ve üçüncüyü onun ardından ispatlayacağız. Dördüncü kuralın aynı türden bir ispatı @exr:rexp-product-bases alıştırmasındadır. $0 < b < 1$ durumu, @sec:rexp-bases kısmındaki gibi $\frac{1}{b} > 1$ durumundan çıkar. Dördüncü kuralda tabanlardan biri 1'den büyük, öbürü küçük olabilir. Örneğin $a > 1 > b$ ve $ab > 1$ ise $a = (ab) \cdot \frac{1}{b}$ yazarız: $a^x = (ab)^x \cdot \left(\frac{1}{b}\right)^x$, yani $a^x b^x = (ab)^x$. Öbür durumlar da böyle çıkar. $a = \frac{a}{b} \cdot b$ yazınca $\left(\frac{a}{b}\right)^x = \frac{a^x}{b^x}$ bulunur.

::: proof
$\varepsilon$ küçük bir pozitif sayı olsun. Daha sonra belirleyeceğimiz bir $n$ doğal sayısı için $s - r \le \frac{1}{n}$ ve $s' - r' \le \frac{1}{n}$ olacak biçimde $r \le x \le s$ ve $r' \le y \le s'$ rasyonel sayılarını seçin. Tanım gereği şunlar vardır:
$$b^r \le b^x \le b^s \quad \text{ve} \quad b^{r'} \le b^y \le b^{s'}.$$
Bu sayıların hepsi pozitiftir, bu yüzden iki satırı çarpabiliriz: rasyonel üsler için kural gereği $b^{r + r'} \le b^x b^y \le b^{s + s'}$ olur. Ayrıca $r + r' \le x + y \le s + s'$ olduğundan sıralama kuralı gereği $b^{r + r'} \le b^{x + y} \le b^{s + s'}$ olur. Böylece hem $b^x b^y$ hem de $b^{x + y}$ sayıları, $b^{r + r'}$ ile $b^{s + s'}$ arasındaki aralıkta bulunur. Bu aralığın genişliği için şu eşitsizlik geçerlidir:
$$b^{s + s'} - b^{r + r'} = b^{r + r'}\left(b^{(s - r) + (s' - r')} - 1\right) \le b^{s + s'}\left(b^{2/n} - 1\right) \le b^{s + s'} \cdot \frac{b^2 - 1}{n},$$
burada sıralama kuralını ve $b^2$ tabanı için @prop:rexp-root-bound önermesini kullandık. Ayrıca $s + s' \le x + y + 2$ olduğundan $b^{s + s'}$ çarpanı belirli bir sayının altında kalır. Örneğin $t \ge x + y + 2$ olan bir $t$ doğal sayısı için $b^t$ sayısının altında kalır. Bu yüzden büyük $n$ için genişlik $\varepsilon$'dan küçüktür. Her küçük genişlikteki aralıklarda bulunan iki sayı, @sec:rexp-squeeze kısmındaki gibi eşittir. Demek ki $b^x b^y = b^{x + y}$ olur.
:::

@fig:rexp-product-squeeze ispatın fikrini gösterir: aynı küçük aralığa sıkışan iki sayı.

::: figure fig:rexp-product-squeeze {fig=s18-rexp-product-squeeze width=0.9}
$b = 2$ ve $x = y = \sqrt{2}$ için çarpım kuralının ispatı, bir ondalık basamakla. $2^{\sqrt{2}} \cdot 2^{\sqrt{2}}$ ve $2^{2\sqrt{2}}$ sayılarının ikisi de $2^{2.8}$ ile $2^{3.0}$ arasındadır. Daha çok ondalık basamakla aralık daralır ve her seferinde iki sayıyı da içinde tutar.
:::

Bölüm kuralı çarpım kuralından çıkar: $b^{x - y} \cdot b^y = b^x$ olduğundan $b^{x - y} = \frac{b^x}{b^y}$ olur. $x = 0$ için $b^{-y} = \frac{1}{b^y}$ elde edilir.

Kuvvetin kuvveti kuralı için $b > 1$ ve $x, y > 0$ olsun. Ana adım tabanların sıralamasıdır: $0 < u < v$ ve rasyonel $q > 0$ için $u^q < v^q$ olur. Bunu @exr:rexp-base-order alıştırmasında ispatlayacaksınız. $0 < r \le x \le s$ ve $0 < r' \le y \le s'$ rasyonel sayılarıyla, bu adım ve sıralama kuralı şunu verir:
$$b^{rr'} = \left(b^r\right)^{r'} \le \left(b^x\right)^{r'} \le \left(b^x\right)^y \le \left(b^x\right)^{s'} \le \left(b^s\right)^{s'} = b^{ss'}.$$
Ayrıca $rr' \le xy \le ss'$ olduğundan $b^{rr'} \le b^{xy} \le b^{ss'}$ olur. Aralık daha önceki gibi daralır, dolayısıyla $\left(b^x\right)^y = b^{xy}$ olur. $x$ ve $y$'nin öbür işaretleri $b^{-x} = \frac{1}{b^x}$ ile çıkar.

## Kuralları kullanmak

::: example ex:rexp-root-two-twice
$\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 2^{\sqrt{2} \cdot \sqrt{2}} = 2^2 = 4$. Burada irrasyonel bir üs iki kez uygulanınca bir doğal sayı elde edildi. @fig:rexp-two-steps iki adımı gösterir.
:::

::: figure fig:rexp-two-steps {fig=s18-rexp-two-steps width=0.85}
$\sqrt{2}$ üslü kuvveti art arda iki kez almak. Birinci adımda 2'den $2^{\sqrt{2}} \approx 2.665$ elde edilir. İkinci adım $2^{\sqrt{2}}$ sayısını $\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 2^2 = 4$ sayısına götürür.
:::

::: example ex:rexp-simplify
$a > 0$ için sadeleştirin:

(a) $3^{1 + \sqrt{5}} \cdot 3^{1 - \sqrt{5}} = 3^{(1 + \sqrt{5}) + (1 - \sqrt{5})} = 3^2 = 9$.

(b) $\dfrac{a^{\pi + 2}}{a^{\pi}} = a^{(\pi + 2) - \pi} = a^2$.

(c) $\left(a^{\sqrt{3}}\right)^{\sqrt{12}} = a^{\sqrt{36}} = a^6$.

(d) Tabanların çarpımı kuralıyla $2^{\sqrt{2}} \cdot 5^{\sqrt{2}} = 10^{\sqrt{2}}$ olur.
:::

::: pitfall pit:rexp-multiply-exponents (Toplamanız gerekirken çarpmak)
Eren şöyle yazıyor: $2^{\sqrt{2}} \cdot 2^{\sqrt{2}} = 2^{\sqrt{2} \cdot \sqrt{2}} = 2^2 = 4$. Oysa kuvvetlerin çarpımında üsler toplanır: $2^{\sqrt{2}} \cdot 2^{\sqrt{2}} = 2^{2\sqrt{2}} \approx 7.10$. Üsler yalnızca kuvvetin kuvvetinde çarpılır, @ex:rexp-root-two-twice örneğindeki gibi. Tam sayılarla yapılan bir kontrol hatayı yakalar: $2^3 \cdot 2^3 = 64$ eder, $2^9$ değil.
:::

::: check chk:rexp-laws
1. $5^{\sqrt{3}} \cdot 5^{2 - \sqrt{3}}$ ve $\left(7^{\sqrt{2}}\right)^{\sqrt{8}}$ ifadelerini sadeleştirin.
2. $\dfrac{4^{\pi}}{2^{\pi}}$ ifadesini tek bir kuvvet olarak yazın.
3. $\left(3^{\sqrt{2}}\right)^2$ sayısı $3^{\sqrt{2} + 2}$ sayısına mı, yoksa $3^{2\sqrt{2}}$ sayısına mı eşittir?
4. $\sqrt{2}$ ile $1.415$ arasında iki rasyonel sayı bulun.
:::
