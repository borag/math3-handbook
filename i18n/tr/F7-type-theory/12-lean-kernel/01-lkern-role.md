---
title: "Çekirdek ne işe yarar"
source: content/F7-type-theory/12-lean-kernel/01-lkern-role.md
source_hash: "aa15ecf1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4, Lean'in güvenini tek bir yere, [[proof-kernel|çekirdeğe]] (@def:tac-proof-kernel) ve üç aksiyoma (@def:tac-standard-axioms) bağladı.

## de Bruijn ölçütü

Bir ispat asistanında, sistemin geri kalanından bağımsız küçük bir program sistemin kabul ettiği her ispatı denetliyorsa, asistan [[de-bruijn-criterion|de Bruijn ölçütünü]] sağlar (@rem:tac-de-bruijn). Bu ölçütü ilk olarak Automath sağladı [@debruijn1970]. Lean ise çekirdeğiyle sağlar. Taktikler, ayrıntılandırıcı ve otomasyon bir terim kurar, çekirdek de bu terimi denetler. Bu yüzden bir taktikteki hata bir ispatın başarısız olmasına yol açabilir, ama yanlış bir ifadeyi teorem yapamaz.

Ölçüt, boyutlarla ilgili bir ifadedir. Lean'in `v4.36.0` etiketinde `src/kernel` dizini 7556 satır C++ içerir. Aynı sürümün `Init`, `Std` ve `Lean` kütüphanelerindeki Lean kaynakları yaklaşık 700 000 satırdır. Yani çekirdek kodun yaklaşık yüzde biridir ve bir ispatın geçmesi gereken tek parçadır.

## Ayrıntılandırıcı neler yapabilir

İki parça arasındaki arayüz, `Lean.Declaration` tipinden bir değerdir. Bu tipin yedi kurucusu vardır: `axiomDecl`, `defnDecl`, `thmDecl`, `opaqueDecl`, `quotDecl`, `mutualDefnDecl` ve `inductDecl`. Ayrıntılandırıcının `addDecl` fonksiyonu bir bildirimi çekirdeğe verir. Çekirdek bildirimi denetler ve yeni bir ortam döndürür. Denetim başarısız olursa, başarısız olan kuralı belirten bir hata döndürür (@fig:lkern-opening).

Bu noktadan önce ayrıntılandırıcı, bir terim bulmak için her şeyi yapabilir: birleştirmeyle metadeğişkenleri çözer, örnek arama yapar, taktikleri ve `simp`'i çalıştırır, derlenmiş kodu çalıştırır. Bunların hiçbirinin doğru olması gerekmez, çünkü çekirdek, belirtilen tipe sahip olmayan bir terimi reddeder.

Ayrıntılandırıcı, çekirdek olmadan ortama bir bildirim koyamaz. İki yol bu kuralı bozar. `debug.skipKernelTC` seçeneği denetimi kapatır ve Lean'deki açıklaması bunun “sağlamlığı tehlikeye atabileceği” konusunda uyarır. Bir metaprogram da çekirdeği atlayan ortam fonksiyonlarını çağırabilir. `native_decide` taktiği kuralı korur ama güveni başka yere taşır: ayrıntılandırıcı derlenmiş kodu çalıştırır ve çekirdek onun cevabını yeni bir aksiyom olarak kabul eder (@sec:lkern-trust).

## Çekirdek neyi bilir

Çekirdekte gösterim, örtük argüman, tip sınıfı, zorlama ve taktik yoktur. @sec:lkern-expressions içindeki ifadeleri ve ortamı, ayrıca Bölüm 9'daki tümevarımsal tip kurallarını bilir. Bölüm tiplerinin dört sabitini (@sec:lkern-quotients) ve sayılar ile dizgiler için birkaç hızlandırmayı (@sec:lkern-checking) de bilir. Hangi aksiyomların standart olduğunu bilmez: `propext`, `Quot.sound` ve `Classical.choice`, `Init` içinde bildirilmiş sıradan aksiyomlardır.

Yani çekirdek tek bir soruyu yanıtlar: her bildirim, kendisinden önceki ortamda iyi tipli midir? İfadenin sizin düşündüğünüz anlama gelip gelmediği ve hangi aksiyomları kullandığı başka sorulardır. İkincisini `#print axioms` komutu yanıtlar (@sec:lkern-print-axioms).

::: check chk:lkern-role
1. Mathlib'deki bir taktikte hata var ve yanlış tipte bir terim döndürüyor. @fig:lkern-opening içindeki hangi parça hatayı bulur?
2. Çekirdeğin boyutu neden ayrıntılandırıcının boyutundan daha önemlidir?
:::
