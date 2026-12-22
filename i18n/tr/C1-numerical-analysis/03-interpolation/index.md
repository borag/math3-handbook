---
title: Polinom interpolasyonu ve Runge olayı
source: content/C1-numerical-analysis/03-interpolation/index.md
source_hash: "9235a144"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Apsisleri birbirinden farklı $n + 1$ noktadan derecesi en çok $n$ olan tek bir polinom geçer. Noktalar pürüzsüz bir fonksiyonun grafiği üzerindeyse, $n$ büyüdükçe bu polinomun fonksiyona yaklaşmasını bekleriz. @fig:itp-opening içindeki resim, bu beklentinin kötü biçimde boşa çıkabileceğini ve sonucu noktaların seçiminin belirlediğini gösterir.

::: figure fig:itp-opening {fig=c1-itp-opening width=0.95}
Runge fonksiyonu $f(x) = 1/(1 + 25 x^2)$ (vurgulu) ve $[-1, 1]$ üzerinde 10. dereceden interpolasyon polinomu (siyah). Solda: eşit aralıklı 11 noktada polinom, $f$ değerinin $0.06$'nın altında kaldığı uçlara yakın yerlerde $1.96$'ya kadar sallanır. Sağda: uçlara doğru sıklaşan 11 Chebyshev noktasında en büyük hata $0.13$'tür.
:::

Bu bölüm interpolasyon polinomlarını üç yolla hesaplar ve bu yolları karşılaştırır. Tek terimli taban, kötü koşullu bir matrise yol açar. Barisentrik formül ve Newton biçimi, $O(n^2)$ işlemlik bir başlangıçtan sonra her nokta için $O(n)$ işlem harcar. Sonra bölüm hata formülünü ispatlar, interpolasyonun bir hatayı ne kadar büyütebileceğini Lebesgue sabiti ile ölçer ve Chebyshev noktalarının neden güvenli olduğunu gösterir. Bölüm Hermite interpolasyonu ve kübik spline ile biter.

Programlar `examples/C1/interp/` içindedir. Her resim, sayılarını kontrol eden ve `figs/C1/` içinde bulunan bir program tarafından çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- interpolasyon probleminin tek çözümü olduğunu ispatlamak ve Vandermonde matrisinin çözümü bulmak için neden kötü bir yol olduğunu açıklamak;
- bir interpolasyon polinomunu barisentrik formülle ve Newton biçimiyle hesaplamak ve veriye yeni bir nokta eklemek;
- bölünmüş farkları hesaplamak ve bunları türevlerle ilişkilendirmek;
- interpolasyon hatasını $n + 1$. mertebeden türev ve düğüm polinomu ile sınırlamak;
- Runge olayını Lebesgue sabiti ile açıklamak ve onu önleyen noktaları seçmek;
- bir Hermite interpolasyon polinomu ile doğal ya da kenetli bir kübik spline kurmak ve doğal spline'ın en küçük eğriliğini ifade etmek.

## Ön koşullar

S17'den interpolasyon polinomunu ve varlığını bilmeniz gerekir (@def:rft-interpolating, @thm:rft-interpolation). A2'den [[lagrange-basis|Lagrange tabanı]] gerekir (@def:dual-lagrange-basis, @prop:dual-lagrange). N1'den Rolle teoremi (@thm:rolle), Taylor teoremi (@thm:taylor-lagrange), [[uniform-norm|düzgün norm]] (@def:uniform-norm) ve Weierstrass yaklaşım teoremi (@thm:weierstrass-approximation) gerekir. Bölüm 1, Horner algoritmasını verir (@def:flp-horner).
