---
title: Bir kardinalin kendisiyle çarpımı
source: content/F3-set-theory/06-cardinals/04-crd-hessenberg.md
source_hash: "526fedb9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımdaki eşleme, $\aleph_0 \cdot \aleph_0 = \aleph_0$ olduğunu gösterir. Bu kısmın ana teoremi aynı olguyu her sonsuz kardinal için söyler: $\kappa \cdot \kappa = \kappa$. İspat, ordinal ikililerin üzerine bir iyi sıralama koyar ve tümevarımla $\omega_\alpha$ içindeki ikililerin tipinin $\omega_\alpha$ olduğunu gösterir.

## Kanonik sıralama

Cantor'un listesi ikilileri $x + y$ köşegenine göre sıralar. Daha büyük ordinaller için Bölüm 5'teki toplama simetrik değildir ve biz bunun yerine maksimumu kullanırız. İkililer, @fig:crd-opening içindeki gibi kare kare listelenir.

::: definition def:crd-canonical-order (Kanonik sıralama)
Ordinal ikililer için şu durumlardan biri sağlanıyorsa $(\alpha, \beta) \lhd (\gamma, \delta)$ yazılır:

1. $\max(\alpha, \beta) < \max(\gamma, \delta)$, ya da
2. $\max(\alpha, \beta) = \max(\gamma, \delta)$ ve $\alpha < \gamma$, ya da
3. $\max(\alpha, \beta) = \max(\gamma, \delta)$, $\alpha = \gamma$ ve $\beta < \delta$.

Bu bağıntı, ordinal ikililerin kanonik sıralamasıdır.
:::

::: lean def:crd-canonical-order
:::

Sıralama önce kabukları karşılaştırır ve bir kabuğun içinde sözlük sıralamasıdır. Yani ikilileri $(\max(\alpha, \beta), \alpha, \beta)$ üçlüsüne göre, soldan sağa karşılaştırarak sıralar.

::: proposition prop:crd-canonical-order (Kanonik sıralama bir iyi sıralamadır)
1. Her $\theta$ ordinali için kanonik sıralama, $\theta \times \theta$ üzerinde bir iyi sıralamadır.
2. $\delta = \max(\beta, \gamma)$ ise $(\beta, \gamma)$ ikilisinin her öncülü $(\delta + 1) \times (\delta + 1)$ içinde yer alır.
3. $\theta \times \theta$ kümesi, bütün ordinal ikililer üzerindeki kanonik sıralamanın bir başlangıç dilimidir.
:::

