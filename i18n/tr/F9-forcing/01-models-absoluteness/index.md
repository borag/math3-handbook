---
title: ZFC'nin modelleri ve mutlaklık
source: content/F9-forcing/01-models-absoluteness/index.md
source_hash: "177cc7c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümülatif hiyerarşinin $V_4$ aşamasının 16 elemanı vardır. Bütün dünya bu 16 kümeden ibaret olsaydı, kümeler teorisinin hangi aksiyomları doğru olurdu? @fig:absm-opening bir aksiyom için bir cevap gösteriyor. $a$ ve $b$ kümeleri $V_4$'tedir ve $V_4$'ün hiçbir elemanı bunların ikisini birden içermez.

::: figure fig:absm-opening {fig=f9-absm-opening width=0.95}
Nokta satırları olarak $V_0$ ile $V_4$ arasındaki aşamalar. Her satır altındaki satırı içerir ve bir aşamanın yeni kümeleri dolu çizilmiştir. Halkalar, $a = V_3$ ve $b = \{V_2\}$ elemanlarını, yani $V_4$'ün iki elemanını işaretler. $\{a, b\}$ çifti yukarıdaki içi boş karedir. Rankı 4'tür, bu yüzden $V_4$'ün dışında kalır.
:::

Daha büyük bir $M$ kümesi, bir ispatın kullandığı bütün aksiyomları sağlayabilir ve yine de sayılabilir olabilir. O zaman $M$ gerçek sayı doğrusunun sayılamaz olduğunu söyler, biz ise dışarıdan $M$'nin yalnızca sayılabilir çoklukta gerçek sayısı olduğunu görürüz. $M$ neyi bilir, neyi bilmez? Zorlama bu sorudan başlar.

Kısım 1.1 bu soruyu $V_4$ için sorar. Kısım 1.2, “$M$'de doğru” sözünün ne anlama geldiğini ve bir sınıfın nasıl bir tutarlılık ispatına dönüştüğünü söyler. Kısım 1.3, her bir aksiyomun geçişken bir sınıfta ne zaman doğru olduğunu bulur. Kısım 1.4 ve 1.5, geçişken bir modelde anlamını koruyan kavramları bulur. Kısım 1.6 bütün bunları temel aksiyomu için kullanır. Kısım 1.7 ve 1.8 sayılabilir geçişken modeller kurar, Kısım 1.9 ise sonlu durumu bir programa verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formülü bir sınıfa görelileştirmek ve bir teorem şemasını bir teoremden ayırt etmek;
- bir sınıf modelini bir göreli tutarlılık ispatına dönüştürmek;
- ZFC'nin her aksiyomunu geçişken bir sınıfta ve $H(\kappa)$'da test etmek;
- bir kavramın mutlak olduğunu bir $\Delta_0$ formülüyle ya da bir özyinelemeyle göstermek ve mutlak olmayan kavramlar vermek;
- temel aksiyomunun öbür aksiyomlara göre göreli tutarlı olduğunu ispatlamak;
- sonlu bir aksiyom listesinin sayılabilir geçişken bir modelini kurmak ve “$M$, ZFC'nin sayılabilir geçişken bir modeli olsun” sözünün ne anlama geldiğini söylemek;
- $H(\theta)$'nın sayılabilir bir elemanter alt modelini ve onun çöküşünü kullanmak;
- sonlu geçişken bir kümede bir formülü bir programla değerlendirmek.

## Ön koşullar

F3'ten ZFC'nin aksiyomlarını, ordinalleri, kardinalleri ve özyinelemeyi bilmeniz gerekir. Onun Bölüm 10'undan aşamalar (@def:cum-stage), rank (@def:cum-rank) ve [[zf-reflection-principle|yansıma ilkesi]] (@thm:cum-reflection) gerekir. [[mostowski-collapse|Çöküş]], @thm:tfr-mostowski ile verilir. F2'den türetimler, [[elementary-substructure|elemanter alt yapı]]lar, aşağı doğru Löwenheim-Skolem teoremi (@thm:lsk-downward) ve Gödel'in ikinci teoremi (@thm:inc-second) gerekir.
