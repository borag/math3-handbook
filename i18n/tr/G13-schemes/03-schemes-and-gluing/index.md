---
title: "Şemalar ve yapıştırma"
source: content/G13-schemes/03-schemes-and-gluing/index.md
source_hash: "417b8c3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$3/5$ kesrini alın ve küçük asallar modülünde indirgeyin. $2$ modülünde $1$, $3$ modülünde $0$, $7$ modülünde ise $2$'dir, çünkü orada $5 \cdot 2 = 10 = 3$'tür. $5$ modülünde payda $0$'dır ve $\mathbb{F}_5$'te bir cevap yoktur. G7'de bu cevabın bir cisim üzerinde bir adı vardır: projektif doğrunun sonsuzdaki noktasıdır. Demek ki $3/5$ kesri, her asal sayının üzerinde tek bir noktadan geçen bir yoldur ve $5$'te $\infty$'dan geçer (@fig:schm-opening).

::: figure fig:schm-opening {fig=g13-schm-opening width=0.95}
$\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerindeki projektif doğrular, her biri $0, 1, \dots, p - 1$ ve $\infty$ noktalarıyla. Bir rasyonel sayının yolu, o sayının kalanlarından geçer. $0$ ile $2$'nin yolları $2$ üzerinde kesişir, $3/5$'in yolu ise $\infty$'un yoluyla $5$ üzerinde kesişir.
:::

Yol tek bir uzayda, $\mathbb{Z}$ üzerindeki projektif doğruda yaşar. Bir cisim ve bir orijinden geçen doğrular yokken bu uzay nedir?

Bu bölümde onu $\operatorname{Spec}\mathbb{Z}[t]$ afin şemasının iki kopyasından yapıştırıyoruz. Afin şemalardan yapıştırılan bir uzay bir şemadır. Şemaların çoğunda global fonksiyonlar, afin olmaya yetmeyecek kadar azdır. Bu yüzden parçalarla çalışmayı ve bir cevabın parçaların seçimine bağlı olmadığını göstermeyi öğreniriz. Sonunda G7'nin varyeteleri bu dünyanın bir parçası olur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- şemaları parçalardan yapıştırmak ve üçlü ortak kısımlardaki koşulu kontrol etmek;
- $\mathbb{P}^n$'yi herhangi bir halka üzerinde kurmak ve değerleri bir yerel halkada olan noktalarını bulmak;
- bir örtü için bildiğiniz bir özelliği bütün afin açık kümeler için ispatlamak;
- indirgenmiş şemaları, indirgenemez şemaları ve tamlık şemalarını birbirinden ayırt etmek ve bir fonksiyon cismini hesaplamak;
- bir şemanın afin olup olmadığına global fonksiyonlarla karar vermek;
- G7'nin bir varyetesinden onun şemasına geçmek ve geri dönmek.

## Ön koşullar

Bu kitabın Bölüm 1 ve 2'si gerekir: yerel halkalı uzayların yapıştırılması, $X_f$ açık kümesi, $\operatorname{Spec} A$'nın yapı demeti ve bir afin şemaya giden dönüşümler. A7'den [[noetherian-ring|Noether halkaları]], [[reduced-ring|indirgenmiş halkalar]] ve bir spektrumun [[generic-point|jenerik noktaları]] gerekir. G7'den projektif uzay ve Kısım 12.4'ün [[prevariety|ön varyeteleri]] gerekir. Etiketli listeler @sec:g13-recall kısmındadır.
