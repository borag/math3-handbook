---
title: "Bir kökün sl_2'si"
source: content/A9-lie-algebras/06-root-space-decomposition/06-rtsp-sl2.md
source_hash: "84fbbccc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_3$'te $E_{12}$, $E_{21}$ ve $E_{11} - E_{22}$ matrisleri $\mathfrak{sl}_2$'nin bir kopyasını gerer. Bu kopya $\pm(\varepsilon_1 - \varepsilon_2)$ kök çiftine aittir. Bu kısım, $L$'nin her kökü için böyle bir kopya bulur ve sonra $L$'yi bu kopyanın bir modülü olarak inceler.

## Bir kök ve negatifi

@cor:rtsp-form-on-h sonucundaki, her $h \in H$ için $\kappa(t_\lambda, h) = \lambda(h)$ olan $t_\lambda \in H$ elemanını hatırlayın.

::: lemma lem:rtsp-root-facts (Kökler hakkında ilk olgular)
$\Phi$, $L$'nin $H$'ye göre köklerinin kümesi olsun.

1. $\Phi$, $H^*$'ı gerer.
2. $\alpha \in \Phi$ ise $-\alpha \in \Phi$'dir.
3. $\alpha \in \Phi$, $x \in L_\alpha$ ve $y \in L_{-\alpha}$ ise $[x, y] = \kappa(x, y)t_\alpha$'dır. Demek ki $[L_\alpha, L_{-\alpha}] = \mathbb{C}t_\alpha$'dır.
4. $\alpha \in \Phi$ ise $\alpha(t_\alpha) = \kappa(t_\alpha, t_\alpha) \neq 0$'dır.
:::

::: proof
1. $\Phi$, $H^*$'ı germiyorsa $H$'de öyle bir $h \neq 0$ vardır ki her $\alpha \in \Phi$ için $\alpha(h) = 0$ olur. O zaman $h$, $H$ ile ve her $L_\alpha$ ile değişmelidir, dolayısıyla $h$, $L$'nin merkezindedir. Yarı basit bir cebirin merkezi $0$'dır (@prop:nsol-no-abelian); bu bir çelişkidir.

2. @prop:rtsp-orthogonality gereğince $\dim L_{-\alpha} = \dim L_\alpha \neq 0$'dır.

3. @prop:rtsp-decomposition gereğince $[x, y] \in H$'dir. $h \in H$ olsun. Form değişmezdir, dolayısıyla
$$ \kappa(h, [x, y]) = \kappa([h, x], y) = \alpha(h)\kappa(x, y) = \kappa(h, t_\alpha)\kappa(x, y) = \kappa(h, \kappa(x, y)t_\alpha) . $$
$\kappa$'nın $H$'ye kısıtlaması dejenere değildir, dolayısıyla $[x, y] = \kappa(x, y)t_\alpha$'dır. Bu, $[L_\alpha, L_{-\alpha}] \subseteq \mathbb{C}t_\alpha$ olduğunu gösterir. $L_\alpha$'daki bir $x \neq 0$ için $\kappa(x, y) \neq 0$ olan bir $y \in L_{-\alpha}$ vardır (@prop:rtsp-orthogonality). Demek ki iki uzay eşittir.

