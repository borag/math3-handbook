---
title: Otomasyon
source: content/F4-formal-mathematics/07-automation/index.md
source_hash: "5ebc550c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümden önceki bölümlerde bir ispatın çoğu adımı tek bir lemma kullanıyordu. Kâğıt üzerindeki bir ispatın birçok adımı rutindir: bir karenin açılımını yazmak, iki eşitsizliği toplamak, 97'nin asal olduğunu kontrol etmek, kareler toplamının negatif olmadığını görmek. Lean'in bu tür adımları yardım almadan yapan taktikleri vardır. Bu bölüm her taktiğin neyi çözdüğünü, içeride nasıl çalıştığını, başarısız olduğunda ne yazdırdığını ve o zaman ne yapılacağını gösterir. @fig:auto-opening içindeki resim taktikleri çözdükleri problemlere göre sıralar.

::: figure fig:auto-opening {fig=f4-auto-opening width=1.0}
Bu bölümün taktikleri, çözdükleri problemlere göre sıralanmış. Her kutu hedefin türünü, o hedef için taktikleri ve onları açıklayan kısmı veriyor. Üst satırdaki taktikler sabit bir sınıftaki önermelere karar verir. Alt satırdaki taktikler arama yapar ve doğru bir önermede başarısız olabilir.
:::

Kısım 7.1, birçok lemmayı hiçbiri uygulanamayana kadar kullanarak bir ifadeyi yeniden yazan `simp` taktiğini açıklar. Kısım 7.2 sayılarla hesap yapar: `norm_num`, `decide`, `omega` ve zorlamalar için kullanılan taktikler. Kısım 7.3, halkalarda, cisimlerde ve gruplarda denklemleri `ring`, `field_simp`, `linear_combination`, `abel` ve `group` ile ispatlar. Kısım 7.4, eşitsizlikleri `linarith`, `nlinarith`, `positivity` ve `gcongr` ile ispatlar ve `linarith`'in çalışmasının nedeni olan Farkas lemmasını ispatlar. Kısım 7.5, mantıkta ispatları `tauto`, `aesop` ve `grind` ile arar ve sürekliliği `fun_prop` ile ispatlar. Kısım 7.6, otomasyonun neyi yapmadığını ve adımları ne zaman kendiniz yazmanız gerektiğini söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir hedef için taktiği biçimine göre seçmek ve diğer taktiklerin ona neden başarısız olduğunu söylemek;
- `simp`, `simp only` ve `simp?` kullanmak, bir lemmayı `simp` için etiketlemek ve döngüden kaçınmak;
- `norm_num`, `decide` ve `omega` ile hesap yapmak ve zorlamaları `push_cast` ile taşımak;
- denklemleri `ring`, `field_simp` ve `linear_combination` ile ispatlamak ve `ring`'in hesapladığı normal biçimi açıklamak;
- eşitsizlikleri `linarith`, `nlinarith`, `positivity` ve `gcongr` ile ispatlamak ve `linarith`'in bulduğu sertifikayı açıklamak;
- Farkas lemmasını Fourier ve Motzkin'in yok etme yöntemiyle ispatlamak;
- `aesop`, `grind` ve `fun_prop` kullanmak ve onların betiklerini okumak;
- bir taktiğin ne zaman yavaş ya da kırılgan olduğunu görmek ve onu açık adımlarla değiştirmek.

## Ön koşullar

Bu kitabın 1 ile 6 arasındaki bölümlerine ihtiyacınız var. Özellikle Bölüm 3'teki taktik durumuna ve taktik ispatlarına, Kısım 4.7'deki karar verilebilir önermelere, Bölüm 5'teki Mathlib düzenine ve Bölüm 6'daki aramalara ihtiyacınız var. Matematikten S11'deki birinci dereceden eşitsizlikleri ve S15'teki polinomları bilmeniz gerekir. Gruplar ve halkalar örnek olarak görünür; Bölüm 4 onlarla tip sınıfları olarak tanıştı, A3 ise grupları inceler. Kısım 7.4, düzlemde iki birinci dereceden eşitsizlikten oluşan bir sistemin çözümünde olduğu gibi, iki eşitsizlikten bir değişkeni yok etmeyi kullanır.
