---
title: Kübik ve dördüncü derece denklem yeniden
source: content/A5-galois-theory/08-radicals/06-kumm-cubic-quartic.md
source_hash: "3b14d44a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Galois ölçütünün ispatı, bir alt grup zincirinden bir formül kurar. Kübik denklem için zincir $S_3 \supset A_3 \supset 1$, dördüncü derece denklem için $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ zinciridir. Bu kısım iki zinciri de izler ve Cardano ile Ferrari'nin formüllerini yeniden bulur. Formülün her adımı grubun bir adımıyla eşleşir.

## Kübik denklem

$f = x^3 + px + q$ polinomunun $x_1, x_2, x_3$ kökleri farklı olsun. Bunların temel simetrik polinomları (@def:splf-symmetric) $e_1 = 0$, $e_2 = p$ ve $e_3 = -q$ olur. Şunu tanımlayın:
$$ \delta = (x_1 - x_2)(x_1 - x_3)(x_2 - x_3) . $$
Köklerin bir permütasyonu $\delta$'yı kendi işaretiyle çarpar. Yani $\delta$, $A_3$ tarafından sabit bırakılır ve transpozisyonlar altında işaret değiştirir.

::: theorem thm:kumm-cubic (Rezolventlerle kübik denklem)
$K$'nın karakteristiği 0 olsun ve $f = x^3 + px + q \in K[x]$ polinomunun $x_1, x_2, x_3$ kökleri, $\omega$'yı içeren bir cisimde farklı olsun. Şunları alın:
$$ r_1 = x_1 + \omega x_2 + \omega^2 x_3, \qquad r_2 = x_1 + \omega^2 x_2 + \omega x_3 . $$
O zaman:

1. $r_1 r_2 = -3p$, $\ r_1^3 + r_2^3 = -27q$ ve $r_1^3 - r_2^3 = 3(\omega - \omega^2)\delta$;
2. $\delta^2 = -4p^3 - 27q^2$ ve bu sayı $K$ içindedir;
3. $x_1 = (r_1 + r_2)/3$, $\ x_2 = (\omega^2 r_1 + \omega r_2)/3$ ve $x_3 = (\omega r_1 + \omega^2 r_2)/3$.
:::

::: proof
1. Çarpımı açıp $\omega + \omega^2 = -1$ eşitliğini kullanırsak şunu buluruz:
$$ r_1 r_2 = x_1^2 + x_2^2 + x_3^2 - (x_1x_2 + x_1x_3 + x_2x_3) = e_1^2 - 3e_2 = -3p , $$
çünkü $e_1 = 0$ ve $e_2 = p$'dir. Sonra $r_1 + r_2 = 2x_1 - x_2 - x_3 = 3x_1$ olur, dolayısıyla
$$ r_1^3 + r_2^3 = (r_1 + r_2)^3 - 3r_1r_2(r_1 + r_2) = 27x_1^3 + 27px_1 = -27q . $$
Fark için $r_1^3 - r_2^3 = (r_1 - r_2)(r_1 - \omega r_2)(r_1 - \omega^2 r_2)$ yazılır ve
$$ r_1 - r_2 = (\omega - \omega^2)(x_2 - x_3), \quad r_1 - \omega r_2 = (1 - \omega)(x_1 - x_2), \quad r_1 - \omega^2 r_2 = (1 - \omega^2)(x_1 - x_3) . $$
$(1 - \omega)(1 - \omega^2) = 2 - \omega - \omega^2 = 3$ olduğundan çarpım $3(\omega - \omega^2)\delta$ olur.
2. Madde 1'den $(r_1^3 - r_2^3)^2 = (r_1^3 + r_2^3)^2 - 4(r_1r_2)^3 = 729q^2 + 108p^3$ bulunur. Ayrıca $(\omega - \omega^2)^2 = \omega^2 - 2 + \omega = -3$ olduğundan $(r_1^3 - r_2^3)^2 = -27\delta^2$ olur. $-27$'ye bölünce $\delta^2 = -27q^2 - 4p^3$ çıkar.
3. $r_1 + r_2$ toplamı $3x_1$'dir. Diğer ikisi, $1 + \omega + \omega^2 = 0$ ve $x_1 + x_2 + x_3 = 0$ eşitliklerinden aynı biçimde çıkar.
:::

::: lean thm:kumm-cubic
:::

Teorem, $u = r_1/3$ ve $v = r_2/3$ alınınca Cardano formülünü verir: o zaman @prop:kumm-cardano önermesindeki gibi $uv = -p/3$ ve $u^3 + v^3 = -q$ olur. Teorem ayrıca formülün her adımını grubun bir adımı olarak gösterir (@fig:kumm-cubic). $f$'nin $K$ üzerinde indirgenemez olduğunu, grubunun $S_3$ olduğunu ve $L$'nin parçalanma cismi olduğunu varsayın.

