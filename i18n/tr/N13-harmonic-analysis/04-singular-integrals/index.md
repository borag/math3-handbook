---
title: "Calderón-Zygmund tekil integralleri"
source: content/N13-harmonic-analysis/04-singular-integrals/index.md
source_hash: "f84c9ad7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde $u(x) = e^{-|x|^2}$'yi alın. Laplasyeni $\Delta u = (4|x|^2 - 4) \, u$'dur ve öteki ikinci türevlerinden biri $\partial_1 \partial_2 u = 4 x_1 x_2 \, u$'dur. @fig:hcz-opening üç fonksiyonu gösteriyor. $\partial_1 \partial_2 u$ ve $\Delta u$'nun $L^2$ normlarının oranı $\frac{1}{\sqrt 8} = 0.354$'tür. En büyük mutlak değerler $\frac2e = 0.736$ ve $4$'tür. Demek ki karışık türev iki normda da Laplasyenden küçüktür.

::: figure fig:hcz-opening {fig=n13-hcz-opening width=0.95}
$|x_1|, |x_2| \le 2.5$ karesi üzerinde $u = e^{-|x|^2}$ fonksiyonu, Laplasyeni ve $\partial_1 \partial_2 u$ türevi. Mavi pozitif, kırmızı negatiftir. Her resmin kendi ölçeği vardır: en büyük mutlak değerler $1$, $4$ ve $0.736$'dır.
:::

Laplasyen, $n$ tane saf ikinci türevin toplamıdır ve bu toplamda büyük terimler birbirini götürebilir. $\Delta u$'nun yalnızca $L^p$'deki büyüklüğünü bildiğimizi varsayalım. Öyle bir $C$ sabiti var mıdır ki her $u$ için
$$ \lVert \partial_i \partial_j u \rVert_p \le C \, \lVert \Delta u \rVert_p $$ {#eq:hcz-question}
olsun, yoksa $\partial_i \partial_j u$, $\Delta u$'dan çok daha büyük olabilir mi? $p = 2$ için Fourier dönüşümü $1$ sabitini verir. $p = 1$ ve $p = \infty$ için, $n \ge 2$ ise böyle bir sabit yoktur. Bu bölümün teoremi, $1 < p < \infty$ olan her $p$ için bir sabitin bulunduğunu söyler. Teorem, çekirdeğinin büyüklüğü $|x|^{-n}$ olan ve biraz pürüzsüzlük ile yeterince birbirini götürme taşıyan bütün operatörler için geçerlidir. Bu, kitabın dönüm noktasıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- integrallenebilir bir fonksiyonu bir yükseklikte, sınırlı bir parçaya ve ayrık küpler üzerinde integrali $0$ olan parçalara kesmek;
- $L^2$ üzerinde bir sınırı ve pürüzsüz bir çekirdeği olan bir operatörün $L^1$ üzerinde bir zayıf sınırı ve $1 < p < \infty$ için $L^p$ üzerinde sınırları olduğunu ispatlamak;
- bir çekirdek üzerindeki üç koşulla, kesilmelerinin $L^p$ üzerinde sınırlı olup olmadığına ve yakınsayıp yakınsamadığına karar vermek;
- homojen bir çekirdeğin sembolünü hesaplamak ve tek fonksiyon olan bir çekirdeği doğrular üzerindeki Hilbert dönüşümüyle sınırlamak;
- bütün ikinci türevleri Laplasyenle sınırlamak için Riesz dönüşümlerini kullanmak;
- bütün kesilmeleri aynı anda denetlemek ve hemen her yerde yakınsaklığı ispatlamak;
- teoremi, değerleri bir Hilbert uzayında olan fonksiyonlar için kullanmak;
- bir tablonun kesimini ve bir simit üzerindeki tekil integralleri hesaplamak.

## Ön koşullar

Bölüm 1'den @sec:hmx-dyadic kısmının durma küpleri, zayıf $L^p$ (@def:hmx-weak-lp) ve Kolmogorov eşitsizliği (@prop:hmx-kolmogorov) gerekir. Bölüm 2'den Marcinkiewicz teoremi (@thm:hip-marcinkiewicz) ve Hölder eşitsizliğinin karşıtı (@lem:hip-converse) gerekir. N6'dan kutupsal koordinatlar (@thm:cvar-polar), Young eşitsizliği (@prop:lsp-young-convolution) ve maksimal fonksiyon (@thm:ldiff-maximal-inequality) gerekir. N8'den Plancherel teoremi (@thm:plch-plancherel), $L^2$ üzerindeki çarpanlar (@def:fpde-multiplier) ve $L^2$ üzerindeki Hilbert dönüşümü (@thm:plch-hilbert-unitary) gerekir. Bölüm 3, $L^p$ üzerindeki Hilbert dönüşümünü ele alır ve bu bölümün modelidir, ama buradaki hiçbir ispat ona bağlı değildir.

Fonksiyonlar karmaşık değerlidir ve $L^p$'deki bir fonksiyon bir Borel fonksiyonuyla temsil edilir. Bir çekirdek gerçekse operatörü gerçek fonksiyonları gerçek fonksiyonlara götürür ve bütün sınırlar onlar için geçerlidir. $f(\rho x)$ fonksiyonu için $f_\rho$ yazarız. $S^{n-1}$ küresinin, $\sigma(S^{n-1}) = n \omega_n$ olan $\sigma$ yüzey ölçüsü vardır. $n = 1$ için küre $\{1, -1\}$'dir ve $\sigma$ onun noktalarını sayar. Yalnızca $n$'ye bağlı bir sabit için $C_n$ yazarız. Bu sabit satırdan satıra değişebilir.
