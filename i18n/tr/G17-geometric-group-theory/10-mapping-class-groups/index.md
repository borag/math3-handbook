---
title: "Dönüşüm sınıfları grupları"
source: content/G17-geometric-group-theory/10-mapping-class-groups/index.md
source_hash: "a9be1aa0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kemeri orta çizgisi boyunca kesin, yarılardan birini bir tam tur döndürün ve yeniden yapıştırın. Kenarların her noktası eski yerine dönmüştür, ama kemere enine çizilmiş bir çizgi artık kemerin çevresini bir kez dolanır (@fig:mcgs-opening). Kenarlar sabit kalırken kemerin noktalarını kaydırarak bunu geri alabilir misiniz?

::: figure fig:mcgs-opening {fig=g17-mcgs-opening width=1.0}
İç çemberden dış çembere giden üç doğru parçasıyla bir dairesel halka ve bu parçaların bir burgu altındaki görüntüleri. Bir parça boyunca yürüyen kişi renkli orta çemberde sola döner, çevreyi bir kez dolanır ve yoluna devam eder.
:::

Cevap hayırdır ve bunu bir tam sayı gösterir. Herhangi bir yüzey için, biri diğerine hareket ettirilebilen iki homeomorfizma eşit sayılırsa homeomorfizmalar bir grup oluşturur. Bu, dönüşüm sınıfları grubudur. Simit için bu grup $\mathrm{SL}(2, \mathbb{Z})$'dir. Daha büyük cins için elemanları, eğrilere ne yaptıklarına bakarak inceleriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yüzey üzerindeki iki eğrinin kaçınamayacağı kesişmeleri saymak;
- Dehn burgularıyla dönüşüm olarak, kelime olarak ve matris olarak hesap yapmak;
- sonlu sayıda burgunun grubu ürettiğini ispatlamak;
- yaylardan oluşan bir çizgenin hiperbolik olduğunu göstermek;
- simidin bir dönüşüm sınıfının ne yaptığına izine bakarak karar vermek.

## Ön koşullar

Bölüm 1'den tam sayı matrislerinin gruplarına (@prop:wmet-integer-matrices), Bölüm 4'ten hiperbolik uzaylara (@def:hypg-hyperbolic), pinpon lemmasına (@lem:hypg-ping-pong) ve @cor:hypg-no-plane sonucuna, Bölüm 6'dan da $\mathrm{SL}(2, \mathbb{Z})$'nin yapısına (@thm:bsth-sl2) ihtiyacınız var. G5'ten örtü uzaylarını (@thm:covr-lifting-criterion, @thm:covr-universal), kapalı yüzeylerin sınıflandırılmasını (@cor:cw-distinct-surfaces) ve birinci homolojiyi (@thm:shom-hurewicz) kullanırız.

Dönüşümlerin çarpımları sağdan sola okunur: $fg$, önce $g$, sonra $f$ demektir. Bütün yüzeyler yönlendirilmiştir ve resimlerdeki yönlendirme sayfanın yönlendirmesidir. Eğriler uysaldır: bir eğri, noktalarının her birinin yakınında bir doğru gibi görünür ve bir kesişmenin yakınında iki eğri iki doğru gibi görünür.