- İlk adım $\delta = \sqrt{-4p^3 - 27q^2}$ sayısını ekler. Bu sayı $A_3$ tarafından sabit bırakılır ve daha büyük hiçbir grup tarafından sabit bırakılmaz, dolayısıyla $K(\delta) = L^{A_3}$ olur.
- İkinci adım $\omega$'yı, üçüncü adım ise $(-27q + 3(\omega - \omega^2)\delta)/2$ sayısının $r_1$ küpkökünü ekler. $(1\,2\,3)$ dönmesi $r_1$'i $\omega^2 r_1$'e gönderir. Bu, grubu $A_3 \cong \mathbb{Z}/3$ olan bir Kummer adımıdır.
- Sonra $p \neq 0$ iken $r_2 = -3p/r_1$ olur ve madde 3 üç kökü de verir.

::: figure fig:kumm-cubic {fig=a5-kumm-cubic width=0.95}
Solda: $S_3 \supset A_3 \supset 1$ zinciri. Sağda: grubu $S_3$ olan bir kübik denklemin $K \subset K(\delta) \subset L$ kulesi. Her adımın yanında, Cardano formülünün o adımın aldığı kısmı yazılıdır: $-4p^3 - 27q^2$ sayısının $\delta$ karekökü, sonra $\omega$ eklendikten sonra $(-27q + 3(\omega - \omega^2)\delta)/2$ sayısının $L(\omega)$'ya ulaşan $r_1$ küpkökü.
:::

Madde 2, @sec:kumm-radicals kısmındaki işaret sorusunu çözer. $\omega = (-1 + i\sqrt 3)/2$ ile $\mathbb{C}$ içinde, Cardano formülündeki $d$ karekökü $(r_1^3 - r_2^3)/54 = i\delta/(6\sqrt 3)$ olur. $p, q$ gerçek ve üç kök gerçek ve farklı ise $\delta$ gerçektir ve 0 değildir. Böylece $q^2/4 + p^3/27 = d^2 = -\delta^2/108 < 0$ olur ve formül karmaşık sayılardan geçer. $x^3 - 15x - 4$ için $\delta^2 = 13\,500 - 432 = 13\,068$ ve $q^2/4 + p^3/27 = -121$ bulunur.

## Dördüncü derece denklem

$f = x^4 + px^2 + qx + r$ polinomunun $x_1, x_2, x_3, x_4$ kökleri farklı olsun. Böylece $e_1 = 0$, $e_2 = p$, $e_3 = -q$ ve $e_4 = r$ olur. İkili toplamlar
$$ s_1 = x_1 + x_2, \qquad s_2 = x_1 + x_3, \qquad s_3 = x_1 + x_4 $$
rezolventlerin rolünü oynar. $x_1 + x_2 + x_3 + x_4 = 0$ olduğundan her ikilideki diğer toplam $-s_i$'dir.

::: theorem thm:kumm-quartic (Bir kübikle dördüncü derece denklem)
$K$'nın karakteristiği 0 olsun ve $f = x^4 + px^2 + qx + r \in K[x]$ polinomunun $x_1, \dots, x_4$ kökleri farklı olsun. $\theta_i = -s_i^2$ alın, yani $\theta_1 = (x_1 + x_2)(x_3 + x_4)$, $\theta_2 = (x_1 + x_3)(x_2 + x_4)$ ve $\theta_3 = (x_1 + x_4)(x_2 + x_3)$ olsun. O zaman:

1. $\theta_1, \theta_2, \theta_3$ farklıdır ve şu kübiğin kökleridir:
$$ R(z) = z^3 - 2pz^2 + (p^2 - 4r)z + q^2 ; $$
2. $s_1s_2s_3 = -q$;
3. $x_1 = (s_1 + s_2 + s_3)/2$, $x_2 = (s_1 - s_2 - s_3)/2$, $x_3 = (-s_1 + s_2 - s_3)/2$ ve $x_4 = (-s_1 - s_2 + s_3)/2$;
4. $V_4 = \{e, (1\,2)(3\,4), (1\,3)(2\,4), (1\,4)(2\,3)\}$ içindeki her permütasyon her $\theta_i$'yi sabit bırakır ve $S_4$, çekirdeği $V_4$ olan örten bir $S_4 \to S_3$ homomorfizması aracılığıyla $\theta_i$'leri permüte eder.
:::

