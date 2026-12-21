---
title: Zeta fonksiyonu ve genişlemeler üzerindeki noktalar
source: content/T4-elliptic-curves/06-curves-finite-fields/06-ecff-zeta.md
source_hash: "c65344ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_q$ üzerindeki bir eğri, her $\mathbb{F}_{q^n}$ genişlemesi üzerinde de bir eğridir. $N_n = \#E(\mathbb{F}_{q^n})$ sayıları bir dizi oluşturur ve bu kısım, yalnızca $a$ sayısının dizinin tamamını belirlediğini gösterir.

## Genişlemeler üzerindeki noktalar

$E$, izi $a$ olan ve $\mathbb{F}_q$ üzerinde tanımlı bir eliptik eğri olsun. Hasse sınırına göre $T^2 - aT + q$ polinomunun diskriminantı $a^2 - 4q \le 0$ olur. Bu yüzden kökleri karmaşık eşlenik $\alpha$ ve $\bar{\alpha}$ sayılarıdır ($a^2 = 4q$ olduğunda eşittirler) ve
$$ \alpha + \bar{\alpha} = a , \qquad \alpha\bar{\alpha} = q , \qquad |\alpha| = \sqrt{q} . $$

::: theorem thm:ecff-extension-count (Genişlemeler üzerindeki noktalar)
$E$, izi $a$ olan ve $\mathbb{F}_q$ üzerinde tanımlı bir eliptik eğri olsun ve $\alpha$, $\bar{\alpha}$ sayıları $T^2 - aT + q$ polinomunun kökleri olsun. O zaman her $n \ge 1$ için
$$ \#E(\mathbb{F}_{q^n}) = q^n + 1 - \alpha^n - \bar{\alpha}^n . $$ {#eq:ecff-extension-count}
:::

::: proof
@prop:ecff-frobenius-hom (c) gereğince $E(\mathbb{F}_{q^n})$, $\varphi^n - 1$ dönüşümünün çekirdeğidir. $\varphi^n$ kuvveti $(x, y) \mapsto (x^{q^n}, y^{q^n})$ dönüşümüdür ve $E$'nin $\mathbb{F}_{q^n}$ üzerinde bir eğri olarak Frobenius endomorfizmasıdır. @prop:ecff-degree (b), $\mathbb{F}_{q^n}$ üzerinde $r = -1$ ve $s = 1$ ile uygulanınca $\varphi^n - 1$ endomorfizmasının ayrılabilir olduğunu verir. Böylece $\#E(\mathbb{F}_{q^n}) = \deg(\varphi^n - 1)$ olur.

$T^2 - aT + q$ polinomu monik ve tam sayı katsayılıdır. Bu yüzden $\mathbb{Z}[T]$ içinde bölme şunu verir:
$$ T^n - 1 = (T^2 - aT + q)\,g(T) + vT + u $$
Burada $g \in \mathbb{Z}[T]$ ve $u, v \in \mathbb{Z}$ olur. Şimdi $\varphi$'yi yerine koyun. $\varphi$'nin kuvvetleri birbiriyle sıra değiştirir ve @eq:ecff-char-poly gereğince $\varphi^2 - a\varphi + q = 0$ olur. Bu yüzden $\varphi^n - 1 = u + v\varphi$ bulunur. Bunun yerine $\alpha$ ve $\bar{\alpha}$'yı koyarsak $\alpha^n - 1 = u + v\alpha$ ve $\bar{\alpha}^n - 1 = u + v\bar{\alpha}$ elde ederiz. @lem:ecff-char-poly gereğince
$$ \deg(\varphi^n - 1) = u^2 + auv + qv^2 = (u + v\alpha)(u + v\bar{\alpha}) = (\alpha^n - 1)(\bar{\alpha}^n - 1) , $$
çünkü $(u + v\alpha)(u + v\bar{\alpha}) = u^2 + uv(\alpha + \bar{\alpha}) + v^2\alpha\bar{\alpha}$ olur. $\alpha^n\bar{\alpha}^n = q^n$ kullanarak açarsak @eq:ecff-extension-count elde edilir.
:::

