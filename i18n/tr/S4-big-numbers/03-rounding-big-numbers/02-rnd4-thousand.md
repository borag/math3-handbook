---
title: En yakın binlik
source: content/S4-big-numbers/03-rounding-big-numbers/02-rnd4-thousand.md
source_hash: "4a56c99e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Stadyumun panosu $24\,873$ gösteriyordu. Gazete $25\,000$ yazdı. Sayıyı en yakın binliğe yuvarladı.

## Sayı doğrusunda

$24\,873$ iki binliğin arasındadır: $24\,000$ ile $25\,000$. @fig:s4-rnd4-thousand sayı doğrusunun bu parçasını gösteriyor. Her yüzlükte bir çentik var.

::: figure fig:s4-rnd4-thousand {fig=s4-rnd4-thousand width=1}
$24\,000$ ile $25\,000$ arasındaki sayı doğrusu. Orta nokta, $24\,500$, kesikli çizgiyle gösterilmiş. $24\,873$, $24\,000$'e 873, $25\,000$'e 127 uzaklıktadır.
:::

$24\,873$, $24\,000$'e 873, $25\,000$'e ise yalnızca 127 uzaklıktadır. Yani daha yakın binlik $25\,000$'dir. Orta nokta $24\,500$'dür ve $24\,873$ onu geçmiştir. Bu yüzden $24\,873$ en yakın binliğe yuvarlanınca $25\,000$ olur.

## Sonraki rakama bakın

Her seferinde bir sayı doğrusu çizmeniz gerekmez. Rakamlar, bir sayının orta noktadan önce mi sonra mı olduğunu söyler. En yakın binliğe yuvarlamak için yüzler basamağındaki rakama bakın. $24\,873$'te bu rakam 8'dir. Sayı $24\,000 + 873$'tür ve 873, 500'den büyüktür. Yani sayı orta noktayı geçmiştir.

::: proposition prop:rnd4-next-digit (Sonraki rakama bakın)
Bir sayıyı bir basamağa yuvarlamak için o basamağın sağındaki rakama bakın. Bu rakam 0, 1, 2, 3 ya da 4 ise aşağı yuvarlayın: yuvarlanan basamaktaki rakamı aynen bırakın. Bu rakam 5, 6, 7, 8 ya da 9 ise yukarı yuvarlayın: yuvarlanan basamaktaki rakama bir ekleyin. Her iki durumda da yuvarlanan basamağın sağındaki bütün rakamlar 0 olur.
:::

::: proof (Neden işe yarar)
En yakın binliği ele alalım. Binler basamağının sağındaki rakamlar, sayının alttaki binliği geçen kısmını oluşturur. $24\,873$'te bu kısım 873'tür. Orta nokta, alttaki binliğin 500 üstündedir. Yüzler basamağındaki rakam 4 ya da daha küçükse kısım en çok 499'dur. Bu durumda sayı orta noktadan öncedir ve alttaki binlik daha yakındır. Yüzler basamağındaki rakam 5 ya da daha büyükse kısım 500 ya da daha fazladır. Bu durumda sayı orta noktadadır ya da onu geçmiştir ve yukarı yuvarlanır. Başka her basamak için akıl yürütme aynıdır, yalnızca binler basamağının yerine o basamak gelir.
:::

@fig:s4-rnd4-steps, $24\,873$ için adımları gösteriyor. *Basamağı bulun*: binler basamağındaki rakam 4'tür. *Sağa bakın*: sonraki rakam 8'dir ve 5 ya da daha büyüktür. *Yukarı yuvarlayın*: 4, 5 olur ve sağındaki rakamlar 0 olur. Cevap $25\,000$'dir.

::: figure fig:s4-rnd4-steps {fig=s4-rnd4-steps width=1}
$24\,873$'ü en yakın binliğe yuvarlamak için üç adım. Binler basamağındaki rakamı bulun: 4. Sağındaki rakama bakın: 8. Yukarı yuvarlayın: $25\,000$.
:::

::: example ex:rnd4-thousands (En yakın binliğe yuvarlayın)
6499'u, 6500'ü ve $38\,207$'yi en yakın binliğe yuvarlayın.

*Cevap.* 6499'da yüzler basamağındaki rakam 4'tür, bu yüzden aşağı yuvarlayın: 6000. 6500'de yüzler basamağındaki rakam 5'tir, bu yüzden yukarı yuvarlayın: 7000. İki sayı art arda gelir, ama 6500 orta noktadır ve orta nokta yukarı yuvarlanır. $38\,207$'de yüzler basamağındaki rakam 2'dir, bu yüzden aşağı yuvarlayın: $38\,000$.
:::

::: pitfall pit:rnd4-keep-zeros (Sıfırları koruyun)
Canan, $24\,873$'ü en yakın binliğe yuvarlıyor ve 25 yazıyor. Ama 25, yirmi beştir, yirmi beş bin değil. Yuvarlanan basamağın sağındaki rakamlar 0 olur ve sayıda kalır: $25\,000$.
:::

::: check chk:rnd4-thousand
1. 3608'i, 3499'u ve $12\,750$'yi en yakın binliğe yuvarlayın.
2. En yakın binliğe yuvarlamak için hangi rakama bakarsınız?
3. Eren, 8501'in en yakın binliğe yuvarlanınca 8000 olduğunu söylüyor. Haklı mı?
:::
