---
title: "$x^2 - x + 1$ polinomunun bir kökü"
source: content/A7-commutative-algebra/05-integral-extensions/01-intx-opening.md
source_hash: "84fc7399"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A4, @def:idom-norm tanımındaki $N(a + b\sqrt d) = a^2 - db^2$ normuyla birlikte @def:idom-quadratic-ring tanımındaki $\mathbb{Z}[\sqrt d]$ kuadratik tam sayılar halkalarını inceledi. $d = -3$ için $\mathbb{Z}[\sqrt{-3}]$ halkasında iki çarpanlara ayrılış vardır:
$$ 4 = 2 \cdot 2 = (1 + \sqrt{-3})(1 - \sqrt{-3}) $$ {#eq:intx-four}
Bunlar, A4, @sec:ufd-failure kısmının gösterdiği gibi, indirgenemez elemanlara ayrılışlardır. A4, @rem:idom-other-rings daha iyi bir halkaya işaret etmişti. Şunu koyun:
$$ \omega = \frac{1 + \sqrt{-3}}{2} , \qquad \omega^2 = \frac{1 + 2\sqrt{-3} - 3}{4} = \omega - 1 . $$ {#eq:intx-omega}
Demek ki $\omega$, $x^2 - x + 1$'in bir köküdür. A4 bunun yerine $x^2 + x + 1$'in $(-1 + \sqrt{-3})/2 = \omega - 1$ kökünü kullandı ve ikisi de aynı halkayı verir.

## $\omega$ neden bir tam sayı gibi davranır

$\omega^2 = \omega - 1$ bağıntısı, $\omega$'nın her kuvvetini $a$ ve $b$ tam sayılarıyla $a + b\omega$ olarak yeniden yazmamızı sağlar. Demek ki $\omega$'nın tam sayı katsayılı polinomlarının $\mathbb{Z}[\omega]$ halkası bu sayıların kümesidir; bu, düzlemde bir kafestir (@fig:intx-opening). Değişmeli grup olarak onu $1$ ve $\omega$ üretir. $\bar\omega = 1 - \omega$ eşleniği $\omega + \bar\omega = 1$ ve $\omega\bar\omega = 1$ eşitliklerini sağlar, dolayısıyla
$$ N(a + b\omega) = (a + b\omega)(a + b\bar\omega) = a^2 + ab + b^2 $$
bir tam sayıdır. $\mathbb{Z}[\omega]$ içinde @eq:intx-four eşitliğindeki iki çarpanlara ayrılış tek bir çarpanlara ayrılış olur. Gerçekten $1 + \sqrt{-3} = 2\omega$ ve $1 - \sqrt{-3} = 2\bar\omega$ olur ve $\omega$, tersi $\bar\omega$ olan tersinir bir elemandır. Demek ki $(1 + \sqrt{-3})(1 - \sqrt{-3}) = 2 \cdot 2 \cdot \omega\bar\omega$, tersinir elemanlarla değiştirilmiş $2 \cdot 2$ çarpanlara ayrılışıdır. A4, @exr:ufd-eisenstein-integers, $\mathbb{Z}[\omega]$'nın bir Öklid bölgesi olduğunu gösterir, dolayısıyla onda tek türlü çarpanlama vardır.

$\tfrac12$ sayısı farklıdır. $2^{-k}$ kuvvetlerinin paydaları büyür ve bunların $\mathbb{Q}$ içinde ürettiği alt grup sonlu üreteçli değildir. Fark baş katsayıdadır. $\omega$ sayısı, baş katsayısı $1$ olan bir polinomun köküdür, $\tfrac12$ ise $2x - 1$'in bir köküdür ve @sec:intx-closure onun tam sayı katsayılı hiçbir monik polinomun kökü olmadığını gösterir.

## Sayı cisimlerinin tam sayıları

Bir sayı cismi, $\mathbb{Q}$'nun sonlu bir $K$ genişlemesidir. Dedekind onun tam sayıları olarak, $K$'nin, katsayıları tam sayılar olan monik polinomların kökleri olan sayılarını aldı [@dedekind1871]. $\mathbb{Q}(\sqrt{-3})$ içinde bunlar, yalnızca $a + b\sqrt{-3}$ sayıları değil, $a + b\omega$ sayılarıdır. $\mathbb{Q}(\sqrt{-5})$ içinde ise $a + b\sqrt{-5}$ sayılarıdır ve A4 orada tek türlü çarpanlamanın geçersiz olduğunu gösterdi. Dedekind'in idealleri onu her sayı cismi için yeniden kurar; bu, Bölüm 10'un bir konusudur.

Bu bölüm, $\mathbb{Z} \subseteq K$ yerine herhangi bir $A \subseteq B$ halka çiftiyle çalışır. Halkalar, bu kitabın her yerinde olduğu gibi, $1$ elemanlı ve değişmelidir. @sec:intx-integral tam elemanları tanımlar ve bunların bir halka oluşturduğunu ispatlar. @sec:intx-closure, $\mathbb{Z}$'nin her kuadratik cisim içindeki tam kapanışını bulur. @sec:intx-going-up ve @sec:intx-going-down, $B$'nin asallarını $A$'nınkilerle karşılaştırır ve @sec:intx-gaussian sonuçları $\mathbb{Z} \subset \mathbb{Z}[i]$ için okur. @sec:intx-finite, tam kapalı bir Noether bölgesinin sonlu ayrılabilir bir genişlemedeki tam kapanışının sonlu bir modül olduğunu ispatlamak için iz formunu kullanır.

::: check chk:intx-opening
1. $\omega^3 = -1$ olduğunu gösterin ve $\omega^5$'i $a + b\omega$ olarak yazın.
2. $(1 + \sqrt 5)/2$ kökü olan, katsayıları tam sayılar olan monik bir polinom bulun.
3. $7$'yi, $\mathbb{Z}[\omega]$'nın normu $7$ olan iki elemanının bir çarpımı olarak yazın.
:::