$t_n = \alpha^n + \bar{\alpha}^n$ toplamları tam sayıdır. $t_0 = 2$ ve $t_1 = a$ ile başlarlar ve $\alpha^2 = a\alpha - q$ olduğundan $t_n = a t_{n-1} - q t_{n-2}$ eşitliğini sağlarlar. Böylece $t_2 = a^2 - 2q$ ve $t_3 = a^3 - 3qa$ olur.

$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ için $a = -3$ ve $\alpha = (-3 + i\sqrt{11})/2$ olur. O zaman $t_2 = 9 - 10 = -1$ ve $t_3 = -27 + 45 = 18$ bulunur. Böylece @sec:ecff-frobenius kısmında sayıldığı gibi $\#E(\mathbb{F}_{25}) = 26 + 1 = 27$ ve $\#E(\mathbb{F}_{125}) = 126 - 18 = 108$ olur. $\mathbb{F}_{125}$ üzerinde doğrudan sayım da 108 verir. $\mathbb{F}_7$ üzerinde $y^2 = x^3 - x$ için iz 0'dır, bu yüzden $\alpha = i\sqrt{7}$, $t_2 = -14$ ve $\#E(\mathbb{F}_{49}) = 50 + 14 = 64$ olur.

## Zeta fonksiyonu

$\mathbb{Q}[[T]]$, rasyonel katsayılı formal kuvvet serileri halkası olsun. Sabit terimi 0 olan bir $f$ serisi için $\exp(f) = \sum_{k \ge 0} f^k/k!$ yazın. $\exp(f)$'nin her katsayısı sonlu bir toplamdır ve $\exp(f + g) = \exp(f)\exp(g)$ olur.

::: definition def:ecff-zeta (Bir eğrinin zeta fonksiyonu)
$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri olsun ve $N_n = \#E(\mathbb{F}_{q^n})$ olsun. $\mathbb{F}_q$ üzerindeki $E$ eğrisi için şu seriye **eğrinin zeta fonksiyonu** (zeta function of a curve) denir:
$$ Z(E/\mathbb{F}_q, T) = \exp\Big( \sum_{n \ge 1} \frac{N_n}{n} T^n \Big) \in \mathbb{Q}[[T]] . $$
:::

Aynı tanım $\mathbb{F}_q$ üzerindeki her eğri için geçerlidir. Projektif doğrunun $\mathbb{F}_{q^n}$ üzerinde $q^n + 1$ noktası vardır ve bir sonraki ispat onun zeta fonksiyonunun $1/((1 - T)(1 - qT))$ olduğunu gösterir.

