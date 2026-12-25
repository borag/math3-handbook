---
title: İlkel eleman teoremi
source: content/A5-galois-theory/04-separability-normality/06-sepn-primitive.md
source_hash: "cccff2b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$ eşitliğini gösterdi (@prop:fext-sqrt2-sqrt3). İki elemanın ürettiği bir cismin aslında tek elemanla üretildiği ortaya çıktı. Bu kısım, bunun sonlu ayrılabilir genişlemelerde her zaman olduğunu gösterir. Basit genişlemeler, üzerinde en kolay çalışılan genişlemelerdir, çünkü $K(\gamma) \cong K[x]/(m_\gamma)$ olur (@thm:fext-simple-structure).

$L/K$ bir genişleme olsun. $L = K(\gamma)$ olacak şekilde bir $\gamma \in L$ elemanına $L/K$ genişlemesinin **ilkel eleman**ı (primitive element) denir.

## Teorem

::: theorem thm:sepn-primitive-element (İlkel eleman teoremi)
Her sonlu ayrılabilir $L/K$ genişlemesinin bir ilkel elemanı vardır. Daha açık söylersek, $L = K(\alpha, \beta)$ sonlu olsun, $\beta$ elemanı $K$ üzerinde ayrılabilir olsun ve $K$ sonsuz olsun. O zaman sonlu sayıda $c \in K$ dışında bütün $c \in K$ için $L = K(\alpha + c\beta)$ olur.
:::

::: lean thm:sepn-primitive-element
:::

Bu, **ilkel eleman teoremi**dir (primitive element theorem). İkinci ifadede yalnızca $\beta$'nın ayrılabilir olması gerekir. $\alpha$ herhangi bir cebirsel eleman olabilir.

::: proof
$K$ sonlu olsun. O zaman $L$ sonludur ve sıfırdan farklı elemanlarının $L^\times$ grubu A3, @prop:fab-field-cyclic gereğince devirlidir. $L^\times$ grubunun bir üreteci $\gamma$ için $L = K(\gamma)$ olur, çünkü $L$'nin sıfırdan farklı her elemanı $\gamma$'nın bir kuvvetidir.

$K$ sonsuz olsun ve $L = K(\alpha, \beta)$ olsun, $\beta$ ayrılabilir olsun. $K$ üzerinde $f = m_\alpha$ ve $g = m_\beta$ olsun. $M$, $L$'nin $f$ ve $g$ polinomlarının üzerinde parçalandığı bir genişlemesi olsun. $\alpha = \alpha_1, \dots, \alpha_r$, $f$'nin $M$ içindeki kökleri; $\beta = \beta_1, \dots, \beta_s$ ise $g$'nin kökleri olsun. $g$ ayrılabilir olduğundan bu kökler birbirinden farklıdır. $j \neq 1$ ve her $i$ için $\alpha_i + c\beta_j = \alpha + c\beta$ denkleminin en çok bir $c$ çözümü vardır, o da şudur:
$$ c = \frac{\alpha_i - \alpha}{\beta - \beta_j} . $$
Böylece en çok $r(s - 1)$ tane $c \in K$ elemanı kötüdür. $K$ sonsuz olduğundan bunların hepsinden kaçınan bir $c \in K$ seçebiliriz.

$\gamma = \alpha + c\beta$ ve $E = K(\gamma)$ olsun, yani $E \subseteq L$. $h(x) = f(\gamma - cx)$ polinomunun katsayıları $E$ içindedir. $h(\beta) = f(\alpha) = 0$ olduğundan $\beta$ bu polinomun bir köküdür. $j \neq 1$ için $c$'nin seçimi gereğince $\gamma - c\beta_j$ hiçbir $\alpha_i$'ye eşit değildir, bu yüzden $h(\beta_j) \neq 0$ olur. Böylece $\beta$, $h$ ve $g$ polinomlarının $M$ içindeki tek ortak köküdür. $g$'nin kökleri farklı olduğundan $M[x]$ içinde $\gcd(h, g) = x - \beta$ olur.