::: proof
1. $(\alpha, \beta) \mapsto (\max(\alpha, \beta), \alpha, \beta)$ dönüşümü birebirdir ve kanonik sıralamayı $\theta \times \theta \times \theta$ üzerindeki sözlük sıralamasına taşır. Bu sıralama, @prop:wo-lex-product iki kez kullanılarak bir iyi sıralamadır. Bir iyi sıralamanın alt kümesi iyi sıralıdır.
2. Bir $(\alpha, \alpha')$ öncülü için $\max(\alpha, \alpha') \le \delta$ olur, yani $\alpha \le \delta$ ve $\alpha' \le \delta$.
3. $(\alpha, \alpha') \lhd (\beta, \gamma)$ ve $\beta, \gamma < \theta$ ise $\max(\alpha, \alpha') \le \max(\beta, \gamma) < \theta$ olur, yani $(\alpha, \alpha') \in \theta \times \theta$.
:::

::: lean prop:crd-canonical-order
:::

$\omega \times \omega$ üzerinde $n \times n$ karesi ilk $n^2$ ikiliyi içerir. $m$ kabuğu önce $(0, m), \dots, (m - 1, m)$ biçimindeki $m$ ikiliyi, sonra $(m, 0), \dots, (m, m)$ biçimindeki $m + 1$ ikiliyi içerir. Bu, her ikilinin yerini verir.

::: algorithm alg:crd-canonical-order ($\omega \times \omega$ kanonik sıralamasında yer)
1. girdi: $(x, y)$ doğal sayı ikilisi
2. $m = \max(x, y)$ olsun, yani ikilinin kabuğu
3. $x < m$ ise: $m^2 + x$ değerini döndürün
4. değilse: $m^2 + m + y$ değerini döndürün
:::

Go dilinde yer ve tersi şöyledir:

```go file=examples/F3/pairing/pairing.go region=canonical
m := max(x, y) // the shell of the pair
if x < m {
    return m*m + x // (0, m), (1, m), ..., (m-1, m)
}
return m*m + m + y // then (m, 0), (m, 1), ..., (m, m)
```

```go file=examples/F3/pairing/pairing.go region=canonical-inverse
m := isqrt(z) // the shell: m*m <= z < (m+1)*(m+1)
r := z - m*m
if r < m {
    return r, m
}
return m, r - m
```

Testler, yerin sıralamayla uyuştuğunu, yani ancak ve ancak $(a, b)$ ikilisinin yeri daha küçükse $(a, b) \lhd (c, d)$ olduğunu kontrol eder. Testler ayrıca $n \le 300$ için her $n \times n$ karesinin $n^2$'nin altındaki yerleri aldığını kontrol eder. Demek ki $\omega \times \omega$ üzerindeki kanonik sıralamanın tipi $\omega$'dır.

## Hessenberg teoremi

::: theorem thm:crd-hessenberg (Hessenberg teoremi)
Her $\alpha$ ordinali için $\omega_\alpha \times \omega_\alpha$ üzerindeki kanonik sıralamanın sıra tipi $\omega_\alpha$'dır. Dolayısıyla $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$ olur ve her sonsuz $\kappa$ kardinali için $\kappa \cdot \kappa = \kappa$ olur.
:::

::: proof
@thm:tfr-induction ile $\alpha$ üzerinde tümevarım kullanırız. Sonucun her $\xi < \alpha$ için geçerli olduğunu varsayalım ve $\theta$, $\omega_\alpha \times \omega_\alpha$ üzerindeki kanonik sıralamanın tipi olsun.

Önce $\omega_\alpha \le \theta$ olduğunu gösterelim. $\beta \mapsto (\beta, \beta)$ dönüşümü $\omega_\alpha$'yı $\omega_\alpha \times \omega_\alpha$ içine gönderir ve sırayı korur. Bir iyi sıralamadan bir iyi sıralamaya giden sıra koruyan bir dönüşüm tipi düşüremez. Görüntüsünün tipi $\omega_\alpha$'dır ve bir iyi sıralamanın bir alt kümesinin tipi, bütünün tipinden büyük olamaz.

Şimdi $\omega_\alpha < \theta$ olduğunu varsayalım. O zaman $\theta$'dan $\omega_\alpha \times \omega_\alpha$'ya giden izomorfizma, $\omega_\alpha$ ordinalini bir $(\beta, \gamma)$ ikilisine gönderir. Bu ikilinin öncülleri tipi $\omega_\alpha$ olan bir küme oluşturur, yani sayıları $\aleph_\alpha$'dır. $\delta = \max(\beta, \gamma)$ olsun. @prop:crd-canonical-order gereğince bu öncüllerin hepsi $(\delta + 1) \times (\delta + 1)$ içinde yer alır.

$\delta < \omega_\alpha$ ve $\omega_\alpha$ sonsuz bir limit ordinal olduğundan $\delta + 1 < \omega_\alpha$ olur. $\mu = |\delta + 1|$ olsun. $\omega_\alpha$ başlangıç ordinali olduğundan $\mu < \aleph_\alpha$ olur. $\mu$ sonlu ise $\mu \cdot \mu$ sonludur. $\mu$ sonsuz ise @prop:crd-alephs gereğince bir $\xi < \alpha$ için $\mu = \aleph_\xi$ olur ve tümevarım hipotezine göre $\mu \cdot \mu = \mu$ olur. Her iki durumda da $|(\delta + 1) \times (\delta + 1)| < \aleph_\alpha$ olur. Oysa bu küme $\aleph_\alpha$ öncül içerir ve bu yanlıştır. Demek ki $\theta = \omega_\alpha$.

Sıra tipinin $\omega_\alpha$ olması, $\omega_\alpha \times \omega_\alpha$ kümesinden $\omega_\alpha$ üzerine bir birebir örten dönüşüm verir, yani $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$. Her sonsuz kardinal bir $\aleph_\alpha$'dır.
:::

::: lean thm:crd-hessenberg
:::

@fig:crd-canonical-square içindeki resim ispatın adımını gösterir. $\omega_\alpha$ yerindeki ikilinin $\aleph_\alpha$ öncülü olurdu ama bunların hepsi, onları alamayacak kadar küçük bir karenin içinde kalır.

::: figure fig:crd-canonical-square {fig=f3-crd-canonical-square width=0.45}
$\omega_\alpha \times \omega_\alpha$ kanonik sıralamasında bir ikilinin öncülleri. $\max(\beta, \gamma) = \delta$ olduğunda $(\beta, \gamma)$ ikilisinden önceki her ikili, gölgeli $(\delta + 1) \times (\delta + 1)$ karesinin içindedir.
:::

Teorem, biri sonsuz olan herhangi iki kardinalin toplamını ve çarpımını belirler.

::: proposition prop:crd-max (Toplamlar ve çarpımlar maksimumdur)
$\kappa$ ve $\lambda$ kardinal olsun ve en az biri sonsuz olsun. O zaman

$$
\kappa + \lambda = \max(\kappa, \lambda),
$$

ve ikisi de sıfırdan farklıysa $\kappa \cdot \lambda = \max(\kappa, \lambda)$ olur.
:::

::: proof
$\mu = \max(\kappa, \lambda)$ olsun, bu sonsuz bir kardinaldir. @prop:crd-laws içindeki madde 5 gereğince ve $2 \le \mu$ olduğundan,

$$
\mu \le \kappa + \lambda \le \mu + \mu = 2 \cdot \mu \le \mu \cdot \mu = \mu,
$$

olur. Sonda @thm:crd-hessenberg kullanılmıştır. $\kappa$ ve $\lambda$ sıfırdan farklıysa $\mu = \mu \cdot 1 \le \kappa \cdot \lambda \le \mu \cdot \mu = \mu$ olur.
:::

::: lean prop:crd-max
:::

Böylece $\aleph_3 + \aleph_5 = \aleph_3 \cdot \aleph_5 = \aleph_5$ ve $\aleph_0 \cdot \aleph_1 = \aleph_1$ olur. $\aleph_\alpha$ büyüklüğündeki bir küme, $\aleph_\alpha$ büyüklüğünde iki kümenin ayrık birleşimidir ve $\aleph_\alpha$ büyüklüğünde $\aleph_\alpha$ tane kümenin de ayrık birleşimidir. Tümevarımla, her sonsuz $\kappa$ ve her $n \ge 1$ doğal sayısı için $\kappa^n = \kappa$ olur. Burada $\kappa^n$, $n$ tane $\kappa$ çarpanının çarpımıdır.

::: pitfall
Bu kısmın her adımı bir iyi sıralama kullanır. İyi sıralaması olmayan bir $A$ kümesi için ZF, $A \times A \approx A$ olduğunu ispatlamaz. Tarski, “her sonsuz $A$ kümesi için $A \times A \approx A$” önermesinin seçim aksiyomunu gerektirdiğini ispatladı.
:::

::: check chk:crd-hessenberg
1. $\omega \times \omega$ kümesinin ilk on ikilisini kanonik sıralamada listeleyin.
2. @alg:crd-canonical-order algoritmasıyla kanonik sıralamada $30$. yerde hangi ikili vardır?
3. $\aleph_2 + \aleph_0 \cdot \aleph_1$ ve $\aleph_\omega \cdot 5$ değerlerini hesaplayın.
:::
