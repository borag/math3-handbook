---
title: Boole devreleri, P/poly ve Karp-Lipton teoremi
source: content/D14-computational-complexity/06-circuits/index.md
source_hash: "86e517ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç kişi oy veriyor ve çoğunluk karar veriyor. Üç oyu okuyup sonucu veren bir devrenin kaç kapıya ihtiyacı vardır? Her kapı iki bitin herhangi bir fonksiyonunu hesaplayabiliyorsa dört kapı yeter (@fig:ckts-majority), üç kapı yetmez. Bir devrenin sabit sayıda girdisi vardır. Bu yüzden bir kelime kümesi her uzunluk için bir devre ister ve farklı uzunluklar için olan devrelerin birbiriyle nasıl bağlandığını hiçbir şey söylemez. Bu bölüm, böyle devre ailelerini makinelerle karşılaştırır.

::: figure fig:ckts-majority {fig=d14-ckts-majority width=0.85}
Üç bitin çoğunluğu için dört kapılı bir devre. $\oplus$ kapısı, iki girdisi farklıysa $1$'dir; $\wedge$ ise ikisi de $1$ ise $1$'dir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $T$ zamanında çalışan bir makineyi $O(T \log T)$ kapılı devrelere dönüştürmek;
- bir devrenin değerinin P-tam bir problem olduğunu göstermek;
- $n$ değişkenli fonksiyonların çoğunun $2^n/(2n)$'den fazla kapı gerektirdiğini bir sayımla ispatlamak;
- paraları bir tavsiye kelimesiyle ya da bir üreteçle ortadan kaldırmak;
- polinom hiyerarşisi $2$ düzeyinde durmuyorsa $\mathrm{SAT}$'ın küçük devrelerinin olmadığını ispatlamak;
- $\mathrm{L}$ ve $\mathrm{NL}$'yi küçük derinlikli iki devre sınıfının arasına yerleştirmek;
- küçük derinlikli bir devrenin yaptığını yalnızca beş durumla hesaplamak.

## Ön koşullar

Zaman çizelgeli simülasyonu (@sec:npcr-short), logaritmik alanı (@sec:spcx-log-space), polinom hiyerarşisini (@sec:phie-levels) ve hata azaltmayı (@sec:bppr-amplify) bilmeniz gerekir. F5'ten tek şeritli makineyi ve $\mathrm{P}$ sınıfını (@def:pnp-time-class) bilmeniz gerekir. Barrington teoremi üzerine olan kısım, permütasyonları ve onların devirlerini kullanır (@def:cycle-decomposition).
