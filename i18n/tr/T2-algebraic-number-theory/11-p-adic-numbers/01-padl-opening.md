---
title: "2'nin bir karekökü"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/01-padl-opening.md
source_hash: "41171fa7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her seferinde tek bir basamak

$x^2 \equiv 2 \pmod 7$ denkliğinin çözümleri $3$ ve $4$'tür. $3$'ü alıyor ve $49$ modülünde $3 + 7t$ biçiminde bir çözüm arıyoruz.
$$ (3 + 7t)^2 - 2 = 7 + 42t + 49t^2 \equiv 7(1 + 6t) \pmod{49} , $$
olduğundan $1 + 6t \equiv 0 \pmod 7$ gerekir. Demek ki $t = 1$ ve $x = 10$'dur. Sonraki adım aynı biçimde işler. Her adımda yeni basamak, katsayısı $7$ ile aralarında asal olan $2 \cdot 3$ olan bir doğrusal denkliğin çözümüdür. Demek ki her zaman tam olarak bir basamak vardır:

| Modül | Çözüm | $7$ tabanında |
| --- | --- | --- |
| $7$ | $3$ | $3$ |
| $7^2$ | $10$ | $3 + 1 \cdot 7$ |
| $7^3$ | $108$ | $3 + 1 \cdot 7 + 2 \cdot 7^2$ |
| $7^4$ | $2166$ | $3 + 1 \cdot 7 + 2 \cdot 7^2 + 6 \cdot 7^3$ |
| $7^5$ | $4567$ | $3 + 1 \cdot 7 + 2 \cdot 7^2 + 6 \cdot 7^3 + 1 \cdot 7^4$ |

T1 cildi bunu asal kuvvetleri modülünde polinomlar için yaptı (T1, @thm:zn-hensel). Orada her $7^k$ kuvvetinin kendi çözümü vardı. Şimdi bütün denklikleri çözen tek bir sayı istiyoruz.

Bunu, $\sqrt2$ gerçek sayısının $1$, $1.4$, $1.41$, $1.414$ ondalıklarıyla karşılaştırın. Bunların kareleri $2$'ye yaklaşır ve kendileri birbirine yaklaşır. Gerçek sayılar, böyle bir dizinin bir limiti olsun diye kuruldu. $x_1 = 3$, $x_2 = 10$, $x_3 = 108, \dots$ sayıları da, “yakın”, “$7$'nin yüksek bir kuvveti modülünde denk” demekse, aynı iki özelliğe sahiptir. $x_k^2 - 2$ sayısı $7^k$'ye bölünür, $x_{k + 1} - x_k$ de öyledir.

## 2'nin kuvvetlerinin bir toplamı

Başka bir eski bulmacanın cevabı da aynıdır. $1 + 2 + 4 + 8 + \cdots$ serisinin $s$ toplamı, $s = 1 + 2s$ olduğundan, $-1$ gibi görünür. Gerçek sayılar için bu saçmadır, çünkü $2^n - 1$ kısmi toplamları sınırsız büyür. Ama $2^n - 1$'in $-1$'den farkı $2^n$'dir. $2$'nin yüksek bir kuvvetini içeren sayılar küçükse kısmi toplamlar $-1$'e yakınsar (N3, @ex:ms-2-adic-series).

Demek ki her $p$ asalı için, büyük $k$ için $p^k$'nin küçük olduğu bir uzaklık istiyoruz. N3 onu [[p-adic-absolute-value|$p$-adik mutlak değerle]] tanımladı. $\mathbb{Q}$'yu [[p-adic-number|$p$-adik sayıların]] $\mathbb{Q}_p$ uzayına tamladı. $\mathbb{Q}_7$'de $3, 10, 108, 2166, \dots$ dizisinin, $\xi^2 = 2$ olan bir $\xi$ limiti vardır.

## Bölümün soruları

1. $\mathbb{Q}$ üzerinde bu türden başka uzaklıklar var mıdır (@sec:padl-absolute-values)?
2. $\mathbb{Q}_p$'nin elemanları neye benzer ve bir denklemin orada ne zaman bir kökü vardır (@sec:padl-field ve @sec:padl-hensel)?
3. $\mathbb{Q}_p$'deki çözümler $\mathbb{Z}$'deki ya da $\mathbb{Q}$'daki çözümler hakkında ne söyler (@sec:padl-series ve @sec:padl-local-global)?
4. Bir sayı cismi için $p$ asallarının yerini ne alır (@sec:padl-places)?

::: check chk:padl-opening
1. $7$ modülündeki öteki çözüm olan $4$ ile başlayın. $49$ ve $343$ modüllerinde onu devam ettiren çözümleri bulun.
2. $x^2 = 2$ ve $5$ asalı için neden bu türden hiçbir dizi yoktur?
3. $3$-adik uzaklıkta $1 + 3 + 9 + 27 + \cdots$ toplamı hangi rasyonel sayıdır?
:::