::: proof
1. Kökleri $\{x_1, x_2\}$ ve $\{x_3, x_4\}$ olarak gruplayın ve $s = s_1$, $a = x_1x_2$, $b = x_3x_4$ alın. O zaman şunu elde ederiz:
$$ f = (x^2 - sx + a)(x^2 + sx + b) = x^4 + (a + b - s^2)x^2 + s(a - b)x + ab , $$
dolayısıyla $p = a + b - s^2$, $q = s(a - b)$ ve $r = ab$ bulunur. Buradan $s^2(a + b)^2 - s^2(a - b)^2 = 4abs^2$ eşitliği şu biçimde okunur:
$$ s^2(p + s^2)^2 - q^2 = 4rs^2 . $$
$t = s^2 = -\theta_1$ ile bu, $t^3 + 2pt^2 + (p^2 - 4r)t - q^2 = 0$ olur, yani $R(\theta_1) = 0$. Diğer gruplamalar $R(\theta_2) = R(\theta_3) = 0$ verir. Sonra açınca şunu buluruz:
$$ \theta_1 - \theta_2 = -(x_1 - x_4)(x_2 - x_3) , $$
ve diğer farklar da aynı biçimde kök farklarının çarpımlarıdır. Yani $\theta_i$'ler farklıdır ve monik $R$ kübiğinin üç köküdür.
2. $x_2 + x_3 + x_4 = -x_1$ olduğundan açınca $s_1s_2s_3 = x_1(x_2x_3 + x_2x_4 + x_3x_4) + x_2x_3x_4 = e_3 = -q$ bulunur.
3. Örneğin $s_1 - s_2 - s_3 = x_2 - x_1 - x_3 - x_4 = 2x_2$. Diğerleri de benzerdir.
4. Her $\theta_i$ yalnızca $\{1, 2, 3, 4\}$ kümesinin iki ikiliye bölünüşüne bağlıdır ve böyle üç bölünüş vardır. Dört indisin bir permütasyonu üç bölünüşü permüte eder ve bu bir $S_4 \to S_3$ homomorfizması verir. $V_4$'ün her elemanı her bölünüşü kendisine gönderir. $(1\,2)$ transpozisyonu ikinci ile üçüncü bölünüşün, $(2\,3)$ ise birinci ile ikinci bölünüşün yerini değiştirir. Yani görüntü $S_3$'ün tamamıdır ve çekirdeğin $24/6 = 4$ elemanı vardır, dolayısıyla çekirdek $V_4$'tür.
:::

::: lean thm:kumm-quartic
:::

$x_1x_2 + x_3x_4 = p - \theta_1$ sayısı ve ona benzeyen iki sayı, Bölüm 10'un kübik rezolvent dediği bir kübiğin köküdür. Bu kübik $R$'den $z \mapsto p - z$ kaymasıyla ayrılır ve @exr:kumm-lagrange-quartic onu bulur.

Teorem, $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ zincirini izleyen bir kök kulesi verir (@fig:kumm-quartic). $f$'nin grubunun $S_4$ ve parçalanma cisminin $L$ olduğunu varsayın.

- $R$ kübiğini @thm:kumm-cubic teoremiyle çözün. Karekök adımı, $\theta_i - \theta_j$ farklarının çarpımını ekler. Bu çarpım, madde 1'in ispatı gereğince altı $x_i - x_j$ farkının çarpımıdır ve $A_4$ tarafından sabit bırakılır. $\omega$ eklendikten sonra küpkök adımı, $K(\theta_1, \theta_2, \theta_3) = L^{V_4}$ cismini içeren bir cisme ulaşır.
- $s_1 = \sqrt{-\theta_1}$ sayısını ekleyin. Bu sayı, $V_4$'ün bir $\mathbb{Z}/2$ alt grubunu üreten $(1\,2)(3\,4)$ tarafından sabit bırakılır.
- $s_2 = \sqrt{-\theta_2}$ sayısını ekleyin. O zaman $q \neq 0$ iken $s_3 = -q/(s_1s_2)$ olur ve madde 3 kökleri verir.

::: figure fig:kumm-quartic {fig=a5-kumm-quartic width=0.95}
Solda: indeksleri 2, 3, 2, 2 olan $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ zinciri. Sağda: grubu $S_4$ olan bir dördüncü derece denklem için eşleşen cisim kulesi. Her adımın yanında yöntemin o adıma düşen kısmı yazılıdır: $R$ kübiğini çözmek için bir karekök ve bir küpkök, sonra $s_1$ ve $s_2$ karekökleri.
:::

