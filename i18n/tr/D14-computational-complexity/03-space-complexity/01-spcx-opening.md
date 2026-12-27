---
title: Bir milyon odalı bir labirent
source: content/D14-computational-complexity/03-space-complexity/01-spcx-opening.md
source_hash: "55e14c89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Labirentin bir milyon odası olsun ve bazı kapılar yalnızca bir yönde açılsın. $s$ odasından $t$ odasına bir yol var mı? İşaretler artık $10^6$ bit tutar. İşaretler olmadan, her çatalda sola dönen bir arama sonsuza kadar bir çember üzerinde dönüp durabilir. Bunu yaklaşık bin bitle yapabilir miyiz?

W. J. Savitch 1970'te bir yöntem buldu [@savitch1970]. $2^{20} = 1\,048\,576$ olduğu için odaların numaraları $20$ ikili basamaktan oluşur. Bir yol varsa, hiçbir odaya iki kez girmeyen bir yol da vardır, dolayısıyla bu yolun adım sayısı $2^{20}$'den azdır. Böyle bir yolun, @fig:spcx-maze içindeki gibi, ortasında bir oda vardır. Öyleyse her $w$ odası için daha küçük bir soru sorun:

- $s$'den $w$'ye en çok $2^{19}$ adımlı bir yol var mı?
- Peki $w$'den $t$'ye en çok $2^{19}$ adımlı bir yol var mı?

En az bir $w$ için her iki cevap da evet ise $s$'den $t$'ye bir yol vardır. Hiçbir $w$ odası iki evet cevabı vermiyorsa yol yoktur. İki sorunun her biri ilk soruyla aynı biçimdedir, uzunluğu ise yarısıdır. $20$ yarılamadan sonra soru, iki odanın aynı olup olmadığı ya da birinciden ikinciye bir kapının açılıp açılmadığıdır ve labirente bakarız.

Bellekte ne bulunmalıdır? $20$ düzeyin her birinde, o anda açık olan soru: iki uç ve denediğimiz ortadaki oda. Bir soru cevabını alınca onu siler ve yerini yeniden kullanırız. Böylece bellek
$$ 20 \cdot (20 + 20 + 20) = 1200 $$
bit ve hangi yarıda olduğumuzu bilmek için birkaç bit daha tutar.

Bunun bedeli zamandır. Bir sorunun cevabı hayır ise, $10^6$ odanın her biri, yani her $w$ için iki küçük sorudan en az birinin cevabı hayırdır. Dolayısıyla $s$'den $t$'ye yol yoksa en alt düzeyde en az $(10^6)^{20} = 10^{120}$ soru vardır. İşaretli bir arama birkaç milyon adım ister. Savitch'in yöntemi gerçek bir labirent için fazla yavaştır ama küçük bir belleğin yettiğini gösterir.

@sec:spcx-classes ile @sec:spcx-counting arasındaki kısımlar (ikisi de dahil) yönlü çizgelerdeki yolları ele alır, çünkü bir makinenin hesaplaması böyle bir yoldur. Son iki kısım 2024 ve 2025 yıllarının teoremlerini ispatlar: $T$ zamanı hiçbir zaman $\sqrt T$ hücreden çok daha fazlasını gerektirmez.

::: check chk:spcx-opening
1. Yöntem, $1000$ odalı bir labirent için kaç bit gerektirir?
2. Yolun adım sayısının $2^{20}$'den az olduğunu neden varsayabiliriz?
3. Yöntem bir yolun var olduğunu bulur. Çok daha fazla bellek kullanmadan bir yolun odalarını da nasıl yazdırabilir?
:::
