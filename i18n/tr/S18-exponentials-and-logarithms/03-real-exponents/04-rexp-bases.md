---
title: "Hangi tabanlar?"
source: content/S18-exponentials-and-logarithms/03-real-exponents/04-rexp-bases.md
source_hash: "eef3ec63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar taban 1'den büyüktü. Bu kısımda her pozitif tabana izin vereceğiz ve kitabın neden negatif bir $b$ tabanı ile tam sayı olmayan bir $x$ üssü için $b^x$ kuvvetini tanımlamadığını açıklayacağız.

## 1 tabanı ve 1'den küçük tabanlar

1 tabanında sıkıştıracak bir şey yoktur: 1'in her rasyonel kuvveti 1'dir, bu yüzden her gerçek $x$ için $1^x = 1$ alırız.

$0 < b < 1$ olan bir $b$ tabanı için $\frac{1}{b}$ sayısı 1'den büyüktür, bu yüzden $\left(\frac{1}{b}\right)^x$ ifadesinin zaten bir anlamı vardır. Üs kuralları bize $b^x$ ifadesinin ne olması gerektiğini söyler.

::: definition def:rexp-small-base (0 ile 1 arasında bir taban)
$0 < b < 1$ olsun ve $x$ bir gerçek sayı olsun. $b^x$ kuvvetini $b^x = \left(\dfrac{1}{b}\right)^{-x}$ eşitliğiyle tanımlarız.
:::

Rasyonel bir $x$ için bu eski kuvvettir, çünkü rasyonel üslerde $b^r = \left(\frac{1}{b}\right)^{-r}$ eşitliği geçerlidir. @thm:rexp-laws teoremindeki kurallar da geçerli kalır: örneğin $b^x b^y = \left(\frac{1}{b}\right)^{-x}\left(\frac{1}{b}\right)^{-y} = \left(\frac{1}{b}\right)^{-x-y} = b^{x+y}$ olur. Sıralama kuralı tersine döner, tıpkı @prop:rexp-order-small önermesindeki gibi: $0 < b < 1$ ve $x < y$ için $b^x > b^y$ buluruz.

::: example ex:rexp-half-root-two
$\left(\frac{1}{2}\right)^{\sqrt{2}} = 2^{-\sqrt{2}} = \dfrac{1}{2^{\sqrt{2}}} \approx \dfrac{1}{2.665} \approx 0.375$.
:::

@fig:rexp-bases, 3, 2, 1, $\frac{1}{2}$ ve $\frac{1}{3}$ tabanları için grafikleri gösterir. Hepsi $(0, 1)$ noktasından geçer, çünkü $b^0 = 1$'dir. $\frac{1}{b}$ tabanının grafiği, $b$ tabanının grafiğinin $y$ eksenine göre yansımasıdır, çünkü $\left(\frac{1}{b}\right)^x = b^{-x}$'tir. Bölüm 4 bu grafikleri fonksiyon olarak inceler.

::: figure fig:rexp-bases {fig=s18-rexp-bases width=0.8}
$b = 3$, 2, 1, $\frac{1}{2}$ ve $\frac{1}{3}$ için $y = b^x$ grafikleri. Hepsi $(0, 1)$ noktasından geçer. $2$ ve $\frac{1}{2}$ için grafikler $y$ eksenine göre birbirinin yansımasıdır, $3$ ve $\frac{1}{3}$ için grafikler de öyledir.
:::

## 0 tabanı

$x > 0$ için $0^x = 0$ almak doğaldır. $x < 0$ için kuvvet $\frac{1}{0^{-x}} = \frac{1}{0}$ olurdu ve bu ifade tanımsızdır. $0^0$ ifadesi ayrı bir konudur; S15'te onu tanımlamadık. Bu kitapta $b^x$ ifadesinin tabanı her zaman pozitiftir, bu yüzden 0 tabanı karşımıza çıkmaz.

## Negatif tabanlar

Tam sayı üslerde negatif taban sorun çıkarmaz: $(-2)^3 = -8$ ve $(-2)^{-2} = \frac{1}{4}$. Sorun kesirlerle başlar. Bölüm 2'de $(-8)^{1/3}$ ve $(-8)^{2/6}$ örneğini gördük. $-8$'in küpkökü $-2$'dir, ama $(-8)^{2/6}$ ifadesi $\sqrt[6]{(-8)^2} = \sqrt[6]{64}$ diye okunursa $2$ olur. Aynı üssün iki yazılışı, $\frac{1}{3} = \frac{2}{6}$, iki farklı değer verir.

