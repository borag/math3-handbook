---
title: "Rastgele sınıflar: BPP, RP ve ZPP"
source: content/D14-computational-complexity/05-randomized-classes/index.md
source_hash: "da862c87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yürüyüşçü, yan yana dizilmiş $30$ odanın bir ucunda duruyor. Haritası yok ve geldiği yolu hatırlamıyor. Her odada iki para atıyor: dört sonuçtan biri onu sola, biri sağa gönderiyor, öbür ikisinde ise yerinde kalıyor. @fig:bppr-walk, $1000$ adımdan sonra nerede olabileceğini gösterir: neredeyse eşit olasılıkla her odada, oda başına $0.029$ ile $0.038$ arasında bir olasılıkla.

::: figure fig:bppr-walk {fig=d14-bppr-walk width=0.95}
Yürüyüşçünün $0$, $10$, $100$ ve $1000$ adımdan sonra $30$ odanın her birinde bulunma olasılığı. Kesikli çizgi $\frac{1}{30}$ değeridir. Düşey ölçekler farklıdır. Sıranın bir ucunda, sıranın dışına çıkan bir hareketin yerine yerinde kalma konur.
:::

Demek ki para atan ve neredeyse hiç belleği olmayan bir makine, ulaşılabilen her odayı küçük bir hata olasılığıyla bulur. Bu bölüm, böyle makinelerin neler yapabildiğini ve paralara gerçekten gerek olup olmadığını sorar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathrm{RP}$, $\mathrm{BPP}$, $\mathrm{ZPP}$ ve $\mathrm{PP}$ sınıflarını para atan makinelerin hatalarıyla tanımlamak ve bunları $\mathrm{NP}$ ve $\mathrm{PSPACE}$ ile karşılaştırmak;
- bir oylamayla bir hatayı üstel olarak küçültmek ve çalıştırmaları saymak;
- bir aritmetik devrenin sıfır polinomunu hesaplayıp hesaplamadığını test etmek;
- $\mathrm{BPP}$'nin polinom hiyerarşisinin ikinci düzeyinde olduğunu ispatlamak;
- yönsüz bir çizgede logaritmik alanda rastgele bir yürüyüşle bir yol bulmak;
- iki köşe kümesi arasındaki ayrıtları saymak için düzenli bir çizgenin özdeğerlerini kullanmak;
- her büyüklükte bir genişletici çizgeyi ispatıyla birlikte kurmak.

## Ön koşullar

Bölüm 1'deki makineleri ve saatleri, Bölüm 3'ten logaritmik alanı ve @sec:bppr-sigma-two için Bölüm 4'teki hiyerarşiyi bilmeniz gerekir. Toplamlar için sınırlar P1'dedir (Bölüm 4 ve 10). Kısım 5.6-5.8, simetrik matrislerin özdeğerlerini kullanır (A1, Bölüm 12).