::: theorem thm:ecff-zeta-rational (Zeta fonksiyonu rasyoneldir)
$E$, izi $a$ olan ve $\mathbb{F}_q$ üzerinde tanımlı bir eliptik eğri olsun. O zaman
$$ Z(E/\mathbb{F}_q, T) = \frac{1 - aT + qT^2}{(1 - T)(1 - qT)} . $$ {#eq:ecff-zeta-rational}
Bu fonksiyon, rasyonel fonksiyonlar olarak $Z(E/\mathbb{F}_q, 1/(qT)) = Z(E/\mathbb{F}_q, T)$ eşitliğini sağlar.
:::

::: proof
$\mathbb{C}[[T]]$ içinde çalışın. Bir $c$ karmaşık sayısı için $L_c = \sum_{n \ge 1} c^n T^n/n$ ve $g = \exp(L_c)$ yazın. $\exp(f)$'nin türevi $f'\exp(f)$ olduğundan $g' = g \sum_{n \ge 1} c^n T^{n-1} = cg/(1 - cT)$ olur. O zaman $h = (1 - cT)g$ için $h' = -cg + (1 - cT)g' = 0$ olur ve sabit terimi 1'dir. Dolayısıyla $h = 1$ ve $\exp(L_c) = 1/(1 - cT)$ bulunur.

@thm:ecff-extension-count gereğince $\sum_n N_n T^n/n = L_q + L_1 - L_\alpha - L_{\bar{\alpha}}$ olur. $\exp$ toplamları çarpımlara çevirdiği için
$$ Z(E/\mathbb{F}_q, T) = \frac{(1 - \alpha T)(1 - \bar{\alpha}T)}{(1 - T)(1 - qT)} , $$
ve $(1 - \alpha T)(1 - \bar{\alpha}T) = 1 - aT + qT^2$ olur. Son iddia için $Z(E/\mathbb{F}_q, 1/(qT))$'nin payını ve paydasını $qT^2$ ile çarpın. Pay $qT^2 - aT + 1$ olur, payda ise $(qT - 1)(T - 1)$ olur.
:::

Böylece $N_1, N_2, \dots$ dizisinin tamamı $N_1$ ile kodlanmıştır. $\mathbb{F}_7$ üzerinde $y^2 = x^3 - x$ için zeta fonksiyonu $(1 + 7T^2)/((1 - T)(1 - 7T))$'dir.

## E için Riemann hipotezi

$s$ karmaşık olsun ve $T = q^{-s}$ alın. Böylece $\zeta_E(s) = Z(E/\mathbb{F}_q, q^{-s})$ bir $s$ fonksiyonu olur. Bu fonksiyon, [[riemann-zeta-function|Riemann zeta fonksiyonunun]] rolünü oynar. @thm:ecff-zeta-rational içindeki fonksiyonel denklem $s$ ile $1 - s$'yi ilişkilendirir, çünkü $1/(q \cdot q^{-s}) = q^{-(1 - s)}$ olur.

$\zeta_E$'nin sıfırları, $1 - \alpha q^{-s} = 0$ ya da $1 - \bar{\alpha}q^{-s} = 0$ olan $s$ değerleridir, yani $q^s = \alpha$ ya da $q^s = \bar{\alpha}$ olur. $|q^s| = q^{\operatorname{Re} s}$ ve $|\alpha| = |\bar{\alpha}| = \sqrt{q}$ olduğundan her sıfır için $\operatorname{Re} s = \tfrac12$ olur. Bu, [[riemann-hypothesis|Riemann hipotezinin]] benzeridir. Bu sonuç Hasse sınırına denktir. $a^2 > 4q$ olsaydı $T^2 - aT + q$ polinomunun kökleri gerçek, birbirinden farklı ve çarpımları $q$ olurdu. Bu yüzden köklerden birinin mutlak değeri $\sqrt{q}$'dan büyük olurdu. @fig:ecff-roots, $\mathbb{F}_5$ üzerinde ortaya çıkan izler için kökleri gösterir.

::: figure fig:ecff-roots {fig=t4-ecff-roots width=0.7}
$\mathbb{F}_5$ üzerinde izin verilen dokuz iz $a = -4, \dots, 4$ için $T^2 - aT + 5$ polinomunun 18 kökü $\alpha$, $\bar{\alpha}$, karmaşık düzlemde. Hepsi yarıçapı $\sqrt{5}$ olan çember üzerindedir ve $a$ için çiftin gerçek kısmı $a/2$'dir. $y^2 = x^3 + x + 1$ eğrisinin $(-3 \pm i\sqrt{11})/2$ çifti işaretlenmiştir.
:::

Weil aynı sonuçları, $\mathbb{F}_q$ üzerindeki cinsi $g$ olan her pürüzsüz projektif $C$ eğrisi için ispatladı. Zeta fonksiyonu $P(T)/((1 - T)(1 - qT))$'dir. Burada $P \in \mathbb{Z}[T]$ polinomunun derecesi $2g$'dir ve köklerinin mutlak değeri $1/\sqrt{q}$'dur. $g = 1$ için bu, Hasse sınırıyla birlikte @thm:ecff-zeta-rational olur. Weil 1949'da her boyuttaki varyeteler için benzer sonuçları sanı olarak ortaya attı [@weil1949]. Bernard Dwork rasyonelliği 1960'ta, Pierre Deligne ise Riemann hipotezinin benzerini 1974'te ispatladı.

::: check chk:ecff-zeta
1. $\mathbb{F}_5$ üzerinde 8 noktası olan $y^2 = x^3 - x$ için $\#E(\mathbb{F}_{125})$ değerini bulun.
2. $\mathbb{F}_5$ üzerindeki bir eğri için $\alpha = 2 + i$ olsun. Bu eğrinin $\mathbb{F}_5$ ve $\mathbb{F}_{25}$ üzerinde kaç noktası vardır?
3. $y^2 = x^3 + x + 1$ için $Z(E/\mathbb{F}_5, T)$ ifadesini yazın.
:::
