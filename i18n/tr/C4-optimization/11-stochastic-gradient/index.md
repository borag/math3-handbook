---
title: "Stokastik gradyan yöntemleri"
source: content/C4-optimization/11-stochastic-gradient/index.md
source_hash: "db4a823e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

On katsayıyı $1000$ satırlık veriye en küçük karelerle uydurun. Fonksiyon, her satır için bir terim olmak üzere $1000$ terimin ortalamasıdır ve Bölüm 6'daki gradyan inişi her adımda bütün bu terimlerin gradyanlarını hesaplar. Bunun yerine rastgele tek bir satır alın ve onun teriminin gradyanı boyunca, maliyetin binde biriyle bir adım atın.

@fig:sgd-opening içindeki resim, $1000$ satırlı ve $10$ bilinmeyenli bir problemde iki yöntemi aynı iş miktarı için karşılaştırır. Veri üzerinden bir geçiş sonunda gradyan inişi bir adım atmıştır ve $f(x) - f^*$ farkı $0.156$'dır. Rastgele satırlı yöntem $1000$ adım atmıştır ve farkı $0.0042$'dir, yani neredeyse kırk kat küçüktür. Bundan sonra rastgele yöntem iyileşmeyi bırakır ve yaklaşık $25$ geçişten sonra gradyan inişi onun altına iner.

::: figure fig:sgd-opening {fig=c4-sgd-opening width=1}
$1000$ satırlı ve $10$ bilinmeyenli bir en küçük kareler probleminde gradyan inişinin ve stokastik gradyan inişinin $f(x) - f^*$ farkı, satırlar üzerinden yapılan geçiş sayısına karşı. $1/L$ adımlı gradyan inişi her geçişte bir adım atar ve farkı $25$ geçişten sonra $10^{-3}$'ün altındadır. $0.1$ adımlı stokastik gradyan inişi her geçişte $1000$ adım atar. Farkı bir geçişten sonra $4.2 \cdot 10^{-3}$'tür, sonra $2.6 \cdot 10^{-4}$ ile $6.5 \cdot 10^{-3}$ arasında inip çıkar.
:::

Rastgele gradyan ortalamada doğrudur, bu yüzden yöntem minimum noktasından uzakta hızlı ilerler. Minimum noktasının yakınında gürültüsü gradyan kadar büyüktür ve yöntem, adımının belirlediği bir düzeyde durur. Daha küçük adımlar, daha büyük örneklemler, yinelemelerin ortalamaları ve düzeltilmiş gradyanlar bu düzeyi, her biri farklı bir maliyetle, düşürür.

@sec:sgd-finite-sums ile @sec:sgd-rates arasındaki kısımlar yöntemi kurar ve hızlarını ispatlar. @sec:sgd-minibatch ile @sec:sgd-adaptive arasındaki kısımlar gürültüsünü azaltır ya da adımlarını uyarlar ve bir Bağlantı kısmı bölümü P1'deki beklenen değerlere bağlar.

Programlar `examples/C4/stochastic/` içindedir. Her şekil, sayılarını kontrol eden ve `figs/C4/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- veriye uydurma problemini, yansız bir stokastik gradyanı olan sonlu bir toplam olarak yazmak;
- stokastik gradyan inişini çalıştırmak ve iki evresini ve gürültü tabanını $n$ sayının ortalaması için kesin formüllerle açıklamak;
- dışbükey fonksiyonlar için $RG/\sqrt{k}$ ve kuvvetli dışbükey fonksiyonlar için $G^2/(\mu^2 k)$ hızını ve sabit bir adımın tabanını ispatlamak;
- bir yığın büyüklüğü ve bir adım planı seçmek ve yinelemelerin ortalamasını kullanmak;
- SVRG'yi çalıştırmak, gürültüsünün minimum noktasında yok olduğunu ispatlamak ve maliyetini gradyan inişininkiyle karşılaştırmak;
- AdaGrad ve Adam için neyin ispatlandığını ve neyin ispatlanmadığını söylemek.

## Ön koşullar

Bölüm 2'yi bilmeniz gerekir: dışbükey fonksiyonlar ile birinci mertebe koşulu (@eq:cvxf-first-order) ve Jensen eşitsizliği (@eq:cvxf-jensen), L-pürüzsüz ve kuvvetli dışbükey fonksiyonlar (@def:cvxf-l-smooth, @def:cvxf-strongly-convex) ile sınırları (@eq:cvxf-descent, @eq:cvxf-strong-lower, @eq:cvxf-sufficient-decrease) ve Hesse matrisi testi (@prop:cvxf-hessian-bounds). Bölüm 6'yı bilmeniz gerekir: gradyan inişi ve hızları (@thm:gdes-convex-rate, @thm:gdes-strong-rate). Bölüm 7 ağır top yöntemini (@def:nest-heavy-ball) verir. Bölüm 10 ise alt gradyan yöntemini ve hızını (@thm:prox-subgradient-rate) verir; bu bölüm onun ispatını beklenen değerlerle tekrarlar. S21'den bir [[random-variable-school|rastgele değişkenin]] [[expected-value|beklenen değerini]], [[linearity-of-expectation|beklenen değerin doğrusallığını]] (@thm:rvr-linearity) ve [[variance-school|varyansı]] kurallarıyla (@thm:rvr-shortcut, @prop:rvr-var-linear, @thm:rvr-independent) bilmeniz gerekir.