$h$ ve $g$ ikisi de $E[x]$ içindedir ve @thm:sepn-multiple-root teoreminin 2. maddesi gereğince bunların en büyük ortak böleni $E[x]$ içinde de $M[x]$ içindeki ile aynıdır. Yani $x - \beta \in E[x]$ ve $\beta \in E$ olur. O zaman $\alpha = \gamma - c\beta \in E$ ve $L = K(\alpha, \beta) \subseteq E$ olur. Dolayısıyla $L = K(\gamma)$.

Son olarak $L/K$ sonlu ve ayrılabilir olsun, $K$ sonsuz olsun. $L = K(\alpha_1, \dots, \alpha_n)$ yazın ve her $\alpha_i$ ayrılabilir olsun. İkinci ifadeyi $n - 1$ kez kullanırsak $K(\alpha_1, \alpha_2) = K(\gamma_2)$, sonra $K(\gamma_2, \alpha_3) = K(\gamma_3)$ olur ve böyle devam ederek $L = K(\gamma_n)$ elde ederiz.
:::

İspat yapıcıdır. $c$'nin kötü değerleri, $\alpha_i + c\beta_j$ sayılarından ikisinin çakıştığı değerlerdir. @fig:sepn-primitive içindeki resim, $\sqrt 2$ ve $\sqrt 3$ için bu sayıları $c$ cinsinden doğrular olarak çizer.

::: figure fig:sepn-primitive {fig=a5-sepn-primitive width=0.95}
$\pm\sqrt 2 \pm c\sqrt 3$ biçimindeki dört değer, $c$ cinsinden doğrular olarak, küçültülmüş yükseklikle çizilmiştir. $\sqrt 3$'ün işareti aynı olan doğrular paraleldir. Doğrular $c = 0$ ve $c = \pm\sqrt{2/3} \approx \pm 0.816$ noktalarında birbirini keser. $c = 1$ için dört değer farklıdır, bu yüzden $\sqrt 2 + \sqrt 3$ sayısının dört eşleniği vardır ve derecesi 4'tür.
:::

::: example ex:sepn-sqrt23-primitive (Q(√2, √3) için bir ilkel eleman)
$\alpha = \sqrt 2$ ve $\beta = \sqrt 3$ olsun. Kötü değerler, $\beta_j = -\sqrt 3$ için $\alpha_i + c\beta_j = \sqrt 2 + c\sqrt 3$ denkleminin çözümleridir. Bunlar $\alpha_i = \sqrt 2$ için $c = 0$ ve $\alpha_i = -\sqrt 2$ için $c = -\sqrt 2/\sqrt 3$ değerleridir. İkincisi irrasyoneldir. Bu yüzden sıfırdan farklı her $c \in \mathbb{Q}$ işe yarar ve $\gamma = \sqrt 2 + \sqrt 3$ bir ilkel elemandır. Minimal polinomu $x^4 - 10x^2 + 1$'dir (@ex:fext-minpoly-sqrt23).

İspat bize $\sqrt 2$ ve $\sqrt 3$'ü $\gamma$'dan nasıl geri bulacağımızı da söyler. Burada $\gamma^3 = 11\sqrt 2 + 9\sqrt 3$ olduğundan şunlar bulunur:
$$ \sqrt 2 = \tfrac12(\gamma^3 - 9\gamma) , \qquad \sqrt 3 = \tfrac12(11\gamma - \gamma^3) . $$
:::

Bir ilkel eleman bütün ara cisimleri görür. $K \subseteq E \subseteq K(\gamma)$ ise $m_{\gamma, E}$ minimal polinomu $m_{\gamma, K}$'yi böler ve @exr:sepn-artin alıştırması, $E$'nin $K$ üzerinde bu polinomun katsayıları tarafından üretildiğini gösterir. @fig:sepn-primitive-lattice içindeki resim, $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin kafesini bu şekilde etiketler. $m_{\gamma, K}$ polinomunun sonlu sayıda monik böleni olduğundan, basit bir genişlemenin sonlu sayıda ara cismi vardır.

