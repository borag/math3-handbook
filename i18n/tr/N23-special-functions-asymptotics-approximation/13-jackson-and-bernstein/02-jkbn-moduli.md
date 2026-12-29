---
title: Pürüzsüzlüğün ölçüleri
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/02-jkbn-moduli.md
source_hash: "ed2355e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki modül

Bundan sonra bir fonksiyon ya bir $[a, b]$ aralığında ya da çember üzerinde tanımlıdır. Çember üzerinde bir fonksiyon, $\mathbb{R}$ üzerinde periyodu $2\pi$ olan bir fonksiyondur ve onun için $x$ herhangi bir gerçek sayıdır. $|f|$'nin maksimumunu $\lVert f \rVert$ ile gösteririz. Süreklilik modülü iki noktayı karşılaştırır. İkinci bir modül, bir aralığın ortasını uçlarıyla karşılaştırır.

::: definition def:jkbn-second-modulus (İkinci modül) {lean="none: Mathlib has no modulus of smoothness; the definition comes with the Lean file of the volume"}
$f$, $[a, b]$ ya da çember üzerinde sürekli olsun. $f$'nin **ikinci süreklilik modülü** (second modulus of continuity) şudur:
$$ \omega_2(f, \delta) = \sup_{0 < h \le \delta} \ \sup_x \ | f(x + h) - 2 f(x) + f(x - h) | \qquad (\delta > 0) , $$
burada $x$, $x - h$ ve $x + h$ tanım kümesinde olacak biçimdedir.
:::

$[a, b]$ üzerinde yalnızca $h \le \frac{b - a}{2}$ mümkündür. N3, $f$ sürekliyse $\delta \to 0$ için $\omega(f, \delta) \to 0$ olduğunu gösterir (@prop:mcont-modulus). Ayrıca $f$'nin ancak ve ancak $\omega(f, \delta) \le C \delta^\alpha$ ise $\alpha$ üssüyle [[holder-continuous|Hölder sürekli]] olduğunu gösterir. $\alpha = 1$ için böyle bir fonksiyon bir Lipschitz fonksiyonudur.

::: proposition prop:jkbn-moduli-rules (Modüller için kurallar) {lean="none: Mathlib has no modulus of continuity as a function; the proof comes with the Lean file of the volume"}
$f$, $[a, b]$ ya da çember üzerinde sürekli olsun ve $\delta, \delta', \lambda > 0$ olsun.

1. $\omega(f, \cdot)$ ve $\omega_2(f, \cdot)$ fonksiyonları azalmaz ve $\omega(f, \delta + \delta') \le \omega(f, \delta) + \omega(f, \delta')$'dür.
2. $\omega(f, \lambda \delta) \le (1 + \lambda) \, \omega(f, \delta)$.
3. $\omega_2(f, \delta) \le 2 \, \omega(f, \delta)$.
4. Bir $\delta_j \to 0$ dizisi için $\omega(f, \delta_j) / \delta_j \to 0$ ise $f$ sabittir.
:::

