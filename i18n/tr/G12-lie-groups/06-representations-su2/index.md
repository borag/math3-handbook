---
title: "SU(2) ve SO(3)'ün temsilleri"
source: content/G12-lie-groups/06-representations-su2/index.md
source_hash: "9062031b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Katı bir cisim biraz geriliyor. Her noktada biçim değişimi, üç koordinatta, altı katsayılı bir $Q = ax^2 + by^2 + cz^2 + 2dyz + 2ezx + 2fxy$ kuadratik formudur. Eksenleri döndürürseniz altı sayının hepsi değişir. Ama keyfî bir biçimde karışmazlar. $a + b + c$ toplamı aynı kalır ve birinci mertebede hacim değişimini ölçer. Formun geri kalanının, yani $Q - \frac13(a + b + c)(x^2 + y^2 + z^2)$'nin, beş serbest katsayısı vardır ve bunlar yalnızca kendi aralarında karışır (@fig:sutw-opening).

::: figure fig:sutw-opening {fig=g12-sutw-opening width=1.0}
$\frac32x^2 + y^2 + \frac12z^2 = 1$ elipsoidi ve kuadratik formunun iki parçası. Birinci parça, hiçbir dönmenin değiştirmediği $x^2 + y^2 + z^2$'dir. İkinci parça, izi $0$ olan $\frac12(x^2 - z^2)$'dir. Kürenin gölgeli bölümünde pozitiftir.
:::

Demek ki altı sayı bire ve beşe ayrılır. Beş, yeniden ayrılabilir mi? Kısım 6.1 ayrılamayacağını gösterir. Sonra genel soruyu sorarız. Dönmeler bir vektör uzayı üzerinde etki eder, örneğin kübik formlar üzerinde ya da bir küre üzerindeki fonksiyonlar üzerinde. Uzay hangi en küçük parçalara ayrılır?

Kısım 6.3, $SU(2)$ ve $SO(3)$'ün bütün indirgenemez temsillerini listeler: her boyut için, ya da tek sayı olan her boyut için, yalnız bir tane vardır. Kısım 6.4 bir temsilin parçalarını tek bir fonksiyondan, karakterinden bulur. Sonra tensör çarpımlarını ve küre üzerindeki fonksiyonları parçalarına ayırır ve matrisleri hesaplarız. Bağlantı kısmı temsilleri A8'in sonlu gruplarına kısıtlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir karakteri hesaplamak ve ondan indirgenemez parçaları okumak;
- bir tensör çarpımını parçalarına ayırmak;
- $\mathbb{R}^3$ üzerindeki bir polinomu harmonik parçalara ayırmak;
- bir dönmenin her indirgenemez temsildeki matrisini hesaplamak;
- bir temsilin gerçek, karmaşık ya da kuaterniyonik tipten olup olmadığına karar vermek.

## Ön koşullar

Bölüm 1, 2 ve 5. G4 Bölüm 12'den: $SU(2) \to SO(3)$ dönüşümü. A9 Bölüm 2'den: $\mathfrak{sl}_2$'nin indirgenemez modülleri. N3 Bölüm 14'ten: Stone-Weierstrass teoremi.
