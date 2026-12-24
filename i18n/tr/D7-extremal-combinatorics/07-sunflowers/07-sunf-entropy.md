---
title: Entropinin dört kuralı
source: content/D7-extremal-combinatorics/07-sunflowers/07-sunf-entropy.md
source_hash: "785ce20f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Entropi

Entropi, rastgele bir küme hakkında onu görmeden önce ne kadar şey bilmediğimizi ölçer. Bir ailenin büyüklüğü hakkındaki bir soruyu tek tek noktalar hakkındaki sorulara çevirir. Bu kısımda ve bir sonrakinde bütün rastgele değişkenlerin sonlu sayıda değeri vardır.

::: definition def:sunf-entropy (Entropi ve koşullu entropi)
$X$ ve $Y$ aynı olasılık uzayı üzerinde rastgele değişkenler olsun. $X$'in *Shannon entropisi* şudur:
$$ H(X) = \sum_x \mathbb{P}(X = x) \, \log_2 \frac{1}{\mathbb{P}(X = x)} , $$
burada $x$, $\mathbb{P}(X = x) > 0$ olan değerler üzerinde değişir. $\mathbb{P}(Y = y) > 0$ olan bir $y$ değeri için $H(X \mid Y = y)$, $X$'in $Y = y$ verildiğindeki koşullu dağılımdaki entropisi olsun. $Y$ verildiğinde $X$'in *koşullu entropisi* şu ortalamadır:
$$ H(X \mid Y) = \sum_y \mathbb{P}(Y = y) \, H(X \mid Y = y) . $$
:::