4. Eşitlik, $h = t_\alpha$ ile $t_\alpha$'nın tanımıdır. $\alpha(t_\alpha) = 0$ olduğunu varsayın. $\kappa(x, y) = 1$ olan $x \in L_\alpha$ ve $y \in L_{-\alpha}$ seçin. O zaman $[x, y] = t_\alpha$, $[t_\alpha, x] = \alpha(t_\alpha)x = 0$ ve $[t_\alpha, y] = -\alpha(t_\alpha)y = 0$'dır. Demek ki $K = \mathbb{C}x + \mathbb{C}y + \mathbb{C}t_\alpha$, $[K, K] = \mathbb{C}t_\alpha$ ve $[K, [K, K]] = 0$ olan bir alt cebirdir. Çözülebilirdir, $\operatorname{ad}_L K$ da öyledir. @cor:nsol-triangular gereğince $L$'nin, $z \in K$ olan bütün $\operatorname{ad} z$'lerin üst üçgen olduğu bir tabanı vardır. O zaman $\operatorname{ad} t_\alpha = [\operatorname{ad} x, \operatorname{ad} y]$, köşegeni $0$ olan bir üst üçgen matristir, dolayısıyla nilpotenttir. Ama $t_\alpha \in H$'dir, dolayısıyla $\operatorname{ad} t_\alpha$ aynı zamanda köşegenleştirilebilirdir. Demek ki $\operatorname{ad} t_\alpha = 0$'dır ve $t_\alpha$, $0$ olan merkezin içindedir. Bu, $\alpha \neq 0$ ile çelişir.
:::

::: lean lem:rtsp-root-facts
:::

Demek ki bir $\alpha$ kökü için $\alpha(t_\alpha)$'ya bölebiliriz.

