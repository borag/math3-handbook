---
title: Analizin temel teoremi
source: content/N1-calculus/11-fundamental-theorem-calculus/index.md
source_hash: "6b141414"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7 türevi fark bölümlerinin limiti olarak, Bölüm 10 ise integrali alt ve üst toplamlar arasındaki bir sayı olarak tanımladı. Bu iki tanımın ortak hiçbir yanı yok. Biri bir noktadaki eğim, öteki bir aralık üzerindeki alan hakkındadır. Analizin temel teoremi, bu iki işlemin birbirini geri aldığını söyler. Bu, okuldan bilinen kuralı açıklar: $x^2$'nin 0'dan 1'e integralini almak için türevi $x^2$ olan bir fonksiyon bulun, örneğin $x^3/3$'ü, ve $\tfrac13 - 0$ değişimini alın.

::: figure fig:ftc-area-function {fig=n1-area-function width=1}
(a) $f(t) = 0.7 + 0.9t - 0.2t^2$ grafiğinin altında, $a = 0.5$ ile $x = 2.2$ arasındaki $F(x)$ alanı ve $x$, $h = 0.6$ ile $x + h$'ye kaydığında $F$'nin kazandığı açık renkli şerit. (b) $F(a) = 0$ olan integral fonksiyonu $F$. $x$ ve $x + h$ noktalarındaki değerleri $F(x) \approx 2.554$ ve $F(x + h) \approx 3.570$'tir.
:::

@fig:ftc-area-function fikri gösteriyor. Aralığın üst ucu $x$ hareket etsin. Grafiğin altında $a$'dan $x$'e kadar olan $F(x)$ alanı o zaman $x$'in bir fonksiyonudur. $x$, $h$ kadar kayınca alan, genişliği $h$ ve yüksekliği yaklaşık $f(x)$ olan ince bir şerit kadar artar. Yani $F$'nin değişim hızı $f$'dir: $F' = f$. Bunu ε ve δ ile kesinleştiriyoruz ve teoremin her iki biçimini de ispatlıyoruz. Birinci biçim, $f$'nin sürekli olduğu her noktada $F' = f$ olduğunu söyler. İkinci biçim, türevi integrallenebilir olan ve türevlenebilir her $G$ fonksiyonu için $\int_a^b G' = G(b) - G(a)$ olduğunu söyler. İkinci biçimden hesaplamanın iki ana aracını, kısmi integrasyonu ve değişken değiştirmeyi elde ederiz. Bölüm, $\ell(x) = \int_1^x dt/t$ fonksiyonuyla biter. İntegralle ve bu bölümün kurallarıyla, bu fonksiyonun bir logaritma gibi çarpımları toplamlara çevirdiğini ispatlıyoruz. Bölüm 16 bunun logaritma olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $x \mapsto \int_a^x f$ integral fonksiyonunun sürekli olduğunu ve $f$'nin sürekli olduğu her noktada türevlenebilir olup türevinin $f(x)$ olduğunu ispatlamak;
- ters türevlerle integral hesaplamak ve bir aralıkta iki ters türevin bir sabit kadar farklı olmasının nedenini açıklamak;
- sınırları $x$'e bağlı olan integrallerin türevini almak;
- kısmi integrasyon ve değişken değiştirme ile integral almak ve her kuralın hangi koşullarda geçerli olduğunu belirtmek;
- $\ell(x) = \int_1^x dt/t$ için logaritma kurallarını ispatlamak ve $\ell(2)$'yi toplamlarla sınırlamak.

## Ön koşullar

Bölüm 7'deki türevi bilmeniz gerekir: tanımı (@def:derivative), bir aralığın uçlarındaki tek yönlü türevlerle birlikte (@def:differentiable-on) ve türevlenebilir bir fonksiyonun sürekli olduğu bilgisi (@thm:differentiable-continuous). Toplam, çarpım ve bölüm kurallarını (@thm:derivative-rules) ve zincir kuralını (@thm:chain-rule) da bilmeniz gerekir. Bölüm 8'den ortalama değer teoremini (@thm:mean-value) ve bir aralıkta türevi 0 olan fonksiyonun sabit olduğu sonucunu (@prop:zero-derivative-constant) bilmeniz gerekir. Bölüm 10'dan integrali (@def:riemann-integral), sürekli fonksiyonların integrallenebilirliğini (@thm:continuous-integrable), yön kuralıyla (@eq:ri-additivity-any-order) birlikte integralin özelliklerini (@thm:integral-properties) ve @eq:ri-integral-bounds sınırlarını bilmeniz gerekir.
