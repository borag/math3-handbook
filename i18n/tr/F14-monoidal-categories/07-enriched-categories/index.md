---
title: Zenginleştirilmiş kategoriler
source: content/F14-monoidal-categories/07-enriched-categories/index.md
source_hash: "296be195"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $x \to y$ morfizması ile bir $y \to z$ morfizmasının bileşkesini alabilirsiniz. $x$'ten $y$'ye bir uzaklık ile $y$'den $z$'ye bir uzaklığı da toplayabilirsiniz ve toplam en az $x$'ten $z$'ye olan uzaklık kadardır. @fig:enrc-two-readings içindeki iki resmin biçimi aynıdır. Bu bir rastlantı mı?

::: figure fig:enrc-two-readings {fig=f14-enrc-two-readings width=0.95}
Bir üçgenin iki okunuşu. Solda: morfizmaların bileşkesi. $2$ tane $x \to y$ morfizması ve $3$ tane $y \to z$ morfizması ile $6$ ikili vardır. Sağda: $2$ ve $3$ uzaklıkları için üçgen eşitsizliği. Toplamları olan $5$, en az $x$'ten $z$'ye olan uzaklık kadardır.
:::

Değildir. $\operatorname{Hom}(x, y)$ kümelerinin yerine herhangi bir $\mathcal{V}$ monoidal kategorisinin nesneleri konulursa bir kategorinin kuralları anlamlı kalır. Vektör uzayları için doğrusal kategorileri, doğruluk değerleri için ön sıralamaları, toplam ile uzaklıklar için ise dönüş yolunun daha uzun olabildiği daha genel bir metrik uzay elde ederiz. Son kısım, eşlenik çiftlerden söz eden bir tanımda bir metrik uzayın Cauchy dizilerini bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kümeler, vektör uzayları, doğruluk değerleri ve uzaklıklar üzerinde zenginleştirilmiş kategorileri, funktörleri ve dönüşümleri tanımlamak;
- hangi ifadelerin bir örgü, bir simetri, bir iç hom ya da limitler gerektirdiğini söylemek ve tabanı değiştirmek;
- $[0, \infty]$'un $(v - u)^+$ iç hom'uyla, kotensörlerle ve ağırlıklı limitlerle hesap yapmak;
- zayıf ve güçlü Yoneda lemmasını ispatlamak ve bir metrik uzayın tamlamasını eşlenik çiftlerle betimlemek.

## Ön koşullar

F6'dan @cor:yon-iso ile birlikte [[yoneda-lemma|Yoneda lemmasına]], limitlere ve F6 Bölüm 10'dan örgülere (@def:mcc-braided), kapalı monoidal kategorilere (@def:mcc-closed) ve tutarlılığa (@thm:mcc-coherence) ihtiyacınız var. Bölüm 1'den gevşek monoidal funktörlere (@sec:mnct-functors) ve dereceli uzaylara (@def:mnct-graded) ihtiyacınız var. Bölüm 2-6 gerekli değildir. @sec:enrc-lawvere ve @sec:enrc-cauchy için N3'ten metrik uzaylara ve [[completion|tamlamaya]] ihtiyacınız var (@def:ms-metric-space, @def:cmpl-cauchy, @thm:cmpl-completion-exists).
