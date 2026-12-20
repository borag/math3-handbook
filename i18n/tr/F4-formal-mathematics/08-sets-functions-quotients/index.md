---
title: Lean'de kümeler, fonksiyonlar ve bölüm tipleri
source: content/F4-formal-mathematics/08-sets-functions-quotients/index.md
source_hash: "0185cafc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, matematiği kümeler, fonksiyonlar ve denklik bağıntıları üzerine kurdu. Lean ise onu tipler üzerine kurar. Bu bölüm, F1'deki kavramların tip teorisi içinde nasıl yaşadığını gösterir. Bir küme, bir tip üzerindeki bir yüklemdir ve bir eşleme, tersiyle birlikte bir yapıdır. Sonlu bir küme, sırası ve tekrarı olmayan bir listedir. Bir bölüm tipi ise kendi eşitlik kuralı olan yeni bir tiptir. @fig:sfq-opening bu fikirlerden ilkini gösteriyor.

::: figure fig:sfq-opening {fig=f4-sfq-opening width=1.0}
8'den küçük çift sayılar kümesi üç biçimde çizilmiş. Solda: `ℕ` tipinin bir bölgesi. Ortada: her sayıyı doğru ya da yanlış olan `Even x` önermesine gönderen yüklem. Sağda: terimleri, bir sayı ile bu sayının `s` içinde olduğunun ispatından oluşan çiftler olan `↥s` alt tipi.
:::

Kısım 8.1 kümeleri yüklemler olarak tanımlar ve F1'deki özdeşlikleri yeniden ispatlar. Kısım 8.2 görüntüleri ve ters görüntüleri ele alır. Kısım 8.3 bire bir, örten ve bire bir örten dönüşümleri ve bir dönüşümü tersiyle birlikte tutan `Equiv` yapısını ele alır. Kısım 8.4 sonlu kümeleri, sonlu tipleri ve güvercin yuvası ilkesini ele alır. Kısım 8.5 bir kümeyi tipe dönüştürür. Kısım 8.6 bölüm tiplerini, $n$ modülünde tam sayıları ve rasyonel sayıları kurar. Kısım 8.7 iki genişleme ilkesini, yani fonksiyonlar ve önermeler için olanları açıklar ve ilkinin Lean'de bir teorem olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Lean'de kümeleri okumak ve yazmak, küme özdeşliklerini `ext`, `rintro` ve `simp` ile ispatlamak;
- görüntüler ve ters görüntüler hakkındaki gerçekleri `⟨x, hx, rfl⟩` kalıbıyla ispatlamak;
- bir dönüşümün bire bir ya da örten olduğunu ispatlamak ve tersiyle birlikte bir `Equiv` kurmak;
- bir eşlemenin neden yalnızca seçim aksiyomuyla bir `Equiv` verdiğini açıklamak;
- `Finset` ile hesap yapmak, toplamları tümevarımla ispatlamak ve güvercin yuvası ilkesini kullanmak;
- bir kümeyi, çevreleyen tipe zorlamasıyla birlikte tip olarak kullanmak;
- bir setoidden bir bölüm tipi kurmak, üzerinde `Quotient.lift` ile bir fonksiyon tanımlamak ve fonksiyonun iyi tanımlı olduğunu ispatlamak;
- fonksiyon genişlemesini ve önerme genişlemesini açıklamak ve ilkini `Quot.sound`'dan ispatlamak.

## Ön koşullar

Bu kitabın Bölüm 1 ile 7 arasındaki bölümlerine ihtiyacınız var. Özellikle Bölüm 4'teki yapılara ve alt tiplere (@def:cls-subtype), Kısım 3.7'deki çekirdeğin aksiyomlarına (@def:tac-standard-axioms) ve Bölüm 7'deki taktiklere ihtiyacınız var. F1'den kümelere (Bölüm 4), fonksiyonlara (Bölüm 5), denklik bağıntılarına ve bölüm kümelerine (Bölüm 6), sonlu kümelere ve saymaya (Bölüm 10) ihtiyacınız var.
