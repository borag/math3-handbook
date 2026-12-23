---
title: "Maksimal simitler ve Weyl grubu"
source: content/G12-lie-groups/08-maximal-tori/index.md
source_hash: "6774494f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^5$'teki bir vektörün beş koordinatını birer yer ilerletin ve sonuncuyu başa koyun. Bu $Q$ dönüşümü bütün uzunlukları korur ve determinantı $1$'dir. Demek ki bir dönmedir. Peki neyi, hangi açılarla döndürür? @fig:mtor-opening bunu gösterir: $\mathbb{R}^5$, $Q$'nun sabit bıraktığı bir doğru ile birbirine dik iki düzlemin toplamıdır. $Q$ birinci düzlemde $72^\circ$, ikincisinde $144^\circ$ döndürür.

::: figure fig:mtor-opening {fig=g12-mtor-opening width=1.0}
$\mathbb{R}^5$'in koordinatlarının $Q$ devirli kaydırması. $\mathbf{e}_0, \dots, \mathbf{e}_4$ birim vektörlerinin, $Q$'nun koruduğu iki düzleme izdüşümleri alınmıştır ve her ok $\mathbf{e}_j$'den $Q\mathbf{e}_j = \mathbf{e}_{j+1}$'e gider. Solda: $72^\circ$'lik dönme. Sağda: $144^\circ$'lik dönme.
:::

$\mathbb{R}^5$'in her dönmesi böyle bir biçimdedir. Demek ki onu betimlemek için, eksenlerin seçimi farkıyla, iki açı yeter. Düzlemleri sabit tutulan dönmeler, boyutu $10$ olan $SO(5)$ grubunun içinde boyutu $2$ olan bir $T$ simidi oluşturur. $SO(5)$'in her elemanı $T$'nin bir elemanına eşleniktir. Ve $T$'nin iki elemanı, ancak ve ancak sekiz simetriden oluşan sonlu bir grup birini ötekine götürüyorsa eşleniktir.

Bu bölüm aynısını bütün kompakt bağlantılı gruplar için ispatlar. Kısım 8.2 maksimal simitleri, Kısım 8.3 böyle bir simide etki eden sonlu $W$ grubunu tanımlar. Kısım 8.4, bir maksimal simidin eşleniklerinin grubu doldurduğunu gösterir. İspat, bir dönüşümün $G$'yi kaç kez örttüğünü sayar. Sonra merkezleyenleri ve eşlenik sınıflarını buluruz. Kısım 8.6 ve 8.7, A9'un köklerini işin içine katar ve $W$'nin, köklere göre yansımaların ürettiği grup olduğunu gösterir. Kısım 8.8 bunların hepsini klasik gruplar için hesaplar ve Kısım 8.9 simidi bir bilgisayara buldurur.

Bölüm 9, $G$ üzerindeki integrali $T$ üzerinde bir integral olarak yazar ve bundan bütün indirgenemez karakterleri bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönmenin düzlemlerini ve açılarını bulmak;
- bir simidin bir elemanının yoğun bir alt grup üretip üretmediğine karar vermek;
- bir maksimal simidin Weyl grubunu, klasik gruplar için elle, hesaplamak;
- kompakt bağlantılı bir grubun iki elemanının ne zaman eşlenik olduğunu söylemek;
- kompakt bir grubun köklerini, eş köklerini ve merkezini simidinden okumak;
- bir maksimal simidi ve kökleri bilgisayarla bulmak.

## Ön koşullar

Bölüm 1-6. G4, Bölüm 10'dan: bir dönüşümün derecesi. A2, Bölüm 9'dan: normal operatörler. A9, Bölüm 6-8'den: kökler, kök sistemleri ve bunların Weyl grupları.
