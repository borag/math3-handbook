---
title: "Ne zaman bozulur"
source: content/A10-homological-algebra/09-double-filtered/07-dbcx-fails.md
source_hash: "4eb9d70c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Satırları tam olan bir yarı düzlem

Filtrelenmiş bir kompleksin sayfaları hiçbir varsayım olmadan vardır, ama yakınsama bir varsayım gerektirir. Sıradaki çift kompleksin bütün satırları tamdır ve kompleks $q \geq 0$ yarı düzlemindedir.

::: proposition prop:dbcx-half-plane ($\mathbb{Z}/4$'lerden bir yarı düzlem) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
Her $p \in \mathbb{Z}$ ve $q \geq 0$ için $C^{p,q} = \mathbb{Z}/4$, $q < 0$ için $C^{p,q} = 0$ olsun. $d_I$ ve $d_{II}$, $2$ ile çarpma olsun. O zaman bütün satırlar tamdır ve

1. her $n$ için $H^n(\operatorname{Tot}^{\oplus}(C)) \cong \mathbb{Z}/2$'dir;
2. $\operatorname{Tot}^{\Pi}(C)$ asikliktir.
:::

::: proof
Kareler değişmelidir ve $2 \cdot 2 = 0$'dır. Satırlar @eq:chcx-periodic kompleksidir ve tamdır.

*Madde 1.* @thm:dbcx-double gereğince birinci dizi $H(\operatorname{Tot}^{\oplus}(C))$'ye yakınsar. Sütunlar, $d_{II}$'nin çekirdeğinin $2\mathbb{Z}/4$ olduğu $q = 0$ dışında tamdır. Demek ki ${}^{I}E_1^{p,0} = 2\mathbb{Z}/4$'tür ve öteki bütün konumlar $0$'dır. $d_1$ diferansiyeli $2$ ile çarpmadır, dolayısıyla $0$'dır. Öteki bütün diferansiyeller $0$ olan bir satırda başlar ya da biter. Demek ki $H^n = {}^{I}E_\infty^{n,0} \cong \mathbb{Z}/2$'dir.

*Madde 2.* $x_q \in C^{n-q,\,q}$ olmak üzere $x = (x_q)_{q \geq 0}$, $\operatorname{Tot}^{\Pi}(C)$'nin bir koçevrimi olsun. Şu eşitlikleri sağlayan $y_q \in C^{n-1-q,\,q}$ elemanları arıyoruz:
$$ d_Iy_q = x_q - (-1)^{n-q}\,d_{II}y_{q-1} \qquad (q \geq 0, \ y_{-1} = 0) . $$ {#eq:dbcx-infinite}
O zaman $Dy = x$'tir. $y_0, \dots, y_{q-1}$ bulunmuş olsun ve $w_q$ sağ taraf olsun. $Dx = 0$ denklemi $d_Ix_q = -(-1)^{n-q+1}d_{II}x_{q-1} = (-1)^{n-q}d_{II}x_{q-1}$ olduğunu söyler. Demek ki $d_Iw_q = (-1)^{n-q}d_{II}(x_{q-1} - d_Iy_{q-1})$'dir. Bir önceki denklem gereğince bu, $d_{II}d_{II}y_{q-2} = 0$'ın bir katıdır. Satır tamdır, dolayısıyla $y_q$ vardır.
:::

1\. maddedeki sınıf, $(n, 0)$'daki $2$ elemanının sınıfıdır. Satırda bu, $d_I(1)$'dir. Onu kaldırmak için $y_0 = 1$ alırız ve bu, $(n - 1, 1)$'de $\pm 2$ bırakır. Demek ki $y_1 = \pm 1$ gerekir ve böyle sürer (@fig:dbcx-half-plane). @eq:dbcx-infinite gereğince bütün $y_q$'lar tek sayıdır, dolayısıyla hiçbiri $0$ değildir. $y$ merdiveni direkt çarpımın bir elemanıdır, ama direkt toplamın değildir.

::: figure fig:dbcx-half-plane {fig=a10-dbcx-half-plane width=0.95}
$\mathbb{Z}/4$'lerden yarı düzlem. $(n, 0)$'daki $2$ elemanı soldan $1$'in görüntüsüdür. O zaman bir adım yukarıda ve solda bir $2$ hatası belirir ve yeni bir düzeltme gerektirir. Merdiven asla bitmez, dolayısıyla $\operatorname{Tot}^{\oplus}$'da $2$'nin sınıfı $0$ değildir.
:::

İkinci dizide ${}^{II}E_1 = 0$'dır ve bu dizi $H(\operatorname{Tot}^{\oplus}(C))$'ye yakınsamaz. Satırlara göre filtrasyon tüketendir, ama ${}^{II}F^p\operatorname{Tot}(C)^n$ hiçbir $p$ için $0$ değildir. Demek ki @thm:dbcx-bounded-below uygulanmaz. $\operatorname{Tot}^{\Pi}$ için roller değişir. Orada sütunlara göre filtrasyon tüketen değildir.

## Tam olmayan bir filtrasyon

::: example ex:dbcx-not-complete (Bütün katmanlar asiklik)
$C$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{3} \mathbb{Z}$ olsun. $p \geq 0$ için $F^pC = 2^pC$ ve $p < 0$ için $F^pC = C$ olsun. Her $p \geq 0$ katmanı $\mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/2$'dir ve bu bir izomorfizmadır. Demek ki $E_1 = 0$'dır. Ama $H^1(C) = \mathbb{Z}/3$'tür.

Filtrasyon tüketendir ve $\bigcap_p F^pC = 0$'dır. Alttan sınırlı değildir. $2^p$, $3$ modülünde tersinir olduğundan $F^pH^1(C)$ toplamı her $p$ için $\mathbb{Z}/3$'ün tamamıdır. Katmanlar bir sayıyı yalnızca son ikili basamaklarından görür ve bu basamaklarla $3$ tersinirdir: $3^{-1} = 1 - 2 + 4 - 8 + \cdots$ serisi $2$-sel tam sayılarda yakınsar. $\mathbb{Z}$'nin yerine tamlanışını koyarsak kompleks asiklik olur ve sayfa ile limit yeniden uyuşur.
:::

Demek ki bir sayfayı kullanmadan önce, filtrasyonunun bütün elemanlara ulaştığını ve her derecede yeterince uzakta $0$ olduğunu kontrol edin. Tam filtrasyonlar için de teoremler vardır [@weibel1994, Kısım 5.5], ama bunlara gereksinmiyoruz.

::: check chk:dbcx-fails
1. @prop:dbcx-half-plane önermesinde $p < 0$ olan bütün konumları kaldırın. Toplam kompleksin kohomolojisi şimdi nedir?
2. @ex:dbcx-not-complete örneğinde $3$'ün yerine $4$ koyun. Sayfalar nedir ve limit doğru mudur?
3. @prop:dbcx-half-plane içindeki $\operatorname{Tot}^{\oplus}(C)$ neden @thm:chcx-acyclic-rows teoremine bir karşı örnek değildir?
:::
