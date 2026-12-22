---
title: "Weyl karakter formülü"
source: content/A9-lie-algebras/12-weyl-character-formula/index.md
source_hash: "f33f790b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 11, sonlu boyutlu her indirgenemez modüle bir ad, yani en yüksek ağırlığını verdi. Modülün ne kadar büyük olduğunu söylemedi. @fig:wchf-opening içindeki resim $\mathfrak{sl}_3$ için boyutları gösterir.

::: figure fig:wchf-opening {fig=a9-wchf-opening width=0.8}
$\mathfrak{sl}_3$'ün indirgenemez $L(a, b)$ modülünün, $a\omega_1 + b\omega_2$ baskın ağırlığına yazılmış boyutu. Resim, $a + b \leq 4$ olan bütün ikilileri ve ayrıca $(3, 3)$'ü gösterir. İki ok temel ağırlıklardır.
:::

$1, 3, 6, 8, 10, 15, 27, 64$ sayıları, $a$ ve $b$'nin aynı polinomunun değerleridir. Bu bölüm her yarı basit Lie cebiri için bu türden bir formül ispatlar. Formül daha güçlü bir sonuçtan gelir. $L(\lambda)$'nın bütün ağırlıklarının katlılıkları, Weyl grubu üzerinden alınan iki toplamın oranının katsayılarıdır. Payda her $\lambda$ için aynıdır ve aynı zamanda pozitif kökler üzerinden bir çarpımdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülün karakterini bir halkanın elemanı olarak yazmak ve toplamlarla ve tensör çarpımlarıyla hesap yapmak;
- Weyl vektörünü bulmak ve payda özdeşliğini ispatlamak;
- zarf cebirinin merkezinin bir en yüksek ağırlık modülü üzerinde nasıl etki ettiğini betimlemek;
- katlılıkları Freudenthal formülüyle yukarıdan aşağıya hesaplamak;
- Weyl karakter formülünü Casimir elemanıyla ispatlamak;
- sonlu boyutlu her indirgenemez modülün boyutunu hesaplamak;
- tek tek katlılıkları Kostant formülüyle bulmak ve tensör çarpımlarını parçalarına ayırmak.

## Ön koşullar

Bölüm 11'den $\Lambda$ [[weight-lattice|ağırlık kafesi]], $\Lambda^+$ [[dominant-weight|baskın ağırlıkları]], $M(\lambda)$ [[verma-module|Verma modülleri]], bunların $L(\lambda)$ bölüm modülleri ve $p$ [[kostant-partition-function|bölüntü fonksiyonu]] gerekir. Bölüm 5, [[casimir-element|Casimir elemanını]] ve Weyl teoremini (@thm:ssla-weyl) verir. Bölüm 6'dan $H^*$ üzerindeki form, Bölüm 8'den $W$ [[weyl-group|Weyl grubunun]] odalar üzerindeki etkisi gerekir. Bölüm 10, $U(\mathfrak{g})$ [[universal-enveloping-algebra|zarf cebirini]] verir. Bölüm 2, $\mathfrak{sl}_2$'nin $V(m)$ modüllerini sağlar. A4'ten polinom halkalarını ve bir [[integral-domain|tamlık bölgesinde]] sıfırdan farklı elemanların çarpımının $0$ olmadığı olgusunu kullanırız.

## Gösterim kuralları

Bölüm 11'in gösterim kurallarını koruruz. Bütün vektör uzayları $\mathbb{C}$ üzerindedir ve $\mathfrak{g} \neq 0$, sonlu boyutlu bir [[semisimple-lie-algebra|yarı basit Lie cebiridir]]. Bir $H$ Cartan alt cebirini, $\Phi$ köklerini, bir $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ tabanını ve $\Phi^+$ pozitif köklerini sabit tutarız. Köklerin gerçek germesi $E$'dir. Basit yansımalar $s_1, \dots, s_\ell$'dir. $Q$ kök kafesi, $k_i \in \mathbb{Z}$ olan $\sum k_i\alpha_i$ toplamlarının kümesidir; $Q^+$ ise bütün $k_i \geq 0$ olan alt kümedir. $\lambda - \mu \in Q^+$ ise, yani $\lambda - \mu$ basit köklerin bir toplamı ise $\mu \leq \lambda$ yazarız (@eq:hwm-order).

$H^*$ üzerindeki $(\,\cdot\,,\,\cdot\,)$ formu Killing formundan gelir (@eq:rtsp-form-dual). $E$ üzerinde pozitif tanımlıdır ve $W$ onu korur. $v \in E$ için $\lvert v\rvert^2 = (v, v)$ koyarız. Bir $\alpha$ kökü için $\langle\mu, \alpha\rangle = 2(\mu, \alpha)/(\alpha, \alpha) = \mu(h_\alpha)$'dır.

$W$'nin birim elemanı için $1$ yazarız. Basit kökler, Bourbaki'yi izleyen Bölüm 9'daki gibi numaralanır. Rank ikide $a\omega_1 + b\omega_2$ için $(a, b)$ yazarız. $\alpha_1$ kökü $B_2$ için uzun, $G_2$ için kısadır.
