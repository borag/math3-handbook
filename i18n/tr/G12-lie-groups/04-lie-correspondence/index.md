---
title: "Lie eşlemesi"
source: content/G12-lie-groups/04-lie-correspondence/index.md
source_hash: "80214a25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tepsiyi açık avucunuzun üzerinde tutun ve düşey eksen çevresinde bir kez, $360°$ döndürün. Tepsi eski yerindedir, ama kolunuz burkulmuştur. Aynı yönde bir kez daha döndürün, kolunuz yeniden düz olabilir. Bir tam turun ilmeği $SO(3)$ içinde bir noktaya büzülemez, iki tam turun ilmeği ise büzülebilir. @fig:lcor-opening, bu iki ilmeği ve $SU(2)$ içinde bunların üzerinde bulunan eğrileri gösterir.

::: figure fig:lcor-opening {fig=g12-lcor-opening width=1.0}
(a) Bir disk ekseni çevresinde $0°$'den $720°$'ye döner. İşaret $0°$, $360°$ ve $720°$'de yukarıdadır. (b) $\theta$ kadar dönmenin üzerindeki $\cos(\theta/2) + \sin(\theta/2)k$ birim kuaterniyonu. $360°$ sonra $-1$'dedir ve ancak $720°$ sonra yeniden $1$'dedir.
:::

$SO(3)$ ve $SU(2)$ gruplarının Lie cebiri aynıdır ve bir Lie cebiri böyle ilmekler hakkında hiçbir şey bilmez. Bir grubun ne kadarını cebirinden geri elde edebiliriz? Yanıtın üç parçası vardır. Her alt cebir yalnız bir bağlantılı alt gruptan gelir. Birinci gruptaki ilmekler bir noktaya büzülebiliyorsa, cebirlerin her homomorfizması grupların bir homomorfizmasından gelir. Ve her Lie cebiri bir gruptan gelir.

Kısım 4.1, $SU(2)$ ve $SO(3)$'e bakar. Kısım 4.2 bir alt cebirin bağlantılı alt grubunu kurar. Kısım 4.3 bir grubun evrensel örtüsünü bir grup yapar ve Kısım 4.4 homomorfizmaları integraller. Kısım 4.5 Lie'nin üçüncü teoremi üzerinedir ve cebiri verilen bütün bağlantılı grupları listeler. Kısım 4.6, $6$ boyutuna kadar spin gruplarını bulur. Kısım 4.7'nin grubu bir matris grubu değildir. Kısım 4.8, $SU(n)$ ile $SL(n, \mathbb{C})$ arasında geçiş yapar, Kısım 4.9 ise yükseltmeleri ve dolanım sayılarını hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir alt cebire ait olan bağlantılı Lie alt grubunu betimlemek;
- bir Lie grubunun evrensel örtüsünün çekirdeğini hesaplamak ve ondan temel grubu bulmak;
- bir Lie cebiri homomorfizmasının bir Lie grubu homomorfizmasından gelip gelmediğine karar vermek;
- Lie cebiri verilen bütün bağlantılı Lie gruplarını listelemek;
- $SO(3)$, $SO(4)$, $SO(5)$, $SO(6)$ ve $SO(1, 3)_0$'ın örtülerini kullanmak;
- bir dönme yolunun yükseltmesini ve $SL(2, \mathbb{R})$ içindeki kapalı bir yolun dolanım sayısını hesaplamak.

## Ön koşullar

Bölüm 1 ve 2'den: klasik gruplar, sabit rank, $\operatorname{Ad}$, yarı direkt çarpımlar ve $X * Y$ çarpımı. Bölüm 3'ten: Lie alt grupları, bölüm uzayları, kutupsal ayrışım ve klasik grupların temel grupları. G4'ten: Bölüm 11'deki distribüsyonlar ve Kısım 12.7'deki kuaterniyonlar. G5'ten: Bölüm 4'teki örtü uzayları. A9'dan: yarı basit ve çözülebilir Lie cebirleri.
