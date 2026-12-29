---
title: f(x + 1) = x f(x) kuralını sağlayan bir fonksiyon daha
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/01-gmfn-opening.md
source_hash: "6f48b857"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x > 0$ için $G(x) = \Gamma(x) \, (1 + 0.1 \sin 2\pi x)$ olsun. Bu, @fig:gmfn-impostor içindeki kesikli fonksiyondur. $p(x) = 1 + 0.1 \sin 2\pi x$ çarpanının periyodu 1'dir ve $p(1) = 1$'dir. Demek ki
$$ G(1) = 1 , \qquad G(x + 1) = x \Gamma(x) \, p(x) = x G(x) \quad \text{şu değerlerin her biri için: } x > 0 . $$ {#eq:gmfn-impostor}
Buradan, her $n \ge 0$ tam sayısı için $G(n + 1) = n!$ çıkar. $G$ fonksiyonu pozitiftir, her mertebeden türevi vardır ve $\Gamma$ değildir: $x = \frac14$'te çarpan $1.1$'dir.

Kural ile 1'deki değer, $(0, \infty)$ üzerinde bir fonksiyonu belirlemez. Hatta geriye büyük bir serbestlik bırakır.

::: example ex:gmfn-all-solutions (Kuralın bütün çözümleri)
$f$, $(0, \infty)$ üzerinde $f(x + 1) = x f(x)$ kuralını sağlayan herhangi bir fonksiyon olsun. $p = f / \Gamma$ koyun. O zaman $p(x + 1) = \frac{x f(x)}{x \Gamma(x)} = p(x)$'tir, dolayısıyla $p$'nin periyodu 1'dir. Tersine, $p$'nin periyodu 1 ise $f = p \Gamma$ kuralı sağlar. Demek ki çözümler, $p$ periyodu 1 olan bir fonksiyon olmak üzere, tam olarak $p \Gamma$ fonksiyonlarıdır. $f$'nin $(0, 1]$ üzerindeki değerlerini istediğimiz gibi seçebiliriz; kural ötekilerin hepsini verir.
:::

Demek ki bir özellik daha gerekir ve bu özelliğin, uygulamada karşılaşılan fonksiyonlar için kontrol edilmesi kolay olmalıdır. $p$ çarpanı sabit olmalıdır. Bu bölüm bunu zorunlu kılan iki özellik verir.

- *Gerçek eksende bir özellik.* $p$ çarpanı dalgalarını her $[n, n + 1]$ aralığında aynı yükseklikle yineler. $\ln f = \ln \Gamma + \ln p$ fonksiyonunda da bu dalgalar vardır. $x$ büyük olduğunda $\ln \Gamma$'nın grafiği, uzunluğu 1 olan bir aralıkta neredeyse doğru olur. Demek ki $\ln p$'nin dalgaları orada, grafiğin aşağı doğru büküldüğü yerler olarak görünmek zorundadır. $\ln f$ dışbükeyse böyle yerler yoktur ve $p$ sabittir.
- *Karmaşık düzlemde bir özellik.* Periyodu 1 olan ve sabit olmayan holomorf bir $p$ fonksiyonu, $\operatorname{Im} z \to \pm\infty$ yönlerinin en az birinde hızlı büyür. Örneğin $|\sin 2\pi(x + iy)|$, $\frac12 e^{2\pi |y|}$ gibi büyür. $|\Gamma(x + iy)|$ fonksiyonu, $e^{-\pi |y|/2}$ ile $|y|$'nin bir kuvvetinin çarpımı gibi 0'a gider ve bu, çarpımı küçük tutmaya yetmez. $f$, $1 \le \operatorname{Re} z < 2$ şeridinde sınırlıysa $p$ sabittir.

Birinci düşünce Bohr ve Mollerup teoremine, ikincisi Wielandt teoremine götürür. @sec:gmfn-bohr-mollerup kısmı ikisini de ispatlar. İspatlar yukarıdaki tasvirleri kullanmaz, ama onları izler.

::: check chk:gmfn-opening
1. @eq:gmfn-impostor eşitliğini $x = \frac14$'te kontrol edin: $G(\frac14) / \Gamma(\frac14)$ ve $G(\frac54) / \Gamma(\frac54)$ oranlarını hesaplayın.
2. $(0, \infty)$ üzerinde sürekli, $f(1) = 1$, her $x > 0$ için $f(x + 1) = x f(x)$ ve $f(\frac12) = 0$ olan bir $f$ fonksiyonu bulun.
3. Her $x > 0$ için $f(x + 1) = x f(x)$ olsun ve $f / \Gamma$'nın $x \to \infty$ iken bir limiti olsun. Bir $c$ sabitiyle $f = c \, \Gamma$ olduğunu gösterin.
:::