Ferrari bu yöntemi 1540'ta başka bir biçimde buldu. Tam kareye tamamlayın:
$$ \Big(x^2 + \frac p2 + m\Big)^2 = 2mx^2 - qx + \Big(\frac p2 + m\Big)^2 - r . $$
Sağ taraf, diskriminantı sıfır olduğunda, yani $q^2 = 8m((p/2 + m)^2 - r)$ olduğunda, $x$'e göre bir karedir. 8'e bölünce şu elde edilir:
$$ m^3 + pm^2 + \frac{p^2 - 4r}{4}m - \frac{q^2}{8} = 0 , $$
bu da $m = -\theta/2$ ile $R$ kübiğidir. Bunun $m \neq 0$ olan bir kökünü alın ve $s = \sqrt{2m}$, $t = q/(2s)$ koyun. O zaman sağ taraf $(sx - t)^2$ olur ve dördüncü derece denklem iki ikinci derece denkleme ayrılır:
$$ x^2 - sx + \frac p2 + m + t = 0, \qquad x^2 + sx + \frac p2 + m - t = 0 . $$
Burada $s^2 = 2m = -\theta$, yani $s$ ikili toplamlardan biridir. $q = 0$ ise dördüncü derece denklem $x^2$'ye göre ikinci derecedendir ve kübiğe gerek yoktur.

::: algorithm alg:kumm-ferrari (Ferrari yöntemi)
1. $m^3 + pm^2 + \frac{p^2 - 4r}{4}m - \frac{q^2}{8}$ kübiğini çözün ve modülü en büyük olan $m$ kökünü alın
2. $s \gets \sqrt{2m}$ koyun
3. $s \neq 0$ ise $t \gets q/(2s)$ koyun, değilse $t \gets \sqrt{p^2/4 - r}$ koyun
4. $x^2 - sx + (p/2 + m + t)$ ve $x^2 + sx + (p/2 + m - t)$ denklemlerinin köklerini döndürün
:::

```go file=examples/A5/radicals/radicals.go region=ferrari
// the resolvent cubic 8m^3 + 8pm^2 + (2p^2 - 8r)m - q^2 = 0
ms := Cubic(p, (p*p-4*r)/4, -q*q/8)
m := ms[0]
for _, x := range ms[1:] {
    if cmplx.Abs(x) > cmplx.Abs(m) {
        m = x // a root m != 0, the largest one for accuracy
    }
}
s := cmplx.Sqrt(2 * m)
var t complex128 // then y^4 + py^2 + qy + r = (y^2 + p/2 + m)^2 - (sy - t)^2
if s != 0 {
    t = q / (2 * s)
} else {
    t = cmplx.Sqrt(p*p/4 - r) // q = 0, a quadratic in y^2
}
y := [4]complex128{}
// y^2 - sy + (p/2 + m + t) = 0 and y^2 + sy + (p/2 + m - t) = 0
y[0], y[1] = quadratic(-s, p/2+m+t)
y[2], y[3] = quadratic(s, p/2+m-t)
```

Modülü en büyük olan kök, $p = q = r = 0$ olmadıkça 0 değildir. Onu almak, küçük bir $s$'ye bölmeyi önler.

::: example ex:kumm-ferrari (Ferrari yöntemiyle bir dördüncü derece denklem)
$x^4 - 2x^2 - 8x - 3$ polinomunu alın, yani $p = -2$, $q = -8$ ve $r = -3$. @thm:kumm-quartic teoremindeki kübik şudur:
$$ R(z) = z^3 + 4z^2 + 16z + 64 = (z + 4)(z^2 + 16) , $$
ve kökleri $-4$ ile $\pm 4i$'dir. $\theta_1 = -4$ alın, yani $s_1 = 2$ ve $\theta_2 = -4i$, yani $s_2 = \sqrt 2(1 + i)$ olsun. O zaman $s_3 = -q/(s_1s_2) = 8/(2\sqrt 2(1 + i)) = \sqrt 2(1 - i)$ olur. Madde 3 şunu verir:
$$ x_1 = 1 + \sqrt 2, \quad x_2 = 1 - \sqrt 2, \quad x_3 = -1 + i\sqrt 2, \quad x_4 = -1 - i\sqrt 2 . $$
Ferrari biçiminde $m = -\theta_1/2 = 2$, $s = 2$ ve $t = -2$ olur. İki ikinci derece denklem $x^2 - 2x - 1$ ve $x^2 + 2x + 3$'tür ve çarpımları dördüncü derece denklemdir.
:::

Paketin test dosyası @ex:kumm-bombelli ve @ex:kumm-ferrari örneklerini kontrol eder. Ayrıca formülleri, birkaç kübik ve dördüncü derece denklemde Newton yöntemiyle bulunan köklerle karşılaştırır. Bu, @exr:kumm-compute-formulas alıştırmasıdır.

::: check chk:kumm-cubic-quartic
1. $x^3 - 3x + 1$ için $\delta^2$'yi hesaplayın ve bunun $\mathbb{Q}$ içinde bir kare olduğunu kontrol edin. Bu, grup hakkında ne söyler?
2. $x^4 + 4x^2 + 2$ için @thm:kumm-quartic teoremindeki $R$ kübiğini ve köklerini bulun.
3. $S_4$'ün hangi elemanları $s_1 = x_1 + x_2$ toplamını sabit bırakır?
:::