Entropi yalnızca olasılıklara bağlıdır, değerlerin adlarına bağlı değildir. $X$ yalnızca iki değer alıyorsa ve bunların olasılıkları $x$ ve $1 - x$ ise $H(X) = h(x)$ olur. Buradaki fonksiyon şudur:
$$ h(x) = - x \log_2 x - (1 - x) \log_2 (1 - x) \quad (0 < x < 1) , \qquad h(0) = h(1) = 0 . $$ {#eq:sunf-binary}
Bu fonksiyon $[0, 1]$ üzerinde süreklidir, $\frac 12$'e göre simetriktir ve $[0, \frac 12]$ üzerinde artandır, çünkü $h'(x) = \log_2 \frac{1-x}{x}$. En büyük değeri $h(\frac 12) = 1$'dir. @fig:sunf-entropy bu fonksiyonu gösteriyor.

::: figure fig:sunf-entropy {fig=d7-sunf-entropy width=1}
$h$ fonksiyonu. Bir nokta rastgele bir kümede $x$ olasılıkla bulunmuyorsa, kümenin iki bağımsız kopyasının birleşiminde $x^2$ olasılıkla bulunmaz. (a) $x = 0.8$ için değer $h(0.8) = 0.722$'den $h(0.64) = 0.943$'e çıkar. (b) $x = 0.4$ için değer $h(0.4) = 0.971$'den $h(0.16) = 0.634$'e iner.
:::

Birden çok değişken için $H(X, Y)$, $(X, Y)$ ikilisinin entropisidir ve $H(X \mid Y, Z)$, koşulun $(Y, Z)$ ikilisi olduğu anlamına gelir.

::: proposition prop:sunf-entropy-rules (Dört kural)
$X$, $Y$, $X_1, \dots, X_n$ sonlu sayıda değeri olan rastgele değişkenler olsun.

1. $X$ pozitif olasılıkla $m$ değer alıyorsa $0 \le H(X) \le \log_2 m$ olur. $H(X) = 0$ eşitliği yalnızca $m = 1$ için, $H(X) = \log_2 m$ eşitliği ise yalnızca $m$ değerin hepsinin olasılığı aynıysa geçerlidir.
2. $H(X, Y) = H(Y) + H(X \mid Y)$ ve dolayısıyla
$$ H(X_1, \dots, X_n) = \sum_{i=1}^n H(X_i \mid X_1, \dots, X_{i-1}) . $$ {#eq:sunf-chain}
3. $H(X \mid Y) \le H(X)$ ve $X$ ile $Y$ bağımsızsa eşitlik geçerlidir.
4. $Y$'nin değerleri üzerindeki her $g$ fonksiyonu için $H(X \mid Y) \le H(X \mid g(Y))$.
:::

$i = 1$ için @eq:sunf-chain içindeki terimin koşulu yoktur ve bu terim $H(X_1)$ anlamına gelir. Kural 2, *zincir kuralı*dır. Kural 3 ve 4, daha fazla bilginin ortalamada entropiyi artırmadığını söyler.

::: proof
$t > 0$ için $\log_2 t \le \frac{t - 1}{\ln 2}$ eşitsizliğini kullanırız; eşitlik yalnızca $t = 1$ için geçerlidir. Burada $\ln$ doğal logaritmadır. $p(x) = \mathbb{P}(X = x)$, $p(y) = \mathbb{P}(Y = y)$ ve $p(x, y) = \mathbb{P}(X = x, Y = y)$ yazarız. Bütün toplamlar pozitif olasılıklı değerler üzerinden alınır.

*Kural 1.* $H(X)$'in bütün terimleri en az 0'dır ve bir terim yalnızca $p(x) = 1$ için 0 olur. Üst sınır için
$$ H(X) - \log_2 m = \sum_x p(x) \log_2 \frac{1}{m \, p(x)} \le \frac{1}{\ln 2} \sum_x \Big( \frac 1m - p(x) \Big) = 0 , $$
ve eşitlik yalnızca bütün $x$ değerleri için $m \, p(x) = 1$ ise geçerlidir.

*Kural 2.* $p(x, y) = p(y) \, \mathbb{P}(X = x \mid Y = y)$ eşitliği vardır. Her iki tarafın çarpmaya göre tersinin $\log_2$ değerini alın, $p(x, y)$ ile çarpın ve bütün ikililer üzerinden toplayın. İlk kısım $\sum_y p(y) \log_2 \frac{1}{p(y)} = H(Y)$ verir, ikincisi ise $H(X \mid Y)$ verir. $n$ değişken için formül, $X = X_n$ ve $Y = (X_1, \dots, X_{n-1})$ alınarak tümevarımla elde edilir.

*Kural 3.* Kural 2 gereğince $H(X \mid Y) = \sum p(x, y) \log_2 \frac{p(y)}{p(x, y)}$ ve $H(X) = \sum p(x, y) \log_2 \frac{1}{p(x)}$ olur. Dolayısıyla
$$ H(X \mid Y) - H(X) = \sum_{x, y} p(x, y) \log_2 \frac{p(x) \, p(y)}{p(x, y)} \le \frac{1}{\ln 2} \sum_{x, y} \big( p(x) \, p(y) - p(x, y) \big) \le 0 . $$
Son toplam $p(x, y) > 0$ olan ikililer üzerinden alınır. $p(x) p(y)$ çarpımlarının bu ikililer üzerinden toplamı en çok 1'dir ve $p(x, y)$ sayılarının toplamı 1'dir. Bağımsız $X$ ve $Y$ için bütün logaritmalar 0'dır.

*Kural 4.* $z$, $g(Y)$'nin pozitif olasılıklı bir değeri olsun ve Kural 3'ü $g(Y) = z$ verildiğindeki koşullu dağılımda uygulayın. $g(y) = z$ için $Y = y$ koşulu $g(Y) = z$ koşulunu içerir. Dolayısıyla
$$ \sum_{y : \, g(y) = z} \mathbb{P}(Y = y \mid g(Y) = z) \, H(X \mid Y = y) \le H(X \mid g(Y) = z) . $$
$\mathbb{P}(g(Y) = z)$ ile çarpın ve bütün $z$ değerleri üzerinden toplayın.
:::

::: example ex:sunf-entropy (Üç küme)
$A$, her birinin olasılığı $\frac 13$ olmak üzere $\emptyset$, $\{1\}$, $\{1, 2\}$ ailesinin rastgele bir üyesi olsun. O zaman $H(A) = \log_2 3 = 1.585$ olur. Şimdi önce 1 noktasını, sonra 2 noktasını soralım. $i \in A$ ise $A_i = 1$, aksi hâlde $A_i = 0$ olsun. $\mathbb{P}(A_1 = 1) = \frac 23$ olduğundan $H(A_1) = h(\frac 23) = 0.918$ olur. $A_1 = 0$ ise $A_2 = 0$ olur ve belirsiz bir şey kalmaz. $A_1 = 1$ ise $A_2$ aynı olasılıkla 0 ya da 1'dir ve entropi 1'dir. Dolayısıyla $H(A_2 \mid A_1) = \frac 13 \cdot 0 + \frac 23 \cdot 1 = 0.667$. Toplam, zincir kuralının söylediği gibi $1.585$'tir.
:::

::: pitfall pit:sunf-entropy-value (Koşulun bir değeri entropiyi artırabilir)
Kural 3, $Y$'nin bütün değerleri üzerinden alınan ortalama hakkındadır. Tek bir değer için yanlış olabilir. Hilesiz bir $Y$ madenî parası atın. Tura gelirse $X$, ikinci bir hilesiz paranın sonucu, yani 0 ya da 1 olsun. Yazı gelirse $X = 0$ olsun. O zaman $\mathbb{P}(X = 1) = \frac 14$ ve $H(X) = h(\frac 14) = 0.811$ olur. Ama $H(X \mid Y = \text{tura}) = 1$ daha büyüktür. Ortalama $H(X \mid Y) = \frac 12$'dir.
:::

## Aileler ve entropi

Bir $\mathcal{F}$ ailesinin düzgün dağılımlı rastgele bir üyesinin entropisi $\log_2 \lvert \mathcal{F} \rvert$'dir. Entropi işte böyle sayar.

::: proposition prop:sunf-entropy-count (Sıklıklar büyüklüğü sınırlar)
$\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan boş olmayan bir aile olsun ve $p_i$, bu ailenin üyeleri içinde $i$'yi içerenlerin oranı olsun. O zaman $\log_2 \lvert \mathcal{F} \rvert \le h(p_1) + \dots + h(p_n)$ olur.
:::

::: proof
$A$, $\mathcal{F}$'nin düzgün dağılımlı rastgele bir üyesi olsun ve $A_i$, @ex:sunf-entropy içindeki gibi olsun. $A$ kümesi ile $(A_1, \dots, A_n)$ listesi birbirini belirler. Kural 1, 2 ve 3 gereğince
$$ \log_2 \lvert \mathcal{F} \rvert = H(A_1, \dots, A_n) = \sum_{i=1}^n H(A_i \mid A_1, \dots, A_{i-1}) \le \sum_{i=1}^n H(A_i) = \sum_{i=1}^n h(p_i) . $$
:::

::: example ex:sunf-binomial-sum (Binom katsayılarının bir toplamı)
$0 \le \alpha \le \frac 12$ olsun ve $\mathcal{F}$, $[n]$'nin en çok $\alpha n$ noktalı bütün alt kümelerinin ailesi olsun. Simetri gereği bütün $p_i$ sayıları eşittir. Toplamları bir üyenin ortalama büyüklüğüdür ve bu en çok $\alpha n$'dir. Dolayısıyla $p_i \le \alpha$ ve $h(p_i) \le h(\alpha)$ olur. Şunu elde ederiz:
$$ \sum_{0 \le a \le \alpha n} \binom na \le 2^{h(\alpha) n} . $$
$\alpha = \frac 13$ için $h(\frac 13) = \log_2 3 - \frac 23 = 0.918\ldots$ olur. Bu, @prop:sunf-cube ispatının Adım 2'sindeki sınırdır.
:::

::: check chk:sunf-entropy
1. Hilesiz bir zar $X$ gösteriyor. $X$ çift ise $Y$ 0, $X$ tek ise 1 olsun. $H(X)$, $H(Y)$ ve $H(X \mid Y)$ değerlerini bulun.
2. Ne zaman $H(X \mid Y) = 0$ olur?
3. $\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir aile olsun; $n \ge 1$ ve $\lvert \mathcal{F} \rvert \ge 2^{n/2}$ olsun. Üyelerin en az $\%11$'inde bulunan bir nokta olduğunu gösterin. ($h(0.11) < 0.5$ olduğunu biliyoruz.)
:::