::: proof
1. Birinci ifade tanımdan açıktır. $|x - y| \le \delta + \delta'$ ise $x$ ile $y$ arasında $|x - z| \le \delta$ ve $|z - y| \le \delta'$ olan bir $z$ noktası vardır. Demek ki $|f(x) - f(y)| \le \omega(f, \delta) + \omega(f, \delta')$'dür.
2. $m$, $m - 1 < \lambda \le m$ olan tam sayı olsun. Madde 1 gereğince $\omega(f, \lambda \delta) \le \omega(f, m \delta) \le m \, \omega(f, \delta)$'dır ve $m \le 1 + \lambda$'dır.
3. İkinci fark $(f(x + h) - f(x)) - (f(x) - f(x - h))$'dir.
4. $x, y$, aralarındaki uzaklık $\lambda \delta_j$ olan iki nokta olsun. Madde 2 gereğince $|f(x) - f(y)| \le (1 + \lambda) \, \omega(f, \delta_j) = (\delta_j + |x - y|) \, \omega(f, \delta_j) / \delta_j \to 0$'dır.
:::

Madde 4, sabit olmayan hiçbir fonksiyonun modülünün $\delta$ büyüklüğünden daha küçük olmadığını söyler. İkinci modül daha ileri gider: pürüzsüz fonksiyonlar için $\delta^2$'ye kadar iner. Doğrusal fonksiyonlar için 0'dır. @fig:jkbn-moduli içindeki üç fonksiyondan biri için iki modülün büyüklükleri farklıdır.

::: figure fig:jkbn-moduli {fig=n23-jkbn-moduli width=1}
0 yakınında, logaritmik ölçeklerde $\omega$ (düz çizgi) ve $\omega_2$ (kesikli) modülleri. (a) $\sqrt{|t|}$ için bunlar $\sqrt\delta$ ve $2 \sqrt\delta$'dır. (b) $|t|$ için $\delta$ ve $2\delta$'dır. (c) $t \ln |t|$ için $\delta \ln \frac2\delta$ ve $1.763 \, \delta$'dır. (c)'de düz çizgili eğri ile kesikli doğru paralel değildir ve $\omega / \delta$ sınırlı değildir.
:::

## Steklov ortalamaları

Pürüzlü bir fonksiyona yaklaşmak için onu önce pürüzsüz yaparız. Kısa bir aralık üzerindeki ortalama bunu yapar ve modüller bunun neye mal olduğunu ölçer.

::: lemma lem:jkbn-steklov (Steklov ortalamaları) {lean="none: Mathlib has no such means; the lemma comes with the Lean file of the volume"}
$f$, $2\pi$ periyoduyla sürekli olsun, $h > 0$ olsun ve
$$ f_h(x) = \frac1h \int_{-h/2}^{h/2} f(x + t) \, dt , \qquad f_{hh} = (f_h)_h . $$

1. $f_h$ fonksiyonunun sürekli bir türevi vardır, $\lVert f - f_h \rVert \le \omega(f, \frac h2)$ ve $\lVert f_h' \rVert \le \frac1h \, \omega(f, h)$'dir.
2. $f_{hh}$ fonksiyonunun sürekli bir ikinci türevi vardır, $\lVert f - f_{hh} \rVert \le \frac12 \, \omega_2(f, h)$ ve $\lVert f_{hh}'' \rVert \le \frac{1}{h^2} \, \omega_2(f, h)$'dir.
:::

::: proof
*Madde 1.* İntegralde $|t| \le \frac h2$ olduğundan birinci sınır geçerlidir. $f_h(x) = \frac1h \int_{x - h/2}^{x + h/2} f$ olduğundan analizin temel teoremi şunu verir:
$$ f_h'(x) = \frac1h \Big( f \Big( x + \frac h2 \Big) - f \Big( x - \frac h2 \Big) \Big) . $$ {#eq:jkbn-steklov-derivative}

*Madde 2.* @eq:jkbn-steklov-derivative eşitliğini $f_h$'ye ve sonra $f$'ye uygularız:
$$ f_{hh}''(x) = \frac1h \Big( f_h' \Big( x + \frac h2 \Big) - f_h' \Big( x - \frac h2 \Big) \Big) = \frac{f(x + h) - 2 f(x) + f(x - h)}{h^2} . $$
$h$ uzunluğundaki iki ortalama, ağırlığı üçgen biçiminde olan bir ortalama verir. Gerçekten,
$$ g(x) = \frac{1}{h^2} \int_{-h}^{h} (h - |t|) \, f(x + t) \, dt $$
fonksiyonu $g(x) = \frac{1}{h^2} \int_{-h/2}^{h/2} \int_{-h/2}^{h/2} f(x + s + t) \, ds \, dt = f_{hh}(x)$'i sağlar, çünkü $s + t = u$ olan $(s, t)$'lerin kümesinin $t$'deki uzunluğu $h - |u|$'dur. $t$ ve $-t$'li parçaları birleştirir ve $\int_0^h (h - t) \, dt = \frac{h^2}{2}$'yi kullanırız:
$$ f_{hh}(x) - f(x) = \frac{1}{h^2} \int_0^h (h - t) \, \big( f(x + t) - 2 f(x) + f(x - t) \big) \, dt . $$
Demek ki $|f_{hh}(x) - f(x)| \le \frac12 \, \omega_2(f, h)$'dir.
:::

## Zygmund sınıfı

::: definition def:jkbn-zygmund (Zygmund sınıfı) {lean="none: Mathlib has no Zygmund class; the definition comes with the Lean file of the volume"}
Periyodu $2\pi$ olan sürekli bir $f$ fonksiyonu için, her $h > 0$'da $\omega_2(f, h) \le C h$ olan bir $C$ varsa $f$, **Zygmund sınıfı** (Zygmund class) içindedir deriz.
:::

@prop:jkbn-moduli-rules önermesinin 3. maddesi gereğince her Lipschitz fonksiyonu bu sınıftadır. Karşıtı yanlıştır. Sıradaki fonksiyon, sınıfın ne kadar geniş olduğunu gösterir. Bu fonksiyon $\sum a^k \cos b^k t$ toplamlarının $ab = 1$ durumudur; @thm:fwrk-nowhere ise $ab > 1$ gerektirir.

::: example ex:jkbn-lacunary (Sınıfın türevi olmayan bir fonksiyonu)
$f(t) = \sum_{k=0}^\infty 2^{-k} \cos 2^k t$ olsun. Seri düzgün yakınsar, dolayısıyla $f$ süreklidir.

*Fonksiyon Zygmund sınıfındadır.* $\cos 2^k t$'nin ikinci farkı $2 \cos 2^k t \, (\cos 2^k h - 1)$'dir. Mutlak değeri en çok $4$ ve en çok $4^k h^2$'dir. $0 < h \le 1$ olsun ve $m \ge 0$, $2^m \le \frac1h < 2^{m+1}$ olan tam sayı olsun. O zaman
$$ \omega_2(f, h) \le \sum_{k=0}^{m} 2^k h^2 + \sum_{k > m} 4 \cdot 2^{-k} \le 2^{m+1} h^2 + 4 \cdot 2^{-m} \le 2h + 8h = 10 h . $$
$h > 1$ için $\omega_2(f, h) \le 4 \lVert f \rVert \le 8 < 10h$'dir.

*Fonksiyonun hiçbir noktada sonlu bir türevi yoktur.* $f'(t_0)$'ın var ve sonlu olduğunu varsayalım. O zaman
$$ r(t) = f(t_0 + t) - f(t_0) - f'(t_0) \sin t = t \, \eta(t) , \qquad \eta(t) \to 0 \ \text{ şu durumda: } t \to 0 , $$
ve $\eta$, $[-\pi, \pi]$ üzerinde sınırlıdır. $k \ge 3$ ve $M = 2^{k-2}$ olsun. $r$'yi $e^{-i 2^k t} J(t)$ ile test ederiz; burada $J = F_{M-1}^2$, bir [[fejer-kernel|Fejér çekirdeğinin]] karesidir (@prop:fejr-fejer-formula). Bu, $2M - 2 = 2^{k-1} - 2$. dereceden, $J \ge 0$ olan bir trigonometrik polinomdur. Demek ki çarpımda yalnızca $|l| \le 2^{k-1} - 2$ olan $-2^k + l$ frekansları vardır. Çarpımın $1$ ile ya da $\sin t$ ile çarpılıp $[-\pi, \pi]$ üzerinde alınan integrali 0'dır. $f(t_0 + t)$'nin serisinde yalnızca $2^k$'li terim kalır, çünkü $2^{k-1}$ ve $2^{k+1}$, $2^k$'ye fazla uzaktır. Demek ki
$$ \int_{-\pi}^{\pi} r(t) \, e^{-i 2^k t} J(t) \, dt = 2^{-k-1} e^{i 2^k t_0} \int_{-\pi}^{\pi} J . $$
Parseval formülü gereğince $\int J = 2\pi \sum_{|l| < M} (1 - \frac{|l|}{M})^2 \ge 2\pi \cdot \frac{2M}{3}$'tür. Demek ki sol tarafın mutlak değeri her $k$ için en az $2^{-k-1} \cdot \frac{4\pi M}{3} = \frac{\pi}{6}$'dır.

Öte yandan $F_{M-1}$'in sınırları gereğince $J(t) \le \min(M^2, \frac{\pi^4}{M^2 t^4})$'tür. Bu şunu verir:
$$ \int_{-\pi}^{\pi} |t| J(t) \, dt \le 2 \int_0^{\pi/M} M^2 t \, dt + 2 \int_{\pi/M}^\infty \frac{\pi^4}{M^2 t^3} \, dt = 2 \pi^2 . $$
$\varepsilon > 0$ olsun ve $|t| \le \delta$ için $|\eta(t)| \le \varepsilon$ olan bir $\delta$ seçin. $\int |r| J$'nin $|t| \le \delta$ olan parçası en çok $2 \pi^2 \varepsilon$'dur. Geri kalanı en çok bir sabit ile $M^{-2}$'nin çarpımıdır; sabit $\delta$'ya bağlıdır. Demek ki $k \to \infty$ iken sol taraf 0'a yakınsar; bu bir çelişkidir.

Özel olarak $f$ bir Lipschitz fonksiyonu değildir. Bir Lipschitz fonksiyonu hemen her noktada türevlenebilirdir (@thm:ldiff-ftc).
:::

::: check chk:jkbn-moduli
1. $[0, 1]$ üzerinde $f(x) = 3x + 2$ için $\omega_2(f, \delta)$ nedir?
2. $\omega(f, 0.1) = 0.02$ olsun. $\omega(f, 0.25)$ için bir sınır verin.
3. $|\sin t|$, $\sqrt{|\sin t|}$ fonksiyonlarından hangisi Zygmund sınıfındadır?
:::
