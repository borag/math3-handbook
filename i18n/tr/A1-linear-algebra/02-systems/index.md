---
title: Doğrusal denklem sistemleri
source: content/A1-linear-algebra/02-systems/index.md
source_hash: "ad8bf1da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yaklaşık iki bin yıl önce, Çince bir problem kitabı olan *Matematik Sanatı Üzerine Dokuz Bölüm* şu soruyu soruyordu. Üç demet iyi ürün, iki demet orta ürün ve bir demet kötü ürün 39 ölçek tahıl verir. İki iyi, üç orta ve bir kötü 34 ölçek verir. Bir iyi, iki orta ve üç kötü 26 ölçek verir. Her üründen bir demet ne kadar tahıl verir? Kitap bunu, bir sayma tahtası üzerinde çubuklarla, bugün hâlâ kullandığımız ve öğrettiğimiz bir yöntemle çözdü [@hart2011, Bölüm 1]. Bizim gösterimimizle soru, üç bilinmeyenli üç denklemlik bir sistemdir:

$$ \begin{aligned} 3x + 2y + z &= 39 \\ 2x + 3y + z &= 34 \\ x + 2y + 3z &= 26 \end{aligned} $$

Tahminle burada pek ilerlenmez; cevap doğal sayılardan oluşmaz. Bu bölüm, üç denklem için de üç bin denklem için de aynı biçimde çalışan yöntemi verir. Ayrıca yöntemin ne bulduğunu gösteren iki resim sunar. @fig:systems-opening, bölüm boyunca kullandığımız bir sistem için her iki resmi de çiziyor. Solda her denklem uzayda bir düzlemdir ve çözüm, üç düzlemin de üzerinde bulunan tek noktadır. Sağda sistemin sütunları oklardır ve çözüm, sağ tarafa ulaşmak için her oktan kaç tane toplanacağını söyler.

::: figure fig:systems-opening {fig=a1-systems-opening width=1.0}
$x + y + z = 6$, $2x + y - z = 1$, $x - y + 2z = 5$ sisteminin iki resmi. (a) Her denklem bir düzlemdir; üç düzlem tek bir $(1, 2, 3)$ noktasında kesişir ve düzlemlerin herhangi ikisi bu noktadan geçen gri bir doğruda kesişir. (b) Aynı $1, 2, 3$ sayıları sütunların ağırlıklarıdır: $\mathbf{a}_1 + 2\mathbf{a}_2 + 3\mathbf{a}_3$ sağ taraf $\mathbf{b}$'de biter.
:::

Yöntem yok etmedir. Bunu izleyen her bölümde kullanacaksınız: vektörlerin bağımsız olup olmadığına karar vermek, bir matrisin tersini almak, özvektörleri bulmak, veriye bir doğru uydurmak için. Bu yüzden onu yavaş yavaş ele alıyor, doğru olduğunu ispatlıyor ve maliyetini sayıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir sistemi iki biçimde çizmek: kesişen doğrular ya da düzlemler olarak ve sağ tarafa ulaşan sütun bileşimi olarak;
- bir sistemi yok etme ve geriye doğru yerine koyma ile çözmek, herhangi bir matrisi elle ve Go listeleriyle indirgenmiş basamak biçimine getirmek;
- indirgenmiş basamak biçiminden bir sistemin çözümünün olmadığına, tek olduğuna ya da sonsuz çoklukta olduğuna karar vermek ve bütün çözümleri bir özel çözüm artı homojen sistemin çözümleri olarak yazmak;
- satır işlemlerinin çözümleri değiştirmediğini ve bir matrisin indirgenmiş basamak biçiminin tek olduğunu ispatlamak;
- bir devredeki akımlar, bir yol ağındaki akışlar ve bir kimyasal tepkimenin atomları için sistem kurmak;
- yok etmenin işlem sayısını saymak ve bir bilgisayarın pivotlarını neden seçtiğini ve neden basamak kaybettiğini açıklamak.

## Ön koşullar

Bölüm 1'deki [[vector>|vektörlere]], [[linear-combination>|doğrusal bileşimlere]], [[line>|doğrulara]] ve [[plane>|düzlemlere]], okul cebirindeki (S11) [[linear-equation|birinci dereceden denklemlere]] ve [[solution-set|çözüm kümelerine]] ihtiyacınız var. @sec:networks bir direnç için Ohm yasasını kullanır ve bu yasayı yeniden ifade eder.
