---
title: İki kez yer değiştirmek
source: content/F14-monoidal-categories/05-braided-categories/01-brcr-opening.md
source_hash: "a14f952c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç kişi, $A$, $B$ ve $C$, bir sırada duruyor ve $C$, $B$, $A$ sırasında durmak istiyor. Bir adımda iki komşu yer değiştirir. Bir yol, önce ilk ikisinin, sonra son ikisinin, sonra yine ilk ikisinin yerini değiştirmektir. Başka bir yol son ikisiyle başlar. İki yol aynı sonucu mu verir?

## Vektörler

Vektör uzayları için cevap evettir. $\sigma(v \otimes w) = w \otimes v$ olsun. Soldan başlayınca $u \otimes v \otimes w$ önce $v \otimes u \otimes w$'ye, sonra $v \otimes w \otimes u$'ya, sonra $w \otimes v \otimes u$'ya gider. Sağdan başlayınca $u \otimes w \otimes v$ ve $w \otimes u \otimes v$ üzerinden aynı $w \otimes v \otimes u$ vektörüne varırız. Demek ki iki dönüşüm aynıdır. Ayrıca $\sigma \circ \sigma = 1$ olur. Dolayısıyla bu yer değiştirmelerde bir dönüşüm yalnızca çarpanların son sırasına bağlıdır.

Şimdi vektörlerin dereceleri 0 ya da 1 olsun ve $\sigma(v \otimes w) = (-1)^{\lvert v \rvert \lvert w \rvert} \, w \otimes v$ işaret kuralını kullanalım (@prop:mcc-graded-symmetric). Her iki yolda da her vektör çifti sırasını tam olarak bir kez değiştirir. Dolayısıyla her iki yol $(-1)^{\lvert u \rvert \lvert v \rvert + \lvert u \rvert \lvert w \rvert + \lvert v \rvert \lvert w \rvert}$ işaretini verir. Yine aynı sonucu verirler ve yine $\sigma \circ \sigma = 1$ olur.

## İpler

Şimdi $A$, $B$ ve $C$ tavana bağlı ipler tutuyor ve bütün adımlar aynı biçimde yapılıyor: soldan gelen önden geçer. Her iki yolda da her çift bir kez çaprazlanır. $A$'nın ipi her zaman öbür ikisinin önündedir ve $B$'nin ipi $C$'nin ipinin önündedir. Demek ki ipler üç katmanda durur ve bir resmi iterek öbürüne dönüştürebiliriz. İki yol aynı sonucu verir. Sonraki kısımda @fig:brcr-yang-baxter her iki resmi de gösterir.

Ama @fig:brcr-double-swap gereğince, iki kez yapılan bir yer değiştirme birim dönüşüm değildir. Demek ki artık bir sonuç yalnızca son sıraya bağlı değildir. Bazı adımlarda soldan gelen kişi arkadan geçerse iki yolun sonucu farklı da olabilir. @ex:brcr-reverse içinde bunu bir resim çifti için ispatlarız.

Böylece üç sorumuz var.

1. Hangi $\sigma_{A, B} \colon A \otimes B \to B \otimes A$ yer değiştirmeleri F6'daki iki altıgeni sağlar? @sec:brcr-braidings bunları dereceli uzaylar üzerinde bulur.
2. Çaprazlamaları olan iki resim ne zaman aynıdır? @sec:brcr-braid-group ve @sec:brcr-symmetric-group buna, ipler için bir grupla ve takaslar için bir grupla cevap verir.
3. İki altıgen yeterli midir? Bu, @sec:brcr-coherence kısmındaki tutarlılık teoremidir.

Son üç kısım cevapları kullanır.

## Bir resmi nasıl okuruz

Kitaplar farklı olduğundan kuralları burada belirliyoruz.

- Bir resim, Bölüm 3'teki gibi, yukarıdan aşağıya okunur. Demek ki $g \circ f$'de $f$ üsttedir.
- $\sigma_{A, B} \colon A \otimes B \to B \otimes A$ örgüsünün resminde $A$'nın ipi sol üstten sağ alta gider ve $B$'nin ipinin *üzerinde*dir. Alttaki ip bir boşlukla çizilir.
- $\sigma_{A, B}^{-1} \colon B \otimes A \to A \otimes B$'nin resminde sol üstten gelen ip öbürünün *altında*dır.

::: check chk:brcr-opening
1. Bir $\sigma_{B, A} \circ \sigma_{A, B}$ resminde üstteki çaprazlamada hangi ip öndedir, alttaki çaprazlamada hangisi?
2. Derecesi 1 olan dört vektör, işaret kuralıyla ters sıraya konuyor. Hangi işareti elde edersiniz?
3. Dört kişilik bir sırayı ters çevirmek için en az kaç komşu yer değiştirmesi gerekir?
:::
