---
title: Bir resmin çevresi
source: content/N20-geometric-measure-theory/06-finite-perimeter/01-fper-opening.md
source_hash: "42d0b497"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ekran, yarıçapı $r$ olan açık bir $D$ diskini kenarı $h$ olan kare piksellerle gösteriyor. Diskin merkezi, piksellerin bir köşesidir. Bir piksel, merkezi $D$'nin içindeyse siyahtır. $E_h$, siyah kapalı piksellerin birleşimi olsun. @fig:fper-opening, $D$'yi ve iki $E_h$ kümesini gösteriyor.

$E_h$'nin sınırı ne kadar uzundur? Bir sütunun siyah pikselleri bir blok oluşturur, çünkü disk dışbükeydir. Bu yüzden siyah pikseli olan her sütun $h$ uzunluğunda iki yatay kenar verir, böyle her satır da iki düşey kenar verir. $N(h)$ sütunda siyah piksel varsa $N(h)$ satırda da vardır ve uzunluk $4h N(h)$ olur. Merkeze uzaklığı $(k + \frac12)h$ olan sütunda siyah piksel ancak ve ancak $(k + \frac12)^2 h^2 + \frac{h^2}{4} < r^2$ ise vardır. Bu yüzden $h N(h)$ ile $2r$ arasındaki fark, bir sabit çarpı $h$'den küçüktür ve şu elde edilir:
$$ \lim_{h \to 0} 4h N(h) = 8r . $$ {#eq:fper-pixel-length}
$r$, $h$'nin bir katıysa uzunluk kesin olarak $8r$'dir. Tablo $r = 1$ içindir.

| $h$ | siyah pikseller | $E_h$'nin alanı | sınırın uzunluğu |
| --- | --- | --- | --- |
| $1/4$ | $52$ | $3.2500$ | $8$ |
| $1/8$ | $208$ | $3.2500$ | $8$ |
| $1/16$ | $812$ | $3.1719$ | $8$ |
| $1/32$ | $3228$ | $3.1523$ | $8$ |
| $1/64$ | $12\,892$ | $3.1475$ | $8$ |

Alan limitte doğrudur. Gerçekten de $E_h$ ile $D$ yalnızca çembere uzaklığı en çok $\frac{h}{\sqrt2}$, yani bir pikselin köşegeninin yarısı olan noktalarda farklıdır. Bu yüzden $|E_h \Delta D| \to 0$ olur. Ama uzunluk $8r$'de kalır, çemberin uzunluğu ise $2\pi r$'dir. Oran $\frac{8r}{2\pi r} = \frac4\pi = 1.273$ olur. Daha ince bir ekran işe yaramaz.

*Hata öbür yönde olabilir mi?* Diske yaklaşan kümelerin sınırı $2\pi r$'den çok daha kısa olabilir mi? Düzlemde, her yerde $|X| \le 1$ olan pürüzsüz bir $X$ vektör alanı alın. Sınırı parçalı pürüzsüz ve dış birim normali $\nu$ olan sınırlı bir $E$ kümesi için diverjans teoremi şunu verir:
$$ \int_E \operatorname{div} X \, dx = \int_{\partial E} X \cdot \nu \, d\mathcal{H}^1 \le \mathcal{H}^1(\partial E) . $$ {#eq:fper-field-bound}
Sol taraf yalnızca alan ölçüsünü görür. $|E_h \Delta D| \to 0$ ise sol taraf $\int_D \operatorname{div} X$ değerine yakınsar. Bu yüzden uzunlukların alt limiti en az $\int_D \operatorname{div} X$ olur. Şimdi $X$'i çemberin yakınında dış normal $\frac{x}{|x|}$'e eşit, merkezin yakınında ise daha küçük seçin. O zaman $\int_D \operatorname{div} X = 2\pi r$ olur. Bir limit uzunluk kaybedebilir, nitekim burada $8r - 2\pi r$ kaybeder. Hiçbir zaman uzunluk kazanamaz.

*Hangi tanım her küme için işe yarar?* İyi bir tanım, alanı $0$ olan bir kümeyi göz ardı etmelidir, çünkü bir resim bunu yapar. Sınırı pürüzsüz olan bir küme için uzunlukla uyuşmalıdır. Ayrıca bulduğumuz özelliği de taşımalıdır: bir limitin çevresi en çok çevrelerin limiti kadardır. Topolojik sınırın Hausdorff ölçüsü ilk testi geçemez. $D$'ye büyük bir karenin rasyonel koordinatlı noktalarını ekleyin. Alan değişmez, ama sınır artık karenin $D$ dışında kalan kısmının tamamını içerir.

@eq:fper-field-bound eşitsizliği yolu gösterir. Sol tarafın her ölçülebilir küme için bir anlamı vardır. Bunun bütün $X$ alanları üzerinden supremumunu çevrenin *tanımı* olarak alırız. Bölümün geri kalanı, böyle bir kümenin neye benzediğini bulur. Sonlu çevreli bir kümenin topolojik sınırının alanı pozitif olabilir. Ama kümenin, her noktasında bir normali olan daha küçük bir sınırı vardır ve bu sınırın alanı çevreye eşittir. Bu sınır, sıfır ölçülü bir küme farkıyla, $C^1$ sınıfından yüzeylerin parçalarından oluşur.

::: check chk:fper-opening
1. Kenarları piksellere paralel olan bir kare için uzunluğun limiti nedir? Aynı kare $45°$ döndürülürse limit ne olur?
2. Bir diskin $E_h$ kümeleri $\mathcal{H}^1(\partial E_h) \to 8r$ koşulunu sağlar. Bu neden @eq:fper-field-bound ile çelişmez?
3. $X$ ile yapılan akıl yürütme, $X$'in $1$ ile sınırlı olduğunu nerede, bütün $h$ değerleri için aynı olduğunu nerede kullanır?
:::
