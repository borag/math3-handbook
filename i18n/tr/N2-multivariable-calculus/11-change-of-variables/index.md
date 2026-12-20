---
title: Değişken değiştirme
source: content/N2-multivariable-calculus/11-change-of-variables/index.md
source_hash: "509f9f2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$R$ yarıçaplı bir dairenin alanı bir çift katlı integraldir ve Fubini teoremi onu $\int_{-R}^{R} 2\sqrt{R^2 - x^2} \, dx$ olarak verir. Bu integral için trigonometrik bir değişken değiştirme gerekir. Kutupsal koordinatlarda daire $0 \le r \le R$, $0 \le \theta \le 2\pi$ dikdörtgenidir ve alan tek satırda $\int_0^{2\pi} \int_0^R r \, dr \, d\theta = \pi R^2$ olur. Yeni olan şey $r$ çarpanıdır. $(r, \theta)$-düzleminde kenarları $dr$ ve $d\theta$ olan küçük bir dikdörtgen, $(x, y)$-düzleminde kenarları $dr$ ve $r \, d\theta$ olan küçük eğri kenarlı bir kutuya gider. Bu yüzden alanı $r$ kat daha büyüktür (@fig:cov-polar-area-element).

::: figure fig:cov-polar-area-element {fig=n2-polar-area-element width=0.6}
Kutupsal koordinatların ızgarası; $r = \text{sabit}$ çemberleri ve $\theta = \text{sabit}$ ışınlarıyla birlikte. Boyalı $r \le \rho \le r + \Delta r$, $\theta \le \phi \le \theta + \Delta\theta$ kutupsal dikdörtgeninin kenarları $\Delta r$ ve yaklaşık $r \, \Delta\theta$'dır. Bu yüzden alanı yaklaşık $r \, \Delta r \, \Delta\theta$'dır. Orijinden uzaktaki kutupsal dikdörtgenler, aynı $\Delta r$ ve $\Delta\theta$ için daha büyüktür.
:::

Bir değişkenli durumda değişken değiştirme kuralı $\int_{\varphi(a)}^{\varphi(b)} f(x) \, dx = \int_a^b f(\varphi(t)) \, \varphi'(t) \, dt$ der. $\varphi'(t)$ çarpanı, $\varphi$'nin $t$ yakınında uzunlukları ne hızla gerdiğini gösterir. Çok değişkenli durumda bir $\boldsymbol{\Phi}$ dönüşümü küçük kutuları paralelkenara yakın kümelere gerer. Hacmin değişimini ölçen çarpan $|\det J_{\boldsymbol{\Phi}}|$'dir, yani Jacobi determinantının mutlak değeridir. Bu bölümün teoremi şunu söyler:
$$ \int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$

Doğrusal dönüşümlerle başlarız; A1, bunlar için hacimlerin $|\det A|$ ile çarpıldığını zaten ispatladı. Buradan integrallere geçeriz. Sonra teoremi, $C^1$ sınıfından ve tersi de $C^1$ olan dönüşümler için ifade ederiz ve ispatlarız: küçük kutular, türevin paralelkenarlarına yakın kümelere gider. Bölümün geri kalanı teoremi kullanır. Kutupsal koordinatlar, $e^{-x^2 - y^2}$ fonksiyonunun düzlem üzerindeki integralini birkaç satırda verir. Böylece $\int e^{-x^2} \, dx = \sqrt\pi$ eşitliğinin ikinci bir ispatı ortaya çıkar. Silindirik ve küresel koordinatlar silindirleri, konileri ve yuvarları ele alır. Bir özyineleme, $\mathbb{R}^n$ içindeki yuvarın hacmini verir. Bu hacim 5 boyuta kadar büyür, sonra 0'a doğru azalır. Son olarak doğrusal değişken değiştirmeler, $\mathbb{R}^n$ üzerinde $e^{-\mathbf{x} \cdot A \mathbf{x}}$ fonksiyonunun integralini verir. Bu, $n$ boyutlu normal dağılımın sabitidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin doğrusal dönüşüm altındaki görüntüsünün hacmini hesaplamak ve bir integralde doğrusal dönüşümle değişken değiştirmek;
- değişken değiştirme teoremini ifade etmek, $|\det J_{\boldsymbol{\Phi}}|$ çarpanını açıklamak ve ispatı izlemek;
- kutupsal, silindirik ve küresel koordinatlarda çift ve üç katlı integralleri hesaplamak;
- $e^{-x^2}$ fonksiyonunun doğru üzerindeki integralini kutupsal koordinatlarda bir çift katlı integralle hesaplamak;
- $\mathbb{R}^n$ içindeki birim yuvarın hacmini hesaplamak ve bu hacmin neden 0'a yakınsadığını açıklamak;
- simetrik pozitif tanımlı bir matrisle $\mathbb{R}^n$ üzerinde Gauss integrallerini hesaplamak.

## Ön koşullar

Bölüm 10'dan Jordan ölçülebilir kümeler üzerindeki integrali ve Fubini teoremini (@def:jordan-measurable, @def:integral-over-region, @thm:fubini-box, @thm:fubini-region) ve has olmayan integralleri (@sec:mult-improper) bilmeniz gerekir. Bölüm 4'ten Jacobi matrisini (@def:jacobian-matrix), Bölüm 5'ten zincir kuralını (@thm:chain-rule-rn) ve kutupsal ve küresel dönüşümleri (@def:polar-map, @def:spherical-map) bilmeniz gerekir. @sec:cov-theorem kısmındaki ispat, Bölüm 8'deki ters fonksiyon teoremini (@thm:inverse-function) ve ortalama değer eşitsizliğini (@thm:mean-value-inequality) kullanır. A1'den determinantın hacim olarak yorumunu (@thm:det-volume) ve simetrik bir matrisin köşegen biçimini (@thm:spectral-real) bilmeniz gerekir.
