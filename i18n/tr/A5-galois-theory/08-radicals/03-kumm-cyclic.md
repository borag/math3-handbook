---
title: Devirli genişlemeler
source: content/A5-galois-theory/08-radicals/03-kumm-cyclic.md
source_hash: "7cfaced1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:kumm-pure, $n$. dereceden birim kökler mevcutken bir $n$. dereceden kök eklemenin devirli bir genişleme verdiğini söyler. Bu kısım karşıtını ispatlar: derecesi $n$ olan her devirli genişleme bir $n$. dereceden kök tarafından üretilir. Kök, genişlemeden eşleniklerin ağırlıklı bir toplamıyla, yani Lagrange rezolventiyle kurulur.

## Lagrange rezolventleri

::: definition def:kumm-resolvent (Lagrange rezolventi)
$L/K$, grubu $\sigma$ tarafından üretilen $n$ mertebeli devirli bir grup olan bir Galois genişlemesi olsun. $\zeta \in K$ için $\zeta^n = 1$ olsun ve $\theta \in L$ olsun. $\theta$'nın $\zeta$'ya göre **Lagrange rezolventi** (Lagrange resolvent) şu toplamdır:
$$ (\zeta, \theta) = \theta + \zeta\sigma(\theta) + \zeta^2\sigma^2(\theta) + \dots + \zeta^{n-1}\sigma^{n-1}(\theta) . $$
:::

::: lean def:kumm-resolvent
:::

Rezolvent, $\theta$'nın eşleniklerinin toplamıdır ve her eşleniğin ağırlığı bir birim köktür (@fig:kumm-resolvent). $\sigma$'yı uygulamak her eşleniği bir yer kaydırır. $\sigma$, $\zeta \in K$ elemanını sabit bıraktığı için, ayrıca $\sigma^n = 1$ ve $\zeta^n = 1$ olduğu için,
$$ \sigma((\zeta, \theta)) = \sum_{k=0}^{n-1} \zeta^k\sigma^{k+1}(\theta) = \zeta^{-1}\sum_{k=0}^{n-1} \zeta^{k+1}\sigma^{k+1}(\theta) = \zeta^{-1}(\zeta, \theta) . $$
Yani $\sigma$ rezolventi $\zeta^{-1}$ ile çarpar ve $\sigma((\zeta, \theta)^n) = \zeta^{-n}(\zeta, \theta)^n = (\zeta, \theta)^n$ olur. $n$. kuvvet bütün grup tarafından sabit bırakılır, bu yüzden $K$ içindedir.

::: figure fig:kumm-resolvent {fig=a5-kumm-resolvent width=0.85}
$x^3 - 3x + 1$ polinomunun devirli kübik cisminde $\theta = 2\cos(2\pi/9)$ elemanının $\omega$'ya göre Lagrange rezolventi. $\theta$, $\sigma(\theta)$, $\sigma^2(\theta)$ eşlenikleri gerçek eksen üzerindedir. $1$, $\omega$, $\omega^2$ ile ağırlıklandırılınca toplamları $(\omega, \theta) = 3e^{2\pi i/9}$ olur ve bunun küpü $27\omega$, $\mathbb{Q}(\omega)$ içindedir.
:::

## Devirli genişlemeler Kummer genişlemeleridir

::: theorem thm:kumm-cyclic (Devirli genişlemeler)
$K$, karakteristiği 0 olan ve ilkel bir $n$. dereceden birim kök $\zeta$ içeren bir cisim olsun. $L/K$, grubu $n$ mertebeli devirli bir grup olan bir Galois genişlemesi olsun. O zaman $\beta^n \in K$ olacak biçimde bir $\beta \in L$ için $L = K(\beta)$ olur.
:::

::: proof
$\sigma$, $\operatorname{Gal}(L/K)$ grubunu üretsin. $1, \sigma, \dots, \sigma^{n-1}$ otomorfizmaları birbirinden farklıdır ve her biri $L^\times$ grubunun bir $L^\times \to L^\times$ karakterine kısıtlanır. Katsayılarının hepsi 0 olmadığı için Dedekind teoremi (@thm:ftgt-dedekind) gereğince şu birleşim $L^\times$ üzerinde özdeş olarak 0 değildir:
$$ \theta \mapsto \theta + \zeta\sigma(\theta) + \dots + \zeta^{n-1}\sigma^{n-1}(\theta) $$
Bu yüzden $\beta = (\zeta, \theta) \neq 0$ olacak biçimde bir $\theta \in L^\times$ vardır. Yukarıda hesaplandığı gibi her $j$ için $\sigma^j(\beta) = \zeta^{-j}\beta$ ve $\beta^n \in K$ olur. $\zeta$ ilkel ve $\beta \neq 0$ olduğundan $j = 0, \dots, n - 1$ için $\zeta^{-j}\beta$ elemanları birbirinden farklıdır. Bu yüzden $\operatorname{Gal}(L/K)$ içinde $\beta$'yı yalnızca birim eleman sabit bırakır. Temel teorem (@thm:ftgt-fundamental) gereğince $\operatorname{Gal}(L/K(\beta)) = 1$ olması $K(\beta) = L$ demektir.
:::

::: lean thm:kumm-cyclic
:::

