---
title: Faiz formülü
source: content/S9-ratio-and-rate/08-simple-interest/02-interest-formula.md
source_hash: "220960ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai 2000 lirasını 4 yıl boyunca yıllık %5 faizle bankada bırakıyor. Banka ona her yıl 100 lira ödüyor. 4 yılda ona $4 \times 100 = 400$ lira öder. Bu tür faizin bir adı var.

::: definition def:sint-simple (Basit faiz) {lean="none: the name of a kind of interest; the proposition of this section states the formula"}
**Basit faiz**, yalnızca anapara üzerinden ödenen faizdir. Faiz her yıl aynıdır: anaparanın faiz oranıyla çarpımı.
:::

## İki adım

@fig:sint-chain içindeki resim iki adımı gösteriyor. Önce bir yıllık faizi bulun. Sonra onu yıl sayısıyla çarpın.

::: figure fig:sint-chain {fig=s9-sint-chain width=1}
Basit faiz iki adımda. 2000 liralık anapara çarpı $\tfrac{5}{100}$, 1 yıllık faiz olan 100 liradır. Bunun 4 katı, 4 yıllık faiz olan 400 liradır.
:::

İki adımı harflerle yazarsanız bir formül elde edersiniz. Anapara $P$, yıllık oran $\%r$, yıl cinsinden süre $t$ olsun.

::: proposition prop:sint-formula (Basit faiz)
Bir $P$ anaparası yıllık $\%r$ basit faiz oranıyla $t$ yıllığına ödünç veriliyor. O zaman faiz şudur:
$$I = P \times \frac{r}{100} \times t.$$
Sondaki tutar, yani anapara ile faiz birlikte, $A = P + I$ olur.
:::

::: proof
Bir yıllık faiz, $P$'nin $\%r$'sidir. @prop:pct-of uyarınca bu, $P \times \tfrac{r}{100}$ eder. Basit faiz her yıl aynıdır, bu yüzden $t$ yıllık faiz bunun $t$ katıdır: $P \times \tfrac{r}{100} \times t$. Sonda borç alan, anaparayı ve faizi geri öder, bu yüzden tutar $P + I$ olur.
:::

Mai için: $I = 2000 \times \tfrac{5}{100} \times 4 = 400$ lira ve $A = 2000 + 400 = 2400$ lira. Bu, @fig:sint-opening içindeki resmin son sütunudur.

::: example ex:sint-leo (Leo borcunu geri ödüyor)
Leo yıllık %8 basit faizle 3 yıllığına 500 lira borç alıyor. Toplam olarak ne kadar geri öder?

Faiz $I = 500 \times \tfrac{8}{100} \times 3 = 40 \times 3 = 120$ lira olur. Leo $A = 500 + 120 = 620$ lira geri öder.
:::

::: example ex:sint-half-rate (Buçuklu bir oran)
Bir kulüp 4000 lirayı yıllık %2.5 faizle 6 yıllığına bankaya yatırıyor. Basit faiz kaç liradır?

Bir yıllık faiz $4000 \times \tfrac{2.5}{100} = 100$ lira olur. 6 yıl için faiz $6 \times 100 = 600$ lira olur.
:::

## Süreyle ve anaparayla orantılı

Formül bir çarpımdır. Bu yüzden süre iki katına çıkar ve geri kalan aynı kalırsa faiz de iki katına çıkar. Anapara 3 katına çıkarsa faiz de 3 katına çıkar.

::: proposition prop:sint-proportional (Faiz süreyle orantılıdır)
Anapara ve faiz oranı sabitken $t$ yıllık basit faiz $k \times t$ olur. Burada $k = P \times \tfrac{r}{100}$, bir yıllık faizdir. Bu yüzden herhangi iki süreye ait faizler, sürelerle aynı [[ratio|orandadır]].
:::

::: proof
@prop:sint-formula uyarınca $I = \left(P \times \tfrac{r}{100}\right) \times t = k \times t$ olur. $t_1$ ve $t_2$ gibi iki süre için faizler $k \times t_1$ ve $k \times t_2$ olur. Bunların oranı olan $k \times t_1 : k \times t_2$, $t_1 : t_2$ oranına eşittir, çünkü bir oran iki terimi de $k$'ye bölünce değişmez.
:::

Aynı ispat, $k$ yerine $\tfrac{r}{100} \times t$ alınarak anapara için de, oran için de işler. Bu yüzden Bölüm 2 ve 5'teki gibi bir oran tablosu ya da bir [[double-number-line|çift sayı doğrusu]] ile basit faiz bulunabilir.

::: example ex:sint-table (Bilinen bir durumdan faiz)
Bir para 2 yılda 150 lira basit faiz kazanıyor. Aynı oranla 5 yılda ne kadar kazanır?

1 yılda $150 \div 2 = 75$ lira kazanır. 5 yılda $5 \times 75 = 375$ lira kazanır.
:::

::: pitfall pit:sint-amount-or-interest (Faiz mi, tutar mı?)
Bir problem faizi ya da tutarı sorabilir. Leo, 500 liranın %8 ile 3 yıllık faizini 120 lira buluyor. Soru toplam olarak ne kadar geri ödediğini soruyor ve o 120 lira diye cevap veriyor. Oysa anaparayı da geri öder: $500 + 120 = 620$ lira. Cevabı vermeden önce soruyu yeniden okuyun.
:::

::: check chk:sint-formula
1. Yıllık %4 ile 5 yıl boyunca 1500 liranın basit faizini ve sondaki tutarı bulun.
2. Yıllık %6 ile 2400 liralık bir borç 2 yıl sürüyor. Toplam olarak ne kadar geri ödenir?
3. 800 lira, 3 yılda 96 lira basit faiz kazanıyor. Aynı oranla 7 yılda ne kadar kazanır?
:::
