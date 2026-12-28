---
title: "Riemann hipotezi: bilinenler"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/index.md
source_hash: "8d9de508"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:anrh-opening, zeta fonksiyonunun kritik şeritteki ilk 30 sıfırını gösteriyor. Hepsi ortadaki doğrunun üzerindedir. Riemann 1859'da bunun büyük olasılıkla bütün sıfırlar için doğru olduğunu yazdı [@riemann1859]. Aralık 2026 itibarıyla bunun hakem değerlendirmesinden geçmiş bir ispatı yoktur ve kimse doğrunun üzerinde olmayan bir sıfır bulamadı.

::: figure fig:anrh-opening {fig=t3-anrh-opening width=0.95}
$0 < \sigma < 1$ şeridi; $t$ sağa doğru çizilmiştir. Noktalar: $\gamma_{30} = 101.3179$'a kadar, ilk 30 $\gamma$ yüksekliği için $\frac12 \pm i\gamma$ sıfırları. Kareler: örnek olarak dört simetrik nokta. Doğrunun dışında bir sıfır, bu biçimde üç sıfırla daha birlikte gelirdi.
:::

Sonsuz sayıda sıfır doğrunun üzerindedir ve ancak az sayıda sıfır ondan uzakta olabilir. Bu bölüm iki önermeyi de ispatlar ve bunların asallar hakkında ne söylediğini gösterir. Ayrıca bir bilgisayarın, bir yüksekliğe kadar hiçbir sıfırın atlanmadığını nasıl ispatladığını açıklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Riemann hipotezini $\mu(n)$, asallar ve en küçük ortak katlar üzerine önermelere çevirmek;
- $\zeta(s)$'nin, gerçek kısmı $\frac12$ olan sonsuz sayıda sıfırı bulunduğunu ispatlamak;
- doğrunun dışındaki sıfırları Littlewood lemmasıyla saymak ve bu sayımı kısa aralıklardaki asallar için kullanmak;
- Lindelöf hipotezini Riemann hipotezinden çıkarmak;
- bir sıfır listesinin tam olduğunu bir bilgisayarla ispatlamak;
- her ana sonuç için, ispatlanmış mı, sanı mı, yoksa koşullu mu olduğunu söylemek.

## Ön koşullar

Kritik şeritteki zeta fonksiyonu (Bölüm 2), @thm:anxf-riemann-von-mangoldt, açık formül (@thm:anxf-explicit), Littlewood'un sıfırsız bölgesi (@thm:anex-littlewood) ve ortalama değer teoremi (@thm:anls-mean-value) gerekir. Karmaşık analizden maksimum ilkesini (@cor:cif-maximum-boundary) ve Jensen formülünü (@thm:ent-jensen) kullanırız.

Önceki gibi, $\operatorname{li}(x) = \int_2^x \frac{dt}{\log t}$'dir ve $\rho = \beta_\rho + i\gamma_\rho$, mertebesiyle sayılan, aşikâr olmayan bir sıfırdır. $\varepsilon$ harfi herhangi bir pozitif sayıdır ve sabitler ona bağlı olabilir.