@thm:kumm-pure ve @thm:kumm-cyclic birlikte şunu söyler. Karakteristiği 0 olan ve ilkel bir $n$. dereceden birim kök içeren bir cisim üzerinde, derecesi $n$ olan devirli genişlemeler tam olarak $x^n - a$ indirgenemez olacak biçimdeki $K(\sqrt[n]{a})$ cisimleridir. İspat ayrıca $\sqrt[n]{a}$ elemanının nasıl bulunacağını da söyler: $(\zeta, \theta)$ rezolventlerinden biri 0 olmayana kadar deneyin. Çoğu zaman $\theta$, $L$ cisminin bir üreteci olabilir.

::: example ex:kumm-cyclic-cubic (Kummer genişlemesi olarak devirli bir kübik)
$K = \mathbb{Q}(\omega)$ olsun ve $L$, $x^3 - 3x + 1$ polinomunun $K$ üzerindeki parçalanma cismi olsun. Kökleri @pit:kumm-contained tuzağındaki gibi $a_1 = 2\cos(2\pi/9)$, $a_2 = a_1^2 - 2$ ve $a_4 = a_2^2 - 2$ elemanlarıdır. $a_1$'in $\mathbb{Q}$ üzerindeki derecesi 3 ve $K$'nın derecesi 2 olduğu için bu kübik $K$ üzerinde indirgenemezdir. Yani $L = K(a_1)$ cismi $K$ üzerinde 3. dereceden devirlidir ve $\sigma(a_1) = a_2$, $\sigma(a_2) = a_4$, $\sigma(a_4) = a_1$ olur. $\theta = a_1$ için rezolventler şunlardır:
$$ r_1 = a_1 + \omega a_2 + \omega^2 a_4, \qquad r_2 = a_1 + \omega^2 a_2 + \omega a_4 . $$
$\zeta = e^{2\pi i/9}$ olsun, böylece $a_k = \zeta^k + \zeta^{-k}$ ve $\omega = \zeta^3$ olur. O zaman $\omega a_2 = \zeta^5 + \zeta$ ve $\omega^2 a_4 = \zeta + \zeta^2$ olduğundan şunu buluruz:
$$ r_1 = 3\zeta + \zeta^2 + \zeta^5 + \zeta^8 = 3\zeta + \zeta^2(1 + \omega + \omega^2) = 3\zeta . $$
Karmaşık eşlenik alma $r_2 = \bar r_1 = 3\zeta^{-1}$ verir. Yani $r_1^3 = 27\omega$, $r_2^3 = 27\omega^2$ ve $r_1 r_2 = 9$ olur. $a_1 + a_2 + a_4 = 0$ olduğundan rezolventleri toplamak şunu verir:
$$ a_1 = \frac{r_1 + r_2}{3} = \frac{\sqrt[3]{27\omega} + \sqrt[3]{27\omega^2}}{3} , $$
burada küpkökler çarpımları 9 olacak biçimde seçilir. Böylece @thm:kumm-cyclic teoreminin vaat ettiği gibi $L = K(\zeta) = K(\sqrt[3]{\omega})$ olur: $\zeta = r_1/3$ elemanı $L$ içindedir ve $a_1 = \zeta + \zeta^{-1}$ elemanı $K(\zeta)$ içindedir.
:::

Aşağıdaki algoritma sayısal köklerin rezolventlerini hesaplar. $\theta, \sigma(\theta), \dots, \sigma^{n-1}(\theta)$ eşlenikleri devirli sıralarıyla verildiğinde $(\zeta, \theta)$ rezolventini ve onun $n$. kuvvetini oluşturur. $n$. kuvvet $K$ içinde olmalıdır. Bu da eşleniklerin sırası için bir kontrol sağlar.

::: algorithm alg:kumm-resolvent (Sayısal eşleniklerin Lagrange rezolventi)
1. $r_k = \sigma^k(\theta)$ olmak üzere $r_0, \dots, r_{n-1}$, $\theta$'nın eşlenikleri olsun
2. $s \gets 0$ ve $z \gets 1$ alın
3. $k = 0, \dots, n - 1$ için: $s \gets s + z r_k$, sonra $z \gets z\zeta$
4. $s$ ve $s^n$ değerlerini döndürün
:::

```go file=examples/A5/radicals/radicals.go region=resolvent
var s complex128
zk := complex(1, 0)
for _, x := range r {
    s += zk * x // the weight z^k on the k-th root
    zk *= z
}
return s
```

Lagrange rezolventleri 1771'de, kübik ve dördüncü derece denklemlerin neden çözülebildiğini açıklamak için buldu [@lagrange1771]. Kübik için rezolventin küpü $r_1^3$, köklerin altı permütasyonu altında yalnızca iki değer alır: $r_1^3$ ve $r_2^3$ (@exr:splf-lagrange). Bu iki değer bir ikinci derece denklemin kökleridir. Beşinci derece için benzer rezolvent çok fazla değer alır ve Lagrange hiçbir formülün olmadığından şüphelendi.

::: check chk:kumm-cyclic
1. $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $K = \mathbb{Q}(\sqrt 2)$ olsun ve $\sigma(\sqrt 3) = -\sqrt 3$ olsun. $(-1, \sqrt 2 + \sqrt 3)$ rezolventini ve karesini hesaplayın.
2. $\zeta = 1$ ile $(1, \theta)$ nedir? Neden üreteç olarak işe yaramaz?
3. @ex:kumm-cyclic-cubic örneğinde $\sigma(r_1)$ ve $\sigma(r_2)$ değerlerini $r_1$ ve $r_2$ cinsinden hesaplayın.
:::