::: definition def:rtsp-coroot (Eş kökler)
$\alpha \in \Phi$ olsun. $\alpha$'nın **eş kök**ü (coroot) şu elemandır:
$$ h_\alpha = \frac{2}{\kappa(t_\alpha, t_\alpha)}\,t_\alpha \in H . $$ {#eq:rtsp-coroot}
:::

::: lean def:rtsp-coroot
:::

Çarpan, $\mathfrak{sl}_2$'deki $h$ ve $e$ için olduğu gibi, $\alpha(h_\alpha) = 2$ yapar. $t_{-\alpha} = -t_\alpha$ olduğundan $h_{-\alpha} = -h_\alpha$'dır. Eş kök, $[L_\alpha, L_{-\alpha}]$ doğrusunun, $\alpha$'nın üzerinde $2$ değerini aldığı biricik elemanıdır. Bu, onu Killing formu olmadan hesaplamanın bir yolunu verir.

::: theorem thm:rtsp-sl2-of-root (Bir kökün $\mathfrak{sl}_2$ kopyası)
$\alpha \in \Phi$ olsun ve $e_\alpha \in L_\alpha$ sıfırdan farklı olsun. O zaman şu eşitlikleri sağlayan bir $f_\alpha \in L_{-\alpha}$ vardır:
$$ [h_\alpha, e_\alpha] = 2e_\alpha, \qquad [h_\alpha, f_\alpha] = -2f_\alpha, \qquad [e_\alpha, f_\alpha] = h_\alpha . $$ {#eq:rtsp-triple}
Demek ki $S_\alpha = \mathbb{C}e_\alpha \oplus \mathbb{C}h_\alpha \oplus \mathbb{C}f_\alpha$, $L$'nin $\mathfrak{sl}_2(\mathbb{C})$'ye izomorf bir alt cebiridir.
:::

::: proof
@prop:rtsp-orthogonality gereğince $\kappa(e_\alpha, y) \neq 0$ olan bir $y \in L_{-\alpha}$ vardır. $\kappa(e_\alpha, f_\alpha) = 2/\kappa(t_\alpha, t_\alpha)$ olan $f_\alpha$'yı elde etmek için $y$'yi bir sayıyla çarpın. @lem:rtsp-root-facts lemmasının 3. maddesine göre $[e_\alpha, f_\alpha] = \kappa(e_\alpha, f_\alpha)t_\alpha = h_\alpha$'dır. $\alpha(h_\alpha) = 2$ olduğundan ve $e_\alpha$ ile $f_\alpha$, $\alpha$ ve $-\alpha$ için kök vektörleri olduğundan öteki iki eşitlik de geçerlidir. Üç eleman $0$ değildir ve @eq:rtsp-decomposition ayrışımının üç farklı toplam teriminin içindedir, dolayısıyla doğrusal bağımsızdır. Eşitlikler, $\mathfrak{sl}_2$'deki $e, h, f$'nin eşitlikleridir.
:::

::: lean thm:rtsp-sl2-of-root
:::

Demek ki her kök $L$'de bir [[sl2-triple|$\mathfrak{sl}_2$-üçlüsü]] verir. $\mathfrak{sl}_n$'de $\alpha = \varepsilon_i - \varepsilon_j$ kökünün üçlüsü şudur:
$$ e_\alpha = E_{ij}, \qquad f_\alpha = E_{ji}, \qquad h_\alpha = E_{ii} - E_{jj} . $$ {#eq:rtsp-sln-triple}
@fig:rtsp-sl2-of-root içindeki resim $\mathfrak{sl}_3$'teki üç kopyayı gösterir.

::: figure fig:rtsp-sl2-of-root {fig=a9-rtsp-sl2-of-root width=0.85}
$\pm(\varepsilon_1 - \varepsilon_2)$, $\pm(\varepsilon_2 - \varepsilon_3)$ ve $\pm(\varepsilon_1 - \varepsilon_3)$ kök çiftleri için $\mathfrak{sl}_3$'te $\mathfrak{sl}_2$'nin üç kopyası. Her panel, matrisin kopyanın kullandığı dört yerini gölgeler.
:::

::: example ex:rtsp-coroot-sl3 ($\mathfrak{sl}_3$'teki eş kökler)
$\alpha = \varepsilon_1 - \varepsilon_2$ için @ex:rtsp-t-sl3 örneğinde $t_\alpha = \tfrac16(E_{11} - E_{22})$ bulduk. Demek ki $\kappa(t_\alpha, t_\alpha) = \alpha(t_\alpha) = \tfrac13$ ve $h_\alpha = 6t_\alpha = E_{11} - E_{22}$'dir. Bu, @eq:rtsp-sln-triple ile uyuşur. Burada ispattaki gibi $\kappa(e_\alpha, f_\alpha) = 6\operatorname{tr}(E_{12}E_{21}) = 6 = 2/\tfrac13$'tür.

$\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$ ve $\varepsilon_1 - \varepsilon_3$'ün eş kökleri $\operatorname{diag}(1, -1, 0)$, $\operatorname{diag}(0, 1, -1)$ ve $\operatorname{diag}(1, 0, -1)$'dir. Burada üçüncüsü ilk ikisinin toplamıdır. Kısım 6.9'da $h_{\alpha + \beta} \neq h_\alpha + h_\beta$ olan bir $\alpha + \beta$ köküyle karşılaşırız.
:::

## Kök uzayları birer doğrudur

Şimdi $L$, $\operatorname{ad}$ ile $S_\alpha$'nın bir modülüdür. Böyle bütün modülleri biliyoruz: bunlar $V(m)$ modüllerinin toplamlarıdır. $V(m)$'de $h$'nin özdeğerleri, her biri $1$ katlılığıyla, $m, m - 2, \dots, -m$'dir (@thm:sltw-classification). Bunu $L$'nin, $\alpha$'nın gerdiği doğruya ait parçasına uygularız.

::: theorem thm:rtsp-dim-one (Kök uzayları birer doğrudur ve kökün kök olan katları yalnızca $\pm\alpha$'dır)
$\alpha \in \Phi$ olsun.

1. $\dim L_\alpha = 1$'dir.
2. $c \in \mathbb{C}$ ve $c\alpha \in \Phi$ ise $c = 1$ ya da $c = -1$'dir.
:::

::: proof
$e_\alpha, h_\alpha, f_\alpha$ ve $S_\alpha$, bir $e_\alpha$ seçimi için @thm:rtsp-sl2-of-root teoremindeki gibi olsun. $M$, $c \in \mathbb{C}$ olan bütün $L_{c\alpha}$ ağırlık uzaylarının direkt toplamı olsun. $c = 0$ için bu uzay $H$'dir ve uzayların yalnızca sonlu sayıda olanı $0$'dan farklıdır. @prop:rtsp-additive gereğince $\operatorname{ad} e_\alpha$, $L_{c\alpha}$'yı $L_{(c + 1)\alpha}$'nın içine, $\operatorname{ad} f_\alpha$ ise $L_{(c - 1)\alpha}$'nın içine götürür. Demek ki $M$ bir $S_\alpha$-modülüdür. $L_{c\alpha}$ üzerinde $h_\alpha$ elemanı $c\alpha(h_\alpha) = 2c$ ile etki eder. $h_\alpha$'nın $M$ üzerindeki özdeğerleri tam sayıdır, dolayısıyla $c\alpha$ bir kök olduğunda $2c \in \mathbb{Z}$'dir. $0$ için özuzay $H$'dir.

*Bildiğimiz iki alt modül.* $H' = \ker\alpha \subseteq H$ olsun; boyutu $\dim H - 1$'dir. $h \in H'$ için $[h, e_\alpha] = \alpha(h)e_\alpha = 0$, $[h, f_\alpha] = 0$ ve $[h, h_\alpha] = 0$'dır. Demek ki $S_\alpha$, $H'$ üzerinde $0$ olarak etki eder ve $H'$ bir alt modüldür. İkinci alt modül $S_\alpha$'dır. $\alpha(h_\alpha) = 2$ olduğundan $h_\alpha \notin H'$'dür. Demek ki $H' \oplus S_\alpha$ toplamı direkttir ve $H = H' \oplus \mathbb{C}h_\alpha$'yı içerir.

*Geri kalanın bütün ağırlıkları tek sayıdır.* Tam indirgenebilirlik gereğince (@prop:sltw-complete-reducibility) $M = H' \oplus S_\alpha \oplus N$ olan bir $N$ alt modülü vardır. $h_\alpha$'nın $M$ üzerinde $0$ için özuzayı $H$'dir ve $H' \oplus S_\alpha$'nın içindedir. Demek ki $0$, $h_\alpha$'nın $N$ üzerindeki bir özdeğeri değildir. $m$'nin çift sayı olduğu her $V(m)$'nin $0$ özdeğeri vardır. Demek ki $N$, $m$'nin tek sayı olduğu $V(m)$ modüllerinin bir toplamıdır ve bütün özdeğerleri tek sayıdır.

*Sonuç.* $h_\alpha$'nın $M$ üzerindeki $2$ özdeğeri $L_\alpha$'ya aittir. $N$'de de $H'$'de de bulunmaz, dolayısıyla $L_\alpha = \mathbb{C}e_\alpha$'dır. Bu, 1. maddedir. $4$ özdeğeri $L_{2\alpha}$'ya aittir ve $H'$, $S_\alpha$, $N$'nin hiçbirinde bulunmaz. Demek ki $2\alpha$ bir kök değildir. Bunu her $\alpha$ kökü için gösterdik: bir kökün iki katı hiçbir zaman bir kök değildir. Demek ki $\tfrac12\alpha$ bir kök değildir, çünkü iki katı $\alpha$ köküdür. Bu, $L_{\alpha/2}$'ye ait olan $1$ özdeğerinin $M$ üzerinde bulunmadığını söyler. Oysa $m$'nin tek sayı olduğu her $V(m)$'nin $1$ özdeğeri vardır. Demek ki $N = 0$ ve $M = H' \oplus S_\alpha = H \oplus \mathbb{C}e_\alpha \oplus \mathbb{C}f_\alpha$'dır. $c\alpha$ katları arasındaki kökler yalnızca $\alpha$ ve $-\alpha$'dır.
:::

::: lean thm:rtsp-dim-one
:::

Teoremin doğrudan iki sonucu vardır. Birincisi, $|\Phi|$ çift sayı olmak üzere $\dim L = \dim H + |\Phi|$'dir. İkincisi, bir kökün üçlüsü ölçek farkıyla biriciktir: $e_\alpha$ bir $c \neq 0$ sayısıyla çarpılabilir, o zaman $f_\alpha$, $c$'ye bölünür. Demek ki $S_\alpha$ alt cebiri yalnızca $\alpha$'ya bağlıdır ve $S_{-\alpha} = S_\alpha$'dır.

## Kökleri ve eş kökleri hesaplama

::: algorithm alg:rtsp-root-spaces (Kökler, üçlüler ve eş kökler)
Girdi: yarı basit bir $L \subseteq \mathfrak{gl}_n$ ve köşegen matrislerden oluşan maksimal bir $H$ toral alt cebiri için @alg:rtsp-weights algoritmasından gelen ağırlık uzayları. Çıktı: her $\alpha$ kökü için bir $e, f, h_\alpha$ üçlüsü.

1. $0$ ağırlığını dışarıda bırakın. Öteki her $\alpha$ ağırlığı bir köktür.
2. $L_\alpha$'nın tek taban vektörü olan $e$'yi ve $L_{-\alpha}$'nın tek taban vektörü olan $f$'yi alın. Uzaylardan biri bir doğru değilse girdide bir hata olduğunu bildirin.
3. $c = [e, f] = ef - fe$'yi ve $[c, e] = \alpha(c)e$'den $\alpha(c)$ sayısını hesaplayın.
4. $e$, $f$ ve $h_\alpha = \tfrac{2}{\alpha(c)}\,c$'yi döndürün.
:::

3\. adımda, iki doğru birbiriyle eşlendiğinden, $\kappa(e, f) \neq 0$ olmak üzere $c = \kappa(e, f)t_\alpha$'dır. Demek ki $\alpha(c) \neq 0$'dır ve $h_\alpha$, doğrunun $\alpha(h_\alpha) = 2$ olan elemanıdır. Program $h_\alpha$'nın köşegenini tutar.

```go file=examples/A9/roots/roots.go region=roots
for _, s := range spaces {
    if s.Weight.isZero() {
        continue
    }
    t := spaces[s.Weight.Neg().key()]
    if t == nil || len(s.Basis) != 1 || len(t.Basis) != 1 {
        return nil, fmt.Errorf("roots: the weight %v has no line, or its negative has none", s.Weight)
    }
    e, f := s.Basis[0], t.Basis[0]
    c := algebras.Bracket(e, f)
    two := new(big.Rat).Quo(big.NewRat(2, 1), value(c, e)) // value(c, e) is alpha(c)
    h := make([]*big.Rat, len(c))
    for i := range c {
        h[i] = new(big.Rat).Mul(two, c[i][i])
    }
    out = append(out, Root{Weight: s.Weight, E: e, F: f, Coroot: h})
}
```

::: example ex:rtsp-root-so3 ($\mathfrak{so}_3$'ün eş kökü)
@ex:rtsp-so3-weights örneğinde $e = E_{13} - E_{32}$ ve $f = E_{23} - E_{31}$ alın. O zaman $ef = -E_{11} - E_{33}$ ve $fe = -E_{22} - E_{33}$'tür, dolayısıyla $c = [e, f] = E_{22} - E_{11}$'dir. $a = E_{11} - E_{22}$ ve $\alpha(a) = 1$ ile $\alpha(c) = -1$ ve $h_\alpha = -2c = 2a = \operatorname{diag}(2, -2, 0)$ buluruz. Üçlü $e, -2f, h_\alpha$'dır. $h_\alpha$'nın $\mathbb{C}^3$ üzerindeki özdeğerleri $2, 0, -2$'dir, dolayısıyla $\mathbb{C}^3$ bu kopyanın $V(2)$ modülüdür.
:::

::: check chk:rtsp-sl2
1. $\alpha \in \Phi$ ve $e_\alpha \in L_\alpha$, $e_\alpha \neq 0$ olsun. @thm:rtsp-sl2-of-root teoremindeki $f_\alpha$ iki biçimde seçilebilir mi?
2. $\kappa(h_\alpha, h_\alpha)$'yı $\kappa(t_\alpha, t_\alpha)$ cinsinden hesaplayın ve sonucu $\mathfrak{sl}_3$ için kontrol edin.
3. Yarı basit bir $L$ için $\dim H = 1$'dir. $\dim L = 3$ olduğunu gösterin.
:::