::: figure fig:sepn-primitive-lattice {fig=a5-sepn-primitive-lattice width=0.95}
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin ara cisimleri; her biri, $\gamma = \sqrt 2 + \sqrt 3$ elemanının o cisim üzerindeki minimal polinomuyla etiketlenmiştir. Her polinom $L$ üzerinde $x^4 - 10x^2 + 1$ polinomunu böler ve katsayıları cismi üretir: $x^2 - 2\sqrt 2x - 1$ için $\sqrt 2$, $x^2 - 2\sqrt 3x + 1$ için $\sqrt 3$ ve $x^2 - (5 + 2\sqrt 6)$ için $\sqrt 6$.
:::

::: example ex:sepn-cbrt2-omega-primitive (Q(∛2, ω) için bir ilkel eleman)
$\theta = \sqrt[3]{2}$ ve $L = \mathbb{Q}(\theta, \omega)$ olsun, derecesi 6'dır. $c = 1$ ile $\gamma = \theta + \omega$ elemanını deneyin. $L$'nin altı otomorfizması (@prop:splf-cbrt2-s3), $\gamma$'yı $a \in \{0, 1, 2\}$ ve $b \in \{1, 2\}$ için $\omega^a\theta + \omega^b$ değerine gönderir. Bu altı değer farklıdır. $a \neq a'$ iken $\omega^a\theta + \omega^b = \omega^{a'}\theta + \omega^{b'}$ olsaydı $\theta \in \mathbb{Q}(\omega)$ olurdu ve $3 \nmid 2$ olduğundan bu imkânsızdır. Demek ki $a = a'$ ve sonra $b = b'$ olur. Her değer $m_\gamma$'nın bir köküdür (@prop:splf-roots-permuted), bu yüzden $m_\gamma$'nın derecesi 6'dır ve $L = \mathbb{Q}(\gamma)$ olur.

$m_\gamma$'yı bulmak için $(\gamma - \omega)^3 = 2$ olduğuna dikkat edin. $(x - \omega)^3 - 2$ polinomunu eşleniği $(x - \omega^2)^3 - 2$ ile çarpın. $(x - \omega)(x - \omega^2) = x^2 + x + 1$ ve $(x - \omega)^3 + (x - \omega^2)^3 = 2x^3 + 3x^2 - 3x - 2$ olduğundan şunu buluruz:
$$ m_\gamma = (x^2 + x + 1)^3 - 2(2x^3 + 3x^2 - 3x - 2) + 4 = x^6 + 3x^5 + 6x^4 + 3x^3 + 9x + 9 . $$
:::

## c için arama

$\mathbb{Q}$ üzerinde ispat bir arama verir: $c = 1, 2, 3, \dots$ değerlerini deneyin ve $\alpha + c\beta$ elemanının derecesi $[L : \mathbb{Q}]$ olduğunda durun. Paket, minimal polinomu Bölüm 1'deki `numfield` ile, $\gamma$'nın kuvvetleri arasındaki ilk doğrusal bağımlılıktan hesaplar.

::: algorithm alg:sepn-primitive-search (İlkel eleman arama)
1. $c = 1, 2, \dots$ için:
2. | $\mathbb{Q}[x, y]/(f(x), g(y))$ içinde $\gamma \gets \alpha + c\beta$ olsun
3. | $m \gets$ $\gamma$'nın minimal polinomu olsun
4. | $\deg m = \deg f \cdot \deg g$ ise: $c$ ve $m$ döndürün
:::

```go file=examples/A5/separable/separable.go region=primitive
m, n, err := SumMinPoly(f, g, c)
if err != nil {
    return 0, nil, err
}
if m.Degree() == n { // [Q(gamma) : Q] = [Q(alpha, beta) : Q]
    return c, m, nil
}
```

Algoritma $[L : \mathbb{Q}] = \deg f \cdot \deg g$ olduğunu varsayar. Bu, dereceler aralarında asal olduğunda ve buradaki örneklerde doğrudur. $\sqrt 2$ ve $\sqrt 3$ için ve $\sqrt[3]{2}$ ve $\omega$ için algoritma $c = 1$'de, yukarıdaki polinomlarla durur. Teoriye göre en çok $r(s - 1)$ tane $c$ değeri işe yaramaz, bu yüzden arama en çok $r(s - 1) + 1$ denemeden sonra biter.

