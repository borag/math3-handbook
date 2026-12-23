---
title: "Deliği olan bir uzay"
source: content/N11-elliptic-equations/01-sobolev-spaces/01-esb-opening.md
source_hash: "a3cc04b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yakınsayan enerjiler

$[-1, 1]$ üzerinde $C^1$ sınıfından $u$ için şöyle tanımlayalım:
$$ \lVert u \rVert_{H^1}^2 = \int_{-1}^1 u^2 \, dx + \int_{-1}^1 u'^2 \, dx . $$ {#eq:esb-first-norm}
İkinci integral, bir çarpan farkıyla, biçimi $u$ olan bir telin elastik enerjisidir. Bu, bir iç çarpımdan gelen bir normdur. Uzay tam olsaydı Hilbert uzaylarının bütün yöntemleri uygulanırdı.

::: example ex:esb-corner (Limit olarak bir köşe)
$u_k(x) = \sqrt{x^2 + k^{-2}}$ ve $\varepsilon = \frac1k$ olsun. O zaman $u_k' = \frac{x}{\sqrt{x^2 + \varepsilon^2}}$'dir ve şu geçerlidir:
$$ \int_{-1}^1 u_k'^2 \, dx = \int_{-1}^1 \Big( 1 - \frac{\varepsilon^2}{x^2 + \varepsilon^2} \Big) dx = 2 - 2\varepsilon \arctan \frac1\varepsilon . $$
Enerjiler $2$'ye yakınsar. $|u_k(x) - |x|| \le \varepsilon$'dur. Türevler $L^2(-1, 1)$'de $x$'in işaretine yakınsar, çünkü fark $x \ne 0$ için $0$'a yakınsar ve en çok $1$'dir. Demek ki $(u_k)$, @eq:esb-first-norm normunda bir Cauchy dizisidir.

Dizinin $C^1[-1, 1]$'de limiti yoktur. Bir $w$ limiti $\int (u_k - w)^2 \, dx \to 0$'ı sağlardı, dolayısıyla bütün $x$'ler için $w(x) = |x|$ olurdu; oysa $|x|$'in $0$'da türevi yoktur.
:::

Bu normla $C^1[-1, 1]$ uzayı rasyonel sayılar gibidir: yakınsaması gereken diziler, limitleri eksik olduğu için yakınsamaz.

## Delik neden önemlidir

N7 ve N9'un teorisinin iki adımı, tam olmayan bir uzayda bozulur.

Birincisi, enerjisi en küçük olan bir fonksiyonun aranmasıdır. Enerjileri infimuma yakınsayan bir dizi, @thm:pne-weak teoremindeki gibi, bir Cauchy dizisidir. Tamlık olmadan bu dizinin sonunda bir fonksiyon bulunmayabilir. İkincisi, sınırlı bir fonksiyonelin uzayın bir elemanıyla temsilidir (@thm:hilb-riesz-frechet). Bu, delikleri olan bir uzayda yanlıştır.

Eksik fonksiyonların önemsiz olduğunu da söyleyemeyiz. Girişteki çubuğun iletkenliği $x < 0$ için $a(x) = 2$, $x > 0$ için $a(x) = 1$, sıcaklıkları $u(-1) = 0$ ve $u(1) = 3$ olsun. Enerji $\int_{-1}^1 a \, u'^2 \, dx$'tir. Denge durumu solda $u = 1 + x$, sağda $u = 1 + 2x$'tir ve enerjisi $2 \cdot 1 + 1 \cdot 4 = 6$'dır. Cauchy-Schwarz eşitsizliği gereğince uç değerleri bunlar olan her $C^1$ fonksiyonu için şu geçerlidir:
$$ 9 = \Big( \int_{-1}^1 u' \, dx \Big)^2 \le \int_{-1}^1 \frac{dx}{a} \int_{-1}^1 a \, u'^2 \, dx = \frac32 \int_{-1}^1 a \, u'^2 \, dx . $$
Demek ki enerjisi en az $6$'dır ve eşitlik yalnızca $a u'$ sabitse sağlanır. Bu, $0$ olmayan sürekli bir $u'$ için olanaksızdır. Köşeyi yuvarlamak enerjiyi istediğimiz kadar az değiştirir, dolayısıyla $C^1$ üzerindeki infimum $6$'dır ve ona yalnızca köşeli fonksiyon ulaşır.

## Ne eklenmeli

Bir tamlama Cauchy dizilerinden kurulabilir, ama biz elemanlarının fonksiyon olmasını istiyoruz. $(u_k)$, @eq:esb-first-norm için bir Cauchy dizisi olsun. $L^2$ tam olduğundan $L^2(-1, 1)$'de $u_k \to u$ ve $u_k' \to g$ olur. Demek ki limit bir $(u, g)$ çiftidir ve $g$, $u$'nun türevi olmalıdır. $u$ türevlenebilir değilse bunlar birbirine nasıl bağlıdır? Bir $\varphi \in C_c^\infty(-1, 1)$ test fonksiyonu için kısmi integrasyon yapar ve limite geçeriz:
$$ \int_{-1}^1 u_k \varphi' \, dx = -\int_{-1}^1 u_k' \varphi \, dx \qquad \text{şunu verir: } \qquad \int_{-1}^1 u \varphi' \, dx = -\int_{-1}^1 g \varphi \, dx . $$ {#eq:esb-parts-limit}
Bu satırda $u$'nun hiçbir türevi kalmamıştır ve bu satır $g$'yi belirler. Onu türevin tanımı yaparız.

Şimdi tam uzay için iki aday vardır: pürüzsüz fonksiyonların bütün limitleri ve @eq:esb-parts-limit eşitliğini sağlayan bütün $(u, g)$ çiftleri. Bu bölümde ikincisini alır ve onun birincisiyle aynı olduğunu ispatlarız.

::: pitfall pit:esb-almost (Hemen her yerde türevlenebilir olmak yetmez)
$x < 0$ için $0$, $x > 0$ için $1$ olan basamak fonksiyonunun türevi her $x \ne 0$'da $0$'dır. Türevi olarak $0$'ı alsaydık hiç enerjisi olmazdı. Ama $\int u \varphi' \, dx = \int_0^1 \varphi' \, dx = -\varphi(0)$'dır ve hiçbir $g$ fonksiyonu bütün $\varphi$'ler için $\int g \varphi \, dx = \varphi(0)$'ı sağlamaz. Sıçrama @eq:esb-parts-limit içinde kaybolmaz.
:::

::: check chk:esb-opening
1. $(-1, 1)$ üzerinde $v_k(x) = \frac1k \sin kx$ olsun. $v_k$, @eq:esb-first-norm normunda yakınsar mı?
2. Çubuğun iletkenliği solda $a = 3$, sağda $a = 1$'dir; $u(-1) = 0$ ve $u(1) = 4$'tür. Birleşme yerindeki sıcaklığı bulun.
3. @eq:esb-parts-limit içinde $u(x) = \max(x, 0)$'a hangi $g$ fonksiyonu karşılık gelir?
:::
