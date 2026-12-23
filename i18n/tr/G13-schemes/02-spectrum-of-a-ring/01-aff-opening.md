---
title: "Fonksiyon olarak bir sayı"
source: content/G13-schemes/02-spectrum-of-a-ring/01-aff-opening.md
source_hash: "67fe5410"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerler ve sıfırlar

$f \in \mathbb{C}[t]$ bir polinom ve $a \in \mathbb{C}$ olsun. $t - a$ ile bölme $f = (t - a)q + f(a)$ verir. Demek ki $f(a)$ değeri $f$'nin kalanıdır, başka bir deyişle $f$'nin $\mathbb{C}[t]/(t - a) \cong \mathbb{C}$ cismindeki sınıfıdır. Bunu $\mathbb{Z}$ halkası için taklit ederiz. Asal sayılar $t - a$ polinomlarının yerini alır ve bir $n$ sayısının $p$ asalındaki *değeri*, $n$'nin $\mathbb{F}_p = \mathbb{Z}/p$ cismindeki sınıfıdır. $n = 90$ için şunu elde ederiz:

| $p$ asalı | 2 | 3 | 5 | 7 | 11 | 13 | 17 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $90$'ın $\mathbb{F}_p$'deki değeri | 0 | 0 | 0 | 6 | 2 | 12 | 5 |

$\mathbb{Z} \to \mathbb{F}_p$ bir halka homomorfizması olduğundan, sayıların toplamları ve çarpımları değerlerin toplamlarını ve çarpımlarını verir. Bir polinomun yalnızca sonlu sayıda kökü olduğu gibi, bir $n \ne 0$ sayısının da yalnızca sonlu sayıda sıfırı, yani asal çarpanları vardır. Farklı noktalardaki değerler farklı cisimlerdedir, dolayısıyla $90$'ın $7$'deki ve $11$'deki değerinin aynı olup olmadığını soramayız. Ama her noktada değerin $0$ olup olmadığını sorabiliriz.

$(t - a)^m$ bir $f$ polinomunu böldüğünde ve $(t - a)^{m + 1}$ bölmediğinde, $f$'nin $a$'da $m$ mertebeli bir sıfırı vardır. Aynı biçimde $90$'ın $3$ asalında $2$ mertebeli bir sıfırı vardır. $90$'ın $3$'teki değeri bunu gösteremez. $90$'ın $\mathbb{Z}/9$'daki sınıfı da $0$'dır, $\mathbb{Z}/27$'deki sınıfı ise $9 \ne 0$'dır. Demek ki daha ince $\mathbb{Z}/3^m$ halkaları, @sec:lrs-opening kısmında $k[x]/(x^2)$ halkasının yaptığı gibi, değerin unuttuğunu tutar.

## Kutuplar

$\frac{t - 7}{(t - 2)^2(t - 3)}$ gibi bir rasyonel fonksiyon, $2$ ve $3$ kutuplarının dışında bir fonksiyondur.
$$ \frac{7}{12} = \frac{7}{2^2 \cdot 3} $$
rasyonel sayısının $7$'de $1$ mertebeli bir sıfırı, $2$'de $2$ mertebeli bir kutbu ve $3$'te $1$ mertebeli bir kutbu vardır. Her $p \ne 2, 3$ asalında $12$ sayısı $\mathbb{F}_p$'nin bir tersinir elemanıdır, dolayısıyla $7/12$'nin orada bir değeri vardır. $5$'te $7 = 2$ ve $12 = 2$'dir, dolayısıyla değer $1$'dir. $11$'deki değer $7/1 = 7$'dir.

Hangi rasyonel sayıların $2$ ve $3$ dışında kutbu yoktur? Bunlar $a \in \mathbb{Z}$ olmak üzere $a/(2^i 3^j)$ sayılarıdır ve her birini, paydası $6$'nın bir kuvveti olacak biçimde yazabiliriz. $\mathbb{Z}[1/6]$ halkasını oluştururlar. Bu, $\mathbb{Z}$'nin $6$'nın kuvvetlerindeki yerelleştirmesidir; $12$'nin ya da $18$'in kuvvetlerindeki yerelleştirmesi de budur. Üç sayının da sıfırları aynıdır: $2$ ve $3$. Demek ki fonksiyonlar halkası açık kümeye bağlıdır, onu betimlemek için seçtiğimiz sayıya değil.

## Ne kurmamız gerekiyor

Bir nokta daha vardır. $\mathbb{Q}$ cismi de bir değerler cismidir: $\mathbb{Z} \to \mathbb{Q}$ homomorfizması $90$ sayısına $90$ değerini verir. Çekirdeği $(0)$ asal idealidir. Bu yüzden nokta olarak bütün asal idealleri alırız ve uzay, A7'den bildiğiniz $\operatorname{Spec}\mathbb{Z}$'dir. Eksik olan, $\mathbb{Z}$ için ve başka her halka için, bu uzayın açık kümeleri üzerindeki fonksiyonlardır.

::: check chk:aff-opening
1. $100$'ün sıfırlarını mertebeleriyle ve $100$'ün $3$'teki ve $7$'deki değerlerini bulun.
2. $45/14$'ün sıfırlarını ve kutuplarını mertebeleriyle ve $11$'deki değerini bulun.
3. İki sayının $2$, $3$ ve $5$'teki değerleri aynıdır. Onlar hakkında ne söyleyebilirsiniz? Bütün asallardaki değerleri aynıysa ne söyleyebilirsiniz?
:::