## Ayrılabilirlik olmadan

Teorem ayrılamaz genişlemelerde geçerli değildir. En küçük örnek iki değişken gerektirir.

::: proposition prop:sepn-no-primitive (İlkel elemanı olmayan bir genişleme) {lean="none: the statement is about the field of rational functions in two variables over F_p, and the degree computation in Lean is long and left to a later pass"}
$L = \mathbb{F}_p(s, t)$, $\mathbb{F}_p$ üzerinde iki değişkenli rasyonel fonksiyonlar cismi olsun ve $K = \mathbb{F}_p(s^p, t^p)$ olsun. O zaman $[L : K] = p^2$ olur ve her $\gamma \in L$ için $L \neq K(\gamma)$ olur.
:::

::: proof
Her $\gamma \in L$ için $\gamma^p \in K$ olur. Gerçekten, $a, b \in \mathbb{F}_p[s, t]$ için $\gamma = a/b$ ve $\gamma^p = a^p/b^p$ olur. $p$. kuvvet alma dönüşümü bir halka homomorfizmasıdır (@prop:idom-frobenius-hom) ve $\mathbb{F}_p$'yi sabit bırakır. Yani $a^p$ ve $b^p$, $s^p$ ve $t^p$ cinsinden polinomlardır. Böylece $\gamma$, $x^p - \gamma^p \in K[x]$ polinomunun bir köküdür ve $[K(\gamma) : K] \leq p$ olur.

Şimdi $[L : K] = p^2$ olduğunu gösterelim. $s^p, t^p \in K$ olduğundan $L = K(s, t)$ cismi, $K$ üzerinde $0 \leq i, j < p$ için $s^it^j$ biçimindeki $p^2$ tek terimli tarafından gerilir. Bunlar doğrusal bağımsızdır. $\sum c_{ij}s^it^j = 0$ olsun, burada $c_{ij} \in K$ ve hepsi 0 değil. Ortak bir paydayla çarparak her $c_{ij} \in \mathbb{F}_p[s^p, t^p]$ alabiliriz. $c_{ij}s^it^j$ içindeki her $s^at^b$ tek terimlisi için $p$ modülünde $a \equiv i$ ve $b \equiv j$ olur. Bu yüzden farklı $(i, j)$ için terimler birbirini yok edemez ve her $c_{ij}s^it^j$ sıfır olur, bu bir çelişkidir.

Böylece her $K(\gamma)$ cisminin derecesi en çok $p < p^2 = [L : K]$ olur ve hiçbir $\gamma$ ilkel eleman değildir.
:::

Burada $s$, $x^p - s^p = (x - s)^p$ polinomunun bir köküdür, bu yüzden $L/K$ ayrılabilir değildir ve teorem uygulanmaz. Steinitz, sonlu bir genişlemenin ancak ve ancak sonlu sayıda ara cismi varsa bir ilkel elemanı olduğunu gösterdi (@exr:sepn-steinitz). Önermedeki genişlemenin sonsuz sayıda ara cismi vardır: $c \in K$ için $K(s + ct)$ cisimleri (@exr:sepn-infinitely-many). Mathlib teoremi `Field.exists_primitive_element` olarak ifade eder.

::: check chk:sepn-primitive
1. $\alpha = \sqrt 2$ ve $\beta = \sqrt 5$ için hangi $c \in \mathbb{Q}$ değerleri $\alpha + c\beta$ ile bir ilkel eleman vermez?
2. $\gamma = \sqrt 2 + \sqrt 3$ için $\gamma^3$'ü hesaplayarak $\sqrt 2 \in \mathbb{Q}(\sqrt 2 + \sqrt 3)$ olduğunu gösterin.
3. @prop:sepn-no-primitive önermesinde $p = 2$ iken $s + t$ elemanının $K$ üzerindeki minimal polinomu nedir?
:::
