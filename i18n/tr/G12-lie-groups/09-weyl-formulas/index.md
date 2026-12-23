---
title: "Weyl integral ve karakter formülleri"
source: content/G12-lie-groups/09-weyl-formulas/index.md
source_hash: "31609804"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki satırlı bir üniter matrisi rastgele alın ve izini düzlemde bir nokta olarak işaretleyin. Bunu $500$ kez yapın, sonra aynısını üç satırlı matrislerle yapın. @fig:wint-opening iki bulutu gösterir. İz, mutlak değeri $1$ olan $n$ özdeğerin toplamıdır; dolayısıyla birinci bulut yarıçapı $2$ olan diskin, ikincisi yarıçapı $3$ olan diskin içindedir.

::: figure fig:wint-opening {fig=g12-wint-opening width=1.0}
Solda $U(2)$'nin, sağda $U(3)$'ün $500$ rastgele matrisinin izleri. Büyük çemberlerin yarıçapları $2$ ve $3$, küçük çemberin yarıçapı $1$'dir. $|\operatorname{tr} g|^2$'nin ortalaması iki grup için de $1$'dir.
:::

İz ortalama olarak ne kadar büyüktür? $|\operatorname{tr} g|^2$'nin ortalaması iki grup için de $1$'dir. $|\operatorname{tr} g|^{10}$'un ortalaması $U(2)$ için $42$, $U(3)$ için $103$'tür. Bu ortalamalar neden tam sayıdır ve neyi sayarlar?

Temsillerin parçalarını sayarlar. Bu parçaları bulmak için $U(n)$'nin bütün indirgenemez temsillerine ve bunların karakterlerine ihtiyacımız vardır. Bu bölüm bunları her kompakt bağlantılı $G$ grubu için verir. Araç bir integraldir. Bölüm 8'e göre bir $T$ maksimal simidinin eşlenikleri $G$'yi doldurur. Demek ki bir sınıf fonksiyonunun $G$ üzerindeki integrali, $T$ üzerinde bir ağırlık fonksiyonuyla alınan bir integraldir (Kısım 9.2). $U(n)$ için bu fonksiyon, rastgele bir matrisin özdeğerlerinin birbirinden nasıl uzak durduğunu söyler.

Kısım 9.4 Weyl formülünü ispatlar: her indirgenemez karakter, Weyl grubu üzerinden alınan iki alterne toplamın oranıdır. Kısım 9.5 indirgenemez temsilleri en yüksek ağırlıklarıyla listeler, Kısım 9.6 ise boyutlarını bulur. $U(n)$ için karakterler Schur polinomlarıdır ve bir temsili, tam sayılardan oluşan bir üçgenden satır satır okuyabiliriz. Kısım 9.8, $G$'nin Laplace operatörünün özdeğerlerini bulur ve temsilleri $G$ üzerindeki fonksiyonların uzayları olarak kurar. Kısım 9.9'da bir bilgisayar tensör çarpımlarını parçalarına ayırır.

A9'da karakterler ve boyutlar için formüller, cebirsel bir ispatla vardır. Burada bunlar gruptan gelir. Kısım 9.6 iki ispatı karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sınıf fonksiyonunun integralini bir maksimal simit üzerinde bir integral olarak yazmak;
- klasik bir grupta rastgele bir matrisin özdeğerlerinin yoğunluğunu bulmak;
- kompakt bağlantılı bir grubun indirgenemez temsillerini en yüksek ağırlıklarıyla listelemek;
- karakterleri, boyutları ve ağırlıkları katlılıklarıyla hesaplamak;
- $U(n)$'nin bir temsilini $U(n-1)$'e kısıtlamak ve desenlerle saymak;
- Casimir operatörünün özdeğerlerini bulmak;
- bir tensör çarpımını elle ve bilgisayarla indirgenemez temsillere ayırmak.

## Ön koşullar

Bölüm 5-8: Haar ölçüsü, $SU(2)$'nin temsilleri, Peter-Weyl teoremi ve maksimal simitler. A9, Bölüm 7, 8 ve 12'den: kök sistemleri, Weyl grupları ve payda özdeşliği.
