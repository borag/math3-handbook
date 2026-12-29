---
title: Aritmetiğin doğru cümleleri
source: content/F8-model-theory/08-omitting-types/01-omty-opening.md
source_hash: "a283221f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölümün girişi, doğal sayılar üzerindeki bütün doğru cümlelerin modellerine baktı. Bu kısım resmi tiplerle yazar, her modelin gerçeklediği bir tip ile en az bir modelin atladığı bir tip bulur ve bölümün sorularını ortaya koyar.

## Her modelin içerdikleri

$T = \operatorname{Th}(\mathfrak{N})$ doğru aritmetik, yani $\mathfrak{N}$ standart modelinde (@def:pa-standard-model) doğru olan $\mathcal{L}_A$-cümlelerinin kümesi olsun. $\mathfrak{N} \models \mathsf{PA}$ olduğundan $T$'nin her $\mathfrak{M}$ modeli $\mathsf{PA}$'nın bir modelidir. @prop:pa-standard-initial gereğince sayı terimlerinin $\bar{n}^{\mathfrak{M}}$ değerleri ikişer ikişer farklıdır ve $\mathfrak{M}$'nin bir başlangıç dilimini oluşturur. Öbür her eleman bunların hepsinin üstündedir.

$5$ elemanına bakın. $x = \bar{5}$ formülü, $T$'nin her modelinde tam olarak bir eleman için, sayı teriminin değeri için doğrudur. Bu değerin $\emptyset$ üzerindeki tipi her modelde aynıdır, çünkü bir $\psi(x)$ formülü onun için ancak ve ancak $\psi(\bar{5})$ cümlesi $T$ içindeyse doğrudur. Demek ki $x = \bar{5}$ formülü $\operatorname{tp}(5)$ tipinin tamamına karar verir: her $\psi \in \operatorname{tp}(5)$ için şu geçerlidir:
$$ T \models \forall x \, (x = \bar{5} \to \psi(x)) . $$
$T \models \exists x \, (x = \bar{5})$ olduğundan $T$'nin her modeli $\operatorname{tp}(5)$ tipini gerçekler.

## Bir modelin atlayabildiği bir tip

Şöyle olsun:
$$ \Sigma(x) = \{\bar{n} < x : n \in \mathbb{N}\} . $$
$\Sigma$'nın her sonlu parçasının $\mathfrak{N}$ içinde bir çözümü vardır: parçada geçen en büyük $n$'nin üstünde bir sayı. Demek ki $\Sigma$, $T$'nin bir kısmi tipidir. $T$'nin standart olmayan bir modeli onu standart olmayan elemanlarının her biriyle gerçekler ve böyle modeller vardır (@thm:pa-nonstandard-exists). $\mathfrak{N}$ modeli onu atlar, çünkü hiçbir doğal sayı bütün doğal sayıların üstünde değildir.

Hiçbir formül $\Sigma$'ya, $x = \bar{5}$'in $\operatorname{tp}(5)$'e karar verdiği gibi karar vermez. $\varphi(x)$'in, $T \models \exists x \, \varphi$ ve her $\sigma \in \Sigma$ için $T \models \forall x \, (\varphi \to \sigma)$ olan bir $\mathcal{L}_A$-formülü olduğunu varsayalım. O zaman en az bir $n \in \mathbb{N}$ için $\mathfrak{N} \models \varphi(n)$ olur. $\overline{n+1} < x$, $\Sigma$ içinde olduğundan $\mathfrak{N} \models n + 1 < n$ elde ederiz; bu yanlıştır.

Demek ki $\operatorname{tp}(5)$ tipinin, tamamını gerektiren bir formülü vardır ve her model onu gerçekler. $\Sigma$ tipinin böyle bir formülü yoktur ve en az bir model onu atlar. Kısım 8.2 ve 8.3, sayılabilir bir dilde durumun tam olarak bu olduğunu ispatlar.

## Sorular

$T$ teorisinin birçok sayılabilir modeli vardır: standart model ve sıra tipi $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$ olan standart olmayan modeller (@thm:pa-order-type). Bunların arasında $\mathfrak{N}$, her modelin içine elemanter olarak gömülmesi anlamında en küçüğüdür. Gerçekten de $n \mapsto \bar{n}^{\mathfrak{M}}$ dönüşümü her formülü korur, çünkü $\mathfrak{N} \models \psi(n)$, ancak ve ancak $\psi(\bar{n}) \in T$ ise geçerlidir. Bu, bölümün sorularına götürür.

1. Sayılabilir bir model hangi tipleri atlayabilir? Bunu Kısım 8.2 ve 8.3 cevaplar.
2. Her tam teorinin bu türden bir en küçük modeli var mıdır? Kısım 8.4'e bakın. En büyük sayılabilir model doygun bir modeldir ve Kısım 8.5 onun ne zaman var olduğunu söyler.
3. Bir teorinin izomorfizma farkıyla ne zaman tam olarak bir sayılabilir modeli vardır? Bunu Kısım 8.6 cevaplar.
4. Tam bir teorinin kaç sayılabilir modeli olabilir? Kısım 8.7 ve 8.8 kısmi cevaplar verir.
5. Bir aritmetik modeline, bütün elemanlarının üstünde elemanlar ekleyip modelin, elemanlarıyla birlikte, teorisini koruyabilir miyiz? Kısım 8.9 evet der.

::: check chk:omty-opening

1. $T$'nin her modelinde tam olarak bir çözümü olan ve $\varphi(x) \to \bar{2} < x$'in her modelde doğru olduğu bir $\varphi(x)$ formülü bulun.
2. $\{x \neq \bar{n} : n \in \mathbb{N}\}$'nin $T$'nin bir kısmi tipi olduğunu ve $\mathfrak{N}$'nin onu atladığını gösterin.
3. $n \mapsto \bar{n}^{\mathfrak{M}}$ dönüşümünün, $\mathfrak{N}$'nin $T$'nin her $\mathfrak{M}$ modeli içine yalnızca bir gömmesi değil, neden bir elemanter gömmesi olduğunu açıklayın.
:::