Yalnızca en sade biçimde yazılmış, paydası tek sayı olan kesirleri kullansak bile, yani negatif bir sayının derecesi tek sayı olan kökünün var olduğu durumda bile, noktalar bir eğri oluşturmaz. @fig:rexp-negative, $q \le 9$ tek sayıları için $\left(\frac{p}{q}, (-2)^{p/q}\right)$ noktalarını gösterir. Payı çift olan bir kesir pozitif bir kuvvet, payı tek olan bir kesir negatif bir kuvvet verir. Her üssün yakınında iki türden de noktalar vardır: eksenin yukarısında yaklaşık $2^x$, aşağısında yaklaşık $-2^x$.

::: figure fig:rexp-negative {fig=s18-rexp-negative width=0.85}
0 ile 2 arasında, en sade biçimdeki $\frac{p}{q}$ kesirleri için $q = 1, 3, 5, 7, 9$ olmak üzere $\left(\frac{p}{q}, (-2)^{p/q}\right)$ noktaları. Payı çift olan kesirlerin noktaları içi doludur ve eksenin yukarısındadır. Payı tek olanların noktaları içi boştur ve eksenin aşağısındadır. Kesikli eğriler $y = 2^x$ ve $y = -2^x$ eğrileridir.
:::

Yani $(-2)^{\sqrt{2}}$ için sıkıştırma yoktur: $\sqrt{2}$ üssüne yakın kuvvetler tek bir sayıya yaklaşmaz. Üs kuralları, bir satırlık bir ispatla ikinci bir neden verir.

::: proposition prop:rexp-no-negative (Negatif tabanda her üs için gerçek sayı bir kuvvet yoktur)
$c^2 = -2$ olan bir $c$ gerçek sayısı yoktur. Bu yüzden $(-2)^{1/2}$ için gerçek sayı olarak verilebilecek hiçbir anlam $\left(b^x\right)^y = b^{xy}$ kuralına uyamaz, çünkü bu kural $\left((-2)^{1/2}\right)^2 = (-2)^1 = -2$ sonucunu verirdi.
:::

::: proof
Her gerçek $c$ sayısı için $c^2 = c \cdot c$, aynı işaretli iki sayının çarpımıdır ya da 0'dır, bu yüzden $c^2 \ge 0$ olur. Ama $-2 < 0$ olur.
:::

::: pitfall pit:rexp-calculator (Hesap makinesi her zaman haklıdır)
Kim, hesap makinesine $(-8)^{\wedge}(1/3)$ yazar. Bazı makineler $-2$, bazıları hata, bazıları da içinde $i$ olan bir sayı verir. Sonra $(-8)^2$ sayısının altıncı kökünü hesaplar ve 2 bulur. Hesap makinesi bozuk değildir. Kesirli üslü kuvvetler pozitif bir taban ister. $-8$'in küpkökü için $\sqrt[3]{-8} = -2$ yazın ve Bölüm 2'deki derecesi tek sayı olan köklerin kurallarını kullanın.
:::

Bundan sonra gerçek üslü bir kuvvetin tabanı pozitif bir sayıdır. Sonuç her zaman pozitiftir: her $b > 0$ ve her gerçek $x$ için $b^x > 0$ olur.

::: check chk:rexp-bases
1. $\left(\frac{1}{3}\right)^{\pi}$ sayısını 3'ün bir kuvveti olarak yazın ve $\left(\frac{1}{3}\right)^{3}$ sayısından büyük mü küçük mü olduğuna karar verin.
2. $(0, 1)$, $(1, 2)$ ve $(-1, 2)$ noktalarından hangileri $y = \left(\frac{1}{2}\right)^x$ grafiği üzerindedir?
3. $\sqrt[3]{-2}$, $\left(\sqrt[3]{-2}\right)^2$ ve $\left(\sqrt[3]{-2}\right)^3$ sayılarını hesaplayın. Bunlar eksenin yukarısında mı, aşağısında mı?
4. Kitap neden $(-3)^{\sqrt{2}}$ ifadesini tanımlamaz?
:::
