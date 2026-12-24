---
title: Matris yoğunlaşma eşitsizlikleri
source: content/P8-high-dimensional-probability/07-matrix-concentration/index.md
source_hash: "28743e8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, bağımsız sayıların toplamını, üstelinin beklenen değeri yoluyla sınırlar. Bu bölümde terimler bağımsız simetrik matrislerdir ve toplamın normunu istiyoruz. Sayılar için $e^{a+b} = e^a e^b$ olur, ama matrisler için bu kural geçerli değildir.

@fig:mci-opening, kuralın bozulduğunu $A = \operatorname{diag}(1, -1)$ matrisi ile satırları $(0, 1)$ ve $(1, 0)$ olan $B$ matrisi için gösteriyor.

::: figure fig:mci-opening {fig=p8-mci-opening width=1.0 panels=2}
Noktalı çizilen birim çemberin görüntüleri. (a) $e^A$ altında, düz çizgi, ve $e^B$ altında, kesikli çizgi. (b) $e^{A+B}$ altında, düz çizgi, ve simetrik $e^{A/2} e^B e^{A/2}$ matrisi altında, kesikli çizgi. Bir elipsin yarı eksenleri özdeğerlerdir. (b) panelinde bunların toplamı düz çizgili elips için $4.356$, kesikli çizgili elips için $4.762$ olur.
:::

Bütün simetrik $A$ ve $B$ için $e^{A+B}$ matrisinin izi en çok $e^A e^B$ matrisinin izi kadardır. Bu eşitsizlik ve Lieb'in daha güçlü bir eşitsizliği, Hoeffding ve Bernstein'ın ispatlarını matrislere taşır. Bunun bedeli, üstel fonksiyonun önündeki bir $n$ çarpanıdır; $n$ boyuttur. Bir toplananın elemanları birbirine bağımlı olabilir. Bu yüzden sınırlar rastgele çizgelere, sütun örneklemlerine ve eksik tablolara uygulanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- simetrik matrisleri karşılaştırmak ve hangi fonksiyonların sıralamayı koruduğunu söylemek;
- Golden ve Thompson'ın eşitsizliğini ve Lieb'in içbükeylik teoremini ispatlamak;
- bağımsız matrislerin toplamının normunu, toplamın varyansıyla sınırlamak;
- boyutun logaritmasına ne zaman ihtiyaç duyulduğunu söylemek;
- sınırları çizgelere, matris çarpımlarına ve eksik elemanları olan tablolara uygulamak;
- simetrik bir matrisin fonksiyonlarını dönmelerle hesaplamak.

## Ön koşullar

Bölüm 1: @thm:sgv-bernstein-bounded, @prop:sgv-gaussian-maximum, @prop:sgv-degrees. Bölüm 5: @thm:lsi-variational. Bölüm 6: @thm:rmn-upper. P1: @thm:markov-inequality, @thm:chebyshev-inequality, @thm:union-bound. A1: @thm:spectral-real, @thm:exp-diagonal, @thm:norm-sigma, @thm:eckart-young. A2: @cor:man-weyl. N6: @thm:fub-tonelli, @prop:lsp-jensen, @thm:lsp-holder, @thm:mct-dominated.

Bütün matrisler gerçektir. $n$ harfi boyuttur, $N$ ise toplananların sayısıdır. $\lVert A \rVert$ normu en büyük tekil değerdir (@thm:norm-sigma); simetrik bir $A$ için bu, özdeğerlerin mutlak değerlerinin en büyüğüdür. $\lVert A \rVert_F$ ise Frobenius normudur. En büyük ve en küçük özdeğer $\lambda_{\max}(A)$ ve $\lambda_{\min}(A)$ ile gösterilir. $\varepsilon_1, \varepsilon_2, \ldots$ işaretleri bağımsızdır ve $1$ ve $-1$ değerlerinin her birini $\frac12$ olasılıkla alır. Rastgele bir matrisin beklenen değeri, elemanlarının beklenen değerlerinden oluşan matristir.

Programlar `examples/P8/matrixsums/` içindedir.
