---
title: Analitik devam, gama fonksiyonu ve zeta fonksiyonu
source: content/N5-complex-analysis/12-gamma-zeta/index.md
source_hash: "71ebded6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kuvvet serisi, yakınsaklık diskinde bir holomorf fonksiyon tanımlar ve seri çoğu zaman fonksiyon hakkında diskin dışında hiçbir şey söylemez. $\sum z^n$ geometrik serisi yalnızca $|z| < 1$ için yakınsar, ama toplamı olan $\frac{1}{1 - z}$ fonksiyonu $\mathbb{C} \setminus \{1\}$ kümesinde holomorftur. Özdeşlik teoremi, verilen bir bölgeye böyle en çok bir genişletmenin olabileceğini söyler. Bu bölüm fikri kesin hâle getirir ve sayı teorisinin ve analizin iki fonksiyonuna uygular.

İlk olarak N1'den bilinen [[gamma-function]] ele alınır. Euler integrali onu yalnızca $\operatorname{Re} z > 0$ için tanımlar. $\Gamma(z + 1) = z \Gamma(z)$ kuralı ise onu, $0, -1, -2, \dots$ tam sayıları dışında bütün düzleme taşır. İkincisi, yalnızca $\operatorname{Re} s > 1$ için yakınsayan $\zeta(s) = \sum n^{-s}$ zeta fonksiyonudur. Riemann onu $\mathbb{C} \setminus \{1\}$ kümesine devam ettirdi ve $s$ ile $1 - s$ arasında bir simetri buldu. Devam ettirilmiş fonksiyonun sıfırları asalların dağılımını belirler. @fig:gz-opening içindeki resim, şimdiye kadar bulunan bütün sıfırların üzerinde yer aldığı $\operatorname{Re} s = \frac12$ doğrusunda $|\zeta|$ değerini gösteriyor.

::: figure fig:gz-opening {fig=n5-gz-opening width=0.75}
$0 \le t \le 40$ için $|\zeta(\frac12 + it)|$ modülü. $t = 0$ noktasında $1.4604$'tür ve $t = 35.4$ civarında yaklaşık $2.94$'e ulaşır. Aralığın altı noktasında sıfır olur: $14.1347$, $21.0220$, $25.0109$, $30.4249$, $32.9351$ ve $37.5862$. Bunlar, $\zeta$ fonksiyonunun üst yarı düzlemdeki ilk sıfırlarıdır.
:::

İlk üç kısım yollar boyunca analitik devamı, monodromi teoremini ve devam ettirilemeyen serileri ele alır. İki kısım gama fonksiyonunu, son üç kısım zeta fonksiyonunu ve asalları ele alır.

Bölümdeki programlar $\Gamma$ fonksiyonunu karmaşık düzlemde Lanczos yaklaşımıyla, $\zeta$ fonksiyonunu ise hızlandırılmış bir alterne seriyle hesaplar. Bunlarla @fig:gz-opening içindeki sıfırları bulurlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- fonksiyon elemanlarını ve bir yol boyunca devamı tanımlamak, monodromi teoremini ifade etmek, $\sqrt z$ ve $\log z$ fonksiyonlarını verilen yollar boyunca devam ettirmek;
- büyük boşluklu bir serinin yakınsaklık çemberinin ötesine devam ettirilemeyeceğini göstermek;
- gama fonksiyonunu, $n \le 0$ tam sayıları çıkarılmış $\mathbb{C}$ kümesine devam ettirmek ve kutuplarını ile rezidülerini bulmak;
- $\Gamma$ fonksiyonunun çarpım formüllerini, yansıma formülünü ve ikileme formülünü ispatlamak ve beta integrallerini hesaplamak;
- $\zeta$ fonksiyonunun Euler çarpımını ispatlamak, $\zeta$ fonksiyonunu $\mathbb{C} \setminus \{1\}$ kümesine devam ettirmek, fonksiyonel denklemi ifade etmek ve $\zeta(-n)$ değerlerini hesaplamak;
- $\zeta$ fonksiyonunun $\operatorname{Re} s = 1$ doğrusu üzerinde sıfırı olmadığını ispatlamak, asal sayı teoremini ve Riemann hipotezini ifade etmek.

## Ön koşullar

N1'den gama fonksiyonunu ve Euler sabitini (@def:gamma-function, @prop:gamma-factorial, @cor:euler-constant), has olmayan integralleri (@def:improper-integral), Gauss integralini (@thm:gaussian-integral) ve Stirling formülünü (@thm:stirling) bilmeniz gerekir. N3'ten M-testini (@prop:nsp-m-test) bilmeniz gerekir. Bölüm 2'den gerekenler: [[disc-of-convergence]] ve logaritmanın dalları (@thm:cps-cauchy-hadamard, @def:cps-branch-log, @def:cps-power). Bölüm 3'ten homotopiyi ve basit bağlantılı bölgeleri (@def:cint-homotopy, @thm:cint-simply-connected) bilmeniz gerekir. Bölüm 4'ten gerekenler: [[identity-theorem]] (@thm:cif-identity), limitler üzerine Weierstrass teoremi (@thm:cif-weierstrass) ve holomorf integraller (@prop:cif-integral-holomorphic). Bölüm 5 ve 6'dan kutupları, Bernoulli sayılarını ve rezidü toplamlarını (@def:laur-pole, @prop:laur-bernoulli, @prop:res-keyhole, @prop:res-basel) bilmeniz gerekir.
