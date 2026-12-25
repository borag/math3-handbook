---
title: "Alan: Savitch teoremi ve Immerman-Szelepcsényi teoremi"
source: content/D14-computational-complexity/03-space-complexity/index.md
source_hash: "9d8dc3a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:spcx-maze içindeki labirentte duruyorsunuz ve çıkışa giden bir yol olup olmadığını bilmek istiyorsunuz. Alışılmış yöntem, gördüğünüz her odaya bir işaret koyar. Bu yöntem labirentin aynı parçasından hiçbir zaman iki kez geçmez, ama oda sayısı kadar işarete ihtiyaç duyar.

::: figure fig:spcx-maze {fig=d14-spcx-maze width=0.95}
$96$ odalı bir labirent. Solda, $s$ odasından başlayan bir arama, $t$ çıkışını bulduğunda $60$ odayı işaretlemiştir. Sağda, $s$'den $t$'ye giden en kısa yol $24$ adımdır. Halka, yolun ortasındaki, $12$ adım sonra varılan odadır.
:::

Şimdi hiç işaretiniz olmadığını, yalnızca küçük bir kâğıdınız ve istediğiniz kadar zamanınız olduğunu varsayın. Bellek zamandan farklıdır, çünkü yeniden kullanılabilir. Bu bölüm bunun ne kadar ileri gittiğini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathrm{SPACE}(S)$ ve $\mathrm{NSPACE}(S)$ sınıflarını tanımlamak ve bunları konfigürasyon çizgesi yardımıyla zaman sınıflarıyla karşılaştırmak;
- alan hiyerarşisi teoremini ispatlamak;
- iki fonksiyonun bileşkesini logaritmik alanda hesaplamak;
- Savitch teoremini ve Immerman-Szelepcsényi teoremini ispatlamak;
- bir problemin NL-tam ya da PSPACE-tam olduğunu ispatlamak;
- bir ağacı, hâlihazırda kullanımda olan yazmaçlarla değerlendirmek;
- $T$ zamanının yalnızca $\sqrt{T \log T}$ mertebesinde alan gerektirdiğini söyleyen Williams teoremini ispatlamak.

## Ön koşullar

Bölüm 1'deki makinelere, saatlere ve zaman hiyerarşisi teoremine ihtiyacınız vardır (@sec:tihi-machines ile @sec:tihi-ntime arası). D12'den NP-tamlığa ihtiyacınız vardır (Bölüm 11). @sec:spcx-tqbf kısmında önerme formülleri (F2), @sec:spcx-tree kısmında ise bir asal modülüne göre sayılar (F1, Bölüm 9) kullanılır.
