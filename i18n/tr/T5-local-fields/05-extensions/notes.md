---
title: "Notlar"
source: content/T5-local-fields/05-extensions/notes.md
source_hash: "b510401b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dumas, polinomların indirgenemez olduğunu ispatlamak için 1906'da bir polinomun bir $p$ asalı için çokgenini kullandı [@dumas1906]. Ad, $g(x, y) = 0$'ı serilerle çözmek için böyle bir diyagram kullanan Newton'a gönderme yapar. Ore 1928'de kalan polinomlarını ekledi ve onlarla bir sayı cisminde $p$'nin üstündeki asalları buldu [@ore1928]. Guàrdia, Montes ve Nart'ın yöntemi bu çalışmayı daha yüksek mertebeden çokgenlerle tamamlar [@guardia2012].

Kürschák 1913'te keyfî cisimler üzerinde mutlak değerleri tanımladı ve tamlamayı kurdu [@kurschak1913]. Ostrowski aynı yıl bu makalenin sorularını cevapladı [@ostrowski1913]. Onun 1935 tarihli uzun makalesi bütün değerlemeler için genel teoriyi, kusurla birlikte, içerir [@ostrowski1935]. @sec:lext-krasner kısmındaki lemma, tam bir cismin genişlemelerini 1946'da başlayan bir notlar dizisinde inceleyen Krasner'in adını taşır [@krasner1946].

## Buradan nereye

Bölüm 6 bir genişlemeyi $e = 1$ olan dallanmamış bir parçaya ve $f = 1$ olan tam dallanan bir parçaya ayırır. Karakteristiği $0$ olan bir yerel cismin her dereceden yalnızca sonlu sayıda genişlemesi olduğunu göstermek için Krasner lemmasını kullanır. Bölüm 7, $\operatorname{Gal}(L_w/K_v)$ grubunu filtrasyonuyla inceler ve Bölüm 8, diferenti ve diskriminantı @thm:lext-ef teoremindeki tabandan hesaplar. Bölüm 12'de $\mathbb{Q}$ üzerindeki bir kuadratik form, $\mathbb{Q}$'nun bütün tamlamaları üzerinde incelenir.

$\mathbb{C}_p$ cismi, $\mathbb{Q}_p$'nin Galois grubunun etkisiyle, $p$-adik Hodge teorisinin başlangıç noktasıdır. T14 orada başlar.

## Başka kitaplar

[@neukirch1999, Bölüm II, Kısım 4, 6, 8 ve 9], mutlak değerlerin genişlemesini, Newton çokgenlerini ve yerlerin Galois teorisini içerir. [@serre1979, Bölüm II] ayrık bir değerlemesi olan tam cisimleri modüllerle ele alır. [@cassels1986, Bölüm 6-9] çokgenlerle ve $\mathbb{Q}_p$ üzerindeki çarpanlarla birçok hesap içerir. [@koblitz1984, Bölüm III ve IV], $\mathbb{C}_p$'yi kurar ve kuvvet serileri için Newton çokgenlerini kullanır.

Mathlib'de mutlak değerin genişlemesi spektral norm olarak, Krasner lemması ve cebirsel kapalı olduğunun ispatıyla birlikte $\mathbb{C}_p$ cismi vardır [@mathlib2026]. Değerlemeli bir cisim üzerindeki bir polinomun Newton çokgeni, bu el kitabının Lean metni için henüz yapılmamış bir iştir.
