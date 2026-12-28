---
title: Bir polinomun değerini hesaplamak
source: content/C1-numerical-analysis/01-floating-point/07-flp-horner.md
source_hash: "dc30dcb5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(x - 2)^9$ ifadesini binom teoremiyle açın:
$$ p(x) = x^9 - 18 x^8 + 144 x^7 - 672 x^6 + 2016 x^5 - 4032 x^4 + 5376 x^3 - 4608 x^2 + 2304 x - 512 . $$
Katsayılar kesin olarak saklanır. $x = 2.01$ noktasında çift duyarlık $-3.752 \cdot 10^{-12}$ verir, gerçek değer ise $10^{-18}$'dir. Bu kısım bir polinomun değerini bilinen en iyi yolla hesaplar, sonucun neden yine de yanlış olduğunu açıklar ve bunu programın bize söylemesini sağlar.

## Horner algoritması

$p(x) = a_0 + a_1 x + \dots + a_n x^n$ polinomunun katsayıları şöyle iç içe yazılabilir:
$$ p(x) = a_0 + x \Bigl( a_1 + x \bigl( a_2 + \dots + x (a_{n - 1} + x a_n) \cdots \bigr) \Bigr) . $$ {#eq:flp-nested}

::: definition def:flp-horner (Horner algoritması)
**Horner algoritması** (Horner's method), $p(x) = \sum_{i = 0}^{n} a_i x^{i}$ değerini
$$ q_n = a_n , \qquad q_i = x \, q_{i + 1} + a_i \quad (i = n - 1, \dots, 0) , $$ {#eq:flp-horner}
yinelemesiyle hesaplar ve $q_0 = p(x)$ değerini verir.
:::

::: lean def:flp-horner
:::

Bu algoritma $n$ çarpma ve $n$ toplama ister. Terimlerin toplamını $x^{i}$ kuvvetlerini adım adım üreterek hesaplamak ise $2n$ çarpma ister. A. Ostrowski 1954'te $n \le 4$ için, V. Pan 1966'da her $n$ için şunu ispatladı: toplama ve çarpmayla çalışan hiçbir yöntem her polinomun değerini $n$'den az çarpmayla hesaplayamaz [@knuth1997, Kısım 4.6.4].

::: example ex:flp-horner-hand (Elle Horner algoritması)
$p(x) = 2x^3 - 6x^2 + 2x - 1$ polinomunu $x = 3$ noktasında alın. O zaman $q_3 = 2$, $q_2 = 3 \cdot 2 - 6 = 0$, $q_1 = 3 \cdot 0 + 2 = 2$ ve $q_0 = 3 \cdot 2 - 1 = 5$ olur, yani $p(3) = 5$. $2, 0, 2$ sayıları polinom bölmesinin bölümünü verir: $p(x) = (x - 3)(2x^2 + 2) + 5$. Bu, sentetik bölmedir. Bölüm 2 onu bir kökü polinomdan ayırmak (deflasyon) için kullanır.
:::

Bir karşı örnek: $(x - 2)^9$ biçimi Horner algoritması değildir. $x = 2$ yakınında $x - 2$ çıkarması @lem:flp-sterbenz gereğince kesindir, bu yüzden bu biçimin bağıl hatası en fazla $\gamma_8$'dir. Açılmış biçim aynı fonksiyonu, Wilkinson polinomunun katsayıları gibi, daha kötü tanımlar.

## Horner algoritmasının geri hatası

::: theorem thm:flp-horner-backward (Horner algoritması geriye doğru kararlıdır)
$a_0, \dots, a_n$ ve $x$, $2nu < 1$ olmak üzere $F$'nin sayıları olsun. $\hat{q}_0$, @eq:flp-horner ile standart model altında hesaplanan $p(x)$ değeri olsun. O zaman
$$ \hat{q}_0 = \sum_{i = 0}^{n} a_i (1 + \theta_i) x^{i} , \qquad \lvert \theta_i \rvert \le \gamma_{2n} , $$ {#eq:flp-horner-backward}
ve dolayısıyla
$$ \lvert \hat{q}_0 - p(x) \rvert \le \gamma_{2n} \sum_{i = 0}^{n} \lvert a_i \rvert \lvert x \rvert^{i} . $$ {#eq:flp-horner-forward}
:::

::: proof
Her adımda iki yuvarlama yapılır: $\hat{q}_i = \bigl( x \hat{q}_{i + 1} (1 + \epsilon_i) + a_i \bigr)(1 + \delta_i)$, burada $\lvert \epsilon_i \rvert, \lvert \delta_i \rvert \le u$ ve $\hat{q}_n = a_n$. Yinelemeyi $i = n - 1$'den $0$'a kadar açın:
$$ \hat{q}_0 = \sum_{i = 0}^{n - 1} a_i x^{i} (1 + \delta_i) \prod_{j = 0}^{i - 1} (1 + \epsilon_j)(1 + \delta_j) + a_n x^{n} \prod_{j = 0}^{n - 1} (1 + \epsilon_j)(1 + \delta_j) . $$
$i < n$ için $a_i$ katsayısı $2i + 1 \le 2n - 1$ çarpan taşır, $a_n$ ise $2n$ çarpan taşır. @lem:nla-gamma gereğince her çarpım, $\lvert \theta_i \rvert \le \gamma_{2n}$ olmak üzere $1 + \theta_i$ biçimindedir. İleri sınır, üçgen eşitsizliğinden çıkar.
:::

::: lean thm:flp-horner-backward
:::

Demek ki hesaplanan değer, katsayıları en fazla $\gamma_{2n}$ kadar değiştirilmiş bir polinom için kesindir. Birleşik çarpma-toplama kullanılırsa bu sınır $\gamma_n$ olur. Katsayılardaki bağıl değişimler altında $p(x)$'in koşul sayısı
$$ \operatorname{cond}(p, x) = \frac{\sum_{i = 0}^{n} \lvert a_i x^{i} \rvert}{\lvert p(x) \rvert} , $$ {#eq:flp-cond-poly}
ifadesidir ve @eq:flp-horner-forward, @thm:flp-forward-backward içindeki kuralın kendisidir: bağıl hata en fazla $\gamma_{2n} \operatorname{cond}(p, x)$'tir. $(x - 2)^9$ için işaretler değişimli olduğundan toplam $(x + 2)^9$ olur ve $\operatorname{cond}(p, 2.01) = 401^9 \approx 2.7 \cdot 10^{23}$ bulunur. $u$ ile çarpılsa bile bu $3 \cdot 10^{7}$ eder, yani hiçbir basamağa güvenilemez.

## Yürüyen hata sınırı

@eq:flp-horner-forward sınırı program çalışmadan önce geçerlidir ve çoğu zaman $n$'ye yakın bir çarpanla kötümserdir. Yürüyen hata sınırı ise değerle birlikte, ortaya çıkan sayılardan hesaplanır [@higham2002, Kısım 5.1]. Modelin ikinci biçimi gereğince $t_i = \operatorname{fl}(x \hat{q}_{i + 1})$ için $t_i (1 + \epsilon_i) = x \hat{q}_{i + 1}$ ve $\hat{q}_i (1 + \delta_i) = t_i + a_i$ olur. Böylece
$$ \hat{q}_i = x \hat{q}_{i + 1} + a_i + f_i , \qquad f_i = -\epsilon_i t_i - \delta_i \hat{q}_i , \qquad \lvert f_i \rvert \le u \bigl( \lvert t_i \rvert + \lvert \hat{q}_i \rvert \bigr) . $$
$e_i = \hat{q}_i - q_i$ hataları $e_n = 0$ ve $e_i = x e_{i + 1} + f_i$ bağıntılarını sağlar, yani $e_0 = \sum_{i = 0}^{n - 1} x^{i} f_i$. Birinci mertebeye kadar $\lvert t_i \rvert \le \lvert x \rvert \lvert \hat{q}_{i + 1} \rvert$ alınırsa şu bulunur:
$$ \lvert \hat{q}_0 - p(x) \rvert \le u \Bigl( 2 \sum_{i = 0}^{n} \lvert \hat{q}_i \rvert \lvert x \rvert^{i} - \lvert \hat{q}_0 \rvert - \lvert \hat{q}_n \rvert \lvert x \rvert^{n} \Bigr) . $$ {#eq:flp-running}
Toplam, kendi Horner yinelemesiyle hesaplanır: $\mu_n = \lvert \hat{q}_n \rvert / 2$ ve $\mu_i = \lvert x \rvert \mu_{i + 1} + \lvert \hat{q}_i \rvert$. O zaman $2 \mu_0 - \lvert \hat{q}_0 \rvert$, @eq:flp-running içindeki parantezdir.

::: algorithm alg:flp-horner-running (Yürüyen hata sınırlı Horner algoritması)
1. $q \leftarrow a_n$, $\mu \leftarrow \lvert q \rvert / 2$
2. $i = n - 1, \dots, 0$ için
3. | $q \leftarrow x q + a_i$
4. | $\mu \leftarrow \lvert x \rvert \mu + \lvert q \rvert$
5. $q$ değerini ve $u (2 \mu - \lvert q \rvert)$ sınırını döndürün
:::

Bu sınır, $\mu$'nün yuvarlama hataları gibi $u^2$ mertebesindeki terimleri ihmal eder ve işi iki katına çıkarır. Go'da:

```go file=examples/C1/floating/horner.go region=horner
n := len(a) - 1
p = a[n]
mu := math.Abs(p) / 2
for i := n - 1; i >= 0; i-- {
    p = float64(p*x) + a[i] // float64(): no fused multiply-add
    mu = mu*math.Abs(x) + math.Abs(p)
}
bound = U * (2*mu - math.Abs(p))
return p, bound
```

`float64(p*x)` dönüşümü, Go'nun çarpımı ve toplamı birleştirmesini engeller, böylece basamaklar her işlemcide aynı olur. $(x - 2)^9$ için $x = 2.01$ noktasında Go örneği değeri, yürüyen sınırı ve gerçek değeri yazdırır:

```text
-3.752e-12 2.971e-11 1.000e-18
```

Değer yanlıştır ama program bunu bilir: sınır değerden büyüktür. Önsel sınır $\gamma_{18} \, 4.01^9 \approx 5.4 \cdot 10^{-10}$'dur ve yürüyen sınırın on sekiz katıdır. @fig:flp-horner içindeki resim, $2$ yakınındaki birçok noktayı gösterir.

::: figure fig:flp-horner {fig=c1-flp-horner width=0.9}
$(x - 2)^9$ polinomunun açılmış biçiminin, Horner algoritmasıyla çift duyarlıkta $[1.92, 2.08]$ aralığındaki 8000 noktada hesaplanan değerleri (noktalar), $10^{-10}$ biriminde. Gerçek eğri vurgu renginde çizilmiştir ve @alg:flp-horner-running yürüyen hata sınırının artısı ve eksisindeki ince çizgilerin arasındadır. Hesaplanan her değer bunların arasında kalır.
:::

Katlı bir kökün yakınında değerler, büyüklüğü yaklaşık $u \sum \lvert a_i x^{i} \rvert$ olan gürültüdür. Bölüm 2 bu gürültüyle Newton yönteminin doğruluk sınırı olarak karşılaşır ve bu yöntemi durdurmak için yürüyen sınırı kullanır.

::: pitfall pit:flp-power-form
Daha iyi bir biçim biliyorsanız bir polinomu tek terimli katsayılarıyla saklamayın. Çarpanlara ayrılmış biçimi tutun ya da Bölüm 3 ve 4'ün, bir aralıkta iyi koşullu olan tabanlarını kullanın.
:::

::: check chk:flp-horner
1. $p(x) = x^3 - 2x + 5$ polinomunun $x = -2$ noktasındaki değerini Horner algoritmasıyla hesaplayın ve $p$'nin $x + 2$'ye bölünmesinden çıkan bölümü yazın.
2. $n$ dereceli bir polinom için @eq:flp-horner kaç yuvarlama yapar?
3. $p(x) = 1 + x + x^2$ için $x = 1$ noktasında @eq:flp-cond-poly koşul sayısı $\operatorname{cond}(p, x)$ değerini bulun ve değeri açıklayın.
:::
