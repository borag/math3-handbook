---
title: Tamlık iş başında
source: content/N1-calculus/03-completeness/index.md
source_hash: "6eac71eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'de yakınsaklığın her ispatı bilinen bir $L$ limitinden başladı ve $\lvert a_n - L \rvert$ ifadesini sınırladı. Çoğu zaman limiti bilmezsiniz. Heron'un $2, \tfrac32, \tfrac{17}{12}, \tfrac{577}{408}, \dots$ sayıları azalarak $\sqrt{2}$'ye yaklaşır, ama yalnızca rasyonel sayıları bilseydiniz, bu sayıların yaklaştığı sayıya bir ad veremezdiniz. $1 + \tfrac14 + \tfrac19 + \dots + 1/n^2$ kısmi toplamları büyür ve 2'nin altında kalır. Limitleri olan $\pi^2/6$'yı bulmak ise zordur. Bu bölüm, böyle dizilerin yakınsadığını limiti adlandırmadan ispatlar. Her ispat Bölüm 1'deki tamlık aksiyomunu kullanır ve her biri $\mathbb{Q}$ içinde geçersizdir.

@fig:cpl-monotone-bounded ilk ve temel aracı gösteriyor: üstten sınırlı artan bir dizinin limiti, supremumudur.

::: figure fig:cpl-monotone-bounded {fig=n1-monotone-bounded width=1}
$a_n = 2n/(n + 1)$ dizisi, yani $1, \tfrac43, \tfrac32, \tfrac85, \dots$, artar ve supremumu $s = 2$'dir. $\varepsilon = \tfrac14$ için $a_8 = \tfrac{16}{9}$ terimi, $s - \varepsilon$ değerinin üstüne çıkan ilk terimdir. Dizi arttığı için sonraki her terim, $s - \varepsilon$ ile $s$ arasındaki gölgeli bandın içinde kalır.
:::

Bu tek teoremden $e$ sayısını, sınırlı diziler üzerine Bolzano ve Weierstrass teoremini ve Cauchy ölçütünü elde ederiz. Cauchy ölçütü yakınsaklığa terimlerden karar verir ve limite ihtiyaç duymaz. Son kısım, yakınsamayan sınırlı bir dizinin nasıl yayıldığını üst limit ve alt limit ile ölçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- monoton ve sınırlı bir dizinin yakınsadığını ispatlamak ve bunu bir özyinelemeyle verilen dizilerde kullanmak;
- $e$ sayısını $(1 + 1/n)^n$ ifadesinin limiti olarak tanımlamak ve onun için sınırlar vermek;
- alt diziler bulmak ve bir dizinin ıraksadığını onlarla ispatlamak;
- Bolzano-Weierstrass teoremini iki yolla ifade etmek ve ispatlamak;
- bir dizinin Cauchy dizisi olup olmadığına karar vermek ve Cauchy ölçütünü kullanmak;
- sınırlı bir dizinin üst limitini ve alt limitini hesaplamak;
- Heron yinelemesini kesin rasyonel sayılarla çalıştırmak ve neden yakınsadığını açıklamak.

## Ön koşullar

Bölüm 1'i, özellikle supremumu ve tamlık aksiyomunu (@def:reals-supremum, @def:reals-complete-field) ve iç içe aralıkları (@prop:reals-nested-intervals) bilmeniz gerekir. Bölüm 2'den limit tanımını (@def:sequence-limit), limitlerin cebirini (@thm:limit-algebra), sıralama kurallarını (@prop:limit-preserves-le) ve sıkıştırma teoremini (@thm:squeeze) bilmeniz gerekir. F1'den tümevarımı ve Bernoulli eşitsizliğini (F1, Bölüm 7) bilmeniz gerekir.
